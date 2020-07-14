# Usage

### Verbose Flag

The verbose flag is used to make the script display more information onto the console. 

`python dl_dex.py -V`

## Login

Some functionalities of the script requires the user to login prior to using them.

`python dl_dex.py (-L | --login) username password 2FA(If applicable)`

eg. `python dl_dex.py --login myusername mypassword 592308`

## Data Savings

Toggles whether you want to download the compressed images or not from the server. Login is not required.

`python dl_dex.py (-DS | --data-saver)`

## Quick Search

Makes a generic quick search for your query. Requires login.

`python dl_dex.py (-QS | --quick-search) query`

eg. `python dl_dex.py --quick-search llama`

Would give you the search results of the page: https://mangadex.org/quick_search/llama

## Random

Returns a random manga

`python dl_dex.py (-RD | --random)`

## Set Reading Language

^ and follow the prompts. Requires login.

`python dl_dex.py (-LANG | --langauge) language`

eg. `python dl_dex.py --language english`

To set reading language to english. Has to match the list of languages, run it once without the desired language to see all of them.

## Download

Downloads given manga or chapter. If manga is given, it will prompt the chapters for download.

`python dl_dex.py (-DL | --download) url`

eg. `python dl_dex.py --download https://mangadex.org/title/38399/spirited-away-by-the-rain-woman-youkai`

To select that manga for download.

## Manga Actions

Sets your status on a manga by its ID. Requires login.

The arguments:
- -U | --unfollow
- -F | --follow
- -C | --complete
- -H | --hold
- -P | --plan-to-read
- -D | --drop
- -R | --reread
All set the manga status. 

Visually it would be:

![The mangadex screenshot goes here](https://i.imgur.com/c0T0D6l.png)

`python dl_dex.py $flag manga_id`

eg. `python dl_dex.py --follow 12345`

To follow "Hatsukoi wa Marude Yaiba no You ni" with your account.

## Marking Chapters

To mark a followed manga's chapter read status. Requires login.

`python dl_dex.py (-MR | -MU | --mark-read | --mark-unread) chapter_id`

eg. `python dl_dex.py --mark-read 12345`

To mark "Iris Zero" Chapter 6 as read.

## Commenting on Mangas/Chapters

To comment on a manga/chapter by providing it's ID. If there is no comment thread created, you will be prompted whether to create one. The comment itself is to be encapsulated by double quotations (""). Keep in mind that there's a server side time limitation on how often you can comment on chapters. It's around a minute or so. Requires login.

`python dl_dex.py (CMM | --comment-manga) manga_id comment_string`

eg. `python dl_dex.py --comment-manga 12345 "This shall be my comment"`

To comment on the main page of "Hatsukoi wa Marude Yaiba no You ni".

`python dl_dex.py (-CMC | --comment-chapter) chapter_id comment_string`

eg. `python dl_dex.py --comment-chapter 12345 "This shall be my comment"`

To comment on "Iris Zero" Chapter 6.
