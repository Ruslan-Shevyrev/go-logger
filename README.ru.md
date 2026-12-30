# go-logger

[Read in English](README.md)

Модуль Go для отправки логов приложения в Grafana Loki по HTTP.

## Установка

Требуется Go 1.21 или новее.

```sh
go get github.com/Ruslan-Shevyrev/go-logger@main
```

## Быстрый старт

Передай в `logger.New` полный URL для отправки логов в Loki и имя сервиса.

```go
package main

import "github.com/Ruslan-Shevyrev/go-logger"

func main() {
	log := logger.New("http://localhost:3100/loki/api/v1/push", "orders")
	log.Info("Service started")
}
```

## Уровни логирования

Для отправки сообщений используй методы `Debug`, `Info`, `Warning` и `Error`. Каждый вызов отправляет один HTTP POST и ждёт ответа Loki.

Каждая запись содержит метку времени и метки `job` (имя сервиса), `app="microservices"`, `level` и `level_number`. Чтобы найти запись из примера в Loki, используй запрос `{job="orders", level="INFO"}`.

## Author

<a href="https://github.com/Ruslan-Shevyrev">
	<img src="https://github.com/Ruslan-Shevyrev/ruslan-shevyrev/blob/main/logo/ruslan-shevyrev-logo-signature-transparent.svg" width="260" alt="Ruslan Shevyrev on GitHub">
</a>
