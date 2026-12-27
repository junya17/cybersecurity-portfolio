# Cybersecurity Portfolio

**Independent research and engineering projects · [junya17](https://github.com/junya17)**

[日本語版 / Japanese](README.ja.md)

I explore practical cybersecurity through hands-on software development: network telemetry, digital forensics, privacy engineering, operating-system internals, and local AI-assisted analysis. My focus is on observable evidence, reproducible experiments, and explicit security boundaries.

> These are independent research and learning projects, not production-certified security products. Reported tests are documented development results, not independent audits.

## Featured projects

| Project | Focus | Status (2026-12-27) |
|---|---|---|
| [JUN AI Security Box](https://github.com/junya17/jun-security-box) | Network monitoring, signed trust configuration, local AI | v0.3.0 RC |
| [JUN Image Inspector](https://github.com/junya17/jun-image-inspector) | Image privacy, metadata, content provenance | v1.1.0 |
| [JUN Memory Lab](https://github.com/junya17/jun-memory-lab) | ARM64, virtual memory, macOS process analysis | v0.2 on main; [v0.3 PR #1](https://github.com/junya17/jun-memory-lab/pull/1) under review |
| [JUN WiFi Lab](https://github.com/junya17/jun-wifi-lab) | Wireless telemetry, time-series diagnostics | v0.5.0 |
| [JUN RAW Forensics](https://github.com/junya17/jun-raw-forensics) | Sensor-level image forensic research | v0.1.0 |

Version labels refer to the respective public README or review PR at the stated date; they do not imply a tagged release or commercial deployment.

### 1. JUN AI Security Box

[Repository](https://github.com/junya17/jun-security-box) · [Architecture and validation](https://github.com/junya17/jun-security-box#architecture) · [CI run](https://github.com/junya17/jun-security-box/actions/runs/51006853147)

**Purpose:** Investigate unexpected IPv4 ARP-neighbor changes on networks I own or am authorized to monitor.

**Stack:** Python, FastAPI, SQLite, Ed25519, SHA-256, optional Ollama/Qwen, Docker Compose, GitHub Actions.

```mermaid
flowchart LR
    A["Neighbor observations"] --> B["Rule-based detection"]
    T["Verified signed trust config"] --> B
    B --> C[("SQLite event queue")]
    C --> D["Optional local LLM"]
    C --> E["Local dashboard"]
    D --> C
```

- Signed baseline and trusted device registry; public-key fingerprint verification.
- Rule-based anomaly detection, transactional event persistence, restart-aware deduplication, monitoring heartbeat, and health/readiness endpoints.
- A non-root container and isolated synthetic-data demo.
- AI recommendations remain advisory: the model cannot authorize devices, alter trust data, or block traffic.

**Evidence:** The project README reports 19 passing test scripts and successful Python 3.11/3.12 and Docker CI, plus synthetic-data checks for tampered configuration rejection and recovery behavior.

**Limits / next steps:** ARP observations can be stale or spoofed, so alerts are not proof of intrusion. The dashboard has no authentication and must remain local. Real-network field validation, independent review, long-term retention, and more robust event correlation remain future work.

### 2. JUN Image Inspector

[Repository and verification details](https://github.com/junya17/jun-image-inspector)

**Purpose:** Inspect JPEG files before sharing, identify privacy risks, and evaluate available content provenance while preserving originals.

**Stack:** Python, FastAPI, ExifTool, c2patool, JPEG/JUMBF/MPF parsing, SHA-256, pixel and ICC integrity checks.

- EXIF, XMP, IPTC, and GPS inspection; selective metadata removal with original preservation.
- C2PA signature verification and certificate trust evaluated separately.
- Binary comparison, embedded-image structure inspection, and supported HDR gain-map metadata analysis.
- Fail-closed protections for detected C2PA and MPF structures, process timeouts, and input checks.

**Evidence:** The v1.1.0 README reports 17/17 regression tests, 4/4 HDR API input checks, 6/6 normal JPEG cleaning regression checks, and original-file integrity/protection checks. Initial Gitleaks and pip-audit checks reported no findings of the types tested; Bandit reported zero high/medium and eight low findings. Historical checks are not a security guarantee.

**Limits / next steps:** JPEG only; format and HDR coverage remain limited. Missing provenance is not evidence of no AI use, and valid provenance does not establish the truth of an image. Expand malformed-input tests, isolate untrusted decoding, and improve structured privacy reports.

### 3. JUN Memory Lab

[Repository](https://github.com/junya17/jun-memory-lab) · [v0.3 review PR](https://github.com/junya17/jun-memory-lab/pull/1)

**Purpose:** Connect ARM64 instructions and OS memory-protection concepts to practical, read-only macOS memory telemetry.

**Stack:** JavaScript ES modules, HTML/CSS, shell, Node.js tests, macOS vm_stat/sysctl/memory_pressure and vmmap (v0.3).

- **v0.2 on main:** instruction stepping, MMU/page translation, ASID-aware TLB, stack/heap, conceptual NX/ASLR/PAC, aggregate memory statistics and snapshot comparison.
- **v0.3 review:** PID-level RSS/VSZ, RSS time-series, explicit history import/export, growth heuristics with process identity and reboot/missing-sample handling, vmmap region and current/maximum permissions aggregated without exposing paths or addresses.

**Evidence:** The v0.2 README reports live collection/import on an ARM64 Mac. The v0.3 PR documents successful Node/shell checks and a synthetic browser smoke test.

**Limits / next steps:** v0.3 was open and unmerged on the reference date; real macOS process collection and vmmap behavior were not yet validated. Growth flags are not evidence of a leak or attack. Validate permission restrictions, sample intervals, and real hardware before merging.

### 4. JUN WiFi Lab

[Repository and mathematical model](https://github.com/junya17/jun-wifi-lab)

**Purpose:** Observe changes in wireless connection quality and investigate signal drops or channel overlap in a local dashboard.

**Stack:** Python, CoreWLAN, FastAPI, SQLite, pytest, JavaScript.

- RSSI, noise, SNR, channel/bandwidth analysis, latency, packet loss, and throughput measurements.
- v0.5.0: periodic telemetry, SQLite history, time-series charts, heuristic anomaly events, and event navigation.
- Scan-specific IDs; application-level scan results omit SSIDs and BSSIDs.

**Evidence:** The README describes tests for signal calculations, channel overlap, recommendation logic, snapshot management, and mocked APIs, with macOS CI configured.

**Limits / next steps:** Estimated overlapping power is not measured interference or airtime. Signal anomalies do not establish attacks or root causes. Expand repeatable test scenarios and wireless-security diagnostics.

### 5. JUN RAW Forensics

[Repository and analysis modules](https://github.com/junya17/jun-raw-forensics)

**Purpose:** Study sensor-level characteristics of RAW images beyond editable metadata.

**Stack:** Python, statistical signal processing, FFT, SHA-256, CLI, JSON.

- Sensor histograms, entropy, Bayer patterns, quantization, signal-dependent noise, spatial correlation, frequency and residual analysis.
- JSON forensic reports, source hashing, read-only arrays, overwrite protection, and isolated analysis-module error handling.

**Evidence:** The README documents 71 automated tests and a passing-test badge.

**Limits / next steps:** This is a research prototype, not an authenticity or AI-image classifier. Statistical anomalies alone do not prove manipulation. Establish camera-specific reference datasets, scientific benchmarks, and decoder isolation.

## Research note: Image metadata and privacy

A controlled approach to image sharing should distinguish metadata, provenance, and visible image content.

- EXIF is not the only storage location for personal information: XMP, IPTC, embedded previews, and document identifiers may also be relevant.
- An exploratory comparison of two Lightroom-export metadata logs showed that some shooting information remained in XMP/IPTC after EXIF fields were omitted. C2PA-related fields were visible in one log but not the other.
- This was a log-level observation, not independent binary or signature validation. Export settings, dimensions, and platform processing differed; no causal claim about social-media AI labels is made.
- Keep original files intact; inspect public copies locally, minimize unnecessary personal metadata, and preserve or honestly disclose provenance according to applicable requirements.
- Future experiments will control source, edits, export settings, and resolution, and compare actual files and signature-validation results.

## Related systems projects

| Repository | Focus | Boundary |
|---|---|---|
| [Inside My Computer](https://github.com/junya17/inside-my-computer) | C/libproc, Python/FastAPI, Canvas; sampled per-thread CPU and state timelines | Early macOS prototype; permission and sampling limitations |
| [MINI EDR for macOS](https://github.com/junya17/mini-edr-macos) | Python process start/exit monitoring, PID/PPID and process identity | Educational monitor; no threat detection or blocking |
| [JUNYA System Monitor](https://github.com/junya17/junya-system-monitor) | psutil/rich and vm_stat; CPU, memory, swap, network and process metrics | v0.5; resource metrics are not a security verdict |

## Technical skills demonstrated

| Area | Evidence |
|---|---|
| Python, REST APIs, local dashboards | Security Box, Image Inspector, WiFi Lab |
| Cryptographic integrity and trust boundaries | Ed25519 signatures, SHA-256, C2PA validation |
| Security telemetry and durable event processing | ARP observations, RSSI/SNR, SQLite queues and time series |
| OS and low-level concepts | ARM64, virtual memory, process permissions, C/libproc |
| Digital forensics and privacy | JPEG metadata/structure, sensor statistics, original-file preservation |
| AI-assisted security engineering | Local LLM analysis separated from authoritative decisions |
| Reproducible development | Git, pull requests, automated tests, CI, containerized demos and documented limitations |

## Next milestones

- Validate Memory Lab v0.3 with real macOS data and document permission limitations before merging.
- Improve Security Box reproducible demonstrations, event correlation, retention and false-positive evaluation.
- Expand Image Inspector malformed-input and provenance tests; produce anonymized research examples.
- Establish reference datasets and repeatable evaluations for WiFi Lab and RAW Forensics.
- Improve bilingual documentation, architecture explanations and demonstrations.

## Responsible disclosure and scope

Use monitoring only on systems and networks you own or are authorized to inspect. Do not include secrets, real network identifiers, or private media in public reports.

No production deployment, independent security audit, confirmed attack prevention, vulnerability disclosure, or commercial-user count is claimed here.

For project-specific installation instructions, evidence, and limitations, consult the linked source repositories. This portfolio summarizes their documented state as of December 27, 2026.

[GitHub profile](https://github.com/junya17)
