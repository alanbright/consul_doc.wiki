# Consul KV Document

This document is targeted to [consul kv](https://learn.hashicorp.com/consul/getting-started/kv) function.

## Why Consul?

想要動態更動config成為可能，並且程式碼能依據config進行做動。

有時候我們並不想改code，只是想改config，並且希望程式能對應變動時，就會很需要。

統一管理config也能讓我們在ci/cd系統中，不讓config放的到處都是，要改code進行修正的時候，也能夠更一致更有效率。

統一管理這麼多的config有什麼好處？

```
{mountpoint}/repo/{branch}/{group}/{machine}
projectName/repoName/{master/dev}/{x86,aws,...}/{master,slave,db,...}
```

假設按照我們如上設計，分專案、repo、branch，到機器的分群，最後是機器的名稱

要更動某台機器又不更動別台機器成為可能，要更動某組機器也成為可能

要依據branch來開發，用dev開發，改用release branch就可以不改code直接正常做動程式。

這些都是有機會可以作到的，只要適當應用config service

而Consul，能夠有http API + cluster mode的強大拓展性，和我們本次重點的key-value store功能，是我們比較過後的適當選擇，實際應用後我們更是愛上了它，快來一起感受Consul能帶來的好處吧。

## install

### ubuntu

| Step                   | Actions/Command                                              |
| ---------------------- | ------------------------------------------------------------ |
| download               | find execute file of your platform<br /><https://www.consul.io/downloads.html> |
| unzip                  | unzip consul_1.4.2_linux_amd64.zip                           |
| put it to proper place | mv consul /bin/                                              |
| check installation     | consul                                                       |

if you prefer use docker container, check [#Dockerfile](#Dockerfile)

## QuickStart

try this command

```bash
consul agent -dev -ui -client=0.0.0.0
```

> | option  | detail                                                |
> | ------- | ----------------------------------------------------- |
> | -dev    | develop mode, data will loss after server down        |
> | -ui     | ui active, good for quickstart                        |
> | -client | client=0.0.0.0, any client address can access ui page |

you can see something like this

```shell
2018/12/22 05:40:38 [INFO] agent: Stopping DNS server 127.0.0.1:8600 (tcp)
2018/12/22 05:40:38 [INFO] agent: Stopping DNS server 127.0.0.1:8600 (udp)
2018/12/22 05:40:38 [INFO] agent: Stopping HTTP server 127.0.0.1:8500 (tcp)
2018/12/22 04:00:00 [INFO] raft: Node at 127.0.0.1:8300 [Follower] entering Follower state (Leader: "")
2018/12/22 04:00:00 [INFO] agent: Started gRPC server on 127.0.0.1:8502 (tcp)
```

try cli

```shell
curl --request PUT --data 'hello consul' http://127.0.0.1:8500/v1/kv/foo
```

try web-ui

```shell
http://127.0.0.1:8500
```

if your consul run inside container, and you must expose port 8500.

play the k/v page, your can add/delete key/value pairs.

two way to manage the kv store

- [HTTP API](https://www.consul.io/api/kv.html)
- [CLI](https://www.consul.io/docs/commands/kv.html)

short talk before you start

> 玩過了 develop mode之後，你可能會擔心如果遭遇unexpected server down資料會消失的可怕情形。

solutions

- save on disk (if use container, save it to volume or host)

- use cluster server (減少單一server炸裂的機會)

- git2consul(personal recommened!)

  > 利用git2consul套件的搭配，將config都用git紀錄管理
  > 實際consul本身仍建議指定設定data紀錄的位置，這樣在server重開的過程可以直接取得上次最新的資料，而不須有config為空的空白時期（git2consul一分鐘sync一次，剛開機時會遭遇空白時期）

you can apply all these solutions making consul robust.

## Start to Use

In our case, we run consul in docker container, and put config file in /data

### Dockerfile

```dockerfile
# Consul, a config server, build on ubuntu 16.04
# need npm, curl and git2consul
FROM ubuntu:16.04

# working directory in docker container
WORKDIR /data

#these port can be customized (http, https, dns, rpc)
EXPOSE 8300 8301 8302 8500 8501 8600

VOLUME consul

RUN apt-get update && apt-get install -y apt-utils

#this line can avoid warning about debconf
RUN echo 'debconf debconf/frontend select Noninteractive' | debconf-set-selections

#install package need curl , nodejs need gnupg, bower need git
RUN apt-get install -y sudo curl wget gnupg git unzip tmux

# install nodejs 10 (it wiil install npm)
RUN curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
RUN apt-get install -y nodejs

# install consul
RUN wget -q https://releases.hashicorp.com/consul/1.4.0/consul_1.4.0_linux_amd64.zip
RUN unzip consul_1.4.0_linux_amd64.zip
RUN mv consul /bin/

# install git2consul
RUN npm install -g git2consul

# for debug (vim, dig, ping, netstat)
RUN apt-get install -y vim dnsutils iputils-ping net-tools
```

you can build the docker and run it like below:
```bash
docker build -t consul_server .
docker run -it --name consul_server -p 8300:8300 -p 8301:8301 -p 8302:8302 -p 8500:8500 -p 8501:8501 -p 8600:8600 -p 8301:8301/udp -p 8302:8302/udp -p 8600:8600/udp consul_server bash
```


### sample config

simple version: consul.json

```json
{
  "data_dir": "/data/consul",
  "server": true,
  "ui": true,
  "bootstrap_expect": 1,
  "encrypt": "xh5DQ4nU7APYMXMYVIPbEQ==",
  "node_name": "master",
  "advertise_addr": "10.62.32.48",
  "client_addr": "0.0.0.0",
  "ports": {
    "http":8500
  },
  "enable_agent_tls_for_checks":false,
  "verify_incoming": false,
  "verify_outgoing": false,
  "primary_datacenter": "dc1"
}
```

suggest version: consul.json

```json
{
  "data_dir": "/data/consul",
  "server": true,
  "ui": true,
  "bootstrap_expect": 1,
  "encrypt": "xh5DQ4nU7APYMXMYVIPbEQ==",
  "node_name": "master",
  "advertise_addr": "10.62.58.30",
  "client_addr": "0.0.0.0",
  "ports": {
    "http":8500,
    "https":8501
  },
  "enable_agent_tls_for_checks":false,
  "verify_incoming": false,
  "verify_outgoing": true,
  "ca_file": "ssl/ca.crt",
  "cert_file": "ssl/server.crt",
  "key_file": "ssl/server.key",
  "primary_datacenter": "dc1",
  "acl" : {
    "enabled": true,
    "default_policy": "deny",
    "down_policy": "extend-cache",
    "tokens" : {
      "master" : "7505efcb-ad02-49e3-9f8c-6d91fd5b7006",
      "default": "7505efcb-ad02-49e3-9f8c-6d91fd5b7006"
    }
  }
}

```



| key                         | value                                                        |
| --------------------------- | ------------------------------------------------------------ |
| data_dir                    | the data persistence path [ref](https://www.consul.io/docs/agent/options.html#data_dir) |
| server                      | true for server, false for client [ref](https://www.consul.io/docs/agent/options.html#_server) |
| ui                          | friendly ui interface [ref](https://www.consul.io/docs/agent/options.html#ui) |
| bootstrap_expect            | when you are run only one server, these setting can skip some warn message [ref](https://www.consul.io/docs/agent/options.html#bootstrap_expect) |
| encrypt                     | https mode needs this, produce by **consul keygen** <br />you could skip if you need http only [ref](https://www.consul.io/docs/agent/options.html#encrypt) |
| node_name                   | it shows in cluster handshake log [ref](https://www.consul.io/docs/agent/options.html#node_name) |
| advertise_addr              | the outside internet address, it related to cluster mode [ref](https://www.consul.io/docs/agent/options.html#advertise_addr) |
| client_addr                 | accepted client address [ref](https://www.consul.io/docs/agent/options.html#client_addr) |
| ports                       | set proper service name as key, set proper port number as value<br />if you want to stop this service, set port number as -1 [ref](https://www.consul.io/docs/agent/options.html#ports) |
| enable_agent_tls_for_checks | false:client certificate disable  [ref](https://www.consul.io/docs/agent/options.html#enable_agent_tls_for_checks) |
| verify_incoming             | false:client certificate disable [ref](https://www.consul.io/docs/agent/options.html#verify_incoming) |
| verify_outgoing             | true: encrypt the transaction [ref](https://www.consul.io/docs/agent/options.html#verify_outgoing) |
| ca_file (optional)          | advance setting [ref](https://www.consul.io/docs/agent/encryption.html)<br />setting https is recommended, check [#https_setting](#https_setting) |
| cert_file(optional)         | advance setting [ref](https://www.consul.io/docs/agent/encryption.html)<br />setting https is recommended, check [#https_setting](#https_setting) |
| key_file (optional)         | advance setting [ref](https://www.consul.io/docs/agent/encryption.html)<br />setting https is recommended, check [#https_setting](#https_setting) |
| primary_datacenter          | a cluster name , ACL setting need this. [ref](https://www.consul.io/docs/agent/options.html#primary_datacenter) |
| acl (optional)              | advance permisson setting [ref](https://www.consul.io/docs/agent/acl-system.html)<br />Setting ACL is recommended, check [#ACL](#ACL) |

### Start the Consul Server

```shell
consul agent -config-file=consul.json
```

all config set in consul.json is recommeded

### http_API

use ?raw to get plaintext of value

```shell
curl -s http://10.62.58.30:8500/v1/kv/sharp/sharp_healthcheck/master/config.json/info/server1/name?raw
```

use ?recurse or ?key to get recurse result key/value info or keys

```shell
curl -s http://10.62.58.30:8500/v1/kv/sharp/sharp_healthcheck/master/config.json/info/server1/name?keys
```

```shell
["sharp/sharp_healthcheck/master/config.json/info/server1/become_pass","sharp/sharp_healthcheck/master/config.json/info/server1/check_command","sharp/sharp_healthcheck/master/config.json/info/server1/check_target","sharp/sharp_healthcheck/master/config.json/info/server1/ip","sharp/sharp_healthcheck/master/config.json/info/server1/name","sharp/sharp_healthcheck/master/config.json/info/server1/ssh_host","sharp/sharp_healthcheck/master/config.json/info/server1/ssh_pass","sharp/sharp_healthcheck/master/config.json/info/server1/ssh_port","sharp/sharp_healthcheck/master/config.json/info/server1/ssh_user"]
```

the ?recurse result is more complicated, and the value result is not plaintext.

you have to parse it and decode by base64 to get the value.

善用separator，搭配keys就能取得自己想要的資訊
https://github.com/hashicorp/consul/issues/5062

舉例來說，keys原本會去取某階層下所有的key，但你需要的是此階層下相對上層的資料，就可以透過separator來切開

那麼原本數量眾多的結果就可以瞬間縮減成你要的關鍵資訊了。例如你可能只是想要拿tag，而不是這個tag下的所有key就派的上用場。

```shell
curl -s http://10.62.58.30:8500/v1/kv/k8s_deploy/semibigdata_cicd/?keys&separator=/
```
```shell
["k8s_deploy/semibigdata_cicd/dev.ref",
 "k8s_deploy/semibigdata_cicd/dev/",
 "k8s_deploy/semibigdata_cicd/dev0.0.1_20190402-172512_2112eede-cd8c-4352-928b-fcce3e092aa4.ref",
 "k8s_deploy/semibigdata_cicd/dev0.0.1_20190402-172512_2112eede-cd8c-4352-928b-fcce3e092aa4/",
 "k8s_deploy/semibigdata_cicd/master.ref",
 "k8s_deploy/semibigdata_cicd/master/",
 "k8s_deploy/semibigdata_cicd/staging.ref",
 "k8s_deploy/semibigdata_cicd/staging/"]
```

- if you use [#ACL](#ACL), access need token

```shell
curl -k --header "X-Consul-Token:39e175c2-f84b-a9fc-94a2-83c5f3435a1e" https://10.62.58.30:8500/v1/kv/test?raw
```



### cli

in our case, we mostly use the http_API, so I do not familiar with cli.

if your situation need use cli , please check online document [https://www.consul.io/docs/commands/index.html](https://www.consul.io/docs/commands/index.html)

## Advance

### https_setting

> consul的https setting相對嚴謹，它的ca, key都必須按照一定規則和流程來製作，才不會讓consul會持續彈出報錯的log[#unknown_authority](#unknown_authority)，而且如果是self-signed certificate也必須設定strictSSL為false，否則又會出不同的log[#DEPTH_ZERO_SELF_SIGNED_CERT](#DEPTH_ZERO_SELF_SIGNED_CERT)

If you want to self-signed ssl certificate , try this shell script. 

```bash
#! /usr/bin/env bash
ip="127.0.0.1"
openssl genrsa -out ca.key 4096
openssl req -x509 -new -nodes -key ca.key -days 1095 -out ca.crt -subj "/C=TW/L=Kaohsiung/O=Consul/CN=$ip"
openssl genrsa -out server.key 4096
openssl req -new -key server.key -out server.csr -subj "/C=TW/L=Kaohsiung/O=Consul/CN=$ip"
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 1095
openssl genrsa -out user.key 4096
openssl req -new -key user.key -out user.csr -subj "/C=TW/L=Kaohsiung/O=ConsulAgent/CN=$ip"
openssl x509 -req -in user.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out user.crt -days 1095
openssl pkcs12 -export -in user.crt -inkey user.key -out user.p12 -password pass:
```

使用上面的腳本搭配此文件提供的設定可以順利完成https設置，但並未使用client certificate

假設你需要client certifcate，建議你要注意搭配的node module以及curl如何搭配，因為後續應用我有發現node module [node-consul-kv](https://github.com/mdb/node-consul-kv) 設置 client certificate有些地雷[#set_client_cerificate_error](#set_client_cerificate_error)要排除才能使用。

### cluster

prerequisite

- if use docker container, server and client port must expose!
  rpc tcp and udp is needed, [ref](<https://github.com/hashicorp/consul/issues/3058>)
- if use https, the agent certificate should be signed by the same ca with server

server run as 

```shell
consul agent -config-file=consul.json
```

client run as

```shell
consul agent -data-dir=/data/agent -node=ui-agent -ui -client=0.0.0.0 -encrypt xh5DQ4nU7APYMXMYVIPbEQ==
```

join cluster

```shell
consul join 10.62.58.30
```

check

```
consul members
```

show result

```
Node      Address             Status  Type    Build  Protocol  DC   Segment
master    10.62.58.30:8301    alive   server  1.4.0  2         dc1  <all>
ui-agent  192.168.23.66:8301  alive   client  1.4.0  2         dc1  <default>
```

After setting ACL, even cli need token

```shell
consul members -token=7505efcb-ad02-49e3-9f8c-6d91fd5b7006
```

#### client_sample_config

```json
{
  "data_dir": "/data/agent",
  "ui": true,
  "encrypt": "xh5DQ4nU7APYMXMYVIPbEQ==",
  "node_name": "ui-agent",
  "advertise_addr": "192.168.23.66",
  "client_addr": "0.0.0.0",
  "ports": {
    "http":8500,
    "https":8501
  },
  "start_join": ["10.62.58.30"],
  "enable_agent_tls_for_checks":false,
  "verify_incoming": false,
  "verify_outgoing": false,
  "ca_file": "ssl/ca.crt",
  "cert_file": "ssl/user.crt",
  "key_file": "ssl/user.key",
  "primary_datacenter": "dc1",
  "acl" : {
    "enabled": true,
    "default_policy": "deny",
    "down_policy": "extend-cache",
    "tokens" : {
      "master" : "7714f4c9-386c-9d50-5c37-576ea2f6969a",
      "default": "7714f4c9-386c-9d50-5c37-576ea2f6969a"
    }
  }
}
```



### ACL

acl啟動可以透過設定，建議必須設置master與default，而僅需要自己選擇任意的uuid填入即可
> linux platform could use 'uuidgen'

接著則使用ui界面產生新的token和寫入對應的policy，使用上較無負擔。

ui操作上，先去產生適當的policy，再選擇產生token，搭配你剛才產生的policy即可。

#### agent policy

```
node_prefix "" {
  policy = "write"
}
service_prefix "" {
  policy = "write"
}
```

> 如果使用比這個小權限的agent token，就容易出問題 [#Agent_blocked_by_ACLs](#Agent_blocked_by_ACLs)。

## git2consul

### initial setting for ssh (root privilege required)

ssh without asking,  copy all of below code, pass on shell to run

```bash
cat << EOF >> /etc/ssh/ssh_config
Host 192.168.*.*
   StrictHostKeyChecking no
   UserKnownHostsFile=/dev/null
EOF
```

git ssh access by key, not by password

> our cases here using gitlab, so do proper gitlab setting now.

produce the ssh key of your machine, then put into gitlab account ssh key list.

```bash
yes "" | ssh-keygen -q -t rsa -N ''
```

### install git2consul (root privilege required)

```shell
npm install -g git2consul
```

### sample_config

sharp_healthcheck/sharp_healthcheck.json

```json
{
  "version": "1.0",
  "logger" :{
    "name":"git2consul",
    "streams":[
      {
        "level": "trace",
        "stream": "process.stdout"
      }
    ]
  },
  "repos" : [
    {
    "name" : "sharp_healthcheck",
    "url" : "git@192.168.23.68:alan/sharp_healthcheck.git",
    "support_tags" : true,
    "source_root": "consul/",
    "branches" : ["master","dev"],
    "expand_keys" : true,
    "mountpoint": "sharp",
    "hooks": [{
      "type" : "polling",
      "interval" : "1"
      }]
    }
  ]
}
```

the logger part can take away if you do not need debug or other reasons.

| key         | value                                                        |
| ----------- | ------------------------------------------------------------ |
| name        | name of git2consul config <br />this name is strongly recommended unique<br />use repeat name will cause bug, check [#file_not_found](#file_not_found) |
| url         | git repo url                                                 |
| support_tags| git annotated tags will be treated as branches               |
| source_root | git2consul watching root path in repo                        |
| branches    | git branch that git2consul keep watching                     |
| expand_keys | json key expands as hierarchical level key                   |
| mountpoint  | the customized root directory of kvstore                     |



### set token for git2consul (optional)

set the token of ACL with this policy

```
key_prefix "sharp" {
  policy = "write"
}
```

and the token is

```
c1b02f68-4d8c-cec7-c49e-e75dcd83963b
```

if you do not use ACL for now, skip this part and start the git2consul without TOKEN argument

### Start the git2consul

```shell
TOKEN=c1b02f68-4d8c-cec7-c49e-e75dcd83963b git2consul --config-file sharp_healthcheck/sharp_healthcheck.json -c sharp/git2consul/sharp_healthcheck
```



| Argument      | For what                                                     |
| ------------- | ------------------------------------------------------------ |
| TOKEN=xxxx... | token in ACL setting, it guarantees the write permission of sharp prefix |
| --config-file | specify your config file path                                |
| -c            | setting the default git2consul config path, merge it into sharp prefix<br />this is good for management. |

if you need further setting, please check [git2consul](https://github.com/breser/git2consul)

### sample git repo

according the git2consul settting, "source_root": "consul/"

in your repo,  the consul directory may contain a file name config.json

the content could be like this.

```json
{
    "info":{
        "server1": {
            "name":"server1",
            "ip": "ip",
            "check_command": "echo test1",
            "check_target": "test1",
            "ssh_host": "ssh_host",
            "ssh_port": "22",
            "ssh_user": "ssh_user",
            "ssh_pass": "ssh_pass",
            "become_pass": "become_pass"
        },
        "server2": {
            "name":"server2",
            "ip": "ip",
            "check_command": "echo test2",
            "check_target": "test2",
            "ssh_host": "ssh_host",
            "ssh_port": "22",
            "ssh_user": "ssh_user",
            "ssh_pass": "ssh_pass",
            "become_pass": "become_pass"
        }
    }
}
```



## FAQ

### manual change kv by ui, it affects git2consul?

> 實測結果，如果手動修改後，consul會紀錄在本機紀錄內，即使重開機或git2consul再次sync都不會改回來，建議ui上不要去修改kv，一律交由git2consul處裡。

### git2consul sync period

> about 1 minute

## reference

- For Beginner
  - <https://blog.coding.net/blog/intro-consul>
  - <https://www.jianshu.com/p/10442cba7687>
- For Command CLI
  - <https://www.cnblogs.com/duanxz/p/9660766.html>
  - <https://sanyuesha.com/2018/05/17/consul-kv/>
  - <https://eacdy.gitbooks.io/spring-cloud-book/content/2%20Spring%20Cloud/2.1.3%20Consul.html>
- For Advance
  - <https://blog.csdn.net/qq_15037231/article/details/79804269>
  - <https://tonybai.com/2015/07/06/implement-distributed-services-registery-and-discovery-by-consul/>
  - <http://www.open-open.com/lib/view/open1464481918133.html>

## trouble shooting

### ui page open issue

- 沒辦法用curl http access到目標？

  > client 參數要設定。它指的是要接受怎樣的client  ip ，若沒有設定就只會接受 127.0.0.1

```shell
consul agent -dev -config-dir=./consul.d -client=0.0.0.0
```

- browse https://10.62.58.30:8500/ error

```shell
This site can’t provide a secure connection
ERR_BAD_SSL_CLIENT_AUTH_CERT
```

> 設定ssl的時候，如果你有設定下面這組設定，但browser卻沒有設定client certificate，自然是無法存取的。

```json
"verify_incoming": true
```

> 也就是說，這個就是https client certificate的設定，想要使用的話就按照規則設定成true

如果其實沒有要用，就設定false吧，通訊過程還是會透過https加密的，不用擔心，如果真的想要確認的話就透過wireshark吧。而這邊有個延伸討論，這可能會有https downgrade attack的問題，假設想要完全避開就必須設定了，詳細可以參考下面連結(outgoing和incoming相關)

[Security Note of verify_outgoing](https://www.consul.io/docs/agent/options.html#verify_outgoing)

### https_related_issue

#### unknown_authority

```shell
2019/01/09 06:41:17 [ERR] consul: "Catalog.NodeServices" RPC failed to server 10.62.58.30:8300: rp
c error getting client: failed to get conn: x509: certificate signed by unknown authority (possibly be
cause of "crypto/rsa: verification error" while trying to verify candidate authority certificate "127.
0.0.1")
```

> https憑證要按照規則玩，有點麻煩。當你的Server 憑證自簽的，用自己製造的ca去保證server key，還必須多做一組user key，給agent用。就會正常。

#### DEPTH_ZERO_SELF_SIGNED_CERT

```shell
[2019-01-11T10:24:56.310] [ERROR] modules.consul - { Error: self signed certificate
    at TLSSocket.onConnectSecure (_tls_wrap.js:1049:34)
    at TLSSocket.emit (events.js:182:13)
    at TLSSocket._finishInit (_tls_wrap.js:631:8) code: 'DEPTH_ZERO_SELF_SIGNED_CERT' }
```

> 自簽的憑證不給過，只能關掉。不然，就得自己實做，看request module能不能吃自簽憑證了

#### [consul-kv](https://github.com/mdb/node-consul-kv)

- 存取問題

```shell
[2019-01-11T10:20:38.444] [ERROR] modules.consul - { Error: write EPROTO 139632669714304:error:1408F10B:SSL routines:ssl3_get_record:wrong version number:../deps/openssl/openssl/ssl/record/ssl3_record.c:252:

    at WriteWrap.afterWrite [as oncomplete] (net.js:788:14) errno: 'EPROTO', code: 'EPROTO', syscall: 'write' }
```

> 上面這個錯，就是你對著http port request了https，自然是會gg的。 [ref](<https://stackoverflow.com/questions/50840101/curl-35-error1408f10bssl-routinesssl3-get-recordwrong-version-number>)

- strictSSL set true error

```
[2019-01-11T10:24:56.310] [ERROR] modules.consul - { Error: self signed certificate
    at TLSSocket.onConnectSecure (_tls_wrap.js:1049:34)
    at TLSSocket.emit (events.js:182:13)
    at TLSSocket._finishInit (_tls_wrap.js:631:8) code: 'DEPTH_ZERO_SELF_SIGNED_CERT' }
```

> 自簽的憑證不給過，只能關掉。不然，就得自己實做，看request module能不能吃自簽憑證了

##### set_client_cerificate_error

tlsCert: 'user.crt',
tlsKey: 'user.key',

```bash
[2019-01-11T10:47:11.420] [ERROR] modules.consul - Error: error:0906D06C:PEM routines:PEM_read_bio:no start line
    at Object.createSecureContext (_tls_common.js:113:17)
    at Object.connect (_tls_wrap.js:1121:48)
    at Agent.createConnection (https.js:119:22)
    at Agent.createSocket (_http_agent.js:227:26)
    at Agent.addRequest (_http_agent.js:185:10)
    at new ClientRequest (_http_client.js:248:16)
    at Object.request (https.js:280:10)
    at Request.start (/home/alan/gitArea/bankcrawler/node_modules/request/request.js:751:32)
    at Request.end (/home/alan/gitArea/bankcrawler/node_modules/request/request.js:1511:10)
    at end (/home/alan/gitArea/bankcrawler/node_modules/request/request.js:564:14)
```

this error still not eliminate for now. if you get it right, I will be happy to update this doc.

### cluster_issue

- 一直出警告訊息：consul: error getting server health

有可能你的advertise ip沒有設定正確
https://github.com/hashicorp/consul/issues/4474

- server異常中斷，一直出討厭的警告訊息？

  > 正常解法就是，你先正常連上，然後關掉，或者下consul leave，就能漂亮解決問題。

```shell
consul leave
```

- 這個log還是會噴，少少的噴幾次

```
2019/01/11 03:09:23 [WARN] memberlist: Was able to connect to ui-agent but other probes failed, network may be misconfigured
```

> 這也有可能是同步的時候，網路稍稍有點不穩就會噴個幾下，然後穩了又不噴了這樣。
>
> 由於原因不明，又不影響目前作業，暫時忽略。

- 遭遇超煩的error console

```
2019/01/19 00:36:32 [DEBUG] autopilot: Failed to remove dead servers: too many dead servers: 1/1
```

> 這個沒意外是因為client/server沒有處理好造成的。
>
> 也或許和git2consul有關，暫時不明。但可以透過下列[解法](<https://learn.hashicorp.com/consul/day-2-operations/advanced-operations/autopilot#dead-server-cleanup>)暫時不讓它一直吵
>
> 因為root cause尚未清楚，暫無完整排除手段

```
root@20075ff762d7:/data# consul operator autopilot set-config -cleanup-dead-servers=false
```



### ACL_issue

- ACL說權限不夠？

```shell
consul: "Catalog.Register" RPC failed to server 10.62.58.30:8300: rpc error making call: Permission denied
```

> 上面這個錯的話，把service write權限給出去，就沒問題。

- 一直出的異常訊息

```shell
2019/01/09 07:13:08 [WARN] agent: Coordinate update blocked by ACLs
```

> Server那邊的設定，把master token多指定給default token即可消除此訊息。
>
> 如果擔心安全性，就要生一個權限比較小的agent token指給default token

- token不是uuid會被叫警告

  > 那你就用uuid吧

#### Agent_blocked_by_ACLs

- agent嘗試存取kv store又遭遇權限問題

```
2019/01/09 08:40:37 [ERR] consul: "Catalog.Register" RPC failed to server 10.62.58.30:8300: rpc er
ror making call: Permission denied
2019/01/09 08:40:37 [WARN] agent: Node info update blocked by ACLs
```

> agent token給了 node/service的write權限，就不會叫了。

```
node_prefix "" {
  policy = "write"
}
service_prefix "" {
  policy = "write"
}
```

- consul cli存取也有權限問題

```
consul members -token=7505efcb-ad02-49e3-9f8c-6d91fd5b7006
```



### git2consul

#### jsonArrayNotSupported

- git2conul不支援 json Array data, [ref](<https://github.com/breser/git2consul/issues/71>)

> 目前就是靠設計避開這個問題，如一律存字串(不使用json array value)並且搭配?recurse, ?key等方式，可以一次取得多個內容來應對。

#### file_not_found

- source_root undefined or kv file not found

undefined case

```bash
{"name":"git2consul","hostname":"20075ff762d7","pid":2729,"level":10,"msg":"branch.source_root undefined","time":"2019-01-18T03:00:12.828Z","v":0}
```

not found any files, skip add anything

```shell
{"name":"git2consul","hostname":"20075ff762d7","pid":2274,"level":10,"msg":"stdout:\nArmK8s/slave.json","time":"2019-01-18T02:42:09.619Z","v":0}
{"name":"git2consul","hostname":"20075ff762d7","pid":2274,"level":10,"msg":"Handling record ArmK8s/slave.json of type M","time":"2019-01-18T02:42:09.620Z","v":0}
(這邊缺了一大段東西！！！)
{"name":"git2consul","hostname":"20075ff762d7","pid":2274,"level":10,"msg":"Adding key crawler/bankcrawler/master.ref, value:\n30cc66f57d487326f4f7c3f5fe6a624ade854eef","time":"2019-01-18T02:42:09.620Z","v":0}
{"name":"git2consul","hostname":"20075ff762d7","pid":2274,"level":30,"msg":"Initialized branch master from bankcrawler","time":"2019-01-18T02:42:09.677Z","v":0}
```

solve

- check path right
- check /tmp/yourSettingName is newest

由於設定路徑錯誤必然會得找到不到檔案的結果，這點必須先排除。再來，路徑沒錯，但你可能是複製上一份檔案來改的，像這種情況就會發生 /tmp 路徑下同樣名稱的暫存設定檔吃到舊的，git2consul的設計上忽略了這一點，它會不砍舊檔直接取用，所以完全不符合工作預期，就會造成你的設定沒錯，但並不是吃你的設定，它跑得仍然是舊的設定，你必須手動把對應同名的資料夾給rm -rf掉，就能排除此問題。

#### Permission_denied

```shell
{"name":"git2consul","hostname":"20075ff762d7","pid":582,"level":50,"err":{"message":"Permission denied","name":"Error","stack":"Error: Permission denied\n    at IncomingMessage.<anonymous> (/usr/lib/node_modules/git2consul/node_modules/papi/lib/client.js:526:19)\n    at IncomingMessage.emit (events.js:187:15)\n    at endReadableNT (_stream_readable.js:1094:12)\n    at process._tickCallback (internal/process/next_tick.js:63:19)"},"msg":"Permission denied","time":"2019-01-09T07:08:43.940Z","v":0}
```

> 上面這案例是因為沒有給token，參考如下執行方式, [ref](<https://github.com/breser/git2consul#tokens>)

```shell
TOKEN=c1b02f68-4d8c-cec7-c49e-e75dcd83963b git2consul --config-file sharp_healthcheck/sharp_healthcheck.json -c sharp/git2consul/sharp_healthcheck
```

- git2consul權限問題

  - 如果你沒特別調什麼，沒意外default它需要存取 "git2consul/config" 這個位置，權限沒給就會出包

    參考以下這樣就ok

```
key_prefix "git2consul" {
  policy = "write"
}
key_prefix "crawler" {
  policy = "write"
}
```

> 當然，建議是直接換掉git2consul存config的位置，就好囉。
>
> 用-c的選項改變位置吧，可以避免衝突的！ [ref](https://github.com/breser/git2consul#alternate-config-locations)
>
> 路徑也要稍微設計過，通通丟到git2consul內（不要讓清單太長，然後又改不同名稱，可以多repo共存, 參考本文設置 [#git2consul](#git2consul)



如果上面的方式都還不能排除你的問題的話

｜乖乖把git2consul的log給開起來，然後改code，trace問題吧。check [#sample_config](#sample_config)