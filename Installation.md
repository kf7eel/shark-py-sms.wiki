# Requirements

First and formost, my modified shark-py "library" is required. I took the shark-py code, originally published by battlehax (https://github.com/battlehax/shark-py), and updated the authentication mechanism to support JSON Web Tokens, as Openspot firmware 0101 and later requires this to use the Shark API. I have also updated some of the code to make it compatable with Python 3.7. #### *Find it at https://github.com/kf7eel/shark-py .

This script also requires the follwing Python modules:
re, binascii, shark, time, os, datetime, smtplib, email, poplib

which should be included on any modern Linux distrobution.

### Openspot setup

The source id under the DMR SMS page must match the "hotspot_id" in shark.py.
SMS messages must be sent to that DMR ID, private SMS.

"tdma_channel" in shark.py must match the DMO channel in the connectors page, and the TDMA channel to which the openspot sends traffic to the network. TDMA channel = slot.

SMS page appears to only send on slot 1. 

When using send-sms.py in example, and every thing configured for Slot 2, it appears that Openspot sends group SMS to network in MMDVM mode... Hmm, interesting...

### Confirmed!
The Openspot will send SMS through HBLink3. Sent a network SMS and observer MMDVM_Bridge receive packet.

----
### Installation - updated 12/23/2019

Download this repository into the same folder as shark-py, found at https://github.com/kf7eel/shark-py.

1. Create folder for shark-py-sms


`mkdir shark-py-sms`


2. Download shark-py-sms.


`git clone https://github.com/kf7eel/shark-py-sms.git shark-py-sms`


3. Download the modified shark-py into shark-py-sms folder, found at https://github.com/kf7eel/shark-py.


`cd shark-py-sms`


`wget https://raw.githubusercontent.com/kf7eel/shark-py/master/shark.py`


5. Open shark.py and edit neseccary lines: "ip", "passwrd", and "hotspot_id" to match your Openspot, found at the top of the file.

6. Open and modify sms-interact.py to match your email account and other settings. You will have to change the filter settings for APRS to work properly.

7. Install required Python libraries using pip3.

In Debian,

`sudo apt install python3.7 pip3`

`pip3 install aprslib`

8. Run:


`python3.7 sms-interact.py`

Open another window or ssh session and run:

`python3.7 aprs_receive.py`

for APRS receiving functionality.


Install all necessary python modules if it complains about import errors.

That should be it.

12/23/2019 - Tested this on a Raspberry Pi, Raspbian 10, and it is working fine.