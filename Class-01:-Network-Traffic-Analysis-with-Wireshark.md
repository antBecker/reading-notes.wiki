As a cybersecurity professional, it is important to know how to analyze data flow within a network. Not only that, it is also important to know how this flow works in both the physical and abstract level. Concepts like the OSI model can help guide the professional in their path to troubleshoot or diagnose an issue, or security flaw. Tools like Wireshark are used to perform a detailed analysis of the network's flowing information, where it comes from, where it goes, and much more.

## OSI
1. OSI stands for Open Systems Interconnection. It is a layered data architectural model developed by the ISO (International Organization for Standarization).

2. The layers are 7. From the least to most abstract, they are as follows:
    * Physical: Considered the lowest layer, it is responsible for physically transmitting bits in a controlled and synchronized manner. It also specifies the network architecture and how data flows between devices.
    * Data Link Layer: Its main function is making sure that data is transmitted without losing information between nodes in the physical layer through the MAC address, by encapsulating both the sender and receiver's address to the data, similarly to a physical letter.
    * Network Layer: Responsible for routing packets through the shortest path to their destination, both on local networks and on external ones. It attaches an IP address in the data header, similarly to how the Data Link Layer does with MAC addresses. The IP addresses however can be dynamic and direct to devices outside the local network.
    * Transport Layer: It segments data as necessary in order to assure efficient data transmission, and re-sends these segments if their receipt is not confirmed at the destination. To facilitate connectivity, it adds source and destination Port numbers to the Network Layer alongside the data.
    * Session Layer: It is responsible for allowing processes to establish a synchronized and secure stable connection with one another.
    * Presentation Layer: Also called Translation Layer, it manipulates the data in order to compress it (for faster transmission), and/or encrypt it (for safety). It also converts data from one standard to the other, if the data is a known format.
    * Application Layer: It is responsible for producing the data that will be sent, whether through a Graphical User Interface or a standard User Interface, like a terminal.

3. Layers 1 to 3 are the hardware layers. Layers 4 to 7 are software layers. What this means is that the hardware layers consist of physical components, while the software layers consist of software standards responsible for managing the hardware layers.

4. The OSI model can be used for troubleshooting by allowing to isolate steps on which there can be points of failure by seeing where the data exhibits abnormal behaviour.

## Wireshark

1. Wireshark is an application capable of capturing, visualizing and filtering network packets, allowing its users to get information on the data as it circulates in a network.

2. A packet is the name given to a unit of data within a network.

3. Three high-level features of Wireshark are Packet Capture, Data Filtering, and Data Visualizing. A nefarious threat actor could use these features to spy on private information and steal credentials, among other things. A well intended actor could use them to investigate possible causes for a network bottleneck, make sure that no unauthorized application or device is stealing information, among other things.