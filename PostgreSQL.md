# Install PostgreSQL 9.2 with PostGIS on Ubuntu


List packages status:

    dpkg -l geos* libgdal* postgis* postgresql*


Install PostgreSQL:

    sudo add-apt-repository ppa:pitti/postgresql
    sudo apt-get update

    sudo apt-get install postgresql-9.2 postgresql-contrib-9.2

## Install Postgis

    mkdir -p /usr/src/postgis
    cd !$

### libgeos 3.3.5

See http://trac.osgeo.org/geos/

    wget http://download.osgeo.org/geos/geos-3.3.5.tar.bz2
    tar xvjf $(basename !$)
    cd geos-*/

    ./configure
    make -j2
    sudo checkinstall --maintainer root@$(hostname) --default
    cd ..

### libgdall

    sudo apt-get install libgdal1-dev


### postgis 2.0.1

See http://postgis.refractions.net/download/

    wget http://postgis.refractions.net/download/postgis-2.0.1.tar.gz
    tar xvzf $(basename !$)
    cd postgis-*/

    ./configure
    make -j2 
    sudo checkinstall --maintainer root@$(hostname) --default
    cd ..

## Setup new user

    USERNAME=username
    PASSWD=$(uuid)
    DBNAME=$USERNAME

    sudo -u postgres psql -c "CREATE USER $USERNAME WITH PASSWORD '$PASSWD';" 
    sudo -u postgres psql -c "CREATE DATABASE $DBNAME;" 
    sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE $DBNAME TO $USERNAME;"

    echo $PASSWD

## Setup new database

Create a new database:

    DBNAME=dbname
    sudo -u postgres psql -c "CREATE DATABASE $DBNAME;"

Grant access to users:

    USERNAME=username
    sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE $DBNAME TO $USERNAME;"