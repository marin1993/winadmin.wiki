<div class="doc-content">
                <h1>窗口管理 - window</h1>
                <hr>
                <blockquote class="layui-elem-quote">WinAdmin窗口管理模块，窗口的打开、关闭、最大化、最小化等。由Layui独立组件layer改编而成。window模块源于layer，但却不同于layer，除了特有的皮肤，还有一些独特的功能，如：界面上存在任务栏的话，窗口打开的同时会生成任务栏项、最顶层的窗口的任务项高亮、双击标题栏最大化等。</blockquote>
                <blockquote class="layui-elem-quote doc-text">模块加载名称：<em>window</em></blockquote>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="quickuse">快速使用</a></legend>
                </fieldset>
                <p>使用方式为Layui模块化加载：</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="模块化加载window"><h3 class="layui-code-h3">模块化加载window<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>layui.config({</li><li>    base: './lib/winui/js/' //指定 winui.window.js 所在目录</li><li>}).extend({  //指定 js 别名</li><li>    window: 'winui.window'  //不可省略</li><li>}).use(['window'], function () {</li><li>    var $ = layui.jquery;   //window依赖于winui模块，所以加载了window模块后winui以及其他依赖模块也加载了。</li><li> </li><li>    //打开一个窗口</li><li> </li><li>    winui.window.open({</li><li>        id: 'test'  </li><li>        ,type: 2</li><li>        ,title: '测试窗口'</li><li>        ,content: 'test.html'</li><li>    });</li><li>});</li></ol></pre>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="basicparam">基础参数</a></legend>
                </fieldset>
                <p>这里所列举的参数主要指调用方法时用到的配置项，如 <em>winui.window.open({ content: '' })</em> ，其中content是基础参数，以键值形式存在。</p>
                <!--id-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="id">id</a> - 唯一标识</legend>
                </fieldset>
                <p><span>类型</span>：String，<span>默认</span>：随机字符串</p>
                <p>窗口的唯一标识，也是 <em>winui.window.open({})</em> 的返回值。相同id的窗口只允许打开一个。</p>
                <!--type-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="type">type</a> - 窗口类型</legend>
                </fieldset>
                <p><span>类型</span>：Number，<span>默认</span>：2</p>
                <p>type支持两种类型的值。可传入的值有：1（页面层/HTML层）2（iframe层）</p>
                <p><span style="color:#FF5722">注意：以type:1这种方式打开的页面里的内容会受到窗口zIndex的影响，导致layer很多功能无法使用，比如：在这种方式打开的页面中使用layer.msg('')所弹出的信息框将会被窗口本身覆盖而看不见。故type:1这种方式需谨慎使用。</span></p>
                <!--title-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="title">title</a> - 窗口标题</legend>
                </fieldset>
                <p><span>类型</span>：String/Array，<span>默认</span>：''</p>
                <p>title支持两种类型的值。若你传入的是普通的字符串，如title :'我是标题'，那么只会改变标题文本；若你还需要自定义标题区域样式，那么你可以title: ['文本', 'font-size:18px;']，数组第二项可以写任意css样式；</p>
                <!--content-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="content">content</a> - 窗口内容</legend>
                </fieldset>
                <p><span>类型</span>：String/DOM，<span>默认</span>：''</p>
                <p>content可以传入普通的html内容，还可以指定DOM或者直接写URL，随着type的不同而不同。譬如：</p>
                <pre class="layui-code layui-box layui-code-view"><h3 class="layui-code-h3">code<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>/!*</li><li> 如果是页面层</li><li> */</li><li>winui.window.open({</li><li>  type: 1, </li><li>  content: '传入任意的文本或html' //这里content是一个普通的String</li><li>});</li><li>winui.window.open({</li><li>  type: 1,</li><li>  content: $('#id') //这里content是一个DOM，注意：最好该元素要存放在body最外层，否则可能被其它的相对元素所影响</li><li>});</li><li> </li><li>/!*</li><li> 如果是iframe层</li><li> */</li><li>winui.window.open({</li><li>  type: 2, </li><li>  content: 'http://www.lyblogs.cn' //这里content是一个URL</li><li>}); </li><li></li></ol></pre>
                <!--area-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="area">area</a> - 窗口宽高</legend>
                </fieldset>
                <p><span>类型</span>：String/Array，<span>默认</span>：['70vw', '80vh']</p>
                <p>在默认状态下，窗口的宽高是浏览器视口宽高的70%和80%，但当你只想定义宽度时，你可以 <em style="color:#808080">area: '500px'</em> ，高度是自适应的。当你宽高都要定义时，你可以 <em style="color:#808080">area: ['500px', '300px']</em> </p>
                <!--offset-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="offset">offset</a> - 窗口坐标</legend>
                </fieldset>
                <p><span>类型</span>：String/Array，<span>默认</span>：垂直水平居中</p>
                <p style="color:#009688">offset取值一览</p>
                <table class="layui-table">
                    <colgroup>
                        <col width="200">
                        <col>
                    </colgroup>
                    <thead>
                        <tr>
                            <th>值</th>
                            <th>说明</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>offset: 'auto'</td>
                            <td>默认坐标，即垂直水平居中</td>
                        </tr>
                        <tr>
                            <td>offset: '100px'</td>
                            <td>只定义top坐标，水平保持居中</td>
                        </tr>
                        <tr>
                            <td>offset: ['100px', '50px']</td>
                            <td>同时定义top、left坐标</td>
                        </tr>
                    </tbody>
                </table>
                <!--anim-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="anim">anim</a> - 窗口打开动画</legend>
                </fieldset>
                <p><span>类型</span>：Number，<span>默认</span>：0</p>
                <p>出场动画全部采用CSS3。目前anim可支持的动画类型有0-6 如果不想显示动画，设置 <em style="color:#808080">anim: -1</em> 即可。</p>
                <p style="color:#009688">anim取值一览</p>
                <table class="layui-table">
                    <colgroup>
                        <col width="200">
                        <col>
                    </colgroup>
                    <thead>
                        <tr>
                            <th>值</th>
                            <th>说明</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>anim: 0</td>
                            <td>平滑放大。默认</td>
                        </tr>
                        <tr>
                            <td>anim: 1</td>
                            <td>从上掉落</td>
                        </tr>
                        <tr>
                            <td>anim: 2</td>
                            <td>从最底部往上滑入</td>
                        </tr>
                        <tr>
                            <td>anim: 3</td>
                            <td>从左滑入</td>
                        </tr>
                        <tr>
                            <td>anim: 4</td>
                            <td>从左翻滚</td>
                        </tr>
                        <tr>
                            <td>anim: 5</td>
                            <td>渐显</td>
                        </tr>
                        <tr>
                            <td>anim: 6</td>
                            <td>抖动</td>
                        </tr>
                    </tbody>
                </table>
                <!--shade-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="shade">shade</a> - 遮罩</legend>
                </fieldset>
                <p><span>类型</span>：String/Array/Boolean，<span>默认</span>：0</p>
                <p>默认不显示遮罩。如果你想显示0.3透明度的黑色背景遮罩，设置 <em style="color:#808080">shade: 0.3</em> ；如果你想定义别的颜色，可以设置 <em style="color:#808080">shade: [0.3, '#393D49']</em> ；如果你不想显示遮罩，设置 <em style="color:#808080">shade: 0</em> 即可。</p>
                <!--min-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="min">min</a> - 最小化按钮</legend>
                </fieldset>
                <p><span>类型</span>：Boolean，<span>默认</span>：true</p>
                <p>默认显示最小化按钮，如果你不想显示最小化按钮，设置 <em style="color:#808080">min:false</em> 即可。</p>
                <!--max-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="max">max</a> - 最大化按钮</legend>
                </fieldset>
                <p><span>类型</span>：Boolean，<span>默认</span>：true</p>
                <p>默认显示最大化按钮，如果你不想显示最大化按钮，设置 <em style="color:#808080">max:false</em> 即可。</p>
                <!--refresh-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="refresh">refresh</a> - 刷新按钮</legend>
                </fieldset>
                <p><span>类型</span>：Boolean，<span>默认</span>：false</p>
                <p>默认不显示刷新按钮，如果你想显示刷新按钮，设置 <em style="color:#808080">refresh:true</em> 即可。</p>
                <p><span style="color:#FF5722">注意：只有type:2类型的窗口才有效果。</span></p>
                <!--maxOpen-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="maxOpen">maxOpen</a> - 窗口打开最大化</legend>
                </fieldset>
                <p><span>类型</span>：Number，<span>默认</span>：-1</p>
                <p>默认禁用打开最大化，如果你想让窗口打开最大化，可以设置此参数。</p>
                <p style="color:#009688">maxOpen取值一览</p>
                <table class="layui-table">
                    <colgroup>
                        <col width="200">
                        <col>
                    </colgroup>
                    <thead>
                        <tr>
                            <th>值</th>
                            <th>说明</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>maxOpen: -1</td>
                            <td>禁用窗口打开最大化</td>
                        </tr>
                        <tr>
                            <td>maxOpen: 1</td>
                            <td>窗口打开后手动调用最大化方法，前置条件max:true。会有动画延迟，效果不是很好。（不推荐）</td>
                        </tr>
                        <tr>
                            <td>maxOpen: 2</td>
                            <td>以铺满的宽高打开窗口，并非真正意义上的最大化。（推荐）</td>
                        </tr>
                    </tbody>
                </table>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="corefun">核心方法</a></legend>
                </fieldset>
                <p>窗口管理的核心方法。</p>
                <!--config-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="config">winui.window.config(options)</a> - 全局配置</legend>
                </fieldset>
                <p>使用该方法可全局配置 <em>winui.window.open({})里的参数的默认值</em> ，上述的 <em>options即是基础参数</em> </p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.window.config"><h3 class="layui-code-h3">winui.window.config<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.window.config({</li><li>    anim: -1,   //不使用打开动画</li><li>    miniAnim: -1,   //不使用最小化动画</li><li>    maxOpen: -1 //禁用打开最大化</li><li>});</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span>该方法返回 <em>winui.window</em> 对象本身，你可以进行链式操作，如：<em>winui.window.config({ anim:-1 }).open({ content:'' });</em> 。</p>
                <!--open-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="open">winui.window.open(options)</a> - 打开窗口</legend>
                </fieldset>
                <p>最常用方法，上述的 <em>options即是基础参数</em> </p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.window.open"><h3 class="layui-code-h3">winui.window.open<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>//打开一个id为1的窗口</li><li>var windowId = winui.window.open({</li><li>    id: 1,  </li><li>    title:'Test' </li><li>    type: 1,   </li><li>    content: 'Test' </li><li>});</li><li> </li><li>console.log(windowId);  //显示1</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span>该方法返回窗口 <em>id</em> ，可以用来手动关闭，手动最小化等，如：<em>winui.window.close(windowId);</em> 。</p>
                <!--minimize-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="minimize">winui.window.minimize(param)</a> - 最小化窗口</legend>
                </fieldset>
                <p>手动执行窗口最小化的方法，需要传入窗口的id或者窗口的Dom对象。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.window.minimize"><h3 class="layui-code-h3">winui.window.minimize<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>//打开一个id为1的窗口</li><li>var windowId = winui.window.open({</li><li>    id: 1,  </li><li>    title:'Test' </li><li>    type: 1,   </li><li>    content: 'Test' </li><li>});</li><li> </li><li>winui.window.minimize(windowId);  //最小化id为1的窗口</li></ol></pre>
                <!--close-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="close">winui.window.close(param)</a> - 关闭窗口</legend>
                </fieldset>
                <p>手动关闭窗口的方法，需要传入窗口的id或者窗口的Dom对象。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.window.close"><h3 class="layui-code-h3">winui.window.close<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>//打开一个id为1的窗口</li><li>var windowId = winui.window.open({</li><li>    id: 1,  </li><li>    title:'Test' </li><li>    type: 1,   </li><li>    content: 'Test' </li><li>});</li><li> </li><li>winui.window.close(windowId);  //关闭id为1的窗口</li></ol></pre>
                <!--setTop-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="setTop">winui.window.setTop(param)</a> - 置顶窗口</legend>
                </fieldset>
                <p>手动置顶窗口的方法，需要传入窗口的id或者窗口的Dom对象。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.window.setTop"><h3 class="layui-code-h3">winui.window.setTop<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>//打开一个id为1的窗口</li><li>var windowId = winui.window.open({</li><li>    id: 1,  </li><li>    title:'Test' </li><li>    type: 1,   </li><li>    content: 'Test' </li><li>});</li><li> </li><li>winui.window.setTop(windowId);  //置顶id为1的窗口</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span>如果窗口为最小化，会恢复并置顶。</p>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="otherfun">其他方法</a></legend>
                </fieldset>
                <p>窗口管理的辅助方法。</p>
                <!--msg-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="msg">winui.window.msg(content, options, end)</a> - 提示框</legend>
                </fieldset>
                <p>为了显示在所有窗口最前面而重写的方法，主要用于type:1类型的窗口，用法详见：<a href="http://www.layui.com/doc/modules/layer.html#layer.msg" target="_blank" style="color:#01AAED">layer.msg</a>。</p>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="confirm">winui.window.confirm(content, options, yes, cancel)</a> - 询问框</legend>
                </fieldset>
                <p>为了显示在所有窗口最前面而重写的方法，主要用于type:1类型的窗口，用法详见：<a href="http://www.layui.com/doc/modules/layer.html#layer.confirm" target="_blank" style="color:#01AAED">layer.confirm</a>。</p>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="load">winui.window.load(icon, options)</a> - 加载层</legend>
                </fieldset>
                <p>为了显示在所有窗口最前面而重写的方法，主要用于type:1类型的窗口，用法详见：<a href="http://www.layui.com/doc/modules/layer.html#layer.load" target="_blank" style="color:#01AAED">layer.load</a>。</p>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="end">结语</a></legend>
                </fieldset>
                <blockquote class="layui-elem-quote layui-quote-nm">上述大多方法源于Layui的layer模块，所以有很多相似之处。传送门：<a style="color:#01AAED;" href="http://www.layui.com/doc/modules/layer.html" target="_blank">layer文档</a></blockquote>
                <blockquote class="layui-elem-quote">WinAdmin - Win10风格前端模板</blockquote>
            </div>