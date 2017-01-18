The following applications are required for the assignment set in this class (be sure to have the latest versions installed​):

* Vagrant (http://vagrantup.com/) 1.8.1 or greater
* VirtualBox (https://www.virtualbox.org/) 5.0.14 or greater
* Any text editor, for example Atom (https://atom.io/)

Follow the steps below to get started with the application in the assignments:

1. Install [VirtualBox](https://www.virtualbox.org/) 5.0.14 or greater. You do not need to start VirtualBox or create any virtual machines, this is handled by Vagrant.

1. Install [Vagrant](http://vagrantup.com/) 1.8.1 or greater

1. Fork or download the code from this repository to your local machine (project folder).

1. Open a terminal/command prompt/powershell and navigate to the project folder.

1. Execute vagrant up​ (this will take some time the first time since a Linux distribution is downloaded and installed).

1. Open http://localhost:9090​ in any browser to see the client.

1. In the terminal/command prompt/powershell, press ctrl­+c​ twice to stop the process.

1. After doing changes in the code, execute vagrant reload ​(will be faster than initial start).

Pro-Tip: Tearing down (ctrl+c) and restarting (vagrant reload) the virtual machine from scratch takes some time. It is possible to edit the vagrant script to avoid starting the server (Node/Java), then log in via ssh and start and stop the server "manually" i.e. without restarting the virtual machine.