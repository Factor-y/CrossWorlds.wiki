# Setup WAS Liberty 8.5.5.4

1- Unpack CrossWorlds_20141230.zip in a directory you choose (let's call it c:\cws)
1.1- IMPORTANT - In the first packaging I didn't remove the server status lock file. Please ensure to delete the "wlp\usr\servers\CrossWorlds\workarea" folder and have Liberty re-create it

2- Open a command prompt

3- cd to your domino binary directory:

> cd <your domino server directory>

4- Set your JVM

> set JAVA_HOME=<your domino server directory>\jvm

5- Add your domino directory to the path (to allow the JVM find the needed libraries)

> set PATH=<your domino server directory>;%PATH%

5.1- If your domino path includes spaces the JVM may fail in picking up the binary directory for loading DLLs.
		You can fix this by adding -Djava.library.path=<your domino path> on a new line in the "wlp\usr\servers\CrossWorlds\jvm.options" file.

6- Start CrossWorlds (using the run command to have logging on console). From the domino server directory:

> c:\cws\wlp\bin\server.bat run CrossWorlds

# Install CrossWorlds

## CrossWorlds setup & validation

## CrossWorlds instance configuration - Developer Mode (using a Notes Client infrastructure)


## CrossWorlds instance configuration - Adv Developer Mode/Production mode (using a Domino Server infrastructure)

# Testing the web sample

Open the sample application by pointing your browser to: http://localhost:9080/CrossWorldsDemo/ and play around.

# Access the OSGI console and use commands

Open a TELNET console to the OSGI console (running on port 5678)

in osgi console you can use the following commands:

    xworlds:report	# to get a report of the system
    xworlds:counter <bool> <bool> # to enable ODA counters (1st paramter enable, 2nd parameter is the per thread flag)