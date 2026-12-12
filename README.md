# Go Microservices

A small Go microservices project with two independent programs: a broker HTTP API and a server-rendered front end. The front end currently serves a demonstration page; the broker exposes a basic request endpoint and a health check.

## Repository layout

```text
.
├── README.md
├── broker-service/
│   ├── go.mod                 # Broker module and dependencies
│   └── cmd/api/
│       ├── main.go            # Starts the broker HTTP server
│       ├── routes.go          # HTTP routes, CORS, and health check
│       └── handler.go         # Broker response handler
└── front-end/
    ├── go.mod                 # Front-end Go module
    └── cmd/web/
        ├── main.go            # Starts the web server and renders pages
        └── templates/         # Go HTML layout, partials, and demo page
```

### Services

- **`broker-service`** is a Go HTTP API. Its `POST /` handler returns a JSON response, and its `/ping` heartbeat endpoint can be used to check that the server is reachable. The routes also configure CORS.
- **`front-end`** is a separate Go HTTP server. Its `GET /` route renders the demo page from the templates in `cmd/web/templates` using Go's `html/template` package. The page is currently a UI scaffold for experimenting with microservices.

## Prerequisites

- Go **1.21.1 or newer**. The broker module declares Go 1.21.1; the front end declares Go 1.18.
- Permission to bind to **port 80**, and port 80 must be available. On many systems, binding to a port below 1024 requires elevated privileges or a capability such as `CAP_NET_BIND_SERVICE`.
- The first run may need network access to download Go module dependencies.

## Run the services

Each service is a separate Go module. Start it from its own directory:

```sh
cd broker-service
go run ./cmd/api
```

The broker logs that it is starting on port 80 and is available at `http://localhost:80`.

In a second terminal, start the front end from the repository root:

```sh
cd front-end
go run ./cmd/web
```

The front end is also available at `http://localhost:80`.

**Port conflict:** both programs listen on port 80 by default, so they cannot run on the same host at the same time. Run only one at a time, use separate hosts, or change one service's listen port in its source before starting both.

## Broker API

The broker listens on port 80 and currently provides these endpoints:

| Method | Path | Description | Response |
| --- | --- | --- | --- |
| `POST` | `/` | Broker request endpoint | HTTP `202 Accepted`; JSON shown below |
| `GET` (or `HEAD`) | `/ping` | Heartbeat/health check | HTTP `200 OK` with a plain-text `.` body (`HEAD` has no response body) |

Example request:

```sh
curl -i -X POST http://localhost:80/
```

Example response:

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{
	"error": false,
	"message": "Hit the broker"
}
```

The optional `data` field is omitted because this response currently has no data. Check the heartbeat with:

```sh
curl -i http://localhost:80/ping
```

## Course

This project follows the [Working with Microservices in Go course](https://ibm-learning.udemy.com/course/working-with-microservices-in-go/).
