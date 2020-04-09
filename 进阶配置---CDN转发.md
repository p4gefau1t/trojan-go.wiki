Trojan-Go支持使用TLS+Websocket承载Trojan协议，使得利用CDN进行流量中转成为可能。

服务器和客户端配置文件中同时添加websocket选项，并将其```enabled```字段设置为true即可启用Websocket支持

```
"websocket": {
    "enabled": true,
    "path": "/im_a_url_path",
    "hostname": "www.your_awesome_domain_name.com"
}
```

客户端```hostname```填写你的域名，为了使CDN转发你的流量。如果留空，将会使用```remote_addr```填充；服务端可以省略```hostname```。```path```指的是websocket所在的URL路径，必须以斜杠("/")开始。内容无特别要求，满足URL基本格式即可，但要保证客户端和服务端的path内容一致。```path```应当选择较长的字符串，以避免遭到主动检测。

服务器开启Websocket支持后可以同时支持Websocket和一般Trojan流量，未配置Websocket选项的客户端依然可以正常使用。

由于原版Trojan并不支持Websocket，因此，虽然开启了Websocket支持的服务端可以兼容原版Trojan客户端，但是如果要使用Websocket承载流量进行CDN中转等，请确保双方都使用Trojan-Go。