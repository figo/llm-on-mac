# llm-on-mac
Inferencing Large Language Models on Mac: Mac mini, Macbook...

## Why
- Don't you curious about the magic behind the chatGPT? the first step to deep dive into it is inferencing a LLM model from huggingface.
- Innovation opportunities, there is a lot data we don't want to share outside, but we can let models utilize them if we can inference the model at home (think about more personalized answers).

## How
| Framework | Hardware | Models|
| ------ |  ------ |  ------ |
| https://github.com/ggerganov/llama.cpp is written in CPP, make it possible to run on Mac. https://github.com/ollama/ollama is written in golang (although I havn't experimented it)| Mac Mini M4 | https://huggingface.co/bartowski/Meta-Llama-3.1-8B-Instruct-GGUF, https://huggingface.co/bartowski/Qwen2.5.1-Coder-7B-Instruct-GGUF or the model supports GGUF https://huggingface.co/models?library=gguf&sort=trending |

### What is GGUF
https://huggingface.co/docs/hub/en/gguf#finding-gguf-files

## Result
My results with Llama-3.1 and Qwen are very impressive, the whole family is enjoying talking to our own chatGPT server from any computer at home.
On the sideline, the new Mac Mini M4 hardware is quiet, capable and affordable. 

## Looking forward
- Will learn the foundamental concept of ggml: https://huggingface.co/blog/introduction-to-ggml
- Will keep updating the model list here that is possible to run on Mac Mini M4 (only text generation models are possible at this moment, but things might evolve)
- So far, the framework is not able to leverage Mac Mini's GPU hardware, has to integrate https://github.com/ml-explore/mlx, the integration is coming (https://github.com/ollama/ollama/issues/1730).
- The concept of LoRA is interesting, https://github.com/ggerganov/llama.cpp/discussions/10123
- Happy to discuss more about the ideas, pls find me at @hui-luo.bsky.social

## Security review workflow

Provided by the **pi-family** package — a version-controlled repo at
`~/projects/playground/pi-family`, installed via `./install.sh`. This repo
enforces a security review before every commit, matching the project's privacy
mission (no personal information ever leaves the house):

- **Global pre-commit hook** (`~/.githooks/pre-commit`, installed via
  `git config --global core.hooksPath`): every commit, every repo on this machine.
  1. Deterministic scans — secret patterns (gitleaks if installed), sensitive terms,
     HTML/JS hygiene (no external scripts, fetch/XHR/beacons, http:// resources)
  2. **Provider egress check** — the staged diff is only sent to local/private
     model endpoints (loopback, RFC1918, link-local, `.local`). A public endpoint
     in `~/.pi/agent/models.json` requires explicit per-commit confirmation, so a
     provider swap can never silently send diffs off-LAN. Note the current
     in-house endpoint is plaintext HTTP on the LAN — fine for home use, but the
     diff travels unencrypted within the house; that is a deliberate trade-off.
  3. LLM security review via `pi -p` on **every** staged diff
  4. **Security-config change detection** — commits touching `.pi/security/*`,
     `.pi/prompts/*`, or hook files are flagged loudly: they change what FUTURE
     commits are checked against, so every hunk deserves scrutiny
  5. Confirm-then-ask — findings are shown and you approve the commit or abort
- **Runtime gates for the pi agent** (pi-family `security.ts`, always on in both
  family modes): dangerous/exfiltration bash commands require confirmation;
  reads and writes to protected paths (including `~/Documents`, `~/Pictures`,
  `~/Desktop`) are hard-blocked; bash access to family directories requires
  confirmation; writes outside allowed roots are hard-blocked.

### Provenance & verification

The hook implementation lives outside this repo (in pi-family) by design — it
must protect every repo on the machine, and its source is version-controlled
there. To verify what is actually installed on this machine:

```bash
diff ~/.githooks/pre-commit ~/projects/playground/pi-family/githooks/pre-commit
git -C ~/projects/playground/pi-family log --oneline -3
```

Install pi-family only from its version-controlled repo (git clone) or from a
tarball whose sha256 you verified (`package.sh` prints it). It configures
machine-wide security — never install it from an unreviewed source.

### Extending the checks (this repo)

| What | Where |
|------|-------|
| Sensitive terms (income / financial / legal / family names…) | `.pi/security/sensitive-terms.txt` (one ERE regex per line; repo file overrides the global list) |
| Protected paths (agent reads & writes) | `.pi/security/protected-paths.txt` (additive to built-ins + global) |
| Reviewer behavior | `.pi/prompts/security-review.md` (overrides the global prompt) |
| Dangerous command patterns | pi-family `security.ts` (`COMMAND_PATTERNS`) — machine-wide |

These files are themselves protected: the hook flags any commit that modifies
them with a loud warning, so relaxing review rules can never slip in quietly.

### Bypass

- Per-commit and visible: `git commit --no-verify` (git native; skips the review
  for that commit only)
- Emergency only: `SECURITY_REVIEW_SKIP=bypass-security-review` — the long value
  is deliberate (no short flag that can be exported by accident), and every use
  is audit-logged to `~/.pi-family-security-bypass.log`
