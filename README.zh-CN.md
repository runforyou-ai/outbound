# outbound

[English](README.md) | 简体中文

面向 Go 的连接层防 SSRF 原语，提供 `net.Dialer`、`http.Transport` 与 `http.Client`。

## 核心特性

- **公网地址强制校验**：在域名解析后、建立连接前通过 `net.Dialer.Control` 检查真实连接的 IP，借助 `code.dny.dev/ssrf` 拦截内网、回环、链路本地、运营商级 NAT（`100.64.0.0/10`）、组播、保留地址及 NAT64/6to4 内嵌 IPv4 等特殊地址。
- **防御 DNS 重绑定与重定向**：禁用环境代理（`Proxy = nil`），每次 HTTP 重定向跳转均对实际连接 IP 进行校验。
- **端口白名单**：默认仅允许 `80` 和 `443` 端口，可通过 `Options.Ports` 或 `Options.AnyPort` 自定义。
- **可组合传输层与拨号器**：`outbound.Transport(opts)` 可直接传入标准 `http.Client` 或 Laravel for Go 的 `httpclient.Transport(...)`；`outbound.Dialer(opts)` 适用于 WebSocket、gRPC 等非 HTTP 连接。

## 安装

```shell
go get github.com/runforyou-ai/outbound
```

## 使用示例

### 标准 `net/http`

```go
client := outbound.New(outbound.Options{Timeout: 10 * time.Second})

resp, err := client.Get("https://example.com/data.json")
if errors.Is(err, outbound.ErrForbidden) {
	// 目标地址被禁止访问（内网、回环或未允许的端口）。
}
```

### 配合 Laravel for Go (`go.laravel.com/httpclient`)

```go
safeClient := httpclient.Transport(outbound.Transport(outbound.Options{})).
	Retry(3, 200*time.Millisecond).
	RetryWhen(func(err error, _ int) bool {
		return !errors.Is(err, outbound.ErrForbidden)
	})
```
