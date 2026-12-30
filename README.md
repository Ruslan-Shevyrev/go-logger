# go-logger

[Читать на русском](README.ru.md)

Go module for sending application logs to Grafana Loki over HTTP.

## Install

Requires Go 1.21 or later.

```sh
go get github.com/Ruslan-Shevyrev/go-logger@main
```

## Quick start

Pass the full Loki push URL and your service name to `logger.New`.

```go
package main

import "github.com/Ruslan-Shevyrev/go-logger"

func main() {
	log := logger.New("http://localhost:3100/loki/api/v1/push", "orders")
	log.Info("Service started")
}
```

## Log levels

Use `Debug`, `Info`, `Warning`, or `Error` to send a message. Each call sends one HTTP POST and waits for Loki's response.

Each entry includes a timestamp and the labels `job` (your service name), `app="microservices"`, `level`, and `level_number`. For the example above, use `{job="orders", level="INFO"}` to find the entry in Loki.

## Author

<a href="https://github.com/Ruslan-Shevyrev">
	<img src="https://github.com/Ruslan-Shevyrev/ruslan-shevyrev/blob/main/logo/ruslan-shevyrev-logo-signature-transparent.svg" width="260" alt="Ruslan Shevyrev on GitHub">
</a>
