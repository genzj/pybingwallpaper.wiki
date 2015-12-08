PyBingWallpaper can help Bing wallpaper fans build picture gallery by collecting and keeping every image. 

## Keep Every Wallpaper Image Files ##

The tool will download and update OS wallpaper periodically when running in the background. By default, wallpaper image file will always be replaced by the latest to reduce disk occupation. To keep all downloaded images, either set `keep_file_name = True` in the configuration file, or invoke pybingwallpaper with parameter `-k`.

## Download Accompanying Wallpaper ##

Some markets (i.e. `en-ww`) releases same picture but with different logos (English "bing" and Chinese "必应" respectively). To download both of them, set following two fields in the configuration file:

    market = en-ww
    collect = accompany

Or invoke the command line program with argument `--collect=accompany`.
It's recommended to use it with `keep_file_name = True`, otherwise only accompanying image files will be kept while original image file will still be replaced by the latest file.

## Download Bing homepage videos ##

Thank @zulrak1 for pointing out the interesting update of Bing (#34) that

> More and more Bing homepages are becoming animated. That is done with videos in format .mp4 (also in .ogv).

To download video files with wallpaper, add `video` or `hdvideo` to `collect` option which download the normal or high-resolution video files respectively if any of them exist. Command line users can get same result by `--collect=video` or `--collect=hdvideo` arguments.

## Collect Multiple Items ##

The `accompany`, `video` and `hdvideo` options are independent from each other. One can choose to collect any combination of them by specifying desired items as comma-separated list in the configuration, for example:

    collect = accompany,hdvideo

will collect accompany pictures and high-resolution videos. Command line users can achieve the same goal by specifying arguments more than once, like `BingWallpaper.exe --collect=accompany --collect=hdvideo`.

## Collect Images Into Database ##

Please refer to [Collect Images Into Database](Collect-Images-into-Database)