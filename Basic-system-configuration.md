# Basic system configuration

**The following commands are to be run as `root`.**

    sudo su -

## Version control configuration files

Setup git for `root`:

    git config --global user.email "${USER}@${HOSTNAME}"
    git config --global user.name "${USER}"

Create initial commit for `/etc/`:

    cd /etc
    git init
    git add --all
    git commit --message='' --allow-empty-message --allow-empty
    cd -

Create initial commit for `/usr/local/etc/`:

    cd /usr/local/etc
    git init
    git add --all
    git commit --message='' --allow-empty-message --allow-empty
    cd -

Save configuration changes every day:

    cat << 'EOF' > /etc/cron.d/versioning
    0 0 * * * root cd /etc/ && (git add --all . && git commit --message='' --allow-empty-message) 1>/dev/null 2>&1 || true
    0 0 * * * root cd /usr/local/etc/ && (git add --all . && git commit --message='' --allow-empty-message) 1>/dev/null 2>&1 || true
    EOF

## Disable Mot-Of-The-Day showing at login

    sed -i 's/^\(.*pam_motd.so.*\)$/#\1/' /etc/pam.d/sshd
    mv /etc/motd /etc/motd.bkp 2>/dev/null

## Disable additional ttys (optional)

    sed -i 's/^ACTIVE_CONSOLES="\/dev\/tty\[1-6\]"/ACTIVE_CONSOLES="\/dev\/tty1"/' /etc/default/console-setup

## Set locales to `en_US.UTF-8`

    echo -e 'LANG=en_US.UTF-8\nLC_ALL=en_US.UTF-8' | tee /etc/default/locale
    locale-gen fr_FR fr_FR.UTF-8
    update-locale

## Set timezone to `Europe/Paris`

    echo "Europe/Paris" > /etc/timezone
    dpkg-reconfigure --frontend noninteractive tzdata

## Sync date and time

    apt-get install --yes ntp
    sed -i 's/\t\tlock_ntpdate/\t\tntpdate ntp.ubuntu.com \&\& hwclock --systohc  \# for supended virtual machine\n\t\tlock_ntpdate/' /etc/init.d/ntp
    echo '/usr/sbin/ntpdate ntp.ubuntu.com' | tee /etc/cron.d/ntpdate
    chmod +x /etc/cron.d/ntpdate

## Upgrade system

    apt-get update
    apt-get dist-upgrade
    apt-get autoremove --purge

## Get notified by mail every sunday when updates are available

    apt-get install --yes apticron
    sed -i 's/^.*root/* * * * 0 root/' /etc/cron.d/apticron

## Install additional tools and librairies

    apt-get install --yes build-essential checkinstall libtool autoconf automake m4 pkg-config
    apt-get install --yes libxml++2.6-2v5 libxslt1-dev
    apt-get install --yes python-software-properties python-dev

    apt-get install --yes tmux vim tree links gridsite-clients
    apt-get install --yes rand uuid bc silversearcher-ag colordiff xmlstarlet zip 
    apt-get install --yes htop procps iotop ncdu smartmontools nmap
    apt-get install --yes git mercurial subversion

    apt-get install --yes postgresql-client sqlite3

## Allow to send emails

Install an SMTP server:

    apt-get install --yes postfix

Increase attachment size limit to 25MB:

    echo "message_size_limit = 26214400" >> /etc/postfix/main.cf

Set mail forwarding for root:

    echo "$(grep 1000 /etc/passwd | cut -d':' -f1)" | tee /root/.forward

Test sending a mail

    mail -s 'Test email' yoann.aubineau@gmail.com << 'EOF'
    This is a test.
    EOF


## Disable inode access time recording

Add `noatime` option to root filesystem configuration in `/etc/fstab`:

    OPTION_TO_INSERT='noatime'
    ROOT_FS_LINE_REGEXP='^\([[:graph:]]\+root[[:blank:]]\+/[[:blank:]]\+[[:graph:]]\+[[:blank:]]\+\)\(.\+\)$'
    sed "/\b${OPTION_TO_INSERT}\b/! s|${ROOT_FS_LINE_REGEXP}|\1${OPTION_TO_INSERT},\2|g" -i /etc/fstab
    grep ${ROOT_FS_LINE_REGEXP} /etc/fstab

Remount all filesystems:

    mount --all -o remount

## Enable ACL

Install ACL-related utilities:

    apt-get install --yes acl

Add `acl` option to root filesystem configuration in `/etc/fstab`:

    OPTION_TO_INSERT='acl'
    ROOT_FS_LINE_REGEXP='^\([[:graph:]]\+root[[:blank:]]\+/[[:blank:]]\+[[:graph:]]\+[[:blank:]]\+\)\(.\+\)$'
    sed "/\b${OPTION_TO_INSERT}\b/! s|${ROOT_FS_LINE_REGEXP}|\1${OPTION_TO_INSERT},\2|g" -i /etc/fstab
    grep ${ROOT_FS_LINE_REGEXP} /etc/fstab

Remount all filesystems:

    mount --all -o remount

## Share some directories between `adm` members

    mkdir -p /root/bin

    SCRIPT=/root/bin/set_permissions_for_shared_directory.sh
    wget https://raw.github.com/yaubi/dotfiles/master/bin/set_permissions_for_shared_directory.sh -O $SCRIPT
    chmod +x $SCRIPT

    $SCRIPT adm /usr/src
    $SCRIPT adm /usr/local/src
    $SCRIPT adm /var/log
    $SCRIPT adm /var/backups

## Generate asymetric key for root

    ssh-keygen -f /root/.ssh/id_rsa -N '' -q

## Manage users

### Production user

    USERNAME=username

Reserve uid 1000 for production user

    adduser $USERNAME

### Human user

    USERNAME=<username>

Create user

    adduser $USERNAME
    chmod 751 /home/$USERNAME

Promote as admin

    usermod -aG sudo $USERNAME
    usermod -aG adm $USERNAME

Give group read access to home directory

    GROUP=users
    HOME=/home/$USERNAME

    usermod -aG $GROUP $USERNAME
    chgrp -R $GROUP $HOME
    chmod -R g+rX $HOME
    find $HOME -type d -exec chmod g+s {} \;

Protect critical files

    chmod -Rf go-rwxs $HOME/.ssh/ $HOME/.pgpass

## Configure backups

Copy root key to backup server

    ssh-copy-id <hostname>

Get some useful scripts

    mkdir -p /root/bin

    SCRIPT=/root/bin/mail_rsync_output.sh
    wget https://raw.github.com/yaubi/dotfiles/master/bin/mail_rsync_output.sh -O $SCRIPT
    chmod +x $SCRIPT

Create empty rsync exclusion file for `root`:

    touch /root/.rsync_exclude

Create a file `/etc/cron.d/backup` with the following content:

    cat << 'EOF' > /etc/cron.d/backup
    MAILTO='root'
    MAIL='/root/bin/mail_rsync_output.sh'
    RSYNC='/usr/bin/rsync --archive --compress --delete-excluded --verbose --stats --human-readable'
    HOST='<target_hostname>:/srv/backups/<source_hostname>'

    0 0 * * * root \$RSYNC /etc/                  \$HOST/etc/ | \$MAIL -s '/etc/' \$MAILTO
    0 0 * * * root \$RSYNC /usr/local/etc/        \$HOST/usr/local/etc/ | \$MAIL -s '/usr/local/etc/' \$MAILTO
    0 0 * * * root \$RSYNC /var/lib/apt/          \$HOST/var/lib/apt/ | \$MAIL -s '/var/lib/apt/' \$MAILTO
    0 0 * * * root \$RSYNC /var/lib/dpkg/         \$HOST/var/lib/dpkg/ | \$MAIL -s '/var/lib/dpkg/' \$MAILTO
    0 0 * * * root \$RSYNC /var/log/              \$HOST/var/log/ | \$MAIL -s '/var/log/' \$MAILTO
    0 0 * * * root \$RSYNC /var/spool/cron        \$HOST/var/spool/cron/ | \$MAIL -s '/var/spool/cron' \$MAILTO
    0 0 * * * root \$RSYNC /root/                 \$HOST/root/ --exclude-from=/root/.rsync_exclude | \$MAIL -s '/root/' \$MAILTO
    EOF

Update as needed and test it

    SCRIPT=/root/bin/cron_runner.py
    wget https://raw.github.com/yaubi/dotfiles/master/bin/cron_runner.py -O $SCRIPT
    chmod +x  $SCRIPT
    $SCRIPT /etc/cron.d/backup

## Firewall

Create firewall initialization script:

    cat << 'EOF' > /etc/init.d/firewall.sh
    #!/usr/bin/env sh
    # Set firewall rules
    
    FILEPATH=/etc/iptables.rules
    
    if [ "$1" = "save" ]; then
        /sbin/iptables-save > $FILEPATH
        echo "Firewall rules saved to $FILEPATH..."
        exit
    fi
    
    if [ "$1" = "restore" ]; then
        /sbin/iptables-restore &lt; $FILEPATH
        echo "Firewall rules restored from $FILEPATH..."
        exit
    fi
    
    if [ "$1" = "status" ]; then
        iptables -L
        exit
    fi
    
    # Flush all existing rules
    iptables -P INPUT ACCEPT
    iptables -F
    
    if [ "$1" = "stop" ]; then
        echo "Firewall disabled."
        exit
    fi
    
    # Set default policy to DROP
    iptables -P INPUT DROP
    
    # Accept all connections from loopback interface
    iptables -A INPUT -i lo -j ACCEPT
    
    # Accept all traffic from existing connections
    iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
    
    # ICMP (ping)
    iptables -A INPUT -p icmp --icmp-type 8 -j ACCEPT
    
    # SSH
    iptables -A INPUT -p tcp --dport 22 -j ACCEPT
    
    # HTTP
    iptables -A INPUT -p tcp --dport 80 -j ACCEPT
    iptables -A INPUT -p tcp --dport 8000 -j ACCEPT
    iptables -A INPUT -p tcp --dport 8080 -j ACCEPT

    # Show current rules
    iptables -L
    EOF
</pre>

Make this script run at startup:

    chmod +x /etc/init.d/firewall.sh
    update-rc.d firewall.sh defaults

Apply default firewall configuration now:

    /etc/init.d/firewall.sh
    /etc/init.d/firewall.sh save

## Reboot

    reboot