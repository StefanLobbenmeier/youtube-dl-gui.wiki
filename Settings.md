# Index

Performance:
* [Download size calculation](#download-size-calculation)
* [Calculate total download size](#calculate-total-download-size)
* [Max concurrent jobs](#max-concurrent-jobs)

Auto-update:
* [Auto-update ytdl binary](#auto-update-ytdl)
* [Auto-update app](#auto-update-app)

Output:
* [Attempt to use output format]()
* [Save metadata]()
* [Save thumbnail as file]()
* [Keep unmerged files]()

Advanced:
* [Spoof user-agent]()
* [Split playlists into separate videos]()

## Download size calculation
**Default value**: `click to calculate`

**Values**: `click to calculate, automatically calculate`

This setting changes the way the size of videos gets calculated. When `click to calculate` is selected you have to click on a `load` button to view the size. When `automatically calculate` is selected the app will automatically show the size. The default value is `click to calculate` because automatic querying increases the amount of requests by 200%.

## Calculate total download size
**Default value**: `checked`

**Values**: `checked, unchecked`

By default the app will calculate the sum of all videos in the queue and display it. Unchecking this setting will disable this.

## Max concurrent jobs
**Default value**: `the amount of processor threads divided by 2`

**Values**: `1 - 32`

This setting is quite important. It sets the maximum amount of ytdl processes that may run at any given time. Increasing this value will make downloading multiple videos/playlists faster. But beware, setting this value higher than your default value may result in your processor being used 100% when downloading videos.

## Auto-update ytdl binary
**Default value**: `checked`

**Values**: `checked, unchecked`

This setting enables/disables the automatic updating of the [ytdl binary](https://github.com/ytdl-org/youtube-dl).
It is recommended to leave this setting enabled since ytdl breaks very often and updating it is necessary in those cases.

## Auto-update app
**Default value**: `checked`

**Values**: `checked, unchecked`

This setting enables/disables the automatic updating of this app.

## Attempt to use output format
**Default value**: `auto`

**Values**: `auto, mp4, mkv`

## Save metadata
**Default value**: `checked`

**Values**: `checked, unchecked`

## Save thumbnail as file
**Default value**: `unchecked`

**Values**: `checked, unchecked`

## Keep unmerged files
**Default value**: `unchecked`

**Values**: `checked, unchecked`

## Spoof user-agent
**Default value**: `checked`

**Values**: `checked, unchecked`

## Split playlists into separate videos
**Default value**: `less than 50 videos`

**Values**: `never, less than 50 videos, less than 100 videos, less than 150 videos, less than 200 videos`