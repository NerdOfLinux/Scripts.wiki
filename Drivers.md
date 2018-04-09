I currently only have one driver installer because that is the only one I needed, but more will be coming as soon as someone asks :-)

## Usage
Just use `cd` to go into the driver folder you want, then run:

```shell
sudo bash install.sh
```

the script will then install `build-essential`, because I don't know how to check for it. If it's already installed, then nothing happens, if it's not installed, then just press 'y' and wait for the next step.

If everything goes well, the drivers should be installed and activated. If not, `make` will probably output an error, in which case you probably need to search the internet for the solution. Then, run the script again and it should run `make clean` before attempting another install. 