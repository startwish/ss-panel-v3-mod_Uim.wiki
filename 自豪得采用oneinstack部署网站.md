<div class="markdown-body">
          <p>BT面板拙计的MySQL优化会导致部署在512M小机上的站点数据库时常崩溃，打算造个用OIS部署的轮子——比lnmp和bt都更节约时间！（此教程以centos 6.5为例，Ubuntu以及Debian系统流程类似，请自行探索）</p>
<p>oneinstack环境包官方网站：<a href="https://oneinstack.com/" rel="nofollow">https://oneinstack.com/</a>
访问这个网页 <a href="https://oneinstack.com/auto/" rel="nofollow">https://oneinstack.com/auto/</a> 来指定你需要的安装环境 （避免麻烦，这里给出一个此面板较为稳妥的部署方案)
以root登录服务器，执行</p>
<p><code>wget http://mirrors.linuxeye.com/oneinstack-full.tar.gz &amp;&amp; tar xzf oneinstack-full.tar.gz &amp;&amp; ./oneinstack/install.sh --nginx_option 1 --php_option 5 --phpcache_option 1 --php_extensions zendguardloader,ioncube,imagick,gmagick --phpmyadmin  --db_option 3 --dbinstallmethod 1 --dbrootpwd root --pureftpd </code></p>
<p>安装消耗时长根据机器配置而定，如果无法保证网络一直处于连通状态，请在screen下执行以上命令！
//screen基础用法：Step 1.yum install -y screen
Step 2.screen -S oneinstack
Step 3.ctrl+A+D<br>
Step 4.Go and have some tea,wait patiently</p>
<p>一般来说，1H1G机器需要15min至30min完成上述安装！以上是安装环境的所有步骤。</p>
<hr>
<p>开始部署网站</p>
<p>安装完毕之后，在 /root 目录下应存在一个 oneinstack 文件夹，转到该目录</p>
<p><code>cd root/oneinstack</code></p>
<p>安装完成后，继续执行</p>
<p><code>./vhost.sh</code>新建虚拟主机，选择传输协议为https并使用let's encrypt证书这里详细步骤就不再赘述了，跟lnmp部署流程中基本相同（记得选用默认的伪静态规则，经过测试用wordpress的伪静态规则可以让网站程序正常运行），如果同时安装了apache和nginx，需要配置apache的伪静态规则。</p>
<p>部署完毕以后，根目录中会多出一个data文件夹，所有的网站数据都在这个目录下。
现在开始拉取网站程序</p>
<p><code>git clone -b master https://github.com/NimaQu/ss-panel-v3-mod_Uim.git tmp &amp;&amp; mv tmp/.git . &amp;&amp; rm -rf tmp &amp;&amp; git reset --hard </code></p>
<p><code>chown -R root:root ./* &amp;&amp; chmod -R 755 ./* &amp;&amp; chown -R www:www storage</code></p>
<p>在当前目录下执行，并稍等片刻</p>
<pre><code>php composer.phar install

</code></pre>
<p>oneinstack默认的nginx安装目录可能会随版本更新而发生变化，因此建议通过 whereis 命令自行查找，找到安装目录下的vhost/www.你的域名.com.conf 文件，将 <code>root /data/wwwroot/你的域名;</code> 修改为 <code>root/data/wwwroot/你的域名/public;</code></p>
<p>之后，修改网站目录下 config 文件夹里面的内容来对接数据库
采用本教程部署的数据库用户名密码默认都为root ！！！！强烈建议在网站正常运行后进行更改！！！！！ // 通过<a href="http://IP/phpMyAdmin%E5%8F%AF%E4%BB%A5%E7%99%BB%E5%BD%95%E6%95%B0%E6%8D%AE%E5%BA%93%EF%BC%8C%E8%BF%9B%E8%A1%8C%E5%8F%AF%E8%A7%86%E5%8C%96%E7%9A%84%E6%95%B0%E6%8D%AE%E5%BA%93%E6%93%8D%E4%BD%9C%E3%80%82" rel="nofollow">http://IP/phpMyAdmin可以登录数据库，进行可视化的数据库操作。</a></p>
<p>之后步骤与lnmp部署流程基本相同</p>
<pre><code>php xcat createAdmin          //创建管理员
php xcat syncusers           //同步用户
php xcat initQQWry           //下载IP解析库
php xcat resetTraffic        //重置流量
php xcat initdownload        //下载ssr程式
</code></pre>
<p>以及不要忘记安装crontab，并添加定时任务规则,但是oneinstack需要设置php的环境路径，否则定时任务无法执行。
建立软链到环境变量   <code>ln -s /usr/local/php/bin/php /usr/bin/php</code><br>
oneinstack面板的自动备份会备份空文件，需要建立mysqldump的软链接 <code>ln -s /usr/local/mysql/bin/mysqldump /usr/bin/mysqldump</code></p>
<pre><code>30 22 * * * php /网站目录/xcat sendDiaryMail
0 0 * * * php -n /网站目录/xcat dailyjob
*/1 * * * * php /网站目录/xcat checkjob
*/1 * * * * php /网站目录/xcat syncnode
</code></pre>
