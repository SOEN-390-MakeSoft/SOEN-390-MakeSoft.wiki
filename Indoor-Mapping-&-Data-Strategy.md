# Overview

The core functionality of the app relies on accurate indoor navigation. Unlike outdoor navigation, indoor mapping requires a custom data layer that handles multi-level structures and fine-grained geometry. This page outlines the research, tools, and data standards established during Sprints 1 and 2 to enable indoor map integration.

# Research

Due to indoor navigation being new to the team, a lot of research needed to be conducted in order to gain a deeper insight and better understanding of how mapping works. Research needed to be conducted into functionalities relating to display, custom navigation, tagging, compatibility, as well as connection with other libraries and technologies.

## Technology Selection

Several technologies/methods we're researched and evaluated throughout the process.  

### Map Rendering Library
The first, and obvious, obstacle was which map rendering service to use for the indoors of the buildings. Although, at first, it would seem obvious to just select the same rendering software as the outdoor renderer, this was not possible. Specifically, in this case, Google Maps was used for the outdoors which has the glaring issue that it is extremely _closed off_. It would not allow any level-filtering or camera synchronization, and on top of that Google Maps Indoors usually requires you to upload your floor plans to Google's servers and wait for them to process it. So, for this reason other options were considered such as _MapBox_, _Leaflet_ or _MapLibre_.

- **Mapbox** - This was the first choice that came to mind when thinking about open source mapping. However, since 2020, Mapbox changed its license. It is no longer fully open-source. It requires a Mapbox Access Token and charges you per "Map Load" once you pass a certain threshold. This clearly would make things complicated and we felt that the requirement for API tokens presented a potential bottleneck for an open-source Mini-Capstone project.

- **Leaflet** - This was the next option considered. From previous experience, our team knew that it was extremely easy to learn, had a massive plugin ecosystem, and a very small file size. However, when looking up more information about its mobile performance online, some potential issues were mentioned. The main concern was that it apparently struggles with performance if you have many rooms or complex shapes because it doesn't use the GPU (WebGL) as effectively as _MapLibre_. Which brought a new library to our attention: _MapLibre_.

- **MapLibre** (<u>Selected</u>) - This is the community-driven, completely free and open-source fork of _Mapbox GL_. This presented a perfect alternative to our initial choice which was _MapBox_. Right off the bat we knew it was open source so no tracking, no tokens, and no "surprise" bills. There was many recommendations to use this online and it seemed to utilize GL mapping, which should improve both the performance and the experience. So, in the end, this was our choice for a mapping library.

### Indoor Map Plugin
The next obstacle to consider was which mapping plugin to use in order to bridge between Google Maps, which was used for the outdoors, and the custom indoor layout. The main choices were _Mappedin_ SDK, _Leaflet-Indoor_ (built on top of _Leaflet_) and _map-gl-indoor_.

- **Mappedin SDK** - Based on our research this was the best option. It was very polished, had 3D-first rendering, and great documentation. However, once again, it is a proprietary, paid service. So, we ultimately opted not to go for this for the obvious reason of avoiding licensing costs and keeping our project open-source.

- **Leaflet-Indoor** - This was technically the next option considered, though not for long. Just like _Leaflet_ itself its easy to learn and use. However, there was the clear issue of us not using _Leaflet_ as our indoor mapping engine. This would be infeasible to use and, as such, we opted not to use it.

- **map-gl-indoor** (<u>Selected</u>) - When researching MapLibre, this was a regularly referenced plugin when speaking about indoor mapping. This plugin was specifically built to work with MapLibre, slotting perfectly into place for us. This plugin will automatically take care of multi-floor mapping, specialized data filtering, spatial awareness. On top of that it provides a "visual canvas" for a navigation engine to use for accurate pathing. As you can probably tell, this was the option we opted for.

### Tools for Data Preparation
The last bit of information needed was _how to feed MapLibre and map-gl-indoor the data that we have about indoor buildings_. Before diving into the specific tools used, we needed to know how the data preparation was supposed to work. From our understanding, we needed to map "walkways" and other traversable paths for the navigation algorithm to use. We also discovered that "tagging" is extremely useful for identification and can help also make our lives easier when adding specific functionalities down the line.

We had a better understanding of what should be referenced and mapped rooms, stairways, escalators, POIs, elevators, etc. We also learned that data should be referenced as a GEOJSON for geo-spatial mapping, the outline of the floor should be referenced as an SVG for interactivity/vectorizability, and, finally, the floorplan itself should be a PNG so it can be displayed nicely to a user. Based on all this we tried many tools including JavaOpenStreetMap, Figma and Inkscape.

All three of these tools seemed to work first try, and all have a specific purpose to serve.

- **JavaOpenStreetMap** - Used as the primary professional editor for digitizing indoor environments. By leveraging the PicLayer plugin, JOSM allowed us to georectify static floor plan images and trace them into precise vector geometry. It ensures our data follows the IndoorOSM tagging schema, which is the foundation for our map’s level-switching and room-search logic.

- **Figma** - Used as a specialized graphic layer to "clean up" and decorate raw floor plan PNGs. Rather than using raw architectural blueprints (which are often cluttered or unreadable), we used Figma to overlay high-contrast labels, brand-consistent colors, and user-friendly visual cues. These "decorated" assets serve as the visual reference point for both the digitization process and the end-user's mental map.

- **Inkscape** - Used as a bridge for cleaning and pre-processing raw SVG assets or floor plan exports. While JOSM handles geographic data, Inkscape was utilized to manipulate complex vector paths, simplify geometry for performance, and prepare custom icons for use as Mapbox/MapLibre symbols (e.g., custom markers for restrooms or elevators).


# Data Workflow

To transform static architectural blueprints into a dynamic, multi-layered navigation experience, we implemented a three-stage pipeline. This workflow ensures that our application maintains a high visual standard while remaining geolocatively accurate.


## Stage 1: Vectorization & Pre-processing (Inkscape)
The process begins by evaluating the source material. If a native Vector (SVG) format is unavailable, raw raster floorplans (PNG/JPG) are imported into Inkscape.

1. Trace Bitmap: We utilize the Trace Bitmap (autotrace) engine to convert pixel-based layouts into scalable vector paths.

2. Geometry Optimization: The resulting vector paths are manually "cleaned"—removing noise, simplifying complex curves into efficient lines to reduce file size, and ensuring wall boundaries are closed loops. This cleaned SVG serves as the "Master Asset" for the next two parallel paths.


## Stage 2: The Parallel Production Paths
Once the Master SVG is finalized, the workflow splits to handle two distinct requirements:

* **Path A: User Interface & "Beautification" (Figma)** - The SVG is imported into **Figma**, where it undergoes a visual overhaul. Here, we apply the project's design system: high-contrast room coloring, custom typography for labels, and accessibility-compliant iconography. The final "beautified" version is exported as a high-resolution **PNG**, providing the end-user with a clean, readable reference map that isn't cluttered by technical CAD data.

* **Path B: Geographic Intelligence (JOSM)** - Simultaneously, the SVG is brought into **JOSM** (Java OpenStreetMap Editor). This stage is where the "Map" becomes "Data" through three critical steps:
    1. **Geolocalization:** The floorplan is aligned with real-world coordinates (latitude/longitude).
    2. **Polygon Definition:** Rooms and corridors are converted into OSM-compliant polygons.
    3. **Tagging:** We apply the `indoor=room` and `level=*` tags required for the `map-gl-indoor` plugin to function.

For more details on Path B, see the [Tagging and Mapping Guidelines](#tagging-and-mapping-guidelines)


## Stage 3: Multi-Layer Integration
The final implementation utilizes a three-layer approach in the application:

1. **The GeoJSON Layer**: Handles the "invisible" logic, such as pathfinding, room search, and level-switching triggers.

2. **The PNG Layer**: Provides the primary visual background for the user, ensuring the map looks professional and "beautified."

3. **The SVG Overlay**: Used for dynamic highlights (e.g., coloring a path or a specific room during navigation) without needing to re-render the entire base map.


# Tagging and Mapping Guidelines

### **Please note that this is not the finalized guide on indoor mapping and has since been updated. The final one can be found [Here](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/wiki/Indoor-Mapping-Guide)**

## Initial Strategy (Outdated)

Tagging conventions for indoor floor plan mapping in GeoJSON format.

---

## Geometry Types

| Type | Usage |
|------|-------|
| `Point` | Doors, entrances, room labels |
| `Polygon` | Rooms, staircases, bathrooms |
| `LineString` | Corridors, steps, level outlines |

---

## Core Properties

### `level`
Floor number. Use semicolons for multi-level features.

```json
"level": "8"
"level": "1;2"
```

### `ref`
Room/feature reference number.

**Rooms:** `H-[room_number]` → `H-840`, `H-961.30`

**Stairs:** `H-stair-[level]-[number]` → `H-stair-8-1`

**Bathrooms:** `H-bath-[M/W]-[level]` → `H-bath-M-1`

**Elevators:** `H-elevator-[number]` → `H-elevator-1`

### `indoor`

| Value | Usage |
|-------|-------|
| `room` | Rooms |
| `area` | Open areas, escalators |
| `level` | Floor outline |

---

## Navigation

| Tag | Value | Usage |
|-----|-------|-------|
| `highway` | `footway` | Corridors |
| `highway` | `steps` | Stairs between floors |
| `highway` | `elevator` | Elevator shafts |
| `stairs` | `yes` | Staircase rooms |

---

## Doors & Entrances

| Tag | Values |
|-----|--------|
| `door` | `hinged`, `yes`, `no`, `elevator` |
| `entrance` | `yes`, `staircase` |

---

## Bathrooms

```json
{
    "amenity": "toilets",
    "indoor": "room",
    "level": "1",
    "ref": "H-bath-M-1",
    "male": "yes",
    "female": "no"
}
```

---

## Example Room

```json
{
    "type": "Feature",
    "properties": {
        "indoor": "room",
        "level": "8",
        "ref": "H-811"
    },
    "geometry": {
        "type": "Polygon",
        "coordinates": [...]
    }
}
```

# External References and Resources

- [map-gl-indoor GitHub Repo](https://github.com/map-gl-indoor/map-gl-indoor)

- [OSM Mapping Wiki](https://wiki.openstreetmap.org/wiki/Main_Page)

- [OSM Indoor Guidelines](https://wiki.openstreetmap.org/wiki/Simple_Indoor_Tagging)

