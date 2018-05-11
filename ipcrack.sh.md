## WTF is this for?
This is a script that tries to find the real IP address of a service running behind Cloudflare or other services like it. I created it mostly as a way to allow people to annoy their friends who use Cloudflare, so please don't use it to take websites down(without permission anyways).

## Usage
Usage is pretty simple. You can either:

```shell
bash ipcrack.sh example.com
```
or, just run it to get a prompt:

```shell
bash ipcrack.sh
Welcome to ipcrack.sh
This script will (try to) reveal ip addresses of websites using Cloudflare

website: 
```
and type in your website. 

## Output
```shell
ipaddr seems to host $website
```
This means the website was found in the source code when loading the site directly from the IP(this is mostly when loading CSS,JS,etc.).
```shell
ipaddr seems to host a website, but we're not sure if it's $website
```
This means that we did not find the website in the source code, but the server returned the content type for html.

```shell
ipaddr does not appear to host a website
```
This means that no response was received by the server, or there wasn't a content type of HTML.

## Issues
This script currently seems to hang if the first check doesn't work. If you don't get output for more than a few seconds, just press <kbd>Ctl</kbd> + <kbd>c</kbd> and assume no match was found. 