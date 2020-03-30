今天部署.net web程序到iis时遇到一个奇怪的问题：
***
**The compiler failed with error code -2146232576。**
***
google一通也没有找到合适的解决方案，可能我的环境比较特殊。

经过两个小时的排查，最后才发现是CodeDom的问题，
这个项目居然引用了Microsoft.CodeDom.Providers.DotNetCompilerPlatform，并且进行动态编译。
没有找到引用CodeDom的原因。。

发布到服务器上报错可能是因为缺少CodeDom相关的组件导致动态编译报错。
从配置文件中去掉这个动态编译的配置，问题解决。

也算是一个坑吧。。