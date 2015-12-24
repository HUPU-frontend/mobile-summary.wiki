## CSS书写格式
<pre>
/* 区域模块-1 */
.tech, 
.ued {
    background:#000 url(http://b3.hoopchina.com.cn/demo.png) no-repeat 0 0;
}
 
/* 区域模块-2 */
.wrap{
    width:980px;
    margin:0 auto;
}
.wrap .wd{
    float:left;
    width:620px;
}
</pre>
勿格式化，保留上面这种格式增加可读性和可维护性，后期用工具压缩压缩成一行输出。

## CSS嵌套规则
<pre>
/* 推荐嵌套层级 */
.ui-icon-rarr {}
.ui-nav .ui-list {}
.ui-table .ui-list {}
 
/* 不推荐 */
.ui-icon-rarr {}
.ui-list {}
.ui-nav {}
</pre>

## 属性书写顺序
#### [建议] 同一 rule set 下的属性在书写时，应按功能进行分组，并以 Formatting Model（布局方式、位置） > Box Model（尺寸） > Typographic（文本相关） > Visual（视觉效果） 的顺序书写，以提高代码的可读性。
解释：
* Formatting Model 相关属性包括：position / top / right / bottom / left / float / display / overflow 等
* Box Model 相关属性包括：border / margin / padding / width / height 等
* Typographic 相关属性包括：font / line-height / text-align / word-wrap 等
* Visual 相关属性包括：background / color / transition / list-style 等

另外，如果包含 `content` 属性，应放在最前面。

<pre>
.sidebar {
    /* formatting model: positioning schemes / offsets / z-indexes / display / ...  */
    position: absolute;
    top: 50px;
    left: 0;
    overflow-x: hidden;

    /* box model: sizes / margins / paddings / borders / ...  */
    width: 200px;
    padding: 5px;
    border: 1px solid #ddd;

    /* typographic: font / aligns / text styles / ... */
    font-size: 14px;
    line-height: 20px;

    /* visual: colors / shadows / gradients / ... */
    background: #f5f5f5;
    color: #333;
    -webkit-transition: color 1s;
       -moz-transition: color 1s;
            transition: color 1s;
}
</pre>