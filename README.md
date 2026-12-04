# OfflineNav — offline map, route & target-GR app for Android

Works with **no internet**. Maps are saved on the phone beforehand; position comes from GPS (satellites only) or, with GPS switched off, from the step counter + compass.

## Features
- **Map tap → coordinates**: GR (UTM/MGRS or Indian Grid), full easting/northing, Lat/Long decimal and DMS, plus distance and bearing from you.
- **Offline maps — load from files, no internet needed** (Maps tab):
  - **MBTiles** (`.mbtiles`) and **ZIP of z/x/y tiles**: copy the file to the phone (USB cable, SD card, OTG pen drive, Bluetooth), then *Import MBTiles / tile ZIP*. The file is copied into the app; large files (GBs) are fine.
  - **KMZ / KML ground overlays** (Google Earth, Garmin Custom Maps, QGIS): map images are placed automatically; point placemarks can be added as waypoints.
  - **Scanned map sheet / photo**: pick the image and type its corner coordinates (option for Everest-datum corners on older Survey of India sheets).
  - Several maps can be loaded at once, each with show/hide and transparency. Zooming beyond a map's detail level still shows it, enlarged.
  - Optional, when internet is available: download the area on screen (OpenStreetMap, OpenTopoMap, Esri imagery/topo or custom URL) and **Export** it as an `.mbtiles` file to copy to the standalone phone.
- **Route planning**: starting point by GR, waypoints by GR or by tapping the map, drag to adjust, reorder, rename, save/load routes. Each leg shows distance and magnetic + grid bearing. Navigate mode shows distance/bearing to the next waypoint and advances automatically on arrival.
- **Position**:
  - **GPS ON/OFF** button in the top bar.
  - **STEP** counter: each step moves you by your step length (Settings, or calibrate by walking a known distance) in the compass direction, or along the planned route. While a fresh GPS fix is available GPS takes priority; when GPS is off or lost, steps take over from the last position.
  - **Drag your own icon** to your actual location to correct the position (🔒 button locks it).
  - Tracking continues with the screen off (notification shown).
- **TGT tab**: takes your current position automatically (or another observer GR), distance (m/km) and bearing (degrees or mils; magnetic, grid or true; or read from the phone compass) → target GR, MGRS/UTM, Lat/Long, DMS, back bearing. Targets are saved and plotted on the map.
- **Settings**: grid system (UTM/MGRS WGS-84, or Indian Grid zones I, IIA, IIB, IIIA, IVA on Kalianpur 1975), 6/8/10-figure GR, degrees/mils, magnetic declination (auto from the phone's built-in World Magnetic Model, or manual from your map margin), step length, waypoint arrival radius, keep screen on.

### Accepted GR / coordinate input
| Type | Example |
|---|---|
| MGRS | `43R GM 1598 6720` |
| Short GR (6/8/10 fig, resolved to the 100 km square nearest your position) | `159672`, `1598 6720` |
| Full easting northing | `715980 3167205`, `43 715980 3167205`, `IIA 2743195 914398` |
| Lat/Long | `28.6139, 77.2090` or `28°36'50"N 77°12'32"E` |

## Build the APK

### Option A — GitHub (no software to install)
1. Create a new (private) repository on GitHub and upload the contents of this folder.
2. Open the **Actions** tab → *Build APK* runs automatically (or press *Run workflow*).
3. When it finishes (~5 min), open the run and download **OfflineNav-apk** → unzip → `app-release.apk`.
4. Copy to the phone and install (allow "Install unknown apps" when asked).

### Option B — Android Studio
1. Install Android Studio, *File → Open* this folder, let Gradle sync.
2. *Build → Build App Bundle(s)/APK(s) → Build APK(s)*, or press ▶ with the phone connected by USB.

## Making map files on a PC (no app internet needed)
- **QGIS** (free): load your map (GeoTIFF, scanned sheet, WMS…) → *Processing Toolbox → Raster tools → Generate XYZ tiles (MBTiles)* → choose extent and zoom levels (e.g. 10–16) → copy the `.mbtiles` to the phone.
- **Mobile Atlas Creator (MOBAC)** (free): select area and zooms → output format *MBTiles SQLite* (or *OSMdroid ZIP*) → copy to the phone.
- **Google Earth Pro**: save a placed image overlay as `.kmz`.
- GeoTIFF files: convert to MBTiles with QGIS as above.

## Notes on accuracy
- UTM/MGRS and Indian Grid formulas were verified against the PROJ library (agreement within millimetres). Indian Grid uses the standard Kalianpur 1975 → WGS 84 shift (295, 736, 257 m), good to a few metres.
- Step-based tracking drifts: calibrate your step length and correct by dragging your icon at known points.
- Phone compasses are affected by nearby metal/vehicles; for target bearings a prismatic compass is more accurate.
- Respect map providers' usage terms when downloading large areas.

## Project layout
- `app/src/main/assets/www/` — the app (HTML/JS, Leaflet). `coords.js` holds all coordinate maths.
- `app/src/main/java/com/offlinenav/app/` — Android shell: WebView, GPS, step detector, compass, declination, background tracking service.
