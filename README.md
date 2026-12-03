# Awesome-Attribute-Based-Access-Control-Abac

# Awesome Attribute-Based Access Control (ABAC) [![Awesome](https://awesome.re)](https://awesome.re)

Top Attribute Based Access Control Abac (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source Attribute-Based Access Control (ABAC) & fine-grained authorization software, Policy-as-Code engines (OPA / Cedar / Cerbos alternatives), Google Zanzibar-inspired ReBAC + ABAC hybrid engines (OpenFGA / SpiceDB / Ory Keto alternatives), multi-language access control libraries (Casbin), XACML & enterprise policy decision points (PDPs), API gateway & Kubernetes authorization plugins, and commercial SaaS authorization platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Policy-as-Code & Decoupled ABAC Policy Engines (Cerbos / OPA / Cedar)](#policy-as-code--decoupled-abac-policy-engines-cerbos--opa--cedar)
  - [Hybrid ReBAC & ABAC Authorization Engines (Google Zanzibar Inspired)](#hybrid-rebac--abac-authorization-engines-google-zanzibar-inspired)
  - [Multi-Language ABAC / RBAC / ACL Authorization Libraries](#multi-language-abac--rbac--acl-authorization-libraries)
  - [XACML & Enterprise Policy Decision Point (PDP) Engines](#xacml--enterprise-policy-decision-point-pdp-engines)
  - [Policy Sync, Data Filtering & Control Plane Frameworks (OPAL)](#policy-sync-data-filtering--control-plane-frameworks-opal)
  - [API Gateway, Service Mesh & Database Row-Level Security (RLS) Integrations](#api-gateway-service-mesh--database-row-level-security-rls-integrations)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Policy-as-Code & Decoupled ABAC Policy Engines (Cerbos / OPA / Cedar)

* [Open Policy Agent (OPA)](https://openpolicyagent.org) - CNCF graduated open-source, general-purpose policy engine unifying policy enforcement across microservices, Kubernetes, CI/CD, and APIs using the declarative Rego language. ([Source Code](https://github.com))
* [Cerbos](https://cerbos.dev) - Open-source decoupled access control layer enabling developers to author context-aware, stateless ABAC and RBAC authorization policies in YAML with GitOps workflows. ([Source Code](https://github.com))
* [Cedar Policy Language (AWS)](https://cedarpolicy.com) - Open-source, formally verified policy language and evaluation engine engineered by AWS for expressive, fast, and analyzable ABAC and RBAC permissions. ([Source Code](https://github.com))
* [Topaz (Aserto)](https://topaz.io) - Open-source, self-hostable fine-grained authorization engine combining OPA's Rego policy engine with a Zanzibar-inspired directory graph for hybrid ABAC + ReBAC. ([Source Code](https://github.com))
* [Oso (Open-Source Library)](https://osohq.com) - Open-source batteries-included authorization framework featuring the declarative Polar policy language for embedding ABAC and RBAC logic directly into application code. ([Source Code](https://github.com))

### Hybrid ReBAC & ABAC Authorization Engines (Google Zanzibar Inspired)

* [OpenFGA](https://openfga.dev) - CNCF open-source high-performance Relationship-Based Access Control (ReBAC) and conditional ABAC authorization engine created by Auth0/Okta. ([Source Code](https://github.com))
* [SpiceDB (AuthZed)](https://authzed.com) - Open-source, Google Zanzibar-inspired database system for storing, computing, and validating fine-grained permissions with Caveats for dynamic ABAC attributes. ([Source Code](https://github.com))
* [Ory Keto](https://ory.sh) - Cloud-native open-source permission server written in Go implementing Google's Zanzibar access control model for distributed microservices. ([Source Code](https://github.com))
* [Permify](https://permify.co) - Open-source authorization-as-a-service and Google Zanzibar-inspired permission engine supporting relational, role-based, and attribute-based access control. ([Source Code](https://github.com))
* [Warrant (WorkOS)](https://github.com) - Open-source centralized authorization and access control service supporting RBAC, ABAC, and ReBAC models via REST/gRPC APIs.

### Multi-Language ABAC / RBAC / ACL Authorization Libraries

* [Casbin](https://casbin.org) - Powerful and efficient open-source access control library supporting ABAC, RBAC, ACL, and RESTful models across Go, Python, Node.js, Java, Rust, C#, and PHP. ([Source Code](https://github.com))
* [CASL](https://js.org) - Isomorphic open-source JavaScript authorization library restricting what resources and attributes a given user is allowed to access on frontend and backend. ([Source Code](https://github.com))
* [Pundit & CanCanCan (Ruby)](https://github.com) - Minimal, idiomatic Ruby authorization libraries for defining object-oriented attribute-based permission policies in Rails applications.
* [Spring Security (ACL & Method Security)](https://spring.io) - Comprehensive Java authentication and access-control framework supporting SpEL-based attribute expressions on methods and endpoints. ([Source Code](https://github.com))
* [AccessControl (Node.js)](https://github.com) - Open-source Node.js library providing Role and Attribute-Based Access Control with granular attribute-level filtering (`createOwn`, `readAny`).

### XACML & Enterprise Policy Decision Point (PDP) Engines

* [AuthzForce](https://ow2.org) - Open-source OASIS XACML 3.0 compliant Policy Decision Point (PDP) and Policy Administration Point (PAP) engine for enterprise ABAC architectures. ([Source Code](https://github.com))
* [WSO2 Balana](https://github.com) - Open-source XACML 3.0 implementation forked from Sun's XACML engine for attribute-based policy evaluation in Java environments.
* [Keycloak Authorization Services](https://keycloak.org) - Fine-grained authorization subsystem inside Keycloak supporting attribute-based, role-based, time-based, and JavaScript policy evaluation. ([Source Code](https://github.com))

### Policy Sync, Data Filtering & Control Plane Frameworks (OPAL)

* [OPAL (Open Policy Administration Layer)](https://opal.ac) - Open-source administration layer for OPA and Cedar that detects real-time changes to policies and external attribute data (APIs, DBs, SaaS) and pushes live updates to PDPs. ([Source Code](https://github.com))
* [Gatekeeper (OPA Kubernetes)](https://github.io) - Customizable Kubernetes admission controller enforcing OPA attribute-based policies across cluster resources. ([Source Code](https://github.com))

### API Gateway, Service Mesh & Database Row-Level Security (RLS) Integrations

* [Envoy External Authorization (`ext_authz`)](https://envoyproxy.io) - High-performance proxy filter delegating L7 request attribute evaluation to OPA, Cerbos, or Topaz in real time. ([Source Code](https://github.com))
* [Istio AuthorizationPolicy](https://istio.io) - Mesh-native L4/L7 access control enforcing attribute-based policies on JWT claims, source principals, headers, and IP addresses. ([Source Code](https://github.com))
* [PostgreSQL Row-Level Security (RLS)](https://postgresql.org) - Built-in database-layer ABAC mechanism restricting which rows users can query or modify based on session and row attributes. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Rippling Attribute-Based Access Control (ABAC)](https://rippling.com) - Dynamic workforce access control engine automatically granting, modifying, and revoking employee permissions across apps and devices based on live HRIS attributes (department, role, location, level).
* [Permit.io](https://permit.io) - Full-stack authorization-as-a-service built on OPAL, OPA, and Cedar offering no-code policy editors, RBAC/ABAC/ReBAC modeling, and low-latency edge PDPs.
* [Cerbos Hub](https://cerbos.devproduct/cerbos-hub) - Managed control plane for Cerbos providing CI/CD policy compilation, testing, audit logging, and global distribution of ABAC policy bundles.
* [Aserto](https://aserto.com) - Cloud-native fine-grained authorization platform built on Topaz, OPA, and Zanzibar providing visual policy management, directory sync, and edge authorizers.
* [AuthZed Cloud & Dedicated](https://authzed.com) - Managed enterprise permissions database built on SpiceDB delivering globally distributed, low-latency ReBAC and attribute-based Caveat evaluations.
* [Oso Cloud](https://osohq.com) - Managed authorization-as-a-service enabling engineering teams to model RBAC, ReBAC, and ABAC rules in Polar with distributed data filtering and audit logs.
* [Okta Fine-Grained Authorization (FGA)](https://okta.com) - Cloud-native authorization service built on OpenFGA enabling developers to scale relationship and attribute-based permissions across applications.
* [PlainID](https://plainid.com) - Enterprise Identity-Aware Security and Policy-Based Access Control (PBAC/ABAC) platform governing fine-grained access across cloud, data, APIs, and AI agents.
* [Styra DAS (Declarative Authorization Service)](https://styra.com) - Enterprise control plane built by the creators of Open Policy Agent (OPA) for authoring, testing, distributing, and auditing Rego policies at scale.
* [Axiomatics](https://axiomatics.com) - Enterprise runtime authorization and Attribute-Based Access Control (ABAC) vendor providing dynamic policy management (ALFA/XACML) for regulated industries.
