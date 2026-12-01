---
name: home-repo
description: Home Repo 模式：setup 初始化 Home Repo，添加 repo（写入导航指针），删除 repo（移除导航指针）。
---

# Home Repo

Home Repo 集中存放跨仓库的 skills、AGENTS.md 与共享文档（例如：编码规范、术语表和影响整个系统的决策）。agent 在 Home Repo 中运行，通过导航指针到达其他仓库；代码留在各仓库原地，历史、remote、issue tracker 不变。

## 导航文件约定

- 导航文件：Home Repo 根目录的 `AGENTS.md` = 简短介绍 + `## 其他仓库` 小节，每个仓库一行指针。
- 超过约 20 个仓库：按领域分组，`AGENTS.md` 改为指向 `repos/<领域>.md`，指针写进各领域文件。

## 指针格式

```
- <名称>（<一句话简介>）：<本地路径>。缺失时从 <remote> clone。
```

路径已存在就直接在那里工作；缺失时按 remote clone 到该路径。需要时在行尾追加提示。

示例：

```
- Storefront（Next.js 应用）：D:/repo/zenpuro/storefront。缺失时从 git@github.com:acme/storefront.git clone。
- Payments API：D:/repo/zenpuro/payments-api。改动前先读它的 AGENTS.md。
```

## Setup Home Repo

初始化按 [SETUP.md](SETUP.md) 执行：盘点仓库与共享材料 → 商定迁移计划 → 建立导航文件并迁移。用户可在调用时指定仓库根目录。

## 添加 repo

1. 查证事实：本地路径是否存在；存在则用 `git remote -v` 取 remote，读 README/AGENTS.md 提炼简介。路径不存在时用 gh 搜索 remote；仍查不到才问用户。
2. 导航文件不存在时，先走 Setup 分支。按指针格式把新行写入 `AGENTS.md` 的 `## 其他仓库`；已有领域分组则写入对应的 `repos/<领域>.md`。
3. 完成标准：指针在正确的文件里、符合格式，路径或 remote 至少一项已核实。clone 发生在后续需要该仓库代码时。

## 删除 repo

1. 在 `AGENTS.md` 与 `repos/*.md` 中定位该仓库的指针行；找不到则报告用户并结束。
2. 删除指针行；领域文件因此清空时，连同 `AGENTS.md` 中指向它的那行一起删除。
3. 完成标准：grep 确认导航文件中不再出现该仓库。删除仅作用于指针文本，仓库本体与本地 clone 保持原样。
