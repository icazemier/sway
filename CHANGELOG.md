## 2.5.2-beta.5

### Patch Changes

- 82947fc: chore(deps): dependency updates eslint-config-prettier ^10.2.0->^10.3.0

  Applied and verified by the Hatchet dependency-update flow.

## 2.5.2-beta.4

### Patch Changes

- cc0d277: chore(deps): dependency updates typescript-eslint ^8.77.0->^8.79.0

  Applied and verified by the Hatchet dependency-update flow.

## 2.5.2-beta.3

### Patch Changes

- 3b42ea1: chore(deps): dependency updates typescript-eslint ^8.76.0->^8.77.0

  Applied and verified by the Hatchet dependency-update flow.

## 2.5.2-beta.2

### Patch Changes

- f776d26: fix(security): security fixes semver 7.8.5->7.8.6

  Applied and verified by the Hatchet security flow.

## 2.5.2-beta.1

### Patch Changes

- c9d2676: chore(deps): dependency updates typescript-eslint ^8.75.0->^8.76.0

  Applied and verified by the Hatchet dependency-update flow.

## 2.5.2-beta.0

### Patch Changes

- c92403c: chore(deps): dependency updates @changesets/cli ^3.1.0->^3.2.0

  Applied and verified by the Hatchet dependency-update flow.

## 2.5.1

### Patch Changes

- 38ec8ec: chore(deps): dependency updates eslint-config-prettier ^10.1.9->^10.2.0

  Applied and verified by the Hatchet dependency-update flow.

- 8d4319d: chore(deps): dependency updates @types/node ^26.6.11->^26.6.12

  Applied and verified by the Hatchet dependency-update flow.

- c44b488: chore(deps): dependency updates eslint ^10.16.0->^10.17.0

  Applied and verified by the Hatchet dependency-update flow.

## 2.5.1-beta.2

### Patch Changes

- c44b488: chore(deps): dependency updates eslint ^10.16.0->^10.17.0

  Applied and verified by the Hatchet dependency-update flow.

## 2.5.1-beta.1

### Patch Changes

- 8d4319d: chore(deps): dependency updates @types/node ^26.6.11->^26.6.12

  Applied and verified by the Hatchet dependency-update flow.

## 2.5.1-beta.0

### Patch Changes

- 38ec8ec: chore(deps): dependency updates eslint-config-prettier ^10.1.9->^10.2.0

  Applied and verified by the Hatchet dependency-update flow.

## 2.5.0

### Minor Changes

- ce23d9a: chore(deps): dependency updates jsr 0.14.3->^0.16.1, typescript-eslint ^8.74.0->^8.75.0

  Applied and verified by the Hatchet dependency-update flow.

## 2.5.0-beta.0

### Minor Changes

- ce23d9a: chore(deps): dependency updates jsr 0.14.3->^0.16.1, typescript-eslint ^8.74.0->^8.75.0

  Applied and verified by the Hatchet dependency-update flow.

## 2.4.1

### Patch Changes

- 99b0b06: fix(security): security fixes cross-spawn 7.0.6->7.1.0, minimatch 11.0.5->11.0.8

  Applied and verified by the Hatchet security flow.

## 2.4.1-beta.0

### Patch Changes

- 99b0b06: fix(security): security fixes cross-spawn 7.0.6->7.1.0, minimatch 11.0.5->11.0.8

  Applied and verified by the Hatchet security flow.

## 2.4.0

### Minor Changes

- 355edc7: chore(deps): dependency updates @changesets/cli ^3.0.3->^3.1.0, @types/node ^26.6.6->^26.6.11, @vitest/coverage-v8 ^5.1.0->^5.1.2, eslint ^10.14.0->^10.16.0, eslint-config-prettier ^10.1.8->^10.1.9, typescript-eslint ^8.72.1->^8.74.0, vitest ^5.1.0->^5.1.2

  Applied and verified by the Hatchet dependency-update flow.

## 2.4.0-beta.0

### Minor Changes

- 355edc7: chore(deps): dependency updates @changesets/cli ^3.0.3->^3.1.0, @types/node ^26.6.6->^26.6.11, @vitest/coverage-v8 ^5.1.0->^5.1.2, eslint ^10.14.0->^10.16.0, eslint-config-prettier ^10.1.8->^10.1.9, typescript-eslint ^8.72.1->^8.74.0, vitest ^5.1.0->^5.1.2

  Applied and verified by the Hatchet dependency-update flow.

## 2.3.1

### Patch Changes

- 3437441: Promote the 2.3.1 beta line to stable. `2.3.1-beta.0` shipped the devDependency updates (vitest 5.1, eslint 10.14, typescript 6.0.3, @types/node 26, typedoc 0.28.20, typescript-eslint 8.72.1) and the minimatch override fixing CVE-2026-118764 (GHSA-g3hv-75wg-m249); npm audit is clean. No runtime dependencies are affected. This changeset graduates the line to `2.3.1` on `latest` via the `development → main` promotion.
- 66f5fa5: Update all devDependencies to their latest versions (vitest + @vitest/coverage-v8 5.1.0, eslint 10.14.0, typescript 6.0.3, typescript-eslint 8.72.1, typedoc 0.28.20, @types/node 26.6.6, eslint-plugin-prettier 5.5.7) and add an npm override pinning transitive minimatch to ^11.0.1, fixing CVE-2026-118764 / GHSA-g3hv-75wg-m249 (globparts amplification DoS). `npm audit` is now clean (0 vulnerabilities). No runtime dependencies are affected; sway still ships zero runtime deps. TypeScript stays on 6.x because typedoc 0.28.x and typescript-eslint 8.x do not support TS 7 yet.

## 2.3.1-beta.1

### Patch Changes

- 3437441: Promote the 2.3.1 beta line to stable. `2.3.1-beta.0` shipped the devDependency updates (vitest 5.1, eslint 10.14, typescript 6.0.3, @types/node 26, typedoc 0.28.20, typescript-eslint 8.72.1) and the minimatch override fixing CVE-2026-118764 (GHSA-g3hv-75wg-m249); npm audit is clean. No runtime dependencies are affected. This changeset graduates the line to `2.3.1` on `latest` via the `development → main` promotion.

## 2.3.1-beta.0

### Patch Changes

- 66f5fa5: Update all devDependencies to their latest versions (vitest + @vitest/coverage-v8 5.1.0, eslint 10.14.0, typescript 6.0.3, typescript-eslint 8.72.1, typedoc 0.28.20, @types/node 26.6.6, eslint-plugin-prettier 5.5.7) and add an npm override pinning transitive minimatch to ^11.0.1, fixing CVE-2026-118764 / GHSA-g3hv-75wg-m249 (globparts amplification DoS). `npm audit` is now clean (0 vulnerabilities). No runtime dependencies are affected; sway still ships zero runtime deps. TypeScript stays on 6.x because typedoc 0.28.x and typescript-eslint 8.x do not support TS 7 yet.

## 2.3.0

### Minor Changes

- 4a42941: Rebuild the adaptive controller faithful to Netflix's `VegasLimit`. The latency-based controller now:

  - Detects queuing via `queueSize = ceil(concurrency × (1 − minLatency / latencyEma))` with proportional decision bands, so it settles near a resource's true capacity instead of climbing to `maxConcurrency` on queuing resources.
  - Uses a recoverable low-percentile baseline (P25 of a rolling window) that stays exact on deterministic resources but recovers after overshoot spikes on jittery ones — fixing a collapse-to-1 regression on noisy/contended resources.
  - Adds a jitter dead-zone so measurement noise is not read as queuing.

  Adds a new `probeMultiplier` option to control how often the no-load baseline is refreshed (default `30`), and exports the `Sway` type (the augmented `sway` function with its `allSettled` and `map` variants).

### Patch Changes

- 405d0d9: Security: update @changesets/cli and vitest to address supply chain vulnerabilities
- ae9cda9: Promote the 2.3.0 beta line to stable. The VegasLimit controller rebuild (queue-size estimation, recoverable P25 baseline, jitter dead-zone) shipped as `2.3.0-beta.1`; this changeset graduates it to `2.3.0` on `latest` via the `development → main` promotion.

## 2.3.0-beta.2

### Patch Changes

- ae9cda9: Promote the 2.3.0 beta line to stable. The VegasLimit controller rebuild (queue-size estimation, recoverable P25 baseline, jitter dead-zone) shipped as `2.3.0-beta.1`; this changeset graduates it to `2.3.0` on `latest` via the `development → main` promotion.

## 2.3.0-beta.1

### Minor Changes

- 4a42941: Rebuild the adaptive controller faithful to Netflix's `VegasLimit`. The latency-based controller now:

  - Detects queuing via `queueSize = ceil(concurrency × (1 − minLatency / latencyEma))` with proportional decision bands, so it settles near a resource's true capacity instead of climbing to `maxConcurrency` on queuing resources.
  - Uses a recoverable low-percentile baseline (P25 of a rolling window) that stays exact on deterministic resources but recovers after overshoot spikes on jittery ones — fixing a collapse-to-1 regression on noisy/contended resources.
  - Adds a jitter dead-zone so measurement noise is not read as queuing.

  Adds a new `probeMultiplier` option to control how often the no-load baseline is refreshed (default `30`), and exports the `Sway` type (the augmented `sway` function with its `allSettled` and `map` variants).

## 2.2.1

### Patch Changes

- 405d0d9: Security: update @changesets/cli and vitest to address supply chain vulnerabilities

## 2.2.1-beta.0

### Patch Changes

- Security: update @changesets/cli and vitest to address supply chain vulnerabilities

## 2.2.0

### Minor Changes

- fc50c69: Validate controller options at runtime instead of trusting the type signature. `maxConcurrency`, `minConcurrency`, `initialConcurrency` and `probeInterval` must be positive safe integers, `smoothingFactor` must be greater than 0 and at most 1, and a minimum above the maximum is rejected. Each throws a `RangeError` naming the offending option and value.

  Values that are outside these ranges were previously coerced or propagated silently — a non-finite bound could reach the scheduler and stall it. Callers passing such values now get an error at construction. A valid `initialConcurrency` outside the concurrency bounds is still clamped into range.

### Patch Changes

- 329fb52: Fix a hang when tasks complete in 0ms. A zero latency baseline and a zero EMA made the controller's gradient `0/0`, and the resulting `NaN` survived clamping and closed the scheduler's concurrency gate permanently, so the returned promise never settled.
- 0a9c5d6: Fix `require('@icazemier/sway')` throwing `Cannot use import statement outside a module`. The CommonJS build was emitted as ESM and labelled as CommonJS, so every CJS consumer failed at load time.

  The published tarball no longer carries the internal profiling script, `exports` declares explicit `types` conditions for both module systems, and the JSR package ships only its sources instead of the whole repository.

## 2.2.0-beta.0

### Minor Changes

- fc50c69: Validate controller options at runtime instead of trusting the type signature. `maxConcurrency`, `minConcurrency`, `initialConcurrency` and `probeInterval` must be positive safe integers, `smoothingFactor` must be greater than 0 and at most 1, and a minimum above the maximum is rejected. Each throws a `RangeError` naming the offending option and value.

  Values that are outside these ranges were previously coerced or propagated silently — a non-finite bound could reach the scheduler and stall it. Callers passing such values now get an error at construction. A valid `initialConcurrency` outside the concurrency bounds is still clamped into range.

### Patch Changes

- 329fb52: Fix a hang when tasks complete in 0ms. A zero latency baseline and a zero EMA made the controller's gradient `0/0`, and the resulting `NaN` survived clamping and closed the scheduler's concurrency gate permanently, so the returned promise never settled.
- 0a9c5d6: Fix `require('@icazemier/sway')` throwing `Cannot use import statement outside a module`. The CommonJS build was emitted as ESM and labelled as CommonJS, so every CJS consumer failed at load time.

  The published tarball no longer carries the internal profiling script, `exports` declares explicit `types` conditions for both module systems, and the JSR package ships only its sources instead of the whole repository.
