PyBingWallpaper can help bing wallpaper fans build picture gallery by collecting and keeping every images. 

## Keep Every Wallpaper Image Files ##

The tool will download and update OS wallpaper periodically when running in background. By default wallpaper image file will always be replaced by the latest to reduce disk occupation. To keep all downloaded images, either set `keep_file_name = True` in configuration file, or invoke pybingwallpaper with parameter `-k`.

## Download Accompanying Wallpaper ##

Some markets (i.e. `en-ww`) releases same picture but with different logos (English "bing" and Chinese "必应" respectively). To download both of them, set following two fields in the configuration file:

    market = en-ww
    size_mode = collect

It's highly recommended to use it with `keep_file_name = True`, otherwise only accompanying image files will be kept while original image file will still be replaced by latest file.

## Collect Images Into Database ##

Please refer to [Collect Images Into Database](Collect-Images-into-Database)
