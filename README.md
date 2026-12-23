<a href="https://arthur-galvao.github.io"><img src="assets/hole.webp" alt="Muito cabe em pouco. Um buraco negro desenhado em caracteres, girando devagar." width="100%"></a>

# Arthur Galvão

> cockpit pessoal de projetos: LLM local, agentes/harness e ML — de FATEC à órbita.

Treino modelos de linguagem pequenos, construo ferramentas para agentes de IA e meço se funcionou.

**[arthur-galvao.github.io](https://arthur-galvao.github.io)** · [in English](https://arthur-galvao.github.io/en/) · [Hugging Face](https://huggingface.co/uno-neon) · [X](https://x.com/mano_galva) · [ORCID](https://orcid.org/0009-0001-8847-5849)

![Python](https://img.shields.io/badge/Python-0E7490?style=flat-square&labelColor=0B1026&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-2563EB?style=flat-square&labelColor=0B1026&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-6D28D9?style=flat-square&labelColor=0B1026&logo=rust&logoColor=white)
![foco](https://img.shields.io/badge/foco-LLM_local-7C3AED?style=flat-square&labelColor=0B1026)
![foco](https://img.shields.io/badge/foco-agentes%2Fharness-0891B2?style=flat-square&labelColor=0B1026)
![foco](https://img.shields.io/badge/foco-ML-4F46E5?style=flat-square&labelColor=0B1026)

## painel de bordo

| canal | leitura |
| :-- | :-- |
| **foco** | LLM local · agentes/harness · ML |
| **stack** | Python · TypeScript · Rust |
| **base** | Ciência de Dados na Fatec Rubens Lara, em Santos · membro da [Atlantic](https://atlantic.sh) |
| **método** | pesquisa → protótipo → eval |

## em destaque: o mesmo acerto com 2,4 vezes menos tokens

O NVIDIA Dory 1.0 4B, treinado para raciocinar em menos palavras, com uma trava que garante um mínimo de raciocínio, e comparado com o original em testes de programação que não viu no treino.

| teste | original | comprimido | tokens |
| :-- | --: | --: | --: |
| **HumanEval+** (164 problemas) | 90,2% | **91,5%** | 2,46× menos |
| **MBPP+** (378 problemas) | 78,6% | **78,6%** | 2,39× menos |

Trabalho com um colaborador, artigo em preparação. Código e experimentos em [experimentos-llm-local](https://github.com/Arthur-galvao/experimentos-llm-local).

## projetos

| sistema | missão | acesso |
| :-- | :-- | :-- |
| **T3 Code** | fork não oficial do [T3 Code](https://github.com/pingdotgg/t3code), control plane de agentes de código da T3 Tools, do desktop ao celular: roteamento de modelos, revisão automática e memória compartilhada. | [código](https://github.com/Arthur-galvao/t3code) |
| **LFM3 Orchestrator** | modelo de 1,7B que decide se pergunta mais ou passa a tarefa adiante, rodando em 8 GB de vídeo. | [código](https://github.com/Arthur-galvao/lfm3-orchestrator-exp) · [pesos](https://huggingface.co/uno-neon/lfm3-1.7b-t3-orchestrator) |
| **EchoFlow** | automação desktop auditável via MCP, no Windows e no Ubuntu. Projeto de equipe, Hack Brasil 2026. | [site](https://giuliagranado.github.io/EchoFlow/) · [código](https://github.com/giuliagranado/EchoFlow) |
| **DataWave** | logística portuária com agente de IA e contas auditáveis. Projeto de equipe, finalista do Porto Hack Santos 2026. | [código](https://github.com/DataWave-PortoHack-2026/PortoHack-2026) |
| **SP Transparência** | explorador de 213.860 registros públicos que aponta números fora do padrão. | [site](https://arthur-galvao.github.io/sp-transparencia/) · [código](https://github.com/Arthur-galvao/sp-transparencia) |
| **Fathom** | método de pesquisa para agentes: finalistas conferidos na fonte primária. | [código](https://github.com/Arthur-galvao/fathom) |
| **Community Memo** | cofre aberto de Obsidian com 2.742 artigos de IA, ligados por tema. | [código](https://github.com/Arthur-galvao/community-memo) |
| **teste_harness** | plugins de eficiência e RSI para Antigravity: guardrails de quota, contexto enxuto e ciclo propõe → avalia → promove. | `local` |
| **comunidade / FATEC** | PI3 em R (TF-IDF, BM25, Rocchio, busca híbrida) e TAE; grupo APPA. | [pi3-aulas-00-01](https://github.com/Arthur-galvao/pi3-aulas-00-01) |
| **Central Aim Hub** | treino de mira para VALORANT guiado por replays. | `local` · [guia aberto](https://arthur-galvao.github.io/guia-treino-mira/) |

## sistemas

| subsistema | especificação | uso |
| :-- | :-- | :-- |
| **núcleo** | Ryzen 5 5600 | build, agentes e experimentos |
| **motor visual** | Radeon RX 7600 · 8 GB | render, grounding visual e inferência local |
| **memória de bordo** | 16 GB RAM | sessões, datasets e modelos locais |
| **plataforma** | Windows | estação de comando; PowerShell e ferramentas CLI |

---

```text
        .-~~~-.             ___
    .-~(  (o)  )~-.    .-'   '-.
   (   '-------'   )  /  o   o  \
    '-.         .-'   \    ^    /
       '-------'       '-.   .-'
                           '--'
```

`> telemetria encerrada.`
