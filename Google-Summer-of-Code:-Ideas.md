#Software Defined Internet Exchange Point: Google Summer of Code

## Mentors
* Russ Clark (Georgia Tech)
* Nick Feamster (Princeton)
* Arpit Gupta (Princeton)
* Jennifer Rexford (Princeton)
* Laurent Vanbever (ETH Zurich)

## Overview

We are developing the software platform for SDN-enabled IXPs (SDX), which enables more expressive policies than conventional hop-by-hop, destination-based forwarding. Deploying software defined networking (SDN) at Internet exchange points (IXPs) offers new hope for solving long standing problems in interdomain routing. SDN allows direct expression of more flexible policies, and IXPs are central rendezvous points that are in the midst of a rebirth, making them a natural place to start.  At the SDX, the participants can apply many diverse actions on packets based on multiple header fields, and distant networks can exercise “remote control” over packet handling. This flexibility enables applications such as inbound traffic engineering, redirection of traffic to middleboxes, wide-area server load balancing, and blocking of unwanted traffic. Supporting these applications requires effective ways to combine the policies of multiple ISPs.

We have developed an SDX controller that provides each ISP the abstraction of its own virtual switch and sequentially composes the policies of different ISPs into a single set of rules in the physical switches. It comprises a set of participant applications running on a runtime system built on top of Pyretic, as shown in figure below. The SDX runtime abstracts the details of the IXP from the participant ASes, who write applications based on their own view of the logical topology. The SDX runtime also composes distinct AS policies using sequential (“>>”) and parallel (“+”) composition operators; it also ensures that participants’ policies do not interfere or conflict with one another. The SDX controller can incorporate auxiliary information such as resource public key infrastructure (RPKI) records, route server information, and so forth to enable routing decisions that are based on a richer set of information than today’s BGP-based routing.

### More Background:
* SDX: A Software Defined Internet Exchange 
* Pyretic: Composing Software-Defined Networks

## Project Ideas

### SDX Codebase

#### Migration of SDX Controller code to Frenetic codebase:
Currently, the SDX controller implementation is based on Pyretic (a domain-specific language for writing SDN policies that is embedded in Python). We plan to migrate the SDX codebase to Frenetic, which has recently been upgraded to compile policies more efficiently than Pyretic. As part of GSOC, a student can chose to pursue this migration task. This code migration involves updating the policy expression and composition modules of the SDX codebase to use Frenetic.
* Mentor: Arpit Gupta
* Difficulty: medium/hard
* Programming languages: Python.
* Recommended reading:
     1. Frenetic
     2. SDX Codebase

#### Scalable Route Server Software:
Currently the route server module for the SDX controller is based on exaBGP. The route server provides the SDX with information about the incoming route advertisements to the SDX controller and also assigns virtual next hops to outgoing BGP route advertisements (to neighboring networks). For production networks, the SDX controller will a require a route server that scales to hundreds of thousands of routes advertised at IXPs. Route servers based on BIRD scale well; various IXPs around the world use BIRD as their route server implementation. As part of GSOC, a student could integrate a BIRD-based route server implementation with the SDX controller. 
* Mentor: Laurent Vanbever
* Difficulty: medium/hard
* Programming languages: Python and C.
* Recommended reading:
  1. BIRD
  2. ExaBGP
  3. SDX Codebase

#### Multi-switch support:
Currently, the Pyretic-based SDX controller works for a single IXP switch; in practice, however, IXPs (especially the large ones) use multiple switches. The SDX should not only support multiple switches but also use multiple flow tables to minimize the total number of flow rules. As part of GSOC, a student could modify the SDX controller to work with multiple distributed switches at a single IXP and could also explore optimizing the number of flow rules in a distributed SDX by leveraging multiple switches at the IXPs.. 
* Mentor: Laurent Vanbever & Arpit Gupta
* Difficulty: medium
* Programming languages: Python.
* Recommended reading:
  1. Frenetic
  2. SDX Codebase

