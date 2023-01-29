For OSM Finder tutorials, visit the [blog](https://xetnus.github.io/blog/).

## General Usage
The numbers below correspond to the stages in the application. By clicking the Next button, you either progress to the next stage or the next phase of the same stage.    
1. Upload the image you want to geolocate. 
2. Choose the most appropriate linestring(s) and node(s) from the photograph that uniquely identify the location and draw them. 
3. Input the category, subcategory, and tags for each line. The subcategory can be selected from the curated list or typed. Multiple tags can be separated with a space: `bridge=yes surface=wood junction`. 
4. Input the max distances, min distances, angles, and angle errors for each relation. 
   - Important note: all distances and angles should be entered as if the image is viewed from directly overhead. 
5. That's it! Your query should be generated and displayed automatically. 

The final step is to execute that query in a PostgreSQL backend. 

### Tips
The general rule is that the more objects you add to the network, the longer the query will take to execute, oftentimes on an exponential scale.

When in doubt, it's always safer to enter larger/wider parameters than you think is needed. For instance, enter an angle of 25 ± 10° instead of 25 ± 5°. Also, please utilize the tagging feature as much as possible. Any tags you enter (e.g. bridge=yes, lanes=4) will decrease the size of the results significantly.

### Category Support
This tool currently supports the following categories:
- **Nodes**: [building](https://wiki.openstreetmap.org/wiki/Key:building), [railway](https://wiki.openstreetmap.org/wiki/Key:railway), [power](https://wiki.openstreetmap.org/wiki/Key:power), [man_made](https://wiki.openstreetmap.org/wiki/Key:man_made) 
- **Linestrings**: walkway*, roadway*, [railway](https://wiki.openstreetmap.org/wiki/Key:railway), [power](https://wiki.openstreetmap.org/wiki/Key:power), [waterway](https://wiki.openstreetmap.org/wiki/Key:waterway), [coastline](https://wiki.openstreetmap.org/wiki/Tag:natural=coastline), [man_made](https://wiki.openstreetmap.org/wiki/Key:man_made) 

\* The walkway and roadway types effectively split the [highway](https://wiki.openstreetmap.org/wiki/Key:highway) key into two categories: one meant for roads that vehicles travel on (roadway) and the other meant for the paths that pedestrians or cyclists use (walkway). 

## Detailed Usage
Before getting into the details, let's define some terms:
- **intersecting**: linestrings that fully or partially overlap in 2D space when viewed from above (as the bird flies). For instance, a bridge that crosses over a major highway is said to *intersect* with that highway. Two linestrings only need to have one point in common to intersect.
- **disjoint**: an object (e.g., linestring, node) that does not intersect and does not have any defined angles to any other object in the network. Maximum and minimum distances may be entered for disjoint objects, but no angle or error values may be entered.
- **disjoint but directional (DBD)**: an object (e.g., linestring, node) that does not intersect with any other object, but does have defined angles to at least one other object in the network. 

The following "network" configurations are expressly supported, although other configurations will likely work:
- 1 linestring and 1 node
  - both disjoint (but you may as well use [Overpass Turbo](https://overpass-turbo.eu/))
- 2 linestrings
  - both intersecting
  - both DBD
  - both disjoint (but you may as well use [Overpass Turbo](https://overpass-turbo.eu/))
- 2 linestrings and 1 node
  - 2 intersecting linestrings and 1 disjoint node
  - 2 intersecting linestrings and 1 DBD node
  - 2 DBD linestrings and 1 disjoint node
- 3 linestrings
  - all intersecting
  - 2 intersecting and 1 DBD
  - all DBD

### Warning for DBD Linestrings
Due to technical limitations of PostgreSQL, linestrings that intersect are usually preferred over DBD linestrings. If you must enter a DBD linestring, be aware that the entire linestring will be used (as it appears in OpenStreetMap), even though the image you're trying to geolocate may only show a portion of the linestring. This will affect any angles you enter for that linestring.

To see why this is an issue, take a look at this linestring: https://www.openstreetmap.org/way/300593937. It's possible that only a fraction of the full linestring is visible in your image. However, if you draw a linestring that represents the portion that's visible to you and then enter an angle to relate it to another object, the actual angle calculated by PostgreSQL will be determined by a straight line drawn between the starting point and ending point of the linestring as it appears in OpenStreetMap. Thus, any angle you enter will likely be different to the angle that PostgreSQL calculates.

Intersecting linestrings don't have this issue because we compute a small ring around the intersection and then calculate the angle using only the sections of the linestrings that fall within that ring.