![GoveeSensor ](https://w1gx.s3.amazonaws.com/govee-ble/govee.jpg)

I had bought a Govee H5074 temperature sensor, which transmits its information via bluetooth to a mobile app. I had no interest in the app and wanted to see if I could sniff the packets to use them with MQTT and InfluxDB. 

### Required packages ###

First things first, we need the following packages:

`sudo apt-get install bluez-hcidump`

`sudo apt-get install libbluetooth-dev`

### Scanning some packets ###

Now we need to see what data the sensor transmits. So let's open a terminal window and run hcidump into a file:
`sudo hcidump -x -R > packets.txt*`
    
Then open a second terminal window and run lescan:
`sudo hcitool lescan`

After a few minutes we can stop both processes. Here's the resulting packets.txt file:

```
> 04 3E 29 02 01 00 00 AF 7C F1 58 60 E3 1D 02 01 06 07 03 0A 
  18 F5 FE 88 EC 11 09 47 6F 76 65 65 5F 48 35 30 37 34 5F 37 
  43 41 46 A9 
> 04 3E 17 02 01 04 00 AF 7C F1 58 60 E3 0B 0A FF 88 EC 00 FB 
  08 C3 19 64 02 A9 
> 04 3E 1E 02 01 00 01 C9 36 5C AF CF E0 12 02 01 06 0E 09 48 
  45 41 44 57 49 4E 44 20 36 39 37 43 AA 
> 04 3E 0C 02 01 04 01 C9 36 5C AF CF E0 00 A9 
> 04 3E 29 02 01 00 00 2E E0 E1 58 60 E3 1D 02 01 06 07 03 0A 
  18 F5 FE 88 EC 11 09 47 6F 76 65 65 5F 48 35 30 37 34 5F 45 
  30 32 45 A6 
> 04 3E 27 02 01 04 00 2E E0 E1 58 60 E3 1B 1A FF 4C 00 02 15 
  49 4E 54 45 4C 4C 49 5F 52 4F 43 4B 53 5F 48 57 50 74 2E E0 
  C2 A7 
> 04 3E 29 02 01 00 00 C8 E4 C0 C8 8E E3 1D 02 01 06 07 03 0A 
  18 F5 FE 88 EC 11 09 47 6F 76 65 65 5F 48 35 30 37 34 5F 45 
  34 43 38 B1 
> 04 3E 17 02 01 04 00 C8 E4 C0 C8 8E E3 0B 0A FF 88 EC 00 77 
  08 8D 23 64 02 B1 
< 01 0C 20 02 00 01 
> 04 0E 04 01 0C 20 00 
```

### Analyzing the packets ###

***BT Core Specification, Volume 4 (HCI), Part A, Section 2.***
 
According to the specification, the HCI packet indicator shall be sent immediately before the HCI packet. We are looking for HCI event packets, which are preceeded by 0x04. 

So we have our first octet:

 Octet | Description| Value |
| -------- | -------- |-------|
| 1     | Packet indicator    | 0x04 |

HCI data packets are specified in ***BT Core Specification, Volume 4 (HCI), Part E, Section 5***, where we learn more about data formats:

* All values are in Binary and Hexadecimal little-endian formats unless otherwise noted.
* In addition, all parameters which can have negative values shall use 2’scomplement when specifying values.

Event packets are described in subsection 5.4.4. An event packet has three elements:

* Event code
* Parameter length
* Parameter


 Octet | Description| Value | Comment |
| -------- | -------- | -------| -----|
| 2     | Event code    | 0x3E |Meta Event
| 3     | Parameter Length   | 29 | Length is 41 (0x29) bytes 
| ...   | Event parameter | to follow


To understand the event parameter, we need to consult ***BT Core Specification, Volume 4 (HCI),Part E, Section 7.7***. Here we see in subsection 7.7.65 that event code 0x3E is a "meta event". The first octed following 0x3E is the subevent code, here 0x02 - which is an LE Advertising Report and further described in 7.7.65.2.

 Octet | Description| Value | Comment |
| -------- | -------- | -------|------|
| 4     | Sub event     | 0x02 |LE Advertising Report |

according to 7.7.65.2, the following parameters are:

* one octet with the number of responses
* one octet for each response with the event type 
* one octet for each response with the address type
* six octets for each response with the address
* one octet for each response with the data length
* data octets based on number of responses and length with data
* one octet for RSSI

 Octet | Description| Value | Comment |
| -------- | -------- | -------|------|
| 5     | responses     | 0x01 |one response|
| 6     | event type    | 0x00 |ADV_IND|
| 7     | address type  | 0x00 |public device address|
| 8-13     | address     | 0xAF... |address E3:60:58:F1:7C:AF|
| 14     | data length  | 0x1D |29 (0x1D) bytes|
| 15-44 | data | 02 01 ... 46| Data packet |
| 45    | RSSI | A9  | RSSI is -41 dBm |


So far so good. Now we have the data packet. 29 bytes of data that we need to interpret. Fortunately, the format is standardized and described in ***BT Core Specification, Volume 3 (Host), Part C, Section 11***

Here is states that this packet contains multiple AD structures, which consists of

* one octet for the length
* one octet for the AD type
* data (length-1 octets)

it further states that "The AD type data formats and meanings are defined in Core Specification
Supplement, Part A, Section 1. The AD type identifier values are defined in Assigned Numbers", which can be found at https://www.bluetooth.com/specifications/assigned-numbers/generic-access-profile/.

Here are some of the relevant types:

| Value | Data Type |
| ----- | --------- |
| 0x01 | Flags |
| 0x03 | Complete List of 16-bit Service Class UUID |
| 0x07 | Complete List of 128-bit Service Class UUID |
| 0x08 | Shortened local name |
| 0x09 | Complete local name |
| 0x0a | TX Power Level |
| 0xff | Manufacturer Specific Data |

Equipped with this info, we can decipher the data packet:


```
02 01 06 07 03 0A 18 F5 FE 88 EC 11 09 47 6F 76 65 65 5F 48 35 30 37 34 5F 37 43 41 46
```

| Length | Type | Data
| ------ | ---- | ----- |
| 0x02 | 0x01 - Flags |  06 |
| 0x07 | 0x03 - UUIDs | 0A 18 F5 Fe 88 EC |
| 0x11 | 0x09 - Local name| 47 6F 76 65 65 5F 48 35 30 37 34 5F 37 43 41 46 |


Nice, but no temperature. Let's look at a packet with Manufacturer Data:



### Decoding Manufacturer Data ###

We need another packet that starts with **04** (event packet) and **3E** (meta event), and whose 4th octet is **02** (LE Advertising Report). Here is one:

```
04 3E 17 02 01 04 00 AF 7C F1 58 60 E3 0B 0A FF 88 EC 00 FB  08 C3 19 64 02 A9 
```

Going through the same excersise as above we get:


Octet | Description| Value | Comment |
| -------- | -------- |-------| -----|
| 1     | Event code    | 0x04 |
| 2     | Event code    | 0x3E |Meta Event
| 3     | Parameter Length   | 17 | Length is 23 (0x17) bytes |
| 4     | Sub event     | 0x02 |LE Advertising Report |
| 5     | responses     | 0x01 |one response|
| 6     | event type    | 0x04 |Scan response (SCAN_RSP)|
| 7     | address type  | 0x00 |public device address|
| 8-13     | address     | 0xAF... |address E3:60:58:F1:7C:AF|
| 14     | data length  | 0x0B |11 (0x0B) bytes|
| 15-25 | data | 0A..02 | data packet|
| 26 | RSSI | A9 | RSSI -49 dBm |


Which gives us the following data packet:

```
0A FF 88 EC 00 FB  08 C3 19 64 02 
```

Breaking it down, we see that we have only one element:

| Length | Type | Data
| ------ | ---- | ----- |
| 0x0A | 0xFF |  88 EC 00 FB  08 C3 19 64 02 |


As described in the Bluetooth Core Specification Supplement, Part A, Section 1.4, the first 2 octets contain the Company Identifier Code, followed by additonal manufacturer specific data.

This leaves us with "88 EC" for the company ID and the following remainder:

`00 FB  08 C3 19 64 02`

Playing around with these numbers (FB00, 08FB, FB00, FB08, etc), the following looked promising:

|Hex number | Decimal Number| Assumption |
|-----------| -----------   | ------ |
| 0x08FB | 2299 | Could be 22.99 degrees C |
| 0x19C3 | 6595 | Could be 65.95% relative humidity |

0x0264 = 612 doesn't make sense, but 0x64 is decimal 100, which could be the battery percentage.









