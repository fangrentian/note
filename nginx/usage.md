# 配置访问日志


## 使用proxy_pass

在 `http` 下定义访问日志的格式, 如示例中的 `custom`, 在相应的 `location` 下配置 `proxy_pass` 和 `access_log`;

## 使用 `map` 定义日期变量 `$logdate`，日志按日分割时可使用
```shell
map $time_iso8601 $logdate {
    '~^(?<ymd>\\d{4}-\\d{2}-\\d{2})' $ymd;
    default                       'date-not-found';
}
```

## 使用 `geo` 定义ip白名单
```shell
geo $remote_addr $geo {
    proxy 119.181.143.126;
    proxy 61.173.27.199;
    default 1; 
    127.0.0.1 0; 
    119.181.143.126 0; 
    61.173.27.199 0; 
    58.220.95.43 0; 
}
```
约定 `$geo` 为0时放行， 为1时拦截

## 过滤静态资源访问日志

### 使用 `map` 定义静态资源变量, 在定义日志输出时增加 `if` 语句
```shell
map $uri $not_static {
    default 1;
    ~^(.*\.(gif|jpg|jpeg|png|bmp|swf|html|js|css|woff|ttf|ico)$) 0;
}
```
```shell
access_log  logs/host.access-$logdate.log  custom  if=$not_static;
```

### 在 `location` 中关闭静态资源访问日志
```shell
location ~ .*\.(gif|jpg|jpeg|png|bmp|swf|html|js|css|woff|ttf|ico)$ {
    access_log off;
}
```

## 完整配置示例
```shell

#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;
    
    map $uri $not_static {
        default 1;
        ~^(.*\.(gif|jpg|jpeg|png|bmp|swf|html|js|css|woff|ttf|ico)$) 0;
    }
    
    map $time_iso8601 $logdate {
        '~^(?<ymd>\\d{4}-\\d{2}-\\d{2})' $ymd;
        default                       'date-not-found';
    }
    
    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    log_format  custom escape=json  '客户端地址: $remote_addr \n '
                                    '跳转来源: $http_referer \n '
                                    '用户终端代理: $http_user_agent \n '
                                    '请求cookie: $http_cookie \n '
                                    '请求方法,URI及协议: $request \n '
                                    '请求地址: $http_host \n '
                                    '请求时间: $time_local \n '
                                    '请求方法: $request_method \n '
                                    '请求路径: $uri \n '
                                    '请求参数: $query_string \n '
                                    '请求体: $request_body \n';

    # access_log  logs/access-$logdate.log  main;
    open_log_file_cache max=10;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    #gzip  on;
    geo $remote_addr $geo {
	    proxy 119.181.143.126;
        proxy 61.173.27.199;
        default 1; 
        127.0.0.1 0; 
        119.181.143.126 0; 
        61.173.27.199 0; 
        58.220.95.43 0; 
    }

    server {
        listen       10001;
        server_name  localhost;

        #charset koi8-r;

        access_log  logs/host.access-$logdate.log  custom  if=$not_static;
        
        #location ~ .*\.(gif|jpg|jpeg|png|bmp|swf|html|js|css|woff|ttf|ico)$ {
    	    #access_log off;
	    #}
        
        if ( $geo = 1 ) {
            return 403;
        }

        location / {
            root   html;
            index  index.html index.htm;

            proxy_pass   https://miao.baidu.com/abdr;
            #   指定允许跨域的方法，*代表所有
            add_header Access-Control-Allow-Methods *;

            #   预检命令的缓存，如果不缓存每次会发送两次请求
            add_header Access-Control-Max-Age 3600;
            #   带cookie请求需要加上这个字段，并设置为true
            add_header Access-Control-Allow-Credentials true;

            #   表示允许这个域跨域调用（客户端发送请求的域名和端口） 
            #   $http_origin动态获取请求客户端请求的域   不用*的原因是带cookie的请求不支持*号
            add_header Access-Control-Allow-Origin $http_origin;

            #   表示请求头的字段 动态获取
            add_header Access-Control-Allow-Headers $http_access_control_request_headers;

            #   OPTIONS预检命令，预检命令通过时才发送请求
            #   检查请求的类型是不是预检命令
            if ($request_method = OPTIONS){
                return 200;
            }
            access_log  logs/access.log  custom;
        }

        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        # proxy the PHP scripts to Apache listening on 127.0.0.1:80
        #
        #location ~ \.php$ {
        #    proxy_pass   http://127.0.0.1;
        #}

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        #
        #location ~ \.php$ {
        #    root           html;
        #    fastcgi_pass   127.0.0.1:9000;
        #    fastcgi_index  index.php;
        #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
        #    include        fastcgi_params;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #    deny  all;
        #}
    }


    # another virtual host using mix of IP-, name-, and port-based configuration
    #
    #server {
    #    listen       8000;
    #    listen       somename:8080;
    #    server_name  somename  alias  another.alias;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}


    # HTTPS server
    #
    #server {
    #    listen       443 ssl;
    #    server_name  localhost;

    #    ssl_certificate      cert.pem;
    #    ssl_certificate_key  cert.key;

    #    ssl_session_cache    shared:SSL:1m;
    #    ssl_session_timeout  5m;

    #    ssl_ciphers  HIGH:!aNULL:!MD5;
    #    ssl_prefer_server_ciphers  on;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}

}

```

# windows批量删除日志(配合定时任务)

```bat
rem 删除NGINX的日志,保留30天的日志
net stop nginx
forfiles /p "C:\nginx-1.20.2\logs" /s /m access-*.log /d -30 /c "cmd /c del @path"
forfiles /p "C:\nginx-1.20.2\logs" /s /m error.log  /c "cmd /c del @path"
net start nginx
```

先停止nginx服务(前提是配置了nginx服务,比如用nssm配置了nginx服务),不停止服务,error.log可能删不掉,
删除日志后,再启动nginx服务.

    /p: 指定日志路径
    /s: 递归查找文件
    /m: 类似正则匹配查找文件
    /d: 已最后修改时间过滤匹配的文件, -30表示,只查找30天以前的
    /c: 执行CMD命令, 已双引号包裹


# centos6.9停止nginx服务失败问题

```shell
service nginx stop
```
以上命令执行失败, 直接使用`killall`命令来结束nginx所有进程.

```shell
killall nginx
```

重启nginx服务:

```shell
service nginx start
```


# 静态资源防盗链及认证配置

1. 防盗链原理, 通过浏览器在站内请求资源时, 请求头中会携带Referer字段, 该字段记录了请求来源的域名. 而直接通过地址栏访问资源时, 该字段为空. 所以, 通过判断该字段, 来判断请求的来源是否合法.
2. 权限认证原理, 请求资源时在url后追加token参数, 通过`auth_request`指令指向校验接口并附带token参数, 校验接口返回状态码200,表示可以正常访问, 其它表示无权限.

```shell
 location /mes/data/file/ {
     # 只允许来自指定域名的请求
     valid_referers test.ittun.com;

    if ($invalid_referer) {
         # 记录日志
         access_log  logs/static/access-$logdate.log custom;
         # 返回 403 禁止访问
         return 403;
         # 或者返回替代图片
         # rewrite ^/.*$ /forbidden.jpg last;
    }


     #set $auth_token $arg_token;    #从请求查询参数中获取token参数,传递给校验接口

     #auth_request /auth/file;

     # 校验接口返回状态码200,表示可以正常访问, 其它表示无权限

     alias static/;
 }

location /auth/file {
	 internal; #限制 /auth/file 路径无法被外部访问
    
     proxy_pass http://localhost:8080/auth/file;  # 转发到后端进行Token验证
     

     proxy_set_header Host $host;
     proxy_set_header X-Real-IP $remote_addr;
     proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
     proxy_set_header X-Original-URI "$request_uri";

     proxy_pass_request_body off;
     proxy_set_header Content-Length "";
     proxy_set_header Authorization "$auth_token";  # 将Token作为Authorization头发送
 }

```

# 阿里云环境获取真实客户端IP,配置客户IP白名单
> nginx部署在阿里云ECS上, 客户端通过域名, 负载均衡最后到ECS上的nginx. 链路上可能还有其它环节, 不确定

## 配置获取真实IP

```shell
http {
    set_real_ip_from 172.16.0.0/12;
    set_real_ip_from 100.64.0.0/10;
    real_ip_header    X-Forwarded-For;
    real_ip_recursive on;
    
    log_format  custom escape=json  '客户端地址: $remote_addr \n '
                                    '客户端IP列表: $http_x_forwarded_for \n '
                                    '客户端实际IP: $http_x_real_ip \n ';
    ...
}
```

多次请求后的结果

```log
    ...
    客户端地址: 112.124.159.120 
    客户端IP列表: 218.1.208.210, 112.124.159.120 
    客户端实际IP: 218.1.208.210 
    ...
```
IP `112.124.159.120` 不知道是哪个环节的, IP`218.1.208.210` 是实际客户端IP, 两种处理方式:
1. 追加 `set_real_ip_from` 指令, 信任`112.124.159.120`.
```shell
http {
    set_real_ip_from 172.16.0.0/12;
    set_real_ip_from 100.64.0.0/10;
    set_real_ip_from 112.124.159.120;
    real_ip_header    X-Forwarded-For;
    real_ip_recursive on;
    
    log_format  custom escape=json  '客户端地址: $remote_addr \n '
                                    '客户端IP列表: $http_x_forwarded_for \n '
                                    '客户端实际IP: $http_x_real_ip \n ';
    ...
}
```
2. 既然`X-Real-IP`已经是客户端实际IP, 则直接使用`$http_x_real_ip`即可.
```shell
http {
    set_real_ip_from 172.16.0.0/12;     # 信任 SLB/内网代理
    set_real_ip_from 100.64.0.0/10;
    
    # 信任所有可能的上游代理 IP，包括 WAF 回源 IP 和 SLB
    # 这里同样需要把 WAF 的回源 IP 段加进来
    
    real_ip_header    X-Real-IP;         # 直接改用 X-Real-IP
    real_ip_recursive off;               # X-Real-IP 通常只包含一个 IP，无需递归
} 
```


```shell
http {
    # ============================================================
    # 1. 真实 IP 还原：使用 realip 模块替代手动 map
    # ============================================================
    # 信任 SLB / 内网代理回源段
    # 建议先精确到具体 IP，稳定后再收敛网段
    set_real_ip_from 172.16.0.57;
    # 如果 SLB 回源 IP 不固定，可放开到网段（范围越大越不安全）
    # set_real_ip_from 172.16.0.0/12;

    # 阿里云七层SLB（包括ALB/CLB）的回源和健康检查源IP段为 100.64.0.0/10
    set_real_ip_from 100.64.0.0/10;
    
    # 链路上其它可信的地址
    set_real_ip_from 112.124.159.120;

    real_ip_header    X-Forwarded-For;
    real_ip_recursive on;

    # ============================================================
    # 2. 定义公司ID来源（优先使用HTTP头，备选URL参数）
    # ============================================================
    map $http_x_cid $company_id {
        default $arg_company_id;
        # 只接受字母、数字、下划线、中划线，防止注入/拼接歧义
        ~^[A-Za-z0-9_-]+$ $http_x_cid;
    }

    # ============================================================
    # 3. 访问权限：公司 + 真实 IP 白名单
    # ============================================================
    # 注意：这里用 $remote_addr，它已经被 realip 模块替换成真实客户端 IP
    # 拼接时加分隔符 "|"，避免 company_a + 1 和 company_a1 歧义
    map "$company_id|$remote_addr" $valid_company_ip {
        default 0;

        # company_a 有效IP
        "company_a|192.168.1.10" 1;
        "company_a|192.168.1.11" 1;
        "company_a|10.0.0.10"    1;

        # company_b 有效IP
        "company_b|172.16.0.100"  1;
        "company_b|172.16.0.101"  1;
        "company_b|203.0.113.100" 1;

        # company_c 有效IP
        "company_c|10.10.10.50"   1;
        "company_c|10.10.10.51"   1;
        "company_c|198.51.100.50" 1;
    }

    # ============================================================
    # 4. 公共接口：根据需要增加正则加结尾锚定，避免误匹配 (不需要验证公司ID和IP的接口）
    # ============================================================
    map $uri $is_public_endpoint {
        default 0;
        ~*^/mes/api/login$                    1;
        ~*^/mes/api/captcha$                  1;
        ~*^/mes/api/wechat/getLoginInfo$      1;
        ~*^/mesuat/api/login$                 1;
        ~*^/mesuat/api/captcha$               1;
        ~*^/mesuat/api/wechat/getLoginInfo$   1;

        # 日志里看到的是 /mes-report/api/...，如果这也属于公共接口，请加上
        # ~*^/mes-report/api/login$           1;
        # ~*^/mes-report/api/captcha$         1;
        # ~*^/mes-report/api/wechat/getLoginInfo$ 1;
    }

    # ============================================================
    # 5. 日志格式：加上 XFF 和 realip_remote 便于排查
    # ============================================================
    log_format  custom escape=json  '客户端地址: $remote_addr \n '
                                '客户端IP列表: $http_x_forwarded_for \n '
                                '客户端实际IP: $http_x_real_ip \n '
                                '原始对端: $realip_remote_addr \n '
                                '跳转来源: $http_referer \n '
                                '用户终端代理: $http_user_agent \n '
                                '请求cookie: $http_cookie \n '
                                '请求方法,URI及协议: $request \n '
                                '请求地址: $http_host \n '
                                '请求时间: $time_local \n '
                                '请求方法: $request_method \n '
                                '请求路径: $uri \n '
                                '请求参数: $query_string \n '
                                '请求体: $request_body \n';

    access_log /var/log/nginx/access.log main;

    # ============================================================
    # 6. 业务 server（示例）
    # ============================================================
    server {
        listen 80;
        server_name demo.server.com;

        # 前端静态文件
        location / {
            root /path/to/frontend/dist;
            try_files $uri $uri/ /index.html;
        }

        # ============================================================
        # 为受保护的API设置访问控制
        # 匹配规则：/mes/api/* 或 /mes-report/api/* 开头的请求
        # 访问控制逻辑：
        #   1. 公共接口（如登录、验证码）直接放行
        #   2. 非公共接口校验IP白名单，非白名单IP返回403
        # ============================================================
        location ~ ^/(mes|mes-report)/api/ {

            # 公共接口直接放行，非公共接口校验白名单
            if ($is_public_endpoint = 0) {
                if ($valid_company_ip = 0) {
                    return 403 '{"error": "Forbidden: Company ID does not match IP address"}';
                }
            }

            # 反向代理：将请求转发到本地8080端口的后端服务
            # 末尾的/会重写URI，去掉location匹配的部分
            # proxy_pass http://127.0.0.1:8080/;
            # 测试代理到其它服务器
            proxy_pass https://happyares.us.ci/;
            
            # SSL 相关配置
            # 关键：开启 SNI，发送主机名给后端
            proxy_ssl_server_name on;
            # 显式指定 SNI 和证书校验名称
            proxy_ssl_name happyares.us.ci;
            
            # 传递原始请求的Host头，让后端知道用户访问的域名
            # proxy_set_header Host              $host;
            proxy_set_header Host                happyares.us.ci;
            # 传递客户端真实IP地址
            proxy_set_header X-Real-IP         $remote_addr;
            # 记录完整的代理链路IP（可能经过多层代理）
            proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
            # 传递原始协议（http或https），后端据此判断是否使用了HTTPS
            proxy_set_header X-Forwarded-Proto $scheme;

            # 将代理协议升级到HTTP/1.1（WebSocket需要）
            proxy_http_version 1.1;
            # 传递WebSocket升级请求头，允许HTTP连接升级为WebSocket连接
            proxy_set_header Upgrade    $http_upgrade;
            # 设置Connection头为upgrade，支持WebSocket协议
            proxy_set_header Connection "upgrade";
        }
    }
}
```
## 测试代理到其它服务器时,遇到问题

1. 502错误 `2026/09/16 09:11:59 [error] 14466#14466: *108 SSL_do_handshake() failed (SSL: error:14077410:SSL routines:SSL23_GET_SERVER_HELLO:sslv3 alert handshake failure) while SSL handshaking to upstream`
可能原因: 配置里缺少了几个与上游 HTTPS 建立连接的关键指令，这直接导致了 TLS 握手失败。你看到的 sslv3 alert handshake failure 正是因为 Nginx 在连接 happyares.us.ci 时，没有正确发送 SNI（服务器名称指示），对方服务器不知道应该返回哪个证书，于是直接拒绝了握手;

解决方法,增加SSL相关配置
```shell
# SSL 相关配置
# 关键：开启 SNI，发送主机名给后端
proxy_ssl_server_name on;
# 显式指定 SNI 和证书校验名称
proxy_ssl_name happyares.us.ci;
```

2. 增加SSL配置后, 502错误消失, 出现403错误
可能原因: 配置里写的是 proxy_set_header Host $host;。这里的 $host 是你自己的 Nginx 服务器域名，而不是后端 API 的域名（happyares.us.ci）。 很多后端服务（尤其是像 Cloudflare 代理的 API）会校验 Host 头，确保请求是发给自己的。当它看到 Host不是happyares.us.ci 时，会认为请求非法，直接返回 403。
解决方法,修改Host头
```shell
# proxy_set_header Host              $host;
proxy_set_header Host                happyares.us.ci;
```

3. 可以正常访问, 但是后端 API 的域名（happyares.us.ci）接口的请求头中没有nginx中设置的x-real-ip头
```js
headers = {
  host: "happyares.us.ci",
  "user-agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36 Edg/152.0.0.0",
  accept: "*/*",
  "accept-encoding": "gzip, br",
  "accept-language": "zh-CN,zh;q=0.9,en-US;q=0.8,en;q=0.7,en-GB;q=0.6",
  "cache-control": "no-cache",
  "cdn-loop": "cloudflare; loops=1",
  "cf-connecting-ip": "106.15.36.61",
  "cf-ipcountry": "CN",
  "cf-ray": "a3bc169328aa34f3-AMS",
  "cf-visitor": "{\"scheme\":\"https\"}",
  "cf-warp-tag-id": "2bb58a9f-39e1-4c6b-84de-cfcdfb58482e",
  connection: "keep-alive",
  cookie: "acw_tc=781bad4817895209035664783ecb81801805a17d52890173677bb67bcfcc4a",
  "eagleeye-rpcid": "0.1",
  "eagleeye-traceid": "76b20fb617895220399978922ef7b0",
  pragma: "no-cache",
  referer: "https://nginx所在服务器.com/mesuat/",
  remoteip: "118.178.15.182",
  "sec-ch-ua": "\"Chromium\";v=\"152\", \"Not?A_Brand\";v=\"24\", \"Microsoft Edge\";v=\"152\"",
  "sec-ch-ua-mobile": "?0",
  "sec-ch-ua-platform": "\"Windows\"",
  "sec-fetch-dest": "empty",
  "sec-fetch-mode": "cors",
  "sec-fetch-site": "same-origin",
  "web-server-type": "nginx",
  "wl-proxy-client-ip": "180.165.31.135",
  "x-client-ip": "180.165.31.135",
  "x-forwarded-cluster": "waf,",
  "x-forwarded-for": "180.165.31.135, 118.178.15.182, 180.165.31.135,106.15.36.61",
  "x-forwarded-proto": "https",
  "x-sinfo": "on",
  "x-true-ip": "180.165.31.135",
  "x5-uuid": "13ea65c12d6556db152a639055c2dc74",
}
```
原因:
这份请求头是 后端 API 服务器（源站）看到的最终请求头，不是 Nginx 发出去的那个版本。里面有几条线索很关键：

 - cdn-loop: cloudflare; loops=1：明确表示请求经过了 Cloudflare。

 - cf-connecting-ip、cf-ray、cf-visitor：这些都是 Cloudflare 添加的头部。

 - x-forwarded-for 的值："180.165.31.135, 118.178.15.182, 180.165.31.135,106.15.36.61" —— 这个链条非常长，说明请求经过了多层代理（你的 Nginx → Cloudflare → 后端源站），每一层都在往里追加 IP。

 - x-true-ip、wl-proxy-client-ip、x-client-ip：这些是后端服务器所在的架构（可能是阿里云 WAF 或类似网关）自己添加的，它们优先使用自己的 IP 判定逻辑，而不是你传的 X-Real-IP。


# CentOS 6.9系统下为nginx(v1.18.0)安装lua模块

CentOS 6 系列已于 2020年11月30日 停止维护（End of Life, EOL）. 不过 `GetPageSpeed` 仓库为 `CentOS/RHEL 6` 提供了 `nginx-module-stream-lua` 等包。

## 添加 GetPageSpeed 仓库
```shell
[root@iZuf6f4wc8wkqghsee93d0Z ~]# sudo yum install https://extras.getpagespeed.com/release-latest.rpm
Loaded plugins: fastestmirror
Setting up Install Process
release-latest.rpm                                                                                                                                           |  38 kB     00:00     
Examining /var/tmp/yum-root-NUNo_a/release-latest.rpm: 1:getpagespeed-extras-release-11-81.noarch
Marking /var/tmp/yum-root-NUNo_a/release-latest.rpm to be installed
Determining fastest mirrors
base                                                                                                                                                         | 3.7 kB     00:00     
extras                                                                                                                                                       | 3.4 kB     00:00     
nginx                                                                                                                                                        | 2.9 kB     00:00     
updates                                                                                                                                                      | 3.4 kB     00:00     
Resolving Dependencies
--> Running transaction check
---> Package getpagespeed-extras-release.noarch 1:11-81 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

====================================================================================================================================================================================
 Package                                                 Arch                               Version                               Repository                                   Size
====================================================================================================================================================================================
Installing:
 getpagespeed-extras-release                             noarch                             1:11-81                               /release-latest                              29 k

Transaction Summary
====================================================================================================================================================================================
Install       1 Package(s)

Total size: 29 k
Installed size: 29 k
Is this ok [y/N]: y
Downloading Packages:
Running rpm_check_debug
Running Transaction Test
Transaction Test Succeeded
Running Transaction
  Installing : 1:getpagespeed-extras-release-11-81.noarch                                                                                                                       1/1 
----------------------------------------------------------------------

The GetPageSpeed repository has been installed.



----------------------------------------------------------------------
  Verifying  : 1:getpagespeed-extras-release-11-81.noarch                                                                                                                       1/1 

Installed:
  getpagespeed-extras-release.noarch 1:11-81                                                                                                                                        

Complete!
```

## 确认匹配了 CentOS 6.9

```shell
[root@iZuf6f4wc8wkqghsee93d0Z ~]# yum repolist | grep getpagespeed
Loaded plugins: fastestmirror, getpagespeed
getpagespeed-extras        GetPageSpeed packages for Enterprise Linux 6 -   730
getpagespeed-extras-noarch GetPageSpeed packages for Enterprise Linux 6 -   397
```

## 查看所有可用的 lua 和 njs 相关模块
```shell
[root@iZuf6f4wc8wkqghsee93d0Z ~]# yum list available | grep -E "nginx-module.*(lua|njs)"
nginx-module-lua.x86_64             1.20.2.0.10.17.0.3.1-3.el6.gps
nginx-module-lua-debuginfo.x86_64   1.20.2.0.10.17.0.3.1-3.el6.gps
nginx-module-njs.x86_64             1.20.2+0.7.3-1.el6.gps   getpagespeed-extras
nginx-module-njs-debuginfo.x86_64   1.20.2+0.7.3-1.el6.gps   getpagespeed-extras
nginx-module-stream-lua.x86_64      1.18.0.0.0.8-0.3.1.el6.gps
nginx-module-stream-lua-debuginfo.x86_64
```

系统Nginx版本是 1.18.0，因此：

- nginx-module-stream-lua 是完美匹配的，因为它就是为 Nginx 1.18.0 构建的。
- nginx-module-lua 和 nginx-module-njs 不兼容，因为它们是为 Nginx 1.20.2 构建的，与系统 1.18.0 版本不匹配。强行安装可能会导致 Nginx 无法启动或运行异常。

## 安装匹配的 Lua 模块

```shell
[root@iZuf6f4wc8wkqghsee93d0Z ~]# sudo yum install nginx-module-stream-lua
Loaded plugins: fastestmirror, getpagespeed
Setting up Install Process
Loading mirror speeds from cached hostfile
Resolving Dependencies
--> Running transaction check
---> Package nginx-module-stream-lua.x86_64 0:1.18.0.0.0.8-0.3.1.el6.gps will be installed
--> Processing Dependency: nginx = 1.18.0-1.el6.ngx for package: nginx-module-stream-lua-1.18.0.0.0.8-0.3.1.el6.gps.x86_64
--> Processing Dependency: lua-resty-core for package: nginx-module-stream-lua-1.18.0.0.0.8-0.3.1.el6.gps.x86_64
--> Processing Dependency: libluajit2-5.1.so.2()(64bit) for package: nginx-module-stream-lua-1.18.0.0.0.8-0.3.1.el6.gps.x86_64
--> Running transaction check
---> Package lua-resty-core.noarch 0:0.1.22-3.el6 will be installed
--> Processing Dependency: lua-resty-lrucache >= 0.8 for package: lua-resty-core-0.1.22-3.el6.noarch
---> Package luajit2.x86_64 0:2.1-20220915.3.el6 will be installed
---> Package nginx-module-stream-lua.x86_64 0:1.18.0.0.0.8-0.3.1.el6.gps will be installed
--> Processing Dependency: nginx = 1.18.0-1.el6.ngx for package: nginx-module-stream-lua-1.18.0.0.0.8-0.3.1.el6.gps.x86_64
--> Running transaction check
---> Package lua-resty-lrucache.noarch 0:0.11-3.el6 will be installed
---> Package nginx-module-stream-lua.x86_64 0:1.18.0.0.0.8-0.3.1.el6.gps will be installed
--> Processing Dependency: nginx = 1.18.0-1.el6.ngx for package: nginx-module-stream-lua-1.18.0.0.0.8-0.3.1.el6.gps.x86_64
--> Finished Dependency Resolution
Error: Package: nginx-module-stream-lua-1.18.0.0.0.8-0.3.1.el6.gps.x86_64 (getpagespeed-extras)
           Requires: nginx = 1.18.0-1.el6.ngx
           Installed: nginx-1.18.0-2.el6.ngx.x86_64 (@nginx)
               nginx = 1.18.0-2.el6.ngx
           Available: nginx-1.8.0-1.el6.ngx.x86_64 (nginx)
               nginx = 1.8.0-1.el6.ngx
           Available: nginx-1.8.1-1.el6.ngx.x86_64 (nginx)
               nginx = 1.8.1-1.el6.ngx
           Available: nginx-1.10.0-1.el6.ngx.x86_64 (nginx)
               nginx = 1.10.0-1.el6.ngx
           Available: nginx-1.10.1-1.el6.ngx.x86_64 (nginx)
               nginx = 1.10.1-1.el6.ngx
           Available: nginx-1.10.2-1.el6.ngx.x86_64 (nginx)
               nginx = 1.10.2-1.el6.ngx
           Available: nginx-1.10.3-1.el6.ngx.x86_64 (nginx)
               nginx = 1.10.3-1.el6.ngx
           Available: nginx-1.12.0-1.el6.ngx.x86_64 (nginx)
               nginx = 1.12.0-1.el6.ngx
           Available: nginx-1.12.1-1.el6.ngx.x86_64 (nginx)
               nginx = 1.12.1-1.el6.ngx
           Available: nginx-1.12.2-1.el6.ngx.x86_64 (nginx)
               nginx = 1.12.2-1.el6.ngx
           Available: nginx-1.14.0-1.el6.ngx.x86_64 (nginx)
               nginx = 1.14.0-1.el6.ngx
           Available: nginx-1.14.1-1.el6.ngx.x86_64 (nginx)
               nginx = 1.14.1-1.el6.ngx
           Available: nginx-1.14.2-1.el6.ngx.x86_64 (nginx)
               nginx = 1.14.2-1.el6.ngx
           Available: nginx-1.16.0-1.el6.ngx.x86_64 (nginx)
               nginx = 1.16.0-1.el6.ngx
           Available: nginx-1.16.1-1.el6.ngx.x86_64 (nginx)
               nginx = 1.16.1-1.el6.ngx
           Available: nginx-1.18.0-1.el6.ngx.x86_64 (nginx)
               nginx = 1.18.0-1.el6.ngx
           Available: nginx-1.20.1-4.el6.ngx.x86_64 (getpagespeed-extras)
               nginx = 1.20.1-4.el6.ngx
           Available: nginx-1.20.1-20.el6.ngx.x86_64 (getpagespeed-extras)
               nginx = 1.20.1-20.el6.ngx
           Available: nginx-1.20.2-20.el6.ngx.x86_64 (getpagespeed-extras)
               nginx = 1.20.2-20.el6.ngx
           Available: nginx-1.20.2-21.el6.ngx.x86_64 (getpagespeed-extras)
               nginx = 1.20.2-21.el6.ngx
           Available: nginx-1.20.2-22.el6.ngx.x86_64 (getpagespeed-extras)
               nginx = 1.20.2-22.el6.ngx
 You could try using --skip-broken to work around the problem
 You could try running: rpm -Va --nofiles --nodigest
```

错误的核心是版本冲突：模块要求 nginx = 1.18.0-1.el6.ngx，而你已安装的是 nginx-1.18.0-2.el6.ngx。
两者主版本相同（都是 1.18.0），只是发布号不同（-1 vs -2）。RPM 的依赖检查要求精确匹配，所以拒绝了安装。

## 版本冲突解决方案

### 降级 Nginx 到 -1 版本 (未检验)
```shell
# 先备份 nginx 配置
sudo cp -r /etc/nginx /etc/nginx.bak

# 降级 nginx 到模块要求的版本
sudo yum downgrade nginx-1.18.0-1.el6.ngx

# 再安装模块
sudo yum install nginx-module-stream-lua
```

### 忽略依赖强制安装（不推荐，有风险, 未检验）
```shell
sudo yum install --skip-broken nginx-module-stream-lua
# 或
sudo rpm -ivh --nodeps nginx-module-stream-lua-*.rpm
```

## 卸载getpagespeed
```shell
[root@iZuf6f4wc8wkqghsee93d0Z ~]# sudo yum remove getpagespeed-extras-release
Loaded plugins: fastestmirror, getpagespeed
Setting up Remove Process
Resolving Dependencies
--> Running transaction check
---> Package getpagespeed-extras-release.noarch 1:11-81 will be erased
--> Finished Dependency Resolution

Dependencies Resolved

====================================================================================================================================================================================
 Package                                                 Arch                               Version                              Repository                                    Size
====================================================================================================================================================================================
Removing:
 getpagespeed-extras-release                             noarch                             1:11-81                              @/release-latest                              29 k

Transaction Summary
====================================================================================================================================================================================
Remove        1 Package(s)

Installed size: 29 k
Is this ok [y/N]: y
Downloading Packages:
Running rpm_check_debug
Running Transaction Test
Transaction Test Succeeded
Running Transaction
  Erasing    : 1:getpagespeed-extras-release-11-81.noarch                                                                                                                       1/1 

================================================================

Your opinion is important to us. Please provide your feedback
regarding our repository. If there's anything wrong, we will
fix it as soon as possible!

Feedback form URL: https://forms.gle/eTvQ8RD7fhcgW9Hm8

================================================================

  Verifying  : 1:getpagespeed-extras-release-11-81.noarch                                                                                                                       1/1 

Removed:
  getpagespeed-extras-release.noarch 1:11-81                                                                                                                                        

Complete!
```

## 检查yum依赖
```shell
[root@iZuf6f4wc8wkqghsee93d0Z ~]# yum list available | grep -E "nginx-module.*(lua|njs)"
nginx-module-njs.x86_64                    1.18.0+0.5.0-1.el6.ngx        nginx  
nginx-module-njs-debuginfo.x86_64          1.18.0+0.5.0-1.el6.ngx        nginx  
```
现在只显示了 njs 模块，而且来源是 nginx 仓库（官方 Nginx 源），版本是 1.18.0+0.5.0-1.el6.ngx。这说明：
- nginx-module-njs:	njs模块，来自官方 Nginx 源（不是 GetPageSpeed）
- 1.18.0+0.5.0:	为 Nginx 1.18.0 构建，njs 版本 0.5.0
- nginx: 仓库名，即官方 Nginx 源

这个 njs 模块与系统 Nginx 1.18.0 完全匹配，可以直接安装。

## 安装njs模块
```shell
[root@iZuf6f4wc8wkqghsee93d0Z ~]# sudo yum install nginx-module-njs
Loaded plugins: fastestmirror
Setting up Install Process
Loading mirror speeds from cached hostfile
Resolving Dependencies
--> Running transaction check
---> Package nginx-module-njs.x86_64 0:1.18.0+0.5.0-1.el6.ngx will be installed
--> Finished Dependency Resolution

Dependencies Resolved

====================================================================================================================================================================================
 Package                                        Arch                                 Version                                              Repository                           Size
====================================================================================================================================================================================
Installing:
 nginx-module-njs                               x86_64                               1.18.0+0.5.0-1.el6.ngx                               nginx                               1.2 M

Transaction Summary
====================================================================================================================================================================================
Install       1 Package(s)

Total download size: 1.2 M
Installed size: 3.6 M
Is this ok [y/N]: y
Downloading Packages:
nginx-module-njs-1.18.0+0.5.0-1.el6.ngx.x86_64.rpm                                                                                                           | 1.2 MB     01:08     
Running rpm_check_debug
Running Transaction Test
Transaction Test Succeeded
Running Transaction
  Installing : nginx-module-njs-1.18.0+0.5.0-1.el6.ngx.x86_64                                                                                                                   1/1 
----------------------------------------------------------------------

The njs dynamic modules for nginx have been installed.
To enable these modules, add the following to /etc/nginx/nginx.conf
and reload nginx:

    load_module modules/ngx_http_js_module.so;
    load_module modules/ngx_stream_js_module.so;

Please refer to the modules documentation for further details:
http://nginx.org/en/docs/njs/
http://nginx.org/en/docs/http/ngx_http_js_module.html
http://nginx.org/en/docs/stream/ngx_stream_js_module.html

----------------------------------------------------------------------
  Verifying  : nginx-module-njs-1.18.0+0.5.0-1.el6.ngx.x86_64                                                                                                                   1/1 

Installed:
  nginx-module-njs.x86_64 0:1.18.0+0.5.0-1.el6.ngx                                                                                                                                  

Complete!
```

## 配置njs模块
在 /etc/nginx/nginx.conf 主上下文添加下：

```shell
# 动态模块加载指令放在这里，位于 events 和 http 块之前
load_module modules/ngx_http_js_module.so;
# 如需 stream 模块
load_module modules/ngx_stream_js_module.so;
http {
    # 指定 njs 脚本的根目录, 这样在 js_import 时就可以使用相对路径
    js_path "/etc/nginx/njs/";
}
```

### 检验配置
```shell
[root@iZuf6f4wc8wkqghsee93d0Z ~]# nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### 重启nginx


结论: 先系统自带的, 不要一上来就喀喀喀安装`getpagespeed`或其它rpm包.
