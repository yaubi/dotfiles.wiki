# Install Tmux from sources

    mkdir -p /usr/local/src/tmux-2.0
    cd !$

Install dependencies:

    apt-get install libevent-dev libncurses5-dev

Get Tmux sources:

    wget -O tmux-2.0.tar.gz http://sourceforge.net/projects/tmux/files/tmux/tmux-2.0/tmux-2.0.tar.gz/download
    tar xvzf tmux-2.0.tar.gz
    cd tmux-*

Install Tmux:

    ./configure
    make
    checkinstall --maintainer=root@$(hostname) --default
