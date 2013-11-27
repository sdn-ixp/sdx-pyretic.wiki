### SDX Installation Steps:

* Download the Virtual Machines.

``` bash
$ cd ~/
$ wget http://sites.noise.gatech.edu/~shahbaz/sdx-testbed.zip
$ unzip sdx-testbed.zip
```

* Import the seven VMs in your VirtualBox. While importing DO NOT check the `Reinitialize the MAC address of all network cards` option.

* Before running the VMs, create a host-only network (i.e., vboxnet0) by navigating to `File -> Preferences -> Network`. Make sure that DHCP server is enabled and has an IP range greater than seven.

Note: The username and password for the VMs are: `sdx`

### SDX Topology

![SDX topology](https://dl.dropboxusercontent.com/u/36272323/Work/SDX/images/SDX%20Testbed%20Configuration.png)

### Running the Virtual Machines

SDX testbed consists of seven VMs:

`Route Server, SDX Controller, Virtual Switch, Router A, Router B, Router C1, Router C2`

Each VM is provided with a script `ixp-setup.sh`. After starting the VMs, make sure that you run it on all the VMs to set the interfaces according to the topology shown above:

``` bash
$ sudo ~/scripts/ixp-setup.sh start
```

* **SDX Controller**

1. run the `ixp-setup.sh` script, as mentioned above.
2. as an example, start mac_learner

``` bash
$ cd ~/
$ sudo ./scripts/ixp-setup.sh start
$ cd ~/pyretic
$ ./pyretic.py pyretic.modules.mac_learner
```

* **Virtual Switch**

Run the `ixp-setup.sh` script, as follows:

``` bash
$ cd ~/
$ sudo ./scripts/ixp-setup.sh stop
$ sudo ./scripts/ixp-setup.sh start
```
 
This will set the interfaces and start the Open vSwitch.

* **Participant Routers**

In each participant VM (i.e., Router A, B, C1 and C2),  run the `ixp-setup.sh` script, as mentioned above:

``` bash
$ cd ~/
$ sudo ./scripts/ixp-setup.sh start
```

The `bgpd` daemon runs at startup with a pre-setup configuration file `/etc/quagga/bgpd.conf`. Each participant announces two routes and has two loopback adaptors setup to act as host, each lying in one of the two prefix ranges.

* **Route Server**

Run `exabgp` to peer with neighbors. The current configuration will receive updates from the participants  and broadcast them to the other neighbors.

``` bash
$ cd ~/
$ sudo ./scripts/ixp-setup.sh start
$ cd ./exabgp/sbin
$ ./exabgp --env ~/exabgp/etc/exabgp/exabgp.env ~/exabgp/etc/exabgp/rs/exabgp-rs.conf
```

Once the VMs are setup, you can see that the participants have started sharing routes information with each other. You can check that by running `route -n` on any of the participants' router.

### Simple Ping Test

From participant Router A, run ping test for the Router B.

``` bash
$ ping -I 100.0.0.1 120.0.0.1
```

If everything is setup correctly, you will see ping replies coming back from Router B. 

### Thank you for using SDX testbed!