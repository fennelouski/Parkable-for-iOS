# Parkable: Data Sources for Accessible Parking (2027 refresh)

_Research date: December 2026_

## Where the app is today

- **Purpose:** find accessible (disabled/handicap) parking spaces near a destination, then hand off to Apple Maps or Google Maps for directions.
- **Data:** none yet. `PRKDataManager -spotsNearDestination` returns three hardcoded Boston addresses after ten polling "tries". The `+` button ("submit a spot") is a placeholder that only logs a message.
- **Stack:** Objective-C, built for iOS 8/9, `CLGeocoder`, `MKPinAnnotationView`, AddressBook keys, and polling with `performSelector:afterDelay:`.

### Original demo ([video](https://www.youtube.com/shorts/jlJs5QWENng))
The 2015 demo shows the whole intended flow, all running on the dummy data:

1. **Launch:** the app opens on a full-screen map centered on the user (Boston). A bottom toolbar holds **+** (submit a spot) and **search**.
2. **Search:** a "Where would you like to go?" alert asks for an address (the demo types "Bowdoin St, Boston").
3. **Results:** the map zooms to the destination and drops pins on nearby accessible spots. Callouts show the address and spot count (e.g. "19 Myrtle St., Beacon Hill… 2 spots").
4. **Directions:** the ⓘ on a callout offers driving directions in Apple Maps or Google Maps.

The core loop is **destination → nearby accessible spots → directions**. It is still the right product shape, so the rewrite should keep it and modernize each step:
- Replace the alert with a search bar + `MKLocalSearchCompleter` autocomplete.
- Return real results from the spot API. Use annotations that show the count, van accessibility, restrictions, and when the spot was last verified.
- Add a bottom-sheet list sorted by walking distance to the destination.
- Replace the alert-based directions prompt with an `MKMapItem` hand-off or a Look Around preview.

The modernization question is mostly a data question. No single source covers accessible parking well, so the app needs a small backend that merges several sources.

## Candidate sources

### 1. OpenStreetMap (recommended base layer)
- **What it has:**
  - Lots tagged `amenity=parking` with `capacity:disabled=<n|yes|no>`.
  - Individual bays tagged `amenity=parking_space` + `parking_space=disabled`.
  - Wheelchair tags.
- **Coverage:** global. Quality is uneven, but it is strongest in Europe and in dense US cities.
- **Access:**
  - Overpass API, e.g. `nwr["amenity"="parking"]["capacity:disabled"](around:800,LAT,LON);`
  - Planet/regional extracts (Geofabrik).
  - Overture Maps, which republishes OSM-derived parking features.
- **Caveats:**
  - Public Overpass instances are not meant to back production app traffic. Run extracts into your own database, or self-host Overpass.
  - The license is ODbL: attribution is required, and share-alike applies to derived databases.
  - `capacity:disabled=yes` is ambiguous: it does not say whether a lot is restricted to permit holders.
- **Bonus:** user submissions from the app can be contributed back to OSM.
- Refs:
  - [capacity:disabled](https://wiki.openstreetmap.org/Key:capacity:disabled)
  - [parking_space=disabled](https://wiki.openstreetmap.org/wiki/Tag:parking_space%3Ddisabled)

### 2. Overture Maps Foundation
- **What it has:** monthly GeoParquet releases (Meta/Microsoft/AWS/TomTom). Parking and parking_space counts are growing in 2026 releases.
- **Changes in 2026:** schema v2.0.0. The `categories` property was dropped in favor of a `taxonomy`.
- **Best use:** an easier bulk ingest than raw OSM, which suits a backend pipeline (DuckDB → PostGIS).
- Refs: [release notes](https://docs.overturemaps.org/blog/2026/08/19/release-notes/), [schema](https://docs.overturemaps.org/schema/)

### 3. City and government open data (high-quality, local)
Many cities publish on-street accessible spaces, usually as ArcGIS FeatureServer or GeoJSON:

| Place | Dataset |
|---|---|
| Boston (the app's original test city) | [On-Street Accessible Parking map](https://boston.gov/departments/disabilities-commission/street-accessible-parking-map). Spaces get relocated, so the data can lag. |
| Washington, DC | [Accessible Parking Zones](https://catalog.data.gov/dataset/accessible-parking-zones), [National Mall](https://catalog.data.gov/dataset/accessible-parking-national-mall-vicinity) |
| San Francisco | [Accessible curb (blue zone)](https://catalog-old.data.gov/dataset/accessible-curb-blue-zone), updated about quarterly |
| Boise, ID | [ArcGIS FeatureServer](https://services1.arcgis.com/WHM6qC35aMtyAAlN/ArcGIS/rest/services/Boise_AccessibleParking/FeatureServer/layers) |
| Dublin, IE | [Accessible Parking Spaces DCC](https://data.smartdublin.ie/dataset/accessible-parking-spaces-dcc), ~500 spaces, GeoJSON/WMS |
| New Taipei, TW | [Roadside disabled parking](https://data.gov.tw/en/datasets/123552) |

- **Coverage:** these are mostly on-street. Garages and private lots are usually missing.
- **How to ingest:** write a scheduled per-city importer that normalizes each feed into one schema.
- **Standard to watch:** the [Curb Data Specification (CDS)](https://github.com/openmobilityfoundation/curb-data-specification) from the Open Mobility Foundation. Cities such as Seattle publish curb zones and rules in it. If cities adopt it, one importer could cover many of them.

### 4. Crowdsourcing (the existing "+" button)
- **Why it matters:** this was the original idea, and it is still the only way to cover parking lots that no dataset includes.
- **What a modern version should include:**
  - Photo capture of the sign or bay.
  - Count, van-accessible flag, and time and permit restrictions.
  - "Still here?" confirmations to keep data fresh.
  - Moderation.
  - Optional push back to OSM.
- **Model:** [Wheelmap](https://wiki.openstreetmap.org/wiki/Wheelmap) does exactly this for venues.

### 5. Accessibility platforms
- **[accessibility.cloud](https://sozialhelden.de/?p=5068)** (Sozialhelden, the team behind Wheelmap):
  - Aggregates accessibility data through one token-based API.
  - Its a11yJSON standard includes a `Parking` interface.
  - Worth a partnership conversation (non-profit, mission-aligned).

### 6. Google Places API (destination-level signal)
- **What it has:** Places `accessibilityOptions.wheelchairAccessibleParking`, a boolean for whether a venue has accessible parking ([iOS SDK](https://developers.google.cn/maps/documentation/places/ios-sdk/reference/swift/Structs/AccessibilityOptions)).
- **What it lacks:** exact space locations.
- **Best use:** "this destination has accessible parking", shown when no space-level data exists.
- **Also available:** Geocoding's experimental [parkingOptions](https://developers.google.com/maps/documentation/geocoding/parking-options) (parking type and difficulty).
- **Cost and terms:** paid per request, and its terms restrict caching.

### 7. Apple Maps / MapKit
- **Use for:** search, geocoding, and directions. MapKit is free for the app, and the modern APIs are `MKLocalSearch`, `MKLocalSearchCompleter`, and SwiftUI `Map`.
- **Parking gap:** Apple Maps' consumer parking feature (via SpotHero) can filter by wheelchair accessibility. I found no public MapKit API that exposes it, so don't plan on Apple for space data.

### 8. Commercial parking data (optional, paid)
- **[Parkopedia](https://apis.io/providers/parkopedia/):**
  - About 90M spaces in 90 countries.
  - Access through business sales.
- **[TomTom Parking API](https://docs.tomtom.com/parking-api/documentation/product-information/introduction):**
  - On- and off-street parking, availability refreshed about every 10 min, and prices.
  - Enterprise only. It is not in the free or pay-as-you-grow tiers.
- **HERE Parking:** only for automotive OEMs.
- **SpotHero / Arrive:** no public developer API found.
- **Verdict:** good for garage locations and real-time availability. You would have to confirm whether accessible-space attributes are included before paying.

### 9. Computer-vision discovery (future / R&D)
- **[Mapillary](https://help.mapillary.com/hc/en-us/articles/360003021312-Exploring-object-detections):**
  - Street-level imagery API with 1,500+ traffic-sign classes, including US MUTCD mapping.
  - Filtering for the disabled-parking sign class can surface candidate spaces to verify.
- **Aerial imagery detection:** the University of Washington Makeability Lab's [ASSETS 2025 paper](https://makeabilitylab.cs.washington.edu/media/publications/Hwang_WhereCanIParkUnderstandingHumanPerspectivesAndScalablyDetectingDisabilityParkingFromAerialImagery_ASSETS2025.pdf) shows scalable detection of disability parking from aerial imagery.
- **Best use:** generating candidates for crowd verification, not ground truth.

## Recommended architecture

```
 OSM/Overture extracts ─┐
 City open-data feeds ──┼─► Ingest jobs ─► PostGIS (normalized "spot" table,
 Crowd submissions ─────┤                   source, confidence, last_verified)
 Mapillary candidates ──┘                          │
                                                   ▼
                              /spots?lat&lon&radius  (thin REST API)
                                                   │
 Google Places (venue flag, on demand) ──────────► iOS app (SwiftUI + MapKit)
```

- **One schema for spots:**
  - `geometry`, `count`, `van_accessible`, `restrictions` (time/permit/fee), `on_street|lot|garage`
  - `source`, `license`, `confidence`, `last_verified_at`, `photo_url`
- **Merge rule:** deduplicate by proximity, and prefer official, then recently crowd-verified, then OSM.
- **Hosting:** Supabase (Postgres + PostGIS + auth + storage for photos) is a low-ops fit. A Cloudflare Worker or Vercel function in front of Postgres would also work.
- **Licensing:**
  - Keep `source` and `license` per row.
  - The OSM ODbL share-alike obligation applies to a merged database. Decide early whether to keep OSM-derived rows separable.

## Suggested rollout

1. **MVP:**
   - OSM/Overture import for the US.
   - Boston, DC, and SF city feeds.
   - Read-only API.
   - App rewritten in Swift/SwiftUI, replacing the dummy data.
2. **Crowd:**
   - Submit, confirm, and report-gone flows, with photos and Sign in with Apple.
   - Moderation queue.
3. **Enrich:**
   - Google Places venue flag.
   - More city importers, CDS-based where available.
4. **Discover:** Mapillary and aerial candidates fed into a verification queue.
5. **Optional:** a commercial feed if garage coverage is the main complaint.

## App-side modernization notes (relevant to data)
- **Language and deployment target:**
  - Move to Swift + SwiftUI `Map` with `Annotation`.
  - iOS 17+ minimum (iOS 18+ is reasonable for 2027).
- **Code to replace:**
  - Polling with `performSelector:afterDelay:` → async/await `URLSession`.
  - `CLGeocoder` / AddressBook keys → `MKLocalSearchCompleter` + `MKLocalSearch` and `MKMapItem`.
  - `CLLocationManager` delegate juggling → `CLLocationUpdate.liveUpdates()` with a "When In Use" request.
- **New features:**
  - Offline cache of nearby spots (SwiftData).
  - App Intents / Siri ("find accessible parking near…").
  - CarPlay parking-app entitlement.
