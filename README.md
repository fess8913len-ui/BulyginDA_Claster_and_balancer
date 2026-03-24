# Домашнее задание к занятию «Кластеризация и балансировка нагрузки»

## Задание 1
Задание 1
Запустите два simple python сервера на своей виртуальной машине на разных портах
Установите и настройте HAProxy, воспользуйтесь материалами к лекции по ссылке
Настройте балансировку Round-robin на 4 уровне.
На проверку направьте конфигурационный файл haproxy, скриншоты, где видно перенаправление запросов на разные серверы при обращении к HAProxy.


### Конфигурация haproxy
```cfg
#---------------------------------------------------------------------
# Global settings
#---------------------------------------------------------------------
global

    log         127.0.0.1 local2

    chroot      /var/lib/haproxy
    pidfile     /var/run/haproxy.pid
    maxconn     4000
    user        haproxy
    group       haproxy
    daemon

    # turn on stats unix socket
    stats socket /var/lib/haproxy/stats

    # utilize system-wide crypto-policies
    ssl-default-bind-ciphers PROFILE=SYSTEM
    ssl-default-server-ciphers PROFILE=SYSTEM

#---------------------------------------------------------------------
# common defaults that all the 'listen' and 'backend' sections will
# use if not designated in their block
#---------------------------------------------------------------------
defaults
    mode                    tcp
    log                     global
    option                  tcplog
    option                  dontlognull
#    option http-server-close
#    option forwardfor       except 127.0.0.0/8
    option                  redispatch
    retries                 3
#    timeout http-request    10s
#    timeout queue           1m
    timeout connect         10s
    timeout client          1m
    timeout server          1m
#    timeout http-keep-alive 10s
    timeout check           10s
    maxconn                 3000

#---------------------------------------------------------------------
# main frontend which proxys to the backends
#---------------------------------------------------------------------
frontend main
    bind *:8086
    mode tcp
#    stats uri /haproxy?stats
    default_backend layer4

#---------------------------------------------------------------------
# static backend for serving up images, stylesheets and such
#---------------------------------------------------------------------
backend static
    mode tcp
    balance     roundrobin
    server      static 127.0.0.1:4331 check

#---------------------------------------------------------------------
# round robin balancing between the various backends
#---------------------------------------------------------------------
backend layer4
    mode tcp
    balance     roundrobin
    option tcp-check
    server  app1 127.0.0.1:8000 check
    server  app2 127.0.0.1:8001 check

#---------------------------------------------------------------------
# Statistics page (HTTP mode)
#---------------------------------------------------------------------
listen stats
    bind *:8084
    mode http
    stats enable
    stats uri /stats
    stats realm HAProxy\ Statistics
    stats auth admin:admin
    stats refresh 5s
    stats admin if TRUE


```
### Запрос из консоли к haproxy
![Авторизация](image/work1_1.JPG)

### Статистика haproxy
![Авторизация](image/work1_2.JPG)


## Задание 2


Задание 2
Запустите три simple python сервера на своей виртуальной машине на разных портах
Настройте балансировку Weighted Round Robin на 7 уровне, чтобы первый сервер имел вес 2, второй - 3, а третий - 4
HAproxy должен балансировать только тот http-трафик, который адресован домену example.local
На проверку направьте конфигурационный файл haproxy, скриншоты, где видно перенаправление запросов на разные серверы при обращении к HAProxy c использованием домена example.local и без него.

### конфигурация haproxy
```cfg
#---------------------------------------------------------------------
# Global settings
#---------------------------------------------------------------------
global

    log         127.0.0.1 local2

    chroot      /var/lib/haproxy
    pidfile     /var/run/haproxy.pid
    maxconn     4000
    user        haproxy
    group       haproxy
    daemon

    # turn on stats unix socket
    stats socket /var/lib/haproxy/stats

    # utilize system-wide crypto-policies
    ssl-default-bind-ciphers PROFILE=SYSTEM
    ssl-default-server-ciphers PROFILE=SYSTEM

#---------------------------------------------------------------------
# common defaults that all the 'listen' and 'backend' sections will
# use if not designated in their block
#---------------------------------------------------------------------
defaults
    mode                    http
    log                     global
    option                  tcplog
    option                  dontlognull
#    option http-server-close
#    option forwardfor       except 127.0.0.0/8
    option                  redispatch
    retries                 3
#    timeout http-request    10s
#    timeout queue           1m
    timeout connect         10s
    timeout client          1m
    timeout server          1m
#    timeout http-keep-alive 10s
    timeout check           10s
    maxconn                 3000

#---------------------------------------------------------------------
# main frontend which proxys to the backends
#---------------------------------------------------------------------
frontend main
    bind *:80
    mode http
    option httplog
    acl is_example_local hdr(host) -i example.local
    use_backend layer7 if is_example_local
    default_backend forbidden

#---------------------------------------------------------------------
# forbidden backend
#---------------------------------------------------------------------
backend forbidden
    mode http
    http-request deny deny_status 403



#---------------------------------------------------------------------
# round robin balancing between the various backends
#---------------------------------------------------------------------
backend layer7
    mode http
    balance roundrobin
    option httpchk
    http-check send meth GET uri /index.html
    server  server1 127.0.0.1:8000 weight 2 check
    server  server2 127.0.0.1:8001 weight 3 check
    server  server3 127.0.0.1:8002 weight 4 check
    option forwardfor
    http-request set-header X-Forwarded-Proto http

#---------------------------------------------------------------------
# Statistics page (HTTP mode)
#---------------------------------------------------------------------
listen stats
    bind *:8084
    mode http
    stats enable
    stats uri /stats
    stats realm HAProxy\ Statistics
    stats auth admin:admin
    stats refresh 5s
    stats admin if TRUE


```

### Запрос без указания доменного имени	
![Авторизация](image/work2_1.JPG)

### Запрос с указанием доменного имени	
![Авторизация](image/work2_2.JPG)


### Запрос без указания доменного имени
Оценка работы весов с помощью запроса
```bash
for i in {1..100}; do curl -s -H "Host: example.local" http://127.0.0.1/ | grep -o "SERVER [0-9]"; done | sort | uniq -c
```
![Авторизация](image/work2_3.JPG)


