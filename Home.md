Welcome to the research-map wiki!
# research-map
Webmap for displaying the research of UIUC professors.

## To-Do
### Angular administrative interface
* Accept form input for project metadata
* Accept form input for data files (.shp, .json, etc.)

### Express API


## Web application technologies
### MEAN Stack
* [MongoDB](https://www.mongodb.com/) (v2) | Database
    * [Mongoose](http://mongoosejs.com/) | JavaScript interface with MongoDB
* [Express](http://expressjs.com/) (v4) | Back-end application framework
* [AngularJS](https://angularjs.org/) (v1) | Front-end application framework
* [Node.js](https://nodejs.org/) (v4.4.2) | Server platform

## Application architecture
#### Interactive web map
* [Leaflet](http://leafletjs.com/) | Web map library
    * Currently using Mapbox raster tile maps
        * Look into vector tiles (?)
        * [Map style variations](https://www.mapbox.com/developers/api/maps/)
* [AngularJS](https://angularjs.org/) interactive components
    * Instant search, filter
    * Authentication (?)

#### Administrative interface
* [AngularJS](https://angularjs.org/) single-page application (SPA)
    * Talks to Express
    * Handles views, forms, etc.
    * [wysihtml editing interface](https://www.npmjs.com/package/wysihtml)
    * [Medium Editor](https://yabwe.github.io/medium-editor/)
* [Express](http://expressjs.com/) back-end
    * Data collection
        * Shapefile to JSON/GeoJSON
        * Speadsheet (CSV) to JSON/GeoJSON (?)
    * Data storage
        * Interface with API (talks to MongoDB)
    * Authentication (?)

## Data Structures
* Researcher
    * Name
    * Email
    * Link to website profile page
    * Photo
    * Research Type(s)
    * Research Project(s)
        * Project X
            * Title
            * Abstract/Summary
            * Link to Project Page/Site
            * Visual Aids
            * Full Text Content
            * Tags
            * Location(s)
                * Location X (GeoJSON)

## Deployment
* [How to deploy your node app on Linux, 2016 edition](https://certsimple.com/blog/deploy-node-on-linux?utm_source=javascriptweekly&utm_medium=email)

## JavaScript mapping libraries
* [leaflet.js](http://leafletjs.com/)
* [Kartograph.js](http://kartograph.org/)
* [mapstraction](http://mapstraction.com/)
* [polymaps](http://polymaps.org/)

## Resources
* ["Getting MEAN"](https://www.manning.com/books/getting-mean-with-mongo-express-angular-and-node) | Full-stack web development book
* [Node.js Essential Training (Lynda.com)](http://www.lynda.com/Node-js-tutorials/Node-js-Essential-Training/417077-2.html)
* [leaflet sidebar plugin](https://github.com/turbo87/leaflet-sidebar/)
* [GEOG 585: Open Web Mapping](https://www.e-education.psu.edu/geog585/)
* [GEOG 863 - GIS Mashups for Geospatial Professionals](https://www.e-education.psu.edu/geog863/node/1776)