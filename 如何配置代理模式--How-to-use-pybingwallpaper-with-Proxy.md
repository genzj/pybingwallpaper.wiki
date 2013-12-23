1. 安装pybingwallpaper 1.4.2 以上版本
[1.4.2 百度盘下载地址](http://pan.baidu.com/s/1mg0mYq0)
[1.4.2 dropbox 下载地址](https://www.dropbox.com/s/fvkkeehfai1rgw1/pybingwp-1-4-2.exe)

2. 打开开始菜单中`PyBingWallpaper`->`Edit Configuration`。如果安装时未添加开始菜单项，请用记事本打开安装目录下的settings.conf文件。

3. 找到并修改Proxy部分，将`proxy_server`和`proxy_port`分别设为具体的代理服务器URL及端口，如有密码，请在`proxy_username`和`proxy_password`中指定。如果用户名中需要指定域，请使用类似`proxy_username = `的形式。例如
    [Proxy]
    proxy_username = domain\user
    proxy_server = http://123.123.123.123
    proxy_password = pass
    proxy_port = 8000

4. 目前支持http及https代理，支持basic和ntlm认证方式。*但ntlm库中存在bug，ntlm认证并不稳定，该问题还待解决。*如果NTLM认证环境下不能正常工作，建议先结合[proxifier](http://hanzify.org/software/13717.html)使用。