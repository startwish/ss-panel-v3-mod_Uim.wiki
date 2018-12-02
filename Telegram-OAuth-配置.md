<div class="markdown-body">
          <h1>
<a id="user-content-概述" class="anchor" href="#%E6%A6%82%E8%BF%B0" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>概述</h1>
<p><del>明明 Telegram 都给了官方登陆方式了，为什么还要用那么麻烦的扫码和数字呢？</del><br>
方便快捷，一次授权，后续直接跳转，：）
<img src="https://camo.githubusercontent.com/04767ff24f450f1abd4b40b7ea02b4e635fa939f/687474703a2f2f7777312e73696e61696d672e636e2f6c617267652f64303935333532396c7931667233797835776733366a32306e303068647135722e6a7067" alt="登陆效果" data-canonical-src="http://ww1.sinaimg.cn/large/d0953529ly1fr3yx5wg36j20n00hdq5r.jpg"></p>
<h1>
<a id="user-content-准备工作" class="anchor" href="#%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>准备工作</h1>
<p><img src="https://camo.githubusercontent.com/37be5a011a7872a08b5779de8b99d75db82e1a57/687474703a2f2f7777312e73696e61696d672e636e2f6c617267652f64303935333532396779316672337a3332686739666a3230686d30636e7136742e6a7067" alt="机器人操作截图" data-canonical-src="http://ww1.sinaimg.cn/large/d0953529gy1fr3z32hg9fj20hm0cnq6t.jpg"></p>
<p>超简单的有木有！</p>
<ul>
<li>给 <a href="https://t.me/botfather" rel="nofollow">@Botfather</a> 发一句 <code>/setdomain</code>
</li>
<li>选你要设置的机器人</li>
<li>回复你的网站<strong>域名</strong>
<ul>
<li>比如，你的登陆页面是<code>https://example.com/auth/login</code>，你只要发给他<code>example.com</code>就好了</li>
<li>如果是<code>https://xxx.example.com/auth</code>，那么是<code>xxx.example.com</code>
</li>
</ul>
</li>
<li>起飞！</li>
</ul>
<h1>
<a id="user-content-样式调整" class="anchor" href="#%E6%A0%B7%E5%BC%8F%E8%B0%83%E6%95%B4" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>样式调整</h1>
<p>什么？你怎么这么多事情……<br>
指南在<a href="https://core.telegram.org/widgets/login" rel="nofollow">这里</a>，什么显示头像，名字，字体大小什么的<br>
然后到 <code>login.tpl</code> 结尾自己改吧</p>
<h1>
<a id="user-content-最后的补充" class="anchor" href="#%E6%9C%80%E5%90%8E%E7%9A%84%E8%A1%A5%E5%85%85" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>最后的补充</h1>
<ul>
<li>这玩意用的是<code>async</code>载入的，不会阻塞页面其他内容加载
<ul>
<li>如果你发现你的脚本无法载入，请先检查浏览器控制台提示，排除网络问题后最容易出的问题是忘记关闭同源<code>same-origin</code>设定，这个在 Cloudflare 设置里面需要设置为关闭。如果你的网站配置里面有类似配置（部分防跨站规则有）也需要将其关闭</li>
</ul>
</li>
<li>别试图自己反代这个脚本或者什么重新适配，后面的故事远不止如此
<ul>
<li>也就是说如果<strong>访问者</strong>（不是网站主机）不能科学上网的的话，一键登陆是用不了滴</li>
</ul>
</li>
<li>如果登陆人的 Telegram 的名字太长，会……影响网页排版，这是正常现象。
<ul>
<li>但是，这只会恶心到TA自己吧：)<del>没事别搞那么长的名字嘛</del>
</li>
</ul>
</li>
</ul>