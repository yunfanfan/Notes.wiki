git使用笔记

# Pull

[Git问题解决：warning: Pulling without specifying how to reconcile divergent branches is discouraged. ](https://blog.csdn.net/github_50517091/article/details/115628500)

若无特殊需求执行：

```bash
git config pull.rebase false
```

# Network

[Git报错解决：OpenSSL SSL_read: Connection was reset, errno 10054 错误解决](https://blog.csdn.net/weixin_43945983/article/details/110882074)

```bash
git config --global http.sslVerify "false"
```

