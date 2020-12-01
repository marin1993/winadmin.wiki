<div class="doc-content">
                <h1>开始菜单 - start</h1>
                <hr>
                <blockquote class="layui-elem-quote">WinAdmin开始菜单模块，菜单加载、右键菜单等。采用Json数据渲染，你只需要提供一个后台接口，即可完成一系列配置。</blockquote>
                <blockquote class="layui-elem-quote doc-text">模块加载名称：<em>start</em></blockquote>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="quickuse">快速使用</a></legend>
                </fieldset>
                <p>使用方式为Layui模块化加载：</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="模块化加载menu"><h3 class="layui-code-h3">模块化加载menu<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>layui.config({</li><li>    base: './lib/winui/js/' //指定 winui.start.js 所在目录</li><li>}).extend({  //指定 js 别名</li><li>    start: 'winui.start'  //不可省略</li><li>}).use(['start'], function () {</li><li>    var $ = layui.jquery</li><li>        ,menu = winui.menu;   //menu依赖于winui模块，所以加载了menu模块后winui以及其他依赖模块也加载了。</li><li> </li><li>    //基础配置</li><li>    menu.config({</li><li> </li><li>    });</li><li> </li><li>    //初始化</li><li>    menu.init(function(menuItem){</li><li> </li><li>        //初始化完毕回调</li><li> </li><li>    });</li><li>});</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span>start模块加载后，使用的对象名叫winui.menu而不是winui.start。因为后期设计可能start模块不止menu一个对象，可能会有Tile（磁贴）。</p>
                <!--corefunc-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="corefunc">核心方法</a></legend>
                </fieldset>
                <p>有且只有一个方法，完成菜单渲染。</p>
                <!--init-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="init">winui.menu.init(options, done)</a> - 菜单初始化</legend>
                </fieldset>
                <p>初始化菜单。options为基础参数，done为数据渲染完毕的回调函数，携带一个 <a style="color:#01AAED" href="#menuItem">menuItem</a> 参数。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.menu.init"><h3 class="layui-code-h3">winui.menu.init<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.menu.init({</li><li>    url: '/menu/list'</li><li>    ,method: 'get'</li><li>    ,data: { token: 'WinAdmin' }</li><li>},function(menuItem){</li><li> </li><li>    //数据渲染完毕回调，携带一个参数，可对菜单项进行事件绑定</li><li>    </li><li>});</li></ol></pre>
                <p>该方法也有另一种写法：</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.menu.init"><h3 class="layui-code-h3">winui.menu.init<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.menu.config({</li><li>    url: '/menu/list'</li><li>    ,method: 'get'</li><li>    ,data: { token: 'WinAdmin' }</li><li>}).init(function(menuItem){</li><li> </li><li>    //数据渲染完毕回调，携带一个参数，可对菜单项进行事件绑定</li><li>    </li><li>});</li></ol></pre>
                <p>这意味着 <em>winui.menu.init(options, done)</em> options参数可以省略，但有效的前提是你进行过一次基础配置。</p>
                <p>此外，你也可以省略所有参数，如：</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.menu.init"><h3 class="layui-code-h3">winui.menu.init<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>//重载菜单</li><li>winui.menu.init();</li></ol></pre>
                <p>这样的写法常用来重载菜单，假如你的菜单数据改变了，你只需要调用该方法，即可重新渲染，且回调函数依然有效。</p>
                <p style="color:#009688">options参数一览</p>
                <table class="layui-table">
                    <colgroup>
                        <col width="100">
                        <col width="100">
                        <col>
                    </colgroup>
                    <thead>
                        <tr>
                            <th>参数</th>
                            <th>类型</th>
                            <th>说明</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>url</td>
                            <td>String</td>
                            <td>接口地址。</td>
                        </tr>
                        <tr>
                            <td>method</td>
                            <td>String</td>
                            <td>接口http请求类型，默认：get</td>
                        </tr>
                        <tr>
                            <td>data</td>
                            <td>Object</td>
                            <td>接口的其它参数。如：data: { token: 'WinAdmin', id: 1 }</td>
                        </tr>
                    </tbody>
                </table>
                <p>是否感觉似曾相识，其实这个方法可以由winui对象来配置和初始化，详见：<a style="color:#01AAED" href="/doc/winui#menu">菜单配置</a></p>
                <p><span style="color:#FF5722">注意：</span>url接口所响应的数据务必按照模板提供的 <em>allmenu.json</em> 文件中的格式，此外你也可以不用异步接口，而直接在开始菜单写html，然后自己写单击事件来打开对应菜单。</p>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="menuItem">菜单项</a></legend>
                </fieldset>
                <p> <em>winui.menu.init()</em> 的回调函数所携带的参数。它包含下列方法：</p>
                <!--onclick-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="onclick">menuItem.onclick(callback)</a> - 菜单项单击事件</legend>
                </fieldset>
                <p>用法简单，参数类型为Function，单击时触发回调函数，携带两个参数。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="menuItem.onclick"><h3 class="layui-code-h3">menuItem.onclick<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.menu.init(function(menuItem){</li><li>    //监听双击事件</li><li>    menuItem.onclick(function (id, elem) {</li><li> </li><li>        //id为当前双击菜单项的win-id</li><li> </li><li>        //elem为当前双击菜单项的Dom对象</li><li> </li><li>        var url = $(elem).attr('win-url');  //获取Dom对象上的url</li><li>    });</li><li>});</li></ol></pre>
                <!--contextmenu-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="contextmenu">menuItem.contextmenu(options)</a> - 右键快捷菜单绑定</legend>
                </fieldset>
                <p><span style="color:#FF5722">和desktopApp的快捷菜单有所不同</span>，当你想定义一个项时，你可以 <em>item:[{icon: 'fa-cog',text: '设置'}]</em> 。当然，你也可以定义多个项，比如 <em>item:[{icon: 'fa-cog',text: '设置'}，{icon: 'fa-close',text: '关闭'}]</em> 。而每个项的回调依次是 <em>item1:function(){}</em> 、 <em>item2:function(){}</em> 以此类推，如：</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="menuItem.contextmenu"><h3 class="layui-code-h3">menuItem.contextmenu<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.menu.init(function(menuItem){</li><li>    //绑定右键快捷菜单</li><li>    menuItem.contextmenu({</li><li>        item: [{</li><li>            icon: 'fa-cog'</li><li>            , text: '设置'</li><li>        }, {</li><li>            icon: 'fa-close'</li><li>            , text: '关闭'</li><li>        }],</li><li>        item1: function (id, elem) {</li><li>            //设置回调</li><li> </li><li>            console.log(id);</li><li>            console.log(elem);</li><li>        },</li><li>        item2: function (id, elem) {</li><li>            //关闭回调</li><li>            //id为当前双击菜单项的win-id</li><li> </li><li>            //elem为当前双击菜单项的Dom对象</li><li>        }</li><li>    });</li><li>});</li></ol></pre>
                <p>没错，它多了个icon，也就是右键菜单项前面可以增加图标了，目前只支持font-awesome图标，当然你也可以不写icon，如：<em>item:[{text: '打开'},{text: '关闭'}]</em> ，如此将不会显示图标。</p>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="end">结语</a></legend>
                </fieldset>
                <blockquote class="layui-elem-quote layui-quote-nm">嘿嘿嘿，这块很少，没什么好说的，尽情享用吧！</blockquote>
                <blockquote class="layui-elem-quote">WinAdmin - Win10风格前端模板</blockquote>
            </div>