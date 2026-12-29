# Linux-Native DMR Codeplug Generator

A lightweight, UNIX-centric Bash and awk script to automatically build DMR 
and analog codeplugs for `dmrconfig`. 

Maintained by **Ole W. Saastad, LB4PJ** (DMR ID: 2420509).


## Why use this?
Instead of wrestling with clunky Windows CPS software or heavy 
spreadsheet GUIs, this workflow treats your radio configuration as plain text.

* **Automated Talkgroup Mapping:** Enter your talkgroups once; the script 
dynamically maps them to every digital repeater.
* **Smart Zoning:** Automatically generates clean geographical zones for 
analog and digital repeaters.
* **Automated DMR Data Fetching:** The script connects directly to Brandmeister 
and RadioID databases to pull real-time callsigns and user IDs. It filters these 
down using regional constraints (e.g., Scandinavia/North Europe) to populate 
your radio’s digital contacts up to its hardware limit, ensuring the display 
shows the correct ham identity upon reception.
* **Multi-Radio Ready:** Easily adapts to multiple radios supported 
by `dmrconfig` (e.g., TYT MD-9600, Baofeng DM-1701/Retevis RT84) by 
modifying a single parameter.
* **Last heard list** A list of the last 9900 users keyed up collected
at some interval. A script is given to do the collection youself. 


## Prerequisites
You must have `dmrconfig` installed. See the 
[OpenRTX dmrconfig Wiki](https://github.com/OpenRTX/dmrconfig) for installation details 
and supported hardware.

The [wiki page](https://github.com/OpenRTX/dmrconfig/wiki) 
for dmrconfig contain a lot of information about usage 
of dmrconfig. 

### Note on building from source

The issue number 77 should have rectified this problem. Hence the
instructions below might not apply anymore. The current version 
run without the BSD library.

While the source code is on git and available, the Make file is not fully 
correct. There are a some missing libraries. The BSD libraries are not
included in the prerequisites. I have made an updated 
[Makefile](https://github.com/olewsaa/amateur-radio/blob/main/DMR/Makefile.dmrconfig) 
which contain the needed information to build dmrconfig.
Very small changes *"apt-get install libbsd libbsd-dev"* and 
*"-lbsd"* in the link library line. The function *strnstr* is only found 
the in the BSD library. 



## Script to generate the codeplug

The script that generate the codeplug is *make.codeplug*. 

The file USING.md explain how to use the codeplug generator,
and to populate the input files.

In short *./make.codeplug "RADIO" <codeplugfile.conf>*


## Input File Formats
The script builds the configuration by compiling four simple text files. 
Create these files in the same directory:


### 1. `user.inp`
The operator/station DMR RadioID, call sign and name. 

### 2. `analog.channels.inp`
*Analog channels grouped under geographical header markers (`#`).*
```text
# Simplex_FM
a Call-2m 145.5000 +0 High - 240 - - 1 - - 12.5
b Call-70cm 433.5000 +0 High - 240 - - 1 - - 12.5
# Oslo
a Tryvann 145.600 -0.6 High - 240 - Tone 1 123.0 123.0 12.5
b Follo 145.7875 -0.6 High - 240 - Tone 1 123.0 123.0 12.5
```

### 3. `digital.repeaters.inp`
*List of your local or frequented DMR repeaters.*
```text
Name Callsign RxFreq TxOffset ColorCode
Oslo_DMR LA1B 434.5000 -2.0000 1
Bergen_DMR LA2G 434.9000 -2.0000 2
```

### 4. `talkgroups.inp`
*Template for the talkgroups applied to every digital repeater.*
```text
# TG name Timeslot Receive group Ref.no. Comment
Parrot 1 - 1 # Parrot
Norway 1 1 2 # Norway
```

### 3. `contacts.inp`
*A static baseline file for essential static contacts/Talkgroups.*
```text
Contact Name Type ID RxTone
1 Disconnect Private 4000 +
2 Norway Group 242 +
```

### Input files
The files 
 - users.inp
 - analog.channels.inp
 - digital.repeaters.inp
 - talkgroups.inp
 - contacts.inp
 - 9900\_last\_heard.csv
 
are real files used in my radios, the last one is the 
result of logging users who keyed up.


## Note on "Last Heard" Data Fetching

Several years ago, BrandMeister redesigned its backend and restricted
its public REST API. Older scripts and third-party websites that
scraped the legacy v1 API stopped working because BrandMeister moved
to API v2 and a real-time Socket.IO event stream for live call
monitoring.

### Collect yourself

The file *bm_last_heard.md* and the script *bm_last_heard* solves
the issue of collecting last heard / last keyed up. 

The script *bm_last_heard* will listen for stations key up and log
up to 9900 entries in the file  **9900\_last\_heard.csv**. The radios
Baofeng DM1701 and TYT MD9600 only has room for 10k entries, hence 
the limitation at 9900. 

It might take some hours to collect the 9900 stations, best to let in
run over night. 

With the last hears stations it will be very few DMR ids that will not
be part of the stored set and expand to the call sign. 

The main script import this file and add all the last heard users 
to the contact list.


