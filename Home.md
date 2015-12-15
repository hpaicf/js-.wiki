
* 1、join是数组转化为字符串   array.join(“  ”)中间的是每个数组的项链接的时候用什么链接，而字符串转化为数组的方法是string.split()方法   split方法只有一个参数，表示由字符串哪个符号开始分割为数组，若是空字符串，则返回的数组是字符串每个字符，适用于字符串的每个字符解析！！！！
* 2、数组的toString()和valueOf方法输出的都是每项由逗号隔开的，函数的toStrong方法是输出函数的源代码.
* 3、Concat()参数值将被添加原来的末尾，返回一个新的。Slice()方法是切割的问题，切割从哪到哪或者从哪到结束
* 4、数组的push()方法是在末尾添加一个项，而pop是删除最后一个项  但是var a=array.pop()返回的是删除掉的，shift()是删除数组的第一项，unshift是把一个项放在第一个,然后把余下的向后移位，所以通过shift和push可以有队列的感觉
* 5、Reverse方法是颠倒数组项的顺序，sort是将数组升序，是按字母顺序，而对于数字，就有问题了
* 6、Splice()是把数据项插入数组中部，或者删除中部，删除的参数两个：要删除的第一个项起，和要删除多少个，替换不删除：三个参数：起始位置，替换的个数，替换的项。后面参数可以使替换插入的更多的项
* 7、替换并删除：三个参数：起始位置，删除的个数，插入的项。后面参数可以使替换插入的更多的项。
* 8、Js中不存在独立的函数，每个函数都是一个对象的方法。Pars
* 9、eInt   parseFloat 这些全局函数都是Global内置对象的方法，encodeURI()处理完整的url，基本只处理空格，但不处理特殊的字符，和encodeURIComponent()处理一个片断的url，并且处理所有的非标准字符 冒号反斜杠什么的   都用于浏览器的编码。而decodeURI是解码
* 10、Eval方法在js中很强大，是一个解释程序，eval调用内部引用的变量可在参数以外定义。例如：var a=”aaaaa”  eval(“alert(msg)”);
* 11、Global对象还有一些属性。例如undefined   NaN等
* 12、所有非本地对象都是宿主对象，所有BOM和DOM对象都是宿主对象
* 13、Js只存在一种作用域，公用作用域，所有属性和方法默认都是公用的，而在属性名前后加下划线，开发者表示是私有作用域，只是让开发者自己知道是私有的，但是不会改变他是公用的作用域。
* 14、构造函数是函数，函数是对象，对象有属性和方法。所以也就可以在一个函数再定义一个函数
* 15、定义类和对象 的方式1:工厂方式，也就是定义一个方法，会返回一个对象，也就是新生成那个对象。然后要新建对象，直接调用方法就像，这样就有公共的属性和方法，可以自己创建新的时候修改
* 16、一般工厂方式建对象的时候，会在里面写一些函数方法，这样就每次创建对象都会有这个方法，这样浪费内存，有时想让这个方法是公共的方法，就在工厂外定义一个对象的公共函数，然后通过属性指向该方法，也就相当于指向了，而不是创建。但是这样并没有什么意义，用原型方式可以解决。
* 17、构造函数内部无创建对象，而是使用this关键字。并且命名第一个字母是大写。
* 18、原型方式利用了对象的prototype属性，把它看成创建新对象所依赖的原型。用空构造函数来设置类名，然后所有的属性和方法都被直击赋予prototype属性。Car.prototype.color=”red”;Car.prototype.show=function(){`````};   这种方法不能是有参构造函数，则必须在创建对象之后才能修改属性，并且严重的是，当属性指向的是对象而不是函数时，有问题，因为对象不是被多个实例共享的。这样就会改变一个对象的东西，其他实例的对象也会跟着改变。原型链的查找，一般没有的话就会一直向上查找，一直到查到原型链的根部。也就是就近原则。所以每个对象基本上都有tostring方法，因为所有原型链根部也就是object都有tostring方法。
* 19、所以为了创建合理的对象，就要联合使用构造函数和原型方式去创建。这样就像其他语言一样创建对象了。方法是，用构造函数定义对象的所有非函数属性，用原型方式定义对象的函数（方法），这样就可以所有函数只被创建一次，而每个实例都有自己的属性。记得函数里要用this。
* 20、而动态原型方法则是更完美这种混合方式的。改的地方是，赋予对象方法的位置。
* 21、混合工厂方式与工厂方式差不多，建工厂都是差不多的，但是在利用工厂创建对象的时候就不一样了，用了new xxx()，而工厂方式是直接xxx();应该避免使用这种方法。
* 22、Js字符串也一样，是不可变的，即值是不能改变的
* 23、有时候用字符串直接复制或者+链接，重复几百次几千次就会造成性能问题，解决方法是用array数组。，然后用join去创建最后的字符串，也就是对字符串的操作，就先用数组存着，然后最后才转化为字符串。也可以用stringbuffer类打包功能。
* 24、检测性能问题，可以用时间去测 data =new Date()  是检测性能的常用方法。
* 25、也可以重定义已有的方法。因为函数名是一个指向函数的指针，所以可以让他重新指向另外一个函数。但是在覆盖原始方法前，比较安全的做法是存储它的指针，以便以后使用。
* 26、UML可以可视化的表示一些复杂的继承关系等类与类，对象与对象之间的关系。
* 27、本地类和宿主类不能作为基类，这样可以防止代码注入。抽象类是给子类提供通用的函数，但是不能直接使用基类，就是抽象类。
* 28、继承的方式：1对象冒充：delete  一个方法，就可以以后不能对这个方法的调用了。
* 所有的新属性和新方法都必须在删除了新方法的代码行后定义，否则，可能会覆盖超累的相关属性和方法。
* 对象冒充可以支持多继承。书写形式是。
* Function z(){
*   this.newmethod=a;
*   this.newmethod();
*   delete this.newmethod;

*   this.newmethod=b;
*   this.newmethod();
*   delete this.newmethod;
* }
* 弊端是，若方法a和b具有同样的属性和方法，后面的优先级比前面的高。
* 2、call()方法继承。和对象冒充很相似。第一个参数是this对象，其他都是直接传递给函数自身的。这样，对象冒充的这三行就可以换成为call（）了，例如
* this.newmethod=a;
*   this.newmethod();
*   delete this.newmethod;
* 可以换位a.call(this,xxx);
* 3、apply()方法继承，有两个参数，this对象，和要传递给函数的参数的数组。和call（）不同的就是，参数是数组参数了，而不是一个一个的参数。
* 4、原型链继承，prototype对象是个模板，要实例化的对象都以这个模板为基础， prototype对象的任何属性和方法都被传递给那个类的所以实例，原型链就是利用这种机制的。
* B.prototype=new a();把b的prototype属性设置成a的实例，这就是想要a的所有属性和方法， 但是有不行逐个将他们赋予b的prototype属性。需要注意的是，和对象冒充一样，子类的所有属性和方法都要在prototype属性被赋值之后，这样才能覆盖，原型链的弊端是不支持多重继承。
* 5、混合方式。用对象冒充继承构造函数的属性，用原型链继承prototype对象的方法。就是这两个混合。
* 经常这样定义一个基类 function A(color){
*                           This.color=color;
* }
* A.prototype.getArea=function(){
*     
* }
* 子类继承A

* Function B(sides){
*   A.call(this,”red”);
*  This.sides=sides
* }
* B.prototype=new A();
* B.prototype.getArea=function(){  //覆盖了

* }

* 6、不能用动态原型方法继承。
* 7、其他继承方式，就是zlnherit库和xbObjects。
* 8、Setinterval(fn,时间)表示每隔一段时间去执行这个函数，是循环并且无休止的执行的，当要停止这个动作的时候,就用clearInterval
* Timer=Setinterval(fn,时间)  这样timer是每个定时器特定的id；若定时器要用作动画，就要计算每多少秒变化什么是多少，就要算一个速率。
* 9、Style.width  和offsetWidth;区别？？？？？？？
* 当已经获取到了一个元素的时候，要获取这个元素的长和宽，直接 obj.width    obj.height   所以不要obj.offsetWidth  或者obj.style.width这样去获取。得到的是数字。等比缩小5%  这样写width=width*95%;  放大  width=width*105%;
* 10、Window.onload=function(){}这样表示等待页面加载完成之后再执行代码，这样的好处是，因为js会获取一些元素，这样就可以确保获取的元素肯定是存在的。确保无异常。
* 有时js代码写在文档后面。并且还写在onload里面，这是很有必要的。因为为了js获取页面图片的时候，也能回去页面图片实际的宽度和高度，因为虽然html加载完了，但是图片会延迟加载，这样就能确认百分之百的加载了图片实际的宽高。
* 11、js五种原始类型
* 12、
* 13、创建对象的方法还有一种是object.create()方法
*  参数传入的是对象。

*   

* 14、属性的读写：
*   这两种都可以
* 属性删除：

* 这个方法，去获取属性的标签。
* 15、document.documentElement 是包含了一个表示html的htmlElement对象。想获得head或者body  就用firstchild  childNodes[0]  childNodes.item(0) 和lastchild   childNodes[1] childNodes.item(1)。
* 1、Document.body 就是获取body了。有parentNode   previousSibling   nextSibling 
* 2、但是不同浏览器在处理text节点有差异，mozilla浏览器都任务元素之间的空白就是text节点。而ie就会忽略这些空白。所有使用mozilla方式，也就是狐会很难确定text节点，因为他也会把空白节点当成text节点。
* 3、用getAttribute来访问特性。obj.getAttribute(‘id’)   obj.setAttrbute(‘id’,”name”);
* 4、访问知道节点：getDocumentByTagName()  就是通过标签名。可以用[]  或者item()来访问每一个。可以用 标签* 来获取所有标签元素.getDocumentByName   getDocumentById
* 这是效率非常高的一个方法。这个方法ie6小心了。因为ie6还会返回这个元素，这是一个bug？？？
* 5、创建操作节点：createElement（“p”），createTextNode（“lalala”）,appendChild是在节点列表尾部添加节点。removeChild（） replaceChild(两个参数，新，旧)  insertBefore() 删除，替换，插入节点。
* 6、当要想html添加大量数据，大量节点的时候，这样操作是很缓慢的，解决就是可以创建一个文档碎片，先把所有的新节点都附加其上，然后把碎片一次性的添加在document中
* document.createDocumentFragment() ？？？？？？？？
* 7、若要取得属性不仅能用getAttribute()  还可以直接obj.属性  但是对于class  是obj.className，这种方式是属性访问。
* 8、Table有直接的js创建，很方便的。
* 9、Dom的遍历,nodeIterator   treeWalker
* 16、事件   javascript和html都是通过事件来交互的。
* 事件流：点了某个按钮，点击按钮的同时，就是点击了这个按钮的容器。



* 事件捕获 目前很多都支持这个事件模型，但是老版本的模型都不怎么支持事件捕获的。所有一般要用时间冒泡。

* Dom同时支持两种事件模型，捕获和冒泡，但是捕获先发送，所有点击一个按钮，实际上会连续接收两次事件，一次在捕获中，一次在冒泡中。Dom事件模型最独特的性质是，文本节点也触发事件，在ie中就不会。所有者对dom标准的浏览器进行开发，这是非常关键的一点。

* 事件处理函数和事件监听函数是一个概念。
* 几种事件：
* html事件：也就是在html里面直接添加事件，onclick=” fn（）”  最大缺点，html和js代码紧密耦合了。改名字也就要改html的，
* DOM0级事件处理程序 （用得比较多）：先把元素取出来，然后为其属性添加一个事件的方法叫DOM0级处理程序。
* 它是一种较传统的方式：把一个函数赋值给一个事件处理程序的属性。
* 优点：简单，跨浏览器的优势
* 一个事件可以附加多个事件处理函数，一个事件处理函数可以附加给多个事件！！！

* Obj.onclick=function(){}   这样js和html没有直接关系，就没有html事件的缺点。
* 如果要给obj删除这个事件，直接obj.onclick=null;

* 没有dom1级事件的，直接就是dom2级。

* 三个参数设置;事件名称，处理方法(函数)，布尔值-----冒泡（false）或捕获（true）
* 注意这种方法添加事件，这个事件名不能是onclick这种写法了，是click这样。
* 通过dom2级添加的事件，只能用dom2的删除方法去删除事件，而不能项dom0那样，直接赋予null

* 如果添加设置的冒泡，那么删除也要一致是冒泡，不能两个不一样。
* 如果直接给事件赋值事件处理函数，也就相当于给他进行冒泡添加事件处理函数，但是若直接是赋值这种，那么后面赋值的函数会覆盖并清除掉前面的事件处理函数，只执行最后一个，不会依次按照顺序执行。
* DOM2级事件处理程序：定义了两个方法---用于处理指定和删除事件处理程序的操作。【addEventListener()---给某元素添加一个事件监听程序】和【removeEventListener()---删除一个事件。必须传入添加事件时相同的参数】（通过前者添加的事件，只能通过后者删除。如obj.click= null无效）
* Dom0和dom2的优点是可以给一个元素添加多个事件处理程序。会按照添加的顺序依次执行。
* DOM2级事件处理程序，ie不支持，ie有专用的事件处理程序。但是IE9以上就已经支持DOM2级
* 若在head内写js  需要使用 window.onload=function(){} 包裹  表示页面加载完了才执行。
* Ie没有dom2级事件，ie专有的事件是：

* 和其他不同的是，其他的事件名不要on  而这个就要onclick了


* 有些老版本的浏览器不支持dom2  也不支持ie处理程序   就只能用dom0

* 在js中在写链接的时候，不能直接element.”on”+click  要element[“on”+click]这样。


* 事件中：封装一个对象，并封装成一个通用的方法：

* 这样就可以根据浏览器不同而使用不用的dom事件
* 直接这样调用对象访问：

* Ie和dom是两种不同的方式实现事件对象的。Ie是window.event   并且ie的事件属性和dom的事件属性相似，但是还有很多不一样。
* 事件对象只能在事件发生时访问，事件处理函数执行完毕后，对象就销毁了。
* 17、事件对象

* 要明白ie使用的是自己一种专门的事件模型。非ie有自己的dom事件模型。
* DOM中的事件对象：
* 1. type属性 用于获取事件类型
* 2. target属性 用于获取事件目标
* 3. stopPropagation()方法 用于阻止事件冒泡 但是判断的时候是属性，也就是不要加括号，执行的时候才是方法
* 4. preventDefault()方法 阻止事件的默认行为  和上面一样；

* IE中的事件对象：（IE中event对象为window.event)
* 1. type属性 用于获取事件类型
* 2. srcElement属性 用于获取事件目标
* 3. cancelBubble属性 用于阻止事件冒泡。( cancelBubble = true )
* 4. returnValue属性 阻止事件的默认行为。( returnValue = false )
* 把多个事件封装到一个对象里面，再把每个功能封装到对应方法里面，建议将封装的对象写到成单独的js文件，然后在main文件中引用。

* if里面的判断以属性的形式判断，不要写成方法
* 这些事件处理模型，都是将事件处理函数绑定再一个事件类型里。也就是事件附加事件处理函数。而事件处理函数总是安装添加他们的顺序进行调用。
* event = event || window.event; // 兼容ie8以前的版本
* 有时在函数里传入一个e/ev/event   event.type 可以获取事件类型
* 事件冒泡不是个属性，是个方法了。事件冒泡就是，你只是触发那个最具体的事件，事件执行都会先是最具体的事件，然后又执行外部的事件，一层一层，冒泡向上。有时只想只点了那个具体的事件，不想外部事件发生，这就要阻止事件冒泡。用
*   在使用完那个具体事件之后就要使用这个方法了。阻止事件冒泡。
* 是阻止事件的默认行为，a标签有一个默认行为是跳转，a本来就有一个默认行为是跳转，但是现在不想跳转。尤其在移动到做app的比较多，这样就有去掉默认行为。
* 几个属性：  
* IE中的事件对象（IE中事件对象为window.event)
* event = event || window.event; // 兼容ie8以前的版本
* 为了解决浏览器兼容的问题，用能力解决办法，可以把通用的东西，封装为一个好的对象，也算是类。

* 事件内容总结：
* 本章内容
* 1、理解事件流
* 2、使用事件处理程序
* 3、不同的事件类型

* 一、事件流
* 事件流描述的是从页面中接受事件的顺序。
* IE的事件流是事件冒泡流，而Netscape的事件流是事件捕获流
* 1、事件冒泡
* 事件冒泡，即事件最开始由最具体的元素(文档中嵌套层次最深的那个节点)接收，然后逐级向上转播至最不具体的节点(文档)。
* 2、事件捕获
* 事件捕获的思想是不太具体的节点应该更早接收到事件，而最具体的节点最后接收到事件。
* 二、事件处理程序
* 1、HTML事件处理程序
* 2、DOM0级事件处理程序
* 3、DOM2级事件处理程序
* DOM2级事件定义了两个方法：用于处理指定和删除事件处理程序的操作：addEventListener()和removeEventListener()。它们都接收三个参数：要处理的事件名、作为事件处理程序的函数和一个布尔值。
* 4、IE事件处理程序
* attachEvent()添加事件
* detachEvent()删除事件
* 这两个方法接收相同的两个参数：事件处理程序名称与事件处理函数
* 5、跨浏览器的事件处理程序


* 三、事件对象
* 事件对象event
* 1、DOM中的事件对象
* (1)、type:获取事件类型
* (2)、target：事件目标
* (3)、stopPropagation() 阻止事件冒泡
* (4)、preventDefault() 阻止事件的默认行为
* 2、IE中的事件对象
* (1)、type:获取事件类型
* (2)、srcElement：事件目标
* (3)、cancelBubble=true阻止事件冒泡
* (4)、returnValue=false阻止事件的默认行为
* 练习：
* window.onload=function(){
*       	var login_btn=document.getElementById('login'),
*       	    login_box=document.getElementById('login_box'),
*       	    close=document.getElementById('close');
*       	// 封装添加事件监听程序
*         function addEvent(ele,type,hander){
*            // 执行代码
*            if(ele.addEventListener){
*                ele.addEventListener(type,hander,false);
*            }
*            else if(ele.attachEvent){
*                ele.attachEvent('on'+type,hander);
*            }
*            else{
*                ele['on'+type]=hander;
*            }
*            
*       	}
*         // 显示登录层函数
*       	function showLogin(){
*       		login_box.style.display="block";
*         }
*         // 隐藏登录层函数
*         function hideLogin(){
*           login_box.style.display="none";
*         }
*         //点击登录按钮显示登录层
*          addEvent(login_btn,'click',showLogin);
*         // 执行代码
*         //点击关闭按钮隐藏登录层
*          addEvent(close,'click',hideLogin);
*         // 执行代码
*       }
* 18、在鼠标事件中，可以用clientX和clientY属性来获取鼠标指针的位置。获取鼠标距离屏幕坐标：screenX和scrennY;
* 19、判断是否是ie  isIE
* 20、事件的类型：鼠标事件，键盘事件，HTML事件，突变事件。
* 使用mouseover  和mouseout结合， mousedown和mouseup结合，keydown和keyup经常用this,因为事件处理函数会被认为是分配给对象的方法，所以在这两个结合中分别用this.xxx来改变属性，就可以避免进行浏览器检测。
* 21、typeof的返回值有 undefined boolean number string (加上null 这几个是五种基本数据类型）object (这是复杂数据类型）function  typeof对于null值返回的是object
* 22、Dl  dt dd 定义列表 相当于ui  li  自定义列表以 <dl> 标签开始。每个自定义列表项以 <dt> 开始。每个自定义列表项的定义以 <dd> 开始。

* Js有window对象的history属性。没有history对象。
* relative并不脱离文档流
* Location对象是解析url的。

* ie6bug浮动边距会翻倍，我们只需要加一个display:inline就可以了
* 23、Object.keys(obj)：该方法返回一个由给定对象的所有可枚举自身属性的属性名组成的数组。
* 24、24、网页里的两种盒子模型(W3C盒子模型、IE盒子模型)
* 1：标准W3C盒子模型   火狐
* w3c 盒子模型的范围包括 margin、border、padding、content，并且 content 部分不包含其他部分
* 2： IE盒子模型 
* IE盒子模型的宽和高是不包括padding和border的
*  ie 盒子模型的范围也包括 margin、border、padding、content，和标准 w3c 盒子模型不同的是：ie 盒子模型的 content 部分包含了 border 和 pading。
* 区别在于content部分。
* 在顶部加了doctype声明,那么所有浏览器都显示标准盒子模型，假如不加 doctype 声明，那么各个浏览器会根据自己的行为去理解网页
* 针对这个问题，我们经常使用!important来区分Firefox和IE6.0
* {
* 　　width: 414px !important;
* 　　width: 400px;
* Firefox识别!important，而IE6不识别，且!important的width优先级高，因此FF理解为width: 400px，IE6.0理解为width: 414px，从而显示就相同了。
* 25、流失布局很有用，可以实现宽度等比例缩放和高度根据最高的而变、
* CSS的flexbox布局
* 外层
* .container {  display: flex;  flex-flow: row wrap;
* }


* 内层
* .main {  width: 600px;}
* .left {  flex: 1;}
* .right {  flex: 2;}
* 流失布局特别特别有用！！！！Css3属性  也就是伸缩盒模型
* Flexbox布局能够让我们很轻松的实现以下效果：
* 在不设置元素的具体宽度的情形下将元素排成横排，并在一排的空间不够的时候折行。
*    快速的将元素排成竖排。
*    将元素沿着父容器的左边、右边或中间或者两端(之前只能使用text-align:justify，还需要为低版本浏览器做很多兼容)排齐。
*    改变元素显示的顺序而不改变HTML代码。
*    将每个元素占有的空间设置为父元素宽度／高度的一个比例，却不用担心在父元素的尺寸设置为百分比值的时候或是窗口的尺寸变化的时候布局会坏掉。
*    实现元素的水平，垂直居中
* 26、Javascript的变量的scope是根据方法块来划分的（也就是说以function的一对大括号｛ ｝来划分）。切记，是function块，而for、while、if块并不是作用域的划分标准
* 1.for(var i=0;i<3;i++){  
* 2.        alert("in for scope:"+i);  // i的值是 0、1、2, 当i为3时跳出循环  
* 3.    }  
* 4.    alert("after for scope:"+i);  // i的值是3，注意，此时已经在for scope以外，但i的值仍然保留为3  

* 5.      

* 作用域的问题，全部变量和局部变量，详细看下面：
* http://blog.csdn.net/zyz511919766/article/details/7276089
* 1.alert(a); //a为undefined! 这个a并不是全局变量，这是因为在function scope里已经声明了（函数体倒数第4行）一个重名的局部变量,  
* 2.                     //所以全局变量a被覆盖了，这说明了Javascript在执行前会对整个脚本文件的定义部分做完整分析,所以在函数test()执行前,  
* 3.                     //函数体中的变量a就被指向内部的局部变量.而不是指向外部的全局变量. 但这时a只有声明，还没赋值，所以输出undefined。  
* 4.        a=4         
* 5.        alert(a);  //a为4,没悬念了吧？ 这里的a还是局部变量哦！  
* 6.        var a;     //局部变量a在这行声明  
* 7.        alert(a);  //a还是为4,这是因为之前已把4赋给a了  
* 当全局变量跟局部变量重名时，局部变量的scope会覆盖掉全局变量的scope，当离开局部变量的scope后，又重回到全局变量的scope，而当全局变量遇上局部变量时
* 27、Firefox 不支持 DOM 对象的 outerHTML innerText outerText 属性。
* 28、怎样看一个属性是否可被枚举  

* 一般console.log输出对象的时候，只会输出这个对象的直接属性，不会输出继承的原型链上的属性，这是因为原型链上的大多数属性的enumerable的属性是false。不可列举的，所以就显示不出。

* 这个可以设置对象的属性不可枚举。
* 29、js 的get set方法


* 第一个是调用了get  第二个是调用了set  直接man.age=100
* Get  set方法和原型链    若一个对象继承了父类对象，那么调用set方法的时候，若当前对象没有这个属性，那么调用的就是父类的那个属性，不会再当前对象新建属性，但是如果想要实现这个效果，那么就给当前对象添加属性
* 这个方法去添加。
* 这种方式是创建一个新的对象，以o作为原型
* 一元操作符+，尝试将val变为number，若不能转为number，则返回NAN


* get/ set 方法，逗号分隔，get 读取，set 赋值。
* 如果属性有get/set方法，直接给属性赋值，是不成功的。
* 因为Object.defineProperty方法创建的属性
* 默认的writeable,configurable是false的
* 因此不能设置
* 设置configurable 为true,就可设置obj.z 的值
* 设置writeable 为true，就可以改变原型该属性的值
* 如果一个属性的 enumerable为 false的话，也就是不可枚举，不能用for in去实现显示出来，


* 这个返回的是可枚举的对象的属性key值
* value(true/false):属性是否有值
* writable(true/false):属性是否可以修改，是否可写
* enumerable(true/false):属性是否可以遍历、枚举
* configurable(true/false):属性是否可以再被修改；也表示可不可以通过delete方式删除掉该属性，true表示可以删除，false表示不可以删除


* Object.defineProperty( obj , property, value )创建single属性[ value, writable, configurable, enumerable]默认为false
* Object.getOwnPropertyDescriptor( obj, property)查看对象的四个属性标签[ value, writable, configurable, enumerable]。如果property与obj名称不一样的话，则返回undefined.
* Object.keys( obj )获取对象的可枚举属性
* Get  set也就可以这样写


* 30、1、class：表示对象是哪一个类型 Object.prototype.toString()会把参数先变为对象
* 2、extensible 对象是否可以扩展，默认为true
* 3、通过Object.isExtensible(obj)判断是否可扩展；
* 通过Object.preventExtensions(obj)阻止增加新的属性，但是要加上Object.seal(obj)才算是真正的限制修改、删除，此时（configurable = false）。通过Object.isSealed(obj) //判断是否被隐藏。
* 4、通过Object.freeze是更进一步（writeable和configurable都为false）
* Object.isFrozen(obj) //判断对象当前是否被冻结
* Object.freeze对与原型链上的没有影响。
* Object.preventExtensions() 方法让一个对象变的不可扩展，也就是永远不能再添加新的属性。
* Object.seal() 方法可以让一个对象密封，并返回被密封后的对象。密封对象是指那些不能添加新的属性，不能删除已有属性，以及不能修改已有属性的可枚举性、可配置性、可写性，但可能可以修改已有属性的值的对象。
* Object.freeze() 方法可以冻结一个对象。冻结对象是指那些不能添加新的属性，不能修改已有属性的值，不能删除已有属性，以及不能修改已有属性的可枚举性、可配置性、可写性的对象。也就是说，这个对象永远是不可变的。该方法返回被冻结的对象。


* 注意：上述提到的方法只是针对某个对象的，比如说冻结一个对象时，并不会影响对象的原型链，如果想对原型链做类似处理的话，可以通过Object.prototypeof（）的方法拿到对象的原型，一层层遍历，然后freeze
* 31、序列化
* 通过全局的JSON.stringify(obj);做序列化处理
* 注意：
* 1、当你对象中有属性的值是undefined的时候，这该属性是不会出现在序列化字符串的结果里
* 2、当你属性的值是NaN或者Infinity时，序列化的结果是null；当你的属性值是new Date（），序列化的结果是UTC的时间格式
* 后端返回来JSON数据时，采用JSON.parse来转化；合法的JSON的属性必须用双引号引起来，JSON.parse('{"x":1}');//字符串变为对象 obj.x//1
* 想要自定义序列可以改写toJSON方法
* 32、valueOf是返回对象原始值,toString是将转化成字符串。
* valueOf - 尝试把对象转换为基本类型时自动调用的函数，可自己定义
* 使用一元运算符 + 可转换为数字
* 当toString 和 valueOf 同时存在，先寻找valueOf，如果不存在或不合法的值（为对象），则再寻找toString；否则使用valueOf的方法。
* 33、js数组是弱类型的，可以把字符，数组，字符串那些不同类型都在一个数组里面。
* 这是二维数组的方式




