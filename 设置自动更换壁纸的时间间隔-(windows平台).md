1. 安装时请勾选`系统启动时执行`
![install-startup](https://raw.github.com/genzj/pybingwallpaper/master/wiki/pics/install-startup.png)

2. 安装完成后，开始菜单中`启动`文件夹内会出现名为`PyBingWallpaper`的快捷方式
3. 右键点击此快捷方式，选择`属性`
![startup-lnk-properties](https://raw.github.com/genzj/pybingwallpaper/master/wiki/pics/startup-property.png)

4. 在属性对话框中，`目标`一栏内，有类似如下所示的字符串：

        "C:\Program Files\Genzj\PyBingWallpaper\BingWallpaper.exe" -b -c uk

5. 在此字符串后加上`--interval N`参数以调节自动检查新背景的间隔时间（默认为12小时），如改为每2小时检查一次：

        "C:\Program Files\Genzj\PyBingWallpaper\BingWallpaper.exe" -b -c uk --interval 2

6. 点击确定后注销并重新登录即可生效