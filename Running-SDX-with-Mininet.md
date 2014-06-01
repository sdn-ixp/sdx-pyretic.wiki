### Experimental Setup

![Experimental Setup]
(https://docs.google.com/drawings/d/1aO6wxbl6jv7nfOHl8kKbb7I3vJYeWRar4Yv_6uYGeSE/pub?w=808&h=579)

The setup consists of 3 participants (participating ASes) A, B and C. These participants have following routers:

`Router A1, Router B1, Router C1, and Router C2`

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
Launches emulation of 3 SDX participants connected to SDX. Participant “C” has two ports at the SDX

Start the xterm for each SDX participant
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

On host “b1”, “c1”, & “c2” run the nc to listen for telnet connections. We’ll test for port numbers, 80, 4321, and 4322
``` bash
root@mininet-vm:~# sudo nc -l 140.0.0.1 <port#>
```

On host “a1” run the telnet to test for connectivity. We’ll test for port numbers, 80, 4321, and 4322.
``` bash
root@mininet-vm:~# sudo telnet -b 100.0.0.1 140.0.0.1 <port#>
```
You should receive connections for port 80 on “b1”, 4321 on “c1”, and 4322 on “c2” respectively