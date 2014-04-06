## Installation

### Install PulseAudio as system-wide deamon

    sudo apt-get install pulseaudio pulseaudio-utils
    sudo sed -s 's/PULSEAUDIO_SYSTEM_START=0/PULSEAUDIO_SYSTEM_START=1/' -i /etc/default/pulseaudio
    sudo /etc/init.d/pulseaudio start

### Allow user to use audio server

    sudo usermod -aG pulse-access yoann

### Install Gstreamer

    sudo apt-get install gstreamer-tools gstreamer0.10-plugins-base gstreamer0.10-plugins-good gstreamer0.10-plugins-bad gstreamer0.10-plugins-ugly

### Test

    gst-launch filesrc location=sound.mp3 ! mad ! pulsesink
