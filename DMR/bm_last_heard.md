# Collect last heard

The Python script *bm_last_heard* is a script that collect 
last heard (keyed up). 

Logs entries and stops at 9900 to make room for
some extra stuff while keeping the total less than
10k which is common limitation on a few DMR radios. 

To collect 9900 keyed up entries normally takes about 
24 hours. 

A few years back there were a database containing the last 
heard stations. However, due to changes in database service 
this is discontinued. Leaving us to run a collecting of the 
last 9900 who keyed up.


## Starting the script

```console
nohup ./bm_last_heard > bm.log 2>&1 &
disown %1
```
Assuming the shell returned a %1 for the backgrounded process. 

To follow progress:
```console
watch -n 60 wc -l 9900_last_heard.csv
```

To check:
```console
awk -F, 'NR>1 && ($1 !~ /^[0-9]{7}$/ || $2 ~ /\// || NF!=5) {print; bad++} END {print "bad:", bad+0}' 9900_last_heard.csv
```

