OSM Finder is composed of a frontend and a backend. The frontend provides the simple and (hopefully) intuitive web interface where the user can draw and annotate a scene in an image. Based on the user’s visual description of the scene, the frontend provides a PostgreSQL query that can be copied and pasted into the backend. The backend is what actually does the geolocating for us, based on the query that’s provided by the frontend.

To help bring some order to this Wiki, a recommended sequence of pages to read is as follows:

1. (For advanced users) [Learn how to create custom categories](https://github.com/Xetnus/osm-finder/wiki/How-to-Create-Custom-Categories)
2. [Install the Backend](https://github.com/Xetnus/osm-finder/wiki/Installing-the-Backend-(Database))
3. [Install the Frontend](https://github.com/Xetnus/osm-finder/wiki/Installing-the-Frontend-(Website)) or simply use the publicly hosted frontend [here](https://osm-finder.netlify.app/)
4. [Read over the usage instructions](https://github.com/Xetnus/osm-finder/wiki/Usage-Instructions)
5. [Understand OSM Finder’s technical limitations](https://github.com/Xetnus/osm-finder/wiki/Technical-Considerations)

For a quick demonstration of how OSM Finder can be used, read [part 1](https://medium.com/@xetnus/locating-spokane-part-1-493c35f47101) of the Locating Spokane series on the blog. 