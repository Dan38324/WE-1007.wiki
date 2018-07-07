## 本项目已完成：
### 部署在腾讯云服务器上
云服务器的配置环境如下：tomcat9.0 ，java8，MySQL5.7.20，将以上软件安装到服务器，并配置好环境变量，MySQL账户：root，密码：1234
修改tomcat下面的conf\server.xml文件 添加虚拟目录（修改host这个菜单下面的context标签），修改tomcat下面的conf\web.xml文件 修改网站默认启动页面。
### 完成域名绑定
登录腾讯云主页将www.liuxv.cn这个域名解析到云服务器上，修改tomcat下面的conf\server.xml文件 添加云解析信息
### 实现正常功能需求
将war包部署到tomcat下的webapp下面，启动tomcat。
[ 网站部署链接](http://www.liuxv.cn/login)
