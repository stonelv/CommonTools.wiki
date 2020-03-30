# 问题
部署.net web程序到iis后，访问时报编译错误：
**The compiler failed with error code -2146232576。**<br>
google一通也没有找到合适的解决方案，可能我的环境比较特殊。

# 原因
经过两个小时的排查，最后才发现是CodeDom的问题，<br>
这个项目居然引用了Microsoft.CodeDom.Providers.DotNetCompilerPlatform，并且用其进行动态编译。<br>
没有找到引用CodeDom的原因。。<br>
发布到服务器上报错可能是因为缺少CodeDom相关的组件导致动态编译报错。<br>
从配置文件中去掉这个动态编译的配置，问题解决。

# 总结
* 报错信息是很重要的依据，大部分时候是可靠的。
* 问题排查超过30分钟就有可能钻进牛角尖，要跳出来休息一下再继续。