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
- **DHCP Discover**
  - A DHCP Discover message is sent by a DHCP client to request network configuration parameters.
  - It is typically broadcasted on the local network to discover available DHCP servers.
  - ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/aa0c2ca9-495e-4cc9-9c2f-36a718f05515)
- **DHCP Request** 
  - A DHCP Request message is sent by a DHCP client to formally request the offered network configuration parameters from a specific DHCP server.
  - It is sent in response to a DHCP Offer message from the server. 
  - ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/2dae8bc4-36f0-4c9f-98ef-cad1fa8d6cbc)

### **e)** VALUE of the TRANSACTION-ID 
- **FIRST Set**
  - ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/9c91e4f1-f4ec-4e13-b186-e20c2e0923c1)
  - DHCP **Discover** - Transaction ID **0x3e5e0ce3**
  - DHCP **Offer**    - Transaction ID **0x3e5e0ce3**
  - DHCP **Request**  - Transaction ID **0x3e5e0ce3**
  - DHCP **ACK**      - Transaction ID **0x3e5e0ce3**

- **SECOND Set**
  - ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/7e50210c-3997-4eba-8585-ed72ac5c1044)
  - DHCP **Request**  - Transaction ID **0x257e55a3**
  - DHCP **ACK**      - Transaction ID **0x257e55a3**

- **Importance**
  - Its purpose is to uniquely identify a DHCP transaction between a client and a DHCP server. 
  - Each DHCP message exchanged between the client and server contains this field, which helps in tracking and matching responses to corresponding requests.
  - The Transaction-ID is a randomly generated 32-bit number that is unique for each DHCP transaction. This **uniqueness** is crucial because it allows the DHCP server to differentiate between different client requests and responses.
  - Request-Response Matching
  - Security and Anti-Spoofing
  - Reliability

### **f)** SOURCE & DESTINATION Addresses 
- Src: **0.0.0.0**, Dst: **255.255.255.255**
- Src: **192.168.1.1**, Dst: **255.255.255.255**
- Src: **0.0.0.0**, Dst: **255.255.255.255**
- Src: **192.168.1.1**, Dst: **255.255.255.255**

### **g)** IP Address of Your DHCP Server
- IP Address : **Your (client) IP address: 10.12.114.202**
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/4ebb4fbf-de06-488c-ad89-a6276a9f23a9)

### **h)** IP Address of Your DHCP Server (offering to your host in the DHCP Offer message)
- IP Address : **Your (client) IP address: 192.168.1.101**
- The DHCP Offer message itself is the one that **contains** the offered DHCP address.
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/ba6abedd-fce5-460c-8a65-72d1388d71aa)

### **i)** RELAY-AGENT
- **Relay agent IP address: 0.0.0.0** --> This indicates that there is **NO relay agent** involved.
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/e1e79a43-0240-4b8e-a753-8452101d3e74)
- **Relay agent IP address: 10.11.160.1** --> This indicates that there is a **relay agent involved** in my Experiment.
- ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/7b37a2c5-e3c3-4878-87b7-167c50509e8e)


### **j)** Purpose of the Router and Subnet Mask
- The **Router** line in a DHCP Offer message specifies the IP address of the **default gateway** for the client's subnet.
- The **Default Gateway** is the network device that serves as the exit point for traffic destined for destinations outside the local subnet. 
- The **Subnet Mask** line in a DHCP Offer message specifies the subnet mask associated with the IP address being offered to the client.
- The **Subnet Mask** defines the range of IP addresses that belong to the same subnet. 

### **k)** Client IP Address Selection
- DHCP server **offers** a specific IP address
  - ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/43d2e243-4af9-4164-af8f-6c9195c55281)
- The Client **Requests** a Specific IP Address
  - ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/a0dcb33c-ce57-46a6-bc66-ffa803fdaae1)
- The **Clients' IP Address**
  - ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/536987d7-7e7d-4b2b-8430-5c54b578edf3)

### **l)** PURPOSE of Lease Time 
- The **USER** is allowed to use the connection for a **specified period** of time, known as the Lease Time.
- My Experiment Lease Time : **IP Address Lease Time: (7776000s) 90 days**
- **IP Address Lease Time: (86400s) 1 day**

### **m)** PURPOSE of DHCP Release 
- The DHCP release message ends the users lease.
- **YES**, DHCP Server issues an acknowledgment of receipt
- If its lost, it will just continue to run until the lease expires.

### **n)** ARP Packets
- After clearing the DHCP filter from the Wireshark Window, the **ARP packets were sent and received** during the DHCP packet-exchange period.
  - ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/a752a31e-2b01-4b80-9ff8-b813de8dd507)
  - ![image](https://github.com/NANDITHA90/IP-LAB5/assets/85455463/3a701442-e7d9-4ac5-9ef9-6d5dcf60014a)
- ARP Packets helps to sort out the MAC and IP addresses.
- They ensure that devices can correctly address data to each other based on their respective IP addresses.
