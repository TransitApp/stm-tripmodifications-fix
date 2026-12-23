# stm-tripmodifications-fix

The [STM](https://www.stm.info)'s GTFS-RT
[TripModifications](https://gtfs.org/documentation/realtime/feed-entities/trip-modifications/)
feed describes detours correctly in the middle of a line and wrongly at the
ends of one. This repairs the ends and republishes the feed.

It also builds a **second feed from a different source**: the detours the STM
publishes on its own website, which say outright which stops a detour skips and
which it serves instead, so nothing has to be inferred from a shape. See
[Building it from the website](#building-it-from-the-website).

The repair runs every ten minutes on GitHub Actions and the website build
twice an hour, at 5 and 35 minutes past, both from the same workflow. The
current output lives on the [`output`](../../tree/output) branch, which is
replaced whole on every run and so keeps no history:

| File | What it is |
| --- | --- |
| [`tripmodifications.pb`](https://raw.githubusercontent.com/TransitApp/stm-tripmodifications-fix/output/tripmodifications.pb) | the repaired GTFS-RT feed |
| [`tripmodifications.json`](https://raw.githubusercontent.com/TransitApp/stm-tripmodifications-fix/output/tripmodifications.json) | the same feed as JSON |
| [`report.md`](https://raw.githubusercontent.com/TransitApp/stm-tripmodifications-fix/output/report.md) | what was repaired, written out |
| [`stm-tripmodifications-report.pdf`](https://raw.githubusercontent.com/TransitApp/stm-tripmodifications-fix/output/stm-tripmodifications-report.pdf) | a before/after map of every repair |
| [`web/tripmodifications.pb`](https://raw.githubusercontent.com/TransitApp/stm-tripmodifications-fix/output/web/tripmodifications.pb) | the feed built from the website |
| [`web/report.md`](https://raw.githubusercontent.com/TransitApp/stm-tripmodifications-fix/output/web/report.md) | every detour it found, written out |
| [`web/stm-detours-report.pdf`](https://raw.githubusercontent.com/TransitApp/stm-tripmodifications-fix/output/web/stm-detours-report.pdf) | a map of every detour in that feed |

`report.json` and `metadata.json` sit beside each of them for anything reading
this by machine, as does `web/tripmodifications.json`.

Everything but the two PDFs is rebuilt every run. The repair PDF is redrawn only
when what it draws changes: drawing downloads map tiles, and detours turn over on
the order of hours, so a run whose repairs match the published ones carries the
existing PDF forward instead. It is also redrawn when
[asked](#refreshing-the-pdfs) and when the branch has none, so a missing one
comes back by itself. The website PDF is only ever drawn when asked: it is a page
per detour, the longest step of any run that draws it, and a failure in it stops
the repaired feed from publishing.

The comparison ignores what moves between runs without changing the maps — the
feed timestamp, which trip was sampled, and the measured distances. Everything
the pages show is in it: which entities were repaired, how each range moved, and
which stops were added or dropped.

## The bug

A modification says which run of stops a detour skips, using
`start_stop_selector` and `end_stop_selector`, and lists the stops served
instead in `replacement_stops`. In the middle of a line the STM gets this
right — of 158 mid-line modifications measured on one snapshot, 157 were
correct.

At a terminus it collapses the range to a single stop and appends the stop it
just cancelled to the replacement list, however many stops the detour really
skips. Every one of the 14 start-of-line modifications in that snapshot
declared `[1..1]`, and 13 of them ended their replacement list with the stop at
sequence 1.

Route 97 East is the clearest case. Its detour leaves du Mont-Royal at the
terminus, runs sixteen stops east along Saint-Joseph, and rejoins at
Parthenais. What the feed says:

```
start_stop_selector { stop_sequence: 1 }
end_stop_selector   { stop_sequence: 1 }
replacement_stops   [ temp_stop_61663, ...twelve Saint-Joseph stops..., 54010 ]
```

Stops 2 to 16 stay in the trip although the bus is four hundred metres away on
another street, and `54010` — the terminus the bus has just left — is added
back as a replacement. What this tool writes instead:

```
start_stop_selector { stop_sequence: 1 }
end_stop_selector   { stop_sequence: 16 }
replacement_stops   [ temp_stop_61663, ...twelve Saint-Joseph stops... ]
```

## How it repairs

Each modification carries its own detour shape, and that shape settles what the
vehicle actually does. Two rules follow:

1. **Extend the cancelled range** through the run of stops next to the declared
   range that lie farther than the threshold from the detour shape. It stops at
   the edge of any range another modification already claims, since the spec
   forbids modifications with overlapping spans.
2. **Drop replacement stops** that lie farther than the threshold from the
   detour shape.

The threshold defaults to **100 m**. It is not a delicate number: stops the
vehicle does serve measure 0 to 26 m from the shape, and the errors measure 94
to 468 m. Anything from about 80 m to 150 m picks out the same modifications.

### What it will not do

The repair narrows what a modification claims. It never removes one. Every
entity and every modification in the input appears in the output, because a
detour we do not understand is still better than no detour, and `report.md`
lists everything passed through and why. It stops short when:

- the entity has no usable detour shape, or no selected trip in the static feed;
- the selected trips do not share one stop pattern, so a `stop_sequence` would
  mean a different stop for each;
- the trip would be left with fewer than two stops;
- the replacement stops carry `travel_time_to_stop`, which is counted from the
  stop before the range. The range may then only grow forwards, since moving
  its start would silently change what those times mean. The STM sets no travel
  times today, so this does not come up for them.

A stop with no known position is never treated as skipped: not knowing where a
stop is says nothing about whether the bus reaches it.

## Running the repair

```bash
pip install -e ".[dev]"

export STM_API_USERNAME=...   # from https://developpeurs.stm.info
export STM_API_PASSWORD=...
python -m tmfix --verbose
```

Output lands in `./output`. Useful options:

| Option | What it does |
| --- | --- |
| `--threshold 150` | metres from the shape beyond which a stop counts as unserved |
| `--realtime-file feed.pb` | read a saved feed instead of fetching one |
| `--output-dir DIR` | where to write the artifacts |
| `--cache-dir DIR` | where to keep the static feed and its parsed form |

The static GTFS is fetched conditionally and only re-parsed when the STM
publishes a new one, so a normal run downloads about 250 KB.

Tests and linting:

```bash
pytest -q
ruff check . && ruff format --check .
```

## Building it from the website

The repair above can only narrow what the STM's feed already says. Where the
feed says nothing — 19 of its 168 entities carried a detour shape and no
modification at all in one snapshot — there is nothing to narrow. So a second
tool ignores the feed and builds the modifications from the source the STM
already publishes for its own line pages.

Three endpoints, per line and direction:

```
/pub/i3/v1c/api/fr/lines
/pub/i3/v1c/api/fr/lines/51/stops?direction=W&withconnection=0&detoured=1&canceled=1
/pub/i3/v1c/api/fr/lines/51/routes/default?direction=W&detoured=1&canceled=1
```

They need no key. They do refuse any request without an `Origin` header naming
`https://www.stm.info`.

**There is no endpoint listing which lines are detoured** — `lines/detours` and
the like are just `lines/{id}` matching a line called "detours" — so finding out
means asking for all of them. One run is **1 request for the line list, 407 for
the stop lists, one per line and direction, and one more for each of the ~165
that turn out to be detoured: about 570**, a megabyte or so gzipped.

That is the whole cost, and two things keep it modest. The requests are paced
at **5 a second** rather than sent as fast as four threads can manage, which is
several hundred a second on replies this small, so a run takes about two minutes
and the site hears nothing from us for the rest of the half hour. And the
workflow reads the website **twice an hour**, on the runs at **:05 and :35**,
not on every ten-minute run. Which of those turns the published feed was written
in is what decides, so a run GitHub delays or drops does not cost a whole turn.
Detours turn over on the order of hours, so this is already ahead of them, and
the GTFS-RT spec's own service-level objective for TripModifications is about
hourly.

### Why not read the realtime feed for the list

The STM's realtime feed already names the detoured lines in its entity IDs, and
asking the website only about those would halve the requests. It would also lose
a fifth of the detours. Measured on two feeds sampled minutes apart:

| | Route directions |
| --- | --- |
| Named by the realtime feed | 147 |
| Flagged as detoured by the website | 163 |
| In both | 129 |
| **Website only** | **34** |
| Realtime feed only | 18 |

The 34 are not edge cases. 368 East skips seventeen stops and serves thirteen
others, 100 West skips six and serves three, 460 West skips five and serves two.
None of them has an entity in the realtime feed at all, not even an empty one.
They are exactly what this feed exists to carry.

The 18 the other way are the opposite case: fourteen carry no modification at
all — a shape that moved while the stops did not — and the rest describe a
detour the website has stopped showing.

Reading the feed for the list would also make this need the STM API credentials
the repair uses, and tie the second source to the feed it exists to check.

The stop list is what makes this worth doing. With `detoured=1&canceled=1` each
stop carries two flags: **`cxl`** on a stop the detour skips, and **`dtr`** on a
stop it serves instead. The cancelled range and the replacement stops are read
straight off them. Nothing is measured against a shape to decide either, which
is what the repair has to do and what it can only get approximately right.

The route endpoint supplies `Geometry`, the scheduled shape, plus `canceled` and
`detoured`: the runs of road the detour leaves and the runs it takes instead.
Nothing in the reply links the two lists, but a replacement road starts or ends
on the very coordinate the road it replaces does, so they are paired on a shared
end and on nothing else. Of 239 cancelled sections in one snapshot, 226 shared
an end exactly, and the closest a section came to one it does not replace was
261 m; the 13 left over are the lines where the STM publishes no replacement
road at all, a detour that only drops stops and keeps the scheduled shape.

Geometry is still needed for three things, and only these three:

1. **Ordering the replacement stops.** The website appends them to the end of
   its list rather than in service order, so each is projected onto the detour
   it stands on and sorted by how far along it falls.
2. **Matching each run of skipped stops to the detour that replaces it**, when a
   line has more than one, by where they fall on the trip's shape.
3. **The new shape**, made by splicing each detour into the trip's own
   `shapes.txt` geometry where it leaves the line.

Two things about those sections are not as published. A detour that moves a
terminus shares only one end with the section it replaces; the other end is the
new terminus, hundreds of metres off the line — 327 m on 97 West. Since the
section it leaves starts at the same place the shape does, it lands about a
metre inside it, and that metre of scheduled shape is dropped rather than drawn
as a spike from one terminus to the other. And a few sections — 6 of some 200 in one snapshot — are listed
against the line's direction, so every section is turned to run the way
`Geometry` does before its stops are ordered or its shape spliced in.

The flags are read against the line's scheduled stop list, so they apply to
**every route pattern of that line and direction** whose trips run today, not
only the one the website draws. A short turn over the same closed street gets
the same modification, with the stop sequences its own pattern uses.

A replacement stop is named by its ID when a trip running on the feed's dates
already calls there, and **written out as a `Stop` entity when none does** —
the temporary stops the website invents, and the handful `stops.txt` lists that
nothing serves. Which of the two a consumer needs depends on the stops its own
build of the GTFS kept, and a build that drops the stops without service is a
normal thing to do: one such build has 8,629 stops, exactly the 8,629 with
service. 97 West ends at a stop only the seasonal 711 calls at, so a consumer
holding that build had no record of it. Defining more than that is not an
option — a `Stop` entity carrying an ID the consumer already has is a
redefinition, which it is right to refuse.

### What it produces

Measured on one snapshot: 407 line directions read, 164 of them detoured, 194
`TripModifications` entities, 252 modifications and 86 temporary stops. The
STM's own feed at the same moment had 168 entities and 183 modifications.

Naming a fortnight of trips rather than a day of them is most of the feed's
size: the entities in a later snapshot name 24,502 trip IDs over the fortnight
where today alone would name 7,394.

Matching the two by the trips they name: 145 entities in both, 125 with the
same spans, 110 identical outright. 49 entities have no counterpart in the STM's
feed at all — mostly route variants it leaves out.

The two disagree most often at a terminus, and the same way every time: the STM
cancels the end stop and then appends it to its own replacement list, so the
trip still calls there. This feed writes the shorter thing — the stop is not
cancelled — which is the same service either way.

### What it cannot do

- **It cannot name a temporary stop the website does not list.** Five
  replacement stops were left out that way in that snapshot, and four of the
  STM's 168 entities describe a detour the website does not. `web/report.md`
  names both.
- **It leaves out a detour on a loop.** A trip that calls at a stop twice, as 814
  does at its terminus, can only have its predictions matched by
  `stop_sequence`. The STM's TripUpdates count stops on the schedule and a
  modification renumbers them, so every stop past the detour would get another
  stop's prediction. `web/report.md` names the patterns; the STM's TripUpdates
  still mark the stops they skip.
- **It writes the same detour for a fortnight.** The website carries no dates at
  all and says nothing about how long a detour lasts, so a run writes today's
  service date and the thirteen after it, each carrying the detours as they
  stand now. Today is written whole however much of it is past, so a trip that
  has already left is still in the feed, and the window moves at midnight rather
  than between runs. A detour lifted tomorrow stays in the feed for the rest of
  the fortnight, and one starting on Thursday is missing until the run that
  day.
  `--days 1` writes today alone. A trip running in the small hours belongs to
  the day before and is left out, so the night lines are short until the run
  that follows midnight.
- **A modification that adds stops without dropping any** needs a
  `start_stop_selector` all the same. The stop the detour leaves from is named
  as the span and put back into the replacement list where the detour passes it,
  which leaves the trip calling at it exactly as before.

### Running the website build

```bash
pip install -e ".[dev]"
python -m tmweb --verbose
```

It needs no credentials — only the static GTFS, which it shares with the repair
above and caches the same way. Output lands in `./output-web`.

| Option | What it does |
| --- | --- |
| `--service-date 20260903` | start at this date instead of today in Montreal |
| `--days 14` | how many service dates to write, counting the first |
| `--rate 5` | most requests to send a second |
| `--workers 4` | how many requests to have in flight at once |
| `--output-dir DIR` | where to write the artifacts |
| `--cache-dir DIR` | where to keep the static feed and its parsed form |

Reading all 407 line directions takes about two minutes at the default rate.

## The map report

Every repair is also drawn as a page in a PDF: the same detour shape in two
panels, the stops as the feed claims them on the left and as the shape implies
them on the right, over a basemap. It is what to send an agency, because it
shows the vehicle leaving the stops behind rather than only asserting it.

```bash
pip install -e ".[report]"
python -m tmreport --output report.pdf
```

| Option | What it does |
| --- | --- |
| `--realtime-file feed.pb` | draw a saved feed instead of fetching one |
| `--no-basemap` | skip the street tiles, which is faster and needs no network |
| `--tile-cache-dir DIR` | where downloaded tiles are kept |

Notes on the drawing:

- The basemap is Esri's grey canvas. CartoDB Positron now returns watermarked
  "API KEY REQUIRED" tiles; Esri's needs no key and reads the same way. Its
  tiles stop at zoom 16, so the code clamps to that.
- A long cancelled run gets only its end stops named. Every stop still gets a
  marker, and the page header gives the count.

## The website map report

The website feed gets a report of its own: one page per detour, with the stops
it skips and the stops it serves instead named beside the map. It is drawn from
the feed `tmweb` wrote rather than from stm.info, so it costs the website
nothing and can be run against any published copy of the feed.

```bash
pip install -e ".[report]"
python -m tmreport.web --output detours.pdf
```

| Option | What it does |
| --- | --- |
| `--feed FILE` | the feed to draw (default `output-web/tripmodifications.pb`) |
| `--metadata FILE` | the `metadata.json` beside it, which the cover reads |
| `--no-basemap` | skip the street tiles, which is faster and needs no network |
| `--tile-cache-dir DIR` | where downloaded tiles are kept |

Route patterns of the same line carrying the same detour share a page, which
brought 252 modifications down to 226 pages in one snapshot. That is still
around eight minutes of drawing, so the workflow draws it only when a dispatch
asks for it, and carries the published one forward on every other run.

### Refreshing the PDFs

On the **Actions** tab, pick **Repair and publish**, choose **Run workflow**,
and tick **Rebuild the PDF map reports**. The run redraws both from the feeds it
has just built and publishes them with the rest. The website PDF also needs that
run to have read the website, so tick **Read the STM website again** with it
unless the run falls on one of the two turns an hour that read it anyway.

## Running it yourself

Fork it, then set `STM_API_USERNAME` and `STM_API_PASSWORD` as repository
secrets under **Settings → Secrets and variables → Actions**. Scheduled
workflows are disabled on new forks; enable them on the **Actions** tab.

The credentials are the repair's, not the website build's. Without them the
repair step fails and the run stops before publishing anything.

### Operational caveats

- **The schedule is approximate.** GitHub's minimum is five minutes, and
  scheduled runs "can be delayed during periods of high load" and are
  occasionally dropped. The cron is offset from the top of the hour, which is
  when delays are worst. Do not count on exact ten-minute spacing.
- **The schedule switches itself off.** On a public repository, scheduled
  workflows are disabled automatically after 60 days with no repository
  activity. GitHub emails first. To turn it back on, open the **Actions** tab,
  pick **Repair and publish**, and choose **Enable workflow** — or call
  `PUT /repos/{owner}/{repo}/actions/workflows/{id}/enable`. The publish step
  pushes a commit on every run, which may be enough to count as activity, but
  GitHub does not promise that.
- **The website build is a guest on stm.info.** One run makes about 570
  requests, paced at 5 a second, and the workflow only lets it run at :05 and
  :35 — `tmweb.due` decides that. None of it is covered by the developer terms
  the repair runs under, so leave it slow.
- **A run that redraws the website report takes about ten minutes.** Two
  hundred-odd maps at a couple of seconds each, on top of everything else.
  Scheduled runs share one concurrency group, so the next ten-minute repair
  waits for it. That happens at most twice an hour, and only when the detours
  changed.
- **`raw.githubusercontent.com` is rate limited.** Unauthenticated requests
  fall under GitHub's 60-per-hour limit, and responses are cached for about
  five minutes. This is fine for a few consumers looking at the data. It is not
  a production feed endpoint, and running one on GitHub Actions would be the
  kind of use its terms rule out.

## Data and licence

Source data: Société de transport de Montréal (STM), licensed
[CC-BY 4.0](https://www.stm.info/en/about/developers/terms-use) — the developer
feeds for the repair, the website's own line-page API for the second feed. Both
are unofficial derived feeds, neither published nor endorsed by the STM.
Attribution will be removed at the STM's request.

The code is MIT licensed. See [LICENSE](LICENSE).
