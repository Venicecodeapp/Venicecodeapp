## venicode

**A coding agent that keeps its mask on.**

venicode reads your files, edits them and runs your tests, in a terminal or a desktop
window. It runs on [Venice AI](https://venice.ai) and always shows which privacy mask it
is wearing. When it cannot keep a privacy promise, it refuses instead of pretending.

| Mask | What it promises |
|---|---|
| `○ open` | Venice's ordinary service. Used only when you ask for it. |
| `◐ private` | Venice's no-retention models. The default. |
| `◑ tee` | Only models Venice's catalogue marks as running in a trusted execution environment. Attestation is not yet verified client-side. |
| `● sealed` | End-to-end encryption. Not built yet, so it is always refused, never faked. |

**Built so you can trust it with a real codebase:**
diff approval before every edit · a charter that decides what runs without asking ·
secrets never reach the model · no telemetry · MIT licensed

**Status:** in development. Everything works offline against a scripted model; the first
runs against the live Venice API are next.

[Repository](https://github.com/Venicecodeapp/venicode) ·
[Website](https://venicode.com) ·
[Report a security problem](https://github.com/Venicecodeapp/venicode/security/advisories/new)

<sub>An independent open-source project. Not made by, endorsed by or affiliated with Venice.ai.</sub>
