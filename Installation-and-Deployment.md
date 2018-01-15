The following applications are required for the assignment set in this class (be sure to have the latest versions installed​):

* Vagrant (http://vagrantup.com/) 1.8.1 or greater (possibly 2.x will not work), check/add [compatible versions](https://docs.google.com/spreadsheets/d/1wQSn0R8VJhxB5glD4Yevup8QmGbpMFOkpcxykTnlHyM/edit?usp=sharing)
* VirtualBox (https://www.virtualbox.org/) 5.0.14 or greater
* Any text editor, for example Atom (https://atom.io/) - we do not recommend that you use an IDE for the assignments. While an IDE has productivity enhancing features there is often an overhead in setting up the IDE if you do not have the skills. In our case the server configuration is probably more complex than you are used to, second there are many lessons to be learnt from not using an IDE, thirdly we can not support tutoring in all possible IDEs and operating systems.

## Step By Step  
Follow the steps below to get started with the application in the assignments:

1. Check your [compatible version](https://docs.google.com/spreadsheets/d/1wQSn0R8VJhxB5glD4Yevup8QmGbpMFOkpcxykTnlHyM/edit?usp=sharing) or take a guess (then add your config)

1. Install [VirtualBox](https://www.virtualbox.org/) 5.0.14 or greater. You do not need to start VirtualBox or create any virtual machines, this is handled by Vagrant.

1. Install [Vagrant](http://vagrantup.com/) 1.8.1 or greater (possibly 2.x will not work)

1. Fork or download the code you want (java or node) from [this repository](https://github.com/tobias-dv-lnu/1dv600-lab/branches) to your local machine (project folder).

1. Open a terminal/command prompt/powershell/etc (_with administrator privileges_) and navigate to the project folder.

1. Execute `vagrant up`​ (this will take some time the first time since a Linux distribution is downloaded and installed).

1. Open [localhost:9090](http://localhost:9090) in any browser to see the client.

1. In the terminal/command prompt/powershell, press `ctrl­+c​` twice to stop the process.

1. After doing changes in the code, execute `vagrant reload` ​(will be faster than initial start).

## Videos

[Installation Steps](https://youtu.be/An8VJW1YlIY)

[Speed Up Development Workflow](https://youtu.be/mR4EBPBmJAY)


## Troubleshooting
If you are on an Intel processor you may need to activate "virtualization" in the bios-setup.

Firewalls can mess things up, make sure you allow access for localhost and port 9090. If you have trouble try turning off the firewall temporarily and try again. If it works then you know that you need to configure the firewall.

Sometimes vagrant/virtual box fail to terminate the process properly and the server keeps on running. If you stop the server in the command line (ctrl+c), you should not be able to access the webpage (as there should be no server running). If this is the case you may need to terminate the process manually (for example using taskmanager or something similar, or `vagrant destroy`)

### Freeze/Timeout problem on windows, communication problem between vagrant and virtual box
This is the suggestion that I can give to all with the freeze issue on windows:

If you never used vagrant or virtualbox before and are on a Intel CPU. First go into BIOS and activate virtualization.

Then do the following:  

1. Make sure you have VirtualBox 5.1.14 Installed.  

1. Make sure you have Vagrant 1.9.1 Installed.  

1. Install Git Bash.  

1. Right click on Git Bash and run as administrator.  

1. Go to https://github.com/tobias-dv-lnu/1dv600-lab  

1. Click Fork up to the right.  

1. Click Clone or Download and copy the url.  

1. Go to Git bash and type: git clone yourURL  

1. Type: git checkout Node or git checkout java  

1. Type: vagrant up  

If this does not work, then open virtualbox. In the left-side panel you should be able to see your box. Mark it and click run in the menu. You should then get an error message in a popup window. This error message is usually easier to Google and comes with better error codes.

### Request to recompile kernel on linux
If anyone on linux has problems with virtualbox saying you should recompile the kernel, you don't have to. All that was needed was `sudo modprobe vboxdrv` to load the virtualbox support

## Hints and Tips
Knowing your tools is essential to be efficient and effective and Learning new things is common in software development. In this case the server setup may be new to you and it can be a good idea to spend some time looking into it. The java server use [gradle](https://gradle.org/) to build and deploy, Node use [npm](https://www.npmjs.com/). The server itself run Ubuntu linux and it could be a good idea to get some basic understanding on the linux shell.

Tearing down (ctrl+c) and restarting (vagrant reload) the virtual machine from scratch takes some time. It is possible to edit the vagrant script to avoid starting the server (Node/Java), then log in via ssh and start and stop the server "manually" i.e. without restarting the virtual machine.