Ajax函数定义在Discuz源码的一个最核心的javascript文件 [static/js/common.js](https://github.com/codersclub/DiscuzX/blob/34d83a7989e32fea53881095102e3d1c8383a384/upload/static/js/common.js#L204) 里。它既包装了浏览器提供AJAX功能的XMLHttpRequest物体，也包装了IE7.0以前提供类似功能的ActiveX控件， 参见 https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest_in_IE6 里的介绍。所以它适用于多种浏览器。

##### Ajax函数

Ajax函数的定义里造了一个物体（又称对象）并赋予那个物体多个提供AJAX功能的方法，最后返回那个物体。在Discuz源码里几乎都将这个函数当成类的构造函数来使用，有93处之多。也许因为这个原因，该函数的名字以大写字母开头。关于javascript里允许在类构造函数里返回物体见 https://javascript.info/constructor-new#return-from-constructors 里的说明。但其实将这个Ajax函数做为类构造函数没有任何意义，因为从该函数的定义看不光是它返回物体的做法与一般类构造函数不同，而且它也没在任何地方用到this来设置类构造函数产生的物体，所以它就是个普通的函数。它的唯一作用就是构造和返回一个具有一定方法的物体。它做为类构造函数和做为普通函数使用的效果完全相同，确实在Discuz源码里也有5处将它做为普通函数使用，在 [static/js/forum.js](https://github.com/codersclub/DiscuzX/blob/34d83a7989e32fea53881095102e3d1c8383a384/upload/static/js/forum.js#L643) 里就能找到一处。

Ajax函数接受两个参数：
1. recvType: 服务器返回内容的格式，可以是JSON, HTML和XML，默认是XML。不同的格式需要不同的方法提取回复里的内容。这里的XML并不是说真正的内容是XML形式的，而是指真正的内容外有一层XML包装
1. waitId: 用于表示浏览器正在等待服务器回复状态的一个DOM元素的标识符

这两个参数都不是必须的。这个函数构造了一个提供多种AJAX功能的方法的物体，所以当我们需要使用AJAX功能时，先调用Ajax函数得到一个提供AJAX功能的物体（我下文中称它为aj），再调用该物体的提供AJAX功能的相关方法。

> Ajax函数 -> aj物体 -> XMLHttpRequest物体

关于waitId需要说明一点：对它指明的DOM有个要求。从使用它的代码
```javascript
aj.waitId.style.display = '';
aj.waitId.innerHTML = '<span><img src="' + IMGDIR + '/loading.gif" class="vm"> ' 
                      + aj.loading + '</span>';
```
可以看出，让waitId指明的DOM元素显示在浏览器里是通过去除为了隐藏它而inline加上去的display风格，还原它原本的display风格来实现的，所以这种办法要求该元素不能带有display值为none的CSS设置，比如ajaxpost用来显示等待状态的ajaxwaitid元素就不适合用在这里，因为在 template/default/common/common.css 里设置了它的display风格为none：
```css
#ajaxwaitid { display: none; position: absolute; right: 0; top: 0; z-index: 1; 
 padding: 0 5px; background: #D00; color: {LIGHTLINK}; }
```
参见 https://stackoverflow.com/questions/7420109/what-does-style-display-actually-do 的讨论。做为对比，[showloading](https://github.com/codersclub/DiscuzX/blob/34d83a7989e32fea53881095102e3d1c8383a384/upload/static/js/common.js#L533)函数显示ajaxwaitid指明的DOM元素时就允许调用者指明显示时该用的display风格，默认为block：
```javascript
function showloading(display, waiting) {
    var display = display ? display : 'block';
    var waiting = waiting ? waiting : '请稍候...';
    $('ajaxwaitid').innerHTML = waiting;
    $('ajaxwaitid').style.display = display;
}
```

Ajax函数的两个参数值直接就赋给了aj物体，另外aj物体还提供了若干个设置方法：
1. setLoading：字符串，用来显示浏览器处在等待服务器回复状态，默认值是"请稍候..."
1. setRecvType: 字符串，代表服务器回复格式。所以这个格式既可以在调用Ajax函数时就提供，也可以等Ajax函数返回aj物件后再提供
1. setWaitId: 字符串，显示浏览器处于等待服务器回复状态的DOM元素的标识符。所以这个元素也是既可以在调用Ajax函数时就提供，也可以等Ajax函数返回aj物件后再提供

aj物体在它提供AJAX功能的方法被调用时，会向服务器发送AJAX请求targetUrl，在等待回复期间，它会在由waitId指明的DOM元素里显示浏览器正处于等待服务器回复的状态，显示的内容是一个名为loading.gif的图片和由loading指明的字符串。而在得到服务器回复后它就按rectType指明的格式将回复的内容提取出来，交给resultHandle来处理。

aj物体提供AJAX功能的方法有四个：get，post，getJSON 和 getHTML。

##### 使用AJAX Get功能

aj.get 接受两个参数：
1. targetUrl: AJAX请求得到的资源的路径，这是个必须提供的参数值
1. resultHandle：这是一个在处理服务器回复时会被调用的函数，它接受两个参数：
   1. 已经将格式包装去掉后的服务器返回内容的字符串
   2. aj物体，以便于resultHandle使用它的性质或方法，如果resultHandle只需要处理服务器返回内容，就不需要使用这个参数值了。在Discuz源码里几乎不使用

下面一个例子出自定义在文件 statis/js/home.js 里的函数 [comment_add](https://github.com/codersclub/DiscuzX/blob/34d83a7989e32fea53881095102e3d1c8383a384/upload/static/js/home.js#L614)，该函数在新评论提交成功后用AJAX的方法得到显示新评论的HTML内容加入到网页中的评论列表里去：
```javascript
var x = new Ajax();
x.get('home.php?mod=misc&ac=ajax&op=comment&inajax=1&cid='+id, function(s){
    newdl.innerHTML = s;
});
```
从这个例子可见，如果回复仅仅是HTML内容，用 aj.get 将该内容加入网页是很方便的。这段代码的缺点在于在它运行期间页面上没有显示浏览器正在等待服务器返回内容，所以只适用于服务器能很快回复的情形。

##### 使用AJAX Post功能

aj.post 接受三个参数，第一和第三个参数和 aj.get 里的两个参数作用相同
1. targetUrl
1. sendString：字符串，表示请求的body部分的内容
1. resultHandle

这个函数在Discuz源码里只用过两次。