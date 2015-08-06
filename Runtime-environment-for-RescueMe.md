RescueMe requires a runtime environment, typically a Linux, Windows or OSX server with the [LAMP stack](http://en.wikipedia.org/wiki/LAMP_(software_bundle)) installed. Developers need this runtime environment to test and debug RescueMe. They could manually install a LAMP stack on their development machines, but this is time-consuming and error-prone. A better solution is to provide a ready-made runtime environment, which developers can run on a host of their choice. This is only possible using visualization software like [VirtualBox](https://www.virtualbox.org/). which is free, and runs both Windows, Linux, Macintosh. 

Creating and configuring lightweight, reproducible, and portable development environments is a complex task in it self. Luckily, there is a free and available tool for this also, called [Vagrant](http://www.vagrantup.com/). Vagrant use [base boxes](http://docs.vagrantup.com/v2/boxes.html) containing all the data necessary to import and build a virtualized development environment. 

The guides below describe common developer tasks in a step-by-step manner. 

###Guides

* [Create vagrant box for RescueMe](Create vagrant box for RescueMe)
* [Deploy vagrant box for RescueMe](Deploy vagrant box for RescueMe)
* [Update vagrant box for RescueMe](Update vagrant box for RescueMe)
* [Start vagrant box for RescueMe](Start vagrant box for RescueMe)