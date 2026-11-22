---
title: "gitleak git源码泄露 知识点与底层原理"
date: 2026-11-22
pinned: false
description: ".git 源码泄露（gitleak）—— 知识点与底层原理"
tags: [ctf, web, WriteUp]
categories: [web]
draft: false
cover: /hero/bg-01-s1.jpg
---

# .git 源码泄露（gitleak）—— 知识点与底层原理

> 面向：Web 方向入门 → 熟练
> 定位：信息泄露类题目中最常见的一支，本质上不是"攻击"，而是"把一个被公开的版本库完整读出来"

---

## 0. 题型定位

网站通常以静态方式托管，Web 服务器把 `.git/` 当普通目录返回。只要 `GET /.git/HEAD` 有内容，等于把**整个代码仓库（含全部历史版本）**交到攻击者手上。

| 探测请求 | 返回 | 判断 |
|---|---|---|
| `curl -sI http://目标/.git/HEAD` | `200` + `ref: refs/heads/master` | 命中，可完整还原 |
| 同上 | `403` / `404` / 空白 | 被拦或不是这个站 |
| `/.git/config` | `[core]` 开头 | 确认是裸仓库 |

两种出题形态：

| 形态 | 上游给什么 | 你要做什么 |
|---|---|---|
| 线上靶机 | `http://IP:端口` | 远程 dump → 本地还原 |
| 附件快照 | 只给 zip（本题） | 直接解包、本地考古 |

---

## 1. 原理：Git 到底存了什么

这一节是全部手法的地基。理解了它，"为什么删掉的文件还能捞回来"就不再是玄学。

### 1.1 三个区域

Git 在任何时刻都同时维护**三份**文件状态：

```
┌──────────────┐  git add   ┌──────────────┐  git commit  ┌──────────────┐
│    工作区     │ ─────────► │    暂存区     │ ───────────► │   HEAD 提交   │
│ 磁盘上的文件  │            │  .git/index  │              │  一次快照     │
└──────────────┘            └──────────────┘              └──────────────┘
     草稿                        待寄的信封                    档案柜
```

| 区域 | 类比 | 实际是什么 |
|---|---|---|
| 工作区 Working Tree | 你正在改的草稿 | 磁盘上真实的文件 |
| 暂存区 Index / Stage | 已经装好的信封 | `.git/index`，二进制清单：下次提交带哪些文件、各对应哪个 blob |
| HEAD 提交 | 档案柜里已归档的一册 | 当前分支指向的 commit，内含完整快照 |

**核心结论：改草稿不会动档案柜。** 所以哪怕仓库只有一个提交，文件被改过之后，"提交时的那一版"依然原封不动地存在。

### 1.2 快照，不是增量

很多人以为 Git 记录的是"文件差异"。**不是。** `git commit` 做的是：

1. 把每个文件的**完整内容**压缩（zlib）成一个 blob；
2. 用 `SHA-1("blob <长度>\0" + 内容)` 算出哈希；
3. 按哈希前 2 位建目录、后 38 位做文件名，存进 `.git/objects/`。

所以每次提交都是"当时全部文件的一张照片"。两份内容相同的文件哈希相同，天然去重，因此快照式存储并不像想象中那么占空间。

### 1.3 内容寻址（Content-addressed）

文件名不重要，**内容的哈希才是身份**。

| 后果 | 说明 |
|---|---|
| 天然去重 | 内容一样 → 哈希一样 → 只存一份 |
| 不可篡改 | 改一个字节，哈希全变，引用就断了 |
| 可离线校验 | 拿到对象就能验证完整性 |
| 历史不会"被覆盖" | 新版本是**另一个** blob，旧 blob 依然在 |

### 1.4 `git status` 和 `git diff` 是怎么算出来的

`git status` **不是日志**，它每次现场比对：

```
工作区  ⇄  index    有差  →  Changes not staged（未暂存）
index   ⇄  HEAD     有差  →  Changes to be committed（已暂存）
磁盘有、两边都没有    →  Untracked（未跟踪）
```

判断"改没改"的流程：先比 `.git/index` 里记的大小 / mtime，可疑就真算一遍 SHA-1，哈希不一致即 `modified`。

`git diff` 同样不是"读历史里存的改动"。它把**两份完整内容**都取出来，做一次逐行最长公共子序列比对，才生成 `-` / `+` 行。你在图形界面看到的 diff 是**临时算的**。

---

## 2. `.git` 目录解剖

### 2.1 每个文件干什么

| 路径 | 作用 | 考古价值 |
|---|---|---|
| `HEAD` | 指向当前分支，内容形如 `ref: refs/heads/master` | 入口，第一步读它 |
| `refs/heads/*` | 各分支的最新 commit SHA | 有多少分支就有多少条线索 |
| `refs/tags/*` | 标签 | 常被用来藏东西 |
| `logs/HEAD`、`logs/refs/heads/*` | **reflog**：HEAD 每一次移动的记录 | 高。reset 掉的提交在这里留痕 |
| `COMMIT_EDITMSG` | 最后一次提交说明的原文 | 高。比 `git log` 更直接 |
| `index` | 暂存区（二进制） | 高。`strings` 能看到曾经 add 过的文件名 |
| `objects/xx/yyyy…` | 松散对象，zlib 压缩 | 本体 |
| `objects/pack/*.pack` | 打包后的对象 | 需 `verify-pack` / `unpack-objects` |
| `packed-refs` | 打包后的引用列表 | 分支可能只在这里出现 |
| `config` | 仓库配置，可能含 remote 地址 | 有时能反推部署信息 |
| `ORIG_HEAD` | 危险操作前的 HEAD 备份 | 中。`reset` 前的状态在这 |
| `stash` | 临时保存的改动 | 中 |

### 2.2 对象模型：commit → tree → blob

```
commit  ──tree──►  tree  ──blob──►  blob
  │                  │
  │parent            └─ 记录：权限 + 文件名 + blob SHA
  ▼
上一个 commit（形成历史链，可为空 = 根提交）
```

| 对象 | 装什么 | 类比 |
|---|---|---|
| `blob` | 文件内容（不含文件名） | 一份文件的内容 |
| `tree` | 目录：`文件名 → blob SHA` 的列表 | 一个文件夹 |
| `commit` | 指向一个 tree + 说明 + 作者 + parent | 一次存档 |
| `tag` | 指向某个对象的带注释标签 | 书签 |

对象内容长这样（zlib 解压后，第一行是头）：

```
blob 99\0<?php
echo "<h1>...</h1>";
?>
```

### 2.3 手工还原一个对象的完整推导

不用任何工具，纯 HTTP + 解压也能还原，步骤是：

```text
1. GET /.git/HEAD
   → ref: refs/heads/master

2. GET /.git/refs/heads/master
   → bf304a6d1e...(40 位 SHA)

3. GET /.git/objects/bf/304a6d1e...
   → 二进制，zlib 解压后：
     commit <len>\0tree <tree-sha>
     author ...
     committer ...

4. GET /.git/objects/<tree 前2>/<tree 后38>
   → 解压后：
     tree <len>\0100644 index.php\0<blob-sha>...

5. GET /.git/objects/<blob 前2>/<blob 后38>
   → 解压后就是文件原文
```

**本质：顺着 SHA 指针把一张有向图遍历完。** 所有工具（git-dumper、GitHack）做的都是这件事，只是自动递归。

---

## 3. 为什么泄露 `.git` 等于泄露源码

一句话：**Git 仓库不是"当前文件的备份"，而是"所有曾经写入过的内容的仓库"。**

| 你可能删掉的东西 | 它还在不在 | 为什么 |
|---|---|---|
| 用 `rm` 删掉的文件 | 在 | 只要曾被 commit，blob 就躺在 objects 里 |
| 被覆盖的旧版本 | 在 | 新版本是**另一个** blob，旧的没被触碰 |
| `reset --hard` 丢弃的提交 | 在 | 变成 dangling，直到 gc |
| 只 `add` 没 `commit` 的 | 大概率在 | `git add` 时就已经写入 objects |
| 从没 `add` 过的 | 不在 | 从未进入对象库 |

真正会消失的只有两种情况：**被 `git gc` / `git prune` 清掉**（默认两周后），或者**从来就没进过仓库**。

---

## 4. flag 的常见藏匿点

按"信息密度 / 出现频率"排序：

| 顺序 | 位置 | 为什么留 | 怎么挖 |
|---|---|---|---|
| 1 | 提交说明 | 顺手写进 message | `git log --all`、`cat .git/COMMIT_EDITMSG` |
| 2 | 历史版本的 diff | 文件被改 / 被删 | `git log -p`、`git show` |
| 3 | 悬空提交 dangling commit | `reset --hard` 想抹痕迹 | `git fsck --lost-found` |
| 4 | reflog | HEAD 每次移动都有记录 | `git reflog`、`git log -g` |
| 5 | 游离 blob | 被 add 过但没进树 | `git cat-file --batch-check --batch-all-objects` |
| 6 | `.git/index` | 暂存区残留文件名 / 旧 SHA | `strings .git/index` |
| 7 | stash | 临时保存，从不在树里 | `git stash list` → `git stash show -p` |
| 8 | 其他分支 / 标签 | 主线干净，支线藏东西 | `git branch -a`、`git tag -l` |
| 9 | `ORIG_HEAD` / `packed-refs` | 引用被"隐藏" | `cat` 一眼 |
| 10 | config / description | 少见但便宜 | `cat` |

**心法：先把所有对象列全，再逐个看内容。** `git cat-file --batch-all-objects` 能把连引用都没有的对象都列出来，这是很多题的分水岭。

---

## 5. 工具链

### 5.1 命令行（考古主力）

```bash
git status                          # 三方状态，先搞清处境
git log --all --oneline --graph     # 全部提交（含所有分支）
git log -p                          # 带 diff 的历史
git show <sha>                      # 单次提交完整内容
git reflog                          # HEAD 移动记录
git fsck --lost-found               # 悬空对象
git cat-file -p <sha>               # 读任意对象
git cat-file --batch-check --batch-all-objects   # 列出全部对象
git stash list / git stash show -p  # 临时保存
git branch -a; git tag -l           # 分支与标签
git count-objects -v                # 松散对象数量
git verify-pack -v .git/objects/pack/*.idx       # 打包内容
```

### 5.2 图形界面（不写命令也能看）

| 工具 | 是否需安装 | 能力 | 备注 |
|---|---|---|---|
| `gitk` | Git 自带 | 看提交列表 + diff（只读） | `D:\Program Files\Git\cmd\gitk.exe` |
| `git-gui` | Git 自带 | 工作区改动并排对比、提交 | 同目录 `git-gui.exe` |
| TortoiseGit | 需装 | 右键 `Show log`，全功能 | 最贴合 Windows 习惯 |
| VS Code + Git Graph | 需装 | 提交图 + diff | 适合已用 VS Code 的人 |

启动 `gitk` 而不碰命令行的两个办法：

- **地址栏法**：进入仓库文件夹 → 地址栏输入 `"D:\Program Files\Git\cmd\gitk.exe"` 回车（程序以当前目录为工作目录启动，自动识别仓库）
- **快捷方式法**：新建快捷方式，目标填 `"...\gitk.exe" --all`，属性里把"起始位置"设为仓库路径

> 图形工具的盲区：`git fsck` 悬空对象、`cat-file` 全对象、`strings index` 这三类没有图形入口，遇到硬题仍需回到命令行。

### 5.3 远程抓取

| 工具 | 语言 | 说明 |
|---|---|---|
| `git-dumper` | Python3 | `git-dumper http://ip:port/.git/ out/`，最省事 |
| `GitHack` | Python2 | 经典老工具 |
| `dvcs-ripper` | Perl | `rip-git.pl -v -u http://ip/.git/` |

原理与 2.3 完全相同，只是自动递归 + 并发。

---

## 6. 标准作业流程（SOP）

```text
① 验货      file / unzip -l / zipinfo -v / zipinfo -z
② 解压      unzip -q -o x.zip -d out/     ← 必须命令行，图形工具会吞隐藏目录
③ 首扫      ls -la、file *、看时间戳异常
④ 分流      .git → 考古 ｜ 图片 → 隐写 ｜ pcap → 流量 ｜ PE/ELF → 逆向
⑤ 建上下文  cd 进目录 → git status / git log --all
⑥ 摸规模    git rev-list --all --count、git count-objects -v
⑦ 按密度查  见第 4 节表格，从 1 往下走
⑧ 读结论    对象内容 / diff / message
```

规模决定手法：

| 仓库特征 | 意味着 | 该往哪看 |
|---|---|---|
| 1 个提交、工作区未跟踪一堆 | 只留了一个快照 | 那次提交的完整内容 + 未跟踪文件本身 |
| 多个提交且有删除 | 正常开发流程 | 逐个 diff，重点找"删除"动作 |
| `fsck` 有 dangling | 有人 reset 掩盖过 | 悬空对象常常就是答案 |
| `count-objects` 显示 pack | 打包过 | `verify-pack -v` 列内容 |
| `index` 里有工作区不存在的文件名 | 提交过又删了 | 顺着名字找 blob |

---

## 7. 常见坑

| 坑 | 现象 | 解法 |
|---|---|---|
| 隐藏目录被吞 | 解压后 `.git` 不见了 / `not a git repository` | 只用命令行解压；检查 `.git/refs`、`.git/objects/info` 等空目录是否还在 |
| 中文名乱码 | 文件名成 `鏍囪` | `unzip -O CP936`，或改用 `7z x` |
| 伪加密 | 没密码却提示要密码 | 通用标志位 bit0 被置 1；`7z` 有时能绕 |
| `git clone` 失败 | 没有服务端 | 不能 clone，只能把 `.git` 当数据目录读 |
| 一堆 `deleted` 红色 | 工作区与 HEAD 不一致 | `git restore .` / `git checkout -- .` 还原 |
| 路径带空格 | 命令报错 | 命令一律加引号，或用 `git -C "D:\路径" status` |
| 推到 GitHub 看历史 | 会把题目内容公开 | 绝对不要，很多平台判违规 |

---

## 8. 速查表

**一句话链路**

```
HEAD → refs/heads/master → commit → tree → blob → 文件原文
```

**三条最该先敲的命令**

```bash
git log --all --oneline --graph
git show <sha>
git fsck --lost-found
```

**最容易被忽略的两处**

1. `.git/index` 是二进制，但 `strings` 能读出提交过又删掉的文件名
2. `.git/COMMIT_EDITMSG` 是最后一次提交说明的原文，文件很小时直接 `cat`

---

## 附录：本次附件的观察记录

> 仅记录事实，不含结论。

| 项目 | 观察 |
|---|---|
| 压缩包 | `gitleak-attachment.zip`，45 个条目，无密码 |
| 站点文件 | `.htaccess`（0 字节）、`nginx.htaccess`（0 字节）、`index.html`（2019 年模板）、`index.php`（99 字节） |
| 仓库 | 分支 `master`，提交数 1，说明为 `init`（根提交，无 parent） |
| 工作区状态 | `index.php` 被修改（未暂存）；其余三个文件未跟踪 |
| 对象 | 松散对象少量，无 pack |
| `config` | 无 `[remote "origin"]`，从未关联远端 |

由此可推：**部署时把 `index.php` 换成了签到页，但没有再提交**；因此 HEAD 里保存的仍是替换前的那一版，而磁盘上是替换后的签到页。两者差异即下一步的观察对象。
