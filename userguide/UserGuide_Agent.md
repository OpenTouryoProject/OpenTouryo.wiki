# Open Touryo UserGuide (Agent Edition)
This is a English page.  
Click [here](./UserGuide_Agent.ja) for Japanese version of this file.

## Introduction
### Target audience
- Managers, SEs and developers considering the use of coding agents for application development with Open Touryo
- SEs and developers who develop applications with Open Touryo using coding agents

### Overview
This document summarizes the fact that a coding agent can implement Open Touryo applications by using the agent skills for Open Touryo.

### Trademarks
Company names and product names in this document are trademarks or registered trademarks of their respective companies.

## Overview
- **Agent skills**  
  [OpenTouryoCodingAgentAssets](https://github.com/OpenTouryoProject/OpenTouryoCodingAgentAssets)
- **Template**  
  [VerifyCodingAgentSkillsForOtTemplate](https://github.com/NetDevInfraWGinOSSConsortium/VerifyCodingAgentSkillsForOtTemplate)  
  A template in which the above agent skills are already installed.
- **Generated code example (implementable)**  
  [VerifyCaSkillsForOT](https://github.com/OpenTouryoProject/VerifyCaSkillsForOT)  
  Code generated using the above template, showing that implementation is possible.

## Flow
The agent skills ([OpenTouryoCodingAgentAssets](https://github.com/OpenTouryoProject/OpenTouryoCodingAgentAssets)) are already installed in the template ([VerifyCodingAgentSkillsForOtTemplate](https://github.com/NetDevInfraWGinOSSConsortium/VerifyCodingAgentSkillsForOtTemplate)).  
Running a coding agent with this template can generate code like [VerifyCaSkillsForOT](https://github.com/OpenTouryoProject/VerifyCaSkillsForOT).

### Prerequisites
The prerequisites described in the README of the template are as follows (rewrite them for your environment when using it).
- The coding agent and its model
- .NET: net48 and netxx.x are assumed
- The branch of [Open Touryo](https://github.com/OpenTouryoProject/OpenTouryo) (default: develop)
- Install the latest skills from [OpenTouryoCodingAgentAssets](https://github.com/OpenTouryoProject/OpenTouryoCodingAgentAssets)
- Run the DB (local services) with [LocalServicesOnDocker](https://github.com/NetDevInfraWGinOSSConsortium/LocalServicesOnDocker)

### Prompts
Since the agent refers to the plans and specs under docs, the following very short prompts are enough.  
Each prompt executes the corresponding part of `docs\prompt\検証プロンプト.md` (the verification prompt file).

| Category | Content | Target samples |
|---|---|---|
| Setup > Basic (Core) | Set up the samples | MVC_Sample, MVC_Sample_Core, WebForms_Sample, 2CSClientWin_sample, WSClientWin_sample |
| Setup > Basic (Transform) | Convert WebForms_Sample to 2-tier, minimize it, customize Base 2 (remove OLE and ODBC) | WebForms_Sample, etc. |
| Application > Master | Batch update of master tables | The above 5 samples |
| Application > Transaction 1 | Batch update of transaction tables | The above 5 samples |
| Application > Transaction 2 | Detail view and update from a conditional search list of transaction tables | The above 5 samples |
| Application > Transaction 3 | Add detail lines and updates to the detail screen of Transaction 2 | The above 5 samples |

- Master and Transaction 1 to 3 each execute steps 1-5.
- In Transaction 2, use the order management prefix `Ord` for ProgramID (e.g. OrdListSearch, OrdBusiness).
- Transaction 3 adds detail lines to Transaction 2 and uses the same ProgramID (e.g. OrdDetailedView).
- Optional additions (Addition 1: WinForms / WPF client samples, Addition 2: batch / CLI samples) can be set up in the same way.
