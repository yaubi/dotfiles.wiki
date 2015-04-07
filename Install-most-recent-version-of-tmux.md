# Install Tmux from sources

    mkdir -p /usr/local/src/tmux-1.9a
    cd !$

Install dependencies:

    apt-get install libevent-dev libncurses5-dev

Get Tmux sources:

    wget -O tmux-1.9a.tar.gz http://sourceforge.net/projects/tmux/files/tmux/tmux-1.9/tmux-1.9a.tar.gz/download
    tar xvzf tmux-1.9a.tar.gz
    cd tmux-*

Install Tmux:

    ./configure
    make
    checkinstall --maintainer=root@$(hostname) --default
