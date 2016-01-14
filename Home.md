Welcome to the plsql-print wiki!

use noradle's printing API for html/xml is simple, directly, flexible.

skeleton
=========

### line/tag/html/xml glance

* `h.*` : API to set response headers and meta data or indicators (have its own doc)
* `b.*` : basic API to print response body
* `p.*` : old complex tag print API (deprecated, no documentation)
* `x.* (tag.*)` : previous version concise tag output, (deprecated)
* `o.* (ztag.*)` : most concise tag print API
* `m.* (multi.*)` : concise template repeater
* `tr.*` (tree.*)` : concise template repeater for tree-like hierachical tag structure
* `tb.*` (list.*)` : API that assist table meta data printing
* `attr.*` : pre set following tag's attributes (experimental)
* `tagp.*` : use attr.* to fill in its tag's attributes (experimental)


They are all based on the above b.xxx basic output API except for h.*

You can reference their respective documents.

### basic print

* b.l(text) | b.line(text) | b.writeln(text) : write text and add line-break to response body
* b.w(text) | b.string(text) | b.write(text) : write text to response body

note: b.l,b.line,b.writeln are aliases for each other, b.w,b.string,b.write are aliases for each other.

### TAG API

source [tag.spc][]/[tag.bdy][]

* jade like #id.class1.class2
* name-only attribute and shortcut
* data-* attribute support
* shortcut API for a.href|img.src|script.src|link.href for url attribute
* shortcut API for input.value
* text placeholder replacement with single|array value(s)
* support content escape, stripe `<` and `>`

### ZTAG API

source [ztag.spc][]/[ztag.bdy][]

* 和 TAG 版本相似
* API 更为少、更精简
* 兼容不简写的原始 html tag
* 兼容 plain text
* 值替换更简洁方便

### multi print

source [multi.spc][]/[multi.bdy][]

* repeat applying template string for every elements of a array
* repeat applying template string for every row of a sys_refcursor

### tree print

source [tree.spc][]/[tree.bdy][]

* print hierachical SQL query result to nested UL/LI like structure

### Table print

source [list.spc][]/[list.bdy][]

* configure table caption, thead column headers
* print sys_refcursor to tbody

### link url print

doc [url.fnc](./url_link.html)

source [url.fnc][]

* print url to a procedure in the same package
* print url to a procedure in other package
* print url relative to app's static root url
* print url relative to a predefined named url prefix

### css print

* set a `<link>|<style>` embed point in middle of html, usually `<head>`
* support auto scaling length value
* print css rule under the current `#id`

summary
========

performance
-----------

* TAG API is quick for that it's operated in CPU local cache, little change cause bottleneck
* multi API use precompiled once template to apply to each item in array
* so string parse/manipulation operation will not be so big

why direct printing API but not templating
--------------------------------------------

和 jade 等高端基于页面模板的页面生成模式的比较

1. 模板有的功能，API 也能实现
 - mixin 这个不过是共享的子存储过程而已，
，使用存过过程而不是模板更容易进行部件的共享
，不过是调用带或不带参数子存储过程而已
，也无需向其他变成语言需要先 import|include 其他程序。
 - 模板支持 escape `<>`，编程语言也完全可以支持
，x.e 可以将<> 转成 & lt; & gt
，用在标签内容部分
，如 x.p('<...>',x.e('...'))。
2. API 的性能也不差
 - jade compile 功能，compile 的确提高了运行时页面生成性能，这个编程语言的确不及
，但是 m(multi) 提供了模板预解析，这样重复的数据代入工作就可以非常的快
，不用循环中每次都进行复杂的字符串解析工作
，甚至可以将各种模板提前配置到表中
，然后系统自动生成指定名称的预编译存储过程
，这样系统生成速度完全可以媲美模板预编译类型的架构
3. API 有额外的优势
 - 使用编程语言输出页面，后台逻辑更灵活
，而模板往往是比较死板，不能灵活处理富于细节变化的逻辑
 - API 在复杂的 if|loop 控制方面更好 
，模板在代码可读性方面只注重了页面结构的表达，但是牺牲了后台输出处理逻辑和输出顺序控制，
 - 使用 Noradle 精简标准页面输出 API 的代码同时注重页面结构和代码结构的排版和可读性，两者兼得。
 - API 绑定数据更简洁
，模板方式在准备和带入数据的工作都很繁琐
，而用 Noradle API 输出页面，数据带入和绑定都非常的轻松
，直接用SQL去数据到变量中，然后带入输出API中即可。

compare other languages/framworks
==================================

JAVA/2EE
-------------

* [jfinal](http://git.oschina.net/jfinal/jfinal) claimed that it's super easy, but it complex