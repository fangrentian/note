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
            proxy_pass http://127.0.0.1:8080/;
            
            # 传递原始请求的Host头，让后端知道用户访问的域名
            proxy_set_header Host              $host;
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
