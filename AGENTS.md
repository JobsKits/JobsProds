# JobsProds · 维护规约

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#%E5%89%8D%E8%A8%80)
- [一、总览必须同任务更新](#readme-sync)
- [二、产品根 README](#product-readmes)
- [三、多环境部署同步](#deployment-parity)

</details>
<!-- jobs-toc:end -->

---

## 🔥 <span id="前言">前言</span>

本规约适用于 `JobsProds/` 及全部子目录，沿用用户全局规则和各工程的专项约定。

## 一、<span id="readme-sync">总览必须同任务更新</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 只要在本目录范围内新增、修改、删除、重命名或迁移任何内容，必须在同一任务中实际同步更新根 [README.md](./README.md)。子工程文档更新不能代替根总览更新。
- 按实际变更更新工程数量、名称、目录、用途、版本划分、当前功能与验收状态及文档入口；保留无关正文，不以更新日期或过程流水代替实质同步。
- 产品的客户端版本、实施标段与当前完成度分别说明，规划能力与已验收能力分别标明；工程计数以一级产品工程为单位。
- 交付前核对根总览与真实目录、对应工程说明及本次修改一致，检查相对链接和章节锚点有效。

## 二、<span id="product-readmes">产品根 README</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 新增、重整或核对 `JobsProds/` 下任何产品的根 `README.md` 或父产品总览时，先读本机 [jobs-product-readme](</Users/jobs/.agents/skills/jobs-product-readme/SKILL.md>)。现有和未来产品统一使用该内容规范。子目录文档仍遵循各专项。

## 三、<span id="deployment-parity">多环境部署同步</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 同一产品同一版本的各环境部署入口共用一份运行代码。任一侧有改动或报错，按 `jobs-software-project` 的多环境部署同步规则，同轮更新其余适用平台的实现、反部署、归零、快捷入口、测试与说明。按系统适配路径、权限、工具和服务管理，独立保存实例数据与凭据。
- 各产品在项目级 Skill 或 AGENTS 维护真实平台和入口。新建、增减环境或复制工作树时逐端核对源码、依赖和本机引用。交付列明平台差异、隔离回归、原生实测和待验项。JobsIM 公共修复从最低受影响期逐级合入。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>
