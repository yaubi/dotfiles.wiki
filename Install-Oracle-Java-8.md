# Install Oracle Java

Add PPA repository:

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update

Install Oracle Java 8, accepting licence automatically:

    echo oracle-java8-installer shared/accepted-oracle-license-v1-1 select true | sudo /usr/bin/debconf-set-selections
    sudo apt-get install oracle-java8-installer oracle-java8-set-default

Check version of Java is correct:

    javac -version