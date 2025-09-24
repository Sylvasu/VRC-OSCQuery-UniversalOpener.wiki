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
You need to put your OSC application that you want to integrate with 'VRC-OSCQuery-UO' within the Level 1 directory (next to launch.py).

### Step 2:
Within Level 2, there will be the file `config.json`. Within this you will see Endpoints, name, and path.
* Endpoints: Enter the endpoints that will be used in your application. For example, `/avatar/parameters/*` which will allow you to access that endpoint when connecting to the OSCQuery Port.

* Name: This is the name of your application that will be advertised to OSC Query. This is not important and can just be set to a simple name such as "MyOSCApp"

* Path: This is the path that the launch script will attempt to launch your application from. You only need to enter the path from `launch.py` to your application.

### Step 3:
You will need to integrate your script into the workflow of the Universal Opener (yes I'm getting fed up of typing the name over and over). For this, you need to understand fundamentally how it works.

The Universal Opener `Launch.py` first launches the `VRC-OSCQuery-UniversalOpener.exe`. This will open a TCP and UDP port with the specified endpoints you have added to the `config.json`. Once it has opened the ports, it will then open your OSC application you specified in the `config.json`. 

Your application will need to access the `config.json` file, read the TCP port that is available and then use that to open your OSC service within your application.


Here is an example of a full functioning version in python:

```py
from pythonosc import udp_client, dispatcher, osc_server
import json

#Handle OSC Incoming messages
def oscHandler(address, *args):
    print("OSC Activity Detected.")

#Get the config.json data
with open('VRC-OSCQ-UO-CONFIG\\config.json') as file:
    data = json.load(file)

#Defines the locations the dispatcher will rect to.
dispatcher_location = [
    "/avatar/parameters/Coppsu.VAVC.Contact"
]

dispatcher = dispatcher.Dispatcher() #Dispatcher handling
for location in dispatcher_location:
    dispatcher.map(location, oscHandler)

client = udp_client.SimpleUDPClient('127.0.0.1', data['udpport']) #Opens the client on the specified OSC Query Port.
server = osc_server.ThreadingOSCUDPServer(("127.0.0.1", 9001), dispatcher) #Opens a sever on the default VRChat port to recieve to.

print(f"Server is serving on {server.server_address}")
try:
    server.serve_forever()
except KeyboardInterrupt:
    print("Server stopped by user")
    server.server_close()

# https://cup0tea.online 
# This script falls under the BSD-3-Clause License
# https://github.com/Yurivara/VRC-OSCQuery-UniversalOpener
```

### Step 4:
You will need to run the `launch.py` first. If you understand how the script functions, you can modify it to work best for you. I recommend re-arranging the files and the directories so that your OSC App is is within the `VRC-OSCQ-UO-CONFIG` (Level 2) folder. The I recommend compiling the launch.py using Pyinstaller to give it a custom name and make it easier for anyone using the OSC Application.