# Домашнее задание 7: Размещаем свой RPM в своем репозитории

## Задания
1) Создать свой RPM пакет (можно взять свое приложение, либо собрать, например,
Apache с определенными опциями).
2) Создать свой репозиторий и разместить там ранее собранный RPM.

Реализовать это все либо в Vagrant, либо развернуть у себя через Nginx и дать ссылку на репозиторий.


## Структура
- README.md — описание решения
- http://45.144.51.12/repo/ - мой репозиторий с размещенным RPM

## Выполнение

### Создать свой RPM пакет:
```
[root@otus-homework ~]# yum install -y wget rpmdevtools rpm-build createrepo \
 yum-utils cmake gcc git nano

[root@otus-homework ~]# mkdir rpm && cd rpm

[root@otus-homework rpm]# yumdownloader --source nginx

[root@otus-homework rpm]# ls -la
total 1096
drwxr-xr-x. 2 root root      52 Apr 27 07:56 .
dr-xr-x---. 4 root root     114 Apr 27 07:55 ..
-rw-r--r--. 1 root root 1119116 Apr 27 07:56 nginx-1.20.1-24.el9_7.2.alma.1.src.rpm

[root@otus-homework rpm]# rpm -Uvh nginx*.src.rpm
Updating / installing...
   1:nginx-2:1.20.1-24.el9_7.2.alma.1 warning: user mockbuild does not exist - using root
warning: group mock does not exist - using root
warning: user mockbuild does not exist - using root
...
warning: group mock does not exist - using root
warning: user mockbuild does not exist - using root
warning: group mock does not exist - using root
################################# [100%]

[root@otus-homework rpm]# yum-builddep nginx

[root@otus-homework rpm]# cd /root

[root@otus-homework ~]# git clone --recurse-submodules -j8 \
https://github.com/google/ngx_brotli

Cloning into 'ngx_brotli'...
remote: Enumerating objects: 237, done.
remote: Counting objects: 100% (72/72), done.
remote: Compressing objects: 100% (22/22), done.
remote: Total 237 (delta 55), reused 50 (delta 50), pack-reused 165 (from 1)
Receiving objects: 100% (237/237), 78.03 KiB | 1.42 MiB/s, done.
Resolving deltas: 100% (116/116), done.
Submodule 'deps/brotli' (https://github.com/google/brotli.git) registered for path 'deps/brotli'
Cloning into '/root/ngx_brotli/deps/brotli'...
remote: Enumerating objects: 9324, done.        
remote: Counting objects: 100% (111/111), done.        
remote: Compressing objects: 100% (55/55), done.        
remote: Total 9324 (delta 80), reused 56 (delta 56), pack-reused 9213 (from 2)        
Receiving objects: 100% (9324/9324), 41.75 MiB | 25.37 MiB/s, done.
Resolving deltas: 100% (6067/6067), done.
Submodule path 'deps/brotli': checked out 'ed738e842d2fbdf2d6459e39267a633c4a9b2f5d'

[root@otus-homework ~]# ls -la
total 20
dr-xr-x---.  6 root root 148 Apr 27 09:05 .
dr-xr-xr-x. 18 root root 235 Jun  2  2023 ..
-rw-r--r--.  1 root root  18 Feb 11  2022 .bash_logout
-rw-r--r--.  1 root root 141 Feb 11  2022 .bash_profile
-rw-r--r--.  1 root root 429 Feb 11  2022 .bashrc
-rw-r--r--.  1 root root 100 Feb 11  2022 .cshrc
drwx------.  2 root root  29 Apr 27 08:58 .ssh
-rw-r--r--.  1 root root 129 Feb 11  2022 .tcshrc
drwxr-xr-x.  7 root root 179 Apr 27 09:05 ngx_brotli
drwxr-xr-x.  2 root root  52 Apr 27 09:04 rpm
drwxr-xr-x.  4 root root  34 Apr 27 09:04 rpmbuild

[root@otus-homework ~]# cd ngx_brotli/deps/brotli

[root@otus-homework brotli]# mkdir out && cd out

[root@otus-homework out]# cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF -DCMAKE_C_FLAGS="-Ofast -m64 -march=native -mtune=native -flto -funroll-loops -ffunction-sections -fdata-sections -Wl,--gc-sections" -DCMAKE_CXX_FLAGS="-Ofast -m64 -march=native -mtune=native -flto -funroll-loops -ffunction-sections -fdata-sections -Wl,--gc-sections" -DCMAKE_INSTALL_PREFIX=./installed ..
-- The C compiler identification is GNU 11.5.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Build type is 'Release'
-- Performing Test BROTLI_EMSCRIPTEN
-- Performing Test BROTLI_EMSCRIPTEN - Failed
-- Compiler is not EMSCRIPTEN
-- Looking for log2
-- Looking for log2 - not found
-- Looking for log2
-- Looking for log2 - found
-- Configuring done (1.0s)
-- Generating done (0.0s)
CMake Warning:
  Manually-specified variables were not used by the project:

    CMAKE_CXX_FLAGS


-- Build files have been written to: /root/ngx_brotli/deps/brotli/out


[root@otus-homework out]# cmake --build . --config Release -j 2 --target brotlienc
[  6%] Building C object CMakeFiles/brotlicommon.dir/c/common/constants.c.o
[  6%] Building C object CMakeFiles/brotlicommon.dir/c/common/context.c.o
[ 13%] Building C object CMakeFiles/brotlicommon.dir/c/common/dictionary.c.o
[ 13%] Building C object CMakeFiles/brotlicommon.dir/c/common/platform.c.o
[ 17%] Building C object CMakeFiles/brotlicommon.dir/c/common/shared_dictionary.c.o
[ 20%] Building C object CMakeFiles/brotlicommon.dir/c/common/transform.c.o
[ 24%] Linking C static library libbrotlicommon.a
[ 24%] Built target brotlicommon
[ 31%] Building C object CMakeFiles/brotlienc.dir/c/enc/backward_references_hq.c.o
[ 31%] Building C object CMakeFiles/brotlienc.dir/c/enc/backward_references.c.o
[ 34%] Building C object CMakeFiles/brotlienc.dir/c/enc/bit_cost.c.o
[ 37%] Building C object CMakeFiles/brotlienc.dir/c/enc/block_splitter.c.o
[ 41%] Building C object CMakeFiles/brotlienc.dir/c/enc/brotli_bit_stream.c.o
[ 44%] Building C object CMakeFiles/brotlienc.dir/c/enc/cluster.c.o
[ 48%] Building C object CMakeFiles/brotlienc.dir/c/enc/command.c.o
[ 51%] Building C object CMakeFiles/brotlienc.dir/c/enc/compound_dictionary.c.o
[ 55%] Building C object CMakeFiles/brotlienc.dir/c/enc/compress_fragment.c.o
[ 58%] Building C object CMakeFiles/brotlienc.dir/c/enc/compress_fragment_two_pass.c.o
[ 62%] Building C object CMakeFiles/brotlienc.dir/c/enc/dictionary_hash.c.o
[ 65%] Building C object CMakeFiles/brotlienc.dir/c/enc/encode.c.o
[ 68%] Building C object CMakeFiles/brotlienc.dir/c/enc/encoder_dict.c.o
[ 72%] Building C object CMakeFiles/brotlienc.dir/c/enc/entropy_encode.c.o
[ 75%] Building C object CMakeFiles/brotlienc.dir/c/enc/fast_log.c.o
[ 79%] Building C object CMakeFiles/brotlienc.dir/c/enc/histogram.c.o
[ 82%] Building C object CMakeFiles/brotlienc.dir/c/enc/literal_cost.c.o
[ 86%] Building C object CMakeFiles/brotlienc.dir/c/enc/memory.c.o
[ 89%] Building C object CMakeFiles/brotlienc.dir/c/enc/metablock.c.o
[ 93%] Building C object CMakeFiles/brotlienc.dir/c/enc/static_dict.c.o
[ 96%] Building C object CMakeFiles/brotlienc.dir/c/enc/utf8_util.c.o
[100%] Linking C static library libbrotlienc.a
[100%] Built target brotlienc

[root@packages ~]# cd ../../../..

[root@packages ~]# cd ~/rpmbuild/SPECS/

[root@otus-homework SPECS]# grep -A 3 -B 20 "ngx_brotli" ~/rpmbuild/SPECS/nginx.spec
# So the perl module finds its symbols:
nginx_ldopts="$RPM_LD_FLAGS -Wl,-E"
if ! ./configure \
    --prefix=%{_datadir}/nginx \
    --sbin-path=%{_sbindir}/nginx \
    --modules-path=%{nginx_moduledir} \
    --conf-path=%{_sysconfdir}/nginx/nginx.conf \
    --error-log-path=%{_localstatedir}/log/nginx/error.log \
    --http-log-path=%{_localstatedir}/log/nginx/access.log \
    --http-client-body-temp-path=%{_localstatedir}/lib/nginx/tmp/client_body \
    --http-proxy-temp-path=%{_localstatedir}/lib/nginx/tmp/proxy \
    --http-fastcgi-temp-path=%{_localstatedir}/lib/nginx/tmp/fastcgi \
    --http-uwsgi-temp-path=%{_localstatedir}/lib/nginx/tmp/uwsgi \
    --http-scgi-temp-path=%{_localstatedir}/lib/nginx/tmp/scgi \
    --pid-path=/run/nginx.pid \
    --lock-path=/run/lock/subsys/nginx \
    --user=%{nginx_user} \
    --group=%{nginx_user} \
    --with-compat \
    --with-debug \
    --add-module=/root/ngx_brotli \
%if 0%{?with_aio}
    --with-file-aio \
%endif


[root@otus-homework SPECS]# rpmbuild -ba nginx.spec -D 'debug_package %{nil}'
setting SOURCE_DATE_EPOCH=1775779200
Executing(%prep): /bin/sh -e /var/tmp/rpm-tmp.empUDE

+ umask 022
+ cd /root/rpmbuild/BUILD
+ cat /root/rpmbuild/SOURCES/maxim.key /root/rpmbuild/SOURCES/mdounin.key /root/rpmbuild/SOURCES/sb.key
+ /usr/lib/rpm/redhat/gpgverify --keyring=/root/rpmbuild/BUILD/nginx.gpg --signature=/root/rpmbuild/SOURCES/nginx-1.20.1.tar.gz.asc --data=/root/rpmbuild/SOURCES/nginx-1.20.1.tar.gz
...
Executing(%clean): /bin/sh -e /var/tmp/rpm-tmp.SYSlqT
+ umask 022
+ cd /root/rpmbuild/BUILD
+ cd nginx-1.20.1
+ /usr/bin/rm -rf /root/rpmbuild/BUILDROOT/nginx-1.20.1-24.el9.2.alma.1.x86_64
+ RPM_EC=0
++ jobs -p
+ exit 0


[root@otus-homework ~]# ll rpmbuild/RPMS/x86_64/
total 2008
-rw-r--r--. 1 root root   37468 Apr 27 09:32 nginx-1.20.1-24.el9.2.alma.1.x86_64.rpm
-rw-r--r--. 1 root root 1030784 Apr 27 09:32 nginx-core-1.20.1-24.el9.2.alma.1.x86_64.rpm
-rw-r--r--. 1 root root  761962 Apr 27 09:32 nginx-mod-devel-1.20.1-24.el9.2.alma.1.x86_64.rpm
-rw-r--r--. 1 root root   20655 Apr 27 09:32 nginx-mod-http-image-filter-1.20.1-24.el9.2.alma.1.x86_64.rpm
-rw-r--r--. 1 root root   32245 Apr 27 09:32 nginx-mod-http-perl-1.20.1-24.el9.2.alma.1.x86_64.rpm
-rw-r--r--. 1 root root   19377 Apr 27 09:32 nginx-mod-http-xslt-filter-1.20.1-24.el9.2.alma.1.x86_64.rpm
-rw-r--r--. 1 root root   55021 Apr 27 09:32 nginx-mod-mail-1.20.1-24.el9.2.alma.1.x86_64.rpm
-rw-r--r--. 1 root root   81644 Apr 27 09:32 nginx-mod-stream-1.20.1-24.el9.2.alma.1.x86_64.rpm

[root@otus-homework ~]# cp ~/rpmbuild/RPMS/noarch/* ~/rpmbuild/RPMS/x86_64/

[root@otus-homework ~]# cd ~/rpmbuild/RPMS/x86_64

[root@otus-homework x86_64]#  yum localinstall *.rpm
Installed:
  almalinux-logos-httpd-90.6-2.el9.noarch                                       
  nginx-2:1.20.1-24.el9.2.alma.1.x86_64                                         
  nginx-all-modules-2:1.20.1-24.el9.2.alma.1.noarch                             
  nginx-core-2:1.20.1-24.el9.2.alma.1.x86_64                                    
  nginx-filesystem-2:1.20.1-24.el9.2.alma.1.noarch                              
  nginx-mod-devel-2:1.20.1-24.el9.2.alma.1.x86_64                               
  nginx-mod-http-image-filter-2:1.20.1-24.el9.2.alma.1.x86_64                   
  nginx-mod-http-perl-2:1.20.1-24.el9.2.alma.1.x86_64                           
  nginx-mod-http-xslt-filter-2:1.20.1-24.el9.2.alma.1.x86_64                    
  nginx-mod-mail-2:1.20.1-24.el9.2.alma.1.x86_64                                
  nginx-mod-stream-2:1.20.1-24.el9.2.alma.1.x86_64                              

Complete!

[root@otus-homework x86_64]# systemctl start nginx

[root@otus-homework x86_64]# systemctl status nginx
● nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; disabled; preset: disabled)
     Active: active (running) since Mon 2026-04-27 09:35:47 UTC; 21s ago
    Process: 44589 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)
    Process: 44590 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=0/SUCCESS)
    Process: 44591 ExecStart=/usr/sbin/nginx (code=exited, status=0/SUCCESS)
   Main PID: 44592 (nginx)
      Tasks: 3 (limit: 24828)
     Memory: 5.0M
        CPU: 64ms
     CGroup: /system.slice/nginx.service
             ├─44592 "nginx: master process /usr/sbin/nginx"
             ├─44593 "nginx: worker process"
             └─44594 "nginx: worker process"

Apr 27 09:35:47 otus-homework systemd[1]: Starting The nginx HTTP and reverse proxy server...
Apr 27 09:35:47 otus-homework nginx[44590]: nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
Apr 27 09:35:47 otus-homework nginx[44590]: nginx: configuration file /etc/nginx/nginx.conf test is successful
Apr 27 09:35:47 otus-homework systemd[1]: Started The nginx HTTP and reverse proxy server.
[root@otus-homework x86_64]# 

```



### Создать свой репозиторий и разместить там ранее собранный RPM:
```
[root@otus-homework x86_64]# mkdir /usr/share/nginx/html/repo

[root@otus-homework x86_64]# cp ~/rpmbuild/RPMS/x86_64/*.rpm /usr/share/nginx/html/repo/

[root@otus-homework x86_64]# createrepo /usr/share/nginx/html/repo/
Directory walk started
Directory walk done - 10 packages
Temporary output repo path: /usr/share/nginx/html/repo/.repodata/
Preparing sqlite DBs
Pool started (with 5 workers)
Pool finished

[root@otus-homework x86_64]# nano /etc/nginx/nginx.conf

[root@otus-homework x86_64]# grep -A 15 -B 10 "index" /etc/nginx/nginx.conf
    # Load modular configuration files from the /etc/nginx/conf.d directory.
    # See http://nginx.org/en/docs/ngx_core_module.html#include
    # for more information.
    include /etc/nginx/conf.d/*.conf;

    server {
        listen       80;
        listen       [::]:80;
        server_name  _;
        root         /usr/share/nginx/html;
	index index.html index.htm;
	autoindex on;

        # Load configuration files for the default server block.
        include /etc/nginx/default.d/*.conf;

        error_page 404 /404.html;
        location = /404.html {
        }

        error_page 500 502 503 504 /50x.html;
        location = /50x.html {
        }
    }

# Settings for a TLS enabled server.
#

[root@otus-homework x86_64]# nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful

[root@otus-homework x86_64]# nginx -s reload

[root@otus-homework x86_64]# curl -a http://localhost/repo/
<html>
<head><title>Index of /repo/</title></head>
<body>
<h1>Index of /repo/</h1><hr><pre><a href="../">../</a>
<a href="repodata/">repodata/</a>                                          27-Apr-2026 09:39                   -
<a href="nginx-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-1.20.1-24.el9.2.alma.1.x86_64.rpm</a>            27-Apr-2026 09:38               37468
<a href="nginx-all-modules-1.20.1-24.el9.2.alma.1.noarch.rpm">nginx-all-modules-1.20.1-24.el9.2.alma.1.noarch..&gt;</a> 27-Apr-2026 09:38                8585
<a href="nginx-core-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-core-1.20.1-24.el9.2.alma.1.x86_64.rpm</a>       27-Apr-2026 09:38             1030784
<a href="nginx-filesystem-1.20.1-24.el9.2.alma.1.noarch.rpm">nginx-filesystem-1.20.1-24.el9.2.alma.1.noarch.rpm</a> 27-Apr-2026 09:38               10193
<a href="nginx-mod-devel-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-devel-1.20.1-24.el9.2.alma.1.x86_64.rpm</a>  27-Apr-2026 09:38              761962
<a href="nginx-mod-http-image-filter-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-http-image-filter-1.20.1-24.el9.2.alm..&gt;</a> 27-Apr-2026 09:38               20655
<a href="nginx-mod-http-perl-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-http-perl-1.20.1-24.el9.2.alma.1.x86_..&gt;</a> 27-Apr-2026 09:38               32245
<a href="nginx-mod-http-xslt-filter-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-http-xslt-filter-1.20.1-24.el9.2.alma..&gt;</a> 27-Apr-2026 09:38               19377
<a href="nginx-mod-mail-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-mail-1.20.1-24.el9.2.alma.1.x86_64.rpm</a>   27-Apr-2026 09:38               55021
<a href="nginx-mod-stream-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-stream-1.20.1-24.el9.2.alma.1.x86_64.rpm</a> 27-Apr-2026 09:38               81644
</pre><hr></body>
</html>

[root@otus-homework x86_64]# cat >> /etc/yum.repos.d/otus.repo << EOF
[otus]
name=otus-linux
baseurl=http://localhost/repo
gpgcheck=0
enabled=1
> EOF

[root@otus-homework x86_64]# cat /etc/yum.repos.d/otus.repo
[otus]
name=otus-linux
baseurl=http://localhost/repo
gpgcheck=0
enabled=1

[root@otus-homework x86_64]# yum repolist enabled | grep otus
otus                             otus-linux

[root@otus-homework x86_64]# cd /usr/share/nginx/html/repo/

[root@otus-homework repo]# wget https://repo.percona.com/yum/percona-release-latest.noarch.rpm
--2026-04-27 09:52:19--  https://repo.percona.com/yum/percona-release-latest.noarch.rpm
Resolving repo.percona.com (repo.percona.com)... 49.12.125.205, 2a01:4f8:242:5792::2
Connecting to repo.percona.com (repo.percona.com)|49.12.125.205|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 28532 (28K) [application/x-redhat-package-manager]
Saving to: ‘percona-release-latest.noarch.rpm’

percona-release-latest.noarch.rpm        100%[===============================================================================>]  27.86K  --.-KB/s    in 0s      

2026-04-27 09:52:20 (222 MB/s) - ‘percona-release-latest.noarch.rpm’ saved [28532/28532]

[root@otus-homework repo]# createrepo /usr/share/nginx/html/repo/
Directory walk started
Directory walk done - 11 packages
Temporary output repo path: /usr/share/nginx/html/repo/.repodata/
Preparing sqlite DBs
Pool started (with 5 workers)
Pool finished

[root@otus-homework repo]# yum makecache
AlmaLinux 9 - AppStream                                                                                                          9.2 kB/s | 4.2 kB     00:00    
AlmaLinux 9 - BaseOS                                                                                                             9.0 kB/s | 3.8 kB     00:00    
AlmaLinux 9 - Extras                                                                                                             8.0 kB/s | 3.3 kB     00:00    
otus-linux                                                                                                                       846 kB/s | 7.2 kB     00:00    
Metadata cache created.


[root@otus-homework repo]# yum list | grep otus
percona-release.noarch                               1.0-32                             otus         


[root@otus-homework repo]# yum install -y percona-release.noarch
For more information, please visit:
  https://docs.percona.com/percona-software-repositories/percona-release.html


  Verifying        : percona-release-1.0-32.noarch                                                                                                           1/1 

Installed:
  percona-release-1.0-32.noarch                                                                                                                                  

Complete!
```


Проверила работу репозитория со своего пк:
```
dilyam@MacBook-Pro-Dilya-2 ~ % curl -4 http://45.144.51.12/repo/
<html>
<head><title>Index of /repo/</title></head>
<body>
<h1>Index of /repo/</h1><hr><pre><a href="../">../</a>
<a href="repodata/">repodata/</a>                                          27-Apr-2026 09:52                   -
<a href="nginx-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-1.20.1-24.el9.2.alma.1.x86_64.rpm</a>            27-Apr-2026 09:38               37468
<a href="nginx-all-modules-1.20.1-24.el9.2.alma.1.noarch.rpm">nginx-all-modules-1.20.1-24.el9.2.alma.1.noarch..&gt;</a> 27-Apr-2026 09:38                8585
<a href="nginx-core-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-core-1.20.1-24.el9.2.alma.1.x86_64.rpm</a>       27-Apr-2026 09:38             1030784
<a href="nginx-filesystem-1.20.1-24.el9.2.alma.1.noarch.rpm">nginx-filesystem-1.20.1-24.el9.2.alma.1.noarch.rpm</a> 27-Apr-2026 09:38               10193
<a href="nginx-mod-devel-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-devel-1.20.1-24.el9.2.alma.1.x86_64.rpm</a>  27-Apr-2026 09:38              761962
<a href="nginx-mod-http-image-filter-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-http-image-filter-1.20.1-24.el9.2.alm..&gt;</a> 27-Apr-2026 09:38               20655
<a href="nginx-mod-http-perl-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-http-perl-1.20.1-24.el9.2.alma.1.x86_..&gt;</a> 27-Apr-2026 09:38               32245
<a href="nginx-mod-http-xslt-filter-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-http-xslt-filter-1.20.1-24.el9.2.alma..&gt;</a> 27-Apr-2026 09:38               19377
<a href="nginx-mod-mail-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-mail-1.20.1-24.el9.2.alma.1.x86_64.rpm</a>   27-Apr-2026 09:38               55021
<a href="nginx-mod-stream-1.20.1-24.el9.2.alma.1.x86_64.rpm">nginx-mod-stream-1.20.1-24.el9.2.alma.1.x86_64.rpm</a> 27-Apr-2026 09:38               81644
<a href="percona-release-latest.noarch.rpm">percona-release-latest.noarch.rpm</a>                  21-Aug-2025 11:39               28532
</pre><hr></body>
</html>

```
