# outbound

[English](README.md) | 简体中文

面向 Go 的防 SSRF 公网 `http.Client` 与幂等重试传输层库。

## 核心特性

- **公网地址强制校验**：`outbound.New` 在域名解析后、建立连接前通过 `net.Dialer.Control` 检查真实连接的 IP，借助 `code.dny.dev/ssrf` 拦截内网、回环、链路本地、运营商级 NAT（`100.64.0.0/10`）、组播、保留地址及 NAT64/6to4 内嵌 IPv4 等特殊地址。
- **防御 DNS 重绑定与重定向**：每次 HTTP 重定向跳转均对实际连接 IP 进行校验。
- **端口白名单**：默认仅允许 `80` 和 `443` 端口，可通过 `Options.Ports` 自定义。
- **幂等重试传输层**：`outbound.Retry` 针对安全方法（`GET`、`HEAD`、`OPTIONS`、`TRACE`、`PUT`、`DELETE` 或带 `Idempotency-Key` / `X-Idempotency-Key` 请求头的请求）在连接失败或返回 `429`、`502`、`503`、`504` 时按退避策略重试，支持 `Retry-After` 并受请求 `context` 截止时间约束。
- **零网络测试辅助包（`outboundtest`）**：提供内存桩传输层 `outboundtest.Client` / `outboundtest.Transport`，无需监听端口即可编写单元测试。

## 安装

```shell
go get github.com/runforyou-ai/outbound
```

## 使用示例

```go
client := outbound.New(outbound.Options{Timeout: 10 * time.Second})
client.Transport = outbound.Retry(client.Transport, outbound.RetryOptions{})

resp, err := client.Get("https://example.com/data.json")
if errors.Is(err, outbound.ErrForbidden) {
	// 目标地址被禁止访问（内网、回环或未允许的端口）。
}
```
