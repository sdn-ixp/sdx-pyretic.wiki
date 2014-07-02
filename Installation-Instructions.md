# Installing MiniNExT

In our experimental setup, we need edge routers running a routing engine to exchange BGP paths. Running a routing engine requires isolated filesystem that isn't supported for existing Mininet nodes. [MiniNext](https://github.com/USC-NSL/miniNeXT) enables filesystem for its nodes enabling emulation of legacy switches, routers. 

Follow the following steps to get started with Mininext:

* Start your VM and clone this [Github repo] (https://github.com/USC-NSL/miniNExT-devel.git). Refer the installation instructions provided [here] (https://github.com/USC-NSL/miniNExT-devel/blob/master/INSTALL). 

* Install Dependencies, `sudo apt-get install mininet help2man python-setuptools`.

* Now install the MiniNExT, `sudo make install`.

* Clean up after Installation, `sudo mn -c`.

* For SDX, we'll run Quagga routing daemons on participant's edge routers, so make sure that your VM has Quagga installed,  `sudo apt-get install quagga`

* Mininext provides a simple IXP example to test the setup. Launch the IXP setup:
``` shell
~/miniNExT-devel$ sudo examples/quagga/start.py
```

* To launch a shell in the container namespace, you can either use `xterm` or `mx`. 
``` shell
mininext> xterm <host name>
```

or 

``` shell
~/miniNExT-devel$ util mx <host name>
```

# Installing SDX