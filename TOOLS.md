# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

### Binance
- API key is **read-only** (cannot execute trades)

### Lighter
- API key is **read-only** (cannot execute trades)
- Main account index: 697932
- Sub account index: 281474976624873
- Wallet: 0xBA79d42496a84225FB7ae405F1cB3c6a462c7497
- **余额单位是 USDC，不是 ETH**
- When asked about Lighter balance: query **both** main and sub accounts, report the **combined total**, include **position details**, and merge into one clean report (don't separate by main/sub)

### Proxy (for Binance API etc.)

- Before curl commands that need proxy: `export https_proxy=http://127.0.0.1:7897 http_proxy=http://127.0.0.1:7897 all_proxy=socks5://127.0.0.1:7897`

---

Add whatever helps you do your job. This is your cheat sheet.
