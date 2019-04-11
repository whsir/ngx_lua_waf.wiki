本文基于Centos7.x系统，关闭selinux，关闭防火墙（或自行设置规则）

想要使用ngx_lua_waf改版，首先要编译Nginx增加lua模块。

配置方法如下

1、安装所需依赖
yum install wget gcc gcc-c++ pcre pcre-devel openssl openssl-devel zlib zlib-devel

2、下载ngx_devel_kit
cd /usr/local/src
wget https://github.com/simplresty/ngx_devel_kit/archive/v0.3.1rc1.tar.gz
tar xf v0.3.1rc1.tar.gz

3、下载lua-nginx-module
wget https://github.com/openresty/lua-nginx-module/archive/v0.10.14.tar.gz
tar xf v0.10.14.tar.gz

4、安装luajit
wget https://github.com/openresty/luajit2/archive/v2.1-20190329.tar.gz
cd luajit2-2.1-20190329
make
make install

5、导入环境变量
export LUAJIT_LIB=/usr/local/lib
export LUAJIT_INC=/usr/local/include/luajit-2.1

6、编译nginx模块
在编译时增加--add-module=/usr/local/src/ngx_devel_kit-0.3.1rc1 --add-module=/usr/local/src/lua-nginx-module-0.10.14 --with-ld-opt=-Wl,-rpath,$LUAJIT_LIB

7、下载ngx_lua_waf改版
cd /usr/local/nginx/conf
wget https://github.com/whsir/ngx_lua_waf/archive/v1.0.3.tar.gz
tar xf v1.0.3.tar.gz
mv ngx_lua_waf-1.0.3/ waf

8、在nginx.conf的http字段内添加以下内容
lua_package_path "/usr/local/nginx/conf/waf/?.lua";
lua_shared_dict limit 10m;
init_by_lua_file  /usr/local/nginx/conf/waf/init.lua;
access_by_lua_file /usr/local/nginx/conf/waf/waf.lua;

9、最后重启Nginx即可

