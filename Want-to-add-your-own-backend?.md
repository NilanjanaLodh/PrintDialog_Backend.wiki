Just in case you are interested in implementing your own backend too, here is a short guide and a couple of tips. Hope these help! :smile: 

* The new backend should be in accordance with the dbus interface defined in `interface/` folder.

   - You need to provide an implementation for the functions defined in the backend dbus interface(i.e. org.openprinting.Backend.xml) ; and 
   - subscribe to the signals emitted by the frontend (defined in org.openprinting.Frontend.xml)

You **need not** implement all the functions , or subscribe to all the signals emitted by the frontend. 
For example, say the signal `HideRemoteCUPS` may only be relevant to the CUPS/IPP Backends, so some other kind of backend need not subscribe to it.
However, there are a few signals and functions you **must** implement such as:
* ActivateBackend
* GetAllAttributes
etc.

To see an example of how to handle a function/signal defined in the interface, take a look at the `connect_to_signals()` function inside `CUPS_src/print_backend_cups.c`

***

One way of implementing your backend(named say 'XYZ') is to fork this repo, and add a folder called XYZ_src , similar to CUPS_src, and add your implementation there; 
- You then need to modify the makefile according to your needs/ add your own makefile for the new backend.
- In order to make your backend autoactivateable, you also need to put in two files for your backend inside the `aux` folder. Namely-
    1. org.openprinting.Backend.<backend_name>.service : the dbus service file which is used by the daemon to wake your backend up
    2. org.openprinting.Backend.<backend_name> : this file contains the object path of your backend service. This file is read by the frontend to figure out the existence of the backends and activate them

You could take cues from the existing files in aux/ to figure out how to write your own. 

You also need to modify the existing install.sh script or add your add your own install script inorder to place the binaries and configuration files in the correct directories. 

Doing it this way would allow to easily test your backend. simply run the program `print_frontend` and see whether it recognizes your backend. It should, if your backend is correctly installed and adheres to the interface.