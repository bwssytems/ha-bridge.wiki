This short tutorial will put the Linux basics on an Android Phone to run the ha-bridge. This is another option if you have one sitting around instead of using a raspberry Pi.

1) Root phone
2) Install Linux deploy from play store.
3) Follow guide on app, downloading Ubuntu or which one you like, configure, start
4) When in Ubuntu do the below:
```
# sudo apt-get install iceweasel
# sudo apt-get install openjdk-8-jre
# sudo apt-get install openjdk-8-jdk
# java -version
```
Java version should be 1.8

Download ha-bridge jar on iceweasel browser from https://github.com/bwssytems/ha-bridge

run launch command
```
# java -jar ha-bridge-4.5.0.jar
```