Install Quantile extension for PostgreSQL
=========================================

Build extension from source:


    mkdir -p /usr/src/postgresql/quantile/
    cd !$
    git clone https://github.com/tvondra/quantile.git
    cd quantile
    make


Installation on PostgreSQL 9.2
------------------------------

Install extension:

    sudo cp quantile.so $(pg_config --pkglibdir)
    sudo cp quantile.control $(pg_config --sharedir)/extension/
    sudo cp sql/quantile--1.1.sql $(pg_config --sharedir)/extension/quantile--1.1.1.sql

Add extension to database:

    psql -c "CREATE EXTENSION quantile"


Installation on PostgreSQL 9.1
------------------------------

Install extension:


    sudo cp quantile.so $(pg_config --pkglibdir)
    sudo cp sql/quantile--1.1.sql $(pg_config --sharedir)/contrib/quantile--1.1.1.sql

    sudo chmod 644 $(pg_config --pkglibdir)/quantile.so
    sudo chmod 644 $(pg_config --sharedir)/contrib/quantile--1.1.1.sql

Add extension to database:

    psql < $(pg_config --sharedir)/contrib/quantile--1.1.1.sql


Test
----

    psql -c 'SELECT quantile(i, ARRAY[0.25, 0.5, 0.75]) FROM generate_series(1,1000) s(i);'

