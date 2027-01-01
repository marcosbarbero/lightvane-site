---
layout: lightvane
lang: zh-Hans
title: "Lightvane 隐私政策"
description: "Lightvane 在手机上保存什么，为获取预报发送什么，服务器为通知保存什么，以及如何全部删除。"
updated: "2027-01-01T21:55:00+00:00"
permalink: /zh-hans/privacy-policy/
key: privacy
---

# Lightvane 隐私政策

**最后更新：** 2027年1月1日

Lightvane 是 Marcos Barbero 开发的 iPhone 和 Android App。Marcos Barbero 是常驻荷兰的独立开发者，其企业 Barbero Software Consulting 是本文所述数据的负责人，地址见[使用条款]({{ site.baseurl }}/zh-hans/terms/)。问题和请求请发送至 **[{{ site.data.lightvane_site.email }}](mailto:{{ site.data.lightvane_site.email }})**。

## 要点

- 没有账户。Lightvane 不知道你的姓名和邮箱。
- 没有广告，没有使用分析，没有跟踪，也绝不出售数据。
- 地点和地点名称保存在手机上。
- 获取预报时，App 会把地点的坐标发送到我们的服务器。
- 只有开启通知后，服务器才会保存地点，精度约为一公里，不含名称。关闭通知后，服务器会将其删除。

## 保存在手机上的内容

地点的名称和精确坐标，每个地点关注哪些现象，到那里需要多久，设置的闹钟，以及最近的预报。

删除 App 就会删除这些内容。如果手机有备份，Apple 或 Google 可能会把它们存入你自己账户下的备份。我们看不到那份备份。

## 位置信息

只有轻点**使用我的位置**时，Lightvane 才会请求大致位置，而且仅限使用 App 期间。这个位置会成为地点之一。Lightvane 不会跟踪你的行踪。

查询该地点的名称或搜索其他地点时，App 使用手机自带的服务：iPhone 上是 Apple 的，Android 上是 Google 的。Apple 或 Google 会因此收到坐标或输入的文字。我们的服务器绝不会收到输入的文字。

## 发送到服务器的内容

我们的服务器与同一开发者的另一款 App Viewpoint 共用，运行在位于欧盟境内的自有设备上。

| 何时 | 发送什么 | 保存什么 |
|---|---|---|
| 查看地点时 | 该地点的坐标 | 我们会短时间保存该点的预报，位置取整到约 100 米，供其他人使用。其中没有任何信息表明是谁查询的 |
| App 连接时，大约每天一次 | 由 Apple 或 Google 出具的证明，表明这是正版 Lightvane，并附有这份 App 的随机编号 | 什么都不保存。证明核对后即丢弃 |
| 开启通知时 | 地点，以及何时通知 | 我们会保存下一节列出的内容 |
{: .stack}

和所有服务器一样，我们的服务器也能看到 IP 地址。它用 IP 地址拦截大量涌入的请求。IP 地址可能与时间和请求类型一起出现在技术日志中，但不含地点。这些日志只用于保障服务安全运行。

## 通知

允许通知后，手机休眠时需要由服务器关注预报。为此，服务器会保存：

- Apple 或 Google 为手机分配的通知地址，以及这份 App 的随机编号
- **精度约为一公里**的地点，不含名称；以及每个地点关闭了哪些现象、到那里需要多久、设置了哪些闹钟
- 时区、希望收到消息的时间，以及免打扰时段
- 已经通知过的内容，以及选择不再接收的内容

这些内容不作他用。出现以下情况时会删除：

- 在 Lightvane 中关闭通知
- Apple 或 Google 告知我们，手机上已没有这款 App
- App 连续 90 天没有连接。

此后，数据库备份中可能还会保留约两周。

发送到手机的消息包含现象、时间和地点的随机编号。名称由手机自行补上。

## 地图（尚未推出）

Lightvane 目前还没有地图，我们正在开发。推出之后，它会发送以下信息。

App 每次显示地图时，手机会直接从两项服务下载内容：地图本身来自 OpenFreeMap，使用 OpenStreetMap 的数据；山脉等地形来自 Mapzen 的 Terrain Tiles，由 Amazon Web Services 托管。这两项服务会看到你的 IP 地址，以及打开的是地图的哪一部分，可能就是你的地点周围的区域。它们不会收到地点本身，也不会收到地点名称。这些地图内容不经过我们的服务器。

详情请参阅 [OpenFreeMap](https://openfreemap.org/privacy/) 和 [Amazon Web Services](https://aws.amazon.com/privacy/) 的隐私政策。

## 还有谁会收到信息

| 谁 | 什么 | 为什么 |
|---|---|---|
| Open-Meteo | 取整到约 100 米的坐标，由我们的服务器发送。绝不包含 IP 地址 | 天气和海况预报 |
| Apple (iPhone) | 正版证明、地点搜索、通知 | 这些是手机自带的服务 |
| Google (Android) | 正版证明、地点搜索、通过 Firebase Cloud Messaging 发送的通知 | 这些是手机自带的服务 |
| Cloudflare | App 与服务器之间的连接经由它传输，包含 IP 地址 | 防护和加密 |
| OpenFreeMap（地图推出后） | IP 地址，以及打开的是地图的哪一部分 | 地图 |
| Amazon Web Services（地图推出后） | IP 地址，以及打开的是地图的哪一部分 | 地图上的地形 |
| GitHub | 打开本网站时的 IP 地址 | 托管这些网页 |
{: .stack}

Apple、Google、Cloudflare、GitHub 和 Amazon 可能依据各自的隐私政策，在欧盟以外处理这些数据。

如果在手机设置中允许，App 崩溃时 Apple 或 Google 也会向我们发送报告。Lightvane 不会往报告里添加任何内容。

## 邮件

来信只用于回复和解决问题，不再需要时就会删除。

## 你的权利

根据欧盟《通用数据保护条例》(GDPR)，我们可以使用这些数据，是因为提供所请求的内容（预报或通知）离不开它们。技术日志的依据，则是我们在保障服务安全、正常运行方面的正当利益。位置和通知的权限在手机上授予，也可以随时在手机上撤回。

你可以索取自己数据的副本，要求更正或删除，也可以反对我们使用。要删除服务器上保存的内容，最快的办法是关闭通知。由于没有账户，我们通常不知道哪条记录属于谁，因此可能无法找到。

你也可以向所在国家或地区的数据保护机构投诉。在荷兰，该机构是 [Autoriteit Persoonsgegevens](https://autoriteitpersoonsgegevens.nl)。

## 儿童

Lightvane 并非面向儿童，我们也不会有意收集儿童的任何信息。

## 变更

如果 Lightvane 的新版本改变了本文所述内容，本页面和顶部的日期会在该版本发布前更新。
