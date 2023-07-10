Developers should use this procedure to install, update and start the runtime environment for testing and debugging RescueMe. It is much faster and less error-prone than installing a LAMP stack directly on their machine, and ensures that all development is preformed with the same runtime environment as used in production. See pages [Create vagrant box for RescueMe](https://github.com/DISCOOS/rescue-me/wiki/Create-vagrant-box-for-RescueMe) and [Deploy vagrant box for RescueMe](https://github.com/DISCOOS/rescue-me/wiki/Deploy-vagrant-box-for-RescueMe) for in-depth information about the RescueMe runtime environment and how it is deployed. 

**NOTE**: All commands below are invoked from `/path/to/rescueme`.

### Prerequisites

Ensure that both [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](http://www.vagrantup.com/downloads) is installed on your machine, and pull latest changes from GitHub. This ensures that the [vagrant project file](http://docs.vagrantup.com/v2/vagrantfile/index.html) located in the root folder of RescueMe is updated before vagrant is started.

### Start runtime environment

Run command
```
vagrant up
```
from `/path/to/rescueme`

This will import the [latest vagrant box for RescueMe](https://vagrantcloud.com/rescueme/precise64) automatically, using the built-in support for downloading base boxes from [Vagrant Cloud](http://vagrantcloud.com) the first time it is run on the developer machine. 

### Check if runtime environment is outdated
Vagrant base boxes support [versioning](http://docs.vagrantup.com/v2/boxes/versioning.html). The command `vagrant up` checks installed box against the latest version in available from Vagrant Cloud and output a warning if the box is outdated. You can check manually by invoking: 
```
vagrant outdated
```
from `/path/to/rescume`

### Update runtime environment

You can update the box by invoking
```
vagrant box update
```
from `/path/to/rescume`






