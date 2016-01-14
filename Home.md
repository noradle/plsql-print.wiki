Welcome to the plsql-print wiki!

use noradle's printing API for html/xml is simple, directly, flexible.

see [direct-print-vs-templating](./direct-print-vs-templating)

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



compare other languages/framworks
==================================

JAVA/2EE
-------------

* [jfinal](http://git.oschina.net/jfinal/jfinal) claimed that it's super easy, but it complex