# Network Settings

## Which network mode in Virtual-box can be used to emulate unplugging the Ethernet cable from the network?
    Setting the network adapter 1 to "Not Attached".

## Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
    The Bridged Adapter mode. It requires no routing, but requires physical configuring.

## What are the three options of promiscuous mode and what does each do?
### The three modes of promiscuous network adapter operation are as follows:

    **1. Deny:** The default option. Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM.

    **2. Allow VMs:** Except for the traffic transmitted to and from other VMs, all traffic is hidden from the VM network adapter.

    **3. Allow All:** This is an unrestricted mode. A VM network adapter can see all traffic.

## What is Port Forwarding?

    Port forwarding is the act of intercepting traffic addressed to the appropriate IP address and port. It then redirects that traffic to a different IP address and/or port.