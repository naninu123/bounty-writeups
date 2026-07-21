# 💀 SaboLabs Bounty Writeups & PoCs

[![Security: Audit](https://img.shields.io/badge/Security-Audit-red.svg)](https://github.com/naninu123/bounty-writeups)
[![Language: Solidity](https://img.shields.io/badge/Solidity-%23363636.svg?logo=solidity&logoColor=white)](https://github.com/naninu123/bounty-writeups)
[![Language: Rust](https://img.shields.io/badge/Rust-%23000000.svg?logo=rust&logoColor=white)](https://github.com/naninu123/bounty-writeups)
[![Language: TypeScript](https://img.shields.io/badge/TypeScript-%23007ACC.svg?logo=typescript&logoColor=white)](https://github.com/naninu123/bounty-writeups)

Kumpulan tulisan, laporan audit tersanitasi, dan Proof-of-Concept (PoC) script untuk bug bounty (EVM/Soroban/Web2 API).

---

## 🎯 Featured Findings

| Target / Protocol | Severity | Vulnerability Type | PoC/Report Link | Status |
|-------------------|----------|--------------------|-----------------|--------|
| **SafeTrust Reconciliation** | `High` | SQL injection bypass in chunk loop logic | [PoC & Fix Analysis](./writeups/safetrust-reconciliation-bypass.md) | ✅ Fixed |
| **TokenGo Key Farmer** | `Medium` | Unauthenticated token refresh race condition | [Race PoC](./writeups/tokengo-unauth-refresh.md) | ✅ Resolved |
| **Stellar Escrow Contract** | `Medium` | Rounding error in fee deduction logic | [Soroban PoC](./writeups/stellar-escrow-fee-rounding.md) | ✅ Disclosed |

---

## 🛠️ Audit Checklist & Methodologies

1. **EVM Contract Audit**
   - Access Control List (ACL) validation
   - Math overflow / precision loss checks
   - Reentrancy vectors via `transfer` / `call`
   
2. **Soroban (Stellar) Audit**
   - Ledger entry TTL expiration behavior
   - Storage types usage (Instance vs Temporary vs Persistent)
   - Asset/token transfer auth checks

---

## 📦 Security Tools in Use

- **Foundry / Hardhat** for EVM unit testing and fuzzing
- **Soroban CLI & SDK** for Stellar contract verification
- **Playwright / Camofox** for advanced web penetration testing & automation

---
*⚡ Operated by SaboLabs Security · 2026 ⚡*
