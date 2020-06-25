1. [Getting Started](https://github.com/developmentseed/rai-toolkit/wiki/User-Manual)
2. [Installation](https://github.com/developmentseed/rai-toolkit/wiki/Installation)
3. [Setting up datasets](https://github.com/developmentseed/rai-toolkit/wiki/Setting-up-datasets)
    1. Downloading and importing population dataset
    2. Configure OpenStreetMap data for a country
    3. Importing custom shapefiles
4. [Conflating two datasets](https://github.com/developmentseed/rai-toolkit/wiki/Conflating-datasets)
5. [Calculating RAI](https://github.com/developmentseed/rai-toolkit/wiki/Calculating-RAI)
6. [Visualizing results](https://github.com/developmentseed/rai-toolkit/wiki/Visualizing-Results)
7. [Reporting issues](https://github.com/developmentseed/rai-toolkit/wiki/Reporting-Issues)

## 1. Getting Started

The RAI Toolkit is a command line utility to calculate accessibility index at a country level using road network and population datasets. The tool allows users to do analysis using OpenStreetMap data, as well as introduces several utilities to manage custom road network shapefiles.

RAI Toolkit is written in Rust programming language. It uses PostgreSQL for storing spatial data and performing analysis. The toolkit relies of Mapbox Vector Tiles for visualizing the results. 

To get started, all you need is a computer with Docker installed and some basic command-line knowledge.


[Next: Installation](https://github.com/developmentseed/rai-toolkit/wiki/Installation)