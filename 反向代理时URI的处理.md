当使用proxy_pass的时候，请求的URI传递给服务器是有一定的规则的。
## proxy_pass带有URI
比如下面的配置：

```
location /name/ {
    proxy_pass http://127.0.0.1/remote/;
}

location /name/{
    proxy_pass http://127.0.0.1/
}
```

后面的`/remote/`和`/`都是URI。在这种情况下，location中匹配的URI会被替换为proxy_pass中的URI，其他的则保持不变传递给服务器。
比如访问`http://xxx/name/test.php`，那么实际到达服务器的是：`http://xxx/remote/test.php`。

> 请求如果是`http://xxx/name`那么会返回一个301的永久跳转`http://xxx/name`。

## proxy_pass没有带URI

```
location /name/ {
   proxy_pass http://127.0.0.1;
}
```
这个时候，原请求的URI原封不动地传递给服务器。比如`http://xxx/name/`，则最后传递给服务器的是`http://127.0.0.1/name/`。

## location中使用了正则表达式

这种情况下，proxy_pass不该带有URI.

## location配置中含有重写

这个时候，重写之后的URI整个被传递给服务器。

## proxy_pass中含有变量

这个时候，则会替换原有请求的URI。

比如：
```
location /test/ {
	set $uritest "/abc/";
	proxy_pass http://127.0.0.1:91$uritest;
}
```

访问`http://xxx/test/output.php`的话，那么实际上发现服务器的会是：`http://127.0.0.1/abc/`，而不会是`http://127.0.0.1/abc/output.php`，因为这个是替换全部的URI，而不是跟第一条一样，是替换部分URI。


> nginx中关于proxy_pass的描述：https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass