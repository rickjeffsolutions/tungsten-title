# TungstenTitle
> The mineral rights title stack for the rare earth boom that nobody else was willing to build

TungstenTitle traces ownership chains for tungsten, lithium, and rare earth mineral rights across jurisdictions where the records are paper, scattered, or actively contested in three different courts simultaneously. It ingests historical deed scans, resolves overlapping claims with a conflict graph, and outputs title opinions a lawyer can actually sign off on without losing their license. The critical minerals boom is happening right now and the entire legal infrastructure holding it together is fax machines and prayer.

## Features
- Conflict graph engine that maps overlapping mineral rights claims across jurisdictions and surfaces disputes before they become litigation
- OCR pipeline processes over 40,000 historical deed formats including hand-typed, carbon copy, and mid-century surveyor notation
- Native integration with BLM LR2000 and state-level land registry APIs where they exist and graceful degradation where they don't
- Title chain reconstruction that walks backwards through conveyance history to first patent or crown grant, whichever applies
- Outputs structured title opinions with source citations attached — not summaries, actual defensible opinions

## Supported Integrations
LR2000 BLM Portal, TerraBase API, Salesforce Legal Cloud, DocuSign CLM, ESRI ArcGIS Online, VaultChain Registry, StateLink County Recorder API, LexisNexis Title, MineralSoft, GrantorAI Document Index, CoreLogic Property Data, TitleVault Pro

## Architecture
TungstenTitle is built as a set of loosely coupled microservices — document ingestion, claim resolution, graph traversal, and opinion rendering all run independently and communicate over a message queue so a single stuck OCR job doesn't freeze the whole pipeline. The conflict graph lives in MongoDB because the claim relationship structure is genuinely document-shaped and I'm not apologizing for it. Redis handles the full historical deed index because fast key-value lookup against 180 years of conveyance records is exactly what it's there for. The opinion renderer is a standalone service that takes a resolved chain and a jurisdiction ruleset and produces output — the lawyer touches that layer, nothing else.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.