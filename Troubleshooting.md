Some problems might occur when using GitList. Refer to this page for more info.

## Installation problems

If you're having problems during the installation of GitList, make sure your PHP is correctly configured. Certain PHP distributions can have very restrictive default PHAR settings. PHAR is used within GitList to load [Silex](http://silex.sensiolabs.org/), a microframework. Setting the following directives on your php.ini might solve your problem:

```
detect_unicode = Off
phar.readonly = Off
phar.require_hash = Off
```

If you have the Suhosin patch (Ubuntu has it by default) you will also have to set this:

```
suhosin.executor.include.whitelist = phar
```

### SELinux
On Fedora Core with SELinux enabled, you may find that you need to set some SELinux properties like so (replace "/data/www/html/gitlist" with the correct path to your GitList installation and "/home/git/repositories" with the correct path to your git repositories):

```
WWW_DIR=/data/www/html/gitlist
GIT_DIR=/home/git/repositories
sudo semanage fcontext -a -t httpd_sys_rw_content_t $WWW_DIR/cache
sudo restorecon -v $WWW_DIR/cache
sudo chcon -R --reference=$WWW_DIR/src/GitList/Git/Client.php $GIT_DIR
sudo restorecon -v /data/git/repositories
```

## Error: Compilation failed: missing )

Make sure you are using the latest libpcre version. GitList requires at least 8.x.