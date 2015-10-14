### Release ###

Since 1.4.4b01, pybingwallpaper supports saving images and their descriptions into a sqlite3 database file.

To activate this feature, please upgrade your application to 1.4.4 or higher versions.

[Global (Dropbox)](https://www.dropbox.com/s/sq9bhzu4x1mg71y/pybingwp-1-4-4b01.exe)

[Mirror in China (Baidu Pan)](http://pan.baidu.com/s/1mgqMvUC)

### Configuration ###
Please edit your configuration and add (if not exists) or change following section:

    [Database]
    database_file = c:/Documents and Settings/genzj/MyBingWallpapers/history-201404.db

It will creates a SQLite3 database "history-201404.db" in my default image collection folders. You may want to change `genzj` to your username, or put the database in another folder.

You can also use command line option `--database-file` to configure the same switch.

### Enjoy your collection ###
You can open the database with any SQLite3 browser, or build a website for it. For Windows users, I personally recommend `SQLite Expert Personal` edition which is free and powerful. You can find it [Here](http://www.sqliteexpert.com/download.html). Remember to download the **Personal Edition** if you have no plan to pay for the software.

After installation, you can open your database in SQLite Expert with the `File->Open Database` menu and choose your .db file in the following windows.

![Open your database in SQLite Expert](https://raw.githubusercontent.com/genzj/pybingwallpaper/rev_1_4_dev/wiki/pics/database/open-database.png)

All bing.com wallpaper records are stored in a table named "BingWallpaperRecords". By selecting the table in the tree view of left panel, you can examine all records in the `Data` page.

![Tree view and data tab](https://raw.githubusercontent.com/genzj/pybingwallpaper/rev_1_4_dev/wiki/pics/database/tree-view-and-data-tab.png)

To view/edit details of a certain record, simply double click it. 

![Check a record by double click it](https://raw.githubusercontent.com/genzj/pybingwallpaper/rev_1_4_dev/wiki/pics/database/view-record.png)

To view/export downloaded wallpapers, click `Image Editor` button at the bottom of record editor.

![Open 'Image Editor' to view or export(save) the image](https://raw.githubusercontent.com/genzj/pybingwallpaper/rev_1_4_dev/wiki/pics/database/view-image.png)


### Best Practices ###
* The database file would be huge (in my Windows, ~36MB with 60 images at 1920x1200 resolution) after storing lots of images in it. Consider creating new files by assign new file with `database_file` periodically (monthly, yearly, etc.). 
