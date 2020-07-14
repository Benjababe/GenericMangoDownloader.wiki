# Usage

## Download

Downloads hentei based on the url provided.

`python dl_nh.py (-DL | --download) url`

eg `python dl_nh.py --download https://nhentai.net/g/12345/`

## Random

Finds a random hentei and downloads it.

`python dl_nh.py (-RD | --random)`


## ~~Login (Killed by reCAPTCHA)~~


~~Logs into your nhentei account. Simple enough.~~

~~`python dl_nh.py (-L | --login)  username password`~~

~~eg. `python dl_nh.py --login snakeeater68 hunter3`~~

## Login via Session ID

Uses your current web browser as a middle man. You first require to be logged into your account on your web browser and retrieve your session ID by opening the developer tools (usually F12), going to the storage tab and into cookies.

![Where the yellow arrow is pointing at](https://i.imgur.com/WMSWaIe.png)

`python dl_nh.py (-LS | --login-session) sessionid`

eg. python dl_nh.py --login-session ioa938IUH098Hiuhsa9a09

## Favourite/Unfavourite

Toggles your favourite status on a hentei by the given ID.

`python dl_nh.py (-F | --favorite) mango_id`

eg. `python dl_nh.py --favorite 12345`

## Commenting on Manga

Submits your comment according to the mango ID provided. Comment must be at least 10 characters and encapsulated with "" if there are spaces.

`python dl_nh.py (-CM | --comment) mango_id`

eg. `python dl_nh.py --comment 12345 "haha comment here lol"`