<div class="doc-content">
                <h1>核心对象 - winui</h1>
                <hr>
                <blockquote class="layui-elem-quote">说它是WinAdmin的核心是因为它作为window（窗口）、desktop（桌面）、menu（菜单）的载体，其实WinAdmin的真正核心是窗口管理对象（winui.window），当然winui对象也提供相当多的辅助方法和核心方法，比如：显示系统时间，网页全屏，生成Guid，初始化WinAdmin，设置背景图、颜色等。</blockquote>
                <blockquote class="layui-elem-quote doc-text">模块加载名称：<em>winui</em></blockquote>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="quickuse">快速使用</a></legend>
                </fieldset>
                <p>winui很多方法需要HTML的配合，也就是模板中入口页面index.html中的HTML结构，当然他也可以在自定义页面中使用，完成一些如颜色渲染，Tab初始化等任务，使用方式为Layui模块化加载：</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="模块化加载winui"><h3 class="layui-code-h3">模块化加载winui<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>layui.config({</li><li>    base: './lib/winui/js/' //指定 winui.js 所在目录</li><li>}).extend({  //指定 js 别名</li><li>    winui: 'winui'  //别名相同可省略</li><li>}).use(['winui'], function () {</li><li>    var $ = layui.jquery;   //winui依赖于jquery、layer、element模块，所以加载了winui模块后依赖模块也加载了。</li><li> </li><li>    //加载模块后，winui将作为全局对象存在于本页</li><li> </li><li>    winui.init({</li><li>        renderBg: true</li><li>    },function(){</li><li>        //初始化完毕回调</li><li> </li><li>    });</li><li>});</li></ol></pre>
                <!--基础参数-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="basicparam">基础参数</a></legend>
                </fieldset>
                <p>这里所说的基础参数是winui.config()方法中使用的参数。</p>
                <table class="layui-table">
                    <colgroup>
                        <col width="100">
                        <col width="100">
                        <col>
                        <col width="150">
                    </colgroup>
                    <thead>
                        <tr>
                            <th>参数</th>
                            <th>类型</th>
                            <th>说明</th>
                            <th>示例值</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>settings</td>
                            <td>Object</td>
                            <td>winui基础设置，settings使用layui.data()缓存在本地，取的时候使用layui.data('winui').settings即可。</td>
                            <td><a style="color:#01AAED" href="#settings">详见基础设置</a></td>
                        </tr>
                        <tr>
                            <td>desktop</td>
                            <td>Object</td>
                            <td>winui桌面配置，使用该参数的前提是加载了desktop模块。</td>
                            <td><a style="color:#01AAED" href="#desktop">详见桌面配置</a></td>
                        </tr>
                        <tr>
                            <td>menu</td>
                            <td>Object</td>
                            <td>winui菜单配置，使用该参数的前提是加载了start模块。</td>
                            <td><a style="color:#01AAED" href="#menu">详见菜单配置</a></td>
                        </tr>
                    </tbody>
                </table>
                <!--Settings-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="settings">基础设置</a></legend>
                </fieldset>
                <p>settings主要配置一些颜色，背景，开始菜单尺寸等基础设置，settings使用layui.data()缓存在本地，取得时候使用layui.data('winui').settings即可。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="settings"><h3 class="layui-code-h3">settings<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>settings: {</li><li>    color: 32,</li><li>    taskbarMode: 'bottom',</li><li>    startSize: 'sm'</li><li>}</li></ol></pre>
                <!--color-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="color">color</a> - 主题色</legend>
                </fieldset>
                <p><span>类型</span>：Number，<span>默认</span>：31</p>
                <p>这个值是 <span style="color:#01AAED;">主题设置&gt;颜色</span> 中五排八列所对应的代码，如31表示三排一列的主题色。</p>
                <!--bgSrc-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="bgSrc">bgSrc</a> - 桌面背景图路径</legend>
                </fieldset>
                <p><span>类型</span>：String，<span>默认</span>：'images/bg_01.jpg'</p>
                <p>设置桌面背景图的src，在WinAdmin初始化的时候可以选择是否渲染背景图。（默认是Windows 10的经典背景）</p>
                <!--lockBgSrc-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="lockBgSrc">lockBgSrc</a> - 锁屏背景图路径</legend>
                </fieldset>
                <p><span>类型</span>：String，<span>默认</span>：'images/bg_01.jpg'</p>
                <p>设置锁屏背景图的src（默认是Windows 10的经典背景）</p>
                <!--audioSrc-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="audioSrc">audioSrc</a> - 音频路径</legend>
                </fieldset>
                <p><span>类型</span>：String，<span>默认</span>：'待定'</p>
                <p>设置音乐文件的src，在WinAdmin初始化的时候可以选择是否播放该音乐。（默认是Windows XP的开机音乐）</p>
                <!--taskbarMode-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="taskbarMode">taskbarMode</a> - 任务栏模式</legend>
                </fieldset>
                <p><span>类型</span>：String，<span>默认</span>：'bottom'</p>
                <p>taskbarMode默认情况下不用设置，你可以进行如下赋值：</p>
                <table class="layui-table">
                    <thead>
                        <tr>
                            <th>值</th>
                            <th>备注</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>taskbarMode: 'top'</td>
                            <td>任务栏在上</td>
                        </tr>
                        <tr>
                            <td>taskbarMode: 'bottom'</td>
                            <td>任务栏在下</td>
                        </tr>
                        <tr>
                            <td>taskbarMode: 'left'</td>
                            <td>任务栏在左（暂未实现）</td>
                        </tr>
                        <tr>
                            <td>taskbarMode: 'right'</td>
                            <td>任务栏在右（暂未实现）</td>
                        </tr>
                    </tbody>
                </table>
                <!--startSize-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="startSize">startSize</a> - 开始菜单尺寸</legend>
                </fieldset>
                <p><span>类型</span>：String，<span>默认</span>：'sm'</p>
                <p>startSize默认情况下不用设置，你可以进行如下赋值：</p>
                <table class="layui-table">
                    <thead>
                        <tr>
                            <th>值</th>
                            <th>备注</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>startSize: 'xs'</td>
                            <td>迷你版（不显示磁贴）</td>
                        </tr>
                        <tr>
                            <td>startSize: 'sm'</td>
                            <td>中等版（显示一排磁贴）</td>
                        </tr>
                        <tr>
                            <td>startSize: 'lg'</td>
                            <td>宽敞版（显示两排磁贴）</td>
                        </tr>
                    </tbody>
                </table>
                <!--desktop-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="desktop">桌面配置</a></legend>
                </fieldset>
                <p>desktop主要配置桌面APP的数据接口和回调函数等。使用该参数的前提是加载了desktop模块。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="desktop"><h3 class="layui-code-h3">desktop<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>desktop: {</li><li>    options: { </li><li>        url: 'json/desktopmenu.json'</li><li>        ,method: 'get'</li><li>        ,data: { param:'参数' }</li><li>    }</li><li>    ,done: function (desktopApp) {</li><li> </li><li>        //渲染完毕回调</li><li> </li><li>    }</li><li>}</li></ol></pre>
                <p>它等效于：</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="desktop"><h3 class="layui-code-h3">desktop<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.desktop.init({ </li><li>    url: 'json/desktopmenu.json'</li><li>    ,method: 'get'</li><li>    ,data: { param:'参数' }</li><li>},function (desktopApp) {</li><li> </li><li>    //渲染完毕回调</li><li> </li><li>});</li></ol></pre>
                <p>详见：<a style="color:#01AAED" href="/doc/desktop#init">桌面初始化</a></p>
                <!--desktopoptions-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="desktopoptions">options</a> - 桌面基础配置</legend>
                </fieldset>
                <p>桌面基础配置参数一览</p>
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
                <!--desktopdone-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="desktopdone">done</a> - 渲染完毕回调</legend>
                </fieldset>
                <p><span>类型</span>：Function，<span>默认</span>：Null</p>
                <p>该回调携带一个参数 桌面App对象 如：</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="done"><h3 class="layui-code-h3">done<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>done: function (desktopApp) {</li><li>    //do something</li><li>    desktopApp.ondblclick(function (id, elem) {</li><li>        //桌面App双击事件</li><li>    }); </li><li>}</li></ol></pre>
                <p>桌面App对象用法：<a style="color:#01AAED" href="#">desktopApp</a></p>
                <!--menu-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="menu">菜单配置</a></legend>
                </fieldset>
                <p>menu主要配置主菜单的数据接口和回调函数等。使用该参数的前提是加载了start模块。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="menu"><h3 class="layui-code-h3">menu<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>menu: {</li><li>    config: { </li><li>        url: 'json/menu.json'</li><li>        ,method: 'get'</li><li>        ,data: { param:'参数' }</li><li>    }</li><li>    ,done: function (menuItem) {</li><li>        //渲染完毕回调</li><li>    }</li><li>}</li></ol></pre>
                <p>它等效于：</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="menu"><h3 class="layui-code-h3">menu<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.menu.init({ </li><li>    url: 'json/menu.json'</li><li>    ,method: 'get'</li><li>    ,data: { param:'参数' }</li><li>},function (menuItem) {</li><li> </li><li>    //渲染完毕回调</li><li> </li><li>});</li></ol></pre>
                <p>详见：<a style="color:#01AAED" href="/doc/start#init">菜单初始化</a></p>
                <!--menuoptions-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="menuoptions">options</a> - 菜单基础配置</legend>
                </fieldset>
                <p>同：<a style="color:#01AAED" href="#desktopoptions">桌面基础配置</a></p>
                <!--menudone-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="menudone">done</a> - 渲染完毕回调</legend>
                </fieldset>
                <p><span>类型</span>：Function，<span>默认</span>：Null</p>
                <p>该回调携带一个参数 菜单项对象 如：</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="done"><h3 class="layui-code-h3">done<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>done: function (menuItem) {</li><li>    //do something</li><li>    menuItem.onclick(function (elem) {</li><li>        //开始菜单点击</li><li>    });</li><li>}</li></ol></pre>
                <p>菜单项对象用法：<a style="color:#01AAED" href="#">menuItem</a></p>
                <!--核心方法-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="corefun">核心方法</a></legend>
                </fieldset>
                <p>WinAdmin核心方法，初始化配置，初始化，重置颜色等。</p>
                <!--config-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="config">winui.config(options)</a> - 基本配置</legend>
                </fieldset>
                <p>进行初始化的一些配置设置，是winui.init()的前置方法。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.config"><h3 class="layui-code-h3">winui.config<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.config({</li><li>    settings: {</li><li>        color: 32</li><li>    }</li><li>});</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span><em style="color:#808080">winui.config()</em> 方法返回winui对象本身，你可以进行链式操作，如：winui.config().init();</p>
                <p style="color:#009688">options参数详见：<a style="color:#01AAED" href="#basicparam">基础参数</a></p>
                <!--init-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="init">winui.init(options, done)</a> - 初始化</legend>
                </fieldset>
                <p>WinAdmin初始化，如：颜色渲染，桌面、菜单等数据渲染和事件绑定。一般情况下只有在入口页面会调用这个方法。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.init"><h3 class="layui-code-h3">winui.init<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.init({</li><li>    audioPlay: false, //是否播放音乐</li><li>    renderBg: true //是否渲染背景图 </li><li>}, function () {</li><li>    //初始化完毕回调</li><li>});</li></ol></pre>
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
                            <td>audioPlay</td>
                            <td>Boolean</td>
                            <td>是否播放音乐，默认false。音乐只会播放一次，第二次播放需要关闭当前页面从新打开，刷新无用。</td>
                        </tr>
                        <tr>
                            <td>renderBg</td>
                            <td>Boolean</td>
                            <td>是否渲染背景图，默认false。由于js是写在页面底部，所以不太推荐使用这个来渲染，背景图应写在css或者页面头部的时候就开始加载。如果该项为false需要你自行设置背景图。</td>
                        </tr>
                    </tbody>
                </table>
                <!--resetColor-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="resetColor">winui.resetColor(color)</a> - 设置主题色</legend>
                </fieldset>
                <p>使用该方法可重置主界面主题色和当前打开的一级窗口的主题色。<span style="color:#FF5722">一般用于iframe版新窗口打开时，需要同步渲染当前主题色。</span></p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.resetColor"><h3 class="layui-code-h3">winui.resetColor<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.resetColor();     //按当前主题色再次进行渲染。</li><li>winui.resetColor(31);   //将当前主题色调整为3排1列的主题色。</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span><em style="color:#808080">winui.resetColor(color)</em> 方法color参数可省略，若省略参数，则按当前颜色再次进行渲染。</p>
                <p style="color:#009688">color参数一览</p>
                <div class="color-choose">
                    <div class="theme-color-11">11</div>
                    <div class="theme-color-12">12</div>
                    <div class="theme-color-13">13</div>
                    <div class="theme-color-14">14</div>
                    <div class="theme-color-15">15</div>
                    <div class="theme-color-16">16</div>
                    <div class="theme-color-17">17</div>
                    <div class="theme-color-18">18</div>
                    <div class="theme-color-21">21</div>
                    <div class="theme-color-22">22</div>
                    <div class="theme-color-23">23</div>
                    <div class="theme-color-24">24</div>
                    <div class="theme-color-25">25</div>
                    <div class="theme-color-26">26</div>
                    <div class="theme-color-27">27</div>
                    <div class="theme-color-28">28</div>
                    <div class="theme-color-31">31</div>
                    <div class="theme-color-32">32</div>
                    <div class="theme-color-33">33</div>
                    <div class="theme-color-34">34</div>
                    <div class="theme-color-35">35</div>
                    <div class="theme-color-36">36</div>
                    <div class="theme-color-37">37</div>
                    <div class="theme-color-38">38</div>
                    <div class="theme-color-41">41</div>
                    <div class="theme-color-42">42</div>
                    <div class="theme-color-43">43</div>
                    <div class="theme-color-44">44</div>
                    <div class="theme-color-45">45</div>
                    <div class="theme-color-46">46</div>
                    <div class="theme-color-47">47</div>
                    <div class="theme-color-48">48</div>
                    <div class="theme-color-51">51</div>
                    <div class="theme-color-52">52</div>
                    <div class="theme-color-53">53</div>
                    <div class="theme-color-54">54</div>
                    <div class="theme-color-55">55</div>
                    <div class="theme-color-56">56</div>
                    <div class="theme-color-57">57</div>
                    <div class="theme-color-58">58</div>
                </div>
                <!--getSetting-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="getSetting">winui.getSetting(key)</a> - 获取基础配置</legend>
                </fieldset>
                <p>使用该方法可获取WinAdmin基础配置。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.getSetting"><h3 class="layui-code-h3">winui.getSetting<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>var taskbarMode = winui.getSetting('taskbarMode');      //获取当前任务栏模式。</li><li>var startSize = winui.getSetting('startSize');          //获取当前开始菜单尺寸。</li></ol></pre>
                <p style="color:#009688">key参数详见：<a style="color:#01AAED" href="#settings">基础配置</a></p>
                <!--其他方法-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="otherfun">其他方法</a></legend>
                </fieldset>
                <!--verifyForm-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="verifyForm">winui.verifyForm(button)</a> - 表单验证</legend>
                </fieldset>
                <p>该方法将layui的表单验证进行了重写（由于layui的表单验证的提示语可能会被覆盖，所以重写）。<span style="color: #FF5722">该方法需配合form.on('submit(filter)')使用，需要验证的元素标签需带有win-verify=""属性，此外只有Layui验证的那几种基本验证可用，暂不支持自定义。</span></p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.verifyForm"><h3 class="layui-code-h3">winui.verifyForm<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>&lt;form class="layui-form" action=""&gt;</li><li>    &lt;div class="layui-form-item"&gt;</li><li>        &lt;label class="layui-form-label"&gt;菜单图标&lt;/label&gt;</li><li>        &lt;div class="layui-input-block"&gt;</li><li>            &lt;input type="text" name="icon" win-verify="required" class="layui-input" /&gt;</li><li>        &lt;/div&gt;</li><li>    &lt;/div&gt;</li><li>    &lt;div class="layui-form-item"&gt;</li><li>        &lt;div class="layui-input-block"&gt;</li><li>            &lt;button class="winui-btn" lay-submit lay-filter="formAddMenu"&gt;确定&lt;/button&gt;</li><li>        &lt;/div&gt;</li><li>    &lt;/div&gt;</li><li>&lt;/form&gt;</li><li> </li><li>form.on('submit(formAddMenu)', function (data) {</li><li>    //表单验证</li><li>    if (winui.verifyForm(data.elem)) {</li><li>        //验证通过</li><li>    }</li><li>    return false;</li><li>});</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span><em style="color:#808080">winui.verifyForm(button)</em> 方法button参数为触发验证的对象，一般使用layui表单提交中的data.elem。</p>
                <!--resetTaskbar-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="resetTaskbar">winui.resetTaskbar(taskbarMode)</a> - 设置任务栏位置</legend>
                </fieldset>
                <p>使用该方法可设置任务栏的位置。一般不常用。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.resetTaskbar"><h3 class="layui-code-h3">winui.resetTaskbar<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.resetTaskbar('top');     //将任务栏位置调整为顶部显示</li><li>winui.resetTaskbar('bottom');  //将任务栏位置调整为底部显示</li></ol></pre>
                <p style="color:#009688">taskbarMode取值一览</p>
                <table class="layui-table">
                    <colgroup>
                        <col width="100">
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
                            <td>'top'</td>
                            <td>任务栏顶部显示</td>
                        </tr>
                        <tr>
                            <td>'bottom'</td>
                            <td>任务栏底部显示</td>
                        </tr>
                        <tr>
                            <td>'left'</td>
                            <td>任务栏左侧显示（暂未实现）</td>
                        </tr>
                        <tr>
                            <td>'right'</td>
                            <td>任务栏右侧显示（暂未实现）</td>
                        </tr>
                    </tbody>
                </table>
                <p><span style="color:#FF5722">备注：</span>请务必使用最外层框架的winui对象调用此方法。如:top.winui.resetTaskbar();</p>
                <!--resetStartSize-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="resetStartSize">winui.resetStartSize(startSize)</a> - 设置开始菜单尺寸</legend>
                </fieldset>
                <p>使用该方法可设置开始菜单尺寸。一般不常用。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.resetStartSize"><h3 class="layui-code-h3">winui.resetStartSize<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.resetStartSize('xs');     //将开始菜单尺寸调整为迷你</li><li>winui.resetStartSize('sm');     //将开始菜单尺寸调整为中等</li></ol></pre>
                <p style="color:#009688">startSize取值一览</p>
                <table class="layui-table">
                    <colgroup>
                        <col width="100">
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
                            <td>'xs'</td>
                            <td>迷你（不显示磁贴）</td>
                        </tr>
                        <tr>
                            <td>'sm'</td>
                            <td>中等（显示一列磁贴）</td>
                        </tr>
                        <tr>
                            <td>'lg'</td>
                            <td>宽敞（显示两列磁贴）</td>
                        </tr>
                    </tbody>
                </table>
                <p><span style="color:#FF5722">备注：</span>请务必使用最外层框架的winui对象调用此方法。如:top.winui.resetStartSize();</p>
                <!--resetBg-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="resetBg">winui.resetBg(bgSrc)</a> - 设置桌面背景图</legend>
                </fieldset>
                <p>使用该方法设置桌面背景图。一般不常用。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.resetBg"><h3 class="layui-code-h3">winui.resetBg<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.resetBg('/bg/bg01.jpg');     //将桌面背景图调整为路径/bg/bg01.jpg的图片</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span>请务必使用最外层框架（桌面所在iframe）的winui对象调用此方法。如:top.winui.resetBg();</p>
                <!--resetLockBg-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="resetLockBg">winui.resetLockBg(bgSrc)</a> - 设置锁屏背景图</legend>
                </fieldset>
                <p>使用该方法设置锁屏背景图。一般不常用。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.resetLockBg"><h3 class="layui-code-h3">winui.resetLockBg<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>winui.resetLockBg('/bg/bg01.jpg');     //将锁屏背景图调整为路径/bg/bg01.jpg的图片</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span>请务必使用最外层框架（桌面所在iframe）的winui对象调用此方法。如:top.winui.resetLockBg();</p>
                <!--sysTime-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="sysTime">winui.sysTime(selector, formatStr)</a> - 显示系统时间</legend>
                </fieldset>
                <p>使用该方法可在指定元素标签内显示指定格式的当前系统时间。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.sysTime"><h3 class="layui-code-h3">winui.sysTime<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>//显示默认格式的当前时间</li><li>var obj = winui.sysTime('.winui-taskbar-time');</li><li>//当前时间2018年1月13日 21点57分的执行结果为</li><li>&lt;div class="winui-taskbar-time"&gt;2018-01-13 21:57:00&lt;/div&gt;</li><li> </li><li>//显示带HTML标签的当前时间</li><li>var obj = winui.sysTime('.winui-taskbar-time', '&lt;p&gt;!HH:!mm&lt;/p&gt;&lt;p&gt;!yyyy-!M-!d&lt;/p&gt;');</li><li>//当前时间2018年1月13日 21点57分的执行结果为</li><li>&lt;div class="winui-taskbar-time"&gt;</li><li>    &lt;p&gt;21:57&lt;/p&gt;</li><li>    &lt;p&gt;2018-1-13&lt;/p&gt;</li><li>&lt;/div&gt;</li></ol></pre>
                <p style="color:#009688">参数说明</p>
                <table class="layui-table">
                    <colgroup>
                        <col width="150">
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
                            <td>selector</td>
                            <td>String/DOM</td>
                            <td>jQuery选择器，指定显示时间的容器的选择器或DOM</td>
                        </tr>
                        <tr>
                            <td>formatStr（可选）</td>
                            <td>String</td>
                            <td>指定时间显示格式 <span style="color:#FF5722">需在替代符前加上 !</span> <br>如果不写该参数，则格式为yyyy-MM-dd HH:mm:ss。</td>
                        </tr>
                    </tbody>
                </table>
                <p><span style="color:#FF5722">备注：</span>该方法会返回一个计时器对象，停止计时器的时候需要该对象。</p>
                <!--stopSysTime-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="stopSysTime">winui.stopSysTime(obj)</a> - 停止显示系统时间</legend>
                </fieldset>
                <p>使用该方法可在清除由winui.sysTime()方法创建的计时器，并停止显示时间。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.stopSysTime"><h3 class="layui-code-h3">winui.stopSysTime<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>//在class带有winui-taskbar-time的元素内显示当前时间</li><li>var time = winui.sysTime('.winui-taskbar-time', '&lt;p&gt;!HH:!mm&lt;/p&gt;&lt;p&gt;!yyyy-!M-!d&lt;/p&gt;');</li><li> </li><li>//停止显示</li><li>winui.stopSysTime(time);</li></ol></pre>
                <!--fullScreen-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="fullScreen">winui.fullScreen(element)</a> - 进入全屏</legend>
                </fieldset>
                <p>使用该方法可使当前网页变为全屏。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.fullScreen"><h3 class="layui-code-h3">winui.fullScreen<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>layer.msg('Welcome To WinAdmin', {</li><li>    btn: ['点击进入全屏'],</li><li>    btnAlign: 'c',</li><li>    yes: function (index) {</li><li>        //点击确定后进入全屏</li><li>        winui.fullScreen(document.documentElement);</li><li>        layer.close(index);</li><li>    }</li><li>});</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span>该方法必须依赖用户手动触发，不能自动进入全屏。</p>
                <!--exitFullScreen-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="exitFullScreen">winui.exitFullScreen()</a> - 退出全屏</legend>
                </fieldset>
                <p>使用该方法可使当前网页退出全屏。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.exitFullScreen"><h3 class="layui-code-h3">winui.exitFullScreen<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>$('body').click(function(){</li><li>    //点击页面退出全屏</li><li>    winui.exitFullScreen();</li><li>});</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span>该方法必须依赖用户手动触发，不能自动进入全屏。</p>
                <!--lockScreen-->
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="lockScreen">winui.lockScreen(callback)</a> - 锁屏</legend>
                </fieldset>
                <p>使用该方法可使当前网页进入锁屏状态。callback为单击解锁图标的回调，携带当前文本框信息,该方法需要返回true或false，表示验证成功或失败。</p>
                <pre class="layui-code layui-box layui-code-view" lay-title="winui.lockScreen"><h3 class="layui-code-h3">winui.lockScreen<a href="http://www.layui.com/doc/modules/code.html" target="_blank">layui.code</a></h3><ol class="layui-code-ol"><li>//点击页面锁屏</li><li>$('body').click(function(){</li><li>    winui.lockScreen(function (password) {</li><li>            //模拟解锁验证</li><li>            if (password === 'winadmin') {</li><li>                return true;</li><li>            } else {</li><li>                winui.window.msg('密码错误', { shift: 6 });</li><li>                return false;</li><li>            }</li><li>        });</li><li>});</li></ol></pre>
                <p><span style="color:#FF5722">备注：</span>该锁屏使用的本地存储，清除浏览器数据后无效。可通过<em style="color:#808080">window.localStorage.getItem("lockscreen")=="true"</em>来获取当前是否处于锁屏状态，然后调用锁屏。</p>
                <fieldset class="layui-elem-field layui-field-title fieldtitle">
                    <legend><a name="end">结语</a></legend>
                </fieldset>
                <blockquote class="layui-elem-quote layui-quote-nm">上述很多方法依赖于winui的其他模块，所以要想使用完整的功能，也需要加载其他模块。<br>传送门：<a style="color:#01AAED;" href="/doc/window">window</a>、<a style="color:#01AAED;" href="/doc/desktop">desktop</a>、<a style="color:#01AAED;" href="/doc/start">start</a></blockquote>
                <blockquote class="layui-elem-quote">WinAdmin - Win10风格前端模板</blockquote>
            </div>