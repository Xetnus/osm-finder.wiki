For OSM Finder tutorials, visit the [blog](https://medium.com/@xetnus).

## General Usage
The numbers below correspond to the stages in the application. By clicking the Next button, you either progress to the next stage or the next phase of the same stage.    
1. Upload the image you want to geolocate. 
2. Choose the most appropriate linestring(s), node(s), and shape(s) from the photograph that uniquely identify the location and draw them. When drawing the shapes, you can draw in additive or subtractive mode. In additive mode, intersecting shapes will be combined into a single shape. In subtractive mode, newly drawn shapes will be used to remove areas from existing shapes if those shapes intersect on a boundary.
3. Input the category, subcategory, and tags for each line. The subcategory can be selected from the curated list or typed. Multiple tags can be entered by pressing tab. If you drew any shapes, you’ll also have the option to estimate and enter min and max areas for them.
4. Input the max distances, min distances, angles, and angle errors for each relation. 
   - Important note: all distances and angles should be entered as if the image is viewed from directly overhead. 
5. That's it! Your query should be generated and displayed automatically. 

The final step is to execute that query in a [PostgreSQL backend](https://github.com/Xetnus/osm-finder/wiki/Installing-the-Backend-(Database)). 

### Tips
The general rule is that the more objects you add to the network, the longer the query will take to execute, oftentimes on an exponential scale. Thus, you’ll want to be very selective on which map items you include in the query and should attempt to include physical features that are more uncommon over features that are somewhat common-place.

When in doubt, it's always safer to enter larger/wider parameters than you think is needed. For instance, enter an angle of 25 ± 10° instead of 25 ± 5°. Also, you should utilize the tagging feature as much as possible. Any tags you enter (e.g. bridge=yes, lanes=4) will decrease the size of the results significantly.

For more accurate results, choose a coordinate reference system that’s closer to your area of interest. For more information, see the [technical considerations page](https://github.com/Xetnus/osm-finder/wiki/Technical-Considerations).