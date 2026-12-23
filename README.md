## Pedro Henrique Braz Moreira

Legal controller in Curitiba, Brazil. I control deadlines and cases for a law firm's
corporate accounts and build the Python tools that take repetitive work off that routine,
working with AI coding agents (Claude Code, Codex, Gemini) and reviewing what they deliver.
[CV](https://lizindev.github.io/Curriculo/) and
[LinkedIn](https://www.linkedin.com/in/pedro-henrique-braz-moreira-b25516231/).

Controller jurídico em Curitiba. Controlo prazos e processos de contas corporativas de um
escritório e construo as ferramentas em Python que tiram trabalho repetitivo dessa rotina,
com agentes de IA (Claude Code, Codex, Gemini), revisando o que eles entregam.
[Currículo](https://lizindev.github.io/Curriculo/) e
[LinkedIn](https://www.linkedin.com/in/pedro-henrique-braz-moreira-b25516231/).

### Legal operations

- [TarefasLegalOne](https://github.com/LizinDev/TarefasLegalOne): takes a collections
  spreadsheet through batch task entry in Legal One, with resumable runs and
  reconciliation reports. Python and Selenium, README in Portuguese
  ([example](https://github.com/LizinDev/TarefasLegalOne#exemplo)).
- [pdf-splitter](https://github.com/LizinDev/pdf-splitter): splits one PDF into several
  by page range. Desktop app and command line, in Portuguese and English, with
  [macOS and Windows builds](https://github.com/LizinDev/pdf-splitter/releases/latest).

The rest of my legal-automation work is internal to the firm, so its code is not public.
It includes a case-tracking portal that turns DataJud and DJEN data into plain language,
with a publication-control pilot in which a person reviews every action.

### AI agents

- [herdr-handoffs](https://github.com/LizinDev/herdr-handoffs): a plugin for the Herdr
  terminal multiplexer that lets one coding agent (Claude Code, Codex or Antigravity CLI)
  hand work to another in its own tab, then checks from the transcript whether the work
  finished. Python, with an optional native build in Rust.
- [omarchy-agent-usage](https://github.com/LizinDev/omarchy-agent-usage): usage, limits
  and pace estimates for AI coding agents (Claude Code, Codex, Fireworks, Copilot, OpenCode, Hermes)
  in one panel of the Omarchy desktop bar. It separates what is
  [measured from what is estimated](https://github.com/LizinDev/omarchy-agent-usage#agents-and-where-the-numbers-come-from).

### Omarchy desktop plugins

- [omarchy-commit-tracker](https://github.com/LizinDev/omarchy-commit-tracker): a commit
  graph in the Omarchy bar, with a history panel and streaks. QML front end, Python
  collector, [tests in CI](https://github.com/LizinDev/omarchy-commit-tracker/actions/workflows/ci.yml),
  and the [counting rules](https://github.com/LizinDev/omarchy-commit-tracker#how-it-counts)
  written down.
- [omarchy-gloss-bar](https://github.com/LizinDev/omarchy-gloss-bar): glossy capsules
  drawn behind the bar's widget groups when a theme asks for them. QML.
