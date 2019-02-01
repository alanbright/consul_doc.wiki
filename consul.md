# Consul Document

## install

### ubuntu

| Step                   | Actions/Command                                              |
| ---------------------- | ------------------------------------------------------------ |
| download               | find execute file of your platform<br /><https://www.consul.io/downloads.html> |
| unzip                  | unzip consul_1.4.2_linux_amd64.zip                           |
| put it to proper place | mv consul /bin/                                              |
| check installation     | consul                                                       |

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

- HTTP API
- CLI

[jump example](#KV-Data)

[KV Data](https://learn.hashicorp.com/consul/getting-started/kv)

## How to Use

short talk before you start

> 玩過了 develop mode之後，你可能會擔心如果遭遇unexpected server down資料會消失的可怕情形。



## Advance

## git2consul

## FAQ

### consul persistence store setting

> 玩過了 develop mode之後，你可能會擔心如果遭遇unexpected server down資料會消失的可怕情形。

## reference

- #### [KV-Data](https://learn.hashicorp.com/consul/getting-started/kv)

- 12

  

## trouble shooting

