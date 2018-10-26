This is a nice little script to get basic info on an IP address.

## Download
To download just this script, without the entire repository, just run:

```shell
wget https://raw.githubusercontent.com/NerdOfLinux/Scripts/master/utils/iplookup.sh
```

## Setup
The only thing you need to do to set this up is move the script into a folder in your `$PATH`, such as `/usr/local/bin`. To do this, simply run the following in the folder containing the script:

```shell
sudo install iplookup.sh /usr/local/bin/iplookup
```

And, optionally, change the cache folder by changing the currently third line to whatever you want, such as:

```shell
ipcache="~/.ipcache"
```
this will store the cache in your home folder. 

Also, be sure `jq` is installed. This is what does the JSON parsing in the script. To install on Debian/Ubuntu, run:

```shell
sudo apt install jq
```

## Usage
Once installed, just run:

```shell
iplookup ip.add.ress.here
```

and it will return something like(I used 8.8.8.8):

```shell
Downloading.
Country: United States
Region/State: California
City: Mountain View
ISP: Google LLC
```
on the first run. On the second run, the first line will change to `Using cache.` to let you know it's not the latest data. To hide whether or not the data is being read from the cache(so you can use it in another script), add the silent option:

```shell
iplookup ip.add.ress.here silent
```

and it'll just return the data, such as:

```shell
Country: United States
Region/State: California
City: Mountain View
ISP: Google LLC
```
