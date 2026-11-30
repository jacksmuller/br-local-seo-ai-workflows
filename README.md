# BR Local SEO & AI Agent Workflows 🇧🇷

Open-source workflow architectures, structured prompt templates, and Schema.org JSON-LD boilerplates built for Portuguese-speaking developers, technical marketers, and local service operators in Brazil.

*(Arquiteturas de fluxo de trabalho, templates estruturados de prompts e esquemas JSON-LD de SEO local desenvolvidos para profissionais e operadores de negócios locais no Brasil.)*

---

## 🎯 Why This Repository Exists / Objetivo

Most AI agent frameworks, prompt architectures, and technical SEO automations are documented and structured exclusively for English-speaking markets. Local service ecosystems in Brazil face a steep technical barrier when implementing structured data, Google Business Profile (GBP) workflows, and automated lead qualification pipelines.

This repository provides modular, ready-to-fork resources designed to standardize local search visibility and AI-assisted operations.

## 📂 Repository Structure

```text
br-local-seo-ai-workflows/
├── schemas/
│   └── local-business.json          # Validated JSON-LD template for Brazilian local businesses
├── checklists/
│   └── gbp-optimization-br.md       # Technical audit & optimization workflow for Google Business Profile
├── prompts/
│   └── lead-qualification-agent.md  # XML-structured system prompt for local service lead triage
├── LICENSE                          # MIT License
└── README.md
```

## 🚀 Quick Start

1. **Fork or clone this repository:**
   ```bash
   git clone [https://github.com/jacksmuller/br-local-seo-ai-workflows.git](https://github.com/jacksmuller/br-local-seo-ai-workflows.git)
   ```
2. **Deploy Structured Data:** Copy `schemas/local-business.json`, replace the `{{PLACEHOLDER}}` variables with your business entity data, and validate using Google's Rich Results Test.
3. **Configure AI Lead Triage:** Load `prompts/lead-qualification-agent.md` into Claude (via Console, API, or Projects) to standardize inbound lead qualification and structured JSON extraction.

## 🤝 Contributing

Contributions focused on Brazilian local search edge cases, regional schema extensions, and multi-step Claude prompt chains are welcome. Open an issue or submit a pull request with clear documentation.

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.
