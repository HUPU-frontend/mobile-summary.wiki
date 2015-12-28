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
<div class="top-login"></div>

<div id="box-list-item"></div>
```

* JS操作的Class & ID 全名必须以 `J_` 前缀开头,除JS接口以外其它命名一律不得使用
```html
<div class="J_topItem"></div>

<div id="J_mainBox"></div>
```