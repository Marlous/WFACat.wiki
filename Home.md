# Welcome to the WFACat wiki!

## 问题一：配置中的授权连接该怎样获取？
参考我的博文：[《通过微博手机客户端爬取数据的分析》](https://marlous.github.io/2019/04/04/通过微博手机客户端爬取数据的分析/)

## 问题二：MySQL 数据库字符编码设置。
需要将 MySQL 的字符编码设置成 utf8mb4 才能写入，不然可能会因为 Emoji 表情无法写入而报错。
