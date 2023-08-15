### Motivation
OSM Finder comes with default categories and subcategories to make it easier for the average user to find what they’re looking for. The category names were chosen to reflect a more intuitive naming scheme compared to how they appear in OpenStreetMap data. For instance, instead of combining all streets and walking paths under the general `highway` key like they are in OpenStreetMap, OSM Finder splits them up between `roadway` and `walkway` categories. In doing so, the hope is that new users won’t spend too much time learning how data is labeled in OpenStreetMap and will be able to use OSM Finder with only a minimal learning curve.

OSM Finder was built with customization in mind. Users who need more specific or different categories and subcategories are free to create their own, and they will be automatically processed by osm2pgsql and shown on the frontend website.

### Creating Custom Categories/Subcategories
Under the directory path `osm-finder/src/assets`, there’s a file called `categories.json` which contains the full list of categories and subcategories used by OSM Finder. The file is in JSON format, where each primary key is used as the category name, and all the values in the array assigned to that key are the subcategories.

The `building` category is fairly self-explanatory. Each array item is treated as a value associated with the key in OpenStreetMap. For example, to find a map item with the user-specified category `building` and subcategory `yes`, OSM Finder will search for all ways and nodes that are tagged with the key `building` and value `yes`.

The `water_body` category is a bit different. The array for `water_body` contains full key and value strings like `natural=water` and `leisure=swimming_pool`. OSM Finder interprets these strings as the tags to be searched for and assigns the results to the category `water_body`. In other words, you can list any number of key and value pairs under `water_body` with an equals sign between them, and they will all be shown under the category `water_body`. The subcategory that OSM Finder displays is the value portion of the key and value pair. For instance, all ways and nodes that are tagged with `natural=water` will be displayed with the category `water_body` and subcategory `water`.

If a certain OpenStreetMap key has a lot of possible values and you don’t want to list every one of them, you can use the asterisk character to match all values with that key, like `natural=*`.

### Warning

One issue to be aware of when using OSM Finder’s concept of categories and subcategories is the likelihood of having multiple tags per map item in OpenStreetMap data. By categorizing map items under one particular category and subcategory, it’s assumed that those items have a “primary” tag that can be used as the category label. However, due to the way that OpenStreetMap tagging is done, it’s not always simple to identify a “primary” tag on a map item.

As an arbitrary example, [this shelter](https://www.openstreetmap.org/way/417449340) is tagged as both `building=roof` and `amenity=shelter`. With the default configuration in `categories.json`, the `building=roof` tag would be used for the category and subcategory, and the `amenity` key wouldn't be used at all. There’s nothing to stop someone from changing `categories.json` to use `amenity` as a category and `shelter` as a subcategory, but more dangerously, there’s also nothing stopping someone from using both `amenity` and `building` as a category. In the latter case, due to the database’s need to have unique primary keys for every entry, OSM Finder can only save that map item under one of the categories. When conflictions like this happen, OSM Finder does not make any guarantees for which category will be used.

Please keep this in mind when creating custom categories and subcategories.