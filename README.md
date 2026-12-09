# GhostHourLabs.github.io

**GhostHourSec // Labs** — browser-based practice range for the
[Asterisk PBX CTF](https://github.com/GhostHourLabs/asterisk-ctf-lab).

A pure static GitHub Pages site: a simulated operator console that teaches the same
red-team VoIP skills as the full QEMU lab — SIP recon, cleartext CTI/AMI signaling,
SRTP recovery via the SDES key in SDP, DTLS-SRTP MITM and SIP-digest cracking, and
SIP MESSAGE replay — but runs entirely in the browser for students who can't stand up
the VMs.

## Design goals

- **Realistic, not click-and-play.** The terminal models real tools and real
  protocols (`nmap --script sip-methods`, SIPVicious, raw AMI on 5038, `tshark`,
  `srtp-decrypt`, `hashcat -m 11400`, `sipexer`). Flags are recovered by performing
  the actual steps — e.g. you must read the `a=crypto` line out of the SDP and pass
  that master key to `srtp-decrypt`, speak the AMI login protocol by hand, or get
  on-path and run the DTLS MITM. No pre-filled command buttons.
- **Minimal hand-holding.** `man <tool>` points at the real documentation; there is
  no walkthrough. Learn by doing.
- **No broken configs.** The vulnerabilities are realistic misconfigurations (SDES
  key in cleartext SDP, cleartext AMI with default creds, `dtls_verify=no`,
  unauthenticated SIP MESSAGE), not artificial breakage.
- **Practice only — no points.** The scored event runs on the real QEMU lab + CTFd,
  which is worth more. This range is for building the muscle memory.

## Files

- `index.html` — the whole site (cryptic landing splash → operator desktop).
- `lab-data.json` — the simulation model. Flag plaintext is **not** shipped; each flag
  is base64-wrapped and only surfaces after the real recovery steps, and submissions
  are verified against a SHA-256.
- `DESIGN.md` — architecture and the full design rationale.
- `.nojekyll` — serve files as-is (no Jekyll processing).

## Scoreboard / phone-home

The scoreboard window reflects the phone-home mechanism built in the lab repo
(`ctfd/plugins/ghosthour_phonehome`, PR #3): each CTFd seals pseudonymous scoring
reports (RSA-OAEP + AES-256-GCM) to a collector; the dashboard decrypts them in the
browser with WebCrypto, private key never uploaded.

---
_GhostHourSec // Labs — authorized educational lab only._
