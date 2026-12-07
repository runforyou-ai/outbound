# outbound

English | [简体中文](README.zh-CN.md)

SSRF-safe `net.Dialer`, `http.Transport`, and `http.Client` primitives for Go.

## Features

- **Public-only connection control**: validates the resolved IP address right before `net.Dialer.Control` connects, blocking private, loopback, link-local, CGNAT (`100.64.0.0/10`), multicast, reserved, and NAT64/6to4 embedded IPv4 ranges via `code.dny.dev/ssrf`.
- **Redirect & DNS rebinding protection**: disables environment proxies (`Proxy = nil`) and checks every dialed hop across redirects.
- **Port restriction**: allows ports `80` and `443` by default, configurable via `Options.Ports` or `Options.AnyPort`.
- **Composable transport & dialer**: `outbound.Transport(opts)` plugs directly into `net/http.Client` or Laravel for Go's `httpclient.Transport(...)`, and `outbound.Dialer(opts)` works for WebSocket/gRPC connections.

## Installation

```shell
go get github.com/runforyou-ai/outbound
```

## Usage

### Standard `net/http`

```go
client := outbound.New(outbound.Options{Timeout: 10 * time.Second})

resp, err := client.Get("https://example.com/data.json")
if errors.Is(err, outbound.ErrForbidden) {
	// Target resolved to a forbidden or non-public address.
}
```

### With Laravel for Go (`go.laravel.com/httpclient`)

```go
safeClient := httpclient.Transport(outbound.Transport(outbound.Options{})).
	Retry(3, 200*time.Millisecond).
	RetryWhen(func(err error, _ int) bool {
		return !errors.Is(err, outbound.ErrForbidden)
	})
```
