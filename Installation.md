**Using Docker (recommended)**
We strongly recommend using Docker for running the toolkit to efficiently manage all the dependencies for different OS platforms. 


- Install Docker by [following instructions here](https://www.docker.com/get-started).
- Download the rai-toolkit [from here](https://github.com/developmentseed/rai-toolkit/archive/master.zip), and unzip this archive.
- Move to the rai-toolkit directory `cd rai-toolkit`


- Next build, the docker image. Run 
    `docker build -t rai .`


- Start the docker container by running 
    `docker run -p 4001:4001 --name rai rai`


- Now in a new terminal, run the following to work with the toolkit
    `docker exec -it rai bash`


- Finally run the following to verify that your installation is successful
    `rai-toolkit --help`


**Without using Docker** 
If you are not using Docker, there are a few things you will need to setup.


- Install Rust by [following the instructions here](https://www.rust-lang.org/learn/get-started).
- Setup PostgreSQL database. If on MacOS, use [Postgres.app](http://postgres.app/)


- Create the `rai` database
      `echo "CREATE DATABASE rai;" | psql -U postgres`


- Install dependencies by running:
    `cargo install`


- Finally, to verify the installation succeeded, run
    `cargo run -- --help`


[Next: Setting up datasets](https://github.com/developmentseed/rai-toolkit/wiki/Setting-up-datasets)