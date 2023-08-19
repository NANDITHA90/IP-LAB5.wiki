# 1) CAPTURING DHCP TRAFFIC WIRESHARK

### **a)** Windows Command Prompt : “ipconfig /release”
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/8c0c1fc6-21c5-4fdc-9c3b-36e397b6bcf8)

### **b)** Starting up the Wireshark Packet Sniffer. 


### **c)**  Windows Command Prompt : “ipconfig /renew”
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/715bd5bc-d70f-448f-b9fb-053207de4acb)

### **d)** Wait until the “ipconfig /renew” has terminated. Then enter the same command : “ipconfig /renew” (again).
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/99e86367-ae8d-4485-8a94-890359e03177)

### **e)** Enter the command : “ipconfig/release” (to release the previously-allocated IP address to your computer) 
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/173eded0-907b-4357-b3c5-3eed6a3b7681)

### **f)** Enter : “ipconfig /renew” (to again be allocated an IP address for your computer)
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/3bba207e-9154-4628-9acf-d5f60e8c5fbc)

### **g)** Stop Wireshark Packet Capture.
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/2aeb2745-709c-4bc5-9b1e-bd64111b8412)


# 2) DHCP WIRESHARK

### **a)** DHCP messages sent over UDP or TCP
- **UDP**
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/3b2b2b38-1dad-46ef-8c38-a2e44a1419c0)
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/0fef867d-4f2a-4cdc-a350-30223372fa22)

### **b)** TIMING DATAGRAM 
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/3f0a97a0-03f1-46ce-869e-f23889c20f99)
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/30c3c2ff-fa7d-4336-b732-a8ca8334ce81)
- Indicating the source and destination port numbers
- 1) Source Port – **68**, Destination Port – **67**
- 2) Destination Port – **67**, Source Port – **68**
- 3) Source Port – **68**, Destination Port – **67**
- 4) Destination Port – **67**, Source Port – **68**

### **c)** LINK-LAYER (ETHERNET)(Address of Host)
- Client MAC address: **82:88:09:b1:66:66 (82:88:09:b1:66:66)**
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/7cde41df-2d6a-443e-9964-a72004d5b55b)

### **d)** DHCP Discover & DHCP Request 
- DHCP Discover
  - A DHCP Discover message is sent by a DHCP client to request network configuration parameters.
  - It is typically broadcasted on the local network to discover available DHCP servers.
  - ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/aa0c2ca9-495e-4cc9-9c2f-36a718f05515)
- DHCP Request 
  - A DHCP Request message is sent by a DHCP client to formally request the offered network configuration parameters from a specific DHCP server.
  - It is sent in response to a DHCP Offer message from the server. 
  - ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/2dae8bc4-36f0-4c9f-98ef-cad1fa8d6cbc)

### **l)** VALUE in LENGTH FEILD
- The value in the Length field of a UDP header represents the **TOTAL LENGTH of the UDP DATAGRAM**, including both the **UDP HEADER and the UDP DATA (PAYLOAD)**.
- The Length field indicates the length of the **ENTIRE UDP PACKET** in **BYTES**.
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/fad634ad-aec1-436f-91d7-f25dc9c84b0a)
- In the data provided above, **UDP header is 8 bytes long**, it means that the **UDP data (payload) is 50 bytes long**.

### **m)** PROTCOL NUMBER FOR UDP
- Protocol No. : **17** (**Decimal** Notation)
- Protocol No. : **11** (**Hexadecimal** Notation)
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/eecc36a6-222e-403c-8e8b-880c341e7b78)

### **n)** PAIR OF UDP PACKETS
- UDP Sent : 
  - Source Port: **4339**
  - Destination Port: **161**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/4f716114-446e-4b9a-aab7-f6cf1c33cdc7)

- UDP Reply : 
  - Source Port : **161**
  - Destination Port : **4339**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/5d76d3bd-f5d5-4776-80c7-c79deeab895c)
- The relation between the port numbers is that the **SOURCE PORT** on the **SEND** message is the **DESTINATION PORT** of the **REPLY** message. The **DESTINATION PORT** for the **SENT** message is also the **SOURCE PORT** for the **REPLY** message.
