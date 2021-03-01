# Welcome to the Rando Changelog!

## 1.0 (previous release)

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

## 1.3 (current release)

* **Fix:** Fix broken IGN API, new API MAPS V2 with improved maps and details instead
* **Fix:** Fix dark mode issues with iOS 14