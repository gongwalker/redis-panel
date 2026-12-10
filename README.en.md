<div align="center">

# RedisPanel

**A Native Redis GUI Client for macOS**

Free · No ads · No IAP · No telemetry

[Website](https://mate.gtools.cn/rp/) · [Mac App Store](https://apps.apple.com/app/id6844956497)

[简体中文](README.md) / English

</div>

---

### Introduction

RedisPanel is a **free**, native macOS Redis GUI client (SwiftUI + AppKit) that brings the tools you used to juggle into a single app: connection management, keyspace browsing & inline editing, a built-in console, server diagnostics, ACL management, and Markdown notes.

- Pure native Swift, with exactly one third-party dependency (swift-cmark, for Markdown parsing in Notes)
- UI in Simplified Chinese / Traditional Chinese / English
- Everything (connection profiles, notes) stays on your machine — nothing is uploaded; passwords can optionally be stored in the macOS Keychain
- No update checks, no embedded analytics — fully offline once installed

### Screenshots

**Connection Management**

![Connection Management](https://image.gtools.cn/rp/chs-light-001.png)

**Key Management**

![Key Management](https://image.gtools.cn/rp/chs-light-002.png)

**Console**

![Console](https://image.gtools.cn/rp/chs-light-003.png)

**Server Info**

![Server Info](https://image.gtools.cn/rp/chs-light-004.png)

**Notes**

![Notes](https://image.gtools.cn/rp/chs-light-005.png)

**Operation Log**

![Operation Log](https://image.gtools.cn/rp/chs-light-006.png)

### Feature Overview

#### Connection Management

- **Ways to connect**: direct TCP (ACL username/password), TLS (self-signed allowance / custom CA / mutual mTLS), SSH tunnel (private key / ssh-agent / password), Sentinel (multi-sentinel, automatic failover), Cluster (auto discovery, hash-slot routing, MOVED/ASK redirects, Docker/NAT port mapping), Unix socket
- **Profile management**: groups + environment tags (local / test / production), notes, connection-string copy; passwords stored in the macOS Keychain (or for this run only)
- **Read-only mode**: every write operation from the UI is blocked — safer against production databases

#### Data

- SCAN cursor-based pagination (TablePlus style) with key filters: contains / prefix / suffix / exact
- **Online editing for 7 types**: String / Hash / List / Set / ZSet / Stream / RedisJSON, with row-level insert, edit and delete; binary values open in a hex view automatically
- JSON syntax highlighting (adapts to light/dark mode); TTL / memory usage / encoding shown right in the key header
- Key operations: rename, clone (keeps TTL), multi-select delete, batch TTL, new key
- **Bulk import/export**: JSON (structured values) or Redis command scripts (byte-safe escaping, includes TTL, replayable as a whole)

#### Console

- Multi-line editor: one command per line, ⌘↩ runs it, executed commands stay editable and re-runnable
- Command words colored by ACL category (writes = red, reads = orange); auto-completion for command names and scanned key names
- **Command docs panel**: syntax / time complexity / ACL categories / examples for all 592 commands (data from redis/docs, available offline)
- Multiple tabs that don't interfere with each other; confirmation for dangerous commands; blocking commands (BLPOP etc.) automatically run on a temporary connection

#### Info

- **Overview dashboard**: version / uptime / QPS / memory / hit-rate cards + live memory & QPS charts
- INFO sections, slow log (view & reset), client list with KILL
- **Big-key scan**: per-node SCAN + MEMORY USAGE, top 50 sorted by memory
- Cluster node table (role / slots / connection state); **ACL user management** (Redis 6+): create / append rules / delete

#### Notes

- Global Markdown notes (⇧⌘N): groups / favorites / trash / full-text search
- One-click switch between syntax-highlighted source and rendered preview; auto-continuation for lists and quotes; auto-save

### Requirements

macOS 12+. Separate builds for Apple Silicon and Intel.

### Download

- **DMG installers** (Apple Silicon and Intel): [Releases](../../releases)
- **Mac App Store**: see the [website](https://mate.gtools.cn/rp/) (sandboxed; data is independent from the DMG build)

### Filing an Issue

Please search for duplicates first. To make issues actionable, include:

1. App version (see the About panel) and macOS version
2. Redis version and connection type (direct / TLS / SSH tunnel / Sentinel / Cluster / socket)
3. Steps to reproduce, expected vs. actual behavior
4. Screenshots for UI issues; use cases for feature requests

> ⚠️ Never post passwords, keys, connection strings, or production data in issues.
