# Guestbook Example

This example demonstrates a simple guestbook application with Redis as the backend.

## Components

- **Redis Leader**: A single Redis instance that handles write operations
- **Redis Followers**: Read-only Redis replicas
- **Guestbook**: The frontend application

## Valkey Compatibility

Since [Valkey](https://valkey.io/) is a drop-in replacement for Redis and maintains API compatibility, 
you can use Valkey instead of Redis in this example by replacing the Redis Docker images with Valkey images:

```json
"image": "valkey/valkey:7.2"
```

instead of:

```json
"image": "docker.io/redis:6.0.5"
```

Cilium's Envoy proxy supports both Redis and Valkey through the same Redis protocol extensions.
