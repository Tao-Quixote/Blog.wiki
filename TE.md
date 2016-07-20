### 1、检测浏览器渲染模式以及获取视口宽度

在HTML文档类型声明和未声明的情况下，浏览器会采取两种方式来渲染页面：Standard Mode和Quirk Mode（标准模式和混杂模式），在声明Doctype的情况下浏览器会采取标准模式来渲染页面，在未声明的情况下浏览器会采用混杂模式来渲染页面。

我们可以通过js中的document.compatMode来判断浏览器当前采用的渲染方式。该属性在标准模式和混杂模式下分别会返回一个值来表示当前采用的渲染模式。官方解释如下：

> BackCompat：标准兼容模式关闭，即使用混杂模式渲染页面；
> CSS1Compat：标准兼容模式开启，即使用标准模式渲染页面。

在标准模式下，浏览器中关于视口宽高的信息可以在document.documentElement中通过clientWidth和clientHeight来获取；而在混杂模式下，可以在document.body中通过clientWidth和clientHeight来获取。同样，滚动区域的宽高和距离左上角的距离滚动距离也可以根据不同模式通过scrollWidth、scrollHeight、scrollLeft和scrollTop来获取。

可以通过下面的代码来兼容主流浏览器(五大主流浏览器)：

```javascript
if (document.compatMode == "BackCompat") {
    cWidth = document.body.clientWidth;
    cHeight = document.body.clientHeight;
    sWidth = document.body.scrollWidth;
    sHeight = document.body.scrollHeight;
    sLeft = document.body.scrollLeft;
    sTop = document.body.scrollTop;
} else { document.compatMode == "CSS1Compat"
    cWidth = document.documentElement.clientWidth;
    cHeight = document.documentElement.clientHeight;
    sWidth = document.documentElement.scrollWidth;
    sHeight = document.documentElement.scrollHeight;
    sLeft = document.documentElement.scrollLeft == 0 ? document.body.scrollLeft :             document.documentElement.scrollLeft;
    sTop = document.documentElement.scrollTop == 0 ? document.body.scrollTop : document.documentElement.scrollTop;
}
```
> 在移动端浏览器中，window.innerWidth和window.innerHeight分别保存着视口的宽度和高度，但是万恶的IE不支持这些属性，要通过document.documentElement.clientWidth和document.documentElement.clientHeight来获取视口宽高。

> 在其他浏览器中，document.documentElement中保存的是布局视口的宽高，即渲染后页面的实际大小的宽高，而相同的信息，IE浏览器存放在document.body.clientWidth和document.body.clientHeight中。

### 2、window.print()方法和window.find()方法

* window.print()方法会调用浏览器中的打印方法，弹框让用户执行后续的设置以及打印操作
* window.find()方法会查找页面中的内容，如果传入要查找的内容，在找到内容时会返回true，否则返回false。

### 3、location对象

> 在浏览器中，location对象同时属于window和document的属性，window.location和document.location都指向同一个对象。

* location.replace()方法：该方法会替换当前标签页面指向的url，并加载新的url指向的页面，除该方法外，对location的所有其他属性或者方法的调用或者修改都会在浏览器历史记录中新增一条记录，该方法不会在浏览记录中生成新的记录。
* location.reload()方法：该方法会重新加载当前页面，如果没有传入参数，该方法会以最有效的方式重新加载该页面。如果传入true，则强制从服务器重新加载。
* location.hash：修改该属性会修改url后的hash，该属性是location中唯一不会刷新页面的属性。可以通过该属性配合html中id属性来移动页面在垂直方向的滚动距离。

### 4、document对象

document对象是HTMLDocument类的一个实例，在浏览器中该实例是window的一个属性，因此可以在全局范围内访问到。下面讲几个document对象中实用性比较大的几个属性。

* document.body：返回body元素；
* document.documentElement：返回html元素；
* document.links：返回页面中所有的带有href属性的a标签；
* document.images：返回页面中所有的image元素；
* document.forms：返回页面中所有的form表单元素；
* document.referrer：保存着跳转到这个页面的链接，如果没有则为null；

**注：本文是在阅读《JavaScript高级程序设计》过程中做的笔记，侵删。转载请注明出处。**