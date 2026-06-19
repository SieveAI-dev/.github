<h1 align="center">SieveAI.dev</h1>

<p align="center">
  Local-first guardrails for AI-assisted development.
</p>

Sieve helps developers inspect and control LLM traffic before it leaves the machine.
It is designed as a local security proxy that redacts secrets on outbound requests,
blocks dangerous tool calls on inbound responses, and fails closed when policy or
protocol expectations are not met.

## Projects

- [sieve](https://github.com/SieveAI-dev/sieve) - local LLM-traffic security proxy and policy engine.
- [sieve-gui-macos](https://github.com/SieveAI-dev/sieve-gui-macos) - native macOS menu-bar gatekeeper for the Sieve daemon.
- [sieve-web](https://github.com/SieveAI-dev/sieve-web) - bilingual website and documentation hub for [sieveai.dev](https://sieveai.dev).

## What We Care About

- Local-first security controls for AI coding workflows.
- Secret redaction before prompts, tool calls, and metadata leave the device.
- Human confirmation before irreversible or high-risk actions.
- Protocol-aware behavior with fail-closed defaults.
- Clear docs for developers who want inspectable, auditable AI guardrails.

## Status

Sieve is under active development. The core daemon, macOS UI, and public docs are
being built together so the product, policy model, and developer experience stay aligned.

---

Website: [sieveai.dev](https://sieveai.dev)
