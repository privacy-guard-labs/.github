<p align="center">
  <img src="./assets/banner.png" alt="Privacy Guard - Local-first document and text redaction" width="100%">
</p>

<h1 align="center">Privacy Guard</h1>

<p align="center">
  <strong>Local-first document and text redaction.</strong>
  <br>
  Privacy Guard builds tools for detecting and redacting personally identifiable information before text or documents are shared with cloud AI services.
</p>

<p align="center">
  <a href="https://github.com/albidev/privacy-guard-core">Open source core</a> · <a href="https://privacy-guard-labs.github.io/privacy-guard-site/">Website</a>
</p>

---

## Focus

Privacy Guard is focused on local redaction infrastructure: a Rust detection and redaction core, a desktop-first product experience, and local automation surfaces for teams that need to prepare content before sending it to external AI tools.

The public open source surface is `privacy-guard-core`. The desktop app, CLI distribution, OPF sidecar packaging, and API product surfaces are part of the broader Privacy Guard product ecosystem and are not all published as open repositories.

## Product Capabilities

| Capability | What it provides |
| --- | --- |
| Open source core | Rust library for inference orchestration, deterministic recognizers, entity normalization, document redaction, and batch processing. |
| Desktop workspace | Local-first Tauri app for text/document redaction, entity review, settings, and export flows. |
| Local automation | CLI and optional local HTTP daemon workflows that route through the same redaction engine. |
| Document workflows | Support for text and common document formats including TXT, PDF, DOCX, XLSX, CSV, and Markdown. |
| Detection model layer | OPF-based token classification with deterministic recognizers and fallback patterns for structured identifiers. |
| Provider coverage | General PII via OpenAI Privacy Filter and Italy-specific categories through an Italian Privacy Filter provider. |

## How It Works

<p align="center">
  <img src="./assets/architecture.svg" alt="Privacy Guard architecture flow" width="100%">
</p>

Privacy Guard keeps the redaction pipeline local:

```text
Desktop workspace / CLI / local HTTP API
    -> Tauri IPC or Axum route
    -> privacy-guard-core
    -> OPF sidecar for token classification
    -> deterministic recognizers and fallback patterns
    -> redacted output
```

The core engine coordinates model output and deterministic recognizers, normalizes entities, resolves overlaps, applies the selected redaction policy, and returns redacted text or document results.

If the sidecar is unavailable or fails, Privacy Guard falls back to deterministic recognizers for common categories such as email, phone, IBAN, SSN, secrets, and business identifiers.

## Open Source

The current public repository is [`privacy-guard-core`](https://github.com/albidev/privacy-guard-core), the shared Rust library behind Privacy Guard's redaction pipeline.

It contains the engine-level pieces that are useful outside the product shell: inference request types, deterministic PII recognizers, entity normalization, redaction policies, document redaction utilities, and batch-processing primitives.

## Detection Coverage

Privacy Guard can detect core PII such as names, emails, phone numbers, addresses, dates of birth, account numbers, URLs, and secrets. It also includes deterministic categories such as IBAN, SSN, and business identifiers.

The Italian provider adds Italy-specific categories including fiscal codes, VAT IDs, identity documents, driving licenses, passports, health cards, legal case numbers, cadastral references, and legal parties.

## Principles

- Run redaction on the user's machine.
- Keep product workflows on a shared core engine.
- Combine model-based detection with deterministic recognizers.
- Treat document export, local history, daemon authentication, and file handling as explicit product decisions.
- Keep claims precise: Privacy Guard reduces sensitive data exposure before content is sent elsewhere; it does not replace a full security review.

## Website

The Privacy Guard landing page is live at [privacy-guard-labs.github.io/privacy-guard-site](https://privacy-guard-labs.github.io/privacy-guard-site/). Built with vanilla HTML, CSS, and JS — no framework, no bundler. It covers the product story, a live PII detection demo, redaction style comparisons, architecture overview, and download links for macOS and Windows.

Source: [`privacy-guard-site`](https://github.com/privacy-guard-labs/privacy-guard-site)

## Licensing

Licensing is handled per repository. The public `privacy-guard-core` workspace currently declares `Apache-2.0`; other Privacy Guard product surfaces may use separate terms.
