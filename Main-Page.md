# Picture feed settings
## Update mode
Controls what images are downloaded from Pixiv and set as your wallpaper
Possible options:
* Daily ranking
* Weekly ranking
* Monthly ranking
* Rookie ranking
* Original ranking
* Popular with males ranking
* Popular with females ranking
* Follow feed (Login required)
* Bookmark images (Login required)
* Recommended (Login required)
* Specific Artist (Login Required)
* Tag search (Login Required)

An explanation of what each ranking is can be found [here](https://www.pixiv.help/hc/en-us/articles/230700147-What-types-of-rankings-are-there-available-).

Update modes that include "Login Required" require you to login first before they can be selected. The app will remind you to login if you not have alrady done so.

Setting "Tag search" or "Specific artist" causes a new text input field to appear, titled "Image tag", "Tag language", and "Artist ID" respectively. You must enter something in the fields that appear otherwise no images will be downloaded from Pixiv.

Default option: "Daily ranking"

## Immediately clear image cache
This button immediately clears all artworks and queues up new artworks for download.
Useful if the app seems "jammed" and won't download new artworks even after waiting an extended period of time.

## Ranking/Feed NSFW filter level
Two different selections are available, depending on what update mode is currently selected.
If the currently selected update mode is a ranking, the possible options are:
* SFW
* NSFW

If the currently selected update mode is a mode that requires logging in, then the possible options are:
* SFW
* Slightly ecchi
* Fairly ecchi
* R18

Examples of each level for authenticated update modes can be found [here](https://github.com/yellowbluesky/PixivforMuzei3/wiki/Explanation-of-NSFW-filtering-levels)

Any combination of images are allowed, if you are a horndog you are free to filter for only "R18" and "Fairly ecchi" artworks.
If all options are deselected, then the default of only "SFW" filtering is selected. This applies to both ranking and authenticated update modes.

Default option: "SFW"

# Pixiv Login
## Manage login
Clicking on this button will open the Pixiv login webpage, where you can login to your account or change accounts.
Upon successful authentication with Pixiv: the webpage will close itself, the currently displayed screen will return to the PixivForMuzei3 application, and a string stating "Logged in as XXX" will be displayed underneath the login button.

Note that my app does not store plaintext passwords you enter or read any data you input into any login forms, the page that appears is controlled and served by Pixiv themselves.

## Authentication failure action
This setting controls what happens when the application fails to renew your credentials (obtain a new accessToken from a refreshToken).
Possible options are:
* Change mode to Daily Ranking
* Do not change mode, download Daily Ranking
* Do not change mode, do not download picture

The "Change mode to Daily Ranking" option is not ideal behaviour, and is a holdover from earlier builds with less robust code.
The options are intended to keep a stream of artworks incoming even when difficulties are encountered obtaining artworks from the current update mode.

Default option: "Change mode to Daily Ranking"

# Example
<img src="https://user-images.githubusercontent.com/11283778/162344369-50b09fd4-6ad9-46be-ab76-75091b1a59de.png" width="250">