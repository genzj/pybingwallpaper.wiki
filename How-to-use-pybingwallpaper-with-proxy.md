1. Please install 1.4.2 or above
    * [1.4.2 from Baidu Netdisk](http://pan.baidu.com/s/1mg0mYq0)
    * [1.4.2 from Dropbox](https://www.dropbox.com/s/fvkkeehfai1rgw1/pybingwp-1-4-2.exe)

2. Open `PyBingWallpaper`->`Edit Configuration` from start menu. If start menu shortcut not created during installation, please open the `settings.conf` in the installation path with text editor like notepad.exe.

3. Find `[Proxy]` section，set `proxy_server` and `proxy_port` to proxy server URL and port respectively. Optionally `proxy_username` and `proxy_password` can be used to specify username and password for proxy authentication. Domain can also be set as `proxy_username = `. For example:


        [Proxy]
        proxy_username = domain\user
        proxy_server = http://123.123.123.123
        proxy_password = pass
        proxy_port = 8000

4. Please save then run `PyBingWallpaper Commandline Mode` from start menu to validate the configuration. It's supposed to return `all done. enjoy your new wallpaper`.

5. If proxy server can be used in IE but pybingwallpaper always return failure with same URL and port, the proxy may require NTLM authentication. Please fill Windows login username and password into `proxy_username` and `proxy_password` respectively and retry. Every time Windows password is changed, this configuration must be updated accordingly.

6. Currently http and https proxy are supported. And basic and ntlm are supported for authentication. **However NTLM lib is not stable enough!** Please try [proxifier](http://hanzify.org/software/13717.html) if problems occur under NTLM environment.