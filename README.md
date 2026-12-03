<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Attribute-Based Access Control (ABAC) Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Attribute-Based-Access-Control-Abac/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Attribute-Based-Access-Control-Abac?style=social" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome Attribute-Based Access Control (ABAC)

> **Top Open-Source Attribute-Based Access Control (ABAC), Policy-as-Code, and Fine-Grained Authorization Frameworks** 🌟 Star this repository if you find it useful! 🌟

A curated, SEO-friendly directory of the best open-source **Attribute-Based Access Control (ABAC)** & **Fine-Grained Authorization (FGA)** software, **Policy-as-Code** engines (OPA, Cedar, Cerbos), **Google Zanzibar-inspired** hybrid ReBAC + ABAC engines (SpiceDB, OpenFGA, Permify, Ory Keto), multi-language access control libraries (Casbin, Spring Security), **XACML** & enterprise Policy Decision Points (PDPs), Kubernetes & API gateway authorization plugins, and commercial **Authorization-as-a-Service (AaaS)** SaaS platforms for Zero Trust architectures.

---

## 📑 Contents

- [🚀 Open-Source Software](#-open-source-software)
  - [📜 Policy-as-Code & Decoupled ABAC Policy Engines (OPA / Cerbos / Cedar)](#-policy-as-code--decoupled-abac-policy-engines-opa--cerbos--cedar)
  - [🕸️ Hybrid ReBAC & ABAC Authorization Engines (Google Zanzibar Inspired)](#%EF%B8%8F-hybrid-rebac--abac-authorization-engines-google-zanzibar-inspired)
  - [🧰 Multi-Language ABAC / RBAC / ACL Authorization Libraries](#-multi-language-abac--rbac--acl-authorization-libraries)
  - [🏢 XACML & Enterprise Policy Decision Point (PDP) Engines](#-xacml--enterprise-policy-decision-point-pdp-engines)
  - [🔄 Policy Sync, Kubernetes Admission & Control Plane Frameworks](#-policy-sync-kubernetes-admission--control-plane-frameworks)
  - [🌐 API Gateway, Service Mesh & Database Row-Level Security (RLS) Integrations](#-api-gateway-service-mesh--database-row-level-security-rls-integrations)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#%EF%B8%8F-saas--hosted-platforms)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🚀 Open-Source Software

*(Sorted by GitHub_Stars_Count descending within each category)*

### 📜 Policy-as-Code & Decoupled ABAC Policy Engines (OPA / Cerbos / Cedar)

* **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** <a href="https://github.com/open-policy-agent/opa/stargazers"><img src="https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white" alt="GitHub_Stars"/></a> — CNCF graduated open-source, general-purpose policy engine unifying policy enforcement across microservices, Kubernetes, CI/CD, and APIs using the declarative Rego language.
* **[Cerbos](https://github.com/cerbos/cerbos)** <a href="https://github.com/cerbos/cerbos/stargazers"><img src="https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white" alt="GitHub_Stars"/></a> — Open-source decoupled access control layer enabling developers to author context-aware, stateless ABAC and RBAC authorization policies in YAML with GitOps workflows.
* **[Cedar Policy Language (AWS)](https://github.com/cedar-policy/cedar)** <a href="https://github.com/cedar-policy/cedar/stargazers"><img src="https://img.shields.io/github/stars/cedar-policy/cedar?style=social&color=white" alt="GitHub_Stars"/></a> — Open-source, formally verified policy language and evaluation engine engineered by AWS for expressive, fast, and analyzable ABAC and RBAC permissions.
* **[Topaz (Aserto)](https://github.com/aserto-dev/topaz)** <a href="https://github.com/aserto-dev/topaz/stargazers"><img src="https://img.shields.io/github/stars/aserto-dev/topaz?style=social&color=white" alt="GitHub_Stars"/></a> — Open-source, self-hostable fine-grained authorization engine combining OPA's Rego policy engine with a Zanzibar-inspired directory graph for hybrid ABAC + ReBAC.

### 🕸️ Hybrid ReBAC & ABAC Authorization Engines (Google Zanzibar Inspired)

* **[SpiceDB (AuthZed)](https://github.com/authzed/spicedb)** <a href="https://github.com/authzed/spicedb/stargazers"><img src="https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white" alt="GitHub_Stars"/></a> — Open-source, Google Zanzibar-inspired database system for managing security-critical application permissions with relationship-based access control (ReBAC) and attribute-based Caveats.
* **[OpenFGA (CNCF)](https://github.com/openfga/openfga)** <a href="https://github.com/openfga/openfga/stargazers"><img src="https://img.shields.io/github/stars/openfga/openfga?style=social&color=white" alt="GitHub_Stars"/></a> — High-performance, flexible authorization/permission engine built by Auth0/Okta and donated to CNCF, supporting ReBAC and conditional ABAC relationships.
* **[Permify](https://github.com/Permify/permify)** <a href="https://github.com/Permify/permify/stargazers"><img src="https://img.shields.io/github/stars/Permify/permify?style=social&color=white" alt="GitHub_Stars"/></a> — Open-source authorization service inspired by Google Zanzibar for building fine-grained, scalable RBAC, ReBAC, and ABAC permission systems.
* **[Ory Keto](https://github.com/ory/keto)** <a href="https://github.com/ory/keto/stargazers"><img src="https://img.shields.io/github/stars/ory/keto?style=social&color=white" alt="GitHub_Stars"/></a> — Open-source, globally distributed access control server implementing Google's Zanzibar paper with gRPC and REST APIs.

### 🧰 Multi-Language ABAC / RBAC / ACL Authorization Libraries

* **[Casbin](https://github.com/casbin/casbin)** <a href="https://github.com/casbin/casbin/stargazers"><img src="https://img.shields.io/github/stars/casbin/casbin?style=social&color=white" alt="GitHub_Stars"/></a> — Powerful and efficient open-source access control library supporting ACL, RBAC, and ABAC models across Go, Java, Node.js, Python, .NET, Rust, and PHP.
* **[Spring Security (ACL & Method Security)](https://github.com/spring-projects/spring-security)** <a href="https://github.com/spring-projects/spring-security/stargazers"><img src="https://img.shields.io/github/stars/spring-projects/spring-security?style=social&color=white" alt="GitHub_Stars"/></a> — Comprehensive Java authentication and access-control framework supporting SpEL-based attribute expressions on methods and endpoints.
* **[AccessControl (Node.js)](https://github.com/onury/accesscontrol)** <a href="https://github.com/onury/accesscontrol/stargazers"><img src="https://img.shields.io/github/stars/onury/accesscontrol?style=social&color=white" alt="GitHub_Stars"/></a> — Open-source Node.js library providing Role and Attribute-Based Access Control with granular attribute-level filtering (`createOwn`, `readAny`).

### 🏢 XACML & Enterprise Policy Decision Point (PDP) Engines

* **[Keycloak Authorization Services](https://github.com/keycloak/keycloak)** <a href="https://github.com/keycloak/keycloak/stargazers"><img src="https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white" alt="GitHub_Stars"/></a> — Fine-grained authorization subsystem inside Keycloak supporting attribute-based, role-based, time-based, and JavaScript policy evaluation.
* **[WSO2 Balana](https://github.com/wso2/balana)** <a href="https://github.com/wso2/balana/stargazers"><img src="https://img.shields.io/github/stars/wso2/balana?style=social&color=white" alt="GitHub_Stars"/></a> — Open-source XACML 3.0 implementation forked from Sun's XACML engine for attribute-based policy evaluation in Java environments.
* **[AuthzForce](https://github.com/authzforce/core)** <a href="https://github.com/authzforce/core/stargazers"><img src="https://img.shields.io/github/stars/authzforce/core?style=social&color=white" alt="GitHub_Stars"/></a> — Open-source OASIS XACML 3.0 compliant Policy Decision Point (PDP) and Policy Administration Point (PAP) engine for enterprise ABAC architectures.

### 🔄 Policy Sync, Kubernetes Admission & Control Plane Frameworks

* **[Kyverno](https://github.com/kyverno/kyverno)** <a href="https://github.com/kyverno/kyverno/stargazers"><img src="https://img.shields.io/github/stars/kyverno/kyverno?style=social&color=white" alt="GitHub_Stars"/></a> — Cloud-native Kubernetes policy engine (CNCF) for validating, mutating, and generating configurations using YAML-based attribute policies.
* **[OPAL (Open Policy Administration Layer)](https://github.com/permitio/opal)** <a href="https://github.com/permitio/opal/stargazers"><img src="https://img.shields.io/github/stars/permitio/opal?style=social&color=white" alt="GitHub_Stars"/></a> — Open-source administration layer for OPA and Cedar that detects real-time changes to policies and external attribute data (APIs, DBs, SaaS) and pushes live updates to PDPs.
* **[Gatekeeper (OPA Kubernetes)](https://github.com/open-policy-agent/gatekeeper)** <a href="https://github.com/open-policy-agent/gatekeeper/stargazers"><img src="https://img.shields.io/github/stars/open-policy-agent/gatekeeper?style=social&color=white" alt="GitHub_Stars"/></a> — Customizable Kubernetes admission controller enforcing OPA attribute-based policies across cluster resources.

### 🌐 API Gateway, Service Mesh & Database Row-Level Security (RLS) Integrations

* **[Istio AuthorizationPolicy](https://github.com/istio/istio)** <a href="https://github.com/istio/istio/stargazers"><img src="https://img.shields.io/github/stars/istio/istio?style=social&color=white" alt="GitHub_Stars"/></a> — Mesh-native L4/L7 access control enforcing attribute-based policies on JWT claims, source principals, headers, and IP addresses.
* **[Envoy External Authorization (`ext_authz`)](https://github.com/envoyproxy/envoy)** <a href="https://github.com/envoyproxy/envoy/stargazers"><img src="https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white" alt="GitHub_Stars"/></a> — High-performance proxy filter delegating L7 request attribute evaluation to OPA, Cerbos, or Topaz in real time.
* **[PostgreSQL Row-Level Security (RLS)](https://github.com/postgres/postgres)** <a href="https://github.com/postgres/postgres/stargazers"><img src="https://img.shields.io/github/stars/postgres/postgres?style=social&color=white" alt="GitHub_Stars"/></a> — Built-in database-layer ABAC mechanism restricting which rows users can query or modify based on session and row attributes.

---

## 📊 Sector Overview & Market Dynamics

The global Attribute-Based Access Control (ABAC) market is valued at approximately **$2.1 billion** (growing at ~15.7% CAGR toward ~$7.8 billion over the next decade), while the broader Fine-Grained Authorization (FGA) and Authorization-as-a-Service segment is one of the fastest-growing areas of Identity and Access Management (IAM) and Zero Trust security. The sector is **highly fragmented** at the specialist and developer-tooling layer—with no single dominant pure-play vendor across policy-as-code, ReBAC, and XACML engines—while remaining **moderately to highly concentrated** at the macro cloud/IAM platform layer dominated by hyperscalers and large enterprise identity incumbents.

## ☁️ SaaS / Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| [Okta Fine-Grained Authorization (FGA)](https://okta.com) | Cloud-native authorization service built on OpenFGA enabling developers to scale relationship and attribute-based permissions across applications. | ~$3,000/month (Okta enterprise baseline; FGA Enterprise custom-quoted) | Free forever developer tier: up to 100 MAUs, 50,000 tuples, 10 stores, 20 checks/sec, 10 writes/min | ~$35B–$36B market cap / ~$2.9B annual revenue (Okta, Inc.) |
| [Rippling Attribute-Based Access Control (ABAC)](https://rippling.com) | Dynamic workforce access control engine automatically granting, modifying, and revoking employee permissions across apps and devices based on live HRIS attributes (department, role, location, level). | $8/employee/month base + ~$35–$40/month platform fee (modular; typical SMBs pay $15–$35+ PEPM) | No public self-serve free tier or trial; evaluation via custom sales demo (occasional VC-backed startup promos) | ~$16.8B valuation / >$1B ARR |
| [Styra DAS (Declarative Authorization Service)](https://styra.com) | Enterprise control plane built by the creators of Open Policy Agent (OPA) for authoring, testing, distributing, and auditing Rego policies at scale. | ~$70/month (lightweight commercial baseline; Pro/Enterprise node-based tiers scale higher) | Free forever tier: baseline OPA operationalization and Kubernetes admission control for small teams/testing | ~$100M–$250M est. valuation / ~$3M–$12M+ est. ARR |
| [AuthZed Cloud & Dedicated](https://authzed.com) | Managed enterprise permissions database built on SpiceDB delivering globally distributed, low-latency ReBAC and attribute-based Caveat evaluations. | ~$2/hour (~$1,440/month pay-as-you-go for AuthZed Cloud) | Self-hosted SpiceDB is free forever (Apache 2.0); AuthZed Cloud offers $700 promotional starter credits | ~$50M–$100M est. valuation / ~$1.2M–$4M est. ARR |
| [Permit.io](https://permit.io) | Full-stack authorization-as-a-service built on OPAL, OPA, and Cedar offering no-code policy editors, RBAC/ABAC/ReBAC modeling, and low-latency edge PDPs. | $150/month (Startup tier, up to 10,000 MAUs) | Free forever Community plan: up to 1,000 MAUs, 20 tenants, 3 environments, unlimited queries/PDPs | ~$40M est. valuation / ~$1.5M est. ARR |
| [PlainID](https://plainid.com) | Enterprise Identity-Aware Security and Policy-Based Access Control (PBAC/ABAC) platform governing fine-grained access across cloud, data, APIs, and AI agents. | ~$100,000/year (est. entry-level enterprise package) | No public self-serve free tier or trial; evaluation via custom sales-led demo and PoC | ~$9M–$15M est. ARR ($96M–$114M raised) |
| [Axiomatics](https://axiomatics.com) | Enterprise runtime authorization and Attribute-Based Access Control (ABAC) vendor providing dynamic policy management (ALFA/XACML) for regulated industries. | Custom enterprise quote (scaled by PDPs, endpoints, and user volume) | No public self-serve free tier or trial; evaluation via guided demo and managed PoC | ~$5M–$15M+ est. ARR (acquired by Leonardo in July 2025) |
| [Oso Cloud](https://osohq.com) | Managed authorization-as-a-service enabling engineering teams to model RBAC, ReBAC, and ABAC rules in Polar with distributed data filtering and audit logs. | ~$149/month (Pro/Startup tier) | Free forever Developer tier: up to 5 developers and 100,000 requests/month | ~$7.6M est. ARR ($26M raised) |
| [Cerbos Hub](https://cerbos.dev/product/cerbos-hub) | Managed control plane for Cerbos providing CI/CD policy compilation, testing, audit logging, and global distribution of ABAC policy bundles. | $25/month (Development tier, first 100 MAPs; Production starts at $933/month for 5,000 MAPs) | Free forever PoC tier: up to 100 MAPs, 1 workspace, 2 developers, 2 simultaneous PDPs, 5 tenants, 1-week audit logs | ~$1.6M–$1.9M est. ARR ($15M+ raised) |
| [Aserto](https://aserto.com) | Cloud-native fine-grained authorization platform built on Topaz, OPA, and Zanzibar providing visual policy management, directory sync, and edge authorizers. | $0.20/user/month (historical Essentials tier, up to 5,000 users) | Historical free forever Starter tier: up to 1,000 users, 50 policy repos, 100 authorizers (commercial SaaS wound down) | Undisclosed (commercial SaaS wound down) |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Attribute-Based-Access-Control-Abac&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Attribute-Based-Access-Control-Abac&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Attribute-Based Access Control (ABAC)**! If this curated list helped you discover the right authorization engine or policy-as-code tool, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new ABAC tools or resources
- 📢 **Sharing** it with your engineering and security teams

☕ **Buy me a coffee** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance and curation!

---

## 🤝 Contributing

Contributions are welcome! Please read the contribution guidelines or open a Pull Request to add new open-source ABAC engines, libraries, or SaaS platforms.

## 📄 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
