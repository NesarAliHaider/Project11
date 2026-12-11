# **PurpleLoop — 5-Version Master Documentation** 

Nov 21, 2026 · @PMICS 

## **1. Merge method and source map** 

Tumi je 4ta PDF ar old/new/extra version dile, sobgula ekhane 5 ta PurpleLoop version-e merge kora hoyeche: V1 = 12 week-e locked, V2 theke V5 = calendar lock nai kintu time hisab kora ache. 

|Tag|Source|Ki dilo|Kothay boslo|
|---|---|---|---|
|OLD|Old PurpleLoop idea (integrated<br>platform: SIEM, CTI,<br>vulnerability, SOAR,<br>FastAPI/React/PostgreSQL/Elasti<br>csearch/scikit-learn, risk score) +<br>SentinelAI project + all-in-one AI<br>cyber project ideas|Platform, triage, AI analyst,<br>anomaly ML, RBAC, dashboard,<br>risk scoring, XAI/federated ideas|V4 (network/IDS<br>track), V5<br>(platform/product<br>track)|
|NEW|Telemetry-constrained<br>PurpleLoop (Qwen3-4B, DuckDB<br>+ Parquet, Streamlit, 8<br>differences)|Telemetry profile, RAG, repair<br>loop, mutation, budgeted<br>optimizer, benign corpus, 1B-8B<br>curve|V1 core, extended in<br>V2-V3|
|C|Claude Final Architecture and<br>Thesis Blueprint|S0-S10 pipeline, live emulation,<br>Outlines/GBNF, ILP + greedy,<br>model scale study, E1-E8<br>experiments|V1 (aliases), V2-V3|
|G|GPT Integrated Blueprint|M1-M13 modules, FastAPI, data<br>schemas, leakage control,<br>abstention, drift/audit, threat<br>model|V1 spec, V5|
|P|12-Week Proposal|9 objectives, 6 RQs, 5-case MVP,<br>weekly plan, host-hour FP<br>accounting|V1 schedule|
|L|Literature Review PDF|25 papers, 6 theses, 9 repos, 9<br>datasets, 7 books/docs, 6 gaps|Resource tables in<br>every version|
|M|DRAGON Master + Unified<br>Master (DRAGON v1-v6, Unified<br>V1-V9)|Overlap table, version roadmap,<br>claim-discipline rules|Base of the 5-<br>version split|
|R|Earlier research-collection<br>answers(GitHub lists,Wraith,|Similar projects and baselines|Resource tables;<br>items not|

|Tag|Source|Ki dilo|Kothay boslo|
|---|---|---|---|
||PurpleForge, Detection-as-Code||independently|
||Lab, etc.)||verified are flagged|

### **Merge rules** 

- Kono feature silently drop hoyni. Duplicate idea = ekta implementation. 

- Duita source conflict korle ekta Base lane (oi version-e build hoy), arekta Addition lane (porer version ba alternate arm). 

- Base lane pick: je option beshi auditable, 12 week-e shesh kora jay, ar claim-e beshi honest. 

- Jei extra feature kono version-er dependency-r sathe beshi mile, sheitai oi version-e boshano hoyeche, calendar-e noy. 

- Kono performance ba novelty claim ekhane kora hoyni; shob claim experiment-er por. 

### **How the 9 + 6 older versions fold into 5** 

|New version|Absorbs<br>from<br>DRAGON<br>(v1-v6)|Absorbs from Unified<br>(V1-V9)|Extra/OLD material|
|---|---|---|---|
|V1|v1|V1|Dashboard, one SIEM export, before/after<br>report, ranker pilot, schema-drift check|
|V2|v2|V2 (scale start), V3<br>(robustness)|FastAPI, three exports, live mutation, model<br>scale study|
|V3|v3|V4 (portfolio), V5<br>(multi-engine), V6<br>(Linux)|Detection-as-code CI, backend matrix, full<br>ranker|
|V4|v4|V6 (macOS,<br>network), V8 (cloud,<br>EDR)|CTI-REALM runs, IDS track, SentinelAI-style<br>anomaly + XAI as optional ML track|
|V5|v5, v6|V7 (enterprise), V9<br>(autonomous)|SentinelAI AI analyst, React SOC UI, PostgreSQL,<br>RBAC/JWT, risk scoring, platform context graph,<br>federated option|

### **Conflicts resolved** 

|Topic|Conflict|Decision|
|---|---|---|
|Repair cap|C: 3, P: 2, L: 0/1/3|V1 primary = max 2 revisions (fair paired arms); V2|
|||sweeps 0, 1, 2, 3|
|FP unit|per 10k events vs<br>per 1,000 host-hours|Primary = unique benign alerts per 1,000 host-hours|

|Topic|Conflict|Decision|
|---|---|---|
||vs per host-day|with raw numerator + host-hours; host-day derived|
|Optimizer guarantee|C: constant-factor<br>guarantee|Holds only for additive cost. With deduplicated<br>(union) false alerts, no guarantee is claimed; exact<br>solver is the reference and optimality gap is<br>reported|
|Hypothesis wording|C: strong, P/G:<br>neutral|Neutral; each reported supported / unsupported /<br>undetermined|
|Attack data|C: live emulation, P:<br>recorded ingest|V1 = own Atomic captures taken once in the<br>snapshot VM and imported by manifest; live runner<br>in V2|
|Hardware|17 GB vs 16 GB vs 32<br>GB|Plan 16 GB minimum with sequential stages; 24-32<br>GB recommended; log peak RAM every run|
|Timeline|6 months vs 16<br>weeks vs 12 weeks|12-week V1 authoritative; the rest is in section 2|

## **2. Roadmap and time calculation** 

5 ta version mot 106 theke 136 week lagbe (proay 24 theke 31 mash), ek jon manush 30 ghonta/week dhore; sudhu V1 = 12 week locked, 480 ghonta. 

|Version|Theme|Weeks|Hours|Cumulative<br>weeks|Cumulative<br>days|Reasonable<br>stop point|
|---|---|---|---|---|---|---|
|V1|Verified Core:<br>Windows endpoint,<br>offline replay|12<br>(locked)|480 (40<br>h/week)|12|84|MSc thesis +<br>workshop<br>paper|
|V2|Live Lab and<br>Mutation: auto<br>emulation, live<br>mutation, model<br>scale study|16-20|480-600|28-32|196-224|Workshop /<br>conference<br>paper|
|V3|Scale, Rigor and<br>Portability: 60<br>techniques, second<br>corpus, cross-engine,<br>Linux, portfolio study|22-28|660-840|50-60|350-420|Strong<br>conference<br>paper +<br>dataset<br>release|
|V4|Beyond Windows<br>Sigma: CTI reports,<br>cloud,EDR/KQL,|24-32|720-960|74-92|518-644|Journal<br>extension|

|Version|Theme|Weeks|Hours|Cumulative<br>weeks|Cumulative<br>days|Reasonable<br>stop point|
|---|---|---|---|---|---|---|
||network IDS, macOS,<br>optional ML track||||||
|V5|Autonomous SOC<br>Platform and<br>Community:<br>continuous loop,<br>triage, RBAC,<br>benchmark, fine-<br>tuned model|32-44|960-<br>1,320|106-136|742-952|Product /<br>open-core /<br>community|

Total = 3,300 theke 4,200 ghonta; calendar-e 742 theke 952 din. 

### **How the numbers were calculated** 

- V1: 12 weeks x 40 h = 480 h. Breakdown is in section 3 (hours budget). Jodi tumi shudhu 25-30 h/week dite paro, tahole 12 week = 300-360 h, tokhon Must + Should (section 3 cut lines) hobe, Could ar kichu Should drop hobe. 

- V2 theke V5: 30 h/week dhora hoyeche (thesis-er pore part-time). Weeks = hours / 30, uporniche range rakha hoyeche. 

- Months = weeks / 4.345. 106 weeks = 24.4 mash, 136 weeks = 31.3 mash. 

- V4 ar V5-er range choto-boro beshi, karon cloud account, external dataset ar reviewer-er opor depend kore. 

- Do jon thakle V3-V5 calendar proay 30-40% kombe (assumption, measure kora noy; V1 e noy karon labeling ar thesis ekjoner kaj). 

- Purono DRAGON roadmap total 88-112 week chhilo. Ekhon 106-136 week, karon OLD/extra feature (platform track, SentinelAI-style AI analyst, enterprise workflow, fine-tuned model, CAR/ADS templates) add hoyeche: proay 18-24 week extra. 

- Cross-check: V1 + V2 = 28-32 week, Claude blueprint-er 6 mash (26 week) plan-er kachakachi. GPT blueprint-er 16 week plan V1-er feature + kichu live-lab item, kintu locked scope discipline chhara. 

### **Gates between versions** 

|Gate|Must be true before next version starts|
|---|---|
|V1 to V2|V1 completion gate passed (section 3), locked test run once, independent rerun<br>reproduces numbers|
|V2 to V3|At least 30 techniques with per-technique numerators/denominators, live runner<br>stable, repair sweep + model scale study done|
|V3 to V4|Second independent corpus, cross-engine agreement report, drift test done,<br>benign exposure documented|

|Gate|Must be true before next version starts|
|---|---|
|V4 to V5|At least one non-Windows or non-Sigma source with its own labels, benign<br>exposure and field profile|
|V5 done|Human-governed autonomy: every automatic action has an audit trail and an<br>approval record|

## **3. Version 1 — Verified Core (12 weeks, locked)** 

V1 holo Windows endpoint-er jonno offline replay-verified Sigma detection engineering: 16 objectives, 13 module, 33 feature, 8 ta research question, 480 ghontay 12 week-e shesh hobe. 

### **3.1 Overview** 

PurpleLoop V1 ekta local-first, evidence-grounded loop: recorded Windows telemetry theke observed field-er profile banay, local LLM diye Sigma rule likhay, rule-ta labeled attack ar benign recording-e chalay, bhul-er proman theke max 2 bar repair kore, reviewed variation-e robustness dekhe, shesh e false-alert budget-er moddhe best rule portfolio bachay. Central claim: rule tokhoni trusted jokhon seta real telemetry-te execute hoyeche. Verification-i contribution, generation noy. 

- Scope lock: Windows 10/11 ba Server test VM, Sysmon + selected Windows Event Logs, raw EVTX. 

- Campaign: 8-15 safe technique, protiti-te 3-5 independent capture; week 4-e 5-case MVP. 

- Execution: offline replay only; Hayabusa primary, Chainsaw cross-check on supported subset; kono production deployment nai. 

- Input: technique ID + chhoto CTI excerpt + nijer capture; output: verified Sigma, evidence bundle, portfolio, report. 

- Out of V1: Linux/macOS/cloud/EDR, correlation rules, Caldera chains, 60-technique campaign, full 1B-8B sweep, enterprise integration (sob later version-e). 

Flow: select case, run manifest, ingest own Atomic capture, EVTX to Parquet, label, profile, retrieve (RAG), generate, validate (parse, field check, attack replay, benign replay), repair (max 2), variation test, portfolio, analyst review, export and report. 

### **3.2 Problem and objectives** 

- Rule-e emon field thake je telemetry-te nai ba populated noy. 

- Syntactically valid rule asol behavior detect nao korte pare. 

- Admin, developer, maintenance activity-te noisy alert. 

- Chhoto flag/format change-e rule bhenge jay. 

- Individually bhalo rule ekshathe chalale duplicate alert, budget overflow. 

- LLM-only generation, compile rate ba judge score operational quality prove kore na. 

|ID|Objective|V1 depth|
|---|---|---|
|O1|Run-linked, timestamped evidence + ground-truth<br>labels|Full|

|ID|Objective|V1 depth|
|---|---|---|
|O2|EventID/logsource-wise observed-field capability<br>profile|Full|
|O3|Retrieval-grounded Sigma synthesis with evidence<br>references|Full|
|O4|Executable verification: parse, field, attack replay,<br>benign replay|Full|
|O5|Bounded repair (max 2) + abstention|Full|
|O6|Robustness on independently reviewed held-out<br>variants|Recorded variants only|
|O7|FP-budgeted portfolio (union alert cost, rule cap)|Naive, greedy, exact small pool|
|O8|Reproducible local implementation, provenance for<br>every run|Full|
|O9|Baselines, ablations, model-cost comparison|4 arms, 4 ablations, 2+ models|
|O10|Cross-runner agreement|Chainsaw subset only|
|O11|Drift / rule ageing|Schema-delta check only|
|O12|Human review gate + audit log before export|Full|
|O13|Detection-as-code: tests, docs, offline CI regression|Basic|
|O14|Per-rule explainability note (predicate to event link)|Basic|
|O15|Benign corpus as publishable, documented artifact|Documented scripts + manifest|
|O16|Lab safety: allow-list, snapshot-revert, no real<br>malware|Full|

|RQ|Question (neutral hypothesis; reported supported / unsupported /<br>undetermined)|
|---|---|
|RQ1|Does observed-field grounding + type constraints reduce unsupported<br>predicates and invalid rules?|
|RQ2|At the same alert budget, how do PurpleLoop rules compare with applicable<br>community Sigma on held-out run recall and coverage?|
|RQ3|Which repair signal helps on unseen events: none, judge-only, or replay<br>feedback?|

|RQ|Question (neutral hypothesis; reported supported / unsupported /<br>undetermined)|
|---|---|
|RQ4|Does hardening improve recall on independently reviewed held-out variants<br>without raising false alerts?|
|RQ5|Under the same pool, weights, budget and cap, do greedy and exact selection<br>beat naive ranking?|
|RQ6|What is the quality/cost trade-off across at least two local models in the 1B-8B<br>class?|
|RQ7 (light)|What happens when a needed field is missing, and how often does the system<br>abstain?|
|RQ9 (light)|Does a schema/config delta flag rules for revalidation? (RQ8 cross-engine = V3)|

### **3.3 AI/ML integration** 

|Component|Method|V1 depth|
|---|---|---|
|Telemetry profiler<br>(deterministic)|DuckDB over Parquet; EventID/logsource-<br>partitioned field types, presence, non-null rate,<br>redacted sample values, source hash|Core|
|RAG retrieval|BM25 + sentence-transformers over pinned<br>SigmaHQ commit, Sysmon schema, ATT&CK<br>snapshot notes, own training cases; exclusion log for<br>evaluated rules and near duplicates|Core|
|Local LLM synthesis|Ollama; Qwen3-4B primary plus one more runnable<br>configuration (e.g. Qwen2.5-Coder); JSON-schema<br>structured output; model tag + quantization<br>recorded|Core|
|Abstention|Explicit "insufficient telemetry" outcome when a<br>needed field is absent|Core|
|Execution-feedback repair|Feedback = parse error text, unsupported field,<br>zero-hit with missed events, FP-offending benign<br>events; max 2 revisions; parent/child hash|Core|
|Judge-only arm|LLM critique without execution signal, same initial<br>candidate and token budget|Core (RQ3)|
|Baselines|B: one-shot LLM; D: fixed deterministic template|Core / Should|
|Prompt-injection defence|Logs, CTI, retrieved rules are data; output schema-<br>validated; field evidence required|Core|

|Component|Method|V1 depth|
|---|---|---|
|Portfolio optimizer|Greedy marginal coverage per marginal unique FP +<br>exact CP-SAT/ILP on small pool, optimality gap|Core|
|Rule-quality ranker pilot|Logistic regression / Random Forest on static<br>features (observed-field ratio, modifier count,<br>length, RAG similarity) vs simple ranking|Could|
|Cost logging|Wall time, peak RAM, tokens, latency, accepted<br>rules per hour|Core|

Optimizer formulation (x = rule selected, y = technique covered, z = benign alert triggered): 

```
\max \sum_t w_t y_t \quad \text{s.t.} \quad y_t \le \sum_{r:\, t \in C(r)} x_r, \quad
z_e \ge x_r \;\; \forall e \in B(r), \quad \sum_e c_e z_e \le \varepsilon, \quad
\sum_r x_r \le k
```

### **3.4 Features and automation** 

33 ta feature: 22 Must, 6 Should, 5 Could. Must set-i RQ1-RQ5 uttor dite jothesto. 

|#|Feature|Module|Priority|
|---|---|---|---|
|1|Case selector + manifest (8-15 cases, default weight 1)|M1|Must|
|2|Run manager: immutable run ID, config hash, stage status,<br>resume, no duplicate evidence|M2|Must|
|3|Safety pre-flight: default-deny allow-list, snapshot check,<br>operator approval|M3|Must|
|4|Evidence ingest with hashes (own Atomic captures + public<br>data)|M3/M4|Must|
|5|EVTX to Parquet collector + collector-health manifest|M4|Must|
|6|Independent behavior labeling + label store (disagreement and<br>resolution log)|M5|Must|
|7|Normalizer + EventID-partitioned field/type/presence profile|M5|Must|
|8|Benign corpus with host-hour accounting (scripted<br>user/admin/developer/maintenance)|M5|Must|
|9|Split audit: capture/session/host-day, near-duplicate hash|M5|Must|
|10|Community Sigma baseline runner (arm A)|M8|Must|
|11|Hayabusa replay|M8|Must|
|12|Chainsaw cross-check on supported subset|M8|Could|

|#|Feature|Module|Priority|
|---|---|---|---|
|13|pySigma parse + field/type validator|M8|Must|
|14|RAG index with exclusion log|M6|Must|
|15|Ollama structured synthesizer with evidence references|M7|Must|
|16|Abstention ("insufficient telemetry")|M7|Must|
|17|Direct one-shot LLM baseline (arm B)|M7|Must|
|18|Repair loop, max 2 revisions, parent/child hash|M9|Must|
|19|Judge-only vs replay-feedback comparison|M9|Must|
|20|Rule lineage/provenance (model, prompt hash, profile hash,<br>test results)|M9|Must|
|21|Variation validation on reviewed variants + independent labels|M10|Must|
|22|Hardening step with regression check on benign formatting<br>fixtures|M10|Must|
|23|Optimizer: naive vs greedy vs exact + optimality gap|M11|Must|
|24|Fixed-template baseline (arm D)|M7|Should|
|25|Four ablations: no RAG, no repair, no hardening, no optimizer|all|Should|
|26|Model-cost comparison (2+ models: RAM, latency, tokens)|M7|Should|
|27|Streamlit dashboard: timeline, evidence, before/after alerts,<br>ATT&CK heatmap|M12|Should|
|28|Evidence report + Sigma export + one SIEM backend via<br>pySigma, behind analyst approval|M12|Should|
|29|One offline command + offline CI tests (missing field, duplicate,<br>budget, retry)|M2/M13|Should|
|30|FastAPI-lite: read-only case/run/evidence endpoints sharing CLI<br>validation code|M12|Could|
|31|Per-rule explainability note + auto-generated docs and test<br>cases|M12|Could|
|32|Rule-quality ranker pilot|M7|Could|
|33|Schema-drift check: config/field delta marks rule "needs<br>revalidation"|M13|Could|

Automation: <mark>`purpleloop run --config run.yaml`</mark> manifest theke profile, candidate, validation, repair, robustness, portfolio ar evidence report porjonto chalay; protita stage alada-o chalano jay; manual approval gate bad dewa jay na. 

### **3.5 Stack** 

|Layer|V1 choice|
|---|---|
|Language|Python 3.11+; PowerShell helpers for Windows setup/collection|
|Emulation / capture|Invoke-AtomicRedTeam, one-time capture in snapshot VM,<br>imported by run manifest|
|Telemetry|Sysmon + selected Windows Event Logs, raw EVTX kept immutable<br>and hashed|
|Storage|Canonical JSONL, Parquet, DuckDB analytics, SQLite metadata|
|Sigma|pySigma (parse/convert only) + pinned SigmaHQ commit|
|Replay engine|Hayabusa primary; Chainsaw cross-check (pySigma is NOT an event<br>executor)|
|Local AI|Ollama (Qwen3-4B + one more config), JSON-schema structured<br>output|
|Retrieval|BM25 + sentence-transformers, versioned local index|
|Optimizer|OR-Tools CP-SAT or PuLP (exact), own greedy|
|UI / API|Streamlit; CLI + YAML; FastAPI-lite (Could)|
|Test / CI|pytest, GitHub Actions (offline fixtures only; live lab stays gated)|

### **3.6 Technique selector** 

V1 selector manual-guided: protiti case-e ATT&CK ID, platform, prerequisite telemetry, supported Atomic test ID, risk class, default weight 1. Pick criteria: safe + reversible, test ID supported, needed Sysmon/Windows event enable kora jay, 3-5 independent capture possible. Technique kom-beshi hole abstain/unsupported case likhe rakhbe (success dhora hobe na). 

|Group|Technique|Likely telemetry (confirm with the<br>field profile)|
|---|---|---|
|5-case<br>MVP|T1059.001 PowerShell|Sysmon 1, PowerShell Operational<br>4104|
|(week 4)|||
||T1053.005 Scheduled Task|Sysmon 1, Security 4698 (needs audit<br>policy)|

|Group|Technique|Likely telemetry (confirm with the<br>field profile)|
|---|---|---|
||T1547.001 Run keys|Sysmon 13|
||T1218.011 Rundll32|Sysmon 1|
||T1136.001 Local account creation|Security 4720|
|Full<br>campaign<br>(up to 10<br>more)|T1059.003 cmd, T1218.005 Mshta, T1218.010<br>Regsvr32|Sysmon 1|
||T1105 Ingress tool transfer (certutil/bitsadmin)|Sysmon 1, 3|
||T1070.001 Clear Windows event logs|Security 1102, System 104|
||T1047 WMI, T1197 BITS jobs|Sysmon 1, WMI-Activity / BITS-Client<br>logs|
||T1490 Inhibit system recovery (vssadmin)|Sysmon 1|
||T1543.003 Windows service|System 7045, Security 4697|
||T1562.001 Impair defenses|Sysmon 1, 13|

### **3.7 Datasets** 

|Purpose|Resource|Caution|
|---|---|---|
|Own attack ground truth|Atomic Red Team runs, 3-5<br>independent captures per<br>technique, run manifest +<br>emulator report|Only approved safe tests; test<br>report and telemetry must be<br>cross-checked|
|Own benign corpus|Scripted user, admin, developer,<br>maintenance, update, scheduled-<br>task sessions on different hosts,<br>days, roles; host-hours recorded|Contamination audit (no attack<br>run mixed in); the scarce resource<br>and a publishable artifact|
|Public Windows attack|EVTX-ATTACK-SAMPLES, OTRF<br>Security-Datasets|Different lab config; positive-only<br>samples cannot estimate benign<br>FP|
|Labeled endpoint logs|RulePilot simulated Atomic test<br>logs (14 techniques, benign +<br>malicious)|Bulk download not verified; check<br>license|
|Feedback benchmark|FoRGe:66 tasks, 19,428 log lines|Single-entry tasks; keep Splunk-<br>derived examples out ofyour|

|Purpose|Resource|Caution|
|---|---|---|
|||independent test|
|Human baseline / RAG|SigmaHQ/sigma at a pinned<br>commit|Tuned for other configs; exclude<br>evaluated rules and near<br>duplicates from retrieval|

Splits (by whole capture/session/host-day, never by event row): Development (generation, repair, debugging), Validation (thresholds, repair cap, budget, portfolio choice), Locked test (scored once), Mutation hold-out (unseen but behavior-equivalent variants; template leakage checked). 

### **3.8 Runs on your PC** 

V1 ekta PC-te ashe: Windows VM + local LLM + DuckDB, kono SIEM, kono GPU lage na. 

|Component|Planned RAM|
|---|---|
|Quantized 3B-4B LLM|about 3 GB|
|Windows victim VM|about 5 GB|
|Python, DuckDB, tooling|about 3 GB|
|Host OS|about 4 GB|
|Total (no Linux VM in V1)|about 15 GB|

- Minimum 16 GB RAM, stages sequentially: emulation/capture age, LLM pore. 24-32 GB recommended. 

- Disk: 100 GB free SSD or more, corpus size onujayi. 

- Original blueprint-er 17 GB hisab-e Linux/Caldera VM chhilo (V2). Ei figure planning estimate, guarantee noy. 

- Technique-prati 1-4 minute estimate chhilo; emulation, snapshot restore, log volume, quantization-er upor depend kore, tai benchmark kore log korbe. Protita run-e peak RAM ar runtime save hobe (objective O8 evidence). 

### **3.9 Novelty and publishability** 

LLM diye Sigma rule generate kora ekhon ar new noy (RulePilot, FoRGe, AutoSigma, SIGMERGE, SigmaHunter ache), tai V1-er claim chhoto kore dhora holo. 

- Closest overlap: Concordia thesis (AutoSigma + ARMS), FoRGe (feedback), Wraith and Detectionas-Code Lab (README-level overlap on mutation and benign tests; implementation not verified). 

- What V1 can defensibly test: replay feedback vs judge-only on the same initial candidate; observed-field grounding with abstention; unique (union) false-alert cost in portfolio selection with exact reference; own labeled benign corpus with host-hour exposure. 

- Do not claim as novelty alone: LLM-generated Sigma, mutation, benign FP testing, ATT&CK heatmap. 

- Target: MSc thesis; workshop paper (CAMLIS, AISec) is the realistic route; acceptance is never guaranteed. Journal manuscript is only a draft at V1. 

- Name collision: public repos named PurpleLoop/purple-loop already exist (for example JacobRHess/purpleloop). Repository naming ar originality check agei korbe. 

### **3.10 Outcomes and next steps** 

- Working offline pipeline for 8-15 techniques, repo with CI tests, reproduction guide. 

- Labeled attack + benign EVTX manifest (release subject to license/privacy review), split audit, reviewer decisions. 

- Results tables for arms A, B, C, D and four ablations, per-technique numerator/denominator, uncertainty, failure taxonomy. 

- Dashboard, one approved export, thesis draft, paper draft, hypotheses marked supported / unsupported / undetermined. 

- Next: V2 starts from the frozen V1 evaluation manifest. First V2 tasks = live emulation runner and live mutation generator. 

### **3.11 The 12-week plan** 

Data collection, engineering ar thesis writing prothom week theke ekshathe cholbe. Critical path: capture + label, runner agreement, frozen candidates, held-out evaluation. 

|Week|Work|Proof at end of week|
|---|---|---|
|1|Freeze RQs, hypotheses, arms, inclusion criteria,<br>licenses, weights, budget unit, alert unit, dedup key,<br>review protocol, safety allow-list, ATT&CK snapshot.<br>Capture inventory. Thesis introduction draft|Written protocol + signed-off<br>technique list|
|2|M1-M4: selector, run manifest, evidence import.<br>Windows VM, Sysmon config, clean snapshot, first<br>Atomic capture|One case reproducible: raw hash,<br>source, expected event|
|3|M5 + start M8: normalizer, DuckDB/Parquet, field<br>profile, benign host-hour accounting, split audit,<br>community Sigma runner|Profile matches known events; split<br>audit passes|
|4|5-case MVP replay (arm A); M6 index + exclusion<br>list; dashboard skeleton; methodology draft; corpus<br>expansion in parallel|5 cases end-to-end or documented<br>blockers|
|5|M7 generation + direct one-shot LLM (arm B) + fixed<br>template (arm D); evidence inventory for 8-15<br>techniques; unsupported cases written down|Candidates for all enrolled cases|
|6|M9 repair, judge-only arm, abstention, lineage;<br>model benchmark starts|Same initial candidate compared<br>across no repair / judge-only / replay|
|7|M10 variation validation, independent labeling,|Variant labels agreed; solver tests|

|Week|Work|Proof at end of week|
|---|---|---|
||hardening; M11 exact + greedy known-answer tests|green|
|8|M11 portfolio comparison; M12 dashboard +<br>export; M13 schema-drift check; FastAPI-lite; offline<br>CI; Chainsaw subset; model-cost runs|Dashboard demo; one backend<br>export; CI green|
|9|Four ablations, ranker pilot, cross-model<br>comparison on validation split. Freeze labels,<br>prompts, weights, thresholds, candidate pool|Git freeze tag + preregistration|
|10|Locked final evaluation, once. Per-run and per-host-<br>day results saved|Raw results table, hashes|
|11|Paired analysis, bootstrap intervals, failure<br>taxonomy, artifact bundle, independent rerun,<br>thesis results draft|Rerun reproduces numbers|
|12|Dashboard polish, demo, thesis, reproduction<br>instructions, manuscript draft; hypotheses reported<br>supported / unsupported / undetermined|Submission package|

### **3.12 Hours budget (480 h = 12 weeks x 40 h)** 

|Workstream|Hours|
|---|---|
|Protocol, preregistration, licenses, allow-list|16|
|Lab: VM, Sysmon config, Atomic wrapper, snapshots|25|
|M1-M4: selector, run manager, ingest, collector|30|
|M5: normalizer, labels, profiler|30|
|Benign corpus scripts, host-hour accounting, split audit|30|
|M6: RAG + exclusion log|20|
|M7: synthesizer + baselines B and D|30|
|M8: validator (pySigma, Hayabusa, Chainsaw subset)|30|
|M9: repair, judge arm, lineage|20|
|M10: hardener + variant labeling|25|
|M11: optimizer|25|
|M12: dashboard 20 + export 10|30|
|Extras: FastAPI-lite 10, explainability/docs 10, drift 10, CI 10|40|

|Workstream|Hours|
|---|---|
|Ablations 24, second model + cost 15, ranker pilot 15|54|
|Locked evaluation, analysis, independent rerun|35|
|Thesis + paper draft (parallel)|40|
|Total|480|

### **3.13 Cut lines if you have fewer hours** 

Must-only floor is about 340 h (about 28 h/week). Hours kom hole ei order-e drop korbe; Must feature (1-23 except 12) kokhono drop hobe na. 

|Step|Drop|Hours saved|Remaining|
|---|---|---|---|
|1|Ranker pilot|15|465|
|2|Schema-drift check|10|455|
|3|Chainsaw cross-check|10|445|
|4|Second model + cost study|15|430|
|5|FastAPI-lite|10|420|
|6|Explainability/docs auto-generation|10|410|
|7|Fixed-template arm D|8|402|
|8|Dashboard (keep CLI report only)|20|382|
|9|SIEM backend export (keep Sigma export)|10|372|
|10|Optimizer and RAG ablations|12|360|

Steps 1-10 niye 25-30 h/week = 300-360 h-er upper end-e pouchano jay. 300 h Must-floor-er niche, tai oi hour-e 12 week-e dhorano jabe na. 

### **3.14 V1 completion gate** 

- One documented offline command: manifest to profile, candidate, validation, repair, robustness, portfolio, evidence report. 

- Every alert traces to run ID, event reference and rule hash. 

- Missing telemetry gives an explicit abstention or blocked result; an unobserved field is never silently accepted. 

- Splits are duplicate-aware and leakage-audited; locked test used once. 

- FP budget and rule-cap tests pass; unique-alert deduplication key is explicit. 

- Exact-solver timeout reports best-known objective and status, not "optimal". 

- Analyst review and approval logged before any export. 

- Thesis shows raw counts, denominators, uncertainty, failures, limitations; no unmeasured superiority claim. 

### **3.15 Resources mapped to V1** 

|Type|Resource|Use in V1|Link|
|---|---|---|---|
|Paper|FoRGe (Wen, Shieh, Jiang, Zhang,<br>Alkhudair, Alomair, Wagner; ISC 2026)|Feedback baseline; log-line<br>refinement|wagner-<br>group/forge|
|Paper|RulePilot (Wang et al.; ICSE 2026)|Structured generation,<br>annotated logs|see Literature<br>Review PDF|
|Paper|SIGMERGE (Cai et al.; USENIX Security<br>2026)|CTI-to-Sigma related work|see Literature<br>Review PDF|
|Paper|AutoSigma, ARMS (Ghaffarzadegan et<br>al.; arXiv 2026)|LLM-judge comparator;<br>rule-variant comparison|see Literature<br>Review PDF|
|Paper|You Cannot Escape Me / AMIDES (Uetz<br>et al.; USENIX Security 2024)|Rule brittleness, benign-<br>load FP framing|see Literature<br>Review PDF|
|Paper|Deterministic Detection-as-Code<br>Synthesis (Maiorano; arXiv 2026)|Template baseline (arm D)|see Literature<br>Review PDF|
|Paper|Sigma-Hunter (Davaslioglu, Kompella;<br>arXiv 2026)|Split discipline, field<br>consistency|see Literature<br>Review PDF|
|Paper|Budgeted maximum coverage (Khuller,<br>Moss, Naor; 1999)|Optimizer foundation<br>(additive cost only)|see Literature<br>Review PDF|
|Paper|Outside the Closed World (Sommer,<br>Paxson; IEEE S&P 2010)|Evaluation and FP-cost<br>critique|see Literature<br>Review PDF|
|Thesis|Ghaffarzadegan, Concordia University,<br>2026|Closest thesis; state what<br>your verifier adds|see Literature<br>Review PDF|
|Thesis|Kivits, TU/e, 2022; Rogov, HSE, 2025|Operational testing;<br>deterministic positive<br>controls|see Literature<br>Review PDF|
|Tool|SigmaHQ/sigma,pySigma|Human baseline, parser|links in cell|
|Tool|Hayabusa, Chainsaw|Offline EVTX replay|links in cell|
|Tool|Atomic Red Team docs|Safe ATT&CK test library|link in cell|
|Similar<br>projects<br>(unverified<br>in earlier|Wraith,PurpleForge,<br>JacobRHess/purpleloop|Feature overlap check;<br>read code before<br>comparing|links in cell|

|Type|Resource|Use in V1|Link|
|---|---|---|---|
|chat)||||
|Learning|Automating-Security-Detection-<br>Engineering, Detection-Engineering-<br>Framework, awesome-detection-<br>engineering|Detection-as-code CI<br>patterns, reading lists|links in cell|
|Book / spec|Practical Threat Detection Engineering<br>(Roddie, Deyalsingh, Katz; 2023);Sigma<br>Rules Specification;ATT&CK updates<br>Oct 2025;Sysmon documentation|Lifecycle, rule format,<br>ATT&CK v18 Detection<br>Strategies, event fields|links in cell|

## **4. Version 2 — Live Lab and Mutation (16-20 weeks, 480-600 h)** 

V2 V1-er manual dhap-gulo automate kore: approved live emulation, live mutation, 30 technique ar full model-size study; calendar lock nai, kintu 16-20 week (30 h/week) hisab kora. 

### **4.1 Overview** 

V1-er frozen evaluation manifest theke shuru. Windows-i thake, kintu capture ar mutation ekhon lab-e automatic: Invoke-AtomicRedTeam + MITRE Caldera snapshot-revert-soho chalay, parameter variants banay, rule bhenge gele LLM-ke generalize korte bole, abar replay kore. Absorbs DRAGON v2 and Unified V2/V3 (robustness). 

### **4.2 Problem and objectives** 

- V1-e capture hat-e kora, campaign choto (8-15), mutation shudhu recorded variant, repair cap ekta, model shudhu 2 ta. 

- Technique-held-out ar mutation-held-out split nai, tai generalization claim durbol. 

|ID|Objective|Source|
|---|---|---|
|O17|Approved live emulation runner with enforced allow-list, snapshot-<br>revert, parameter variants|C S1, G M3|
|O18|Live mutation generator (renamed LOLBins, encoded commands, alt<br>flags, changed paths) with independent semantic-equivalence check,<br>plus LLM generalize loop|C S8|
|O19|Technique-held-out and mutation-held-out splits|C|
|O20|Repair sweep N = 0, 1, 2, 3 plus self-critique arm; B2 (RAG only) and<br>B3 (grounded, no repair) baselines|C, L|
|O21|Full 1B / 3B / 4B / 8B scale study with quantization recorded|C RQ5|
|O22|Grammar-constrained decoding (Outlines / llama.cpp GBNF) vs JSON-|C|

|ID|Objective|Source|
|---|---|---|
||schema output||
|O23|Additive cost-benefit greedy (Khuller) + random baseline + ILP at scale|C, L A01|
|O24|FastAPI service, three SIEM exports, first compatibility matrix|G 11.2|
|O25|ATT&CK gap-aware selector with prevalence, impact, lab-feasibility<br>weights|C S0|
|O26|Retrieval additions: ATT&CK Detection Strategies/Analytics, OSSEM,<br>MITRE CAR format|L I03, I05|

RQ updates: RQ3 becomes a full sweep; RQ4 now uses live mutation; RQ5 adds additive-vs-union cost comparison; RQ6 becomes the full cost-quality curve; RQ1 adds a grammar-vs-schema ablation. 

### **4.3 AI/ML integration** 

- Outlines / llama.cpp GBNF grammar decoding, compared with Ollama JSON-schema output on validity and latency. 

- Scale study: 1B, 3B, 4B, 8B models, same pipeline, same input, same repair limit; log quantization, context size, peak RAM, tokens, latency. Record the repair/turn budget too (turn limits confound scores in open-weight benchmarks). 

- Repair sweep (0-3 revisions): none vs self-critique vs judge-only vs replay feedback. 

- LLM generalize loop: when a hardened-set variant breaks a rule, feed the missed variant event and ask for a more general predicate, then re-validate against benign data. 

- Retrieval upgrade: ATT&CK Detection Strategies/Analytics (v18+), OSSEM data model, CAR-style hypothesis + unit test format. 

- Baselines added: B2 RAG-only, B3 grounded-no-repair. 

### **4.4 Features and automation** 

- Live runner: pre-flight, operator approval for new test type, snapshot, run, collect, cleanup check, revert; unknown test default-deny. 

- Caldera adapter for multi-step operations (optional subset, not critical path). 

- Mutation catalogue and generator with behavior-preservation check; invalid or behaviorchanging variants labeled apart. 

- 30-technique campaign runner with resume and per-technique evidence bundle. 

- Repair sweep harness; scale-study harness; automatic cost table. 

- FastAPI endpoints: runs, collect, profile, generate, validate, repair, optimize, reports, exports. 

- Exports: Splunk, Elastic, Wazuh through pySigma backends, after analyst approval. 

- Full Streamlit dashboard: lineage, mutation matrix, FP samples, optimization frontier, before/after heatmap. 

### **4.5 Stack (additions to V1)** 

MITRE Caldera, Invoke-AtomicRedTeam automation, Outlines, llama.cpp GBNF, FastAPI + Pydantic, pySigma Splunk/Elastic/Wazuh backends, OR-Tools at larger pool size, Qwen-family 1B-8B models in Ollama. 

### **4.6 Technique selector** 

Selector ekhon gap-aware: weight = prevalence, impact, lab feasibility; coverage gap (V1 result) theke uncovered technique age. Pool theke 15-ta bachai kore 30-te nao: 

- Credential access (lab-safe fixtures only): T1003.001 / .002 / .003. 

- Execution and defense evasion: T1055 injection family, T1127.001 MSBuild, T1220 XSL, T1216 signed script proxy, T1202 indirect execution, T1027 / T1140 obfuscation. 

- Persistence: T1112 registry, T1546.003 WMI subscription, T1574.002 DLL side-loading, T1569.002 service execution. 

- Discovery and collection: T1087, T1082, T1033, T1057, T1016, T1018, T1560 archiving. 

- Lateral movement: T1021.001 RDP. 

### **4.7 Datasets** 

- Own live captures with Caldera reports and parameter-variant labels; benign corpus expanded across more hosts, days, roles, with sensitivity-to-size analysis. 

- RulePilot simulated Atomic logs (D01), Splunk Attack Data (D05), EVTX-ATTACK-SAMPLES, OTRF Security-Datasets. 

- FoRGe benchmark runs for an external feedback comparison. 

- Added splits: technique-held-out (tune on dev techniques, test on unseen techniques) and mutation-held-out (generate with set A, test on set B). 

### **4.8 Runs on your PC** 

|Component|Planned RAM|
|---|---|
|Windows victim VM|about 5 GB|
|Linux adversary / Caldera VM|about 2 GB|
|Quantized 3B-4B LLM|about 3 GB|
|Python, DuckDB, tooling|about 3 GB|
|Host OS|about 4 GB|
|Total|about 17 GB (planning estimate)|

Recommended 24-32 GB. 8B model ar VM ekshathe chalaben na: capture age, LLM pore. GPU optional, latency measure kore report korben. 

### **4.9 Novelty and publishability** 

- New evidence: held-out mutation families with independent semantic-equivalence labels and measured hardening effect; full repair-signal sweep; cost-quality curve across 1B-8B on commodity hardware. 

- Overlap to state: ARMS and Wraith on mutation, AutoSigma on judge loops. Mutation alone is not the claim. 

- Target: Paper 1 workshop (CAMLIS, AISec); acceptance not guaranteed. 

### **4.10 Outcomes and next steps** 

- 30-technique labeled corpus, live runner, mutation library, FastAPI, three exports, full dashboard, scale-study curve, Paper 1 draft. 

- Next: V3 adds a second independent corpus and 60 techniques. 

### **4.11 Timeline and hours (480-600 h)** 

|Workstream|Hours|Weeks at 30 h/week (min-max)|
|---|---|---|
|Live runner (Atomic + Caldera, snapshot-revert,<br>allow-list)|60-75|2-2.5|
|Live mutation generator + semantic check +<br>generalize loop|50-65|1.7-2.2|
|Techniques 15 to 30: captures, labels, benign<br>expansion|80-95|2.7-3.2|
|Repair sweep + B2/B3 baselines|30-40|1-1.3|
|Scale study 1B-8B + GBNF|40-55|1.3-1.8|
|Optimizer upgrades: additive greedy, random, ILP at<br>scale, frontiers|30-40|1-1.3|
|FastAPI + exports + full dashboard|60-75|2-2.5|
|Selector weights + retrieval additions|25-30|0.8-1|
|Statistics, ablations, locked eval, independent rerun|55-70|1.8-2.3|
|Paper 1 + documentation|50-55|1.7-1.8|
|Total|480-600|16-20|

### **4.12 Resources mapped to V2** 

|Type|Resource|Use|Link|
|---|---|---|---|
|Tool|MITRE Caldera|Multi-step emulation|docs|

|Type|Resource|Use|Link|
|---|---|---|---|
|Tool|Invoke-AtomicRedTeam|Automated Atomic<br>execution|docs|
|Tool|Ollama structured outputs, Qwen3 library|Schema output, model sizes|Qwen3|
|Paper|Unconstrained CTI-REALM with Open-<br>Weights (Garg et al.; arXiv 2026)|26-model comparison, turn-<br>limit confound|see<br>Literature<br>Review PDF|
|Paper|SOCBED (Uetz et al.; ACSAC 2021)|Reproducible log<br>generation, logging-config<br>effect|see<br>Literature<br>Review PDF|
|Project|MITRE Cyber Analytics Repository (CAR),<br>OSSEM Detection Model|Hypothesis + unit-test<br>format, field reconciliation|see<br>Literature<br>Review PDF|
|Data|RulePilot atomic logs, Splunk Attack Data,<br>FoRGe benchmark|External and labeled<br>comparison|forge|
|Unverified<br>paper<br>(earlier<br>chat)|Automatic Generation of Advanced TTP<br>Rules Using LLMs (IEEE DSC 2025, DOI<br>10.1109/DSC67331.2025.00091)|Verify authors/venue<br>before citing|DOI|

## **5. Version 3 — Scale, Rigor and Portability (22-28 weeks, 660-840 h)** 

V3 research claim-ke strong kore: 60 technique, second independent corpus, cross-engine ar drift study, Linux, ar portfolio optimizer-er depth; 22-28 week (30 h/week). 

### **5.1 Overview** 

Windows evidence ekhon beshi shokto: multi-event (correlation) case, second corpus, tin replay engineer agreement, Sysmon/Windows build/ATT&CK version change-e rule ageing. Linux auditd prothom nonWindows source. Absorbs DRAGON v3 and Unified V4 (portfolio), V5 (multi-engine, detection-as-code), V6 (Linux). 

### **5.2 Problem and objectives** 

- 15 ba 30 technique-e conclusion ekta lab-er specific hote pare; second corpus chhara journallevel external validity nai. 

- Portable Sigma rule ek engine-e jeta kore, onno engine-e seta noy; compile rate detection noy. 

- Rule-er age, config change ar missing field uncontrolled. 

- Optimizer-er alert unit ar deduplication key-r sensitivity unmeasured. 

ID Objective Source 

|ID|Objective|Source|
|---|---|---|
|O27|60-technique campaign including multi-event cases (Sigma<br>correlation: ordering, temporal windows, aggregation)|C, L B04/A08|
|O28|Second independent corpus + public datasets D01-D06|C, L|
|O29|Cross-engine portability: Hayabusa vs Chainsaw vs Zircolite, per-<br>event agreement, every disagreement examined (RQ8)|L gap 5, C|
|O30|Cross-tool generalization: Atomic to Caldera to manual (E7)|C|
|O31|Drift / rule ageing: new Sysmon config, Windows build, ATT&CK<br>version; "needs revalidation" flag (RQ9 full, E8)|C, G M13|
|O32|Missing-field study: schema-only vs observed-profile generation,<br>abstention rate (RQ7 full)|L gap 2|
|O33|Linux auditd telemetry, capability profile, Linux techniques|C, G|
|O34|Robustness rubric (Summiting the Pyramid) vs measured recall;<br>DeTT&CT coverage cross-check; Sensor Mappings|L I01, I02, G08|
|O35|Portfolio intelligence: union-cost model, alert-unit sensitivity,<br>coverage vs FP budget and vs k frontiers, weight and tau<br>sensitivity|P, L T06, A01|
|O36|Full learned rule-quality ranker with learning curves|C, P, G|
|O37|Evasion-aware evaluation (AMIDES-style benign/evasion sets)|L P08|
|O38|Detection-as-code platform: CI regression gates, version tags,<br>rollback, generated docs, backend compatibility matrix, hashed<br>export package|C, G, L|

### **5.3 AI/ML integration** 

- Full rule-quality ranker: logistic regression and Random Forest on static features + validation labels, cross-validation, learning curves; use only to order repair effort, never as detection proof. 

- LLM synthesis for correlation rules (ordering, windows, aggregation) limited to the supported Sigma subset. 

- Missing-field study: schema-only prompt vs observed-profile prompt; measure unsupportedfield rate, abstention rate, missed runs, false alerts per configuration. 

- Semantic-equivalence checks for mutations (independent review + automated behavior check). 

- Test whether the expert robustness-rubric score predicts held-out recall. 

- Evasion-aware evaluation against AMIDES-style benign and evasion sets. 

### **5.4 Features and automation** 

- Correlation-rule support in validator and replay (only where the runner supports it). 

- Three-engine replay harness with per-event match comparison and a disagreement report. 

- Drift monitor: schema/config/model/tool delta, stale-rule state, scheduled regression replay. 

- Linux ingest, normalize, profile (auditd) with the same evidence bundle format. 

- Detection-as-code repo: rule tests, generated docs, CI regression gates, version tags, rollback. 

- Backend compatibility matrix (Hayabusa, Chainsaw, Zircolite, pySigma backends) with unsupported-feature warnings. 

- Hashed/signed export package for Splunk, Elastic, Wazuh after analyst approval. 

- Sensitivity runner: alert-unit choice, deduplication window, weights, tau, budget. 

### **5.5 Stack (additions)** 

Zircolite, Sigma correlation support, auditd + Linux VM, OR-Tools/CP-SAT at larger pools, scikit-learn ranker, GitHub Actions regression gates, Parquet partitions by source/host/day. 

### **5.6 Technique selector** 

Gap-aware score now takes DeTT&CT-style coverage import and Sensor Mappings telemetry prerequisites. 30 more techniques toward 60: 

- Multi-event Windows: T1110 brute force (aggregation), T1021.002 SMB admin shares, T1550.002 pass-the-hash, T1558.003 Kerberoasting, T1078 valid accounts. 

- Network and impact (benign fixtures only): T1071 web protocols, T1041 / T1048 exfiltration, T1486 impact simulation, T1531, T1489. 

- Evasion: T1564, T1036 masquerading, remaining T1218.xxx LOLBins. 

- Linux: T1059.004, T1053.003 cron, T1543.002, T1548.001, T1070.003, T1036. 

### **5.7 Datasets** 

|Dataset|Use|Caution|
|---|---|---|
|Second independent corpus (own,<br>other host/environment/benign<br>sources)|External validity|Own labels and exposure documented|
|AIT Log Data Set V2.1 (Zenodo)|8 simulated testbeds,<br>line-level labels,<br>background workloads|Split by testbed; check label-<br>generating rules for circularity|
|CAM-LDS (Zenodo, v2)|Logs by step,<br>sequence, technique|Hold out whole runs; a step can appear<br>in several technique folders (duplicate<br>risk)|
|OTRF Security-Datasets, Splunk<br>Attack Data, EVTX-ATTACK-<br>SAMPLES, RulePilot logs|Additional Windows<br>fixtures|Verify license, provenance, field<br>compatibility|
|Splunk BOTS subsets|Extra realism|Not a Windows process-event<br>benchmark|

|Dataset|Use|Caution|
|---|---|---|
|Own Linux auditd captures|Linux profile + rules|Own labels, own benign exposure|

### **5.8 Runs on your PC** 

- Windows VM + Linux VM + local LLM + DuckDB: 32 GB RAM or more recommended; parallel runs possible only above that. 

- Three replay engines are run one after another on the same frozen corpus. 

- Disk: plan several hundred GB for the second corpus and public datasets (assumption; measure after V2). 

- GPU stays optional. 

### **5.9 Novelty and publishability** 

- Defensible: union-cost portfolio with exact reference and optimality gap (Khuller's additive guarantee does not carry over); measured cross-engine disagreement; drift study; independent second corpus; missing-field abstention study. 

- Do not claim a constant-factor guarantee for the union-cost case. 

- Targets: ACSAC, RAID, DIMVA, CODASPY (ambitious); dataset/artifact paper for the labeled attack + benign EVTX corpus (license and privacy review first). 

### **5.10 Outcomes and next steps** 

- 60-technique labeled corpus, second corpus, cross-engine and drift reports, Linux slice, full ranker study, compatibility matrix, Paper 2 + dataset release. 

- Next: V4 widens input and rule languages (CTI reports, cloud, EDR, network). 

### **5.11 Timeline and hours (660-840 h)** 

|Workstream|Hours|Weeks at 30 h/week|
|---|---|---|
|60-technique campaign (30 to 60: captures, labels, multi-<br>event ground truth)|140-170|4.7-5.7|
|Sigma correlation support and evaluation|50-70|1.7-2.3|
|Second corpus + D01-D06 ingestion, licenses,<br>normalization|80-90|2.7-3.0|
|Cross-engine study (Zircolite, agreement, disagreement<br>review)|40-55|1.3-1.8|
|Cross-tool generalization, drift/ageing, missing-field study|60-80|2.0-2.7|
|Linux auditd adapter, profile, techniques|60-80|2.0-2.7|
|Robustness rubric, DeTT&CT cross-check, evasion eval|45-60|1.5-2.0|
|Portfolio intelligence (union model, sensitivity, frontiers)|35-45|1.2-1.5|

|Workstream|Hours|Weeks at 30 h/week|
|---|---|---|
|Full ranker + learning curves|25-35|0.8-1.2|
|Detection-as-code CI, compatibility matrix, export package|35-45|1.2-1.5|
|Statistics, locked eval, rerun, Paper 2 + dataset artifact|90-110|3.0-3.7|
|Total|660-840|22-28|

### **5.12 Resources mapped to V3** 

|Type|Resource|Use|Link|
|---|---|---|---|
|Dataset|AIT Log Data Set V2.1 (Landauer et al.;<br>Zenodo 2026), CAM-LDS (Landauer et al.;<br>Zenodo 2026)|Cross-testbed and<br>scenario splits|see Literature<br>Review PDF|
|Project|Summiting the Pyramid, Sensor Mappings<br>to ATT&CK (MITRE CTID)|Robustness rubric,<br>telemetry prerequisites|see Literature<br>Review PDF|
|Repo|rabobank-cdc/DeTTECT|Visibility/coverage cross-<br>check|repo|
|Repo|elastic/detection-rules,splunk/contentctl|Detection-as-code<br>testing, validation,<br>release patterns|links in cell|
|Spec|Sigma Correlation Rules Specification<br>(SigmaHQ, 2025 revision)|Correlation semantics|see Literature<br>Review PDF|
|Paper|Reproducibility in event-log research<br>(Khan, Parkinson, Roopak; IJIS 2026)|Multi-event signature<br>benchmark|see Literature<br>Review PDF|
|Paper|Optimizing IDS rule placement via set<br>covering (Ghosh et al.; Computers &<br>Security 2026)|Contrast with alert-<br>budget objective|see Literature<br>Review PDF|
|Unverified<br>projects<br>(earlier<br>chat)|Sigma Regression Testing, Detection-as-<br>Code Lab, pydetect|Regression and unit-test<br>patterns; find and read<br>the code first|not verified|

## **6. Version 4 — Beyond Windows Sigma (24-32 weeks, 720-960 h)** 

V4 notun input (full CTI report) ar notun rule language/telemetry (cloud, EDR/KQL, network IDS, macOS) niye jay, kintu verify-first loop-ta same thake; 24-32 week (30 h/week), range boro karon cloud account ar external dataset-er opor depend kore. 

### **6.1 Overview** 

Absorbs DRAGON v4 and Unified V6 (macOS, network) + V8 (cloud, EDR), plus the OLD-version ML ideas that fit here (anomaly hints, XAI, cross-dataset network evaluation) as an optional track. Har notun source-er nijer ground truth, benign exposure, field profile lagbe; V3 corpus-er result ekhane transfer hoy dhora jabe na. 

### **6.2 Problem and objectives** 

- CTI-to-rule research-e compile ba conversion rate beshi report hoy (for example 99.18% Splunk conversion), kintu seta recall noy. 

- KQL/EDR-e LLM invented field banay; cloud ar network-e alada schema, alada benign noise. 

- Ek endpoint-er result onno source-e transfer hobe ki na ajana. 

|ID|Objective|Source|
|---|---|---|
|O39|Full CTI-report to rule extraction (text + images) with<br>intermediate representation and sentence-to-predicate-<br>to-event evidence trace|L P04, P10|
|O40|Cloud telemetry and detections (IAM, storage abuse;<br>AWS/Azure/GCP) with own labels and benign exposure|C, G, L|
|O41|EDR / KQL rules (Defender for Endpoint): invented-field<br>checks, deployment checks; CTI-REALM benchmark runs|L P07, P02, G05|
|O42|Network IDS rule track (Snort/Suricata), kept separate<br>from endpoint claims|L E01-E03|
|O43|macOS Unified Logs adapter and macOS techniques|C, G|
|O44|Multi-host correlation and entity/sequence graphs|G future work|
|O45|Regex / IOC computable-pattern track and structured-<br>workflow comparison|L E04|
|O46|Rule-language portability layer (Sigma to KQL, SPL,<br>Elastic, Suricata) with per-backend field mapping and<br>unsupported-feature warnings|G, L|
|O47|Optional ML track (OLD): anomaly scoring as analyst<br>context only, XAI (SHAP/LIME) on alerts, cross-dataset<br>generalization|OLD, SentinelAI, all-in-one|

### **6.3 AI/ML integration** 

- CTI extraction: parse PDF/HTML, extract behavior + technique, build an intermediate semantic representation, then generate Sigma; images need OCR or a vision-capable local model (to be evaluated, not assumed). 

- KQL generation with field validation against the actual tenant schema; log every invented field. 

- IDS rule generation compared on three feedback types: self-reflection (FALCON-style), judgeonly, and external pcap replay. 

- Anomaly scoring (Isolation Forest, as in SentinelAI) trained on documented, labeled or carefully constructed data with a held-out test set; output is analyst context, never detection proof. 

- XAI (SHAP/LIME) for ML alerts; report explanation consistency, not just visual plausibility. 

- Cross-dataset evaluation on network data (train one dataset, test another); temporal or sourceseparated splits. 

### **6.4 Features and automation** 

- CTI ingest pipeline with report-to-rule trace and abstention when a report lacks observable behavior. 

- Cloud adapter (audit logs), EDR adapter, macOS adapter; each with its own capability profile and evidence bundle. 

- KQL validator and Suricata/Snort replay runner on recorded pcaps. 

- CTI-REALM runner through Inspect Evals; separate scoring for executed KQL and judge-scored Sigma. 

- Multi-host correlation view with entity/sequence graph. 

- Backend field-mapping tables with unsupported-feature warnings; compile rate and recall always reported separately. 

- Optional ML track: anomaly scoring service, SHAP/LIME explanation panel, cross-dataset benchmark harness. 

### **6.5 Stack (additions)** 

PyMuPDF / BeautifulSoup, OCR or vision-capable local model, Suricata / Snort, Zeek, Inspect Evals, cloud SDKs and audit-log exporters, Kusto/KQL tooling, scikit-learn, SHAP / LIME. 

### **6.6 Technique selector** 

Selector ekhon CTI-driven: report theke extract kora technique ID queue-te dhoke; V3 DeTT&CT-style gap-er sathe merge hoy. 

- Cloud: T1078.004, T1098, T1537, T1530, T1562.008, IAM and storage abuse. 

- macOS: T1543.001 Launch Agent, T1553.001 Gatekeeper bypass, T1059.002 AppleScript. 

- Network: technique/label set from the chosen dataset, not mapped by guess. 

- EDR: same endpoint techniques as V1-V3, re-expressed in KQL for comparison. 

### **6.7 Datasets** 

|Dataset|Use|Caution|
|---|---|---|
|CTI-REALM benchmark data|Intelligence-to-telemetry|Access not independently verified;|
|(Hugging Face)|tasks, Kusto|follow the official evaluator|
|Own cloud audit logs, Defender|New-source ground truth|Own labels, own benign workload,|
|telemetry, macOS captures||privacy and cost controls|
|UNSW-NB15,CIC-IDS2017 / CSE-|Network-onlyand ML-track|Flow features cannot validate|

|Dataset|Use|Caution|
|---|---|---|
|CIC-IDS2018, TON_IoT,<br>CICIoT2023|experiments|Windows process fields|
|KDD Cup 1999|Explanation of older<br>benchmarks only|Exclude from primary experiments|
|COMIDDS catalogue<br>(Bonninghausen et al., 2024)|Compare dataset formats,<br>labels, collection before<br>choosing|Maintained catalogue, check<br>current version|

### **6.8 Runs on your PC** 

- Cloud and EDR need accounts, internet and sometimes a paid license; keep cloud runs separate from the isolated lab VM. 

- macOS: check Apple's license terms before virtualizing; a real Mac may be required. 

- Packet captures and several corpora: plan 500 GB or more of disk (assumption). 

- Local LLM + OCR/vision model run after capture, not alongside VMs; 32 GB+ RAM recommended. 

### **6.9 Novelty and publishability** 

- CTI-to-rule is crowded (SIGMERGE, LLMCloudHunter, AutoSigma, FALCON, GenTI, SARG-SEC). V4's defensible angle: the same verify-first, evidence-traced loop across rule languages with independent labeled replay, reporting compile rate and recall separately. 

- Network and ML-track results stay in separate sections; they do not support endpoint claims. 

- Target: journal extension (Computers & Security, ACM DTRAP); benchmark comparison paper if CTI-REALM results are reproducible. 

### **6.10 Outcomes and next steps** 

- CTI-to-rule pipeline with evidence trace, cloud/EDR/macOS/network slices with own ground truth, portability layer with compatibility matrix, optional ML track results. 

- Next: V5 turns the lab into a continuous, human-governed platform. 

### **6.11 Timeline and hours (720-960 h)** 

|Workstream|Hours|Weeks at 30 h/week|
|---|---|---|
|CTI-report extraction (text + images), IR, evidence trace|90-120|3.0-4.0|
|Cloud adapter, techniques, benign exposure|100-130|3.3-4.3|
|EDR/KQL track + CTI-REALM runs|80-110|2.7-3.7|
|Network IDS rule track (Suricata/Snort)|90-120|3.0-4.0|
|macOS adapter and techniques|60-80|2.0-2.7|

|Workstream|Hours|Weeks at 30 h/week|
|---|---|---|
|Multi-host correlation + entity/sequence graph|60-80|2.0-2.7|
|Regex / IOC pattern track|30-40|1.0-1.3|
|Portability layer + backend field mapping|50-70|1.7-2.3|
|Optional ML track (anomaly, XAI, cross-dataset)|50-70|1.7-2.3|
|Independent labels and benign exposure for each new<br>source|70-90|2.3-3.0|
|Statistics, locked evals, rerun, journal-extension writing|40-50|1.3-1.7|
|Total|720-960|24-32|

### **6.12 Resources mapped to V4** 

|Type|Resource|Use|Link|
|---|---|---|---|
|Paper|SIGMERGE (Cai et al.; USENIX<br>Security 2026)|Report extraction,<br>intermediate<br>representation|see Literature Review<br>PDF|
|Paper|LLMCloudHunter (Schwartz et al.;<br>ACM Web Conf 2025)|Cloud CTI text +<br>images; 12 reports|see Literature Review<br>PDF|
|Paper|Konstantaras et al., Electronics 2026|KQL in Defender,<br>invented fields|DOI<br>10.3390/electronics151<br>02088|
|Paper|CTI-REALM (Chakraborty et al.;<br>Microsoft Research 2026)|End-to-end<br>benchmark|inspect_evals|
|Paper|GenTI (IEEE TNSE 2026), FALCON<br>(arXiv), SARG-SEC (PeerJ CS 2022)|IDS rule-generation<br>comparators|see Literature Review<br>PDF|
|Paper|Tseng and Liu, JoVE 2026; Villalon-<br>Huerta et al., Electronics 2022|Regex workflow,<br>behavioral IoCs|see Literature Review<br>PDF|
|Thesis|Bazarov, Mississippi State 2025;<br>Jones, Mississippi State 2026|IDS rules from TI; log<br>clustering and regex<br>templates|see Literature Review<br>PDF|
|Survey|Ring et al., Computers & Security<br>2019|Network IDS dataset<br>properties|see Literature Review<br>PDF|
|Book|Applied Network Security Monitoring<br>(Sanders, Smith; 2013)|Collection choices<br>and visibility|see Literature Review<br>PDF|

|Type|Resource|Use|Link|
|---|---|---|---|
|Unverified|Microsoft Autonomous Detection|Industry context;|not verified|
|(earlier<br>chat)|Engineering (Bulut, Mangal), Turning<br>Threat Reports into Detection<br>Insights with AI|verify before citing||

## **7. Version 5 — Autonomous SOC Platform and Community (32-44 weeks, 960-1,320 h)** 

V5 lab-ke continuous, human-governed platform ar community artifact-e porinoto kore (benchmark, fine-tuned model, plugin SDK, product-grade UI); 32-44 week (30 h/week), shobcheye boro range. 

### **7.1 Overview** 

Absorbs DRAGON v5 + v6, Unified V7 (enterprise/SOC workflow) + V9 (autonomous research), and all the OLD-version platform ideas (SentinelAI AI analyst, React SOC UI, PostgreSQL, RBAC/JWT, risk scoring, context graph, SOAR-style approvals). Rule: research claim ar product feature alada rakhbe; integrationer songkha novelty noy. 

### **7.2 Problem and objectives** 

- Rule-ageing, ATT&CK/Sysmon/OS update-er por rule pura hoye jay kintu keu jane na. 

- Analyst-er accept/reject feedback loop-e fire ashe na; triage alada. 

- Single-user research tool production SOC workflow-er jonno noy. 

- Community-r jonno reproducible benchmark ar reusable SDK nai. 

|ID|Objective|Source|
|---|---|---|
|O48|Continuous campaign mode: scheduled approved emulation, auto-<br>revalidation after ATT&CK / Sysmon / OS / rule-repo updates|C, v5|
|O49|Rule-ageing monitor using historical Sigma revisions as regression<br>cases|L A10|
|O50|Threshold auto-tuning against rolling benign exposure|C future work|
|O51|Analyst feedback loop: accept/reject history feeds the ranker<br>(active learning)|C, G|
|O52|Triage layer (Project 1 / SentinelAI style): alert grouping,<br>enrichment, AI analyst advisory with evidence citations, prompt-<br>injection tests, human approval for any response|OLD, G|
|O53|Platform: PostgreSQL multi-user, hardened FastAPI, JWT/OIDC +<br>RBAC, audit logs, Docker, job queue, React front end|G, OLD|
|O54|Live ingestion adapters: Elastic, Splunk, Wazuh, EDR, cloud;<br>approved export with confirmation|G, C|

|ID|Objective|Source|
|---|---|---|
|O55|Optional context graph + contextual risk score (OLD platform idea);<br>weights calibrated by experiment|OLD|
|O56|Detection-as-code product: CI/CD, per-rule docs and tests,<br>before/after heatmap, ADS-style templates (rationale, tests, blind<br>spots)|C, L I04|
|O57|PurpleLoop-Bench: public benchmark + leaderboard with frozen<br>splits and scorer|L, M|
|O58|Fine-tuned small domain model for Sigma (source-rule split before<br>expansion) and replay-reward training|L A09, M|
|O59|Plugin SDK, upstream verified rules to SigmaHQ, labeled dataset<br>release|C, M|
|O60|Human-governed autonomy: gap discovery proposes safe tests for<br>operator approval; longitudinal ageing study; multi-institution<br>evaluation|Unified V9|

Optional separate research branches from the OLD ideas (not required for V5 completion): federated learning for cross-organization model sharing, zero-trust posture monitoring as a principle only, phishing/malware modules. Recent literature already covers federated learning + XAI + IDS, so a combination alone is not novelty. 

### **7.3 AI/ML integration** 

- Fine-tuning a small Sigma model (Sigma-Hunter style: split source rules before expanding into examples; compare with replay outcomes, not only semantic grades); parameter-efficient methods first. 

- Replay-reward training: use verification signals (validity, recall, FP cost) as the reward; keep a frozen test. 

- Active learning from analyst accept/reject decisions to prioritize repair effort. 

- AI analyst (SentinelAI style, via Ollama): summary, risk level, evidence, hypotheses, recommended investigation; strict JSON validation, "do not invent evidence", event text treated as untrusted data; advisory only. 

- Triage clustering of alerts as analyst context; anomaly scores never count as detection proof. 

- Optional multi-agent pattern (developer / reviewer / validation agents) only with executiongrounded gates and human approval. 

Optional contextual risk model (OLD idea; predictive validity unproven, must be tested): 

```
R = w_1 V + w_2 E + w_3 A + w_4 T + w_5 C
```

V = vulnerability severity, E = exploitation evidence, A = asset criticality, T = threat-intel relevance, C = detection confidence; all inputs normalized; weights calibrated experimentally. 

### **7.4 Features and automation** 

- Scheduler: nightly/weekly approved campaigns, drift alerts, auto-revalidation of stale rules, "needs revalidation" queue. 

- Rule health score, stale-rule lifecycle, rollback. 

- Review UI with work queues, comments, evidence drill-down, audit history. 

- RBAC (JWT/OIDC), audit log, rate limiting, secrets management, database migrations. 

- Export manifest with hash/signature; no unattended production rollout. 

- Benchmark server: frozen splits, scorer, leaderboard. 

- Plugin SDK: new telemetry source, replay engine, rule language. 

- Optional: CTI/vulnerability enrichment (CVSS, EPSS, CISA KEV), SOAR-style approved workflows. 

### **7.5 Stack (additions)** 

PostgreSQL, Celery/RQ, FastAPI + Pydantic, Keycloak or another OIDC provider, React/Next.js, Docker Compose, Prometheus/Grafana, Elastic/OpenSearch, Splunk, Wazuh adapters, parameter-efficient finetuning tooling. Elasticsearch/Kafka/OpenSearch stay optional; the DuckDB + Parquet core is not replaced. 

### **7.6 Technique selector** 

Selector autonomous kintu human-governed: ATT&CK release diff, telemetry gap, ageing result theke notun safe test case propose kore; operator approve na korle kono emulation chole na. Technique pool V1-V4 theke ashe; notun technique ATT&CK version change-er por queue-te dhoke. 

### **7.7 Datasets** 

|Dataset|Use|Caution|
|---|---|---|
|Historical SigmaHQ revisions (Long and<br>Evans 2026)|Rule-ageing regression<br>cases|Pin commits; avoid training/test<br>overlap|
|SigmaHQ rule corpus (split by source<br>rule)|Fine-tuning, with Sigma-<br>Hunter-style discipline|Leakage into benchmark if rules<br>are reused|
|Rolling benign exposure (own or<br>partner environment)|Threshold auto-tuning|Privacy, pseudonymization,<br>consent|
|Analyst feedback logs|Active learning|Small sample; report learning<br>curves|
|BETH, CERT Insider Threat, LANL<br>authentication (OLD ML ideas)|Triage/anomaly<br>experiments only|Not endpoint-rule ground truth|
|CVE/CVSS, EPSS, CISA KEV|Optional risk enrichment|Not detection evidence|
|PurpleLoop-Bench splits|Public release|License and privacy review first|

### **7.8 Runs on your PC** 

- Platform mode: 32-64 GB RAM, Docker, PostgreSQL; treat as a local/lab deployment, never expose development services to the public internet. 

- Fine-tuning needs a GPU with enough VRAM or rented GPU time (assumption; estimate after V4). 

- Core replay and LLM inference still run on the V1 hardware class. 

### **7.9 Novelty and publishability** 

- Honest position: Wazuh, Security Onion, OpenCTI, TheHive/Cortex already cover monitoring, CTI and case management. PurpleLoop's differentiator is a measured verify-first loop with evidence traceability, not the number of integrations. 

- Publishable: PurpleLoop-Bench (benchmark/dataset paper), tool artifact, longitudinal ruleageing study, fine-tuning-with-replay-reward study; journal (Computers & Security, ACM DTRAP). 

- Product route: open-core CLI + GitHub Action; check name collisions with existing PurpleLoop repos before branding. 

### **7.10 Outcomes and next steps** 

- Continuous, human-governed detection-engineering platform; public benchmark and leaderboard; fine-tuned small model; plugin SDK; upstream SigmaHQ contributions; dataset release. 

- Next (beyond V5): multi-institution evaluation and longitudinal studies as external collaborations. 

### **7.11 Timeline and hours (960-1,320 h)** 

|Workstream|Hours|Weeks at 30 h/week|
|---|---|---|
|Continuous mode, scheduler, auto-revalidation|70-100|2.3-3.3|
|Rule-ageing monitor + threshold auto-tuning|60-90|2.0-3.0|
|Analyst feedback loop + active learning|40-60|1.3-2.0|
|Triage layer + AI analyst + injection tests|90-120|3.0-4.0|
|Platform: PostgreSQL, FastAPI hardening, RBAC/JWT,<br>audit, Docker, queue, React|140-170|4.7-5.7|
|Live adapters: Elastic, Splunk, Wazuh, EDR, cloud|60-90|2.0-3.0|
|Context graph + risk score + enrichment (optional)|70-90|2.3-3.0|
|Detection-as-code product: CI/CD, docs, ADS templates,<br>heatmap|50-70|1.7-2.3|
|PurpleLoop-Bench + leaderboard|70-90|2.3-3.0|

|Workstream|Hours|Weeks at 30 h/week|
|---|---|---|
|Fine-tuned small model + replay-reward training|90-120|3.0-4.0|
|Plugin SDK, upstream SigmaHQ, dataset release|60-90|2.0-3.0|
|Autonomous gap discovery, longitudinal and multi-<br>institution study|70-100|2.3-3.3|
|Final evaluation, writing, documentation|90-130|3.0-4.3|
|Total|960-1,320|32-44|

### **7.12 Resources mapped to V5** 

|Type|Resource|Use|Link|
|---|---|---|---|
|Paper|Evolution of Log-Based Detection Rules in<br>Public Repositories (Long, Evans; arXiv 2026)|Ageing/regression<br>cases|see Literature<br>Review PDF|
|Paper|Sigma-Hunter (Davaslioglu, Kompella; arXiv<br>2026)|Fine-tuning discipline|see Literature<br>Review PDF|
|Thesis|Haas, Universitat Hamburg 2020/21|Alert correlation, alert<br>unit|see Literature<br>Review PDF|
|Project|Palantir Alerting and Detection Strategies<br>framework|ADS template per rule|see Literature<br>Review PDF|
|Repo|elastic/detection-rules,splunk/contentctl|Release and CI<br>patterns|links in cell|
|Platform<br>docs|Wazuh, Security Onion,OpenCTI,<br>TheHive/Cortex,Elastic Security|Integration targets<br>and comparison|links in cell|
|Standards|NIST SP 800-61 Rev. 3,NIST SP 800-207, NIST<br>CSF 2.0, STIX 2.1,TAXII 2.1,MITRE ATT&CK|Incident-response<br>lifecycle, zero-trust<br>principle, intel<br>exchange|links in cell|
|Unverified<br>(earlier<br>chat)|Proactive Threat Detection Using Wazuh,<br>Winkler and Sharma (Computers & Security<br>2025,DOI)|Check the reported<br>precision/recall before<br>citing|not verified|
