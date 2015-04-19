    $ sudo smartctl --offlineauto=off /dev/disk/by-id/ata-TOSHIBA_DT01ACA200_9382TYPKS
    $ sudo vim /etc/hdparm.conf

    /dev/disk/by-id/ata-ST2000DM001-1CH164_W1E5N8BN {
        spindown_time = 60
    }

    /dev/disk/by-id/ata-TOSHIBA_DT01ACA200_9382TYPKS {
        spindown_time = 60
    }

    /dev/disk/by-id/ata-ST3250410AS_5RY06PYX {
        spindown_time = 60
    }

    /dev/disk/by-id/ata-ST3250410AS_6RY5T8PL {
        spindown_time = 60
    }
