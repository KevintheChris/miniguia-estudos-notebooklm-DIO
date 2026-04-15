# 🤖 Miniguia de Estudos: Além do Horizonte das LLMs - Fronteiras da IA e Raciocínio Hierárquico

## 🎯 Contexto e Objetivos

**Tema:** Fundamentos de Machine Learning, Arquiteturas de Raciocínio e o Futuro da IA.

**Contexto:**
Este projeto explora a transição da Inteligência Artificial focada apenas em padrões estatísticos (LLMs) para sistemas capazes de raciocínio lógico, modelagem de mundo e alta confiabilidade. O foco é entender como diferentes estruturas de modelos impactam métricas de negócio, desde a transparência necessária em análises financeiras até a complexidade dos novos modelos de raciocínio hierárquico.

**Objetivos de Estudo:**
* **Análise Comparativa:** Entender onde cada estrutura de modelo (Clássico, Neuro-simbólico, World Models) se destaca e onde falha.
* **Dominar o Raciocínio:** Investigar como modelos de raciocínio hierárquico permitem que a IA resolva problemas complexos em etapas, como um humano faria.
* **Documentação Estratégica:** Criar um guia prático para seleção de arquiteturas baseado em trade-offs de performance e custo.

---

## 📚 Curadoria de Fontes

Para este Caderno Temático, foram selecionadas fontes que cobrem desde a base teórica até o código de vanguarda:

1. **Aprendizado de Máquina (Machine Learning) - IAlabs** (PDF): Base técnica sobre algoritmos clássicos e paradigmas de aprendizagem.
2. **Towards Trustworthy AI for Decision-Making** (Artigo Científico): Foco em IA Neuro-simbólica e explicabilidade para tomada de decisão.
3. **Tendências de IA e Tecnologia 2026 - IBM** (Web): Visão de mercado sobre a evolução das arquiteturas corporativas.
4. **World Models: O elo para uma IA inteligente - IBM** (Web): Exploração sobre modelos que simulam a realidade física e lógica.
5. **Hierarchical Reasoning Model** (GitHub): Repositório sobre arquiteturas que utilizam raciocínio em camadas para resolver tarefas complexas.

---

## 🛠️ Engenharia de Prompts e "Cicatrizes"

Abaixo, os testes realizados no NotebookLM para mapear as vantagens e desvantagens de cada estrutura:

**Prompt Estratégico (Estruturas e Trade-offs):**
> *"Com base nas fontes, crie um comparativo entre as arquiteturas de IA Clássica, IA Neuro-simbólica e Modelos Mundiais. O que cada uma faz melhor e quais suas desvantagens?"*

**Resultado e Aprendizados (Cicatrizes):**
* **ML Clássico (Regressão/Árvores):** Vantagem de ser barato e transparente, mas falha em dados não estruturados (como imagens/vídeos).
* **IA Neuro-simbólica:** O equilíbrio perfeito para negócios; une a força dos dados com regras lógicas. A desvantagem é a complexidade de desenhar essas regras.
* **Modelos Mundiais (World Models):** São o futuro para automação autônoma, mas atualmente exigem um poder computacional imenso e são difíceis de treinar.
* **Raciocínio Hierárquico:** Aprendi que ao quebrar uma tarefa em "sub-tarefas" (como no repositório do GitHub), a IA reduz erros lógicos, mas o tempo de resposta (latência) pode aumentar.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Mapa de Estruturas de Modelo

| Arquitetura | Vantagem Principal | Maior Desvantagem | Uso Recomendado |
| :--- | :--- | :--- | :--- |
| **ML Clássico** | Alta Interpretabilidade | Baixa complexidade | Risco de Crédito, Previsão de Vendas |
| **Neuro-Simbólica** | Confiabilidade/Lógica | Difícil de escalar regras | Auditoria, Decisões Jurídicas |
| **World Models** | Planejamento Autônomo | Custo computacional altíssimo | Robótica, Simulações Complexas |
| **Hierarchical** | Raciocínio Profundo | Maior tempo de processamento | Resolução de problemas matemáticos/lógicos |

### 2. Glossário de Conceitos Chave
* **Trade-off:** A troca necessária entre duas qualidades (ex: para ganhar precisão, muitas vezes perde-se a facilidade de explicar o modelo).
* **Raciocínio Hierárquico:** Técnica de dividir um problema grande em camadas lógicas menores.
* **Explicabilidade:** A capacidade de entender "por que" a IA tomou aquela decisão, vital para evitar o efeito "caixa-preta".

### 3. Prompts Reutilizáveis para Seleção de Modelos
> ⚖️ **Comparativo de Performance:** *"Atuando como um Arquiteto de IA, compare o Modelo A com o Modelo B. Liste o cenário ideal de cada um e qual o custo estimado de manter cada estrutura em produção."*

> 🎯 **Foco em Insights:** *"Quais são as 3 principais 'kryptonitas' desta arquitetura de IA mencionada no documento e como posso mitigá-las usando IA Neuro-simbólica?"*

[Link para o notebook](https://notebooklm.google.com/notebook/7540711f-eb01-425a-bf23-22eb53650690)
