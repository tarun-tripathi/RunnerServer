# RunnerServer

A lightweight multithreaded HTTP server written in plain Java, with no frameworks. It was built to understand how web servers work underneath: sockets, request parsing, thread pools and response handling.

## Features

- Serves static files from the `www/` folder (`GET`)
- Handles `POST` requests; the `/echo` endpoint returns the parsed request body
- Fixed thread pool, so several clients are served at the same time
- Returns correct status codes: `200`, `403` (path traversal blocked), `404`, `405` (other methods)
- Logs every request (time, client IP, method, path, status code) to `server.log`

## Requirements

Java 11 or newer. No other dependencies.

## Run it

```bash
javac RunnerServer.java
java RunnerServer 8080 8      # port 8080, 8 worker threads
```

Both arguments are optional (defaults: port `8080`, `8` threads). Then open <http://localhost:8080/>.

## Try the endpoints

```bash
curl -i http://localhost:8080/                      # index page
curl -i http://localhost:8080/missing.html          # 404
curl -i -X POST -d "name=Tarun" http://localhost:8080/echo
curl -i -X DELETE http://localhost:8080/            # 405
```

You can also open `echo.html` in the browser to send a POST from a form.

## Project structure

```
RunnerServer.java    server implementation
www/
├── index.html       home page
└── echo.html        form that posts to /echo
server.log           created on first run (ignored by git)
```

## How it works

1. The main thread accepts client connections on a `ServerSocket`.
2. Each connection is handed to a worker from a fixed `ExecutorService` pool.
3. The worker parses the request line and headers, then routes by method and path.
4. Requested paths are normalised and must stay inside `www/`, which blocks `../` traversal.
5. The result is written back as an HTTP response and logged.

## Possible improvements

- HTTPS support
- Keep-alive connections
- Configurable document root
