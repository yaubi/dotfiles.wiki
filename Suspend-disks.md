    $ sudo smartctl --offlineauto=off /dev/disk/by-id/ata-TOSHIBA_DT01ACA200_9382TYPKS
    $ sudo vim /etc/hdparm.conf

    /dev/disk/by-id/ata-TOSHIBA_DT01ACA200_9382TYPKS {
        spindown_time = 60
    }

    $ export HISTFILE=/tmp/.bash_history.yoann 
