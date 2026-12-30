# rigpilot-lite-blood

A stripped-down, zero-auth, zero-database local LM Studio chat wrapper written in the [Blood](https://github.com/anomalyco/blood) programming language (`v0.0.28`).

> [!WARNING]
> **Pre-Alpha & Security Notice**
> - **Blood is early pre-alpha (`0.x`)**: syntax, stdlib, and package APIs change frequently with no backward-compatibility guarantees before 1.0, and the ownership checker has known gaps.
> - **Unaudited native crypto/TLS & zero auth**: Blood's pure-Blood TLS/crypto layers are unaudited, and this project intentionally includes **no authentication**, **no database**, and **no local PC/file/shell tools**.
> - **Bind localhost only**: `rigpilot-lite-blood` binds strictly to `127.0.0.1` with `tls.Disabled`. If you ever want remote access, keep it bound to loopback and put **Cloudflare Tunnel + Cloudflare Access**, **Caddy**, or **Tailscale** in front of it.
> - **Experimental Windows support**: Blood on Windows 10/11 x86-64 is experimental and requires Clang 16+, `lld-link`, MSVC Build Tools, and the Windows SDK. Linux x86-64/arm64 and Apple Silicon macOS are the smoothest targets right now.

---

## What It Does

- Connects to any OpenAI-compatible local LM Studio endpoint (default `http://127.0.0.1:1234`, configurable via `LM_STUDIO_URL`).
- Serves a single-page dark-glass HTML/CSS/JS chat UI on `GET /`:
  - Live model selector dropdown populated from `/api/models`
  - Conversation history kept strictly in browser memory (with a **Clear** button)
  - `Enter` inserts a new line; `Ctrl+Enter` / `Cmd+Enter` or the `↑` button sends
- Exposes three minimal JSON endpoints:
  - `GET /api/health` — checks whether LM Studio responds to `/v1/models`
  - `GET /api/models` — proxies `GET /v1/models` and filters out embedding models
  - `POST /api/chat` — proxies `POST /v1/chat/completions`
- Compiles to a small (~1.5 MB) native binary with no runtime interpreter.

---

## Blood Typed Effects Showcase (`needs` / `fails` / `provide`)

Every external dependency in `rigpilot-lite-blood` is declared explicitly in function signatures:

- `load_config() -> Config needs { std.sys.Env }`
- `fetch_models(base_url: str) -> Vec<str> needs { http.Client } fails { UpstreamError }`
- `proxy_chat(base_url: str, move req: ChatRequest) -> ChatResponse needs { http.Client } fails { UpstreamError }`
- `layer App.RigPilotLite(base_url: str): http.App needs { http.Client }`

At runtime, `main()` wires `http.ClientFetch` (with `allow_http: true, allow_private_ips: true` for loopback LM Studio) and `tls.Disabled`. In [`rigpilot_tests.blood`](rigpilot_tests.blood), tests swap in `http.Client.Stub` and a `MockEnv` layer via `provide { ... }` so the entire test suite runs deterministically with **zero live network calls**.

---

## Quick Start

### 1. Install Blood (`v0.0.28`)
Requires **Clang 16+** on Linux (or Xcode Command Line Tools on macOS):

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

### 2. Clone, Check, Test & Lint
```sh
git clone https://github.com/Cloutchann/rigpilot-lite-blood.git
cd rigpilot-lite-blood

blood check
blood test
blood lint
```

### 3. Run Against Local LM Studio
Start LM Studio's local server on `http://127.0.0.1:1234` with a chat model loaded, then run:

```sh
# Defaults: LM_STUDIO_URL=http://127.0.0.1:1234, PORT=5050
blood run

# Or with a custom upstream / port:
LM_STUDIO_URL=http://127.0.0.1:1234 PORT=8080 blood run
```

Open `http://127.0.0.1:5050/` in your browser.

### 4. Build a Standalone Binary
```sh
blood build -o rigpilot-lite
./rigpilot-lite
```

---

## Project Layout

| File | Purpose |
|---|---|
| [`package.blood`](package.blood) | Package manifest pinning Blood `0.0.28` + explicit capability grants for `http` and `tls` |
| [`config.blood`](config.blood) | `LM_STUDIO_URL` / `PORT` parsing with `needs { std.sys.Env }` |
| [`lm_studio.blood`](lm_studio.blood) | Typed JSON DTOs, `UpstreamError`, and `http.Client` proxy helpers |
| [`ui.blood`](ui.blood) | Embedded single-page dark-glass HTML/CSS/JS chat interface |
| [`main.blood`](main.blood) | `http.App` router + localhost-only `http.BoundServer` |
| [`rigpilot_tests.blood`](rigpilot_tests.blood) | Zero-network unit & handler tests via `http.Client.Stub` and `MockEnv` |

---

## License

MIT — see [LICENSE](LICENSE).
