## Please familiarise yourself with this Directory Tree. This will be referenced within the explanations. 

Your-Drive  
| (Level 1 Reference)  
| Launch.py  
_ _ VRC-OSCQ-UO-CONFIG  
_ _ | (Level 2 Reference)  
_ _ | VRC-OSCQUery-Universal-Opener.exe  
_ _ | (ETC)  


## Setting up your app to work with VRC-OSCQuery Universal Opener
### Step 1:
You need to put your application within the Level 1 directory.

### Step 2:
Within Level 2, there will be the file config.json. Within this you will see Endpoints, name, and path.
* Endpoints: Enter the endpoints that will be used in your application. For example, `/avatar/parameters/*` which will allow you to access that endpoint when connecting to the OSCQuery Port.

* Name: This is the name of your application that will be advertised to OSC Query. This is not important and can just be set to a simple name such as "MyOSCApp"

* Path: This is the path that the launch script will attempt to launch your application from. You only need to enter the path from launch.py to your application.

### Step 3
