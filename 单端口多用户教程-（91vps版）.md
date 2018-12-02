<div class="markdown-body">
          <h1>
<a id="user-content-魔改单端口多用户教程ss-panel魔改单端口多用户ssr" class="anchor" href="#%E9%AD%94%E6%94%B9%E5%8D%95%E7%AB%AF%E5%8F%A3%E5%A4%9A%E7%94%A8%E6%88%B7%E6%95%99%E7%A8%8Bss-panel%E9%AD%94%E6%94%B9%E5%8D%95%E7%AB%AF%E5%8F%A3%E5%A4%9A%E7%94%A8%E6%88%B7ssr" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a><a href="https://91vps.bid/2017/09/08/single_port_ss-panel_ssr/" rel="nofollow">魔改单端口多用户教程|ss-panel魔改|单端口多用户|ssr</a>
</h1>
<p>网上一直没有魔改单端口多用户的教程，作者迫于压力删库之后，甚至连issue都没了。</p>
<p>整体来说还算是比较简单，就是很多地方比较繁琐。</p>
<h1>
<a id="user-content-效果图" class="anchor" href="#%E6%95%88%E6%9E%9C%E5%9B%BE" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>效果图</h1>
<ul>
<li>
<p>节点列表</p>
<p>​</p>
<p>​</p>
<p>​</p>
</li>
<li>
<p>客户端链接使用
<img src="https://camo.githubusercontent.com/644e5f431c84dca66f4e1e331ce88e22f020f215/68747470733a2f2f6f6f6f2e306f302e6f6f6f2f323031372f30392f30392f353962336335653136613331302e6a7067" alt="未标题-1.jpg" data-canonical-src="https://ooo.0o0.ooo/2017/09/09/59b3c5e16a310.jpg"></p>
</li>
</ul>
<h1>
<a id="user-content-注册用户" class="anchor" href="#%E6%B3%A8%E5%86%8C%E7%94%A8%E6%88%B7" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>注册用户</h1>
<ul>
<li>注册一个新用户
在资料编辑页面修改
<strong>加密方式</strong>为:<code>aes-256-cfb</code>
<strong>协议方式</strong>为:<code>auth_aes128_sha1</code>
</li>
</ul>
<p>ps：
理论上讲 协议(protocol)可以配置为 <code>auth_aes128_md5</code> 或 <code>auth_aes128_sha1</code>，但是经过我测试，只有我推荐的这个可以用。</p>
<ul>
<li>
<p>端口号修改</p>
<p>​</p>
<p>如果你想让</p>
<p>单端口多用户</p>
<p>端口为 某个特定的值比如</p>
<pre><code>443
</code></pre>
<p>，那么这个时候可以顺便修改一下这个用户的端口号。</p>
<p>​</p>
</li>
<li>
<p>编辑该用户</p>
</li>
</ul>
<p>使用管理员账户，在用户管理页面，设置该用户为 <code>协议式单端口多用户承载端口</code></p>
<p><img src="https://camo.githubusercontent.com/88da57e89229d7214c8113a41b2056c1a04480ba/68747470733a2f2f692e6c6f6c692e6e65742f323031372f30392f30392f353962336165626465343732392e706e67" alt="2.png" data-canonical-src="https://i.loli.net/2017/09/09/59b3aebde4729.png"></p>
<h1>
<a id="user-content-新建节点" class="anchor" href="#%E6%96%B0%E5%BB%BA%E8%8A%82%E7%82%B9" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>新建节点</h1>
<p>这一块目前网络上没有教程，我也是问了很多人才知道怎么填的。</p>
<p>节点地址： 端口号（注意是端口号） ，要写刚才你新建那个用户的 端口号（比如443）。
节点ip： 空着，别管他。
节点类型： Shadowsocks 单端口多用户</p>
<p>别的随意填</p>
<p>这个时候，点开节点标题之后，会多一个 <strong>单端口多用户 Shadowsocks - 443 端口</strong>，点开就可以用了。
<img src="https://camo.githubusercontent.com/652ce3e5e2be41ec7a02f4ca5944c47c39cc6a03/68747470733a2f2f692e6c6f6c692e6e65742f323031372f30392f30392f353962336231623635393830352e706e67" alt="5.png" data-canonical-src="https://i.loli.net/2017/09/09/59b3b1b659805.png"></p>
<ul>
<li>流量统计
使用单端口多用户和流量统计等功能不冲突</li>
</ul>
<p><img src="https://camo.githubusercontent.com/f5b02fa6123975c93f31dce6892753e4b2453446/68747470733a2f2f692e6c6f6c692e6e65742f323031372f30392f30392f353962336231366664643536302e706e67" alt="1.png" data-canonical-src="https://i.loli.net/2017/09/09/59b3b16fdd560.png"></p>
<h1>
<a id="user-content-高级端口转发" class="anchor" href="#%E9%AB%98%E7%BA%A7%E7%AB%AF%E5%8F%A3%E8%BD%AC%E5%8F%91" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>高级端口转发</h1>
<p>如果设置多个多用户端口，想设置不同端口不同的转发规则以最大化伪装为其它服务，例如开了80端口和443端口作为多用户端口（以additional_ports方式作为示例）：</p>
<pre><code>"additional_ports" : {
    "80": {
        "passwd": "pubpassword",
        "method": "aes-128-ctr",
        "protocol": "auth_aes128_md5",
        "protocol_param": "#",
        "obfs": "tls1.2_ticket_auth_compatible",
        "obfs_param": ""
    },
    "443": {
        "passwd": "pubpassword",
        "method": "aes-128-ctr",
        "protocol": "auth_aes128_md5",
        "protocol_param": "#",
        "obfs": "tls1.2_ticket_auth_compatible",
        "obfs_param": ""
    }
},
</code></pre>
<p>同时本地的nginx/apache开启端口1080和1443，那么在user-config.json里修改如下参数：</p>
<pre><code>"redirect" : ["*:80#127.0.0.1:1080", "*:443#127.0.0.1:1443"],
</code></pre>
<p>配置好后，直接访问80或443端口，将是个正常的网站，用SSR去连接则为代理服务。
其它：nginx的rewrite规则默认会使用监听的端口，这时会导致rewrite有问题，需要指定一下端口号</p>
<h1>
<a id="user-content-其余问题" class="anchor" href="#%E5%85%B6%E4%BD%99%E9%97%AE%E9%A2%98" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>其余问题</h1>
<ul>
<li>数据不同步问题
有种说法，说<strong>多用户混淆参数后缀</strong>，前后端必须一样，否则数据推送会出现问题。</li>
</ul>
<p>根据后端默认配置，这里推荐一个前端配置。</p>
<pre><code>#多用户混淆参数后缀
$System_Config['mu_suffix']='zhaoj.in';

#多用户混淆参数表达式，%5m代表取用户特征 md5 的前五位，%id 代表用户id,%suffix 代表上面这个后缀。
$System_Config['mu_regex']='%5m%id.%suffix';
</code></pre>
<ul>
<li>
<p>那个用户生成就是为了当单端口多用户用的，所以不要乱修改他的混淆加密什么的。</p>
<p>​</p>
</li>
<li>
<p>全站只留下单端口多用户
可以取消掉多端口的，看起来这样应该是最安全的，整个节点看起来只有<code>443</code>和<code>80</code>端口有数据，如果能在<code>80/443</code>端口里边塞一些页面什么的，就更完美了。</p>
</li>
</ul>
<p>文章有参考：
<a href="https://breakwa11.blogspot.com/2017/01/shadowsocksr-mu.html" rel="nofollow">breakwa11</a></p>

