You’ve now completed all the necessary steps to prepare datasets. Next step is to calculate RAI values. Using the base street network or the output from the conflate step, RAI can be calculated for a given country using the following:


    rai-toolkit calc \
        <input>.geojsonld \
        --iso <country code> \
        --output results.csv


![RAI calculation progress](https://paper-attachments.dropbox.com/s_77FBFDDAC034AE4AB07392CD019D77D06EAB92B4BD1AD0710B30143749601989_1592999290962_image.png)


The results.csv will now contain RAI at the country level:

    name,covered population,uncovered population
    country,4223857.731748518,3226822.655244232

**Calculating RAI for different administrative regions in a country**

Quite often, RAI should be calculated for both the entire country and a list of arbitrary administrative regions. Arbitrary administrative regions can be calculated by padding a line delimited file of GeoJSON (MultiPolygons) to the calc module via the `--bounds` flag.


    rai-toolkit calc \
        <input>.geojsonld \
        --iso <country code> \
        --bounds <admin>.geojsonld
        --output results.csv

Note that all bounds used must have a `name` property. Admin 1 boundaries GeoJSON can be [downloaded from here](https://github.com/datasets/geo-ne-admin1/blob/master/data/admin1.geojson). 

For example, when you use `bounds` the results would look like this:

    name,covered population,uncovered population
    country,4223857.731748517,3226822.655244233
    Ñeembucú,26346.523013000493,77828.11911308288
    Caazapá,34137.65694335937,182761.90029235842
    Itapúa,219742.17530052425,411717.8949732898
    Paraguarí,90485.00468643181,204186.5984534455
    San Pedro,97251.08502998343,394752.53972587595
    Presidente Hayes,288091.0708542344,184307.1676053527


