---
title: "PolarCTF 签到 题解"
date: 2026-12-13
pinned: false
description: "ookie 欺骗 + Base64 线索 + 文件包含伪协议读源码"
tags: [ctf, web, WriteUp]
categories: [web]
draft: false
cover: /hero/bg-12-qwen.jpg
---

# PolarCTF 签到 —— Cookie 欺骗 + Base64 线索 + 文件包含伪协议读源码

| 项目 | 内容 |
|---|---|
| 样本靶场 | `http://22dcd339-675e-4648-a75c-cb8b35fe10c8.www.polarctf.com:8090/`（PolarCTF Web 简单档） |
| 题型 | Web / Cookie 欺骗 → 信息泄露 → 本地文件包含（LFI）→ 伪协议读源码 |
| 技术栈 | Apache 2.4.23 / PHP 7.0.9 |
| 核心考点 | 响应头 `Set-Cookie` 与请求头 `Cookie` 的方向区别；服务端提示泄露路径；`str_replace` 单次替换；`include` 强制拼后缀；`php://filter` 伪协议 |
| 工具 | Burp Suite（Proxy / Repeater / Decoder）、浏览器 F12（查看 Network 响应头） |
| 结果 | `flag{92eb5ffee6ae2fec3ad71c777531578f}` |

> 注：靶场为平台临时实例，做题后会失效。复现请换自己的实例地址；flag 值以自己实例读出的为准。

---

## 一、本题完整链路（先看它长什么样）

```
首页（正文暗示"弟弟" + 响应头 Set-Cookie: didi=no）
   │  改请求头 Cookie: didi=yes
   ▼
服务端吐出一串 Base64
   │  Decoder 解码
   ▼
./data/index.php  ← 一个带 file 参数的 PHP 页面
   │  highlight_file 把自身源码打印出来
   ▼
审计源码：str_replace('../','') + include_once($file.".php")
   │  php://filter 伪协议读 /flag.php
   ▼
响应顶部出现 Base64
   │  再解一次 Base64
   ▼
flag.php 源码 → flag
```

**这一题的教学价值在于：它没有一步是"猜"出来的，每一步的线索都在上一步的产物里。** 下面按思考顺序拆。

---

## 二、第一步：从"看不懂的空页面"里找线索

### 2.1 页面内容

首页 HTTP 响应：

```
HTTP/1.1 200 OK
Set-Cookie: didi=no
Content-Type: text/html; charset=UTF-8

我是一个什么都不会的出题人，我啥也不知道,
我只知道你不是我可耐的弟弟-.-
...
<!--我太懒了，高级前端页面弄不出，生活难啊！！！-->
<!--承认是个弟弟吧-->
```

### 2.2 该怎么想

| 观察 | 推理 |
|---|---|
| `view-source:` 里正文反复说"弟弟" | 出题人不会无缘无故重复一个词——它在**指向某个东西的名字** |
| 注释"承认是个弟弟吧" | 这不是吐槽，是**指令**：你得让服务器相信你是"弟弟" |
| `view-source:` 看不到关键信息 | **线索不在 HTML 里，在响应头里**。必须看 Network 面板的 Response Headers 或 Burp Proxy 历史 |

**关键洞察**：`Set-Cookie: didi=no` —— 服务器在给你贴标签，键名 `didi`，值 `no`。正文说"你不是我弟弟" ↔ cookie 说 `didi=no`，两边在说同一件事。

---

## 三、第二步：Cookie 欺骗（最容易翻车的地方）

### 3.1 概念：两个头名字几乎一样，方向相反

| 头名 | 谁发给谁 | 出现在哪 |
|---|---|---|
| `Set-Cookie` | 服务器 → 浏览器 | **响应**头（你第一次抓包看到的那行） |
| `Cookie` | 浏览器 → 服务器 | **请求**头（你现在要改的地方） |

**HTTP 是无状态的**：服务器靠 cookie 记住"你是不是弟弟"。这个判断存在**你的浏览器**里，是客户端持有的值——**你改得动**。

### 3.2 操作

在 Burp Repeater 的 **Raw 请求**里，把请求头改成：

```http
GET / HTTP/1.1
Host: 22dcd339-....www.polarctf.com:8090
Cookie: didi=yes
```

> 常见错误：把 `Set-Cookie: didi=yes` 写进请求里。服务器只认请求头里的 `Cookie:`，你发个 `Set-Cookie` 过去它当没看见。
> 另一个小坑：别覆盖掉 `Connection` 等原有头，干脆新增一行。

### 3.3 服务端反应

响应体里多了一串"不像人话的字符"：

```
Li9kYXRhL2luZGV4LnBocA
```

---

## 四、第三步：Base64 解码，拿到路径线索

### 4.1 怎么认出 Base64

| 特征 | 这串字符 |
|---|---|
| 字符集 | 只有大小写字母 + 数字 |
| 长度 | 22 位，末尾没有 `=`（padding 被去掉了，Burp 照样能解） |
| 出现场景 | 服务端对"正确请求"的回应，且不像自然语言 |

### 4.2 操作

Burp → **Decoder** → 左侧 Input 粘贴 → 右侧 Output 选 **Decode as → Base64**：

```
Li9kYXRhL2luZGV4LnBocA  →  ./data/index.php
```

**这不是 flag，是一个路径提示**：服务器在告诉你"去 `/data/index.php` 看看"。

---

## 五、第四步：审计文件包含页面

### 5.1 访问 `/data/index.php` 看到的源码

页面正文直接把自身源码高亮打印出来了（最后一行 `highlight_file(__FILE__)` 就是干这个的）：

```php
<?php
error_reporting(0);
$file = $_GET['file'];
if(!isset($file))
    $file = '1';
$file = str_replace('../', '', $file);
include_once($file.".php");
highlight_file(__FILE__);
?>
```

### 5.2 逐行拆解

| 代码 | 作用 | 对你的意义 |
|---|---|---|
| `error_reporting(0)` | 关闭所有报错 | 传错了不告诉你原因，只能靠现象判断 |
| `$file = $_GET['file']` | 从 URL 取 `file` 参数 | **你能控制这个值**，这就是入口 |
| `if(!isset($file)) $file='1'` | 没传参数时给默认值 | 无参数时 include `1.php`，无意义 |
| `str_replace('../','',$file)` | 把 `../` 替换成空 | 想挡目录穿越，但**只替换一次** → 理论上可双写绕过 |
| `include_once($file.".php")` | 包含「$file + .php」 | **漏洞点**：用户可控的文件包含，且强制拼后缀 |
| `highlight_file(__FILE__)` | 把自身源码打印出来 | 题目故意白盒——源码给你看，别客气 |

### 5.3 你该问自己的三个问题

1. 访问 `?file=flag` 会发生什么？→ `include('flag.php')`，但 flag.php 内容若是 PHP 代码会被**执行**，不显示源码。
2. 要读到**源码本身**而不是执行结果，用什么？→ PHP **伪协议** `php://filter`。
3. 代码强制拼 `.php`，那 `resource` 里该怎么写？→ **别再写 `.php`**，且要用**绝对路径**从根目录找。

---

## 六、第五步：php://filter 伪协议读源码

### 6.1 payload 推导

目标：让 `include_once($file.".php")` 最终读到的正好是 `/flag.php` 的源码（Base64 形式回显，避开 PHP 执行）。

```
file=php://filter/read=convert.base64-encode/resource=/flag
              ↑ 过滤器链                    ↑ 绝对路径，不带 .php
```

拼上代码自动加的 `.php` 后，实际 include 的是：

```
php://filter/read=convert.base64-encode/resource=/flag.php
```

### 6.2 两个致命细节（你大概率会踩）

| 你写的 | 实际 include | 结果 |
|---|---|---|
| `resource=flag.php` | `flag.php.php` | ❌ 文件不存在，报错被 `error_reporting(0)` 吞掉，**页面一片空白** |
| `resource=flag` | `flag.php`（从 `/data/` 开始找） | ❌ `/data/` 下没有 flag.php |
| `resource=/flag` ✅ | `/flag.php`（从根目录找） | ✅ 读到文件，响应顶部出现 Base64 |

**核心规则**：`include($file.".php")` 会自动加后缀 → 你传的 `resource` 末尾**绝对不能再写 `.php`**；flag 在网站根目录 → 用**绝对路径 `/flag`**，别用相对路径。

### 6.3 完整请求

```http
GET /data/index.php?file=php://filter/read=convert.base64-encode/resource=/flag HTTP/1.1
Host: 22dcd339-....www.polarctf.com:8090
```

响应**最顶部**（在 `highlight_file` 输出的源码之前）出现：

```
PD9waHANCiAgICAkZmxhZyA9ICJmbGFnezkyZWI1ZmZlZTZhZTJmZWMzYWQ3MWM3Nzc1MzE1NzhmfSI7DQo/Pg==
```

---

## 七、第六步：二次 Base64 解码

把这串再丢进 Burp Decoder → Base64 decode：

```php
<?php
    $flag = "flag{92eb5ffee6ae2fec3ad71c777531578f}";
?>
```

拿到 flag。

---

## 八、关键坑点速查

| 现象 | 原因 | 处理 |
|---|---|---|
| `view-source:` 看不到任何线索 | 线索在 HTTP 响应头，不在 HTML body | 看 Burp Proxy 历史或 F12 → Network → Response Headers |
| 改了 cookie 但没反应 | 把 `Set-Cookie` 写进了请求 | 请求里要用 `Cookie: didi=yes` |
| 改完请求响应还是老样子 | 改的是 `Connection` 那行，或没真正 Send | 新增 header 行；Repeater 里 `Ctrl+Enter` 发送 |
| 服务端返回一串 Base64 就以为结束了 | 那只是路径提示，不是 flag | Decoder 解出 `./data/index.php` |
| `?file=flag.php` 页面空白 | 代码自动拼 `.php` → `flag.php.php` 不存在，报错被吞 | `resource` 末尾不要写 `.php` |
| `?file=flag` 还是空白 | 相对路径从 `/data/` 找，flag 不在那 | 用绝对路径 `/flag` |
| include 后看不到 flag，只看到源码高亮 | 若 flag.php 是 PHP 代码会被执行 | 用 `php://filter` 读源码而非直接 include |
| 响应里找不到 Base64 | 出现在**响应最顶部**，不在底部 | 看响应开头，在 `<code>...` 之前 |

---

## 九、总结表

| # | 环节 | 本题做法 | 通用方法论 |
|---|---|---|---|
| 1 | 信息收集 | 首页正文暗示"弟弟"，响应头有 `Set-Cookie: didi=no` | `view-source:` 看不到 header，必须看 Network / Burp |
| 2 | 概念辨析 | 请求里写 `Cookie:`，不是 `Set-Cookie:` | 分清响应头（服务端→客户端）与请求头（客户端→服务端） |
| 3 | Cookie 欺骗 | `Cookie: didi=yes` 让服务器相信你是"弟弟" | HTTP 无状态，cookie 存在客户端 → 值可控 |
| 4 | 解码线索 | Base64 解出 `./data/index.php` | 服务端吐出"不像人话"的字符串先试 Base64 |
| 5 | 白盒审计 | `highlight_file` 把源码打印出来 | 源码直给是常态，逐行标注可控点与过滤 |
| 6 | 识别漏洞 | `include_once($file.".php")`，`$file` 用户可控 → LFI | 找 `include/require` + 可控参数 = 文件包含 |
| 7 | 分析过滤 | `str_replace('../','')` 单次替换 | 单次替换可双写绕过；但本题不需要跳目录 |
| 8 | 处理后缀 | `resource` 不写 `.php`，用绝对路径 `/flag` | 代码拼接后缀时，传参要反向补偿 |
| 9 | 伪协议读源码 | `php://filter/read=convert.base64-encode/resource=/flag` | 读 PHP 源码避免执行，用 filter 编码输出 |
| 10 | 二次解码 | 响应顶部 Base64 再解一次 → flag.php 源码 | 编码可能套多层，解到可读为止 |

**一句话收束**：这道题是一串"接力式线索"——响应头给标签、正文给暗示，改对 cookie 换来 Base64 路径，路径指向的页面又把源码白盒摊开，最后用伪协议把被 `.php` 后缀和 PHP 执行挡住的 flag 源码读出来。**每一步的答案都藏在上一步的产物里**，学会顺着线索走，比记住 payload 更重要。
