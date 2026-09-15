# CineCircuit 使用指南

**从连接网盘到自动入库，一步步搭建自己的媒体工作流。**

CineCircuit 是面向自建媒体库的自动化管理工具，将影视发现、资源订阅、下载与转存、媒体整理、元数据生成、STRM 同步和播放服务连接起来。

![CineCircuit 的媒体处理流程](https://raw.githubusercontent.com/misthanl/cinecircuit-docs/main/assets/workflow.svg)

## 从这里开始

| 你想做什么 | 阅读文档 |
| --- | --- |
| 先了解能做什么 | [功能概览](https://github.com/misthanl/cinecircuit-docs/wiki/%E5%8A%9F%E8%83%BD%E6%A6%82%E8%A7%88) |
| 首次安装、创建管理员 | [部署与初始化](https://github.com/misthanl/cinecircuit-docs/wiki/%E9%83%A8%E7%BD%B2%E4%B8%8E%E5%88%9D%E5%A7%8B%E5%8C%96) |
| 配置访问地址、刮削、命名规则 | [基础配置](https://github.com/misthanl/cinecircuit-docs/wiki/%E5%9F%BA%E7%A1%80%E9%85%8D%E7%BD%AE) |
| 连接本地目录或网盘 | [存储与账号](https://github.com/misthanl/cinecircuit-docs/wiki/%E5%AD%98%E5%82%A8%E4%B8%8E%E8%B4%A6%E5%8F%B7) |
| 连接站点与下载器 | [站点与下载器](https://github.com/misthanl/cinecircuit-docs/wiki/%E7%AB%99%E7%82%B9%E4%B8%8E%E4%B8%8B%E8%BD%BD%E5%99%A8) |
| 搜索影视、自动追剧 | [搜索与订阅](https://github.com/misthanl/cinecircuit-docs/wiki/%E6%90%9C%E7%B4%A2%E4%B8%8E%E8%AE%A2%E9%98%85) |
| 整理文件、生成 STRM | [整理与同步](https://github.com/misthanl/cinecircuit-docs/wiki/%E6%95%B4%E7%90%86%E4%B8%8E-STRM-%E5%90%8C%E6%AD%A5) |
| 接入媒体服务器并播放 | [媒体服务器与播放](https://github.com/misthanl/cinecircuit-docs/wiki/%E5%AA%92%E4%BD%93%E6%9C%8D%E5%8A%A1%E5%99%A8%E4%B8%8E%E6%92%AD%E6%94%BE) |
| 安装插件、通知与日常维护 | [插件与运行管理](https://github.com/misthanl/cinecircuit-docs/wiki/%E6%8F%92%E4%BB%B6%E4%B8%8E%E8%BF%90%E8%A1%8C%E7%AE%A1%E7%90%86) |
| 配置不生效、任务失败、无法播放 | [常见问题](https://github.com/misthanl/cinecircuit-docs/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98) |

## 第一次使用，建议走这条路线

1. 部署应用，创建管理员。
2. 配好刮削服务和 STRM 直连地址。
3. 连接一个存储账号，确认可以浏览目录。
4. 选择少量有权使用的媒体文件，跑通整理、同步和播放。
5. 再连接资源来源与下载器，开启自动订阅。

已有网盘媒体库的用户，可以先跳过站点、下载器与订阅配置，直接阅读存储、同步和播放章节。

## 文档与图片说明

- 本版依据 **2026-09-15 的项目代码**编写，核对版本为 `e8f6913`。不同版本的字段和入口可能略有差异。
- 界面图片由当前前端实际渲染，使用独立演示数据，右下角带有“Wiki 演示”标识。图片展示配置位置，不代表真实账号已连接或任务已执行成功。
- 文档内的域名、IP、目录和影视名称都是示例，使用时应替换。
- 本仓库维护 CineCircuit 的公开使用文档，包含 Markdown 和配图；阅读不依赖私有源码仓库。

本项目不提供影视内容。请使用自己有权访问、管理和播放的媒体。
