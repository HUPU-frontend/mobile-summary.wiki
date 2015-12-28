## 1 缩进与换行
#### [强制] 使用 `4` 个空格做为一个缩进层级，不允许使用 `2` 个空格 或 `tab` 字符。

示例：

```html
<ul>
    <li>first</li>
    <li>second</li>
</ul>
```

#### [建议] 每行不得超过 `120` 个字符。

解释：

过长的代码不容易阅读与维护。但是考虑到 HTML 的特殊性，不做硬性要求。


## 2 使用HTML5标准格式
```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />
<title>Title</title>
</head>
<body>
</body>
</html>
```

## 3 命名
* Class & ID 必须单词全字母小写，单词间以 `-` 分隔
```html
// Class
<div class="top-login"></div>
// ID
<div id="box-list-item"></div>
```

* JS操作的Class & ID 全名必须前缀以 `J_` 开头,除JS接口以外其它命名一律不得使用
```html
// Class
<div class="J_topItem"></div>
// ID
<div id="J_mainBox"></div>
```
* 小功能前缀使用 `fn-` 
```html
<div class="fn-claer"></div>
```
* 尽量使用语义明确的单词命名，避免 `left` `bottom` 等方位性的词语

## 4 属性
### 4.1 属性顺序
### 4.2 JS操作

## 5 HTML 模块化：我们应该这样写（他们的视觉是一体的，代码也应该是一体的）
```html
<!-- 推荐写法 -->
<div id="module-1" class="module">
    <h3>TITLE</h3>
    <p class="module-item">some text</p>
</div>
 
<div id="module-2" class="module">
    <h3>TITLE</h3>
    <p class="module-item">some text</p>
</div>
 
<!-- 不推荐 -->
<h3>TITLE</h3>
<div class="module">
    <p class="module-item">some text</p>
</div>
```