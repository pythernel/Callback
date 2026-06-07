# Callback

Reverse shell payload generator — multi-platform, multi-language payloads from a single CLI.

```
callback generate <language> <lhost> <lport> [options]
```

---

### Supported languages

| Language | Extension | Platforms | Notes |
|----------|-----------|-----------|-------|
| `python` | `.py` | Windows / Linux / macOS | Uses `socket` + `subprocess` |
| `powershell` | `.ps1` | Windows | PowerShell one-liner |
| `csharp` | `.cs` | Windows | P/Invoke, compiles with `csc` |
| `netcat` | `.ps1` | Linux | mkfifo + nc |
| `bash` | `.sh` | Linux | `/dev/tcp` or bash `exec` |
| `perl` | `.pl` | Unix | perl `socket` + `fork` |
| `php` | `.php` | Cross-platform | PHP `fsockopen` |
| `ruby` | `.rb` | Unix | Ruby `socket` + `IO.popen` |
| `all` | — | — | Generates all available formats |

### Options

| Flag | Default | Description |
|------|---------|-------------|
| `--out` / `-o` | stdout | Output file path |
| `--shell` | `cmd.exe` (Win) / `/bin/sh` (Nix) | Shell to execute |
| `--encode` / `-e` | — | Base64-encode the payload |
| `--list` | — | List available languages |

### Examples

```powershell
# Python reverse shell
callback generate python 10.0.0.1 4444 -o shell.py

# PowerShell base64-encoded one-liner (copy-paste ready)
callback generate powershell 10.0.0.1 4444 --encode

# All formats at once
callback generate all 10.0.0.1 4444 --out ./payloads
```

---

### Requirements

- Python 3.6+ (no external dependencies)
