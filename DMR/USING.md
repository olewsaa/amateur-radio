# Using the script and programming the radio

## Populate the input files 
The script *README.intro.md* explain how to populate the input files. 
The user need to enter some operator info, channels (analog and digital)
and talkgroups. 

## Making the codeplug

Each radio model need some small changes, this is why the model need
to be given to generate different codeplug for the radio in question. 

The script *make.codeplug* take two arguments, the name of the radio and a 
file name for the configuration file. 
```console
./make.codeplug "RADIO" <outputfile>
```
Examples:
```console
./make.codeplug "Baofeng DM-1701" DM1701.conf
./make.codeplug "TYT MD-9600" MD9600.conf
```



## Writing to radio

Connect the USB cable and turn the radio on.

The executable *dmrconfig* is used to write to the radio:
```console
./dmrconfig -c codeplug.conf
```
Example:
```console
./dmrconfig -c DM1701.conf
```
It will read and save the codeplug stored in the radio as *backup.img*.
Rename and keep this file in case anything goes wrong. 



