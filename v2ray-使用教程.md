<div class="markdown-body">
          <p><strong>ss-panel-v3-mod_Uim开发团队仅为面板的用户提供 V2Ray 后端对接功能，V2Ray 节点后端与 ss-panel-v3-mod_Uim 面板无关。ss-panel-v3-mod_Uim 开发团队不对节点后端提供任何形式的保证：不保证后端程序能满足您的要求或您的服务不会中断。如果您因为 V2Ray 节点后端的使用而引发的一切纠纷，应自行准备相关材料，及时与 V2Ray 节点后端开发者联系，ss-panel-v3-mod_Uim 开发团队不承担任何相关责任。</strong></p>
<h1>
<a id="user-content-v2ray-backend-用法" class="anchor" href="#v2ray-backend-%E7%94%A8%E6%B3%95" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>V2ray Backend 用法</h1>
<h2>
<a id="user-content-站点设定" class="anchor" href="#%E7%AB%99%E7%82%B9%E8%AE%BE%E5%AE%9A" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>站点设定</h2>
<p>首先先在 后台创建节点</p>
<blockquote>
<p>节点的节点地址为 域名;端口;AlterId;网络层协议(默认 tcp);附加协议;额外参数</p>
</blockquote>
<p>事实上在默认情况下 端口为 443 AlterId 为 2. 其中, 在 网络层协议之后的内容可以省略</p>
<h2>
<a id="user-content-额外参数的格式" class="anchor" href="#%E9%A2%9D%E5%A4%96%E5%8F%82%E6%95%B0%E7%9A%84%E6%A0%BC%E5%BC%8F" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>额外参数的格式</h2>
<p>额外参数使用 <code>key=value|another=vale</code> 这种格式来书写</p>
<p>额外参数中的内容将会 merge 进入导入链接的 json 当中, 也有额外的参数, 通常使用于自动修改后端</p>
<table>
<thead>
<tr>
<th>Key</th>
<th>样例</th>
<th>效果</th>
</tr>
</thead>
<tbody>
<tr>
<td>dns</td>
<td>1.1.1.1,8.8.8.8</td>
<td>后端的 dns 被设置为 指定值</td>
</tr>
</tbody>
</table>
<h2>
<a id="user-content-使用-v2ray-的伪装方式以及设定方式" class="anchor" href="#%E4%BD%BF%E7%94%A8-v2ray-%E7%9A%84%E4%BC%AA%E8%A3%85%E6%96%B9%E5%BC%8F%E4%BB%A5%E5%8F%8A%E8%AE%BE%E5%AE%9A%E6%96%B9%E5%BC%8F" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>使用 v2ray 的伪装方式以及设定方式</h2>
<table>
<thead>
<tr>
<th>使用方式协议</th>
<th>网络层协议</th>
<th>附加协议</th>
<th>是否支持自动设定后端</th>
<th>设定方式</th>
</tr>
</thead>
<tbody>
<tr>
<td>TCP</td>
<td>tcp / 无</td>
<td>无</td>
<td>✅</td>
<td>N/A</td>
</tr>
<tr>
<td>KCP</td>
<td>kcp</td>
<td>无</td>
<td>✅</td>
<td>N/A</td>
</tr>
<tr>
<td>KCP</td>
<td>kcp</td>
<td>wechat-video 等</td>
<td>✅</td>
<td>N/A</td>
</tr>
<tr>
<td>TLS</td>
<td>tls</td>
<td>无</td>
<td>❌</td>
<td>将自己的证书部署至服务器之后自行修改 config.json</td>
</tr>
<tr>
<td>Websocket</td>
<td>ws</td>
<td>无</td>
<td>✅</td>
<td>N/A, 可以在 extraArgs 增加 PATH 设定</td>
</tr>
<tr>
<td>TLS + Websocket</td>
<td>tls</td>
<td>ws</td>
<td>❌</td>
<td>参考 tls 和 websocket 的配置方法进行配置</td>
</tr>
</tbody>
</table>
<blockquote>
<p>单端口多用户请选择 只启用普通端口</p>
</blockquote>
<p>并将节点类型选为 <code>V2Ray</code></p>
<blockquote>
<p>使用 <a href="https://whmcs.indexyz.me/aff.php?aff=1" rel="nofollow">WHMCS</a> 购买后端</p>
</blockquote>
<p>当你获取了后端之后</p>
<h2>
<a id="user-content-部署" class="anchor" href="#%E9%83%A8%E7%BD%B2" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>部署</h2>
<p>登陆要部署的服务器 假设这边后端名称为 <code>bin</code></p>
<p>并执行以下命令就可以启动服务器</p>
<div class="highlight highlight-source-shell"><pre>chmod +x bin
nano agent.yaml
./bin</pre></div>
<h2>
<a id="user-content-agent-设定" class="anchor" href="#agent-%E8%AE%BE%E5%AE%9A" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Agent 设定</h2>
<p>编辑 <code>agent.yaml</code> (如果没有就新建一个)
其中的内容为</p>
<div class="highlight highlight-source-yaml"><pre><span class="pl-ent">mod</span>:
  <span class="pl-ent">nodeId</span>: <span class="pl-s">节点ID</span>
  <span class="pl-ent">key</span>: <span class="pl-s">通信密钥   </span><span class="pl-c"><span class="pl-c">#</span> 仅在 web API 接入时启用</span>

<span class="pl-ent">database</span>: <span class="pl-c"><span class="pl-c">#</span> 仅在数据库接入时启用</span>
  <span class="pl-ent">user</span>: <span class="pl-s">数据库用户名</span>
  <span class="pl-ent">pass</span>: <span class="pl-s">数据库密码</span></pre></div>
<p>V2Ray 可用的选项为</p>
<div class="highlight highlight-source-yaml"><pre><span class="pl-ent">v2ray</span>:
  <span class="pl-ent">alterId</span>: <span class="pl-s">用户的 alterId</span>
  <span class="pl-ent">tag</span>: <span class="pl-s">传入协议的 Tag (默认为 proxy)</span></pre></div>
<h2>
<a id="user-content-使用-docker-运行" class="anchor" href="#%E4%BD%BF%E7%94%A8-docker-%E8%BF%90%E8%A1%8C" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>使用 Docker 运行</h2>
<p>您可以使用以下 Dockerfile 来构建您的 Docker Image</p>
<div class="highlight highlight-source-dockerfile"><pre><span class="pl-k">FROM</span> bitnami/minideb
<span class="pl-k">LABEL</span> maintainer=<span class="pl-s">"Indexyz &lt;docker@indexyz.me&gt;"</span>

<span class="pl-k">COPY</span> agent /
<span class="pl-k">RUN</span> chmod +x /agent

<span class="pl-k">ENTRYPOINT</span> [<span class="pl-s">"/agent"</span>]</pre></div>
<p>将获取到的后端命名为 <code>agent</code> 放在这个文件夹, 使用 <code>docker build -t v2ray-agent .</code> 来构建您的 Image
然后使用 <code>docker run -p 443:443 -d --name v2ray v2ray-agent</code> 来运行</p>
<blockquote>
<p>为数据库方式作了专门的配置项支持, 如果有一个为 mod.nodeId 的配置项, 会自动从 MOD_NODEID 这个环境变量读取值</p>
</blockquote>
