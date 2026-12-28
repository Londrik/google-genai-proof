# Google Skills Boost — Generative AI, Python & SDK Oficial

Projeto demonstrativo e determinístico desenvolvido para comprovar domínio técnico da trilha **Introduction to Generative AI** do Google Skills Boost utilizando o SDK oficial `google-genai`.

## Arquitetura do Projeto

```mermaid
graph TD
    CLI[CLI Entrypoint] --> SERV[GenAI Service]
    SERV --> CONF[Deterministic Config]
    SERV --> SCHEMA[Pydantic v2 Schemas]
    SERV --> SDK[Google GenAI SDK]
    SDK --> GEM[Gemini 2.5 Flash]
```

## Estrutura de Branches

- `feat/init-scaffolding-docs`: infraestrutura, padrões de teste e ambiente.
- `feat/core-gemini-client`: integração com o SDK oficial `google-genai` e configurações determinísticas.
- `feat/structured-outputs`: *Structured Outputs* com Pydantic v2 (auditoria e extração sem alucinação).
- `feat/responsible-ai-safety`: *Safety settings*, tratamento de recusas e exceções.
- `feat/e2e-pipeline-cli`: entrypoint CLI e suíte completa de testes.

## Ambiente de Desenvolvimento

1. Crie e ative o ambiente virtual:
   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate
   pip install --upgrade pip
   pip install -r requirements-dev.txt
   ```
2. Execute a suíte de testes:
   ```bash
   pytest
   ```
