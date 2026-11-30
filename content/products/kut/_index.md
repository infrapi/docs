---
title: Kut
layout: product
product: kut
description: Kut gives your own platform services the same URL layout, authentication, contract enforcement, errors and observability as Kayra and tofu-api — so every API on the platform behaves the same way.
headline: The Go foundation of every InfraPI service.
start: getting-started

problems:
  - Each internal service picks its own routing, error format, auth, metrics and config conventions.
  - Callers have to learn each API's quirks; operators run each service differently.
  - The same plumbing is rewritten, and re-reviewed, in every new service.

features:
  - title: One URL layout
    text: "`/apis/{name}.{domain}/{version}/namespaces/{namespace}/{resource}`, shared by server, client and auth."
  - title: Server, pre-wired
    text: A gin engine with CORS, trusted proxies, Prometheus metrics, tracing and OpenAPI contracts enforced on every request.
  - title: Errors that help
    text: RFC 9457 problems with a stable code, a cause, a remediation hint and an explicit retryable flag.
  - title: Batteries for infra
    text: Vault (AppRole, KV v2, PKI), OTLP tracing, systemd socket activation, and the OpenTofu engine behind tofu-api.

facts:
  - k: Requires
    v: Go 1.27.4 or later
  - k: Install
    v: "`go get github.com/infrapi/kut@v0.1.0`"

cascade:
  - target:
      path: "{/products/kut/docs,/products/kut/docs/**}"
    layout: docs
    product: kut
---

## Named after kut

In Turkic belief, kut (Old Turkic 𐰴𐰆𐱃, "blessing", "fortune") is the force
that gives a body its life and ties it to the heavens; the khagans held it as
the sign of their mandate to rule. Kut is that force for your services: each
one gets its life from it, its settings, endpoints, contract and errors, and,
through its auth, the mandate Kayra gives each call.
