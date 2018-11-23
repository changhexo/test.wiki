### 科学上网：
* [链接汇总](https://github.com/Alvin9999/new-pac/wiki)	
* [SSR安卓下载](https://github.com/shadowsocksrr/shadowsocksr-android/releases)	
* [SSR-WIN下载](https://github.com/shadowsocksrr/shadowsocksr-csharp/releases)		
* [SSR-Server下载](https://github.com/shadowsocksrr/shadowsocksr)
### 其它网址：	
* [JumpServer](http://docs.jumpserver.org/zh/docs/step_by_step.html)	
* [被墙查询](https://www.checkgfw.com/)	
* [证书检测](https://www.chinassl.net/ssltools/ssl-checker.html)	
* [WHOIS查询](https://whois.icann.org/zh)	
* [域名备案查询](http://www.miitbeian.gov.cn/publish/query/indexFirst.action)	
* [Apple ID真实地址获取](https://www.fakeaddressgenerator.com/)(用于注册美国Apple ID----下载国内被下架的APP)
* [Windows系统镜像下载](http://msdn.itellyou.cn/)(原版)
* [VMware产品下载](https://my.vmware.com/zh/web/vmware/downloads)
* [免费域名申请](http://www.dot.tk/zh/index.html)
* [CentOS下载](https://www.centos.org/download/)
* [MySql社区版下载](https://dev.mysql.com/downloads/)(需要登陆)
* [Java下载(All)](https://www.java.com/en/download/manual.jsp)
* [Redis命令参考](http://doc.redisfans.com/)


### 安装 pip :
    curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
    python get-pip.py

### 其它域名解析平台：
    https://www.cloudflare.com/  免费域名解析（免费CDN, SSL(有效期10年), API支持）
        NS: 根据账户生成不同的NS

    https://www.dns.com/
        免费账户NS： 
            ns1.dns.com
            ns2.dns.com
        付费账户NS： 
            v1.dns.com 
            v2.dns.com

    https://www.dnspod.cn/
        NS: 
            f1g1ns1.dnspod.net 
            f1g1ns2.dnspod.net

    https://www.dnsdun.com
       NS:
            ns1.dnsdun.com 
            ns1.dnsdun.net

### yum 安装 php5.6及以上版本：
	# CentOS7
	yum install epel-release
	rpm -ivh http://rpms.famillecollet.com/enterprise/remi-release-7.rpm
	yum list --enablerepo=remi --enablerepo=remi-php56 | grep php

	# CentOS6
	yum install epel-release
	rpm -ivh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm
	yum list --enablerepo=remi --enablerepo=remi-php56 | grep php

### yum 安装mysql5.7及以上版本
	# CentOS 7
	rpm -ivh https://dev.mysql.com/get/mysql80-community-release-el7-1.noarch.rpm

	# CentOS 6
	rpm -ivh https://dev.mysql.com/get/mysql80-community-release-el6-1.noarch.rpm

	# 默认安装mysql8.0可以去修改yum配置文件
	yum list --enablerepo=mysql57-community | grep mysql57

### VIM括号自动补全：
    # 插入模式下：括号自动补全，Ctrl+l 插入新行
    # 在/etc/vimrc文件末尾添加如下：
    inoremap ' ''<ESC>i
    inoremap " ""<ESC>i
    inoremap ( ()<ESC>i
    inoremap [ []<ESC>i
    inoremap { {<CR>}<ESC>O
    inoremap <C-l> <Esc>o
