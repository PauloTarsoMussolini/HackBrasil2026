# ParSoM Smart Fields — Scrum with AI in Azure DevOps

[Português](README.md) · **English**

**AI-driven development, under management and control.** An Azure DevOps
extension that turns the Epic and the Feature into smart forms and, with
one click, prepares the repository so that an AI coding agent (Claude
Code, OpenAI Codex, Devin or another) works **inside the Scrum process the
team already uses**: reading structured decisions, recording every step on
the board and stopping when it needs a person.

> **More details at https://parsomproject.com.br** (Portuguese, English and
> Spanish): the role of each person on the team, the pages the team fills
> in, the help on every field, the AI files, the board and the control and
> audit guarantees, with the product's real screens.
>
> - **Installation manual, step by step:** https://parsomproject.com.br/manual/
> - **Manual as PDF (Portuguese):** https://parsomproject.com.br/manual/Manual-ParSoM-Smart-Fields.pdf
> - **Epic simulator (44 s video):** https://parsomproject.com.br/#simulador

> **Important: the extension is private.** It does not show up for every
> organization in the Microsoft store. Before installing, ParSoM must
> **share the extension with your organization** and add it to the license
> list. Ask by e-mail at **contato@parsomsolucoes.com.br**, giving the
> organization's name (what appears in `dev.azure.com/<name>`). Without the
> share the extension cannot be installed, and without the license the
> catalog, the AI files and the AI's rules are not delivered. See
> [3.2](#32-first-of-all-ask-for-the-share).

![An Epic with the ParSoM pages](images/marketplace/epic-form.jpg)

---

## Contents

1. [The problem](#1-the-problem)
2. [The solution](#2-the-solution)
3. [Installing and using, step by step](#3-installing-and-using-step-by-step)
   - [3.1 The whole process, in one picture](#31-the-whole-process-in-one-picture)
   - [3.2 First of all: ask for the share](#32-first-of-all-ask-for-the-share)
   - [3.3 Installing in the organization (administrator, once)](#33-installing-in-the-organization-administrator-once)
   - [3.4 Using the extension day to day (team)](#34-using-the-extension-day-to-day-team)
   - [3.5 Preparing the computer for the AI (each developer, once)](#35-preparing-the-computer-for-the-ai-each-developer-once)
   - [3.6 Working with the AI](#36-working-with-the-ai)
   - [3.7 Common problems](#37-common-problems)
4. [Examples](#4-examples)
5. [Running the project](#5-running-the-project)
6. [Repository structure](#6-repository-structure)
7. [Technologies](#7-technologies)
8. [Security and privacy](#8-security-and-privacy)
9. [Known limitations](#9-known-limitations)
10. [License and credits](#10-license-and-credits)

> **A note on language.** The product's customers are Brazilian teams, so
> the field catalog, the rules served to the AI and the AI files are in
> Portuguese. The extension's screens are in English. In the examples
> below, Portuguese values are kept exactly as they appear in the product,
> with an English translation alongside.

---

## 1. The problem

AI coding agents already write code well. What fails is **what comes
before and around the code**:

- **The AI receives interpretations, not decisions.** A typical Epic
  arrives like this:

  > "Customer registration web system, maybe with AI for search. Use the
  > usual stack. Standard security. PRs to the development branch."

  Which stack? Which branch? What "standard security"? Each AI session
  fills those gaps one way, and each developer corrects them another way.

- **The AI works outside the process.** It writes code in a private
  conversation; the manager doesn't know what was done, by which model, at
  what cost, or who approved it. The Scrum board stops telling the truth.

- **There is no control and no audit trail.** Items are "done" without
  tests, without code review, without defects recorded. Time and tokens
  per phase can't be measured, so the process can't be improved.

- **Azure DevOps doesn't help people fill things in well.** There is no
  multi-select field, no lists that depend on other lists, no rules like
  "if the solution is API-only, the screen fields don't apply". Whoever
  fills in the form has to memorize what each field means.

## 2. The solution

ParSoM Smart Fields tackles the problem in three layers, all inside the
Azure DevOps the company already has.

### 2.1 Smart fields on the Epic and the Feature

- **Ready-made catalog**: 84 fields on the Epic (on 4 pages: vision and
  governance; application, integration and AI; data, platform and FinOps;
  security, quality and operations) and 40 on the Feature (scope and
  experience; build and delivery), tied together by **249 rules**.
- **Cascading lists**: a field offers only the values that match another
  (picked "Web SPA"? the framework field offers React, Angular, Vue,
  Svelte).
- **Multi-select**: checkboxes drawn by the extension, which Azure DevOps
  doesn't have.
- **Applicability rules**: make fields required, hide whole groups or
  recommend values, depending on the answers.
- **Help on every field**: the "?" explains what the field means and,
  generated from the rules themselves, what each answer causes in the rest
  of the form.
- **One-step installation**: the configuration screen downloads the catalog
  from the ParSoM server (**Load ParSoM catalog**; the customer needs no
  file), shows exactly what it will create, and creates fields, pages,
  groups and rules in the organization's inherited process.

### 2.2 One click: the repository learns how the team works

On the Epic, **"…" → Create AI files in the repository** writes to the
project's repository a set of files that guide the AI through the process.
There are four sets: **Anthropic Claude**, **OpenAI Codex**, **Devin** and
**Outras IAs** (Other AIs, generic).

- A **preview** lists every file before writing.
- **No existing file is ever replaced.**
- Empty repository: the files become the first commit. With content: a new
  branch and a pull request, linked to the Epic.

![Choosing the AI file set](images/marketplace/ai-files.jpg)

### 2.3 The ParSoM rules server

The detailed rules for each stage (interview, slicing, test-first
implementation, code review, defects, closing) **don't live in the
customer's repository**. They are served to the AI, one document at a
time, by an **MCP** (Model Context Protocol) server, only to confirmed
people from licensed organizations. The repository gets a thin set: the
AI's entry file, the project configuration, the hooks and the scripts that
measure, lock and record.

### 2.4 The result: the board tells what the AI is doing

| State | Who acts | What happens |
|---|---|---|
| **Approved** | Architecture and Product Owner | Release the Epic, the Feature and each item. The AI never approves its own items. |
| **Committed** | Developers + AI (`implement`) | The AI implements test-first, on its own branch. |
| **Paused** | Developers | The AI stopped waiting for an answer; it resumes by itself when the answer arrives. |
| **Blocked** | Developers | The item depends on another that isn't finished yet. |
| **Done** | QA | Tests passing, code review in its own task, defects as linked Bugs. |
| **Closed** | Architecture and Product Owner | Closing is always a person's decision. |

Every stage writes on the item itself **what was done, when, with which
model, at what effort and how many tokens**. At the end, the Feature adds
up time and tokens for each phase.

### 2.5 See it working: the Epic simulator

You can **simulate** filling in an Epic without installing anything. The
simulator shows part of the form with the catalog's real rules and, on
every choice, says which rule acted and why: the Frontend switching off
when the solution is API only, combinations that block the save, fields
that become required when RAG is ticked.

[![The Epic simulator: the panel on the right explains each rule that acted](images/simulador-capa.jpg)](https://parsomproject.com.br/#simulador)

- **Video, for anyone:** in the "See the rules at work" section of the
  site, https://parsomproject.com.br/#simulador (or the file itself, https://parsomproject.com.br/img/simulador.mp4). The screens are in
  Portuguese, like the catalog.
- **Interactive simulator:** https://claude.ai/artifact/27WJ1B2r2BmiDmyuJTcVxn. A sample with 11 fields and 18 of the
  catalog's 215 rules, with restricted access: ParSoM opens it for
  evaluation. Ask at **contato@parsomsolucoes.com.br**.

## 3. Installing and using, step by step

This section is the walkthrough for whoever will use the product. The
manual, with a picture of every screen, is at
**https://parsomproject.com.br/manual/** (Portuguese, English and Spanish);
references such as *(manual, step 3)* point to the matching part of it.

### 3.1 The whole process, in one picture

![The whole process: from asking for the share to working with the AI](images/processo-parsom.en.png)

There are four roles, one per column:

| Who | What they do | When |
|---|---|---|
| **ParSoM** | Shares the extension, enables the license and runs the server that delivers the catalog, the AI files and each stage's rules | Once per organization; the server answers all the time |
| **Organization administrator** | Installs the extension, prepares the process and loads the catalogs | Once per organization |
| **Team** (Product Owner, Architecture, key users) | Fills in the Epic and the Feature, approves what the AI will do, answers questions and closes | For each Epic and Feature |
| **Developer + AI** | The developer prepares the computer and opens the session; the AI prepares, slices and implements, recording everything on the board | For each Feature |

Decisions always belong to a person: the AI **never approves or closes**
its own items. It only starts a stage when you tell it to.

### 3.2 First of all: ask for the share

The **ParSoM Smart Fields** extension is published in the Microsoft store
as **private**: only organizations ParSoM has shared it with can see and
install it. On top of that, on every use it checks with the ParSoM server
that the organization holds a license.

1. Find your organization's name: it is what appears in the address
   `https://dev.azure.com/<name>` (or `https://<name>.visualstudio.com`).
2. Send that name to **contato@parsomsolucoes.com.br**, asking for the
   extension to be shared.
3. ParSoM **shares the extension** with the organization, **adds it to the
   license list** and lets you know by e-mail.
4. Only then go on to the installation (3.3).

| Without the share | Without the license |
|---|---|
| The extension does not appear under *Organization settings → Extensions → Shared*, and the store page does not let you install it. | The extension installs, but **Load ParSoM catalog**, **Create AI files in the repository** and the AI's rules are refused. |

### 3.3 Installing in the organization (administrator, once)

Whoever does these steps must be an **organization administrator** in
Azure DevOps (cloud; the on-premises server is not supported).

1. **Install the extension** *(manual, step 2)*. After ParSoM's notice,
   go to *Organization settings → Extensions → Shared tab* (or the store
   page,
   `marketplace.visualstudio.com/items?itemName=ParsomProject.azure-devops-fields`),
   click **Get it free**, choose your organization and confirm. The *High
   privilege* warning is expected: the extension needs to write the AI
   files to the repository.
2. **Create the process** *(manual, step 1)*. In *Organization settings →
   Process*, on the three dots next to **Scrum**, choose *Create inherited
   process* and name it **Scrum ParSoM**.
3. **Add the flow states** *(manual, 3.1)*. In *Organization settings →
   ParSoM Smart Fields* (at the end of the menu), choose the *Scrum ParSoM*
   process, *Import / Export* tab, and click **Add ParSoM states**. These
   are six states Scrum doesn't have: Epic **Approved** and **Closed**,
   Feature **Approved** and **Closed**, Product Backlog Item **Paused** and
   **Blocked**. The next steps wait for them.
4. **Load the Epic catalog** *(manual, 3.2)*. Same screen, type **Epic**:
   **Load ParSoM catalog** (the catalog comes from the ParSoM server; no
   file needed), check the preview, click **Create fields and load rules**,
   wait about two minutes and click **Save configuration**. Without that
   last click the rules are not stored.
5. **Load the Feature catalog** *(manual, 3.3)*. Switch the type to
   **Feature** and repeat: *Load ParSoM catalog → Create fields and load
   rules → Save configuration*.
6. **Create the project** *(manual, step 4)*. *New project*, under
   *Advanced* choose **Git** and the **Scrum ParSoM** process.

### 3.4 Using the extension day to day (team)

1. **Fill in the Epic**. In *Boards → Work items → New Work Item → Epic*,
   save it with a title: the four ParSoM pages appear. Every field has a
   **?** explaining what to fill in and what each answer causes. Lists
   adjust to one another, and empty required fields turn red and block the
   save. When the Epic is ready, change its state to **Approved**.
2. **Create the AI files** *(manual, step 5)*, once per repository. On the
   saved Epic, **"…" → Create AI files in the repository**, choose the set
   for the tool the team uses and check the preview before clicking
   *Create*:

   | Set | For whoever uses |
   |---|---|
   | **Anthropic Claude** | Claude Code (`CLAUDE.md`, skills, hooks and scripts) |
   | **OpenAI Codex** | Codex (`AGENTS.md`, skills in `.agents/`, hooks and scripts) |
   | **Devin** | Devin for the command line (`AGENTS.md`, `.devin/`, scripts) |
   | **Outras IAs** (Other AIs) | Any tool that speaks MCP, or a person (`ORIENTACAO.md`) |

   No existing file is replaced. Empty repository: the files become the
   first commit. With content: they go on a `parsom/ia-<Epic number>`
   branch with a pull request linked to the Epic, which someone on the
   team approves.
3. **Fill in the Feature**. Create the Feature as a **child of the Epic**,
   fill in its two pages and, when it is ready for the AI, change it to
   **Approved**. That is what releases the Feature to the AI.
4. **Follow it on the board**. From then on, the team approves the items
   the AI creates, answers when an item goes to **Paused** and closes the
   Feature and the Epic (**Closed**) when everything is **Done** (see 3.6).

### 3.5 Preparing the computer for the AI (each developer, once)

Each person who will work with the AI does this on their own computer. No
administrator rights needed. The AI signs in to Azure DevOps **on the
person's behalf** and can never do more than they can.

1. **Install the programs** *(manual, 6.3 and 7.1)*: Git, Python (the
   `python` command must work in the terminal), Node.js, the Azure command
   line and the chosen AI tool, already signed in (Claude Code, Codex or
   Devin).

   ```powershell
   winget install -e --id Microsoft.AzureCLI
   az extension add --name azure-devops
   ```

2. **Create the personal access token** *(manual, 6.2)*. In Azure DevOps,
   *User settings → Personal access tokens → New Token*: choose **only your
   organization**, 90 days of validity and, under *Custom defined*, tick
   only:

   | Scope | What for |
   |---|---|
   | Work Items → **Read, write, & manage** | Read Epic and Feature, create and move items, comment |
   | Code → **Read & write** | Read the code and push the work branches |
   | Project and Team → **Read** | Find the project |

   Copy the token right away (it is shown only once) and keep it in a
   password vault. Never paste it into the AI chat or into a repository
   file.

3. **Give the token to the Azure command line** *(manual, 6.4)*:

   ```powershell
   az devops login --organization https://<your-organization>.visualstudio.com
   # paste the token when asked; to check:
   az devops project list --organization https://<your-organization>.visualstudio.com --output table
   ```

4. **Give the token to the AI's tools and to the rules server**
   *(manual, 6.5)*, through the `PERSONAL_ACCESS_TOKEN` variable. For the
   open window only (safer):

   ```powershell
   $env:PERSONAL_ACCESS_TOKEN = Read-Host "Paste the token" -MaskInput
   ```

   Or permanently, in your Windows account's environment variables.

5. **Download the repository** *(manual, 7.3)*:

   ```powershell
   git clone https://dev.azure.com/<organization>/<project>/_git/<repository>
   cd <repository>
   ```

### 3.6 Working with the AI

**Open the session**, always from inside the repository folder *(manual,
7.4)*:

| Tool | Command | To implement items (stronger model) |
|---|---|---|
| Claude Code | `.\scripts\iniciar-sessao.ps1` | `.\scripts\iniciar-sessao.ps1 -Modelo opus` |
| OpenAI Codex | `.\scripts\iniciar-sessao.ps1` | `.\scripts\iniciar-sessao.ps1 -Modelo sol -Esforco high` |
| Devin | `.\scripts\iniciar-sessao.ps1` | `.\scripts\iniciar-sessao.ps1 -Modelo swe-2-high` |
| Other AIs | connect the tool to the MCP server described in `ORIENTACAO.md` | — |

(`iniciar-sessao` = "start session"; `-Modelo` = model, `-Esforco` =
effort.) `-Continuar` resumes the last conversation. In Git Bash, use
`scripts/iniciar-sessao.sh`. If Windows blocks scripts:
`powershell -ExecutionPolicy Bypass -File .\scripts\iniciar-sessao.ps1`.

**What happens when it opens** *(manual, 7.5)*: the AI shows a summary of
the machine, the Azure DevOps connection, the repository, the rules server
and the work on the board. If something is missing, the line shows
**FALHA** (failure) or **ATENÇÃO** (warning), with the command that fixes
it. Then the AI asks which Epic (among the *Approved* ones) and which
Feature to use, and ends with "Aguardo seu próximo passo" ("awaiting your
next step"): it starts nothing on its own.

**The work cycle, one Feature at a time** *(manual, 7.6)*. The *O que fazer
agora* ("what to do now") board in the summary always gives the next
command:

| Stage | Claude Code / Devin | OpenAI Codex | What the AI does | What the person does |
|---|---|---|---|---|
| Prepare the project | `/project-bootstrap <Feature>` | `$project-bootstrap <Feature>` | Generates the context documents from the Epic and the Feature | Checks them |
| Interview (if the Feature asks for it) | shown in the summary | shown in the summary | Asks about what is still open | Answers |
| Slice | `/to-tickets <Feature>` | `$mattpocock-skills:to-tickets <Feature>` | Splits the Feature into backlog items on the board | Approves each item (**New → Approved**) |
| Implement | `/implement <item>` | `$mattpocock-skills:implement <item>` | Tests first, own branch, code review, linked Bugs; item to **Done** | Reviews and approves the pull request |
| Close | — | — | Records that the Feature awaits closing | Closes the Feature and the Epic (**Closed**) |

When the AI needs a decision, the item goes to **Paused** and it asks; with
the answer it goes back to *Committed*. Every stage leaves a comment on the
item with what was done, when, with which model, effort and tokens
(example in [4.4](#44-what-gets-recorded-on-the-item)).

### 3.7 Common problems

| What you see | What to do |
|---|---|
| The extension doesn't appear under *Extensions → Shared* | It hasn't been shared yet, or was shared with another organization name. Write to contato@parsomsolucoes.com.br. |
| *Load ParSoM catalog* disabled | The states are missing: click **Add ParSoM states** (3.3, step 3). |
| A field shows *No options* | The catalog wasn't saved for the project's process: redo *Load ParSoM catalog → Load rules → Save configuration* on the right process and reload the page (F5). |
| *Create AI files* refuses and lists states | The project's process lacks the ParSoM states: **Add ParSoM states**. |
| In the summary: rules **NAO RECEBIDAS** (not received) | Check the `PERSONAL_ACCESS_TOKEN` variable and that the organization is licensed. Without the rules the AI stops and says so. |
| *Failed to authenticate* or "PAT expirado ou inválido" (token expired or invalid) | Create another token, run `az devops login` again and update the variable. |
| The AI doesn't offer the Epic or the Feature | They must be in **Approved** (the Feature as a child of the Epic). |

## 4. Examples

### 4.1 The same Epic, written two ways

| Free text | With ParSoM Smart Fields |
|---|---|
| "Customer registration web system, maybe with AI for search. Use the usual stack. Standard security. PRs to the development branch." | **Tipo de Solução** (Solution Type): 01.01.04 - Aplicação Web (Web Application) · **Plataforma de Frontend** (Frontend Platform): 04.01.09 - Web SPA · **Framework**: 04.02.17 - React · **Branch Alvo dos Pull Requests** (Pull Request Target Branch): `develop` · **Uso de IA** (AI Usage): RAG (which makes the knowledge-base fields required) · … |

The AI reads answers, not interpretations.

### 4.2 A catalog rule

Applicability rule (file
`Catalogos/Epic_2.17.0/03-parsom-applicability-rules.json`): an API-only
solution has no screens, so the Frontend group disappears and the backend
fields become required.

```json
{
  "ruleId": "APP-001",
  "name": "API ou Backend sem Frontend",
  "mode": "hard",
  "when": { "all": [
    { "field": "Custom.SolutionType", "operator": "equals",
      "value": "01.01.01 - API / Backend" }
  ]},
  "actions": [
    { "type": "disableGroup", "group": "G04" },
    { "type": "clearGroup",   "group": "G04" },
    { "type": "requireField", "field": "Custom.BackendPlatform" },
    { "type": "requireField", "field": "Custom.ApiStyle" }
  ],
  "reason": "Uma solução definida como API/Backend não necessita dos campos de Frontend."
}
```

(`name`: "API or Backend without Frontend"; `reason`: "A solution defined
as API/Backend doesn't need the Frontend fields.")

Cascading rule (`02-parsom-cascading-rules.json`): the chosen platform
limits the frameworks offered.

```json
{
  "ruleId": "CAS-001",
  "parentField": "Custom.FrontendPlatform",
  "childField": "Custom.FrontendFramework",
  "mappings": {
    "04.01.09 - Web SPA": ["04.02.17 - React", "04.02.03 - Angular", "04.02.23 - Vue", "04.02.20 - Svelte"],
    "04.01.08 - Web .NET": ["04.02.08 - Blazor WebAssembly", "04.02.16 - Razor Pages", "04.02.05 - ASP.NET Core MVC"]
  }
}
```

### 4.3 A work session with the AI

After the button has written the files and the person has cloned the
repository:

```powershell
# Claude Code: opens the session with the right model and effort for the stage
.\scripts\iniciar-sessao.ps1 -Modelo sonnet -Esforco high

# OpenAI Codex
.\scripts\iniciar-sessao.ps1 -Modelo sol -Esforco high
```

(`iniciar-sessao` = "start session"; `-Modelo` = model, `-Esforco` =
effort.)

On opening, a hook runs `scripts/session-start.py` and shows the briefing:
connection to Azure DevOps, target branch, Feature and PBIs, whether the
rules server answered, and a "best model per flow stage" board. From then
on, the analyst calls the stages:

| Stage | Claude Code | OpenAI Codex |
|---|---|---|
| Prepare the project | `/project-bootstrap 655` | `$project-bootstrap 655` |
| Up-front interview | `/grill-with-docs 655` | `$mattpocock-skills:grill-with-docs 655` |
| Slice the Feature into PBIs | `/to-tickets 655` | `$mattpocock-skills:to-tickets 655` |
| Implement a PBI | `/implement 660` | `$mattpocock-skills:implement 660` |

### 4.4 What gets recorded on the item

Each stage writes a standard comment in the work item's discussion. For
example, when an implementation starts (the labels are in Portuguese in
the product; translations on the right):

```
[ IA ] <DD/MM/YYYY> - <HH:MM>
Start Implement
Modelo: <name> (<model id>)          model, e.g. GPT-6.2 Sol (gpt-6.2-sol)
Effort: <value>/100
Ponytail: full
Modelo divergente: ...               model mismatch; only when the session
                                     differs from the recommended one
Sessao: <session-id>                 session
```

And at the end of the Feature, the summary of time and tokens per phase
(slicing, implementation, pauses, code review) goes on the Feature itself.

## 5. Running the project

The project has three parts that run separately: **the extension**
(TypeScript, runs inside Azure DevOps), **the rules server** (ASP.NET Core
+ SQL Server) and **the AI set scripts** (Python, run on the developer's
machine).

### 5.1 Prerequisites

| For | You need |
|---|---|
| Extension | Node.js 18 or newer (tested on 24) and npm |
| Rules server | .NET 10 SDK and SQL Server (tested on 2025) |
| Set scripts | Python 3.11 or newer, Git, Azure CLI (`az`) with the `azure-devops` extension |
| Real use | An Azure DevOps Services (cloud) organization with an inherited Scrum process |

### 5.2 The extension: tests, build and package

```bash
npm ci                 # install dependencies
npm test               # run the tests (Vitest)
npm run lint           # ESLint
npm run build:release  # build with webpack into dist/
npx --yes tfx-cli extension create --manifest-globs Azure-DevOps-Fields.json
                       # produces ParSoMProject.azure-devops-fields-<version>.vsix
```

For development with automatic reload:

```bash
npm run start          # dev server at https://localhost:44300
npm run build-dev      # development build
```

> Every published package needs a new version number in
> `Azure-DevOps-Fields.json` and `package.json`: Azure DevOps caches the
> files of a version that was already published.

### 5.3 Installing in an organization

The installation and usage walkthrough is in section
[3. Installing and using, step by step](#3-installing-and-using-step-by-step),
starting with asking for the extension to be shared (3.2). To publish your
own copy, change the `publisher` in `Azure-DevOps-Fields.json` and upload
the `.vsix` at https://marketplace.visualstudio.com/manage as a private
extension. On the server the catalogs live in
`App_Data/parsom-ia-templates/catalogo-epic/` and `catalogo-feature/`, one
file per folder, copied from `Catalogos/Epic_2.17.0/catalogo-epic.json` and
`Catalogos/Feature_1.2.0/catalogo-feature.json`. The process picture (3.1)
is generated by `python tools/processo-diagrama.py --png`.

The full walkthrough, with every screen, is in the manual at
**https://parsomproject.com.br/manual/** (Portuguese, English and
Spanish). As a PDF:
[`Manual-ParSoM-Smart-Fields.pdf`](https://parsomproject.com.br/manual/Manual-ParSoM-Smart-Fields.pdf)
(Portuguese). After changing the manual, `npm run manual:pdf` prints the
PDF again (Edge or Chrome, online for the fonts) into both places.

### 5.4 The rules server, locally

```bash
# 1. Database
sqlcmd -S "localhost\MSSQLSERVER2025" -E -C -Q "IF DB_ID('ParsomRegras') IS NULL CREATE DATABASE ParsomRegras"
sqlcmd -S "localhost\MSSQLSERVER2025" -E -C -d ParsomRegras -i servidor-mcp/sql/01-esquema.sql
sqlcmd -S "localhost\MSSQLSERVER2025" -E -C -d ParsomRegras -x -f 65001 -i servidor-mcp/sql/02-carga-claude-code.sql

# 2. Service, with the license check turned off (Development environment only)
cd servidor-mcp/ParsomMcp
ASPNETCORE_ENVIRONMENT=Development Parsom__DesligarConferencia=true \
ASPNETCORE_URLS=http://localhost:5181 dotnet run --no-launch-profile
```

To check:

```bash
curl http://localhost:5181/situacao          # status: {"ok":true,"conjunto":"claude-code","versao":"..."}
curl http://localhost:5181/regras-iniciais   # the "inicio" (start) document as text
```

The MCP endpoint is `http://localhost:5181/mcp`, with the tools
`parsom_indice` (index) and `parsom_documento(nome)` (document by name).
Details, hosting installation and how to change a rule (in Portuguese):
`servidor-mcp/README.md`.

### 5.5 The set scripts, without Azure DevOps

Some scripts have a self-test and run offline:

```bash
cd servidor-mcp/conjunto/codex
python scripts/exige-quadro-etapas.py --autoteste   # prints "ok"
python scripts/atividade.py --autoteste
python scripts/session-start.py --etapas --sem-azure # model-per-stage board
```

## 6. Repository structure

| Folder | Contents |
|---|---|
| `src/observer/` | Watches the work item form: cascades, applicability rules, save messages |
| `src/multiselect/` | The multi-select control |
| `src/fieldhelp/` | The help window behind each field's "?" |
| `src/confighub/` | The configuration screen: catalog import, rule editor, history, export |
| `src/iarepo/` | "Create AI files in the repository" and "Copy AI guidance data" |
| `src/common/` | The pure logic (rules, cascades, applicability, license) and the tests |
| `Catalogos/` | The Epic (2.17.0) and Feature (1.2.0) catalogs: `catalogo-epic.json` and `catalogo-feature.json`, the files copied to the server |
| `servidor-mcp/ParsomMcp/` | The rules server (ASP.NET Core, MCP) |
| `servidor-mcp/conteudo/<set>/` | The source of the served rules, one `.md` per document |
| `servidor-mcp/conjunto/<set>/` | The thin set the button writes to the repository |
| `servidor-mcp/sql/` | Database schema and the loads generated from the rules |
| `licensing/` | ParSoM website pages: license list and delivery of the AI sets and the catalogs |
| `marketplace/` | Marketplace texts: description, privacy, license |
| `Manual/`, `site/` | The PDF manual and the website with the manual in three languages |
| `Azure-DevOps-Fields.json` | The extension manifest |

## 7. Technologies

- **Extension**: TypeScript, React 16, `azure-devops-extension-sdk`,
  `azure-devops-ui`, webpack, Vitest.
- **Rules server**: .NET 10, ASP.NET Core,
  `ModelContextProtocol.AspNetCore`, SQL Server 2025.
- **AI sets**: Python (session start and end hooks, token measurement,
  state locks), PowerShell and Bash to open the session.
- **Supported AIs**: Claude Code (Anthropic), OpenAI Codex, Devin and any
  tool that speaks MCP.
- **Flow skills**: [mattpocock/skills](https://github.com/mattpocock/skills)
  (MIT), installed as a plugin in each tool.

## 8. Security and privacy

- **The AI can only do what the person using it can do**: it signs in
  with that person's own personal access token, with access to the board,
  the code and project read access.
- **Data stays in the customer's organization**: rules, configuration and
  history stay in the customer's Azure DevOps. Item content, code and
  identities never go to ParSoM.
- **Rules server**: on every call it checks that the organization is
  licensed and that the token belongs to a person in that organization;
  the token is never stored (only a SHA-256 fingerprint in memory, for 10
  minutes). Every read is logged with the person's Azure DevOps id.
- **Locks**: hooks refuse the command when the AI tries to move a PBI to
  Done without the code review task completed, without the implementation
  summary or with an open defect; they refuse a fix without a recorded
  Bug and a comment with the wrong time; and they require the end-of-stage
  board.

Details: `marketplace/privacy.md`.

## 9. Known limitations

- **Azure DevOps Services** (cloud) only; the on-premises server doesn't
  have the required API.
- The extension's screens are in English; the catalog and the AI files are
  in Portuguese.
- Rules compare fields of the same item: the Feature's rules don't read
  the parent Epic.
- Long-text fields are edited as plain text.
- The AI sets expect an inherited Scrum process with the extra states
  described in 3.3.

## 10. License and credits

The extension's code started as a fork of Microsoft's
[Cascading Picklists](https://github.com/microsoft/azure-devops-extension-cascading-picklist)
extension (MIT license); see `LICENSE`. The catalogs, the
rules-server rules and the AI sets belong to ParSoM; the extension's terms
of use are in `marketplace/license.md`.

**More details**: https://parsomproject.com.br ·
**Contact**: contato@parsomsolucoes.com.br
