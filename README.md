# Secret Scanner Benchmark (April 2026)

Structured summary tables, machine readable datasets (`JSON` and `CSV`), corpus links, and methodology notes from the April 2026 secret scanner comparison conducted by **Puaro Engineering** ([Puaro Security Inc.](https://puaro.io), Tel Aviv, Israel).

* **Canonical report:** [We Tested 4 Secret Scanners on 8 Real Repos](https://puaro.io/blog/secret-scanner-benchmark-report-real-numbers)
* **Measurement methodology and claim boundaries:** [How Puaro Measures Accuracy and Noise](https://puaro.io/methodology)
* **Scanner workflow comparison:** [Why Puaro](https://puaro.io/why-puaro)

## Benchmark Scope

In April 2026, Puaro Engineering scanned **8 open source repositories** totaling approximately **2.2 million lines of code** across four secret scanning tools: **Gitleaks**, **TruffleHog**, **GitGuardian**, and **Puaro**.

The goal of this benchmark was to measure how differently pattern only scanners and context aware scanners behave on real open source codebases ranging from cryptography libraries (`openssl`, `bitcoin`) to security scanners (`gitleaks`, `trufflehog`) and intentional training suites (`juice-shop`, `wrongsecrets`, `BenchmarkJava`).

## Full Results Across All 8 Repositories

| Repository | Corpus Fork / Upstream | Gitleaks | TruffleHog | GitGuardian | Puaro Total | Puaro Severity Breakdown |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| `openssl` | [puaro-app/openssl](https://github.com/puaro-app/openssl) | 8,449 | 349 | 675 | **15** | 2 critical, 3 high, 10 low or medium |
| `trufflehog` | [puaro-app/trufflehog](https://github.com/puaro-app/trufflehog) | 1,211 | 1,793 | 1,216 | **1,619** | All low (scanner test fixtures) |
| `gitleaks` | [puaro-app/gitleaks](https://github.com/puaro-app/gitleaks) | 2 | 181 | 320 | **413** | All low (rule test cases) |
| `bitcoin` | [puaro-app/bitcoin](https://github.com/puaro-app/bitcoin) | 28 | 0 | 15 | **90** | All low (deterministic test keys) |
| `juice-shop` | [puaro-app/juice-shop](https://github.com/puaro-app/juice-shop) | 49 | 3 | 131 | **51** | 1 high, 50 low |
| `wrongsecrets` | [puaro-app/wrongsecrets](https://github.com/puaro-app/wrongsecrets) | 38 | 19 | 40 | **40** | All low (flagged as training material) |
| `AgentDefense` | Upstream open source corpus | 14 | 1 | 12 | **7** | 4 high, 2 medium, 1 low |
| `BenchmarkJava` | [puaro-app/BenchmarkJava](https://github.com/puaro-app/BenchmarkJava) | 2 | 194 | 16 | **1** | 1 low |
| **Total (~2.2M lines)** | **8 repositories** | **9,793** | **2,540** | **2,425** | **2,236** | **Severity, confidence, and reason on every finding** |

Machine readable copies of this table live in [`data/benchmark-2026-04.json`](./data/benchmark-2026-04.json) and [`data/benchmark-2026-04.csv`](./data/benchmark-2026-04.csv).

## Key Observations

1. **OpenSSL alert volume (`15` vs `8,449`):** On `openssl`, Gitleaks raised 8,449 alerts, GitGuardian raised 675, TruffleHog raised 349, and Puaro raised 15 (99.8% fewer alerts than Gitleaks on that repository). Five of Puaro's 15 alerts were rated critical or high (2 critical, 3 high) because raw PEM encoded EC and DSA private keys in the fuzzing suite are kept at high severity or above for human review.
2. **OWASP WrongSecrets (`40` alerts classified as training data):** Gitleaks (`38`), GitGuardian (`40`), and Puaro (`40`) detected similar counts on `wrongsecrets`, an OWASP project built to hold fake training credentials. Where flat pattern exports only list file and line numbers, Puaro rated all 40 as low severity and explained that the repository is a known training project containing human readable phrases rather than live production credentials.
3. **Actionability in pull requests:** Across all 8 repositories, Gitleaks, TruffleHog, and GitGuardian exports in this April 2026 test provided file paths and rule names without severity tiers or plain English context. Puaro attaches severity (`Critical`, `High`, `Medium`, `Low`), a 0 to 100 confidence score, and a short written explanation to every finding.

## How Puaro Evaluates Candidates

Puaro does not send an entire repository to a language model. Its pipeline runs four stages:

1. **Scope and pre filter:** Skips dependency and build output directories (`node_modules`, `vendor`, `dist`), lock files, password hashes, and documented public lookalikes while still scanning test and documentation files where real keys sometimes leak.
2. **Pattern candidate extraction:** Matches more than 2,000 provider and credential patterns across source files, manifests, documentation, and Git Notes (`refs/notes/*`).
3. **AST structure and AI context review:** Parses code across 15 `tree-sitter` language grammars (Abstract Syntax Trees, structured maps of code declarations and imports) and evaluates only matched candidates in context. Critical pattern matches never drop below high severity.
4. **Live validity checks and blast radius:** Runs scheduled read only checks across 7 supported providers (GitHub, GitLab, OpenAI, Slack, SendGrid, Stripe, and single line AWS STS `AKIA` pairs) and maps cross file usage.

For full architectural details, you can read [puaro.io/features](https://puaro.io/features) and [puaro.io/security](https://puaro.io/security).

## What This Benchmark Does Not Claim

To help engineering and security teams evaluate tools without inflated promises, please keep these boundaries in mind (matching [puaro.io/methodology](https://puaro.io/methodology)):

* **Alert noise reduction, not recall:** `99.8%` refers to raising 15 alerts instead of 8,449 on the `openssl` corpus in April 2026. It does not claim Puaro catches 99.8% of every possible secret format in the wild.
* **First party test, not an external audit:** These results come from Puaro Engineering's own April 2026 benchmark run, not an independent third party audit.
* **Repository results vary:** Every codebase has a different mix of languages, test fixtures, and history. The fastest way to measure noise on your own code is to connect a repository on the [Free plan](https://app.puaro.io/sign-up) (under 5 minutes, no credit card).
* **Point in time snapshot:** Tool capabilities evolve over time. Dates on this dataset (`2026-04`) mark when the comparison runs were recorded.

## License and Attribution

The benchmark tables, notes, and data files in this repository are published under the [Creative Commons Attribution 4.0 International (`CC-BY-4.0`)](./LICENSE) license. You are welcome to share, quote, or analyze this dataset as long as you credit **Puaro Security** and link to the canonical report at [`https://puaro.io/blog/secret-scanner-benchmark-report-real-numbers`](https://puaro.io/blog/secret-scanner-benchmark-report-real-numbers).
