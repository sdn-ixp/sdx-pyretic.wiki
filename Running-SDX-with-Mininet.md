### Experimental Setup

![Experimental Setup]
(https://docs.google.com/drawings/d/1aO6wxbl6jv7nfOHl8kKbb7I3vJYeWRar4Yv_6uYGeSE/pub?w=808&h=579)

The setup consists of 3 participants (participating ASes) A, B and C. These participants have the following routers:

`Router A1, Router B1, Router C1, and Router C2`

These routers are running the zebra and bgpd daemons, part of the `Quagga` routing engine. We've used the `MiniNext` emulation tool to create this topology.

Visit the following sites to learn more about `Mininet`, `MiniNext`, and `Quagga` projects: 

* [Mininet](http://mininet.org)
* [MiniNext](https://github.com/USC-NSL/miniNeXT)
* [Quagga](http://www.nongnu.org/quagga/)


## Configuring the Setup

The experiment needs two types of configurations: the control plane (SDX controller), and the data plane (Mininet topology). 

* **Control Plane Configurations**

The control plane configuration involves defining participant's policies, configuring `bgp.conf` for SDX's route server (based on ExaBGP), configuring 'sdx_global.cfg' to provide each participant's information to the SDX controller. 

In this example, participant `A` has outbound policies as defined in `/examples/sigcomm14_mininet/control_plane/participant_policies/participant_C.py` as: 

``` python
prefixes_announced=bgp_get_announced_routes(sdx,'A')
final_policy= (
		  (match(dstport=80) >> sdx.fwd(participant.peers['B']))+
                  (match(dstport=4321) >> sdx.fwd(participant.peers['C']))+
                  (match(dstport=4322) >> sdx.fwd(participant.peers['C']))+
                  (match_prefixes_set(set(prefixes_announced)) >> sdx.fwd(participant.phys_ports[0]))
              )
```

Participant `C` has inbound policies as defined in `/examples/sigcomm14_mininet/control_plane/participant_policies/participant_C.py` as: 

``` python
prefixes_announced=bgp_get_announced_routes(sdx,'C')
final_policy= (
		  (match(dstport=4321) >> sdx.fwd(participant.phys_ports[0]))+
                  (match(dstport=4322) >> sdx.fwd(participant.phys_ports[1]))
              )
```

Participant `B` has no policy.


* **Data Plane Configurations**

In our experimental setup, we need edge routers running a routing engine to exchange BGP paths. Running a routing engine requires a particular filesystem that is not supported for the `Mininet` nodes. `MiniNext` enables filesystem for its nodes enabling emulation of legacy switches, routers etc. 

For our example, the MiniNext script is described in `/examples/sigcomm14_mininet/data_plane/sdx_mininext.py`.
In `Mininext`, each host is set up as follows:

``` python
"Set Quagga service configuration for this node"
            quaggaSvcConfig = \
            { 'quaggaConfigPath' : scriptdir + '/quaggacfgs/' + host.name }

            "Add services to the list for handling by service helper"
            services = {}
            services[quaggaSvc] = quaggaSvcConfig
            "Create an instance of a host, called a quaggaContainer"
            quaggaContainer = self.addHost( name=host.name,
                                            ip=host.ip,
					    mac=host.mac,
                                            services=services,
                                            privateLogDir=True,
                                            privateRunDir=True,
                                            inMountNamespace=True,
                                            inPIDNamespace=True)
            "Attach the quaggaContainer to the IXP Fabric Switch"
            self.addLink( quaggaContainer, ixpfabric , port2=host.port)
```

Interfaces for each of the participating routers are configured as follows:

``` python
print "Configuring participating ASs\n\n"
    for host in hosts:
	if host.name=='a1':
		host.cmdPrint('sudo ifconfig lo:1 100.0.0.1 netmask 255.255.255.0 up')
		host.cmdPrint('sudo ifconfig lo:2 100.0.0.2 netmask 255.255.255.0 up')
		host.cmdPrint('sudo ifconfig lo:110 110.0.0.1 netmask 255.255.255.0 up')
		host.cmdPrint('sudo ifconfig -a')  
	if host.name=='b1':
		host.cmdPrint('sudo ifconfig lo:140 140.0.0.1 netmask 255.255.255.0 up')
		host.cmdPrint('sudo ifconfig lo:150 150.0.0.1 netmask 255.255.255.0 up')
		host.cmdPrint('sudo ifconfig -a')  
	if host.name=='c1':
		host.cmdPrint('sudo ifconfig lo:140 140.0.0.1 netmask 255.255.255.0 up')
		host.cmdPrint('sudo ifconfig lo:150 150.0.0.1 netmask 255.255.255.0 up')
		host.cmdPrint('sudo ifconfig -a')  
	if host.name=='c2':
		host.cmdPrint('sudo ifconfig lo:140 140.0.0.1 netmask 255.255.255.0 up')
		host.cmdPrint('sudo ifconfig lo:150 150.0.0.1 netmask 255.255.255.0 up')
		host.cmdPrint('sudo ifconfig -a') 

```

The SDX route server (which is based on ExaBGP) runs in the root namespace. We need to create an interface in the root namespace itself and connect it with the SDX switch. 

``` python
connectToRootNS( net, switch,'172.0.255.254/16', [ '172.0.0.0/16' ] )
```

## Setup Steps

Start 3 separate consoles on the controller VM
* **Console 1**

Initialize the controller configurations. Sample command: sdx-setup.sh init <application-name>

``` bash
mininet@Controller:~$ ~/scripts/sdx-setup.sh init sigcomm14_mininet
```

Clear the existing rib files for all the participants

``` bash
mininet@Controller:~$ ~/scripts/sdx-setup.sh clearrib
``` 

Start the SDX controller
``` bash
mininet@Controller:~$ ~/scripts/sdx-setup.sh pyretic
```


* **Console 2** 

Launch the mininet script
``` bash
mininet@Controller:~$ ~/scripts/sdx-setup.sh mininet
```
this command launches emulation of 3 SDX participants connected to SDX. Participant “C” has two ports at the SDX

Start the xterm for each SDX participant:
``` bash
mininet> xterm a1 
mininet> xterm b1
mininet> xterm c1
mininet> xterm c2
```

* **Console 3** 

Launch the SDX’s route server
``` bash
mininet@Controller:~$ ~/scripts/sdx-setup.sh exabgp
```

## Sanity Checks

Check if participants were able to establish session with the route server. For each host (xterm), run
``` bash
root@mininet-vm:~# sudo watch vtysh -c \"show bgp neighbors\"
```

Check if participants received the routes from route server (shown for a1)
``` bash
mininet> a1 route -n
```

## Test SDX Policies

On host “b1”, “c1”, & “c2”, run nc to listen for telnet connections. We’ll test for port numbers, 80, 4321, and 4322
``` bash
root@mininet-vm:~# sudo nc -l 140.0.0.1 <port#>
```

On host “a1”, run telnet to test for connectivity. We’ll test for port numbers, 80, 4321, and 4322.
``` bash
root@mininet-vm:~# sudo telnet -b 100.0.0.1 140.0.0.1 <port#>
```
You should receive connections for port 80 on “b1”, 4321 on “c1”, and 4322 on “c2”, respectively.