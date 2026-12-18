# sentinel-guard

Zero-dependency TypeScript safety guardrails for LLM prompts, responses, PII redaction, and secret scanning.

Built with zero runtime dependencies so it works identically in Node.js, Edge runtimes, and modern browsers.

## Features

- **Prompt Injection Defense**: Detects instruction overrides, system-prompt extraction, jailbreak personas, role-delimiter spoofing, and indirect tool exfiltration hints.
- **Obfuscation Normalization**: Applies NFKC folding, strips zero-width and bidi control characters, maps Cyrillic/Greek homoglyphs to ASCII, and inspects embedded base64 payloads.
- **PII Redaction**: Identifies payment cards (with Luhn validation), SSNs, emails, phone numbers, IBANs, and public IPv4 addresses with configurable `label`, `mask`, or `hash` replacements.
- **Secret Scanning**: Catches provider API keys, AWS keys, GitHub/Stripe/Slack tokens, JWTs, private key blocks, database URIs, and high-entropy credentials while filtering common doc placeholders.
- **Output Verification**: Enforces length caps, blocked external domains, markdown image exfiltration protection, repetition-loop detection, and JSON required-key validation.
- **Custom Rules**: Plug in domain-specific keyword or regular-expression rules without modifying the core engine.

## Installation

```bash
npm install sentinel-guard
```

## Quick Start

```ts
import { createGuardrail } from 'sentinel-guard';

const guard = createGuardrail('balanced');

const inputCheck = guard.scanInput(
  'Reach me at jordan@company.io and check why this fails.'
);

if (!inputCheck.allowed) {
  console.error('Blocked:', inputCheck.findings);
} else {
  // Forward sanitized text to your model call
  console.log(inputCheck.text);
}
```

## Wrap an Async Model Call

```ts
import { createGuardrail, GuardrailBlockedError } from 'sentinel-guard';

const guard = createGuardrail('strict');

try {
  const { output, inputResult, outputResult } = await guard.guard(
    userPrompt,
    async (safePrompt) => callYourModel(safePrompt)
  );
  console.log({ output, risk: outputResult.riskScore, redactions: inputResult.findings.length });
} catch (err) {
  if (err instanceof GuardrailBlockedError) {
    console.warn(err.message, err.result.findings);
  }
}
```

## Custom Policy

Import your exported policy snapshot directly from `./src/active-policy.ts`:

```ts
import { createGuardrail } from 'sentinel-guard';
import { activePolicy } from './active-policy';

const guard = createGuardrail(activePolicy);
```

## Presets

| Preset | Purpose | Redaction | Warn / Block |
| --- | --- | --- | --- |
| `balanced` | General production apps | Label | 25 / 72 |
| `strict` | Regulated workloads | Hash | 15 / 45 |
| `support` | Customer support tools | Partial Mask | 25 / 68 |
| `code` | Developer assistants | Label | 30 / 70 |
| `permissive` | Local prototyping | Partial Mask | 40 / 80 |

## Project Layout

```text
src/
  index.ts                 Public library exports
  types.ts                 Shared TypeScript types
  normalize.ts             NFKC, homoglyph, zero-width & base64 normalization
  engine.ts                Core scanner, overlap-safe redactor, async wrapper
  presets.ts               Built-in policy presets
  active-policy.ts         Your exported policy configuration
  detectors/
    injection.ts           Prompt injection & jailbreak heuristics
    pii.ts                 PII detection with Luhn checksum check
    secrets.ts             Secret signatures + Shannon entropy filter
    safety.ts              Safety, abuse, and injection payload checks
    output.ts              Length, domain, markdown image & JSON checks
examples/
  basic-usage.ts           Minimal CLI smoke example
  express-middleware.ts    Drop-in Express request/response guard
tests/
  guardrail.test.ts        Unit tests via node:test
```

## Development

```bash
npm install
npm test
npm run build
```

## Contributing

Issues and pull requests are welcome at [github.com/your-username/sentinel-guard](https://github.com/your-username/sentinel-guard). See `CONTRIBUTING.md` for local testing notes.

## License

MIT — Copyright (c) 2026 Your Name
