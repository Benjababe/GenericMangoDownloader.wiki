# Usage

## Download

Downloads hentei based on the url provided.

`python main.py --nhentai (-U | --url) url`

eg `python main.py --nhentai --urlhttps://nhentai.net/g/12345/`

## Random

Finds a random hentei and downloads it.

`python main.py --nhentai (-RD | --random)`


## ~~Login (Killed by reCAPTCHA)~~


~~Logs into your nhentei account. Simple enough.~~

~~`python dl_nh.py (-L | --login)  username password`~~

~~eg. `python dl_nh.py --login snakeeater68 hunter3`~~

## Login via Session ID

Uses your current web browser as a middle man. You first require to be logged into your account on your web browser and retrieve your session ID by opening the developer tools (usually F12), going to the storage tab and into cookies.

![Where the yellow arrow is pointing at](https://i.imgur.com/WMSWaIe.png)

`python main.py --nhentai (-LS | --login-session) sessionid`

eg. python main.py --nhentai "--login-session ioa938IUH098Hiuhsa9a09"

## Favourite/Unfavourite

Toggles your favourite status on a hentei by the given ID.

`python main.py --nhentai "(-F | --favorite | --favourite) mango_id"`

eg. `python main.py --nhentai "--favorite 12345"`

## Commenting on Manga

Submits your comment according to the mango ID provided. Comment must between 10 and 1000 characters long.

`python main.py --nhentai (-CM | --comment) mango_id`

eg. `python main.py --nhentai --comment 12345`

## Removing previous comment

Deletes last comment made with NotCafeDownloader.

`python main.py --nhentai --undo-comment`