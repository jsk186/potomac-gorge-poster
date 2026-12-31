# Mapping the Potomac Gorge: topobathymetric lidar, with sonar in the deep pools

*Sources, methods and checks behind the poster “The Potomac River and its Gorge”*

James Kurtz · December 2026

## Abstract

We mapped 7.5 river miles of the Potomac River, from the mouth of Difficult Run to Little Falls Dam, as one continuous riverbed and gorge surface. The map was printed as a 48 × 24 in poster at 1:8,160. The backbone is the 2019 USGS topobathymetric lidar survey (green and near-infrared channels, about 0.7 m nominal point spacing), gridded at 0.5 m. Depths are referenced to a single, gage-defined river stage: the surface the river would have at 3.00 ft on USGS gage 01646500 (Little Falls).

The lidar found no bottom over about 12 ha of the deep channel, mostly around the American Legion Bridge. We surveyed that stretch with a consumer single-beam CHIRP sonar on two days in December 2026. The sonar was corrected to the reference stage with a one-dimensional backwater model, not with the downstream gage alone. Sensor damage from a rock strike was found in the raw echo records, and every deep reading after it was excluded.

The main results:

- The deepest lidar-measured bed is 19.0 ft below the reference surface.
- The deepest accepted sonar sounding is 82.4 ft, at river mile 3.71, 0.31 mi below the bridge. The bed there lies about 34 ft below NAVD88, which is roughly below sea level.

This document records the sources, processing choices, quality checks and known limits behind every element of the map, cross-sections and longitudinal profile.

## Introduction and study area

The Potomac Gorge below Great Falls is a narrow bedrock channel with rapids, deep pools and many islands. Lidar maps its banks well, but deep and turbid water stops the green laser. This leaves gaps in exactly the deepest parts of the channel. The project combined the public lidar survey with targeted sonar to fill those gaps where the sonar reached them. It also leaves the remaining gaps visibly marked rather than interpolated.

The mapped reach and its reference frame:

| Item | Value |
| --- | --- |
| Reach | Mouth of Difficult Run (river mile 0) to just below Little Falls Dam (river mile 7.5) |
| Map frame | 10.0 km east–west, north-up (UTM grid north), top edge fixed, page grown downward for bleed |
| Horizontal reference | NAD83(2011) / UTM zone 18N, EPSG:6347, metres |
| Vertical reference | NAVD88 (EPSG:5703); heights shown in feet |
| Depth reference | River surface at 3.00 ft on USGS gage 01646500 (Little Falls) |
| Print | 48.25 × 24.25 in file (48 × 24 in trimmed + 0.125 in bleed), 28,800 × 14,475 px, 597 ppi |
| Print scale | 1 in = 207.3 m = 0.129 mi; 1:8,160 |

All processing ran in Python (PDAL, GDAL, rasterio, NumPy, SciPy, Matplotlib) on a single Android phone under a Linux container. That limit shaped several choices: block-wise rendering at about 0.4 GB of memory, and full-size output written in 512-row bands.

The figure below shows how the data sources flow into the map, the cross-sections and the longitudinal profile.

```mermaid
flowchart LR
  subgraph S[Sources]
    L["2019 topobathy lidar<br/>classes 2, 40, 41, 42"]
    G["USGS gage 01646500<br/>stage and discharge"]
    SN["Sonar, Dec 2026<br/>Deeper MAX CHIRP, 2 trips"]
    D3["3DEP 1 m relief<br/>page background"]
    NM["NHD, GNIS, OSM<br/>streams, names, outlines"]
  end
  subgraph P[Processing]
    DEM["Line QC, 0.5 m DEM<br/>false bottoms masked, voids kept"]
    WSM["Water-surface model<br/>class 42, datum = 3.00 ft on gage"]
    SF["Sonar filters<br/>stage model, rock-strike exclusion"]
  end
  subgraph O[Outputs]
    XS["Cross-sections A–J<br/>water's edge to edge"]
    LP["Longitudinal profile<br/>smoothed deep path"]
    MAP["Map, 1:8,160<br/>depth and height colour"]
  end
  L --> DEM
  L --> WSM
  G --> WSM
  G --> SF
  SN --> SF
  DEM --> XS & LP & MAP
  WSM --> XS & LP & MAP
  SF --> XS & LP & MAP
  D3 --> MAP
  NM --> MAP
```

*Figure 1 · Processing flow from sources to outputs. Lidar carries every measured height; sonar fills only the voids.*

Every measured height and depth comes from the lidar. The sonar adds depths only inside the lidar voids, after correction to the same 3.00 ft gage stage; 3DEP, NHD, GNIS and OSM supply only context.

![The finished Potomac Gorge poster](figures/fig2_poster.jpg)

*Figure 2 · The finished poster (48 × 24 in sheet, shown reduced). The map is at the top, the longitudinal profile at the left and cross-sections A–J along the bottom. Lettered circles on the map locate the sections.*

## Data sources

Six public datasets and one field sonar dataset make up the map. The lidar carries every measured height and depth in the surveyed corridor; the others supply context, names and the depths the lidar could not reach.

| Dataset | Provider | Used for | Resolution | Date |
| --- | --- | --- | --- | --- |
| 2019 Topobathy Lidar: Potomac River, MD | USGS; streamed from the NOAA Digital Coast Entwine Point Tile copy ([ept.json](https://noaa-nos-coastal-lidar-pds.s3.amazonaws.com/entwine/geoid18/9892/ept.json)); one tile from the USGS original LAZ | Land, riverbed and water-surface heights; tree cover; contours | \~0.7 m nominal spacing; \~3.3 pts/m² measured per class | Flown 24–26 Oct 2019 |
| Stage and discharge, gage 01646500 (Potomac River near Washington, DC, Little Falls Pump Station) | USGS | Depth reference; flight and sonar-day conditions | 15-min | 2019, 2026 |
| Single-beam sonar logs | Field survey, Deeper MAX CHIRP | Depths in lidar voids | \~14.5 pings/s; GPS \~1 fix/s | 5 and 12 Dec 2026 |
| 3DEP 1 m DEM | USGS (ImageServer) | Faint relief on the page outside the lidar survey | 1 m | as served 13 Dec 2026 |
| National Hydrography Dataset, High Resolution (flowlines, areas) | USGS | Stream courses; river polygon for the centreline | vector | as served Nov 2026 |
| Geographic Names Information System | USGS | Feature names (e.g. High Island, Yellow Falls, Dots Island) | points | as served Nov 2026 |
| OpenStreetMap | OSM contributors (ODbL) | Names, island outlines, canal, roads and parkways, locator inset | vector | as served Nov 2026 |

Three properties of the lidar were checked against the points themselves rather than taken from metadata:

- **Coordinate system.** The EPT header declares EPSG:6347 with NAVD88 heights in metres, so no reprojection was needed.
- **Geoid label.** The NOAA copy is labelled GEOID18 while the USGS metadata cites GEOID12B. At the shared edge of a NOAA-served and a USGS-served tile (E 315000) the two agree to a median of −0.02 m, so the label made no measurable difference.
- **Sensor.** The USGS header names a Leica Chiroptera / HawkEye system. Land returns come from scan channels 2–3 (near-infrared) and riverbed returns from channels 0–1 (green).

The survey corridor covers the river plus about 100–500 m of land on each side, not a full mile. Beyond it the page shows only the 3DEP relief.

## Lidar processing

The surface model uses ground (class 2) and bathymetric bottom (class 40) returns only. Every class code was confirmed in the points before use, and each flight line was tested against its neighbours before its water surface was trusted.

### Point classes

Classes found in the data: 1 unclassified (includes vegetation), 2 ground, 7 noise, 17 bridge deck, 18 high noise, 40 bathymetric bottom, 41 water surface, 42 derived water surface (synthetic flag set) and 45 water column.

The EPT service stores classes in the 5-bit legacy field and moves bit 32 into the synthetic flag. Classes 40, 41, 42 and 45 therefore arrive as 8, 9, 10 and 13 with the flag set; 32 was added back on every read.

### Flight lines

The reach was flown on three mornings at low, steady flow.

| Date | Time (EDT) | Lines | Gage 01646500 |
| --- | --- | --- | --- |
| 26 Oct 2019 | 10:31–10:53 | 100–605 | 3.00–3.05 ft |
| 25 Oct 2019 | 10:43–11:20 | 224–231 | 3.03–3.04 ft |
| 24 Oct 2019 | 11:37–11:40 | 213–214 | 2.94 ft |

Discharge was about 2,900–3,020 cfs (approved data). Each line’s class 42 water surface was compared with every overlapping line in cells where both had returns. Six lines read consistently off in parts of the reach; their class 40 bottom returns agreed with other lines to about 0.1 ft, so only their water surface was set aside:

| Line | Water-surface error | Where |
| --- | --- | --- |
| 227 | +2 to +3.2 ft | Tiles 120150–140150 |
| 229 | +0.6 to +3.8 ft | E 308550–309830 only (rebuilt locally) |
| 230 | −0.5 to −2.95 ft | Offutt Island to tile 110150 |
| 302 | about −4.5 ft | Little Falls pool |
| 403 | −3.7 to −3.8 ft | Tiles 130150–140150 |
| 605 | +4.0 ft | Tiles 130150–140150 |

### Gridding

Per-tile DEMs were built with PDAL’s GDAL writer (inverse-distance weighting) from classes 2 and 40. The final map uses a 0.5 m grid (IDW window 8 cells). Its footprint is forced to match a 1 m grid (window 4), so the finer grid adds detail but no new holes. Heights are smoothed with a Gaussian of 0.5 m on land and 0.7 m on the riverbed before shading.

The cell size was chosen from three tests on one tile:

- **Density.** About 3.3 points/m² for each of classes 2 and 40 (mean spacing \~0.55 m), but clumped: 22% of bed cells were empty at 1 m and 46% at 0.5 m.
- **Line-to-line coherence.** Each line was gridded alone and band-passed. Bed detail at 0.5–1 m correlated at r = 0.56–0.70 between lines, and below 0.5 m at r = 0.22. So 0.5–1 m bed detail is mostly real and finer detail mostly noise, which sets the 0.7 m bed smoothing.
- **Interpolation artefacts.** On a deep, sparse tile 66% of 0.5 m bed cells hold a class 40 point and 95% lie within 1 m of one. Bed texture does not change with distance to the nearest point, so IDW scalloping is limited to the rims of larger gaps.

### Other surface edits

- **Land gaps.** 133 small gaps on land, under buildings where only class 1 points exist, were filled from their rims.
- **Little Falls Dam.** A structure point cluster at the Maryland end was set to 53 ft NAVD88.
- **Bridges.** Bridge decks (class 17) leave a gap in the ground model. The American Legion Bridge deck (147 ft at the Virginia end to 117 ft at the Maryland end) and the Clara Barton Parkway bridge over Cabin John Creek (91 to 100.5 ft) are drawn at their class 17 heights along axes fitted to the gaps.
- **Tree cover.** Canopy share is the fraction of first returns more than 2 m above the DEM; it tints the land colour.

## Water-surface model and depth datum

Every depth on the map is the river surface at a 3.00 ft gage reading minus the bed height. That surface comes from the lidar’s own water-surface returns (class 42), not from a flat level, because the river falls about 40 ft through the reach.

### Depth datum

The current USGS Water Data page for 01646500 gives the gage datum as 37.04 ft NAVD88 ([source](https://waterdata.usgs.gov/monitoring-location/USGS-01646500/)), so 3.00 ft on the gage is 40.04 ft NAVD88 (12.204 m) at the gage. The older NWIS page for the same site still says 37.20 ft ([source](https://waterdata.usgs.gov/md/nwis/uv?site_no=01646500)); both pages were read on 30 December 2026. The lidar supports 37.04 ft. The gage read 3.00–3.05 ft during the flights, and the class 42 median in the tile at Sycamore Island, in the gage pool, is 40.03 ft. With a 37.20 ft datum it would be 40.20 ft. The river surface was therefore lowered by 0.03 ft; canal, ponds and land were not shifted. Class 41 (water surface) reads about 0.57 ft lower than class 42 in that tile, so it was not used for the level except below the dam (see below).

### Building the surface

The water-surface model (WSM) is a 5 m grid with three bands: surface height, the footprint of all water, and the footprint of the river alone. Steps:

1. Take per-cell medians of class 42 from the trusted lines (bad lines above excluded). Excluded lines still mark where water is, so their coverage does not leave a straight gap.
2. Drop cells off the local trend; in steep reaches up to 12–43% of cells per tile went.
3. Split the water into connected bodies. Rapids and the dam break the river into pieces, and each piece keeps its own surface.
4. Colour ponds and the C & O Canal by depth below their own surface, on the same colour ramp as the river.

### Local corrections

Seven local edits were made where the class 42 surface was visibly or demonstrably wrong:

| Edit | Problem | Fix | Size |
| --- | --- | --- | --- |
| Spill water | Hillside patches whose rim lay mostly more than 1 m below their own “surface” drew as deep bowls | Removed from the water footprint | 4 patches |
| Sluice split | Pool, sluice channel and basin were mixed across the dam crest | Split on the crest line; separate surfaces (pool 39.6 ft, sluice \~39→37 ft, basin \~28.6→25 ft) | Little Falls Dam |
| Below the dam | Class 42 disagreed between lines (median +2.7 ft, tails over 20 ft) where class 41 agreed within 0.6 ft | Class 41 surface, 5 m medians, 15 m median filter | Basin below the crest |
| Crescent | Water between the straight crest and the curved sluice wall was pulled toward the basin level | Own class 41 surface inside a traced outline (median 38.29 ft) | 923 cells |
| Spray spike | One line read about 7 ft higher than another in the same cells at the Virginia end below the crest | Cells over 1.5 ft above the 105 m median replaced by that median, one pass | 189 cells |
| False water | “Other water” 25+ ft above the ground beneath (Scott Run falls, a parkway deck) | Removed from the footprint | 7 patches |
| Line 229 | Surface 0.6–3.8 ft too high near cross-section C | Rebuilt from lines 227, 228, 230, 231 and class 41 | 18,925 cells, median −0.9 ft |

Whole-area and iterated versions of the spike filter were tried and rejected, because they flattened real steps at the sluice outlet and in rapids.

### Checking the surface

The surface was tested against held-out class 42 points (half of each good line’s points built a test surface; the other half checked it):

- **Pools.** The finished WSM misses held-out points by a median of 0.04–0.10 ft (95th percentile 0.14–0.29 ft).
- **Steep water** (slope over 0.4%). Median 0.02–0.27 ft, 95th percentile 0.49–1.88 ft.
- **Cell size.** Grids of 1–20 m fit equally well in pools. Wide smoothing costs far more than cell size, so the river is not smoothed over large distances.

The larger real error is line-to-line offset (2–4 ft), which held-out points from the same lines cannot reveal; that is why bad lines were removed rather than averaged in. A finer surface for steep water (15 m, slope-weighted) was tested at Stubblefield Falls. It lowered the surface by up to 2.1 ft over 4 ha but fitted spray-like points worse, and it was not adopted.

## Lidar voids and false bottoms

A void is water inside the water-surface footprint where the lidar returned no bottom. Voids are shown as voids, never filled by interpolation, because their depth is unknown except where sonar reached them.

### Where the voids are

The main void stretch starts just below Stubblefield Falls and runs past the American Legion Bridge. It contains two large voids along the deep channel (about 67,500 m² and 50,400 m²) plus about 4,800 m² with no lidar under the bridge deck. The river surface over this stretch is a flat pool (48.4 to 48.0 ft at the reference stage), so these voids are not white water. The likely cause is depth combined with turbidity, but that was not tested. Measured bed 6–15 m outside the voids is 6–7 ft deep (median) and 10–13 ft (90th percentile). Thirty small, shallow gaps along shores were judged unlikely to be deep. They are drawn in plain dark water colour, not with the “too deep” hatch.

![Void stretch around the American Legion Bridge with sonar soundings](figures/fig3_void_stretch.jpg)

*Figure 3 · The main void stretch around the American Legion Bridge, cut from the poster (north up, about 2.1 km across). Dark hatched water has no lidar bottom return. Numbers are accepted sonar soundings in feet at the 3 ft gage level. The dashed line is the longitudinal-profile path, and the white arrows mark the ends of cross-sections D and E.*

### False bottoms removed

Two patches inside the deep voids carried class 40 “bottom” points that sat high in the water column. Both were removed so they draw as void.

| Patch | Lidar evidence | Sonar evidence | Action |
| --- | --- | --- | --- |
| Mile 3.06 (E 310612–310650, N 4315531–4315552) | 422 class 40 points read 5 ft deep, within 0.6 ft of class 45 water-column points 0.3 m away; class 7 noise lies below them; intensity and return mix resemble water column | 3,172 accepted pings around it read 21–24 ft | 535 m² masked |
| Upstream edge of the American Legion Bridge (a \~10 m strip, N 4315580–4315650) | One line only (228), 0.2–0.5 pts/m² against 2–5 pts/m² on nearby real bed; sits inside a class 7 noise layer 5–10 ft down that spans the channel | Sonar at its tip reads about 78 ft against 8 ft lidar, on both trips | Density rule near the bridge: 2,811 m² masked |

The density rule blanks a river-bed cell when fewer than 4 class 2 or 40 points lie within 2 m, applied only within 60 m of the bridge deck axis. A dense strip 13–23 m upstream of the axis (about 360 points, about 4 ft deep) passes the rule and was kept; a pier footing or riprap is a possible explanation, not verified.

The same rule over the whole reach was tested and rejected. It removed 13 ha, including well-measured shallow bed and smooth deep bed in the Little Falls pool. A narrower variant, removing only sparse patches touching an existing void, behaved better but was also not adopted. One further suspect spot east of the bridge gap (lidar 2–9 ft, one flagged sonar stretch 34–66 ft) was left unchanged because no accepted sonar covers it.

### Void edges

IDW gridding fills up to four cells beyond the last points as square blocks on the UTM grid, which makes stepped edges. These edges are rounded at render time (3 m Gaussian on the mask, anti-aliased) rather than by rebuilding the DEMs.

## Sonar survey of the voids

Sonar supplied depths only inside lidar voids, and only from readings that passed four filters: settling time, river-stage correction, agreement with lidar on good bed, and sensor health. In total, 42,344 pings from two December 2026 trips were accepted. No interpolated bottom surface was built from them.

### Instrument and acquisition

The sensor was a Deeper MAX, a castable single-beam CHIRP sonar with its own satellite positioning. The manufacturer lists three beams: narrow at 675 kHz with a 7° cone, medium at 240 kHz with 20°, and wide at 100 kHz with 47°. It also lists a depth range of 5.9 in to 328 ft, up to 15 scans per second, and GPS, GLONASS, Galileo, BeiDou and QZSS reception ([source](https://deepersonar.com/pages/deeper-max-tech-specs)). Every log used the narrow 7° beam, so beam width does not differ between trips. A sonar reports the nearest bottom inside its cone, so over steep walls a wide beam reads too shallow; the narrow beam keeps that bias small. From a kayak, the sonar was mostly left to drift freely with the current and sometimes towed slowly; on 12 December it ran in bait-boat mode. Its exports give latitude, longitude, depth, temperature and time at about 14.5 pings per second, with full-precision positions about once per second. The trips were planned with a void map listing calibration zones: measured bed at least 6 m from any void, graded 10% or less, and at least 2 ft deep.

| Trip | Time (EST) | Discharge | Gage | Accepted pings |
| --- | --- | --- | --- | --- |
| 12 Dec 2026 | 11:47–14:28 (two logs) | 9,310–9,410 cfs | 3.90–3.91 ft (provisional) | 21,700 before the rock-strike filter |
| 5 Dec 2026 | 11:02–13:04 (two logs) | 7,490–7,660 cfs | 3.69–3.71 ft (provisional) | 34,285 |

### Early test logs

Five January 2026 logs over well-measured bed near Sycamore Island were used only to test the instrument. Sonar read a median 0.27 ft deeper than the lidar (interquartile range −0.03 to +0.57 ft), with a slope of 1.00, so no sound-speed scale correction was needed. One further log (17 January) read up to 1.3 times the lidar depth. That excess rose with towing speed above about 0.3 m/s; sonar tilt while pulled fast is a likely cause but was not proven. This is why each December stretch was checked against lidar.

### Cleaning

Each log was split into stretches at any GPS gap over 3 s or ping gap over 2 s. This happened often, because lifting the sonar out cuts both. Within each stretch:

- The first 15 s and the last 3 s were dropped. Readings sat 1–2 ft shallow until about 16–18 s after GPS acquisition, so the 15 s rule was kept as a minimum.
- Stretches with less than 10 s left were discarded.
- GPS jumps implying more than 3 m/s, and single-ping depth spikes, were removed.
- Each stretch was compared with lidar over good bed. A stretch was flagged suspect if more than 20% of its pings missed by over 5 ft, and flagged “lidar disagrees” if its median offset exceeded 3 ft.

### Correcting to the reference stage

The gage is about 3 river miles below the voids, and a rapid lies between them. A gage-height difference alone would therefore understate the rise at the voids. A one-dimensional standard-step backwater model was built instead:

- **Geometry.** Cross-sections every 25 m from the lidar.
- **Roughness.** Manning’s n fitted per sub-reach so the model reproduces the 2019 lidar water surface at the flight flow (RMS 0.18 ft).
- **Control.** The rapid about 1 mile below the voids runs at critical depth, which isolates the void pool from the gage pool. A ±0.2 ft change at the gage made no difference upstream.

Results:

| Trip | Rise at the void pool’s downstream end | Sensitivity | Gage rise |
| --- | --- | --- | --- |
| 12 Dec | +2.82 ft | not separately tested | +0.9 ft |
| 5 Dec | +1.9 ft | +2.1 ft with n ±20%; +1.8 to +2.1 ft with discharge ±5% | +0.7 ft |

The upper end of the pool may have risen a further 0.5–1.2 ft; this is an estimate. Each ping’s depth at the reference stage = raw depth − modelled rise at its river mile. After this correction, sonar on flat, well-measured bed reads 0.32–0.40 ft shallower than lidar on both trips. That offset was checked but not removed.

### Sensor damage from a rock strike

The raw echo records show the sonar struck rock at 13:13:04 on 12 December, about 200 m below the bridge. Before the strike, the echoes were violently striped (from 13:12:24), and there was a ping gap of 25 s.

After it, for the rest of that day:

- The bottom echo was about 20 times weaker (median peak about 200 against 4,700).
- Transducer ringing near the surface rose (samples 8–17: 638 to 1,601).
- On flat shallow bed, depth still matched the lidar (−0.23 ft after, −0.30 ft before).
- On deep, steep ground, the same spots read a median of about 7 ft deeper than before the strike.

All 1,851 pings where the two trips overlap within 5 m are from after the strike, and they read 4.7 ft deeper than 5 December. The damage, not a GPS offset between days, is the leading explanation for that difference. Decision: every 12 December ping from 13:13:04 with a raw depth of 20 ft or more was excluded (11,666 pings). So were two short windows of abnormal echoes before it. The pre-strike 12 December data agree with themselves: 29 repeat crossings at 40–100 ft, about 31 minutes apart, differ by a median of 0.85 ft.

![Echo records after the rock strike and on 5 December](figures/fig4_echoes_rock_strike.png)

*Figure 4 · Raw echo records over the same ground below the bridge: after the rock strike (top, 12 December, 13:50–13:54) and on 5 December (bottom, 12:47–12:51). Colour is echo strength, and depth is in metres. The white line is the app’s depth; the cyan dots are an untuned automatic pick, shown for comparison only. After the strike the bottom echo is much weaker.*

### GPS position

Whether the GPS positions are off by a few metres could not be settled from the lidar. The well-measured bed the tracks cross is mostly flat, and sloped bed lies at void edges, where the gridded lidar is interpolated. On steep void walls, a \~10 m position error would change depths by several feet; this remains a stated uncertainty.

### Soundings shown

Printed soundings are 2-second steady windows at least 20 ft deep, inside a lidar void. Every local maximum (deepest within 60 m, at least 12 m apart) was taken first, then the rest deepest-first at 30 m spacing. That gives 43 soundings. The 28 that fit on the map without colliding with other labels are printed, including all 9 local maxima. The deepest is 82.4 ft at 38.96845°N, 77.17387°W, recorded at 12:55 on 12 December before the strike; repeat readings there span 81.9–82.4 ft.

## River miles, cross-sections and longitudinal profile

The poster carries ten cross-sections (A–J) and one longitudinal profile. All of them are measured along a single river-mile scale, and each is drawn from the same DEM, water surface and accepted sonar as the map.

### River miles

The centreline is a least-cost path through the NHD Potomac river polygon, smoothed over 100 m. Mile 0 is the centreline point nearest the NHD mouth of Difficult Run (E 306418.7, N 4316675.0, which lies 124 m off the centreline on the Virginia bank). Smoothing over 50 m or 200 m instead moves section miles by less than 0.12 mi.

### Cross-sections

Each section runs from water’s edge to water’s edge plus 3 m. A point counts as water if it is in the river footprint, or within 3 ft of the river surface at the section centre. This drops the canal and ponds but keeps islands and side channels. Sections are drawn looking downstream (Maryland on the left), with heights in ft NAVD88 and 25× vertical exaggeration.

| Section | River mile | How the line was placed |
| --- | --- | --- |
| A | 1.0 | Through Offutt Island; pivoted about its Maryland water’s edge so it misses a void off the Virginia shore |
| B | 1.6 | Perpendicular to the smoothed river direction |
| C | 2.2 | Perpendicular |
| D | 3.2 | About 300 m above the bridge; moved 5 m downstream so both void edges sit on measured bed rather than interpolated fill |
| E | 3.7 | Below the bridge, 5° off perpendicular, about 25 m from the 82 ft sounding; sonar covers about 75% of its void |
| F | 4.7 | Perpendicular |
| G | 5.3 | Perpendicular |
| H | 6.2 | Across Sycamore Island |
| I | 6.7 | Little Falls pool, parallel to the dam crest |
| J | 6.9 | 150 m below the crest, parallel to it |

The dam crest was measured from the DEM: a straight wall 419 m long, about 38 ft high against about 30 ft on either side, running 23.6° from grid east.

**Drawing voids in sections.** Water colour runs down to the line joining the measured bed at the void’s two edges. Below it, a hatch continues down. Where sonar exists, the hatch reaches a curve (PCHIP interpolation) through sonar readings within 12 m of the line. Where no sonar exists, it stops at a shallow assumed bowl and fades out. Sonar depths are labelled on the chart. Sections whose sonar reaches below the shared baseline hang below it at the same true vertical scale, rather than being compressed.

![Cross-sections D to J](figures/fig5_cross_sections_D_J.jpg)

*Figure 5 · Cross-sections D–J from the poster, with Maryland on the left (looking downstream). Heights are in ft NAVD88 at ×25 vertical scale. D and E cross the void stretch: hatched parts lie below the lidar’s reach, dots are sonar readings within 12 m of the line, and both charts hang below the shared baseline at the same true scale.*

### Longitudinal profile

The profile follows one smoothed path near the deepest channel, not the deepest point of each section. Deepest-per-section picks jumped between channels around islands up to 48 times. The path was computed as follows:

- **Stations.** One every 25 m (484 stations, miles 0–7.50).
- **Candidates.** Wet points every 2.5 m whose surface is within 2 ft of the local river surface.
- **Optimisation.** A second-order Viterbi search maximises the sum of depths minus W × (change of heading)², with heading change in radians and W = 1,000. Each step over dry land costs 50 ft.
- **Void depths.** Inside voids the path uses the sonar median where at least 5 accepted pings lie within 8 m. Elsewhere it uses an assumed asymmetric U-shaped bottom: 30 ft deep for miles 0–2.5, 50 ft for 2.5–3, and 70 ft beyond. These assumed depths only steer the path; they are drawn as a fading hatch, not as measurements.

Four constraints were added by judgement:

- Pass Turkey Island on the Maryland side.
- Run straight toward the narrow gap under the bridge (miles 3.25–3.45).
- Avoid any pick shallower than 25 ft inside that window (a measured shoal inside the bridge void).
- Follow the channel along the Virginia shore below the dam (stations 455–483).

The resulting path turns at most 12° between stations; 17 of its points lie on sonar, between miles 2.80 and 3.84. Ticks mark where the path crosses each section. All cross within 22 ft of the section’s printed mile, except A (+38 ft) and B (+88 ft, where the path crosses the Maryland channel of Turkey Island at an angle).

![Longitudinal profile](figures/fig6_longitudinal_profile.jpg)

*Figure 6 · Longitudinal profile along the smoothed deep-channel path, in miles from Difficult Run (×65 vertical scale). Between miles 2.6 and 3.9 the hatched bottom is drawn through the sonar points (white dots), down to 82 ft. Elsewhere, fading hatch marks an assumed bowl under smaller voids.*

## Cartographic rendering

The map is a raster of shaded, depth- and height-coloured terrain, with vector type, lines and charts drawn over it at output resolution. The raster is rendered in blocks of 256 × 2048 px so memory stays near 0.4 GB at any page size. Relief-tinting and shading neighbourhoods carry an 80 m margin, so block edges leave no seams.

### Shading and colour

- **Shading.** Weighted multidirectional hillshade at 5× vertical exaggeration. On land, lights come from azimuths 320°, 0° and 40° (weights 0.25, 0.45, 0.30), plus crease darkening from height minus a 7 m smooth. Shade strength is 0.85 on land and 0.6 on water. An early version lit the page from the lower right because raster rows run down the page; this was found with a synthetic test and corrected.
- **Water colour.** Depth below the reference surface on one continuous ramp from 0 to 22 ft (pale warm aqua to deep violet-indigo). 22 ft is just deeper than the deepest lidar-measured bed (19.0 ft, checked on river-core cells).
- **Land colour.** One tan, shifted toward green by canopy share. Contours every 20 ft with 100 ft index lines, from a 4 m-smoothed surface, with small height labels.
- **Voids.** Vertical black hatch on the deepest water colour, keyed in the legend as “no lidar bottom return”. The same hatch appears on the charts.
- **Survey edge.** The lidar fades over 30 m into the background.

### Background and context

Outside the survey, the page shows USGS 3DEP 1 m relief as a faint taupe hillshade. Lidar colour is blended over it by an explicit alpha (lidar × α + background × (1 − α)). A colour-based test was used at first and darkened a rim along the edge; the explicit alpha replaced it. Where both exist, the 3DEP and lidar fine relief correlate at 0.82 (median difference +0.11 m). The background floor was lifted after a test print on photo paper came out darker than the screen.

Streams are NHD flowlines traced to the river through the lidar DEM. Each course is burned 5 m into a 2 m minimum-resampled DEM, then followed by priority-flood filling and steepest descent to the visible river. Culverts are cut where a stream meets the canal, towpath, MacArthur Boulevard or the parkways (OSM lines raised as barriers). Names come from OSM and GNIS, placed by a collision-checked label placer. Every label stays within 90° of upright, and no type is smaller than 6 pt at print size.

### Output

The full-size file is 28,800 × 14,475 px (597 ppi at 48.25 × 24.25 in, including 0.125 in bleed). Type and vectors are rendered in 512-row bands with 64-row overlaps, so strokes do not jog at band edges. The print master is a lossless LZW TIFF with an embedded sRGB profile; a JPEG copy is used for viewing. Text sits at least about 0.75 in inside the trimmed edge.

## Accuracy, validation and limitations

Measured lidar depths are consistent to about a tenth of a foot between flight lines, and the water surface to a few tenths in pools. The largest uncertainties are in the voids: sonar position on steep walls, and the bottom between soundings, which is not mapped.

| Check | Result | Basis |
| --- | --- | --- |
| Lidar heights, NOAA vs USGS copies | median −0.02 m | Shared tile edge, E 315000 |
| Riverbed, line to line | within \~0.1 ft in overlaps | Class 40 from different lines and flight days |
| Water surface, pools | median 0.04–0.10 ft; 95th pct 0.14–0.29 ft | Held-out class 42 points |
| Water surface, steep water | median 0.02–0.27 ft; 95th pct 0.49–1.88 ft | Held-out class 42 points |
| Water surface, line offsets | 2–4 ft on six lines | Removed, not averaged |
| Depth datum | 0.03 ft shift; gage 3.00–3.05 ft during flights | USGS approved data |
| Sonar vs lidar, test logs (Jan 2026) | +0.27 ft median, slope 1.00 | Well-measured bed, Sycamore Island |
| Sonar vs lidar, December trips | 0.32–0.40 ft shallower after stage model | Flat good bed |
| Sonar stage model | ±0.2 ft for n ±20% or discharge ±5% | Model sensitivity runs |
| Sonar repeatability, pre-strike 12 Dec | median 0.85 ft at 40–100 ft | 29 repeat crossings |
| Lidar accuracy, as published | topographic RMSEz 3.9 cm (±7.6 cm at 95%); bathymetric RMSEz 8.4 cm (±16.5 cm at 95%); horizontal ±82.8 cm at 95% (six checkpoints only) | Vendor accuracy report, NOAA InPort record 70734 |

### Known limitations

- **Void bottoms.** Between soundings the bed is unknown. Hatching and the profile’s assumed bowls show that the bottom lies deeper than the lidar reached; their shapes are not measurements.
- **Sonar position.** GPS error on steep walls could change depths by several feet; it could not be measured from the lidar. The 7° beam angle is the manufacturer’s nominal value.
- **Sensor damage.** Deep readings after the 12 December strike were excluded. Readings before it are trusted, but the onset of degradation is inferred from the echoes only.
- **Lidar artefacts.** Two false-bottom patches were removed on lidar and sonar evidence. Other sparse class 40 patches may remain where no sonar exists.
- **Unverified details.** The west tip of the dam crescent (surface 35.2–35.7 ft from about 200 returns) and the dense strip just upstream of the bridge axis.
- **Text claims.** Geological wording on the poster (Fall Line, rock type) is descriptive and was not checked against a geologic map.
- **Time.** Lidar is from October 2019, sonar from December 2026. Bed change between them is not assessed.

## Author contributions and use of AI

James Kurtz planned the project, collected the sonar soundings, directed the processing and the cartographic design, chose between alternatives and checked the results. The processing and rendering code, and the first drafts of this document, were written with Claude Code (Anthropic) under his direction. "We" in this document refers to that work.

## License

The poster, map images and this text are © 2026 James Kurtz and licensed under CC BY-NC 4.0; commercial use, including selling prints, needs permission from the author. Source data keep their own terms (USGS: public domain; OpenStreetMap: ODbL). The map is not for navigation.

## Data availability and references

All source data are public except the sonar logs, which are held by the author. The processing and rendering code is not published; it is held by the author and can be shared on request. A QR code on the poster links to the project website, where this document is published. Intermediate rasters and the accepted-ping files are kept in the project archive and can be shared on request.

### Datasets

1. U.S. Geological Survey. *2019 USGS Topobathy Lidar: Potomac River, MD.* Collected 21–26 October 2019 by Dewberry, with IIC Technologies as subcontractor; NAD83(2011) UTM zone 18N, NAVD88 (GEOID12B), nominal pulse spacing 0.7 m. Distributed by the NOAA Office for Coastal Management (Digital Coast dataset 9892). Metadata: OCM Partners (2026), InPort item 70734 ([source](https://www.fisheries.noaa.gov/inport/item/70734)). The point cloud was read from the Entwine Point Tile copy ([ept.json](https://noaa-nos-coastal-lidar-pds.s3.amazonaws.com/entwine/geoid18/9892/ept.json)) in November–December 2026. No DOI is published.
2. U.S. Geological Survey. *2019 USGS Topobathy Lidar DEM: Potomac River, MD.* 1 m TIN DEM from classes 2 and 40. Metadata: OCM Partners (2026), InPort item 79625 ([source](https://www.fisheries.noaa.gov/inport/item/79625)). Consulted for its class choice only; the map uses its own 0.5 m grid.
3. U.S. Geological Survey. *Monitoring location 01646500, Potomac River near Wash, DC Little Falls Pump Sta.* Instantaneous gage height and discharge: approved data for 2019, provisional for 2026 ([source](https://waterdata.usgs.gov/monitoring-location/USGS-01646500/)).
4. U.S. Geological Survey. *3D Elevation Program (3DEP), 1 m DEM.* ImageServer export, accessed 13 December 2026 ([source](https://www.usgs.gov/3d-elevation-program)).
5. U.S. Geological Survey. *National Hydrography Dataset, High Resolution.* Flowlines (MapServer layer 6) and areas from hydro.nationalmap.gov, accessed November 2026. USGS retired the NHD on 1 October 2023; it is no longer maintained, and its successor is the 3D Hydrography Program ([source](https://www.usgs.gov/national-hydrography/national-hydrography-dataset)).
6. U.S. Board on Geographic Names and U.S. Geological Survey. *Geographic Names Information System (GNIS), domestic names.* Accessed November–December 2026 ([source](https://www.usgs.gov/us-board-on-geographic-names/domestic-names)).
7. OpenStreetMap contributors. *OpenStreetMap.* Data under the Open Database License (ODbL), accessed November 2026 ([source](https://www.openstreetmap.org/copyright)).
8. Deeper. *Deeper MAX technical specifications.* Manufacturer web page, read 30 December 2026 ([source](https://deepersonar.com/pages/deeper-max-tech-specs)).

### Software

PDAL, GDAL, rasterio, pyproj, NumPy, SciPy and Matplotlib (Python 3.12). Fonts: Source Serif 4 and Source Sans 3 (SIL Open Font License).
