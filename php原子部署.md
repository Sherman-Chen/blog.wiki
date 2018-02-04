# 前言

# 内容

## realpath的问题
使用ln实现原子部署会有一个问题，就是php本身会对路径进行缓存，就是说将相对路径到绝对路径的解析进行缓存。
当realpath的缓存还没有失效时(`/current/`->`/old/`)，请求`/current/index.php`发给php-fpm的时候，`/current/index.php`会解析到`/old/index.php`。
这种情况在数据库或者其他外部资源也跟随新版本改变的时候，才会错误的问题，否则一般只是会出现部署延迟生效的问题。

> 这种延迟生效发生的频率与php进程的数量成正比。

### 解决方法
在nginx中，使用$realpath_root代替$document_root即可。这样nginx发送给php的不再是`/current/index.php`而是`/new/index.php`了。
并且这种并不会影响到php的realpath，因为require/include中通常都是使用相对路径，这种相对路径就能使用realpath缓存了。

> realpath对于大量加载文件的框架性能提高比较多，因为这类框架通常包含了很多require/include。