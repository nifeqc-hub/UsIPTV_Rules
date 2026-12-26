# HulTV 规则订阅

在 HulTV 对应的规则库选择「添加规则包」，输入下列 JSON 直链，预览后选择订阅。tvOS 和 Android TV 可以使用相同地址。

## 频道规则

按以下顺序订阅所有分包，保留基础规则优先级。每个分包使用独立的稳定 ID。

- [channels-01.json](https://raw.githubusercontent.com/nifeqc-hub/UsIPTV_Rules/main/hultv/rules/channels-01.json) · 994 条名称匹配规则
- [channels-02.json](https://raw.githubusercontent.com/nifeqc-hub/UsIPTV_Rules/main/hultv/rules/channels-02.json) · 1000 条名称匹配规则
- [channels-03.json](https://raw.githubusercontent.com/nifeqc-hub/UsIPTV_Rules/main/hultv/rules/channels-03.json) · 821 条名称匹配规则

## 节目规则

- [programmes.json](https://raw.githubusercontent.com/nifeqc-hub/UsIPTV_Rules/main/hultv/rules/programmes.json) · 110 条节目规则、14 个分类

节目规则匹配应用已取得的节目表。

## 精选节目规则

- [curated-programmes.json](https://raw.githubusercontent.com/nifeqc-hub/UsIPTV_Rules/main/hultv/rules/curated-programmes.json) · 280 项精选节目，按指定频道和节目标题匹配，需要支持 v2 规则包的客户端。
- [AtomGit 国内镜像和订阅直链](https://atomgit.com/Cyberpsychosis77/hultv-rules/blob/main/SUBSCRIPTIONS.md)

## 精选节目目录

[curated.json](reference/curated.json) 保留 280 项内置精选的指定频道、标题条件和介绍。此文件用于查阅，精选匹配由 HulTV 内置索引执行。

此目录发布频道和节目识别数据。直播地址、节目表、账户凭据、应用源码与本地封面均未纳入。
