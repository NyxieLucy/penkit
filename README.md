# penkit

> a lazy hacker's swiss knife — a terminal UI that gathers the pentest commands you actually use.

![rust](https://img.shields.io/badge/rust-2021-orange?style=flat-square&logo=rust)
![ratatui](https://img.shields.io/badge/TUI-ratatui-purple?style=flat-square)
![commands](https://img.shields.io/badge/commands-100%2B-brightgreen?style=flat-square)
![PRs](https://img.shields.io/badge/PRs-welcome-pink?style=flat-square)

`penkit` is a Rust + [Ratatui](https://ratatui.rs) TUI that keeps the pentesting commands a rookie (or a seasoned gremlin) reaches for in one place. Pick a module, fill in the blanks, and penkit assembles the command for you — then runs it, if you want.

It stays deliberately uncluttered: only tools I personally know and use.

## Features

- **10 modules:** recon, web, SMB, SQLi/XSS, reverse shells, CVE lookups, hydra, post-exploitation, crypto/cracking, and Metasploit.
- **Guided parameter input:** fill `{target}`, `{lhost}`, `{wordlist}`, etc. with sane defaults.
- **Run it or copy it:** execute the generated command or save it with `-o`.
- **`doctor` mode:** checks which of the required tools are installed and tells you what is missing.
- **`--list` mode:** dump every module and command without launching the TUI.
- **Jump straight to a module** with `--module`, and pre-fill a target with `--target`.

## Install

```bash
git clone https://github.com/NyxieLucy/penkit
cd penkit

# run it
cargo run

# or build a release binary
cargo build --release
./target/release/penkit
```

You can also install it into `~/.cargo/bin`:

```bash
cargo install --path .
```

## Usage

```bash
penkit                                   # launch the TUI
penkit --module recon --target 10.0.0.5  # jump to recon with target pre-filled
penkit --module web --target example.com --output cmd.txt
penkit --list                            # print all modules and commands
penkit --doctor                          # check installed tooling
```

### Keybinds

| Key | Action |
| :--- | :--- |
| `←` / `→` | previous / next module |
| `↑` / `↓` | previous / next command |
| `Enter` | select command and start filling parameters |
| `r` | run the generated command |
| `s` | toggle `sudo` |
| `d` | run the doctor check |
| `q` | quit |

## Modules

| Module | What it covers |
| :--- | :--- |
| `recon` | nmap, rustscan, masscan, tcpdump |
| `web` | ffuf, gobuster, feroxbuster, nikto, nuclei, subfinder, httpx, arjun, gowitness |
| `smb` | enum4linux(-ng), smbclient, netexec/crackmapexec |
| `sqli` | sqlmap and XSS payload helpers |
| `shells` | bash, python, php, nc, socat, PowerShell, msfvenom, TTY upgrades |
| `cve` | searchsploit, NVD lookups, vulners, wpscan |
| `hydra` | SSH/FTP/SMB/MySQL/RDP/HTTP brute force |
| `post` | LinPEAS, WinPEAS, pspy, proxychains, chisel |
| `crypto` | john, hashcat, openssl, base64/url, crunch |
| `msf` | handlers, msfvenom payloads, common exploits and aux modules |

## Doctor

```bash
penkit --doctor
```

Groups installed/missing tools by category so you know exactly what to install before an engagement.

## Adding a command

Commands live in `src/commands/mod.rs` as simple `Command` structs:

```rust
Command {
    name: "Nmap - Quick Scan",
    description: "Fast top-1000 port scan",
    template: "nmap -T4 -F {target}",
    params: &[Param { key: "target", label: "Target IP/host", default: None }],
    tags: &["nmap", "fast"],
    category: Category::Recon,
}
```

Add it to the matching array, run `cargo test`, and open a PR.

## Disclaimer

`penkit` only builds and prints commands — it does not do anything sneaky on its own. Use it **only** against systems you own or have explicit written permission to test. You are responsible for your own actions.

---

made with love, tea, and too much caffeine by Nyxie.
