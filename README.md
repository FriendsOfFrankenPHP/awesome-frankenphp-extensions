# Awesome FrankenPHP Extensions

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of PHP extensions written in Go for [FrankenPHP](https://frankenphp.dev/).

FrankenPHP lets you write PHP extensions in Go and integrate them into a custom FrankenPHP build. This list collects projects that use that approach.

> [!WARNING]
> Extensions are listed as is. They have not been tested before being added to this list: review each project, its maturity, and its license before using it, especially in production.

## Contents

1. [Awesome FrankenPHP Extensions](#awesome-frankenphp-extensions)
   1. [Contents](#contents)
   2. [AI and scripting](#ai-and-scripting)
   3. [Databases and storage](#databases-and-storage)
   4. [Developer tools](#developer-tools)
   5. [Messaging and real-time](#messaging-and-real-time)
   6. [Security](#security)
   7. [Resources](#resources)
   8. [Contributing](#contributing)

## AI and scripting

- [frankenphp-llm](https://github.com/martinsuchenak/frankenphp-llm) : runs local LLM inference from PHP with the `scriptling-llm-lib` engine and GGUF models.
- [frankenscriptling](https://github.com/paularlott/frankenscriptling) : exposes the Scriptling scripting language to PHP as a `Scriptling` class, with evaluation timeouts. Distributed as prebuilt Docker images.

## Databases and storage

- [franken-pdo](https://github.com/SpencerMalone/franken-pdo) : experimental PDO driver extension for FrankenPHP using Go's `database/sql`, with MySQL and SQLite support. **Not production ready.**
- [frankenphp-etcd](https://github.com/dunglas/frankenphp-etcd) : PHP extension that provides an etcd client using the official Go client. The project also serves as an example of a distributable PHP extension written in Go.
- [frankenphp-tiered-cache](https://github.com/b1tc0re/frankenphp-tiered-cache) : tiered cache extension with an in-process memory L1 and a shared Redis L2, plus a Laravel adapter. **Experimental:** API and configuration may change.

## Developer tools

- [exciplex](https://github.com/sandstorm/exciplex) : sampling profiler for PHP inside FrankenPHP, inspired by Excimer, with collapsed-stack output for continuous production profiling.
- [frankenphp-tailwind-merge](https://github.com/sctr/frankenphp-tailwind-merge) : Go-powered `tailwind_merge()` PHP function that resolves conflicting Tailwind CSS classes, with an in-memory LRU cache.
- [frankenphp-unleash](https://github.com/Iandenh/frankenphp-unleash) : Unleash feature-flag client built on the Unleash Go client, with named clients reused across requests.
- [php-go-qrcode](https://github.com/soyuka/php-go-qrcode) : `gen_qrcode()` PHP function that generates QR codes with Go.

## Messaging and real-time

- [frankenphp-grpc](https://github.com/dunglas/frankenphp-grpc) : PHP extension for running gRPC servers with the official Go library, with service handlers written in PHP, Go, or both. **Experimental:** not recommended for production use.
- [frankenphp-nats](https://github.com/abderrahimghazali/frankenphp-nats) : NATS client extension built on the official Go client, with persistent shared connections, pub/sub, request/reply, queue groups, headers, and TLS. JetStream and Key-Value support are planned.
- [frankenphp-queue](https://github.com/dunglas/frankenphp-queue) : in-process asynchronous queue extension for FrankenPHP, with support for Symfony Messenger and Laravel Queues. **Experimental:** not recommended for production use.
- [frankenphp-websocket](https://github.com/chapterjason/frankenphp-websocket) : Go extension that adds WebSocket support to PHP over HTTP/1.1, HTTP/2, and HTTP/3, with PHP workers handling events and support for clustered servers.
- [y-l-g/queue](https://github.com/y-l-g/queue) : Redis Streams-backed queue with Laravel and Symfony Messenger drivers, at-least-once delivery, retries, delayed jobs, and a failed-jobs stream.
- [y-l-g/websocket](https://github.com/y-l-g/websocket) : Reverb/Pusher-compatible WebSocket server embedded in FrankenPHP, with a Laravel broadcaster that publishes through native functions instead of HTTP.

## Security

- [haveibeenpwned](https://github.com/marco-montesines/haveibeenpwned) : Go client for the Have I Been Pwned API, also available as a FrankenPHP extension with native PHP functions for breach and pwned-password checks.

## Resources

- [Writing PHP extensions in Go](https://frankenphp.dev/docs/extensions/) : official FrankenPHP documentation.
- [FrankenPHP](https://github.com/php/frankenphp) : the application server for PHP.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.
