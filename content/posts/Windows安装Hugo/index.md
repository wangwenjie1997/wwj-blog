---
title: "Windows安装Hugo"
date: 2026-12-03T10:00:00+08:00
draft: false
tags: [hugo]
---

简单记录windows安装Hugo的过程

## 基础说明
Hugo官网: https://gohugo.io/


## 下载
从[GitHub](https://github.com/gohugoio/hugo)下载安装包。这里选择`hugo_0.171.0_windows-amd64.zip`。下载下来的压缩包内容如下
![1](1.jpg)
把压缩包解压到`D:\hugo\bin`下(理论上只需要hugo.exe就行)
![2](2.jpg)

## 配置环境变量
在`环境变量 > 系统变量 > Path`里添加`D:\hugo\bin`
![3](3.jpg)

## 安装验证
在cmd执行`hugo version`
![4](4.jpg)