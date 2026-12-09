<a name="start-building"></a>

<p align="center">
<img src="img/banner-frontier-tour-27.png" alt="Microsoft Frontier Tour 2027" width="100%"/>
</p>

# [Microsoft Frontier Tour 2027](https://aitour.microsoft.com)

### Session description

Almost every enterprise has a legacy portfolio that everyone knows needs work and nobody has time to touch. In this session you'll watch GitHub Copilot modernization assess a 22-application Java and .NET Framework portfolio in parallel, follow your organization's own rules and custom skills, and then upgrade a real application, with a person reviewing every step. This repo has the session's demo videos and a hands-on path so you can run the same upgrade yourself.

### 🎬 Session videos

All demos in this session are pre-recorded. The [session recording](https://aka.ms/ft27/brk280/youtube) contains the videos in order:

| # | Video | What you'll see |
|---|---|---|
| 0 | **Current situation** | The Caldova legacy portfolio: 22 apps (11 Java, 11 .NET Framework). A Java 8 / Struts 1.x payment gateway and a .NET Framework 4.8 Web Forms app, including the problems hiding in each one. |
| 1 | **Assess at scale** | One JSON file lists the whole portfolio. The Modernize CLI sends the assessment to cloud agents in parallel, and every repo gets a pull request with architecture docs, dependencies, and security findings. |
| 2 | **Govern and customize** | A central skills library (PII handling, managed identity), which sets how the organization wants the work done. |
| 3 | **Execute end-to-end** | The Payment Gateway is upgraded to Java 21 and Spring Boot 3 using the assessment. The agent commits one reviewable phase at a time, and the public routes stay the same. |


### 🚀 Getting started

#### In a guided session

If you're following along during a live session:

1. Watch the four demo videos as the presenter narrates them. Nothing needs to be installed during the session.
2. Bookmark this [repo](https://aka.ms/ft27/brk280) (or scan the QR code on the closing slide).
3. Optional: After understanding the session, open [`src/`](src/README.md) to run the upgrade on your own machine.

#### On your own

If you're learning at your own pace:

1. Watch the session videos in order, 0 → 3.
2. Clone this repository and install the Modernize CLI;
3. Follow [`src/`](src/README.md) to upgrade one Java app and one .NET app, one at a time.

> **Why only two apps?** The session portfolio has 22 applications. To keep the hands-on part short, this repo includes **one Java back end** (`CaldovaPaymentGateway`) and **one .NET back end** (`CaldovaDrugPricingService`). Both are in this repository; [local config guidance](src/README.md#the-json-configs) lets you target their folders separately. The workflow is the same one you see in the videos; only the scale is smaller.

### Repeat Demo 1 and Demo 2

These examples are inputs, not active configuration. They do not change the legacy apps or the recorded demos. Start with the [official CLI setup](https://learn.microsoft.com/en-us/azure/developer/github-copilot-app-modernization/modernization-agent/quickstart): install the Modernize CLI and GitHub CLI, have a GitHub Copilot subscription, and authenticate with `gh auth login`.

#### Demo 1: assessment at scale

[`examples/repos.json`](examples/repos.json) uses the documented `repos` array with `name`, `url`, and `branch`. It points to this real repository, which contains both extracted Caldova apps. The unpublished 22-repository portfolio is not included; this sample has **one repository entry**, not one entry per app.

From the repository root, run a local assessment:

```shell
modernize assess --source examples/repos.json
```

For your own portfolio, edit a copy: replace the URL and branch with repositories you can access, give each entry a distinct name, and add one entry per repository. Do not add tokens or credentials to the JSON. For individual local app folders, use the [`path` examples](src/README.md#the-json-configs) instead of `url` and `branch`.

To repeat the cloud fan-out in Demo 1, **first replace the session repository URL with your own writable fork or repositories** and confirm cloud agent access is enabled. Cloud delegation supports github.com URLs, not local paths. It submits agent jobs and can create branches and pull requests in the target repositories:

```shell
modernize assess --source examples/repos.json --delegate cloud
```

See the [CLI reference and repository config format](https://learn.microsoft.com/en-us/azure/developer/github-copilot-app-modernization/modernization-agent/cli-commands). Adding more real repository entries scales the input; it does not make the missing Caldova portfolio available.

#### Demo 2: governance with a Rulebook

[`examples/rulebook/agent-rulebook.md`](examples/rulebook/agent-rulebook.md) is a Markdown **policy source** for the Java Payment Gateway. It defines testable Java 21 / Spring Boot 3 targets, dependency, security, configuration, compatibility, and validation rules. Customize the targets and approval requirements for your organization before generating a Rulebook. Keep the route contracts if repeating this session's upgrade. Rulebooks describe requirements; the custom skills shown in Demo 2 describe procedures.

The [official Rulebook workflow](https://learn.microsoft.com/en-us/azure/developer/github-copilot-app-modernization/modernization-agent/rulebooks) generates `charter.md`, `targets.md`, and `policies.md` and publishes them to a central GitHub repository. The source file under `examples/` is not automatically discovered as an active Rulebook. Let the CLI generate the supported layout rather than copying the source into an invented application configuration directory.

Create a dedicated, empty Rulebook repository you own, with write access for publishing and read access for planning. From this checkout's root, in Bash or a compatible shell, **replace both `REPLACE-WITH-...` values** below. Generation pushes files to that central repository; do not use an existing policy repository without reviewing the effect on its policies.

```shell
export MODERNIZE_PORTFOLIO_URL="https://github.com/REPLACE-WITH-YOUR-OWNER/REPLACE-WITH-YOUR-RULEBOOK-REPO"
modernize rulebook create --file-path examples/rulebook/agent-rulebook.md --push-git-url "$MODERNIZE_PORTFOLIO_URL"
```

Review the generated documents in the central repository. In the **same terminal**, create a plan for the Java app in a working copy you can modify:

```shell
cd src/CaldovaPaymentGateway
modernize plan create "Upgrade the Payment Gateway to Java 21 and Spring Boot 3 while preserving its public routes" --language java --plan-name brk280-rulebook-demo
```

The configured central repository supplies Rulebook context for planning; no extra Rulebook flag is needed. Review the generated `plan.md` and `rulebook-compliance.md` before executing anything. Check each rule against tasks and validation evidence: policy context and a compliance report do **not** guarantee automatic enforcement. This example stops at plan review and does not execute an upgrade. Live integration checks require the shared services missing from this checkout, as explained in [`src/`](src/README.md#good-to-know).

### 🎯 Learning outcomes

By the end of this session, you will be able to:

- Explain why assessment comes first, and run a portfolio assessment from a single JSON config file
- Use custom skills so agent output follows your organization's standards
- Upgrade a Java 8 app to Java 21 and a .NET Framework 4.8 app to .NET 10 with the Modernize CLI, and review the result like any pull request

### 💻 Technologies used

- GitHub Copilot modernization (modernization agent and Modernize CLI)
- GitHub Copilot in VS Code and Visual Studio, plus GitHub cloud agents
- Custom skills
- Java 8 / Struts 1.x → Java 21 / Spring Boot 3
- .NET Framework 4.8 → .NET 10

### 📚 Continue your learning

Pick your next step based on your learning style:

| Resource | What you'll get |
|----------|-----------------|
| **[Session Recording](https://aka.ms/ft27/brk280/youtube)** | A recording of session BRK280 by the session creator |
| **[English](https://aka.ms/ft27/brk280/slides/en)** \| **[French](https://aka.ms/ft27/brk280/slides/fr)** \| **[German](https://aka.ms/ft27/brk280/slides/de)** \| **[Spanish](https://aka.ms/ft27/brk280/slides/es)** | Session slides for BRK280 |
| **[GitHub Copilot modernization docs](https://aka.ms/ghcp-modernization)** | The official starting point for assessments, upgrades, custom skills, and the Modernize CLI |
| **[.NET Modernization for Beginners](https://aka.ms/ghcp-appmod/dotnet-mod-beginners)** | A guided, step-by-step course for modernizing a .NET app with GitHub Copilot |
| **[What's new in agentic modernization](https://aka.ms/agentic-modernization/build-blog)** | The full list of new features |
| **[Microsoft Learn](https://learn.microsoft.com)** | Official documentation and guided learning paths on these topics |

### 🌟 Microsoft Learn MCP Server

The Microsoft Learn MCP Server gives your AI agent direct access to Microsoft's official documentation, with grounded, up-to-date answers about the topics in this session, including GitHub Copilot modernization, Java, and .NET upgrades.

**GitHub Copilot CLI**: install with

```shell
copilot plugin install microsoftdocs/mcp
```

**VS Code**: one-click install  
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Microsoft_Learn_MCP-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=microsoft-learn&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Flearn.microsoft.com%2Fapi%2Fmcp%22%7D)

For more information, visit the [Learn MCP Server repo](https://aka.ms/learnmcp).

### 👥 Content owners

<table>
<tr>
    <td align="center"><a href="http://github.com/PabloNunes">
        <sub><b>Pablo Lopes</b></sub></a><br />
            <a href="https://github.com/PabloNunes" title="talk">📢</a>
    </td>
    <td align="center"><a href="http://github.com/codemillmatt">
        <sub><b>Matt Soucoup</b></sub></a><br />
            <a href="https://github.com/codemillmatt" title="talk">📢</a>
    </td>
</tr></table>

### Deliver this session

Presenters and re-delivery partners can find the deck, the demo videos, the train-the-trainer recording, presenter notes, and delivery guidance in [`delivery-resources/`](delivery-resources/README.md).

### ⚖️ Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship.

Any use of third-party trademarks or logos are subject to those third-party's policies.
