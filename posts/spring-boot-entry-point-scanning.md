Generic Java call-graph tools often struggle with Spring Boot applications. Why? Because Spring wires controllers, listeners, and scheduled tasks through **annotations and dependency injection** rather than explicit `main()` calls.

If you run a naive static call graph on a Spring Boot service without seeding those framework entry points first, almost every method in the application will look unreachable.

### Anatomy of a Spring Boot Fat JAR

When analyzing compiled bytecode (no source code required), a Spring Boot executable JAR neatly separates your code from third-party libraries:

- **`BOOT-INF/classes/`** — Your application bytecode, configuration, and Spring beans.
- **`BOOT-INF/lib/`** — All resolved runtime and transitive dependency JARs.

Scanning `BOOT-INF/classes/` first lets you build a lightweight entry-point map in seconds before running heavier graph traversal.

### Core Entry-Point Annotations to Seed

Use a fast bytecode reader like **ASM** or **SootUp** to scan class and method annotations for every external or automated trigger:

- **HTTP / Web:** `@RestController`, `@Controller`, `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`
- **Messaging:** `@KafkaListener`, `@RabbitListener`, `@JmsListener`
- **Background & CLI:** `@Scheduled`, `CommandLineRunner.run()`, `ApplicationRunner.run()`, and `main(String[] args)`

```java
// Conceptual entry-point seed filter (ASM / SootUp)
Set<String> ENTRY_ANNOTATIONS = Set.of(
    "Lorg/springframework/web/bind/annotation/RestController;",
    "Lorg/springframework/web/bind/annotation/RequestMapping;",
    "Lorg/springframework/kafka/annotation/KafkaListener;",
    "Lorg/springframework/scheduling/annotation/Scheduled;"
);
```

### Handling Call-Graph Traversal Safely

Once entry points are seeded, run a fast graph algorithm like **Class Hierarchy Analysis (CHA)** or **Rapid Type Analysis (RTA)** via SootUp from those roots toward the vulnerable class/method signatures listed in OSV or NVD.

Because Java and Spring Boot rely heavily on runtime magic, build **explicit fail-safes** into your engine:

1. **Flag dynamic dispatch:** Detect calls to `Class.forName()`, `Method.invoke()`, or Spring Expression Language (SpEL) evaluation. When present in the call path, mark reachability as `PROBABLE` (`0.60`) rather than `UNREACHABLE`.
2. **Isolate each scan:** Run bytecode loading and graph construction inside an ephemeral, network-restricted worker container with no egress. Pre-fetch CVE, CISA KEV, and EPSS feeds on the host.
3. **Output clean evidence:** Persist only the summary—entry points checked, shortest call path (if found), and timestamp—so you can emit a verifiable **OpenVEX** JSON bundle immediately after the job completes.

> With Spring-aware entry-point seeding, static reachability becomes fast enough to run on every pull request—and accurate enough for AppSec teams to actually trust the output.
