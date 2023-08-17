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

### **g)** LENGTH
- Length of each of the first six TCP Segments :
  - **1st** Segment : **565**
  - **2nd** Segment : **1460**
  - **3rd** Segment : **1460**
  - **4th** Segment : **1460**
  - **5th** Segment : **1460**
  - **6th** Segment : **1460**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/8002ef0a-42f9-4485-b8f0-f38fe58ab970)

### **h)** RETRANSMITTED SEGMENTS (Trace File)
- **NO**, there are no Retransmitted Segments in the trace file since in the time sequence graph (stevens), all sequence numbers are strictly increasing.
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/42f8d8ee-8e17-4380-bb50-bad73011ecd0)
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/f879b64f-bb98-4e4a-b009-8efa998b2046)


### **i)** THROUGHPUT (bytes transferred per unit time) 
- **Throughput Value =  Total Bytes Transferred / Time Duration** 
- Total Bytes Transferred : **164041**
- Time Duration : **0.058416**
- THROUGHPUT Value :  **2808151.876198302 Bytes/Second** (or) **2.808 MBps**


# 2) UDP WIRESHARK

### **j)** FIELDS IN UDP HEADER
- **Source Port**
- **Destination Port**
- **Length**
- **Checksum**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/df20bc0b-97d8-48af-b72d-d41f52eacaae)

### **k)** LENGTH (UDP header fields) (in Bytes)
-  Length : **2** Bytes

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
