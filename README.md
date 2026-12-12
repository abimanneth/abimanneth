<div align="center">
    
<img src = "assets/images/banner/GitHub-abimanneth-banner.png" alt = "Abi Varghese - Java Solution Architect" width = "100%" />    
  
# Hi, I'm Abi 👋

### Java Backend Engineer | Microservices | Production Engineering

I build and study backend systems with a focus on **Java, Spring Boot, distributed systems, reliability, and application security**.

<p align="center">
  <a href="https://github.com/abimanneth">
    <img src="./assets/images/badge/GitHub-abimanneth-181717.svg" alt="GitHub">
  </a>
  <a href="https://www.linkedin.com/in/abimanneth">
    <img src="./assets/images/badge/LinkedIn-Connect-0A66C2.svg" alt="LinkedIn">
  </a>
</p>

</div>

---

## 👨‍💻 About Me

- Java backend developer with **15 years of professional development experience**.
- Focused on building maintainable APIs and service-oriented applications.
- Deepening expertise in **Java concurrency, Spring Boot, microservices, and system design**.
- Practising production engineering: performance troubleshooting, observability, resilience, and secure service communication.
- Currently developing hands-on labs and architecture designs around payment systems and distributed applications.


*I distinguish production experience from tools and topics currently being practised in labs. This profile is updated as hands-on work is completed.*

---

## 🔐 Security Engineering & DevSecOps Labs

Practical labs for securing Java/Spring Boot applications, service-to-service communication, dependencies, containers, and APIs.

### Application & Service Security

| Area | Technologies / Tools |
|---|---|
| TLS / SSL inspection | OpenSSL, `testssl.sh` |
| Certificate and keystore management | Java Keytool, X.509, CA certificates, PKCS12, JKS |
| Service-to-service security | TLS, mutual TLS (mTLS), keystores, truststores |
| Application authentication | Spring Security, OAuth 2.0, OpenID Connect (OIDC), JWT |
| Secrets management | HashiCorp Vault |
| Redis security | Redis ACL users, passwords, TLS certificates, secure client connectivity |
| Kafka security | Broker security configuration, authentication, TLS, authorization concepts |

### Software Supply Chain & Vulnerability Scanning

| Security activity | Tools |
|---|---|
| Dependency and vulnerability scanning | Grype, OWASP Dependency-Check |
| Software bill of materials (SBOM) | Syft, CycloneDX |
| Build and dependency controls | Maven Enforcer |
| Container image scanning | Grype |
| Source-code security | Semgrep, CodeQL |
| Secret scanning | Gitleaks |
| API security testing | OWASP ZAP |
| Kubernetes security assessment | kube-bench |

> Tool names describe the security toolset being explored. Individual tools should be represented as hands-on skills only when there is a corresponding lab, scan, configuration, or result to demonstrate.

### Security Lab Topics

- Generate a private Certificate Authority and issue server/client certificates.
- Inspect certificates, certificate chains, SANs, expiry, and TLS configuration.
- Configure Spring Boot HTTPS and service-to-service mTLS using PKCS12 keystores and truststores.
- Implement JWT-based authentication and explore OAuth2/OIDC flows.
- Configure Redis ACL users and TLS-only client connectivity.
- Practise Kafka authentication, TLS encryption, and authorization configuration.
- Generate and inspect SBOMs; scan dependencies and container images for known vulnerabilities.

---

## ⚡ Performance Engineering & Production Troubleshooting

Practical work focused on diagnosing slow services, JVM behaviour, resource usage, and application reliability.

### JVM Diagnostics & Profiling

| Purpose | Tools |
|---|---|
| JVM process and runtime diagnostics | `jcmd`, `jstat` |
| Heap and thread dump investigation | `jcmd`, VisualVM |
| JVM profiling | JProfiler, Java Flight Recorder (JFR) |
| Flight recording analysis | JDK Mission Control (JMC) |
| Heap dump analysis | Eclipse Memory Analyzer (MAT) |
| CPU and allocation profiling | async-profiler |

### Load Testing, Metrics & Observability

| Purpose | Tools |
|---|---|
| Load and stress testing | Apache JMeter |
| Metrics collection and alerting | Prometheus |
| Dashboards and visualization | Grafana |
| Distributed tracing | OpenTelemetry, Tempo |
| Centralized logs | Loki |
| Network-level troubleshooting | Wireshark |
| Kubernetes workload investigation | `kubectl`, Minikube, Podman |

### Production Troubleshooting Topics

- Analyse thread dumps, blocked threads, deadlocks, and thread-pool saturation.
- Investigate heap usage, garbage collection, memory pressure, and suspected memory leaks.
- Measure API latency and throughput under load.
- Troubleshoot database connection pools and slow application requests.
- Correlate metrics, logs, and distributed traces.
- Build Prometheus alerting rules and Grafana dashboards.
- Investigate container and Kubernetes resource limits, restarts, and deployment issues.

---

## 🏗️ Engineering Interests

- **Java concurrency:** thread safety, executors, CompletableFuture, virtual threads, and thread-dump analysis.
- **Microservices:** API design, service communication, resilience, distributed transactions, and event-driven architecture.
- **Payment systems:** idempotency, payment orchestration, provider integrations, webhook verification, and reconciliation.
- **Application security:** TLS/mTLS, certificate lifecycle, OAuth2/OIDC, JWT, secrets management, and secure configuration.
- **Production engineering:** JVM diagnostics, performance testing, metrics, logs, traces, and incident troubleshooting.

## 🚀 Selected Work

| Project / Area | Focus |
|---|---|
| [java-stream](https://github.com/abimanneth/java-stream) | Advanced Java Stream API practice |
| Payment Provider Architecture | Payment orchestration, idempotency, provider adapters, webhooks, and security design *(architecture lab)* |
| Secure Microservices Lab | Certificate Authority, PKCS12 keystores, truststores, TLS/mTLS, and Spring Boot service communication *(hands-on learning lab)* |

> More project links and architecture write-ups will be added as repositories are published and documented.

## 📦 Maven Projects & Libraries

### MiniLabX Weather SDK

A reusable Java weather SDK project.

- **Source repository:** [github.com/minilabx/weather-sdk](https://github.com/minilabx/weather-sdk)
- **Maven coordinates:**
  ```xml
  <dependency>
      <groupId>io.github.minilabx</groupId>
      <artifactId>weather-sdk</artifactId>
      <version>1.0.0</version>
  </dependency>
  ```
- **Maven publishing portal:** [Sonatype Central](https://central.sonatype.com/)

> Check the artifact's publication status in Maven Central before presenting it as publicly available. The GitHub link above is the source repository.

## 📚 Current Learning

- Java concurrency and JVM production troubleshooting
- Spring Boot production engineering and secure service-to-service communication
- Kafka security and event-driven system design
- Kubernetes operations and observability
- OpenSSL and Java Keytool certificate management