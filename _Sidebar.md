## ProcessDB实时数据库

* [介绍](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#processdb)
    * [概述](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#processdb%E6%A6%82%E8%BF%B0)
    * [系统特点](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E7%B3%BB%E7%BB%9F%E7%89%B9%E7%82%B9)
    * [安装](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%AE%89%E8%A3%85processdb)
    * [excel插件](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#excel%E6%8F%92%E4%BB%B6)
    * [申请和使用注册码](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E7%94%B3%E8%AF%B7%E5%92%8C%E4%BD%BF%E7%94%A8%E6%B3%A8%E5%86%8C%E7%A0%81)
    * [卸载](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%8D%B8%E8%BD%BDprocessdb)
* [链接ProcessDB](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E9%93%BE%E6%8E%A5processdb)
* [数据库](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E6%95%B0%E6%8D%AE%E5%BA%93)
    * [库](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%BA%93)
    * [表](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E8%A1%A8)
    * [测点](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E6%B5%8B%E7%82%B9)
    * [导入导出和同步数据库](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%AF%BC%E5%85%A5%E5%AF%BC%E5%87%BA%E5%92%8C%E5%90%8C%E6%AD%A5%E6%95%B0%E6%8D%AE%E5%BA%93)
* [安全管理](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%AE%89%E5%85%A8%E7%AE%A1%E7%90%86)
    * [用户](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E7%94%A8%E6%88%B7)
    * [角色](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E8%A7%92%E8%89%B2)
    * [黑白名单](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E9%BB%91%E7%99%BD%E5%90%8D%E5%8D%95)
    * [命令管理](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%91%BD%E4%BB%A4%E7%AE%A1%E7%90%86)
* [存储管理](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%AD%98%E5%82%A8%E7%AE%A1%E7%90%86)
    * [卷管理](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%8D%B7%E7%AE%A1%E7%90%86)
    * [历史数据](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%8E%86%E5%8F%B2%E6%95%B0%E6%8D%AE)
* [还原点管理](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E8%BF%98%E5%8E%9F%E7%82%B9%E7%AE%A1%E7%90%86)
    * [元数据还原点](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%85%83%E6%95%B0%E6%8D%AE%E8%BF%98%E5%8E%9F%E7%82%B9)
    * [历史数据还原点](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%8E%86%E5%8F%B2%E6%95%B0%E6%8D%AE%E8%BF%98%E5%8E%9F%E7%82%B9)
* [计划任务管理](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E8%AE%A1%E5%88%92%E4%BB%BB%E5%8A%A1%E7%AE%A1%E7%90%86)
    * [自定义任务](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E8%87%AA%E5%AE%9A%E4%B9%89%E4%BB%BB%E5%8A%A1)
    * [系统定时任务](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E7%B3%BB%E7%BB%9F%E5%AE%9A%E6%97%B6%E4%BB%BB%E5%8A%A1)
    * [待处理任务](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%BE%85%E5%A4%84%E7%90%86%E4%BB%BB%E5%8A%A1)
* [可靠性管理](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%8F%AF%E9%9D%A0%E6%80%A7%E7%AE%A1%E7%90%86)
    * [双机热备](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%8F%8C%E6%9C%BA%E7%83%AD%E5%A4%87)
    * [集群](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E9%9B%86%E7%BE%A4)
* [告警管理](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%91%8A%E8%AD%A6%E7%AE%A1%E7%90%86)
* [在线用户](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%9C%A8%E7%BA%BF%E7%94%A8%E6%88%B7)
* [工作线程](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%B7%A5%E4%BD%9C%E7%BA%BF%E7%A8%8B)
* [系统配置](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E7%B3%BB%E7%BB%9F%E9%85%8D%E7%BD%AE)
* [双机热备](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#%E5%8F%8C%E6%9C%BA%E7%83%AD%E5%A4%87-1)
* [CMD命令](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessDB#cmd%E5%91%BD%E4%BB%A4)
## ProcessGateway数据采集网关

* [介绍](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#%E4%BB%8B%E7%BB%8D)
    * [概述](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#%E6%A6%82%E8%BF%B0)
    * [产品特性](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#%E4%BA%A7%E5%93%81%E7%89%B9%E6%80%A7)
    * [Gateway界面](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#gateway%E7%95%8C%E9%9D%A2)
* [安装与卸载](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#%E5%AE%89%E8%A3%85%E4%B8%8E%E5%8D%B8%E8%BD%BD)
    * [安装](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#%E5%AE%89%E8%A3%85)
    * [注册](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#%E6%B3%A8%E5%86%8C)
    * [登录](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#%E7%99%BB%E5%BD%95)
    * [ProcessDBMonitor](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#processdbmonitor)
* [快速上手](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B)
    * [设备分类](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#%E8%AE%BE%E5%A4%87%E5%88%86%E7%B1%BB)
        * [OPC通道](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#opc%E9%80%9A%E9%81%93)
        * [SERIAL通道](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#serial%E9%80%9A%E9%81%93)
        * [SIMULATOR通道](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#simulator%E9%80%9A%E9%81%93)
        * [TCP通道](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#tcp%E9%80%9A%E9%81%93)
* [目标服务器](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#%E7%9B%AE%E6%A0%87%E6%9C%8D%E5%8A%A1%E5%99%A8)
    * [ProcessDB](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#processdb)
    * [ProcessCloud](https://github.com/ProcessIOT/ProcessIOT/wiki/ProcessGateway#processcloud)



* [3.0 Migration Guide](https://github.com/onevcat/Kingfisher/wiki/Kingfisher-3.0-Migration-Guide)
* [2.0 Migration Guide](https://github.com/onevcat/Kingfisher/wiki/Kingfisher-2.0-Migration-Guide)
## Migration Guide

* [3.0 Migration Guide](https://github.com/onevcat/Kingfisher/wiki/Kingfisher-3.0-Migration-Guide)
* [2.0 Migration Guide](https://github.com/onevcat/Kingfisher/wiki/Kingfisher-2.0-Migration-Guide)

## Communication

* [FAQ](https://github.com/onevcat/Kingfisher/wiki/FAQ)
* [Ask a question](http://stackoverflow.com/search?q=kingfisher)
* [Submit an issue](https://github.com/onevcat/Kingfisher/issues/new)
* [Open a pull request](https://github.com/onevcat/Kingfisher/compare)

## Information

* [Change Log](https://github.com/onevcat/Kingfisher/blob/master/CHANGELOG.md)
