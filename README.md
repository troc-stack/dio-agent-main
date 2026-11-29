# 🤖 DIO Agent

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar e planejar a sua carreira.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o DIO Agent funciona em vários harnesses.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo. Você não precisa chamar a skill: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity**, que tem limites de uso generosos para quem está começando. Mas qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o DIO Agent e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/troc-stack/dio-agent-main.git`.
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md`. O harness lê esse arquivo e o agente já sabe quem é: o seu mentor de estudos da DIO.

### 3️⃣ Converse

Fale naturalmente, com as suas palavras. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## 🧩 As skills do agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Orienta a identificação de vulnerabilidades, avaliação de riscos e medidas de correção | "Analise este código e identifique possíveis falhas de segurança." |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

---

## 🔐 Especialização em Segurança da Informação

### Sobre a especialização

Este projeto recebeu uma especialização para ampliar a atuação do DIO Agent na área de Segurança da Informação.

A proposta foi configurar o agente para atuar também como mentor de cibersegurança, ajudando estudantes a compreender vulnerabilidades, identificar riscos e conhecer boas práticas de proteção.

A especialização foi realizada por meio de arquivos de instrução, uma nova Skill e uma base de conhecimento, sem desenvolver ou treinar uma nova inteligência artificial.

### Arquivos criados

| Arquivo | Descrição |
|---------|-----------|
| `skills/vulnerability-analysis/SKILL.md` | Define o processo que o agente deve seguir durante uma análise de vulnerabilidades. |
| `agent/knowledge/security-basics.md` | Reúne conceitos fundamentais de segurança, como vulnerabilidade, ameaça, risco, tríade CIA e boas práticas. |
| `skills/vulnerability-analysis/README.md` | Apresenta o objetivo e o funcionamento da nova Skill. |

### Arquivos modificados

| Arquivo | Descrição |
|---------|-----------|
| `agent/persona.md` | Adiciona orientações para o agente atuar como mentor de Segurança da Informação. |
| `AGENTS.md` | Registra a nova Skill na tabela de habilidades disponíveis. |

### Funcionamento da Skill

A Skill `vulnerability-analysis` orienta o agente a seguir cinco etapas:

1. Entender o cenário;
2. Explicar os conceitos;
3. Analisar os riscos;
4. Apresentar melhorias;
5. Ensinar medidas de prevenção.

Também foram adicionadas instruções para que o agente solicite informações sobre o ambiente e aguarde as respostas do usuário antes de recomendar procedimentos, quando o contexto for insuficiente.

### Testes realizados

**1. Análise de SQL Injection**

Foi utilizado um código Python de laboratório contendo uma vulnerabilidade de SQL Injection.

O agente identificou a falha causada pela concatenação direta dos dados do usuário na consulta SQL, explicou uma possível forma de exploração e apresentou uma solução utilizando consultas parametrizadas.

Também relacionou a vulnerabilidade à técnica T1190 do MITRE ATT&CK e identificou um problema adicional relacionado ao armazenamento de senhas em texto puro.

**2. Correção do código**

O código vulnerável foi corrigido utilizando consultas parametrizadas, com o objetivo de impedir que os dados fornecidos pelo usuário alterassem a estrutura da consulta SQL.

**3. Simulação de servidor Ubuntu**

Foi apresentado ao agente um cenário hipotético de um servidor Ubuntu 22.04 LTS exposto à internet, com SSH habilitado, aplicação web hospedada e firewall configurado.

O agente explicou os possíveis riscos, apresentou medidas defensivas e solicitou informações adicionais sobre o ambiente.

Durante esse teste, foi identificada a necessidade de reforçar a coleta de contexto antes de recomendar comandos. As instruções da Skill foram então aprimoradas para que o agente aguarde as respostas do usuário antes de apresentar procedimentos de diagnóstico ou alteração.

### Melhoria escolhida

A principal melhoria implementada foi reforçar a necessidade de compreender o ambiente antes de recomendar procedimentos de segurança.

Essa mudança busca evitar recomendações baseadas em suposições e incentivar uma análise mais cuidadosa, semelhante à abordagem de um analista de segurança.

### Como executar a especialização

Para executar esta versão do projeto, é necessário ter o repositório disponível localmente e o ambiente Hermes configurado.

1. Abra a pasta do projeto no Visual Studio Code.
2. Abra o terminal dentro da pasta do repositório.
3. Inicie o Hermes conforme as instruções do ambiente.
4. Interaja com o agente e solicite uma análise de segurança.

Os arquivos da especialização devem permanecer nos caminhos indicados neste README para que o agente consiga utilizá-los.

### Evidências

As capturas de tela dos testes realizados serão organizadas nesta documentação para demonstrar o funcionamento da especialização.

[evidências](evidências)

---

## 📝 Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

**🗺️ Plano de estudos**

```
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

**💡 Explicar conceito**

```
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

**🔐 Análise de segurança**

```
Quero analisar a segurança de um código ou ambiente de laboratório.
- Sistema ou aplicação: [descreva o ambiente]
- Objetivo da análise: [ex: identificar vulnerabilidades]
- O que já verifiquei: [informe os testes realizados]
Me ajude a entender os riscos e as possíveis medidas de correção.
```

---

## 🔄 Mantenha o DIO Agent atualizado

O DIO Agent evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## 🗂️ Estrutura do repositório

```
dio-agent/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── agent/
│   ├── persona.md
│   └── knowledge/
│       └── security-basics.md
├── skills/
│   ├── study-plan/
│   ├── unblock-challenge/
│   ├── explain-concept/
│   ├── web-search/
│   ├── portfolio-review/
│   ├── ai-builder-path/
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       └── README.md
├── docs/
│   ├── glossary.md
│   └── youcom-mcp.md
├── evidências/
    ├── sql_Injection
    └── Ubunto

```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O DIO Agent foi criado para acompanhar você nos Bootcamps e Formações da DIO. A ideia é simples: aprender na era da IA fica mais fácil quando você tem um mentor disponível a qualquer hora.

Esta versão também apresenta uma especialização em Segurança da Informação, desenvolvida como parte de um desafio prático da DIO.

Bons estudos, e vem com a gente. 🚀