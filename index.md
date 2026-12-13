---
layout: default
title: Awesome FrankenPHP Extensions
---

# Awesome FrankenPHP Extensions

A curated list of PHP extensions written in Go for [FrankenPHP](https://frankenphp.dev/).

FrankenPHP lets you write PHP extensions in Go and integrate them into a custom FrankenPHP build. This site collects projects that use that approach.

## Databases and storage

- [franken-pdo](https://github.com/SpencerMalone/franken-pdo) — experimental PDO driver extension for FrankenPHP using Go's `database/sql`, with MySQL and SQLite support. **Not production ready.**
- [frankenphp-etcd](https://github.com/dunglas/frankenphp-etcd) — PHP extension that provides an etcd client using the official Go client. The project also serves as an example of a distributable PHP extension written in Go.

## Messaging and real-time

- [frankenphp-grpc](https://github.com/dunglas/frankenphp-grpc) — PHP extension for running gRPC servers with the official Go library, with service handlers written in PHP, Go, or both. **Experimental:** not recommended for production use.
- [frankenphp-queue](https://github.com/dunglas/frankenphp-queue) — in-process asynchronous queue extension for FrankenPHP, with support for Symfony Messenger and Laravel Queues. **Experimental:** not recommended for production use.
- [frankenphp-websocket](https://github.com/chapterjason/frankenphp-websocket) — Go extension that adds WebSocket support to PHP over HTTP/1.1, HTTP/2, and HTTP/3, with PHP workers handling events and support for clustered servers.

## Developer tools

- [frankenphp-tailwind-merge](https://github.com/sctr/frankenphp-tailwind-merge) — Go-powered `tailwind_merge()` PHP function that resolves conflicting Tailwind CSS classes, with an in-memory LRU cache.

## Security

- [haveibeenpwned](https://github.com/marco-montesines/haveibeenpwned) — Go client for the Have I Been Pwned API, also available as a FrankenPHP extension with native PHP functions for breach and pwned-password checks.

Have a project to add? [Contribute on GitHub](https://github.com/FriendsOfFrankenPHP/awesome-frankenphp-extensions/blob/main/CONTRIBUTING.md).

## Resources

- [Writing PHP extensions in Go](https://frankenphp.dev/docs/extensions/) — official documentation.
- [View this list on GitHub](https://github.com/FriendsOfFrankenPHP/awesome-frankenphp-extensions).
