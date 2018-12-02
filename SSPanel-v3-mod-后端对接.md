<div class="markdown-body">
          <p>本教程转载自 <a href="https://vinga.tech/ssrmu/" rel="nofollow">VINGA 的博客</a>，已获作者授权</p>
<blockquote>
<p>市面上有很多一键部署sspanel v3 mod后端的脚本.但要么不太好使.要么有使用条件.而且安装时间也比较长.于是做了个docker.利用HyperApp即可一键解决</p>
</blockquote>
<h3>
<a id="user-content-更新记录" class="anchor" href="#%E6%9B%B4%E6%96%B0%E8%AE%B0%E5%BD%95" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>更新记录</h3>
<ul>
<li>2018.07.27:修复了一个由sed导致的严重bug.目前已经修复.新镜像已经上传.为大家带来不便非常抱歉.已知bug会引发如下问题:</li>
<li>
<ul>
<li>NODE_ID&gt;100时错乱</li>
<li>MYSQL_PORT=33066时错乱</li>
</ul>
</li>
<li>2018.07.23:修改了dockerfile中默认变量的值并且更新了新的镜像.新的默认变量在下表中已经提供.也可以在<a href="https://github.com/fanvinga/dockerfiles/blob/master/ssrmu/Dockerfile">我的 GitHub仓库</a> 中查看</li>
<li>2018.02.26: 移除了db分支 ,更新了镜像:增加了单端口限速补丁以及增强了镜像健壮性.</li>
<li>2018.02.18:完全重构镜像.合并了latest和db分支.现在完全使用原版赵大魔改ssr后端的环境变量.具体设置看文章.注意!!!需要根据新版的环境变量进行修改!!不予向后兼容!!</li>
<li>2017.12.29:重构镜像.对镜像进行了优化提升了性能.通过增加启动参数--restart=always来提升稳定性.请自行在options中增加.</li>
<li>2017.12.18:压缩了镜像.</li>
<li>2017.11.21:增加glzjinmod的链接方式</li>
</ul>
<h3>
<a id="user-content-环境变量" class="anchor" href="#%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>环境变量</h3>
<pre><code>NODE_ID=0                     
SPEEDTEST=6                   
CLOUDSAFE=0                   
AUTOEXEC=0                    
ANTISSATTACK=0                
MU_SUFFIX=zhaoj.in            
MU_REGEX=%5m%id.%suffix       
API_INTERFACE=modwebapi       
WEBAPI_URL=https://zhaoj.in   
WEBAPI_TOKEN=glzjin           
MYSQL_HOST=127.0.0.1          
MYSQL_PORT=3306               
MYSQL_USER=ss                 
MYSQL_PASS=ss                 
MYSQL_DB=shadowsocks          
REDIRECT=github.com           
FAST_OPEN=fals
</code></pre>
<h3>
<a id="user-content-普通配置" class="anchor" href="#%E6%99%AE%E9%80%9A%E9%85%8D%E7%BD%AE" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>普通配置:</h3>
<p>安装 docker</p>
<pre><code>docker version &gt; /dev/null || curl -fsSL get.docker.com | bash
service docker restart
</code></pre>
<p><strong>webapi</strong> 方式对接:</p>
<pre><code>docker run -d --name=ssrmu -e NODE_ID=节点ID -e API_INTERFACE=modwebapi -e WEBAPI_URL=需要对接的地址 -e WEBAPI_TOKEN=前端设置的token --network=host --log-opt max-size=50m --log-opt max-file=3 --restart=always fanvinga/docker-ssrmu
</code></pre>
<p><strong>数据库</strong>方式对接：</p>
<pre><code>docker run -d --name=ssrmu -e NODE_ID=节点ID -e API_INTERFACE=glzjinmod -e MYSQL_HOST=MYSQL地址 -e MYSQL_USER=mysql用户名 -e MYSQL_DB=数据库名 -e MYSQL_PASS=数据库密码 --network=host --log-opt max-size=50m --log-opt max-file=3 --restart=always fanvinga/docker-ssrmu
</code></pre>
<p>这样就对接完成了，如果对接不成功，可以查看 log 进行排错（见下方 docker 常见命令）</p>
<h3>
<a id="user-content-使用-hyperapp-进行配置仅-ios" class="anchor" href="#%E4%BD%BF%E7%94%A8-hyperapp-%E8%BF%9B%E8%A1%8C%E9%85%8D%E7%BD%AE%E4%BB%85-ios" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>使用 HyperApp 进行配置(仅 IOS)</h3>
<ol>
<li>转到商店页面.找到<code>Docker Image</code>然后选择服务器并且保存进入配置界面</li>
<li>请完全按照下图配置进行填写！</li>
</ol>
<table>
<thead>
<tr>
<th align="center">应用设置名称</th>
<th align="center">内容</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Image</td>
<td align="center">fanvinga/docker-ssrmu</td>
</tr>
<tr>
<td align="center">Options</td>
<td align="center">-e 环境变量名称=你需要的值 -e 环境变量名称=你需要的值 --network=host --restart=always</td>
</tr>
<tr>
<td align="center">Command</td>
<td align="center"></td>
</tr>
<tr>
<td align="center">Args</td>
<td align="center"></td>
</tr>
</tbody>
</table>
<ol>
<li>保存并且进行安装.</li>
<li>现在的ssrmu镜像完全复刻出<code>userapiconfig.py</code>和<code>user-config.json</code>文件里面的所有常见配置选项.只需要使用-e的映射方式.参考相关格式进行填写即可</li>
<li>注意最后两个变量REDIRECT和FAST_OPEN是<code>user-config.json</code>里面的.如果不知道应该改成什么值.保持默认就行</li>
<li>注意REDIRECT的可能形式为<code>*:80#127.0.0.1:2333</code>.直接填写 -e REDIRECT=<code>*:80#127.0.0.1:2333</code>即可</li>
</ol>
<h3>
<a id="user-content-docker-常用命令" class="anchor" href="#docker-%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>docker 常用命令</h3>
<pre><code>docker container ls
#查看所有正在运行的 docker 
docker logs -f dockername
#查看选定 docker 的 log
docker rm -f dockername
#删除指定 docker
docker system df
#查看容器使用的磁盘空间
docker system prune -a
#对 docker 进行全面垃圾回收
</code></pre>
