![](https://paper-attachments.dropbox.com/s_302064234A83D16BA3882E4DBBE4B9F4B4C389E729697F810813A7D5036F028C_1593014061233_Screenshot+from+2020-06-24+08-53-11.png)


rai-toolkit support conflation of two road networks based on street name and geographic proximity. To conflate two GeoJSONLD road network datasets, run:


    rai-toolkit conflate <base data>.geojsonld <osm_data>.geojsonld --iso <iso country code> --langs <iso language codes> --output <output>.geojsonld

For a country like Paraguay, this might look like:


    rai-toolkit conflate py.geojsonld py_osm.geojsonld --iso py --langs en,es --output py_out.geojsonld

By default, the conflation process searches roads within a buffer of 25 meters. To adjust this, use the `--bounds` argument. For example:

`rai-toolkit conflate` `--bounds 10` `py.geojsonld py_osm.geojsonld --iso py --langs en,es --output py_out.geojsonld`

Once this command is run, it will generate an output file that represents a more complete road network that can be used for calculating the RAI. Note that this step is optional if the user doesn’t with to combine the base data with another road network like OSM.
