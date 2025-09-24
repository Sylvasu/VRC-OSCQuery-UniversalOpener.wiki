## Please familiarise yourself with this Directory Tree. This will be referenced within the explanations. 
```
Your-Drive  
| (Level 1 Reference)  
| Launch.py  
_ _ VRC-OSCQ-UO-CONFIG  
_ _ | (Level 2 Reference)  
_ _ | VRC-OSCQUery-Universal-Opener.exe  
_ _ | (ETC)  
```

## Setting up your app to work with VRC-OSCQuery Universal Opener
### Step 1:
You need to put your application within the Level 1 directory.

### Step 2:
Within Level 2, there will be the file `config.json`. Within this you will see Endpoints, name, and path.
* Endpoints: Enter the endpoints that will be used in your application. For example, `/avatar/parameters/*` which will allow you to access that endpoint when connecting to the OSCQuery Port.

* Name: This is the name of your application that will be advertised to OSC Query. This is not important and can just be set to a simple name such as "MyOSCApp"

* Path: This is the path that the launch script will attempt to launch your application from. You only need to enter the path from `launch.py` to your application.

### Step 3
You will need to integrate your script into the workflow of the Universal Opener (yes I'm getting fed up of typing the name over and over). For this, you need to understand fundamentally how it works.

The Universal Opener `Launch.py` first launches the `VRC-OSCQuery-UniversalOpener.exe`. This will open a TCP and UDP port with the specified endpoints you have added to the `config.json`. Once it has opened the ports, it will then open your OSC application you specified in the `config.json`. 

Your application will need to access the `config.json` file, read the TCP port that is available and then use that to open your OSC service within your application.


Here is an example of a full functioning version in python:

```py
import pythonosc
import json

```