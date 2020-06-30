Next, we’ll walk through the steps needed to setup all the datasets required for the toolkit to function. By the end of this section, you will be just one step away from calculating the RAI of the country of your choice.

For the rai-toolkit to work, at the minimum, you need two datasets — gridded population and road network. 

**Note about file formats**

rai-toolkit relies on data being made available in standard open source formats.
* Population [data in ASCII grid format](https://en.wikipedia.org/wiki/Esri_grid). Any GIS tool can convert .tif to .asc format.
* Road network data in [Line Delimited GeoJSON format](https://geojson.org/geojson-ld/)
* To convert shapefiles to GeoJSONLD, use ogr2ogr - `ogr2ogr -t_srs 'EPSG:4326' -f 'GeoJSON' country.geojsonld custom-road-data/input.shp`
* To convert a GeoJSON to GeoJSONLD, use [geojson2ndjson](https://www.npmjs.com/package/geojson2ndjson)

**3.1 Downloading and importing population dataset**
First, let’s download and import a population dataset. We recommend using the “Gridded Population of the World” product from NASA SEDAC. Though, you could use any gridded population data like WorldPop, for example. The only requirement is to make sure the data is available in .asc format. 

**Downloading WorldPop Population Data**

- Find and download the resolution you are interested in (1k or less) from the [WorldPop](https://www.worldpop.org/project/categories?id=3) website.
- Once you have selected the resolution, choose the country of interest and the year (generally the latest year)
- On the final page click the green "Download Entire Dataset" button
- Once downloaded, the .tif file can be converted to .asc and loaded via the SEDAC import script below. Or alternatively
can be manually imported into the database following the population schema defined in the nasa import script.

```
gdal_translate -of GTiff <input>.tif <output>.asc
```

**Downloading NASA SEDAC Population data**

- Visit the [NASA SEDAC page here](https://sedac.ciesin.columbia.edu/data/set/gpw-v4-population-count-rev11/data-download).
- You will be required to create a free account. 
- On the downloads page, select 2020 for the year, ASCII for the file format, and 30 second for the resolution
![Downloading population data from NASA SEDAC](https://paper-attachments.dropbox.com/s_77FBFDDAC034AE4AB07392CD019D77D06EAB92B4BD1AD0710B30143749601989_1592916809417_image.png)

- Download the data following the link provided after the configuration
- Unzip this archive

**Copy the data into the docker container**
Since the rai-toolkit is running inside a docker container, we need to copy the population dataset into that container.


- To copy, run `docker cp population-data-folder/ rai:/`

**Import population data to the rai-toolkit**
Now that we have downloaded population data and copied it into the docker container, we can import it into the rai-toolkit database. In the rai-toolkit window, run:


    ./util/cache-nasa <path to population-data-folder-name> 


![Importing NASA SEDAC population data](https://paper-attachments.dropbox.com/s_77FBFDDAC034AE4AB07392CD019D77D06EAB92B4BD1AD0710B30143749601989_1592918018384_image.png)


This operation will take a few minutes since it’s importing global population grid into our database. You will only have to run this once.

**3.2 Configure OpenStreetMap data for a country**
Next, we need the road network data for the country we would like to calculate RAI for. As the most basic but reasonably accurate dataset, rai-toolkit works with OpenStreetMap data. You can also import a custom road network data to conflate. Importing OpenStreetMap data is not mandatory and you can skip the `./utils/cache-osm.conf` step.

**Add the country to rai-toolkit config file**
First, we need to add the country and the link to OSM data to the rai-toolkit config file. Across the toolkit, we use the [ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2).


- Open `./utils/cache-osm.conf`` in a text editor, like vim. You can run `vim ./utils/cache-osm.conf`
- If the country does not already have a download link present for it’s ISO code - Add the country and the link to download an OSM PBF. For example to add Mexico,`"mx": "https://download.geofabrik.de/north-america/mexico-latest.osm.pbf"`. You find the download link from https://download.geofabrik.de/
- Save this file.

**Automatically download and prepare OSM data**
Next, we can import the required country data from OSM


- Run `./util/cache-osm <ISO 3166-1 Alpha-2 Code>`. To import Mexico for example, run ./util/cache-osm mx
- This will download the PBF from Geofabrik, converted to a line delimited GeoJSON file to be used directly with the calculation module.

**3.3 Importing custom road network GeoJSON**
You can import custom road network geometries to be used with the rai-toolkit. Often these are in shapefile formats, but they should be converted to  Line-Delimited GeoJSON. 

**Convert shapefiles to GeoJSONLD**
You can use [ogr2ogr](https://gdal.org/programs/ogr2ogr.html) to convert a shapefile to GeoJSONLD. 


- First copy the shapefile data into the docker container. `docker cp custom-road-data/ rai:/`
- Run `ogr2ogr -t_srs 'EPSG:4326' -f 'GeoJSON' country.geojsonld custom-road-data/input.shp`
- This will create a country.geojsonld file that can be used directly with the rai-tool for calculation or conflation

