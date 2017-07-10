This repository contains the following 4 main components:
* The **dbus interface** (_interface/_ folder)
 Contains the xml interface definitions for backend and frontend
* The **cups and ipp backend**(_CUPS_src/_ folder)  implementing the org.openprinting.Backend interface 
* A **frontend_helper** which acts as a wrapper on the frontend interface and abstracts out the DBus details and allows for easy development of your Frontend client(_src/_ folder) Some common files, helpful to both, frontend and backend are also present in the _src/_ folder.
* A simple **command-line frontend client** for testing the backends. (_SampleFrontend/_ folder)
<br>

The _aux_ folder contains some other auxilliary files, required during installation. That is:
* The dbus service file for each backend, (`org.openprinting.Backend.<backend_name>.service` ) , which tells the dbus daemon as to how to wake this backend up. 
* Another file named `org.openprinting.Backend.<backend_name>` which is used by the frontend to find the object path of the corresponding backend




