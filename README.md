# outbound

English | [简体中文](README.zh-CN.md)

SSRF-safe outbound `http.Client` and idempotent retry `http.RoundTripper` for Go.

## Features

- **Public-only connection control**: `outbound.New` checks the resolved IP address right before `net.Dialer.Control` connects, blocking private, loopback, link-local, CGNAT (`100.64.0.0/10`), multicast, reserved, and NAT64/6to4 embedded IPv4 ranges via `code.dny.dev/ssrf`.
- **Redirect & DNS rebinding protection**: every hop in HTTP redirects is validated against the actual dialed IP.
- **Port restriction**: allows ports `80` and `443` by default, configurable via `Options.Ports`.
- **Idempotent retry transport**: `outbound.Retry` retries safe methods (`GET`, `HEAD`, `OPTIONS`, `TRACE`, `PUT`, `DELETE`, or requests carrying `Idempotency-Key` / `X-Idempotency-Key`) on connection failures or `429`/`502`/`503`/`504`, honoring `Retry-After` and request context deadlines.
- **Test helper (`outboundtest`)**: in-memory fake `http.RoundTripper` (`outboundtest.Client` / `outboundtest.Transport`) for unit testing outbound HTTP callers without opening sockets.

## Installation

```shell
go get github.com/runforyou-ai/outbound
```

## Usage

```go
client := outbound.New(outbound.Options{Timeout: 10 * time.Second})
client.Transport = outbound.Retry(client.Transport, outbound.RetryOptions{})

resp, err := client.Get("https://example.com/data.json")
if errors.Is(err, outbound.ErrForbidden) {
	// Target resolved to a forbidden or non-public address.
}
```
