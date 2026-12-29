Most Java and Spring Boot teams do not have a vulnerability detection problem—they have a **decision problem**. Traditional SCA scanners emit hundreds of alerts per repository, treating an unused transitive library the exact same way as an internet-facing controller method.

When every CVE looks urgent, nothing actually is. Engineering loses sprints chasing false positives, and AppSec drowns in "won't fix" exceptions that won't survive an audit.

### The Gap in Existing Scanners

Modern dependency scanners are great at telling you *what* is sitting inside your `pom.xml` or `build.gradle`. Where they fall short is answering the two questions developers actually need before touching a line of code:

- **Is the vulnerable method actually reachable** from a real runtime entry point like `@RestController`, `@KafkaListener`, or `@Scheduled`?
- **What breaks if we upgrade?** A patch bump usually takes minutes; a major version jump with `javax.*` to `jakarta.*` namespace shifts can derail an entire sprint.

### Turning Evidence Into a Verdict

Reachability analysis shouldn't just be another column in a crowded security dashboard. **Reachability is the evidence; decisioning is the product.**

Instead of asking a developer to manually trace 14 transitive dependencies, each finding should resolve to a single, unambiguous action:

```text
// Verdict Output Example
jackson-databind  | Reachable: YES (OrderController) | Friction: LOW  -> UPGRADE NOW
spring-security   | Reachable: PROBABLE (Dynamic)    | Friction: HIGH -> DEFER + CONTROL
log4j-core        | Reachable: NO  (Dead path)       | Friction: MED  -> SUPPRESS (OpenVEX)
```

### Why Both Engineering and AppSec Win

When you pair bytecode-level call graphs with upgrade-effort modeling and expiring **OpenVEX** artifacts:

1. **Engineering reclaims sprint velocity.** Upgrades are prioritized by real exploitability and blast radius, not raw CVSS fear.
2. **AppSec gets audit-ready proof.** Instead of blanket "ignored" tickets, every deferred or suppressed CVE comes with a verifiable `not_affected` statement, call-graph evidence, and an automatic expiration date (TTL).
3. **Zero rip-and-replace required.** You can run this layer directly on top of existing CycloneDX SBOM or SARIF exports from Snyk, Dependabot, or Sonar—or run it standalone as your single source of truth.

> **Key takeaway:** Stop patching vulnerabilities your code never calls, and stop breaking builds on upgrades that can safely wait.
