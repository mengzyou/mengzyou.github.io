---
title: "隐私政策"
date: 2026-12-10T00:00:00+08:00
description: Personal Mail Helper 如何处理 Google 账号数据。
---

## 概述

本站承载 **Personal Mail Helper** 的隐私政策。该应用是一个个人使用的 Google OAuth
应用，用于通过本地自动化工具读取和管理站点所有者本人的 Google 账号数据
（Gmail、日历、云端硬盘、联系人、表格和文档）。

本应用仅由本站所有者一人使用（[mengz.you@gmail.com](mailto:mengz.you@outlook.com)）。

## 我们访问的数据

当你（所有者）授权本应用时，Google 会授予以下权限。本应用只申请实现你所请求的
功能所必需的权限：

| 权限范围 | 用途 |
|---|---|
| `gmail.readonly` | 读取邮件标题和正文，以便搜索、阅读和汇总邮件 |
| `gmail.send` | 应你明确要求发送邮件 |
| `gmail.modify` | 应你明确要求修改标签（标记已读、归档、移入回收站） |
| `calendar` | 列出并读取你的日历事件 |
| `drive` | 列出并读取云端硬盘中的文件 |
| `contacts.readonly` | 读取你的联系人 |
| `spreadsheets` | 读取和更新 Google 表格 |
| `documents` | 读取 Google 文档 |

## 数据的使用方式

- 访问令牌仅用于在你 behalf（代表你本人）调用上表所列的 Google API。
- 检索到的内容仅在所有者本机的内存中处理，用于生成你所要求的汇总、报告或执行动作。
- 任何 Google 用户数据都不会被传输到、存储在、或分享给任何第三方服务、分析服务
  或广告网络。

## 存储与保留

- OAuth 凭据保存在所有者本机的 `~/.hermes/google_token.json`，文件权限仅限所有者本人。
- 保存的凭据**绝不**会被提交到版本控制、上传到公开仓库或传往其他任何地方。
- 应用检索到的邮件内容不会超出当前请求会话被持久化保存。你可以随时撤销授权；
  撤销授权后，已保存的凭据即刻失效。
- 由于本应用为个人单用户性质，未使用任何分析、遥测或使用追踪脚本。

## 数据共享

本应用访问的 Google 用户数据**不会**被出售、出租或分享给第三方。数据仅由所有者本人在
Google API 内部访问。

## 数据保留与删除

- 如需永久删除已保存的 OAuth 凭据，请删除 `~/.hermes/google_token.json` 文件，
  并在 [myaccount.google.com/permissions](https://myaccount.google.com/permissions)
  撤销本应用。
- 在 Google 账号页面撤销访问会立即使本应用签发的所有令牌失效。

## 政策变更

随着应用权限范围或行为的变化，本政策可能随之更新。下方"最后更新"日期反映的是
最近一次修订时间。

## 联系方式

有关本政策或本应用的疑问，请联系
[mengz.you@outlook.com](mailto:mengz.you@outlook.com)。

---

最后更新：2026 年 12 月 10 日
