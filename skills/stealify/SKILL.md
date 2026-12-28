---
name: stealify
description: Author, verify, and ship zero-dependency Stealify / AwesomeOS capabilities in erasableSyntaxOnly TypeScript (.mts) and freestanding C11.
---

# Stealify / AwesomeOS Agent Skill

Write **zero-npm-dependency**, **`erasableSyntaxOnly: true` `.mts`**, and **freestanding C11** code that runs identically across Linux, Windows, Android (API 26+), WASM32, WebGPU, and UEFI GOP.

## Hard Rules (Never Break)
1. **No `node:fs` in runtime modules (`src/`).** Accept `StoragePort` instead. Only `storage-adapter-posix.mts`, `tools/`, `scripts/`, and `tests/` may touch `node:fs`.
2. **No `enums`, namespaces, or constructor parameter properties.** Use string-literal unions + `erasableSyntaxOnly: true`.
3. **Never mutate a ratified `abi8` hash on an `impl`-only bump.** Swapping backends (`graphite` | `ganesh` | `abi-shard`) keeps the same sealed ABI.
4. **Never return silent `null` for failures.** Throw named errors (`SkiaValidationError`, `SkiaDecodeError`, `SkiaGPUUnavailableError`, etc.).
5. **No `Math.random()` in tests/benchmarks.** Always pass an explicit deterministic `seed` (mulberry32 / LCG).
6. **Workflows:** Always use `actions/checkout@v7`, `actions/setup-node@v7`, `timeout-minutes: 15`, ms `[timing]` logs, and `include_macos: false` by default.

## 1. StoragePort (Replaces `node:fs`)
```ts
import { createMemoryStorageAdapter, createCasStorageAdapter } from './storage-port.mts';

const mem = createMemoryStorageAdapter();
const cas = createCasStorageAdapter(mem); // Web Crypto SHA-256 -> "sha256:<hex>"
const ref = await cas.put('ignored-key', new TextEncoder().encode('hello'));
const bytes = await cas.get(ref);
```
Available adapters: `mem`, `cas`, `http`, `git` (`awesome-os/universal-git/b8g-server`), `posix` (legacy disk bridge only).

## 2. Policy Admission (`policy-filter.mts`)
```ts
import { evaluatePolicyAdmission } from './policy-filter.mts';

const decision = evaluatePolicyAdmission(
  { requiredCaps: ['arena'], grantedCaps: ['arena'], seed: 42, metrics: { tempPd1: 35 } },
  { allowedCaps: ['arena'], requireDeterministicSeed: true, envelope: { tempPd1: { max: 70 } } },
);
if (!decision.allowed) throw new Error(`${decision.ruleId}: ${decision.reason}`);
```
Rule order: `trust-revoked` -> `policy-denied` -> `cap-missing` -> `seed-required` -> `envelope-exceeded` -> `allow`.

## 3. Load Prebuilt Capability (`schemaVersion: 3`)
```ts
import { loadCapability } from './load-capability.mts';

const loaded = await loadCapability(
  { id: 'io.github.awesome-os.cap-skia', abi: '4beeec2f', target: 'win32_x86_64' },
  { cas, localPrebuilt, fetchRegistryIndex, fetchBytes, checkPolicy },
);
// Resolves: cas -> local-prebuilt -> registry -> url; fails closed on SHA-256 mismatch.
```

## 4. Declarative Osmium UI & Radial Menu
```ts
import { RadialMenu, computeRadialSlice, Group, Circle, RoundedRect } from 'react-native-osmium';

const ITEMS = [
  { id: 'copy', label: 'Copy', color: '#38bdf8', shortcut: 'Ctrl+C' },
  { id: 'paste', label: 'Paste', color: '#34d399', shortcut: 'Ctrl+V' },
];
const menu = RadialMenu({
  id: 'ctx-wheel',
  cx: mouseX,
  cy: mouseY,
  centerLabel: 'ACTION',
  activeIndex: computeRadialSlice(mouseX, mouseY, cx, cy, ITEMS.length),
  items: ITEMS,
});
```

## 5. Deterministic Property Check (`verify.mts`)
```ts
import { forall } from './verify.mts';

const res = forall(
  { name: 'stride-aligned-64', seed: 1337, trials: 500 },
  (rng) => 1 + (rng.nextUint32() % 4096),
  (w) => (Math.ceil((w * 4) / 64) * 64) % 64 === 0,
);
if (!res.ok) throw new Error(`Counterexample: ${JSON.stringify(res.counterexample)}`);
```

## 6. Sub-Second Verification Gate
```bash
node tools/verify-all.mts --json
```
Runs `audit-fs-coupling --strict` (`coupled=0`), `check-determinism --check`, `check-graph-integrity --strict-islands --seal-check`, and `npm test` in one fast pass.

## Canonical One-Way Layering
`cap-dawn` (single shared `libwebgpu_dawn.so`) + `cap-skia` (`graphite` | `ganesh` | `abi-shard`) -> `react-native-ugdf` (`DrawCommand[]`, `boot_scene.h`) -> `react-native-osmium` (`Workspace`, `Window`, `Panel`, `Dock`, Wayland/X11/GOP adapters).
