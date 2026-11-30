# huangzw · Site Reliability Engineer

我是一名 SRE 运维工程师，主要关注 Linux 运维自动化和日志可观测性。

## 代表项目 · EVK 日志平台

[![EVK 运维控制台任务台，包含探针生成、配置更新和执行回执。点击进入在线演示。](https://raw.githubusercontent.com/huangzw9527/evk-sre-lab/main/docs/console-preview.png)](https://huangzw9527.github.io/evk-sre-lab/)

**[在线演示](https://huangzw9527.github.io/evk-sre-lab/)** · **[项目源码](https://github.com/huangzw9527/evk-sre-lab)** · **[压测报告](https://github.com/huangzw9527/evk-sre-lab/blob/main/docs/capacity.md)**

在 EVK 项目里，我把探针交付、配置核对和执行回执放进同一个控制台，方便值班时查清一台主机采了哪些日志、按哪个版本配置、最终写进哪个索引。

EVK 使用 Vector 采集日志，通过区域 Kafka 汇聚到 Elasticsearch，供 Kibana 查询。仓库还提供跨网段排查手册，以及三轮百万条单机 Vector 回放的原始数据和复跑方法。

## 专业认证

<p>
  <a href="https://www.credly.com/badges/fba8be5b-f1ee-40c3-b2a9-7bc7a3cafb98/public_url"><img src="https://images.credly.com/images/8b8ed108-e77d-4396-ac59-2504583b9d54/cka_from_cncfsite__281_29.png" width="144" alt="CKA 官方徽章"><br>
  <strong>CKA · Certified Kubernetes Administrator</strong>（Kubernetes 认证管理员）</a>
</p>

<p>
  <a href="https://www.credly.com/badges/b6825040-0e0e-4a1f-ac57-481dcd7ea4d9/public_url"><img src="https://images.credly.com/images/bea533f4-c585-4240-9b7f-3d20c4fdb489/blob" width="144" alt="RHCE 官方徽章"><br>
  <strong>RHCE · Red Hat Certified Engineer</strong>（红帽认证工程师）</a>
</p>

## AI 辅助工程实践

我近期的大部分项目都使用 OpenAI Codex 协作完成。在 EVK 里，我先把值班时遇到的问题写成验收条件，再和 Codex 一起实现 Python 控制台、调整 Vector 配置、编写回归测试。

我于 **2025 年 3 月**订阅了 **ChatGPT Pro**，目前使用的仍是 Pro 套餐。
