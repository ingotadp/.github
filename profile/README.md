<a href="https://github.com/ingotadp/">
    <img
        src="/assets/banners/main-banner.png"
        alt="A Modern, Highly Modular Hub-and-Spoke Application Delivery Platform (ADP)"
        width="1100"
        height="250"
        loading="lazy"
    />
</a>

[![Portal](https://img.shields.io/badge/Portal-ingotadp.io-38bdf8.svg)](https://ingotadp.io)
[![Cloud](https://img.shields.io/badge/Cloud-Google_Cloud-4285F4.svg)](https://github.com/ingotadp/ingot-core)
[![Policy](https://img.shields.io/badge/Policy-OPA_%2F_Conftest-34d399.svg)](https://github.com/ingotadp/ingot-secure)
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-green.svg)](https://github.com/ingotadp/ingot-core/blob/main/LICENSE)

<div align="justify">

> An open-source, declarative application delivery platform designed to resolve the fundamental tension in modern cloud delivery: balancing autonomous developer release velocity with strict, automated security governance.   

</div>

### Architecture

<div align="justify">

IngotADP decouples foundational cloud primitives from tenant application logic using modular, version-pinned components via a repository-native **Hub-and-Spoke** topology:   

</div>

| Repository | Topology | Scope & Responsibility | Live Status |
| :--- | :--- | :--- | :--- |
| **[ingot-core](https://github.com/ingotadp/ingot-core)** | **Hub** | The authoritative control plane managing shared cloud infrastructure, remote state-locking, and zero-trust identity federation (Google Cloud Workload Identity Federation). | [![CI](https://github.com/ingotadp/ingot-core/actions/workflows/lint.yml/badge.svg)](https://github.com/ingotadp/ingot-core/actions/workflows/lint.yml) |
| **[ingot-secure](https://github.com/ingotadp/ingot-secure)** | Spoke | Declarative Policy-as-Code (Open Policy Agent / Rego) and supply chain security gating (Trivy, Gitleaks) enforced automatically pre-merge. | [![CI](https://github.com/ingotadp/ingot-secure/actions/workflows/policy-ci.yml/badge.svg)](https://github.com/ingotadp/ingot-secure/actions/workflows/policy-ci.yml) |
| **[ingot-observe](https://github.com/ingotadp/ingot-observe)** | Spoke | OpenTelemetry-compliant pipeline metrics, distributed tracing, and deployment health telemetry. | [![CI](https://github.com/ingotadp/ingot-observe/actions/workflows/lint.yml/badge.svg)](https://github.com/ingotadp/ingot-observe/actions/workflows/lint.yml) |
| **[ingot-build](https://github.com/ingotadp/ingot-build)** | Spoke | Reusable workflow engines providing container compilation, granular caching, and multi-architecture build orchestration. | [![Build](https://github.com/ingotadp/ingot-build/actions/workflows/build.yml/badge.svg)](https://github.com/ingotadp/ingot-build/actions/workflows/build.yml) |
| **[ingot-sandbox](https://github.com/ingotadp/ingot-sandbox)** | Spoke | Ephemeral, disposable staging and preview environments for isolated validation. | [![Deploy](https://github.com/ingotadp/ingot-sandbox/actions/workflows/apply.yml/badge.svg)](https://github.com/ingotadp/ingot-sandbox/actions/workflows/apply.yml) |

### Licence

<div align="justify">

All repositories under IngotADP are open source and provided under the MIT License.   

</div>
