# Mueller Art Run — 9 September 2026

A static site for a morning group run through the public art of Mueller, Austin: 3.69 miles
past four artworks, three of them by Dixie Friend Gay, with a 2.04 mile option that splits off
at Lake Nessy.

The site carries the route map, a cue sheet, downloadable GPX and Garmin course files, and
researched notes on every artwork and artist.

## Publishing to GitHub Pages

Everything is static — no build step, no dependencies.

1. Push this folder to a GitHub repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save. The site appears at `https://<user>.github.io/<repo>/` within a minute or two.

To preview locally, just open `index.html` in a browser — the download links resolve as
relative paths and work from the filesystem too.

## Layout

```
index.html          the entire site, self-contained apart from one Google font
routes/             GPX and Garmin TCX files, linked from the Download section
photos/             drop artwork photos here — see photos/README.md first
```

## The route files

| File | Distance | Format |
|---|---|---|
| `routes/mueller-art-run-full.gpx` | 3.69 mi | GPX with waypoints |
| `routes/mueller-art-run-full.tcx` | 3.69 mi | Garmin course, with course points |
| `routes/mueller-art-run-2mile.gpx` | 2.04 mi | GPX with waypoints |
| `routes/mueller-art-run-2mile.tcx` | 2.04 mi | Garmin course, with course points |

The TCX files validate against Garmin's TrainingCenterDatabase v2 schema and carry each
artwork as a named course point, so the stops surface as cues on a watch. Import them in
Garmin Connect under **Training & Planning → Courses → Import**.

The full route was planned in Garmin Connect and exported; the 2-mile option was generated
from it by following the course to Lake Nessy and routing home over OpenStreetMap trail data.
Distances are measured along the route geometry itself. Elevation comes from the USGS 3DEP
10-metre dataset.

## Editing the content

The page is plain HTML and CSS — edit `index.html` directly. The route map is an inline SVG
projected from OpenStreetMap data; the two route outlines are the `<path class="rt">` elements
and are toggled by the small script at the foot of the file.

## Credits and rights

Artwork research is sourced inline, section by section. All artworks remain the copyright of
their artists — **read `photos/README.md` before adding any photographs.** Map geometry is
derived from OpenStreetMap, © OpenStreetMap contributors, available under the Open Database
License.
