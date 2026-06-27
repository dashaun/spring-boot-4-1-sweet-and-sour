<!-- .slide: data-background-color="#191e1e" -->

# Live Demos

### Trivy + SBOM scanning

Notes:
8 min — walk through live demo, explain what to show. Use ~/fun/dashaun-tanzu/saa-cves-2-6-trivy-demo.

---

## Demo 1: Application Advisor + Trivy

See `~/fun/dashaun-tanzu/saa-cves-2-6-trivy-demo`

**Goal**: Show end-to-end upgrade and CVE reduction

```
Setup:
├── Spring Boot 2.6 (Java 8)
├── Trivy DB warmed
└── Trivy SBOM scan ready

Steps:
1. Build app + generate CycloneDX SBOM
2. Run Trivy scan → capture CVE count  
3. Apply Application Advisor upgrade to Spring Boot 4.0
4. Rebuild + regenerate SBOM
5. Run Trivy scan again → compare CVEs
6. Show: % reduction in dependencies, startup time, memory, CVEs
```

**Key output**: Side-by-side comparison table (CVE counts, metrics)

---

## Demo 2: SBOM exposure + /actuator/sbom

Add:
```xml
      <plugin>
        <groupId>org.cyclonedx</groupId>
        <artifactId>cyclonedx-maven-plugin</artifactId>
      </plugin>
```



**Goal**: Show how Spring Boot exposes SBOM natively

```bash
# Add CycloneDX plugin → build jar
./mvnw clean package

# Start app with actuator exposed  
./mvnw spring-boot:run -Dmanagement.endpoints.web.exposure.include=sbom,info

# Fetch and inspect
http localhost:8081/actuator/sbom/application | jq .
```

> Generating /actuator/sbom for Spring Boot has existed since Spring Boot 3.3.0
