## Hi -- I'm Adeesh 👋

I'm a **Computer Science student @ UBC (Expected May 2028)** based in **Vancouver**, focused on **backend / infrastructure** and **AI systems** (agentic workflows, evals, RAG). I like building systems that are **measurable, debuggable, and shippable**--from tool-driven LLM agents and the benchmarks that grade them to production serverless backends.

- **RAN Reliability Engineer Co-op @ Ericsson** (May 2026 -- present) -- agentic Jira-to-MR workflow on Amazon Bedrock, plus the benchmark and tuner that measure and improve it
- **Ex Software Developer Co-op @ Nokia** -- agentic workflows + RAG for alarm triage (LangGraph/ReAct, MCP tool servers, pgvector eval)
- **Founder / Developer @ Vetra** -- iOS + firmware + AWS serverless backend for connected devices

📍 Vancouver, BC  
🔗 LinkedIn: [adeesh-devanand][linkedin]  
🌐 Vetra: [myvetra.ca][vetra_site] · [GitHub Org][vetra_org]

---

## Experience highlight: Ericsson (Agentic dev workflow + evals)

On the Cloud RAN team, building AI developer automation for the ENI platform.

- Co-built an agentic Jira-to-MR workflow on Amazon Bedrock: a custom tool-use agent loop, Jira/GitLab MCP tools and a GitLab CI fix-until-green loop, cutting median ticket-to-review time by ~20%
- Built **TicketBench**: ~400 closed Jira tickets replayed through GitLab CI in fresh sandboxes, scored by hidden tests and a confidence-gated LLM judge; the baseline clears 48% of tickets under pass^3
- Built LLM-guided tuning (GEPA/DSPy for prompts, Optuna for model and tool search), raising pass^3 from 48% to 57% on a frozen holdout
- Integrated Argo CD into GitLab CI/CD so each open merge request gets an ephemeral Kubernetes pod for live build checks

---

## Featured: Vetra (iOS + Firmware + AWS)

A full-stack product spanning **hardware**, **mobile**, and **cloud**.

- 🌐 Product site: [myvetra.ca][vetra_site]
- 🧩 Code + docs hub: [github.com/my-vetra][vetra_org]

**Backend (AWS):** API Gateway + Lambda + DynamoDB + Cognito (OAuth2 + federation), RBAC authorizer, single-table access patterns, transactional writes.

**App (iOS):** SwiftUI + CoreBluetooth + CoreData + XCTest (unit, fuzz, edge-case, UI), MVVM (MainViewModel), BluetoothManager + SyncBridge (BLE parsing), repository pattern (PuffRepo, PhaseRepo, SessionLifetimeRepo), offline-first storage, Info.plist permissions + entitlements, Xcode scheme + xcodebuild.

**Firmware (ESP32-C3):** Arduino + PlatformIO + BLE (diagnostic logs) + NVS (epoch persistence), GPIO ISR flagging, DebounceManager in main loop, puff-count state machine, coil lock/unlock, deep-sleep (ext1 GPIO HIGH wake), ring-buffer logging.

*(Pinned repos below: iOS app + firmware + backend components.)*

---

## Side projects

**[Trading framework][trading]** -- backtest and paper-trading framework for several bots on one IBKR account
- Account layer with virtual sub-accounts, position caps, a HALT file and an audit log; Bedrock LLM layer with a cached call interface
- Hardened trading host: separate Unix users and an iptables owner match so only the broker process can reach the order port
- Tested an LLM multi-agent trading desk against rule-based baselines, then moved to rule-based strategies; results and lessons in the README

**[LoftMeter][loftmeter]** -- iPhone app measuring motorcycle wheelie angle from the gyro and accelerometer
- Pure Swift core with no platform imports, so the same pipeline runs live, in replay and in tests on Linux
- `motolog` CLI replays recorded rides; config is versioned into every log so a run replays exactly
- Tested on a real bike; published as a reference project

---

## Experience highlight: Nokia (Agentic RAG + Infra)

Built a prototype **agentic pre-diagnostic workflow** for Kafka alarms in Nokia's NSP.

- LangGraph + ReAct workflows with human-in-the-loop interrupts + guardrails
- MCP tool servers wrapping SSH / Kafka / PostgreSQL into a reusable tool layer
- pgvector RAG over runbooks; evaluated retrieval quality (Recall@k / nDCG) + evidence checks
- CI/CD pipelines; published to ACR + deployed on Azure Container Apps

---

**Toolbox:** 
[<img alt="Python" width="16px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/python/python.png" />][python] Python ·
[<img alt="Java" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" />][java] Java ·
[<img alt="C++" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" />][cpp] C++ ·
[<img alt="Swift" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/swift/swift-original.svg" />][swift] Swift ·
[<img alt="SQL" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" />][sql] SQL ·
[<img alt="Bash" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" />][bash] Bash ·
[<img alt="PostgreSQL" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" />][postgres] PostgreSQL ·
[<img alt="Docker" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" />][docker] Docker ·
[<img alt="Kubernetes" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kubernetes/kubernetes-plain.svg" />][kubernetes] Kubernetes ·
[<img alt="GitLab" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/gitlab/gitlab-original.svg" />][gitlab] GitLab CI ·
[<img alt="Kafka" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apachekafka/apachekafka-original.svg" />][kafka] Kafka ·
[<img alt="FastAPI" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" />][fastapi] FastAPI ·
[<img alt="AWS" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" />][aws] AWS ·
[<img alt="Azure" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg" />][azure] Azure ·
[<img alt="PyTorch" width="16px" src="https://pytorch.org/assets/images/pytorch-logo.png" />][pytorch] PyTorch ·
[<img alt="NumPy" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" />][numpy] NumPy ·
[<img alt="Pandas" width="16px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" />][pandas] Pandas

[python]: https://www.python.org/
[java]: https://www.oracle.com/java/
[cpp]: https://isocpp.org/
[swift]: https://www.swift.org/
[sql]: https://www.postgresql.org/
[bash]: https://www.gnu.org/software/bash/
[postgres]: https://www.postgresql.org/
[docker]: https://www.docker.com/
[kubernetes]: https://kubernetes.io/
[gitlab]: https://docs.gitlab.com/ee/ci/
[kafka]: https://kafka.apache.org/
[fastapi]: https://fastapi.tiangolo.com/
[aws]: https://aws.amazon.com/
[azure]: https://azure.microsoft.com/
[pytorch]: https://pytorch.org/
[numpy]: https://numpy.org/
[pandas]: https://pandas.pydata.org/

---

## Links
- LinkedIn: [adeesh-devanand][linkedin]
- Vetra: [myvetra.ca][vetra_site] · [github.com/my-vetra][vetra_org]

[linkedin]: https://www.linkedin.com/in/adeesh-devanand
[vetra_site]: https://myvetra.ca/
[vetra_org]: https://github.com/my-vetra
[trading]: https://github.com/Adeesh-devanand/trading-framework
[loftmeter]: https://github.com/Adeesh-devanand/motorcycle-wheelie-app

---
