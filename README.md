# Awesome Open LLMs [![Awesome](https://cdn.jsdelivr.net/gh/sindresorhus/awesome@d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

> Who actually ships open models: a survey of open-weight foundation model programmes worldwide, the organisations behind them, the licences they ship under, the machines they were trained on, and the public money that paid for it.

## Contents

- [Europe — EU-level programmes](#europe--eu-level-programmes)
- [Europe — national efforts](#europe--national-efforts)
- [The machines these models were trained on](#the-machines-these-models-were-trained-on)
- [Japan](#japan)
- [China](#china)
- [Korea](#korea)
- [Taiwan](#taiwan)
- [Southeast Asia](#southeast-asia)
- [India](#india)
- [Gulf states](#gulf-states)
- [North America](#north-america)
- [International and coordinated](#international-and-coordinated)
- [What this adds up to](#what-this-adds-up-to)

A survey of open-weight foundation model programmes worldwide — the organisations, the licences, the machines they trained on, and the public money behind them. Assembled as background for federating Fugaku, JUPITER and the CEA systems into a shared inference and training capability.

The question behind WeScale is not whether open models exist, but who is in a position to train the next one on federated public infrastructure. That turns out to be a much shorter list than the model release feeds suggest.

Three things separate a genuine partner from a logo on a slide: the group releases weights under terms that permit derivative work; it trains at a scale that needs national-class machines; and its compute already comes from a public allocation rather than a private cloud contract. Each entry below is marked against those three.

Figures are from primary sources — model cards, papers and programme pages — as of 19 October 2026. Where a widely repeated claim could not be traced to a primary source it is flagged unverified rather than repeated.


### Three findings worth your time

- **Licences are tightening at the frontier.** Several Chinese labs moved from MIT or Apache to bespoke licences exactly as their models got competitive.
- **Fully open — code, data and weights — is rare.** Roughly six efforts worldwide qualify; everyone else ships weights only.
- **Compute disclosure is close to absent.** Fewer than ten groups publish GPU-hours. No 2026 Chinese frontier run discloses its hardware at all.


## Europe — EU-level programmes

Two consortia hold the large EuroHPC allocations. **OpenEuroLLM** has over 10M GPU-hours across LUMI, LEONARDO, JUPITER and MareNostrum 5 but has not yet released a flagship — its coordinator cites difficulty securing compute, and the first weights are not due until the end of 2026. **EuroLLM** has shipped: a 22B model on 4T tokens trained on 400 H100 of MareNostrum 5, with its pretraining corpus released, and a 2M GPU-hour JUPITER allocation for multimodal work from 2026.

The **EUROPA consortium** won the Commission's Frontier AI Grand Challenge in June 2026 with a target of a fully open model above 400B parameters trained entirely on European public supercomputers — the prize being up to 2.5% of EU AI-optimised capacity for a year. That is the closest existing policy instrument to the WeScale thesis, and it is scheduled to deliver in 2027.

| Effort | Latest open release | Openness | Compute | Funding |
| --- | --- | --- | --- | --- |
| **[OpenEuroLLM](https://openeurollm.eu/)** — 20-partner consortium, coord. Charles University; co-led AMD Silo AI | “Prelude 9B” dense, 36 languages, **still training** on 10T tokens — **no flagship released**; first weights due 31 Dec 2026 | `open weights` Apache-2.0 on released artefacts; intended fully open | **>10M GPU-hours** strategic EuroHPC access granted Dec 2025 across LUMI, LEONARDO, **JUPITER**, MareNostrum 5; Prelude trains on LEONARDO | Digital Europe Programme GA 101195233 — ~€20M of €37.4M |
| **[EuroLLM](https://eurollm.io/)** — Unbabel + IST/IT Lisbon, Edinburgh, Paris-Saclay, Sorbonne, UvA | EuroLLM-22B on 4T tokens, 35 languages, Dec 2025; EuroMoE 2.6B-A0.6B; EuroVLM 9B | `fully open` Apache-2.0 + **EuroWeb-2512 corpus and EuroBlocks SFT released** | **MareNostrum 5, 400× H100** for the 22B; EuroMoE on 512× A100 on LEONARDO; **2M GPU-hours on JUPITER from 2026** | Horizon Europe UTTER 101070631, ERC DECOLLAGE, FCT, EuroHPC access |
| **[EU Institutional LLM](https://translation.ec.europa.eu/news-and-events/news/eu-institutional-llm-released-open-model-2026-07-16_en)** — European Commission, DG Translation | Mixtral-8x7B base trained on Euramis translation memory, all 24 official languages, Jul 2026 | `open weights` Apache-2.0 — but **access limited to EU-established legal entities** | Commission infrastructure | European Commission internal |
| **[EUROPA consortium](https://digital-strategy.ec.europa.eu/en/news/commission-selects-europa-consortium-winner-frontier-ai-grand-challenge-project-build-european-open)** — Domyn (IT) with Fraunhofer — Frontier AI Grand Challenge winner | Target: open-source **>400B**, all 24 EU languages, trained entirely on European public supercomputing — **release targeted 2027** | `not open` Not yet released; licence unstated | Prize is **up to 2.5% of EU AI-optimised compute for a year** | European Commission Frontier AI Grand Challenge, won Jun 2026 |
| **[TildeOpen-30B](https://tilde.ai/tildeopen-llm/)** — Tilde (Latvia) — Large AI Grand Challenge winner | 30B across 34 European languages, Sep 2025 | `open weights` CC-BY-4.0; corpus not released | **1.5M GPU-hours on 768× MI250X (LUMI)** | EU Large AI Grand Challenge — €250k + 2M GPU-hours |
| **[HPLT](https://hplt-project.org/datasets)** — Charles University, Prompsit, Oslo, Helsinki, Turku, Edinburgh | HPLT v3.0 — 198 languages, ~13.5T non-English tokens; v4.0 “Pool” from >10 PB of web archives | `fully open` CC0 data — underpins Poro/Viking, NorMistral and the OpenEuroLLM reference models | Dataset programme, not a training run | Horizon Europe GA 101070350 — €4.06M |


## Europe — national efforts

| Effort | Latest open release | Openness | Compute | Funding |
| --- | --- | --- | --- | --- |
| **[Apertus](https://huggingface.co/swiss-ai/Apertus-70B-Instruct-2509)** — Swiss AI Initiative — ETH Zurich, EPFL, CSCS | Apertus v1.5 8B / 70B, Jul 2026 — 262K ctx, image and audio input; v1.0 covered **1,811 languages** | `fully open` Apache-2.0 **with intermediate checkpoints, data-reconstruction scripts and full recipes** — the strongest open case in Europe | **Alps at CSCS — 4,096 GH200**; the initiative holds >10M GPU-hours/year | CHF 20M from the ETH Board through 2028 + CSCS compute in kind |
| **[Mistral AI](https://mistral.ai/news/mistral-large-4)** — Mistral AI, Paris — private (ASML-led €1.7B Series C) | Mistral Large 3 675B / 41B active, Dec 2025 and Small 4 119B / 6.5B active, Mar 2026 — **Large 4 (1.0T/52B) announced 6 Oct, weights not out** | `open weights` Apache-2.0 for much of the family; a modified-MIT tier; research-only for some — **no corpus, recipe or training code ever released** | Own EU datacentres: **Mistral Compute at Eclairion, 18,000 Grace Blackwell, ~40 MW**; Large 4 on 3,800 GB superchips | Private VC — ASML ~11%, Bpifrance, NVIDIA, a16z |
| **[Aleph Alpha](https://huggingface.co/Aleph-Alpha/Kolibri-1)** — Heidelberg — **being absorbed into Cohere** (agreement Sep 2026) | Kolibri-1 78.1B / 3.46B active, Oct 2026 — 24T tokens, 1.05M extrapolated ctx, 189-page report | `open weights` **Apache-2.0 — the company's first permissive licence**; everything earlier used the Open Aleph Licence, which bars commercial *and administrative* use | **768× B200 for 511 h ≈ 392k GPU-hours** pretrain, 6.4e23 FLOPs; RL on 256× B300 | Schwarz Gruppe, IPAI, Bosch, SAP; now Cohere |
| **[Salamandra / ALIA](https://alia.gob.es/)** — Barcelona Supercomputing Center with UPV/EHU, USC, Alicante, Jaén | ALIA-40B and salamandra-7B function-calling refresh, Jul 2026, 163,840 ctx; trained on 12.875T tokens | `open weights` Apache-2.0 core; **SFT and DPO data released, pretraining corpus explicitly will not be**; GPL-3.0 and RAIL variants exist | **MareNostrum 5 — 2,048 GPUs for ~215 days** for the 40B (no GPU-hour figure published) | SEDIA / Ministerio para la Transformación Digital — €8.43M + €7.66M; PRTR NextGenerationEU |
| **[Teuken / OpenGPT-X](https://opengpt-x.de/)** — Fraunhofer IAIS + IIS, TU Dresden, FZ Jülich, DFKI | Teuken-7B v0.6, all 24 EU official languages, 6T tokens — **project completed Mar 2025** | `open weights` Split: v0.6 is CC-BY-NC-4.0, the v0.4 commercial build is Apache-2.0; no data released | **JUWELS Booster at JSC, 3,744× A100** — not JUPITER | German BMWK, ~€14M |
| **[Soofi](https://huggingface.co/Soofi-Project)** — Fraunhofer IAIS + IIS, DFKI, TU Darmstadt and others — declared Teuken successor | Soofi S 30B-A3B hybrid Mamba-2 MoE on ~27T tokens, paper Jul 2026; ~100B target in training | `not open` **Every repo is gated with licence “closed-beta”** — the paper only says weights “will be released” | **German Industrial AI Cloud** (Deutsche Telekom, Munich), ~130 DGX B200 — not EuroHPC | German federal, ~€20M unverified |
| **[Poro / Viking](https://huggingface.co/LumiOpen)** — AMD Silo AI + TurkuNLP + LumiOpen, Finland | Poro 2 8B / 70B with Long and Math variants to 131K ctx, 2026; Poro-34B and Viking are from scratch | `open weights` Apache-2.0 for the from-scratch line; **Poro 2 is Llama Community Licence** — widely mis-reported as Apache | **LUMI — 512 MI250X for Poro-34B, 1,024 for Viking-33B**; Poro 2 added TensorWave MI325X | Horizon Europe HPLT + CSC allocation + AMD |
| **[PLLuM](https://pllum.org.pl/en/)** — NASK-PIB with six Polish institutes, under HIVE AI | 11 models published May 2026 — 4B / 8B / 12B / 70B base, instruct and chat | `open weights` Three-way split — Apache-2.0, CC-BY-NC-4.0 and Llama 3.1; **only ~28B of ~150B Polish tokens are redistributable** | **Bem2/LEM at WCSS (~300 H100) + Helios at Cyfronet (440 GH200)** — not LUMI | Ministerstwo Cyfryzacji — 14.5M + 19M + 6M PLN; deployed in mObywatel |
| **[Bielik](https://bielik.ai)** — SpeakLeash volunteer project + ACK Cyfronet AGH, Poland | Bielik-11B v3 base and instruct on **>1.1T tokens across 32 European languages**, 2026; Bielik-Guard safety classifiers | `open weights` Apache-2.0 throughout; corpus not released — an EU AI Act training-content summary is published instead | **Helios (256× GH200) and Athena at Cyfronet** | **In-kind PLGrid allocation, no cash grant** — volunteer-run |
| **[GPT-NL](https://www.tno.nl/en/digital/artificial-intelligence/gpt-nl/)** — TNO + SURF + NFI, Netherlands | GPT-NL 1.0 — 26B, 1.9T tokens seen, completed Dec 2025 | `not open` **Not open weights** — code Apache-2.0, the 524B-token public corpus is CC-BY-4.0, but weights are by licensed request only | **SURF Snellius — 88× H100 reserved** (the deliverable's own prose contradicts its tables) | €13.5M via RVO for the Ministry of Economic Affairs |
| **[NorMistral / NORA.LLM](https://huggingface.co/norallm)** — Language Technology Group, University of Oslo | NorMistral-11B-thinking, Dec 2025 — **released with its training data** | `fully open` Apache-2.0 with training data published | **LUMI — 256 GPUs for ~1 week**; NorBLOOM-7B used ~70,000 GPU-hours | EU co-funded + Norwegian national |
| **[Danish Foundation Models](https://www.foundationmodels.dk/)** — Copenhagen, SDU, Aarhus, Alexandra Institute | dfm-decoder-open-v0-7b — continued pretraining of EleutherAI's Comma on 30B tokens of **public-domain and openly licensed Danish only** | `fully open` Apache-2.0 — fully open by construction | **SDU UCloud, a single 8× B200 node** — notably not Gefion, the country's 1,528-H100 machine | DKK 30.7M, Ministry of Digital Affairs |
| **[GPT-SW3](https://www.ai.se/en/project/gpt-sw3)** — AI Sweden + RISE + WASP | 126M–40B on ~320B tokens — **no successor; last activity Jun 2024**. SE.LLMA announced Feb 2026 targets 8B and 70–120B | `not open` Modified BigScience RAIL — and **AI Sweden's own page says the models are no longer available for open download**; the 40B is manually gated | **Berzelius — 160× A100, ≈560,000 GPU-hours**, 14.5 t CO₂e | Vinnova, WASP / Knut and Alice Wallenberg; SE.LLMA adds SEK 30–40M |
| **[Minerva](https://huggingface.co/sapienzanlp/Minerva-7B-base-v1.0)** — Sapienza NLP with FAIR, CINECA, Babelscape — Italy | Minerva-7B instruct, Dec 2024 — **Minerva 20B announced for autumn 2026, not released** | `open weights` Apache-2.0 with a fully documented recipe over public corpora (~2.48T tokens) | **LEONARDO**, A100 64GB; GPU count and hours not published unverified | PNRR MUR FAIR / NextGenerationEU |
| **[Domyn (ex-iGenius)](https://www.domyn.com/compute)** — Milan — leads the EUROPA consortium | Domyn-Small 10B reasoning, May 2026; Italia 9B, 2024 — **Colosseum 355B and Domyn-Large are closed** | `open weights` MIT for the open pair; pretraining data never released | Own **Colosseum supercomputer** in southern Italy — ~80 GB200 NVL72 ≈ 6,000 Grace Blackwell, ~7 MW | ~$1.1bn raised, ~90% debt; G42, Eurizon, BNY |
| **[Meltemi / Llama-Krikri](https://huggingface.co/ilsp)** — ILSP, Athena Research Center — Greece | Llama-Krikri-8B instruct v1.5, 128K ctx, on a 110.2B-token Greek corpus including polytonic and Ancient Greek | `open weights` Meltemi is Apache-2.0; **Krikri is Llama 3.1 Community** — not OSI | **AWS via GRNET under the OCRE framework — 16× H200 for ~50 days. Neither model used EuroHPC.** | Greek national research funding |
| **[AMÁLIA](https://www.it.pt/News/NewsPost/5258)** — Instituto de Telecomunicações, IST, Unbabel, NOVA — Portugal | ~9B adapted from EuroLLM-9B plus vision and speech models, launched Jul 2026 | `open weights` Apache-2.0 | Inherited from the EuroLLM line | Portugal's Recovery and Resilience Plan — €5.5M |
| **[UK-LLM / BritLLM](https://llm.org.uk/)** — UCL-led, United Kingdom | Caernarfon 3B on >1.4T tokens with Welsh, Irish, Scots and Scottish Gaelic parallel text | `open weights` ODC-By 1.0 on the weights — unusual; data pipeline documented | **Isambard-AI (GH200)** | DiRAC, Microsoft AFMR, UCL, UKRI — **no UK government general-purpose open model exists** |


## The machines these models were trained on

This is the substrate a federation would actually knit together. Two things stand out. First, the European public machines are **not the bottleneck** — LUMI, LEONARDO, MareNostrum 5 and now JUPITER have all hosted real pretraining runs, and the EuroHPC access modes already award allocations at the million-GPU-hour scale. Second, several of the best-funded national efforts **chose not to use them**: Greece trained Meltemi and Krikri on AWS, Germany's Soofi runs on a Deutsche Telekom cloud, and Denmark's open model used a single 8-GPU node rather than the country's own 1,528-H100 Gefion.

No EuroHPC AI Gigafactory has been designated. The formal tender closed for submissions on 12 November 2026 with awards expected in early 2027 — up to seven sites, €10bn public and at least €20bn private. Until then, federating the existing machines is the only path to frontier-scale European capacity.

| Machine | Accelerators | Rmax · rank | Funding | Models trained there |
| --- | --- | --- | --- | --- |
| **JUPITER** — Germany · EuroHPC / FZ Jülich | ~24,000 GH200 | 1,000.0 PF · #5 | €273M — 50% EuroHPC, 25% BMBF, 25% NRW | EuroLLM multimodal (2M GPU-h from 2026); OpenEuroLLM |
| **LUMI** — Finland · EuroHPC / CSC | 11,912 AMD MI250X | 379.7 PF · #11 | ~€144.5M, 50/50 | Poro-34B, Viking, TildeOpen-30B, NorMistral, OLMo 1 |
| **Alps** — Switzerland · CSCS (national) | 10,752 GH200 | 434.9 PF · #10 | ETH Domain | **Apertus 8B/70B — 4,096 GH200** |
| **LEONARDO** — Italy · EuroHPC / CINECA | 13,824 A100-64 | 241.2 PF · #12 | EuroHPC + MUR | Minerva, Velvet, Italia 9B, GaMS-27B, OpenEuroLLM Prelude |
| **Isambard-AI** — United Kingdom · Bristol | 5,448 GH200 | 216.5 PF · #13 | £225M UK DSIT / UKRI | Nightingale AI, BritLLM, Lumen Sovereign |
| **MareNostrum 5** — Spain · EuroHPC / BSC | 4,480 H100-64 | 175.3 PF · #16 | €151.4M + €129M AI upgrade | **ALIA-40B — 2,048 GPUs × 215 days**; EuroLLM-22B |
| **Fugaku** — Japan · RIKEN | 158,976 A64FX nodes | — | National | Fugaku-LLM-13B (13,824 nodes) |
| **ABCI 3.0** — Japan · AIST | 6,128 H200 | 6.2 EF FP16 | National (METI) | LLM-jp, Swallow, ELYZA |
| **Daedalus** — Greece · EuroHPC / GRNET | >2,000 GH200 | 85.7 PF · #31 | €58.9M — 35% EuroHPC, 65% Greece RRF | Inaugurated 19 Oct 2026 — no models yet |
| **Alice Recoque** — France · EuroHPC / GENCI-CEA | Eviden + AMD | ~1 EF expected | ~€355M acquisition, €554M over 5 years | Future |


## Japan

**GENIAC** (METI/NEDO) subsidises compute and training: cycle 3 selected 24 themes in Jul 2025, cycle 4 selected 16 in Jun 2026, with GENIAC-PRIZE adding roughly ¥1B in prizes. The compute is **ABCI 3.0** at AIST (766 nodes, 6,128× H200, 6.2 EF FP16, generally available since Jan 2025, with an LLM support programme allocating up to 60 days of node time), **TSUBAME 4.0** at Science Tokyo, and **Fugaku** for CPU-era work.

Japan is the clearest case of a public programme producing genuinely open artefacts: LLM-jp publishes corpus and recipes alongside weights. The counter-examples are instructive too — Fujitsu Takane, NTT tsuzumi and NEC cotomi are all closed, and SB Intuitions stopped opening weights at Sarashina3.

| Effort | Latest open release | Openness | Compute | Funding |
| --- | --- | --- | --- | --- |
| **[LLM-jp](https://llm-jp.nii.ac.jp/en/release-en/)** — NII + LLM-jp consortium | llm-jp-4.1 8B / 32B-A3B / 33B thinking models, Sep 2026; LLM-jp-4-VL-9B | `fully open` Apache-2.0 · corpus + recipes released | **ABCI 3.0** (6,128× H200); 11.7T of 19.5T tokens trained | METI/NEDO GENIAC + MEXT |
| **[Swallow](https://swallow-llm.github.io/)** — Institute of Science Tokyo + AIST | GPT-OSS-Swallow 20B / 120B and Qwen3-Swallow 8B / 30B-A3B / 32B, Feb 2026 | `open weights` Apache-2.0 (continual pretraining) | **TSUBAME 4.0** + **ABCI 3.0**; FP8 CPT ≈20% faster | AIST policy budget, MEXT, JSPS 25H01137 |
| **[PLaMo](https://huggingface.co/pfnet)** — Preferred Networks / Preferred Elements | plamo-3-nict 2B / 8B / 31B base, Aug–Oct 2026, distilled from a 120B/3T-token base | `open weights` PLaMo Community License — commercial use capped at ¥1B revenue | PLaMo-100B on Google Cloud A3 (H100); PLaMo 3 hardware undisclosed unverified | GENIAC R1, NEDO Post-5G, NICT collaboration |
| **[Fugaku-LLM](https://huggingface.co/Fugaku-LLM/Fugaku-LLM-13B-instruct)** — RIKEN, Fujitsu, Science Tokyo, Tohoku U, CyberAgent | Fugaku-LLM-13B, May 2024 — **no successor**; org dormant since Jan 2025 | `open weights` Fugaku-LLM Terms of Use (commercial OK, use restrictions) | **Fugaku**, 13,824 nodes, A64FX CPU-only, 380B tokens | National (RIKEN/Fujitsu) |
| **[Rakuten AI](https://huggingface.co/Rakuten/RakutenAI-3.0)** — Rakuten Group | RakutenAI-3.0 671B / 37B active MoE, 128K ctx, Mar 2026 | `open weights` Apache-2.0 | Own GPU cluster for 7B; 3.0 partly GENIAC-subsidised, details unpublished unverified | Self-funded, then GENIAC R3 |
| **[Sarashina](https://huggingface.co/sbintuitions)** — SB Intuitions (SoftBank) | Sarashina2 7B / 13B / 70B (MIT) and 2.2 small models — **Sarashina3 is not open** | `open weights` MIT for Sarashina2; NonCommercial for some variants | Own cluster, self-reported ~13.7 EF, 10,000+ GPUs incl. ~4,000 Blackwell unverified | GENIAC + SoftBank |
| **[ELYZA](https://huggingface.co/elyza)** — ELYZA (KDDI group) | ELYZA-Thinking-1.0 33B / 32B-A3B on LLM-jp-4 bases, Oct 2026 | `open weights` Apache-2.0 or Llama Community, by base | GENIAC R1 (hundreds of H100); ~13% exclusive ABCI allocation | GENIAC, AIST programme |
| **[Stockmark](https://huggingface.co/stockmark)** — Stockmark Inc. | Stockmark-2-100B-Instruct — 96B from scratch on 2.0T tokens; Nemotron-3-Nano-Omni 33B, Aug 2026 | `open weights` MIT | GENIAC R2, Megatron-LM; GPU count unpublished unverified | GENIAC R2 and R3 |
| **[ABEJA](https://huggingface.co/abeja)** — ABEJA Inc. | ABEJA-Qwen3-14B-Agentic-256k, Mar 2026 | `open weights` Apache-2.0 | Cluster unspecified unverified | GENIAC cycles 1, 2 and 4 |
| **[NICT](https://www.soumu.go.jp/main_content/000997288.pdf)** — National Institute of Information and Communications Technology | 13B–311B research prototypes; **no public weights** — reaches the public only via PLaMo 3 NICT | `API only` Shared under joint research only | Own national allocation | MIC (government) |


## China

There is no single named national grant programme. State involvement runs through institutes — **Shanghai AI Laboratory** and **BAAI** are directly state-backed — and through municipal AI investment funds that hold stakes in Zhipu and Baichuan. Everything else is corporate or VC money.

The notable pattern of 2026 is **licence drift**: Qwen, GLM, Kimi, MiniMax and StepFun all moved from permissive terms to bespoke licences as their flagship models became competitive. Tencent moved the other way, adopting Apache-2.0 and dropping the geographic exclusions that had made Hunyuan unusable in Europe.

| Effort | Latest open release | Openness | Compute | Funding |
| --- | --- | --- | --- | --- |
| **[Qwen](https://huggingface.co/Qwen)** — Alibaba Cloud / Tongyi Lab | Qwen3 dense 0.6B–32B and MoE 30B-A3B / 235B-A22B; Qwen3.8 2.4T / 95B active, 1.01M ctx, Aug 2026 | `open weights` Apache-2.0 for most of Qwen3; bespoke qwen3.8-max at the top | PAI-Lingjun, Megatron, “up to 10,000 GPUs”; GPU type undisclosed unverified | Alibaba (private) |
| **[DeepSeek](https://huggingface.co/deepseek-ai)** — DeepSeek / High-Flyer | DeepSeek-V4.1-Flash 763B, 17 Oct 2026; V4-Pro 1.7T, Aug 2026 | `open weights` MIT across the V3/R1/V4 line; data not released | V3: **2,048× H800**, 2.788M GPU-hours, FP8 — V4-era hardware undisclosed | Private (High-Flyer) |
| **[GLM](https://huggingface.co/zai-org)** — Zhipu AI / Z.ai | GLM-5.3 753B and 5.3-Flash 321B, Oct 2026 | `open weights` **Drifted**: GLM-4.5/4.6 were MIT, GLM-5.3 ships a bespoke glm-5.3 licence | Ascend NPU deployment documented; the all-Ascend training claim is secondary-source only unverified | State-linked municipal AI funds; HKEX-listed Jan 2026 |
| **[Kimi](https://huggingface.co/moonshotai)** — Moonshot AI | Kimi-K3 2.8T / 104B active, 896 experts, 1M ctx, MXFP4 QAT, 2026 | `open weights` **Drifted**: K2 was modified MIT, K3 ships a bespoke Kimi K3 Licence | Evaluations run on H20; training hardware undisclosed | Alibaba ~36%, Tencent, HongShan, IDG |
| **[MiniMax](https://huggingface.co/MiniMaxAI)** — MiniMax | MiniMax-M3 428B / 23B active, 1M ctx | `open weights` **Drifted**: M2 was MIT, M3 is minimax-community | M1 RL: **512× H800, ~3 weeks, ≈US$535K** — a rare explicit disclosure | Alibaba, Tencent, IDG, HongShan; HK IPO Jan 2026 |
| **[Hunyuan](https://huggingface.co/tencent)** — Tencent | Hy4-preview 770B / 49B active, 1M ctx, Aug 2026; Hy3 295B / 21B active | `open weights` **Loosened** to Apache-2.0 — the old Community Licence excluded the EU, UK and Korea | Undisclosed unverified | Tencent corporate |
| **[InternLM / Intern-S](https://huggingface.co/internlm)** — Shanghai AI Laboratory | Intern-S2 403B, Sep 2026; Intern-S1-Pro 917B | `fully open` Apache-2.0 weights plus the WanJuan corpora and OpenCompass evaluation | Undisclosed; Ascend adaptation claimed for S1-Pro unverified | **State-backed** — Shanghai Municipality + MOST |
| **[Ling / Ring / Ming](https://huggingface.co/inclusionAI)** — Ant Group · InclusionAI | Ling-3.1-flash 572B, Oct 2026 | `open weights` MIT or Apache across the org | Undisclosed unverified | Ant Group (private) |
| **[MiMo](https://huggingface.co/XiaomiMiMo)** — Xiaomi | MiMo-V2.6-Pro-RL 1T and Flash 311B, Oct 2026 | `open weights` MIT — ships with RL task environments and training framework | Undisclosed unverified | Xiaomi (private) |
| **[LongCat](https://huggingface.co/meituan-longcat)** — Meituan | LongCat-2.0 1.8T, Jul 2026, with FP8/INT8 variants | `open weights` MIT | Reported trained on domestic accelerators unverified | Meituan (private) |
| **[Step](https://huggingface.co/stepfun-ai)** — StepFun | Step-5-Preview 604B, Oct 2026 | `open weights` **Drifted** to a bespoke StepFun Model Licence | Undisclosed unverified | Private / VC |
| **[ERNIE](https://huggingface.co/baidu)** — Baidu | ERNIE 4.5 family, 0.3B–424B, Jun 2025 — **no ERNIE 5.0 open release** | `open weights` Apache-2.0 — a reversal from closed | Undisclosed unverified | Baidu corporate |
| **[Seed-OSS](https://huggingface.co/ByteDance-Seed)** — ByteDance Seed | Seed-OSS-36B dense, 512K ctx, 12T tokens, Aug 2025 — no newer generation found | `open weights` Apache-2.0 | Undisclosed unverified | ByteDance corporate |
| **[Yi](https://github.com/01-ai/Yi)** — 01.AI | Yi-1.5 6B/9B/34B remains downloadable but is legacy — **pretraining from scratch stopped Mar 2025** | `open weights` Apache-2.0 | n/a | Private; pivoted to enterprise software |


## Korea

The **MSIT Sovereign AI Foundation Model Project** (₩213.6B, announced Aug 2025) ran as an elimination tournament: 15 applicants → 5 consortia → a Dec 2025 cut that removed Naver Cloud and NC AI. The three survivors — LG, SK Telecom and Upstage — each received **1,000 NVIDIA B200 GPUs**.

Open release is not a documented contractual requirement, but it is the observed practice: every surviving consortium shipped its programme deliverable under Apache-2.0, even where the same organisation keeps its commercial line non-commercial. That makes Korea the clearest example of public funding reliably producing permissively licensed frontier-scale weights.

| Effort | Latest open release | Openness | Compute | Funding |
| --- | --- | --- | --- | --- |
| **[K-EXAONE](https://huggingface.co/LGAI-EXAONE/K-EXAONE-2.0-750B-A37B)** — LG AI Research | K-EXAONE-2.0 750B / 37B active, 262K ctx, Aug 2026 | `open weights` **Apache-2.0** — note the split: the commercial EXAONE line is explicitly non-commercial | MSIT allocation, 1,000× B200; GPU-hours undisclosed unverified | MSIT Sovereign AI Foundation Model Project |
| **[A.X](https://huggingface.co/skt/A.X-K2)** — SK Telecom + consortium | A.X-K2 688B / 33B active, 262K ctx, 8.2T tokens, native FP8, 2026 | `open weights` Apache-2.0 — among the most permissive sovereign releases anywhere | MSIT allocation, 1,000× B200 | MSIT Sovereign AI; with Krafton, 42dot, Rebellions, SNU, KAIST |
| **[Solar](https://huggingface.co/upstage/Solar-Open2-250B)** — Upstage | Solar-Open2 250B / 15B active, 1.05M ctx, Jul 2026 — Solar Pro 2/4 are closed | `open weights` Upstage Solar Licence — derivatives must carry the name and attribution | MSIT allocation, 1,000× B200 | MSIT Sovereign AI |
| **[HyperCLOVA X SEED](https://huggingface.co/naver-hyperclovax)** — Naver | SEED-Think 33B VLM, Sep 2026 — the flagship tier stays API-only | `open weights` HyperCLOVA X SEED Licence — commercial use allowed but **revocable** | Naver Cloud own infrastructure | Naver's own initiative — **eliminated** from the sovereign programme in Dec 2025 |
| **[Mi:dm](https://huggingface.co/K-intelligence)** — KT | Mi:dm 2.0 Base 11.5B and Mini 2.3B, 2025 | `open weights` MIT — no unusual restrictions | KT own infrastructure | Corporate; not in the government consortium |
| **[Kanana](https://huggingface.co/kakaocorp)** — Kakao | Kanana-2 30B-A3B and small models, Dec 2025 – Jul 2026 | `open weights` **Tightened**: Apache-2.0 → Kanana Open Licence (separate licence above 10M MAU) | Kakao own infrastructure | Corporate |


## Taiwan

| Effort | Latest open release | Openness | Compute | Funding |
| --- | --- | --- | --- | --- |
| **[TAIDE](https://taide.stpi.niar.org.tw/en)** — NSTC Taiwan + NCHC | Gemma-3-TAIDE-12b-Chat, Feb 2026 — base shifted from Llama to Gemma; embeddinggemma-GTAIDE, Jun 2026 | `open weights` TAIDE Community Licence, gated; commercial clauses live off-platform unverified | **Taiwania 2** (2,016× V100, 9 PF) plus 9× DGX H100 | NSTC (government), compute via NCHC/NARLabs |
| **[Breeze](https://huggingface.co/MediaTek-Research)** — MediaTek Research | Llama-Breeze2-8B-Instruct multimodal, Jan 2025; BreezyVoice TTS, Breeze-ASR-25 | `open weights` Per-model, inheriting Llama / Mixtral terms unverified | Corporate | MediaTek (private) |
| **[FoxBrain](https://huggingface.co/FoxconnAI)** — Foxconn / Hon Hai Research Institute | 70B Llama-3.1-based, Mar 2025 — weights are **gated behind email approval** despite the open framing | `API only` Gated access | **120× H100** + Quantum-2 InfiniBand, ~4 weeks | Foxconn corporate |


## Southeast Asia

Singapore's **National Multimodal LLM Programme** (S$70M via NRF and IMDA) is the region's only sustained public funding line, and AI Singapore is unusual in publishing GPU-hours and carbon figures on its model cards. Vietnam, the Philippines and most of the region have no national open-weight model; Indonesia's effort is a corporate consortium riding a sovereign cloud rather than a grant programme.

| Effort | Latest open release | Openness | Compute | Funding |
| --- | --- | --- | --- | --- |
| **[SEA-LION](https://huggingface.co/aisingapore)** — AI Singapore | Nemotron-SEA-LION-v4.8 30B-A3B / 120B-A12B, Sep 2026, 8 SEA languages | `open weights` MIT for v4.8 | **2,688 H200 GPU-hours** for the 120B, disclosed on the card with carbon figures | National Multimodal LLM Programme — S$70M, NRF + IMDA |
| **[Sailor2](https://github.com/sail-sg/sailor2)** — Sea AI Lab + SUTD | Sailor2 1B / 8B / 20B, Qwen2.5 base +500B tokens, 14–15 SEA languages | `fully open` Apache-2.0 with SailCraft and RegMix data tooling; full raw corpus not confirmed unverified | Undisclosed | Sea Group / SUTD |
| **[Typhoon](https://opentyphoon.ai/)** — SCB 10X (SCBX), Thailand | typhoon2.5-qwen3 30B-A3B; Typhoon-OCR; Typhoon ASR Real-Time | `open weights` Apache-2.0 or Gemma Licence by base; vision/audio research-only | Together AI and SambaNova | **Privately funded by SCBX** — not a government programme |
| **[Sahabat-AI](https://huggingface.co/Sahabat-AI)** — GoTo + Indosat, with AI Singapore | 70B Llama-3.1-based, Jun 2025; a 27B Gemma-3 model announced 19 Oct 2026 | `open weights` Llama 3.1 Community Licence | Hosted on the sovereign “GPU Merdeka” cloud | Corporate consortium, Indonesian sovereign-cloud alignment |
| **[MaLLaM](https://huggingface.co/mesolitica)** — Mesolitica, Malaysia | mallam-5B-4096 and 1.1B — Malay from scratch on a 90B-token corpus | `open weights` Open weights unverified | ~10 nodes of A100s | Private |
| **[SeaLLMs](https://huggingface.co/SeaLLMs)** — Alibaba DAMO Academy, Singapore | SeaLLMs-v3 1.5B/7B, 2024 — latest activity is SeaLLMs-Audio-7B; core text line stalled | `open weights` Not stated per repo unverified | Alibaba infrastructure | Alibaba corporate |


## India

The **IndiaAI Mission** (₹10,372 crore over five years, approved Mar 2024) built a GPU pillar that reached roughly **38,000 GPUs** — 12,896 H100 and 1,480 H200 in the first round, with a 2026 round adding 1,050 Google Trillium TPUs, the programme's first non-NVIDIA capacity — subsidised to around ₹65 per GPU-hour.

Twelve teams were funded to build foundation models. **Only Sarvam and BharatGen have shipped open weights**; the other nine are funded or announced only unverified. No contractual open-release obligation was found in the programme documents — open publication appears to be a grantee choice.

| Effort | Latest open release | Openness | Compute | Funding |
| --- | --- | --- | --- | --- |
| **[Sarvam](https://huggingface.co/sarvamai)** — Sarvam AI | sarvam-30b 30B / 2.4B active on 16T tokens and sarvam-105b 105B / 10.3B active — first from-scratch Indian MoE, Mar 2026 | `open weights` Apache-2.0 | Subsidised H100 access via Yotta/Shakti, ~4,096 H100 reported unverified | IndiaAI Mission — ₹246.72 crore (≈US$30M) |
| **[BharatGen](https://huggingface.co/bharatgenai)** — IIT Bombay-led consortium | Param-1 2.9B bilingual on 7.5T tokens, plus a 7B/MoE variant covering 15 languages; Patram 7B document VLM | `open weights` Code MIT but **weights are non-commercial** | IndiaAI GPU pillar | IndiaAI Mission — ₹1,058.52 crore, the largest single allocation |
| **[AI4Bharat](https://huggingface.co/ai4bharat)** — IIT Madras | IndicTrans2 200M–1B across 22 languages; IndicBERT v2; IndicF5 and indic-parler-tts | `fully open` MIT — the most unambiguously open Indian effort | Academic allocations | Academic / philanthropic |
| **[Krutrim](https://huggingface.co/krutrim-ai-labs)** — Ola | Krutrim-2 12B, Mistral-NeMo-based, Jan 2025 | `open weights` Krutrim Community Licence v1.0 — not OSI | Ola's own infrastructure | Corporate |


## Gulf states

Abu Dhabi funds three distinct lines — TII's Falcon, G42's Jais and MBZUAI's K2 — and MBZUAI's K2 Horizon is one of the very few efforts anywhere that publishes data, recipes and intermediate checkpoints alongside weights. Saudi Arabia's SDAIA took the opposite path: the 7B preview is open, the 34B production model is not, and the newer HUMAIN model is API-preview only.

| Effort | Latest open release | Openness | Compute | Funding |
| --- | --- | --- | --- | --- |
| **[Falcon](https://falconllm.tii.ae/)** — TII, Abu Dhabi | Falcon-H1-Arabic 3B / 7B / 34B, Jan 2026, tops the Open Arabic leaderboard; Falcon-H1R reasoning 7B beats Qwen3-32B | `open weights` TII Falcon-LLM Licence 2.0 — Apache-derived, royalty-free commercial with attribution | Falcon-40B/180B used AWS SageMaker up to 4,096 A100; nothing disclosed for H1 unverified | ATRC (Abu Dhabi government); Falcon Foundation (US$300M) |
| **[Jais](https://huggingface.co/inception42)** — Inception / Core42 (G42) + MBZUAI | Jais 3, Oct 2026 — six models from 0.9B to 375B / 23B active, plus Jais Speech | `open weights` Apache-2.0 throughout | Original Jais-13B on **Condor Galaxy-1** (Cerebras/G42, 4 EF); not confirmed for Jais 3 unverified | G42 / Abu Dhabi |
| **[K2 Horizon](https://huggingface.co/IFM)** — MBZUAI Institute of Foundation Models | A six-model family 0.9B–375B-A23B, Sep 2026; K2 Think 32B reasoning on Cerebras wafer-scale; K2 Think V2 70B reasoning model on K2-V2-Instruct, Jan 2026 | `fully open` Apache-2.0 **with data, recipes and checkpoints** — continuing the LLM360 tradition | K2-65B: 480 A100 on DGX Cloud with full training logs published | MBZUAI (Abu Dhabi government university) |
| **[ALLaM](https://huggingface.co/humain-ai/ALLaM-7B-Instruct-preview)** — SDAIA / HUMAIN, Saudi Arabia | ALLaM-7B-Instruct-preview is the only open release — **ALLaM-34B is product-only**, no weights, no report | `open weights` HF tag reads Apache-2.0; a missing LICENSE file has been flagged unverified | **128–1,024 A100, ≈5M GPU-hours**, InfiniBand/RoCE | SDAIA (government); commercialised via PIF-backed HUMAIN |


## North America

**NSF NAIRR** moved from pilot to a permanent Operations Center in Sep 2026, led by SDSC with TACC, at up to $35M over five years — 930+ research projects supported, but it is an allocation programme, not a model builder. The **Genesis Mission** executive order of Nov 2025 directs the DOE labs to build scientific foundation models on an American Science and Security Platform, with $320M initial and over $5B in announced federal commitments across 278 projects — and **no open-weights or open-data commitment in either document**.

US policy is nonetheless formally pro-open: NTIA's 2024 report recommended against restricting model weights, and the July 2025 AI Action Plan explicitly calls for “leading open models founded on American values.” In practice the open frontier is carried by Ai2, EleutherAI, Hugging Face and Stanford's Marin — all philanthropically or NSF-funded, none of them a national lab.

| Effort | Latest open release | Openness | Compute | Funding |
| --- | --- | --- | --- | --- |
| **[Olmo](https://allenai.org/olmo)** — Allen Institute for AI (Ai2) | Olmo 3 7B / 32B with Base, Think, Instruct and RL-Zero variants; Olmo Hybrid 7B, Mar 2026; Bolmo byte-level | `fully open` Apache-2.0 / ODC-BY with **weights, Dolma 3 data (~9.3T tokens), code, intermediate checkpoints and W&amp;B logs** — the strongest fully open programme in the world | **1,024 H100 — ~234k GPU-h (7B) and ~1.05M GPU-h (32B)**, ~681 MWh for the 32B | Paul Allen philanthropy + **NSF and NVIDIA $152M** for the OMAI cluster |
| **[Llama → Muse](https://dev.meta.ai/)** — Meta | Muse Spark Open 816B / 42B active, Oct 2026; Muse Glimmer 30B, Aug 2026 — **no Llama release since Apr 2025** | `open weights` Muse Model Licence swaps Llama's 700M-MAU clause for a $20M-revenue threshold — source-available, not OSI. **All of Llama 4 is unlicensed to EU-domiciled entities.** | Llama 3.1 used 39.3M H100-hours cumulative; **Muse compute not disclosed** | Meta corporate — 2026 capex guidance $115–135B |
| **[Nemotron](https://research.nvidia.com/labs/nemotron/)** — NVIDIA | Nemotron 3.5 Super VL 120B-A12B, Oct 2026; Ultra 550B-A55B, Jun 2026 — hybrid Mamba-2 with NVFP4 pretraining | `open weights` OpenMDW-1.1 — permissive, not OSI. **But the most aggressive open-data publisher of any vendor**: Nemotron-CC-v2 at 6,585B tokens, post-training sets under CC-BY-4.0, 900k+ RL tasks | **No GPU count or GPU-hours disclosed for any Nemotron 3/3.5 run** — unverified | NVIDIA corporate |
| **[Granite](https://www.ibm.com/granite)** — IBM | Granite 4.2, Aug 2026, with native chain-of-thought; Switch 4.1 8B / 30B modular base, Oct 2026; 512K ctx | `open weights` **Apache-2.0 throughout with no acceptable-use rider — the cleanest governance in the survey.** Machine-readable AI Bill of Materials, EU AI Act training-content summaries, cryptographically signed, ISO/IEC 42001 accredited | Blue Vela (~5–6k H100), now a GB200 NVL72 cluster at CoreWeave | IBM corporate |
| **[Gemma](https://ai.google.dev/gemma/docs/releases)** — Google DeepMind | Gemma 4 — E2B, E4B, 12B Unified (encoder-free raw audio + image), 26B-A4B and 31B dense, Mar 2026 | `open weights` **Gemma 4 is the first Apache-2.0 release**; everything before it is the Gemma Terms of Use. Corpus never released | **4,096–12,288 TPU v5p/v6e** depending on variant | Google corporate |
| **[EleutherAI](https://www.eleuther.ai/)** — EleutherAI (non-profit) | Comma v0.1-2T 7B, Jun 2025, trained only on openly licensed text; Pythia suite with 154 checkpoints per model | `fully open` Apache-2.0 with **The Pile and Common Pile v0.1 (8 TB, Open-Definition licensing only)** | **512× AMD MI300A at LLNL** for Comma; 96 donated A100 for GPT-NeoX-20B | Open Philanthropy, Mozilla, Omidyar — budget under $3M/yr |
| **[SmolLM / FineWeb](https://huggingface.co/blog/smollm3)** — Hugging Face | SmolLM3-3B, 11.2T tokens, 128K ctx, dual-mode reasoning | `fully open` Apache-2.0 with data mixture, configs and intermediate checkpoints; **FineWeb (~18.5T), FineWeb-2 (1,868 language pairs) and FinePDFs (~3T) under ODC-By** | **384× H100 for 24 days ≈ 220,000 GPU-hours** | VC — **NVIDIA agreed to acquire HF for ~$12.9B, closing H1 2027** |
| **[Marin / Open Athena](https://marin.community/)** — Stanford | Marin 32B “mantis”, Oct 2025; **Marin 535B-A23B on 18T tokens currently training with a public progress tracker** | `fully open` Fully open *development* — code, data, experiments, hyperparameters and training logs public, open to outside contributors | Google TPU Research Cloud + Huang Foundation GPUs | Siegel Family Foundation, Fulcrum Science, Schmidt Sciences |
| **[Trinity](https://www.arcee.ai/blog/trinity-large-thinking)** — Arcee AI | Trinity-Large-Thinking — ~400B-class reasoning agent on a custom attention-first MoE, 17T tokens, 512K ctx, Apr 2026 | `open weights` Apache-2.0; training data not released | **Pretraining on 2,048 B300, post-training across 1,152 H100** | Private — one of very few from-scratch frontier-scale US open models from a startup |
| **[Beam](https://reflection.ai/blog/introducing-beam)** — Reflection AI | 501B / 23B active sparse MoE for coding and agentic work — weights released 16 Oct 2026 | `open weights` Apache-2.0 with technical report and BF16/FP8/NVFP4 formats | Not disclosed | Private VC |
| **[Phi](https://huggingface.co/microsoft)** — Microsoft | Phi-4-reasoning-vision 15B, Mar 2026 — **there is no Phi-5** | `open weights` MIT, genuinely OSI — but **no training data has ever been released**, and the pipeline is heavily synthetic | **240× B200 for 4 days**; Phi-4 14B used 1,920 H100 for 21 days | Microsoft corporate |
| **[Cohere Labs / Aya](https://huggingface.co/CohereLabs)** — Cohere, Canada — acquiring Aleph Alpha | Tiny Aya 3.35B across 70+ languages, Feb 2026, on-device; Command A 111B | `open weights` **CC-BY-NC-4.0 — non-commercial**; production use requires an enterprise contract | A single cluster of **64 H100** for Tiny Aya | Private VC |
| **[FORGE](https://www.ornl.gov/publication/forge-pre-training-open-foundation-models-science)** — Oak Ridge National Laboratory | FORGE-S/M/L up to 25.6B on 257B tokens from 200M+ scientific articles | `fully open` Training corpus and code published | **Frontier — scaling to 2,048 AMD MI250X at 28% of peak** | DOE |
| **[AuroraGPT](https://www.alcf.anl.gov/science/projects/auroragpt-large-scale-foundation-model-advancing-science-0)** — Argonne National Laboratory | Served only on the ALCF Inference Service to credentialed users — **no public weights, no HF org** | `not open` Service access only | INCITE allocation of **3,000,000 Aurora node-hours** | DOE |
| **[Prithvi / Surya](https://huggingface.co/nasa-ibm-ai4science)** — NASA + IBM, with Jülich Supercomputing Centre | Prithvi-EO-2.0 300M / 600M geospatial; Prithvi WxC 2.3B weather; Surya 366M solar, Aug 2026 | `fully open` Open weights and code via TerraTorch; Surya ships its data | Jülich Supercomputing Centre partnership | NASA + IBM |


## International and coordinated

Two of these are direct precedents for WeScale. **BLOOM** showed in 2022 that a thousand-researcher collaboration could train a 176B model on a single national machine, Jean Zay, and release both the weights and the 1.61 TB corpus — a template for coordinated public training. **Project Tapestry**, with Yann LeCun as scientific lead, is attempting precisely the federated version: a frontier base model trained across member sites, with Phase 0 completed in September 2026 across four sites on three continents.

The cautionary case is **Current AI**: over $400M pledged at the Paris summit in February 2025, and by October 2026 no model, no corpus, and $3.2M actually disbursed. Pledged is not disbursed, and a federation's credibility will rest on shipping something.

| Effort | Latest open release | Openness | Compute | Funding |
| --- | --- | --- | --- | --- |
| **[Common Pile](https://blog.eleuther.ai/common-pile/)** — EleutherAI with Toronto/Vector, HuggingFace, Ai2, Cornell, MIT, CMU, LLNL | v0.1 — **8 TB across 30 sources, openly licensed or public domain only**, Jun 2025; trained into Comma v0.1 | `fully open` Open-Definition compliant throughout | Two years of work; models trained on 512 MI300A at LLNL | Distributed academic and philanthropic |
| **[Common Corpus](https://huggingface.co/datasets/PleIAs/common_corpus)** — Pleias, Paris, with HuggingFace, Occiglot, EleutherAI, Nomic | **2.27T tokens**, uncopyrighted or freely licensed only, with per-document provenance; plus SYNTH, 79.6M fully open synthetic samples | `fully open` Open throughout; part of the AI Alliance Open Trusted Data Initiative | Models Baguettotron 321M and Monad 56M trained on **16× H100 on Jean Zay** | French public compute + private |
| **[BigScience / BLOOM](https://arxiv.org/abs/2211.05100)** — ~1,000 volunteer researchers coordinated by Hugging Face | BLOOM 176B, 2022 — 46 natural and 13 programming languages, with the 1.61 TB ROOTS corpus released | `open weights` BigScience RAIL v1.0 — behavioural-use restrictions, not OSI; code Apache-2.0 | **Jean Zay — 384× A100 for ~3.5 months, 1,082,990 compute-hours** | French public GENCI compute grant |
| **[Project Tapestry](https://thealliance.ai/projects/tapestry)** — AI Alliance — 200+ member organisations; scientific lead Yann LeCun | Open platform for **globally federated training of a frontier base model**. Phase 0 completed Sep 2026 with four sites in India, Australia and the USA; first from-scratch base model targeted end-2026 | `not open` Licence unspecified; roadmap gated on compute availability and funding | Federated across member sites — compute not published | Member contributions; IBM and Meta founded the Alliance |
| **[Current AI](https://www.currentai.org/)** — Public-interest partnership launched at the Paris AI Action Summit | >$400M pledged against a 5-year $2.5B target; France €100M. **By Oct 2026: no model and no large corpus** — a first grant cohort of $3.2M to four organisations | `not open` n/a | n/a | France, Germany, Finland, Switzerland, Slovenia, Chile, India, Kenya, Morocco, Nigeria + Google, Salesforce, Ford, MacArthur |
| **[OSAID 1.0](https://opensource.org/ai/open-source-ai-definition)** — Open Source Initiative | The definition itself: use, study, modify and share, **plus released weights, training and evaluation code, and data information** | `fully open` Assessed compliant: OLMo, Pythia, Amber/CrystalCoder, T5. Non-compliant: Llama 2/3/4, Phi-2, Mixtral, Grok | n/a | Non-profit |


## What this adds up to


### Licences tighten exactly where capability concentrates

Qwen, GLM, Kimi, MiniMax and StepFun all moved from Apache-2.0 or MIT to bespoke licences as their flagship models reached the frontier. Meta replaced Llama's 700M-MAU clause with a $20M-revenue threshold and left EU-domiciled entities unlicensed for all of Llama 4. The counter-examples — Tencent adopting Apache-2.0, Gemma 4 becoming the first Apache Gemma, Aleph Alpha's first permissive release — show the drift is a choice, not a law.


### Public funding produces open weights more reliably than private

Korea's three surviving sovereign-AI consortia each shipped Apache-2.0 weights at 250B–750B scale, even where the same companies keep their commercial lines non-commercial. Japan's LLM-jp publishes corpus and recipes. Switzerland's Apertus ships data-reconstruction scripts. Against that, publicly funded efforts that didn't open — GPT-NL, Soofi, AuroraGPT, GPT-SW3 today — are the exception, and each has a specific institutional reason rather than a policy one.


### Fully open is about a dozen groups worldwide

Weights, data and code together, under licences that permit derivative work: Ai2, EleutherAI, Hugging Face, Marin, Apertus, MBZUAI's K2 line, LLM-jp, Shanghai AI Lab, AI4Bharat, NorMistral-thinking, Danish Foundation Models, Pleias. Everyone else ships weights only. For a federation that wants reproducibility as a condition of access, that list is the partner set.


### Compute disclosure is close to non-existent

Fewer than a dozen groups publish GPU-hours. The honourable exceptions are specific: DeepSeek-V3 at 2.788M H800-hours, Ai2's Olmo 3 at 1.05M H100-hours for the 32B, Tilde at 1.5M MI250X-hours on LUMI, GPT-SW3 at 560,000 A100-hours with a carbon figure, AI Singapore at 2,688 H200-hours on the model card. NVIDIA discloses none for Nemotron; no 2026 Chinese frontier run discloses its hardware at all. A federation that required disclosure as a condition of allocation would, by itself, change the norm.


### Europe's machines are not the constraint — coordination is

LUMI, LEONARDO, MareNostrum 5, Alps and now JUPITER have all hosted real pretraining runs, and EuroHPC already awards allocations at the million-GPU-hour scale. Yet Greece trained its national models on AWS, Germany's Teuken successor runs on a telecom cloud, and Denmark's open model used eight GPUs while its own 1,528-H100 machine trained nothing public. OpenEuroLLM holds over 10M GPU-hours and has not yet shipped a flagship.


### The federated-training precedent already exists

BLOOM trained 176B on a single national machine with a thousand collaborators and released the corpus. Project Tapestry, with Yann LeCun as scientific lead, completed Phase 0 of globally federated training in September 2026 across four sites on three continents. The EUROPA consortium won the Commission's Frontier AI Grand Challenge on a promise of a 400B-plus open model trained entirely on European public supercomputers, due 2027. The idea is not untested; what is untested is doing it across Japan, Europe and the United States at once.

Compiled 19 October 2026 by Rio Yokota (Institute of Science Tokyo / RIKEN R-CCS) as background for the WeScale federated-inference proposal. Every entry was checked against a primary source — a model card, technical report or programme page — and the link in each row goes to it.

Claims that are widely repeated but could not be traced to a primary source are marked unverified rather than reproduced. Parameter counts for mixture-of-experts models are given as total / active. “Open weights” means downloadable weights under terms permitting derivative work; “fully open” additionally requires the training data and code.


## Contributing

Corrections and additions are welcome. Every entry should cite a primary source: a model card, a paper, or the programme's own page. Please do not add an entry whose weights are not actually downloadable.


## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
