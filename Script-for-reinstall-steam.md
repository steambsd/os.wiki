[admin@ ~]$ cat rep
`#!/bin/sh`
`rm -rf .steam`
`sudo su steam -c steam-install`
`sudo cp -R /home/steam/.steam /home/admin/.steam`
`sudo chown -R admin:wheel /home/admin/.steam`
