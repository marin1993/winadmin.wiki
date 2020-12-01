<div class="doc-content">
                <h1>桌面助手 - helper</h1>
                <hr>
                <blockquote class="layui-elem-quote">WinAdmin桌面插件，集美貌与才华于一身，可用于存储便签，以及常用功能的触发器。它默认有两个工具：添加便签、主题设置，当然其他工具可以自定义。</blockquote>
                <blockquote class="layui-elem-quote doc-text">模块加载名称：<em>helper</em></blockquote>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="quickuse">快速使用</a></legend>
                </fieldset>
                <p>使用方式为Layui模块化加载：</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="模块化加载helper"><h3 class="layui-code-h3">模块化加载helper<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>layui.config({</li><li>    base: './lib/winui/js/' //指定 winui.desktop.js 所在目录</li><li>}).extend({  //指定 js 别名</li><li>    helper: 'winui.helper'  //不可省略</li><li>}).use(['helper'], function () {</li><li>    var $ = layui.jquery</li><li>        ,helper = winui.helper;   //helper依赖于winui模块，所以加载了helper模块后winui以及其他依赖模块也加载了。</li><li> </li><li>    //添加一个桌面助手工具</li><li>    winui.helper.addTool([{</li><li>        tips: '切换壁纸',</li><li>        icon: 'fa-television',</li><li>        click: function (e) {</li><li>            layer.msg('这个是自定义的工具栏', { zIndex: layer.zIndex });</li><li>        }</li><li>    }]);</li><li>});</li></ol></pre>
                <p>桌面助手为自动渲染，所以不需要执行任何代码，只要你加载了该模块，就会自动出现桌面助手。</p>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="note">关于便签</a></legend>
                </fieldset>
                <p style="color:#FF5722">便签使用本地存储，清除浏览器数据后无效。输入内容后，让输入框失去焦点即保存当前便签，想要删除便签，只需把对应内容清空，然后让输入框失去焦点即可。最多可添加五条便签，多了不好看。</p>
                <!--corefunc-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="corefunc">核心方法</a></legend>
                </fieldset>
                <p>桌面助手这块是新加的功能，目前不建议更多的使用，这里提供了一个方法，其实它远不止于此，有兴趣可以查看源码。</p>
                <!--addTool-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="addTool">winui.helper.addTool(options)</a> - 扩展工具栏</legend>
                </fieldset>
                <p>使用该方法可以为桌面助手自定义工具栏。options为数组类型，这意味着你可以一次性扩展多个工具</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.desktop.init"><h3 class="layui-code-h3">winui.desktop.init<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>//添加两个桌面助手工具</li><li>winui.helper.addTool([{</li><li>    tips: '切换壁纸',</li><li>    icon: 'fa-television',</li><li>    click: function (e) {</li><li>        layer.msg('这个是自定义的工具栏', { zIndex: layer.zIndex });</li><li>    }</li><li>},{</li><li>    tips: '邮件',</li><li>    icon: 'fa-envelope-o',</li><li>    click: function (e) {</li><li>        //打开邮箱</li><li>        winui.window.open({</li><li>        });</li><li>    }</li><li>}]);</li></ol></pre>
                <p><span style="color:#FF5722">注意：</span>1.只能是font-awesome图标 2.只有点击事件</p>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="end">结语</a></legend>
                </fieldset>
                <blockquote class="layui-elem-quote layui-quote-nm">嘿嘿嘿，这块很少，没什么好说的，尽情享用吧！</blockquote>
                <blockquote class="layui-elem-quote">WinAdmin - Win10风格前端模板</blockquote>
            </div>