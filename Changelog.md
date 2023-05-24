# Welcome to the Rando Changelog!

## 1.0

* **Feat:** Fork from GR10 app with POIs, multiple trails 
* **Feat:** Add, remove, rename a trail and display on the map
* **Feat:** Sort trails by distance, elevation and name
* **Feat:** Trail details (distance, time, altitudes, elevations)
* **Feat:** Trail elevation graph
* **Feat:** Tiles management for a trail (download, remove)

## 1.1

* **Fix:** Fix bugs about tiles management: trying to download tiles without internet (displaying an error alert instead of displaying it has been downloaded, which was wrong) and displaying "download" instead of "delete" after deletion to let the user download tiles again
* **Feat:** Sort by date
* **Feat:** Generate and display department/country for a trail (used for filtering)
* **Feat:** Add favorites trails
* **Feat:** Filter view including OnlyDisplayed, OnlyFavs and departments/countries
* **Feat:** Brand new elevation algorithm far more accurate
* **Feat:** Add polyline previews in Trails list
* **Feat:** Add a driving directions button for a trail
* **Feat:** Add a delete trail button for a trail (with option to remove or not associated downloaded tiles)
* **Feat:** Add POIs (famous Pyrénées peaks)

## 1.2

* **Feat:** Display multiple trails on the map
* **Feat:** Pick a Color for the polyline
* **Fix:** Fix binding bugs between a trail and the trails list (e.g. when displayedOnMap/isFavorite changes must be immediately applied)
* **Fix:** Modals improvements (better UI/UX for map infos, POI info and Filter modals)

## 1.3

* **Fix:** Fix broken IGN API, new API MAPS V2 with improved vectorial maps but less details instead
* **Fix:** Fix dark mode issues with iOS 14

## 1.4 (current release)

* **Feat:** Reintroduce old IGN 25000 map, along with others (LayerView), removing useless and confusing options (offline mode, delete cache...)
* **Fix:** Fix GPX import, works now with all GPX types
* **Chore:** Migrate to Swift 5/SwiftUI 4 warnings (e.g. DocumentPicker) and UI fixes since iOS 15 (TabView not being translucent anymore)
* **Feat:** Add landscape full screen mode hiding TabView
* **Fix:** Improve UI (compass, others) on MacOS and iPadOS
* **Fix:** Remove useless and annoying bottom sheets animations
* **Fix:** Fix refreshing map bug (not rendering Trail or colors) + trail color in TrailPreview (TrailRow in TrailView) + persisting
* **Chore:** Migrate to new Swift concurrency with async await wherever it's necessary (NetworkManager, TileManager)
* **Fix:** Improve TileManager downloading status tracking with associated value enum `downloading(id)` so that progression can be recovered if we go to another trail and come back, instead of hiding it, and in this another trail UI warns about another download in progress and prevents multiple download at the same time (would be too slow)
* **Feat:** Update TilesRow UI with all states (download, downloading, other download in progress, downloaded) with appropriate iCloud SF symbols and ProgressView (native by the way, removing old custom ProgressBar), Text, and ButtonStyle enabled (download) in blue or disabled (downloading, downloaded) in green
* **Fix:** Fix bug downloading nothing if layer is not an overlay but a standard Maps mapType (standard, hybrid, flyover) instead with fallbackLayer (default == ign25 in that case), in other cases download the appropriate Tiles according to selected overlay layer
* **Chore:** Refactor broken currentLayer (global var) / selectedLayer (Binding) system with just `@Binding var selectedLayer: Layer` and UserDefaults persisted setting, tracking overlays changes to avoid maps blinking checking all overlays (MKTileOverlay and Polyline) individually (comparing arrays of polylines with custom equal methods comparing UDID and colors)

## 1.5 (next release)

* **Feat:** Add new colors to the palette
* **Fix:** Fix UI black backgrounds in lists with Split View in landscape (iPhone) or Mac/iPad and in ChartView
