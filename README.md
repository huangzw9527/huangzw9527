# huangzw · Site Reliability Engineer

我是一名 SRE 运维工程师，主要关注 Linux 运维自动化和日志可观测性。在 EVK 项目里，我把探针交付、配置核对和执行回执放进同一个控制台，方便值班时查清一台主机采了哪些日志、按哪个版本配置、最终写进哪个索引。

## 专业认证

- **[CKA · Certified Kubernetes Administrator](https://www.credly.com/badges/fba8be5b-f1ee-40c3-b2a9-7bc7a3cafb98/public_url)**（Kubernetes 认证管理员）
- **[RHCE · Red Hat Certified Engineer](https://www.credly.com/badges/b6825040-0e0e-4a1f-ac57-481dcd7ea4d9/public_url)**（红帽认证工程师）

## AI 辅助工程实践

我近期的大部分项目都使用 OpenAI Codex 协作完成。在 EVK 里，我先把值班时遇到的问题写成验收条件，再和 Codex 一起实现 Python 控制台、调整 Vector 配置、编写回归测试。

例如，同一条 HTTP 504 日志被重复投递，告警应该只计一次；两个 Kafka 区域恰好出现同一分区和位点，两条日志又都应该保留。公开作品里的回放测试覆盖了这两种情况，可以检查实际写入的文档和最终的告警计数。[查看回放测试](https://github.com/huangzw9527/evk-sre-lab/blob/main/tests/test_lab.py)

我大约在 **2024 年 5 月**首次付费订阅 ChatGPT，目前使用的订阅等级是 **ChatGPT Pro**。

## 代表项目 · EVK 日志平台

EVK 使用 Vector 采集日志，通过区域 Kafka 汇聚到 Elasticsearch，供 Kibana 查询。打开公开控制台，可以选一台实验主机，生成探针清单，再从执行历史找到这次操作的回执。仓库还提供跨网段排查手册，以及三轮百万条单机 Vector 回放的原始数据和复跑方法。

[在线体验控制台](https://huangzw9527.github.io/evk-sre-lab/) · [查看项目源码](https://github.com/huangzw9527/evk-sre-lab) · [阅读压测报告](https://github.com/huangzw9527/evk-sre-lab/blob/main/docs/capacity.md)
