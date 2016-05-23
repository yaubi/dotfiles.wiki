# Install Oracle Java

Add PPA repository:

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update

Install Oracle Java 8, accepting licence automatically:

    echo oracle-java8-installer shared/accepted-oracle-license-v1-1 select true | sudo /usr/bin/debconf-set-selections
    sudo apt-get install oracle-java8-installer oracle-java8-set-default

Make Oracle Java 8 the default:

    sudo update-java-alternatives -s java-8-oracle

    cd /usr/lib/jvm
    sudo rm -f default-java
    sudo ln -s java-8-oracle/ default-java

Check version of Java is correct:

    readlink -f /usr/bin/javac
    javac -version
