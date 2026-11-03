# PQCFile Hybrid KEM (ML-KEM 0.3.3 + X25519)

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)]()
[![RustCrypto](https://img.shields.io/badge/RustCrypto-0.3.3-blue)]()
[![License](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)

The missing bridge between RustCrypto's latest ML-KEM 0.3.3 and real-world production desktop applications.

## The Problem

Migrating to `ml-kem 0.3.3` is brutal.
The removal of `KemCore` and `EncodedSizeUser`, the private `param` module, and the `crypto-common` dependency deadlock have left most developers stuck on older, insecure versions. When the industry gave up and downgraded to 0.2, we pushed forward.

## The Breakthrough

```rust
// Load ML-KEM-768 decapsulation key from raw secret key bytes
// Compatible with ml-kem 0.3.3 internal key layout
let expanded = (&mlkem_sk_bytes[..])
    .try_into()
    .map_err(|_| HybridCryptoError::InvalidMlKem768SecretKey)?;

let dk = <MlKem768 as Kem>::DecapsulationKey::from_expanded(expanded)
    .map_err(|_| HybridCryptoError::InvalidMlKem768SecretKey)?;
```

Coupled with a custom HKDF-SHA256 domain separation, we built a production-ready Hybrid KEM engine (ML-KEM 768 + X25519) that runs flawlessly in air-gapped Windows environments.

## Why This Core is Different (Enterprise-Grade Advantages)

*   **✅ Production-Ready**: Not a lab experiment. Built for Windows desktop GUI software handling sensitive local files.
*   **✅ Air-Gapped & Offline**: Designed for local client-side encryption where no cloud or network connection is allowed.
*   **✅ Full Hybrid KEM**: Combines ML-KEM-768 with X25519, aligning with **ANSSI/G7 mandatory hybrid encryption** requirements for post-2027 procurement.
*   **✅ Zero Patch to Upstream**: We don't fork or patch `ml-kem`. We use Rust's type system to work *with* the library, ensuring long-term maintainability.
*   **✅ Enterprise Engine Ready**: The core logic here is the foundation. The full commercial license includes **TLV packaging**, **ML-DSA dual-signatures**, and a **production GUI shell** for immediate white-label deployment.

## Enterprise & OEM Licensing

The code above solves the hardest bottleneck of RustCrypto `ml-kem 0.3.3`. However, this repository only provides the core cryptographic bypass and is licensed under **AGPLv3**. 

To build a closed-source, complete enterprise-grade encryption engine (including **TLV packaging, ML-DSA dual-signatures, and the production GUI**), you must obtain a **Commercial License**. 

👉 **Contact us at [contact@pqcfile.com](mailto:contact@pqcfile.com)** or visit **[PQCFile.com](https://pqcfile.com)** for OEM licensing.**

---
*Quality-driven cryptography. Compliance-aligned deployment.*
