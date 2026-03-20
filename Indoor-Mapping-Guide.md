# Overview
 
This guide documents the full workflow for mapping a building floor for indoor navigation using Inkscape and JOSM. It is based on the Hall Building (H) at Concordia University as a reference, but applies to any building.
 
---
 
## Table of Contents
 
1. [Prerequisites](#prerequisites)
   - [Required JOSM Plugins](#required-josm-plugins)
2. [Naming Conventions](#naming-conventions)
3. [Workflow](#workflow)
   - [Step 0 — Prepare the Floor Plan SVG](#step-0--prepare-the-floor-plan-svg)
   - [Step 1 — Map Pathways in Inkscape](#step-1--map-pathways-in-inkscape)
   - [Step 2 — Set Up Layers in JOSM](#step-2--set-up-layers-in-josm)
   - [Step 3 — Tag the Pathways Layer](#step-3--tag-the-pathways-layer)
   - [Step 4 — Tag the Room Layout Layer](#step-4--tag-the-room-layout-layer)
   - [Step 5 — Merge Layers and Add Intersection Nodes](#step-5--merge-layers-and-add-intersection-nodes)
   - [Step 6 — Add Doors](#step-6--add-doors)
   - [Step 7 — Connect Multiple Floors](#step-7--connect-multiple-floors)
     - [7a — Staircase Connections](#7a--staircase-connections)
     - [7b — Elevator Connections](#7b--elevator-connections)
     - [7c — Escalator Connections](#7c--escalator-connections)
     - [7d — Staircase Entrance Nodes](#7d--staircase-entrance-nodes)
     - [Summary: Which Tag Goes Where](#summary-which-tag-goes-where)
     - [Hall Building: Vertical Connection Map](#hall-building-vertical-connection-map)
4. [Reference: Hall Building](#reference-hall-building)
   - [Mapped Floors Summary](#mapped-floors-summary)
   - [Multi-Floor Access](#multi-floor-access)
5. [Checklist](#checklist)
 
---
 
## Prerequisites
 
Before starting, ensure you have the following tools installed and configured:
 
| Tool | Purpose | Install |
|---|---|---|
| **Inkscape** | Drawing and editing floor plan SVGs | [inkscape.org](https://inkscape.org) |
| **JOSM** | OpenStreetMap editor for tagging and exporting GeoJSON | [josm.openstreetmap.de](https://josm.openstreetmap.de) |
 
### Required JOSM Plugins
 
Install the following via **Edit → Preferences → Plugins**:
 
- `importvec` — imports SVG vector files directly into JOSM as map data
- `utilsplugin2` — provides extra utilities such as adding nodes at intersections (used in Step 5)
 
---
 
## Naming Conventions
 
All `ref` tags follow a consistent format: `[BUILDING_INITIAL-TYPE-IDENTIFIERS]`
 
For the Hall Building, the building initial is **H**.
 
| Feature Type | ref Format | Example |
|---|---|---|
| Room | `H-[ROOM_NUMBER]` | `H-843` |
| Staircase | `H-stair-[FLOOR]-[ID]` | `H-stair-8-1` |
| Elevator | `H-elevator-[FLOOR]` | `H-elevator-1` |
| Escalator | `H-escalator-[ID]` | `H-escalator-1` |
| Bathroom (M) | `H-bath-M-[FLOOR]` | `H-bath-M-8` |
| Bathroom (W) | `H-bath-W-[FLOOR]` | `H-bath-W-9` |
| Bathroom (M/W) | `H-bath-W/M-[FLOOR]` | `H-bath-W/M-2` |
| Water Fountain | `H-water-[FLOOR]-[ID]` | `H-water-8-01` |
 
For multi-floor features (stairs, elevators, escalators), the `level` tag lists all accessible floors separated by semicolons, e.g. `level=1;2;8;9`.
 
---
 
## Workflow
 
### Step 0 — Prepare the Floor Plan SVG
 
If no SVG floor plan exists yet, take the PNG floor plan and trace the skeleton of the floor in Inkscape — meaning all room outlines and corridor shapes. Save it as an SVG before proceeding.
 
---
 
### Step 1 — Map Pathways in Inkscape
 
Open the floor plan SVG in Inkscape and draw all pedestrian paths through corridors. Every room must have a path that:
 
1. Runs through the main corridor.
2. Branches off the corridor toward the room's entrance.
3. Terminates at a node at the **center of the room**.
 
Save this as a separate SVG file (e.g. `floor8_paths.svg`) so it can be imported independently into JOSM.
 
---
 
### Step 2 — Set Up Layers in JOSM
 
Open JOSM and prepare three separate layers:
 
1. **Building layer** — download the existing building outline from OpenStreetMap (use the area around the building).
2. **Room layout layer** — import the SVG floor plan (the room polygons).
3. **Pathways layer** — import the pathways SVG you created in Inkscape.
 
> Use **File → Import** to bring in each SVG. Keep them as separate layers to tag them independently before merging.
 
---
 
### Step 3 — Tag the Pathways Layer
 
Select the pathways layer. Tag features as follows:
 
#### All Pathway Lines
Select all pathways (`Ctrl + F`, then search `type:way`) and apply:
 
```
highway = footway
level   = [FLOOR_NUMBER]
```
 
> For Hall Building floor 8, use `level=8`.
 
#### Room Centre Nodes
 
```
level = [FLOOR_NUMBER]
ref   = [BUILDING_INITIAL-ROOM_NUMBER]
```
 
#### Staircase Nodes
 
```
ref   = [BUILDING_INITIAL-stair-FLOOR_NUMBER-ID_NUM]
level = [ALL_ACCESSIBLE_FLOORS]
highway = steps
```
 
> Example for Hall Building: `ref=H-stair-8-1`, `level=1;2;8;9`

> Note that for emergency exit staircases `access=emergency` should be added
 
#### Elevator Nodes
 
```
highway = elevator
level   = [ALL_ACCESSIBLE_FLOORS]
ref     = [BUILDING_INITIAL-elevator-FLOOR_NUMBER]
```
 
> Example: `ref=H-elevator-1`, `level=1;2;8;9`
 
#### Escalator Nodes
 
```
highway = steps
conveying = yes
level   = [ACCESSIBLE_FLOORS]
ref     = [BUILDING_INITIAL-escalator-ID]
```
 
> Example: `ref=H-escalator-1`, `level=1;2`
 
#### Bathroom Nodes
 
```
level = [FLOOR_NUMBER]
ref   = [BUILDING_INITIAL-bath-GENDER_INITIAL-FLOOR_NUM]
```
 
> Gender initials: `M` (men's), `W` (women's), or `W/M` (gender-neutral / shared).
> Example: `ref=H-bath-W-8`, `level=8`
 
#### Water Fountain Nodes
 
```
amenity = drinking_water
indoor  = yes
level   = [FLOOR_NUMBER]
ref     = [BUILDING_INITIAL-water-FLOOR_NUM-ID]
name    = Water Fountain
```
 
> Example: `ref=H-water-8-01`, `level=8`
 
---
 
### Step 4 — Tag the Room Layout Layer
 
Switch to the room layout layer. Tag room polygons as follows:
 
#### Regular Rooms / Classrooms
 
```
indoor = room
ref    = [BUILDING_INITIAL-ROOM_NUMBER]
level = [FLOOR_NUMBER]
```
 
#### Staircases
 
```
indoor = room
stairs = yes
ref    = [BUILDING_INITIAL-stair-FLOOR_NUMBER-ID_NUM]
level = [ALL_ACCESSIBLE_FLOORS]
```
 
#### Elevators
 
```
indoor = room
level  = [ALL_ACCESSIBLE_FLOORS]
ref    = [BUILDING_INITIAL-elevator-FLOOR_NUMBER]
```
 
#### Escalators
 
```
indoor   = area
stairs   = yes
conveying = yes
level    = [ACCESSIBLE_FLOORS]
ref      = [BUILDING_INITIAL-escalator-ID]
```
 
#### Bathrooms
 
```
indoor  = room
amenity = toilets
level   = [FLOOR_NUMBER]
ref     = [BUILDING_INITIAL-bath-GENDER_INITIAL-FLOOR_NUM]
```
 
Add `female=yes` / `male=no` for women's bathrooms, and `male=yes` / `female=no` for men's bathrooms.
 
---
 
### Step 5 — Merge Layers and Add Intersection Nodes
 
1. Merge all layers into one (**Layers panel → right-click → Merge**).
2. Select all (`Ctrl + A`).
3. Add nodes at all intersections using **More tools → Add nodes at intersections** (`Shift + I`).
 
This ensures that pathway lines and room boundaries share nodes at every crossing point, which is required for correct indoor routing.
 
---
 
### Step 6 — Add Doors
 
After merging, place door nodes at every boundary crossing between a room/facility and a pathway. Tag them based on the type of transition:
 
#### Room ↔ Pathway and Bathroom ↔ Pathway
 
```
door = hinged
```
 
#### Staircase ↔ Pathway and Elevator ↔ Pathway
 
```
door = staircase
```
 
> Only add doors where they physically exist. Not every room boundary needs one — use judgment based on the floor plan.
 
---
 
### Step 7 — Connect Multiple Floors
 
Once individual floors are mapped and tagged, vertical connections between floors must be explicitly represented so that routing can traverse them. This requires both **connector geometry** (LineStrings spanning floors) and correctly **shared nodes** between the per-floor pathway networks.
 
#### The Core Principle
 
A router has no way of knowing that the staircase node on floor 8 and the staircase node on floor 9 are the same physical staircase unless they are either the **same node** or connected by an explicit inter-floor path segment. The approach used in the Hall Building GeoJSON is to draw short `highway=steps` or `highway=elevator` LineStrings whose `level` tag spans both floors, and to ensure those lines share endpoint nodes with the floor-level pathway networks on each floor they connect.
 
#### 7a — Staircase Connections
 
For each staircase, add a LineString connecting the pathway node on the lower floor to the pathway node on the upper floor. Tag it:
 
```
highway = steps
level   = [LOWER_FLOOR];[UPPER_FLOOR]
```
 
> Example for Hall Building stairs between floors 8 and 9:
> `highway=steps`, `level=8;9`
 
If the staircase spans more than two floors (e.g. a fire stair running floors 1–9), the `level` tag should list all floors it passes through: `level=1;2;8;9`.
 
The endpoint nodes of this LineString **must be the same nodes** already placed as staircase pathway nodes on each respective floor. Do not create duplicate nodes — snap to the existing ones.
 
For staircases where no physical door separates the corridor from the stairwell (common in open stairwells), tag the transition node:
 
```
door = no
```
 
> This is the pattern used for all `H-stair-2-*`, `H-stair-8-*`, and `H-stair-9-*` nodes in the Hall Building GeoJSON.
 
#### 7b — Elevator Connections
 
The Hall Building has a single elevator that serves all four mapped floors (1, 2, 8, 9). However, because the floor plan SVGs for floors 1/2 and floors 8/9 were mapped separately and their geometries don't spatially align, the elevator cannot be represented as a single room polygon spanning all floors. Instead it is split into two polygons — one for each aligned pair — and connected by a bridging LineString.
 
**Room polygons (one per aligned floor-plan group):**
 
```
# Floors 1/2 group
indoor = room
level  = 1;2
ref    = H-elevator-1
 
# Floors 8/9 group
indoor = room
level  = 8;9
ref    = H-elevator-8
```
 
**Pathway nodes (one per group, carrying the full floor range):**
 
```
highway = elevator
level   = 1;2;8;9
ref     = H-elevator-1   (or H-elevator-8)
```
 
Both pathway nodes declare `level=1;2;8;9` so the router knows the elevator is reachable on all four floors. The `ref` just identifies which physical geometry group the node belongs to.
 
**Bridging LineString (connects the two misaligned groups):**
 
Because the two floor-plan groups don't share geometry, add a `highway=elevator` LineString spanning the gap between them:
 
```
highway = elevator
level   = 2;8
```
 
This line runs from the elevator pathway node in the floors-1/2 group to the elevator pathway node in the floors-8/9 group. It has no physical meaning (there is no floor "between" 2 and 8) — it is purely a routing bridge. The `level=2;8` tells the router that this segment connects those two levels.
 
**Corridor stubs and door nodes:**
 
At the point where the elevator opens onto each floor's corridor, place a door node:
 
```
door      = elevator
repeat_on = 1;2;8;9
level     = 1
```
 
The short footway leading from the corridor to the elevator door can similarly use `repeat_on` if the stub geometry is identical across floors:
 
```
highway   = footway
level     = 1
repeat_on = 1;2;8;9
```
 
For floors where the geometry differs (e.g. the floor-8/9 group), add a separate door node:
 
```
door      = elevator
level     = 8
repeat_on = 9
```
 
> **In short:** use two room polygons + two pathway nodes + one bridging LineString whenever a single elevator's floor plans were mapped in non-overlapping groups. The bridging LineString at `level=2;8` is the key — without it, the router sees two disconnected elevator stubs with no path between them.
 
#### 7c — Escalator Connections
 
Escalators connect exactly two adjacent floors. Add a LineString between the escalator area polygons on each floor:
 
```
highway   = steps
conveying = yes
level     = [LOWER_FLOOR];[UPPER_FLOOR]
```
 
Escalators are often one-directional. Tag the direction using:
 
```
oneway = yes    (upward, in the direction the way is drawn)
oneway = -1     (downward, against the direction the way is drawn)
```
 
> The Hall Building has paired escalators running in opposite directions between floors 1↔2 (`H-escalator-1` going up, `H-escalator-2` going down) and between floors 8↔9 (`H-escalator-8`). The GeoJSON uses `oneway=yes` and `oneway=-1` accordingly.
 
#### 7d — Staircase Entrance Nodes
 
At the point where a corridor pathway enters a stairwell (i.e. the door at the stairwell boundary), tag the node:
 
```
door     = yes
entrance = staircase
```
 
This differs from the `door=staircase` tag used on internal pathway-to-staircase crossings within a single floor. The `entrance=staircase` tag marks the physical threshold between the corridor and the stairwell volume.
 
#### Summary: Which Tag Goes Where
 
| Connection Type | Geometry | Key Tags |
|---|---|---|
| Stair between two floors | LineString | `highway=steps`, `level=A;B` |
| Stair (no door to corridor) | Node at boundary | `door=no` |
| Stair (door to corridor) | Node at boundary | `door=yes`, `entrance=staircase` |
| Elevator room polygon (aligned floor group) | Polygon | `indoor=room`, `level=A;B`, `ref=...` |
| Elevator pathway node | Point | `highway=elevator`, `level=[ALL_FLOORS]`, `ref=...` |
| Elevator bridge (misaligned floor plans) | LineString | `highway=elevator`, `level=A;B` |
| Elevator corridor threshold | Node | `door=elevator`, `repeat_on=[ALL_FLOORS]` |
| Escalator between two floors | LineString | `highway=steps`, `conveying=yes`, `level=A;B`, `oneway=yes` or `oneway=-1` |
| Repeated corridor stub | LineString | `highway=footway`, `level=[BASE]`, `repeat_on=[ALL_FLOORS]` |
 
#### Hall Building: Vertical Connection Map
 
```
Floor 9 ──── H-stair-9-1..4
             H-escalator-8 (↕)     } steps/escalator level=8;9
             elevator (room H-elevator-8, level=8;9)
                │
                │  elevator bridge LineString  level=2;8
                │  (floor plans didn't align — routing bridge only)
                │
Floor 8 ──── H-stair-8-1..4
             H-escalator-8 (↕)
             elevator (room H-elevator-8, level=8;9)
                │
                │  steps level=2;8  (and level=2;8;9 for some shafts)
                │
Floor 2 ──── H-stair-2-1..4
             H-escalator-1 (↑), H-escalator-2 (↓), H-escalator-4
             elevator (room H-elevator-1, level=1;2)
                │
                │  steps level=1;2
                │
Floor 1 ──── H-stair-1-2..4
             H-escalator-1..4
             elevator (room H-elevator-1, level=1;2)
                │
                │  steps level=-1;1  (underground access)
                │
Floor -1 ─── H-escalator-3
```
 
> Note: There is one elevator serving all four floors. It is represented as two separate room polygons (`H-elevator-1` for floors 1/2, `H-elevator-8` for floors 8/9) because the two floor plan SVGs were mapped independently and don't align geometrically. The `highway=elevator` LineString at `level=2;8` is the routing bridge between them. The floor numbering jump from 2 to 8 is real — Hall Building's upper floors start at 8.
 
---
 
## Reference: Hall Building
 
The Hall Building GeoJSON covers the following floors: **1, 2, 8, 9** (plus underground levels -1 and -2 for some features).
 
### Mapped Floors Summary
 
| Floor | Rooms | Bathrooms | Stairs | Elevators | Escalators | Water Fountains |
|---|---|---|---|---|---|---|
| 1 | H-109 to H-199 range | H-bath-M-1, H-bath-W-1 | H-stair-1-2 to H-stair-1-4 | H-elevator-1 | H-escalator-1 to H-escalator-4 | H-water-1-01 |
| 2 | H-205 to H-290 range | H-bath-M-2-1, H-bath-M-2-2, H-bath-W-2-1, H-bath-W-2-2 | H-stair-2-1 to H-stair-2-4 | H-elevator-1 | H-escalator-1, H-escalator-2, H-escalator-4 | H-water-2-01 |
| 8 | H-801 to H-892 range | H-bath-M-8, H-bath-W-8 | H-stair-8-1 to H-stair-8-4 | H-elevator-8 | H-escalator-8 | H-water-8-01, H-water-8-02 |
| 9 | H-901 to H-992 range | H-bath-M-9, H-bath-W-9 | H-stair-9-1 to H-stair-9-4 | H-elevator-8 | H-escalator-8 | H-water-9-01 to H-water-9-03 |
 
### Multi-Floor Access
 
The elevator (`H-elevator-1` and `H-elevator-8`) serves all four mapped floors: `level=1;2;8;9`.
 
Staircases on floors 1 and 2 use `level=1;2;8;9` where they provide access across the full building. Escalators connect adjacent floors only (e.g. `level=1;2` or `level=8;9`).
 
---
 
## Checklist
 
Use this checklist before exporting a completed floor:
 
- [ ] All room polygons tagged with `indoor=room` and correct `ref`
- [ ] All pathway lines tagged with `highway=footway` and correct `level`
- [ ] All room centre nodes tagged with `level` and `ref`
- [ ] Staircases tagged with `stairs=yes` on both room polygon and pathway node
- [ ] Elevators tagged with `highway=elevator` on pathway node
- [ ] Escalators tagged with `conveying=yes` and `stairs=yes`
- [ ] Bathrooms tagged with `amenity=toilets` and correct `female`/`male` values
- [ ] Water fountains tagged with `amenity=drinking_water`
- [ ] Nodes added at all intersections (`Shift + I`)
- [ ] Doors placed at all room–pathway and staircase–pathway crossings
- [ ] `level` values use semicolon-separated integers for multi-floor features (e.g. `1;2;8;9`)
- [ ] Inter-floor stair LineStrings added with `highway=steps` and `level=A;B`
- [ ] Inter-floor elevator LineStrings added with `highway=elevator` and `level=A;B`
- [ ] Inter-floor escalator LineStrings added with `highway=steps`, `conveying=yes`, and correct `oneway` direction
- [ ] Stairwell entrance nodes tagged with `door=yes` + `entrance=staircase` (or `door=no` for open stairwells)
- [ ] Elevator threshold nodes tagged with `door=elevator`
- [ ] All inter-floor LineString endpoints snapped to existing floor-level pathway nodes (no duplicate nodes)
- [ ] `repeat_on` used for elevator corridor stubs that are identical across floors
- [ ] GeoJSON exported and cross-referenced against existing file for missing or outdated entries