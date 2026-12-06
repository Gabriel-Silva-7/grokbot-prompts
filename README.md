# grokbot-prompts

**Prompts reutilizáveis de agentes do Grok Bot para gerir projetos e ideias** — um agente Dev que orquestra o T3 Code, QAs compartilhados, agentes de marketing e rotinas que mantêm tudo andando.

*Reusable Grok Bot agent prompts for running projects and ideas: a Dev agent that orchestrates T3 Code, shared QA agents, marketing agents and routines that keep everything moving.*

[Português](#português) · [English](#english)

---

## English

### What this is

A small library of **system prompts** (written in Brazilian Portuguese, with English summaries here) that came out of two months of running real projects with Grok Bot as a daily partner. They are not a framework. They are plain Markdown files you paste into a Grok Bot agent as its instructions, then adapt.

The core idea: **one Dev agent per project, shared reviewers across projects, a human who approves every irreversible step.**

- **Dev agent** — breaks a feature into tasks, opens parallel [T3 Code](https://t3.codes) threads, follows each one, fixes what comes back, and hands the human a *polished* result (never raw agent output). Works on a branch, opens a **draft** PR.
- **Shared QA agents** — QA Tester, Security Reviewer, Change Reviewer, Bug Fixer. Same four reviewers for every project, each fed a short per-project note.
- **Marketing agents** — Campaign, Short Video, Carousels, Support. Everything is a draft until a human approves it.
- **Workflows** — daily loop (morning briefing + evening closeout), bulk task catalog ("catadão") into an issue tracker, idea hunter + validator, build-in-public posting with draft cards, and a staging deploy pattern.

### Agent model

```mermaid
flowchart LR
    H([Human])
    subgraph P[One per project]
        D[Dev agent<br/>orchestrates T3 Code]
    end
    subgraph T[T3 Code threads in parallel]
        T1[Thread A<br/>feature slice]
        T2[Thread B<br/>feature slice]
        T3[Thread C<br/>tests / docs]
    end
    subgraph Q[Shared across projects]
        QT[QA Tester]
        SR[Security Reviewer]
        CR[Change Reviewer]
        BF[Bug Fixer]
    end
    subgraph M[Marketing, as needed]
        MC[Campaign]
        MV[Short Video]
        MK[Carousels]
        MS[Support]
    end

    H -- goal + decisions --> D
    D --> T1 & T2 & T3
    T1 & T2 & T3 -- results --> D
    D -- polished recap + draft PR --> H
    D -- handoff note --> QT & SR & CR
    QT & SR & CR -- concrete defect --> BF
    BF -- fix on same branch --> D
    QT & SR & CR -- report --> H
    H -- approves merge / deploy / keys --> D
    H -. approves sends and posts .-> M
```

### Safety principles (non-negotiable in every prompt)

1. **A human approves merges, deploys, keys, payments, DNS/firewall changes and anything sent outside** (email, chat, social posts). Another agent's "OK" is never approval.
2. **No direct push to the main branch. No force-push.** Work happens on a branch and ends in a draft PR.
3. **Secrets never travel in chat.** They go through secure fields or stdin, and are never printed, logged or committed.
4. **No invented facts.** No fake testimonials, user counts, ratings, press logos, urgency or discounts.
5. **Drafts first.** Posts, emails and campaigns are prepared as drafts or cards; the human presses *Post/Send*.
6. **Say what was not verified.** "I ran X and it passed" beats "should work".
7. **Least privilege.** Read-only access to monitoring and analytics unless a human grants more.

### How to use with Grok Bot

1. Create an agent in Grok Bot and paste the body of a prompt from `agents/` as its instructions.
2. Replace every `{PLACEHOLDER}` (`{PROJETO}`, `{REPO}`, `{STACK}`, `{DOMINIO}`…). Each prompt has a fictional example at the end so you can see how a filled-in version looks. Delete the example in your real copy.
3. Connect only the tools the agent needs (a repo host, an issue tracker, T3 Code through its MCP connector, a calendar…).
4. Start with the **Dev agent** and one **catadão** (`workflows/catadao.md`). Add QA agents once the first draft PR exists.
5. Keep your own per-project notes in a private place. This repo only has the generic patterns.

### Repository layout

```
agents/_comum.md                 shared rules every agent inherits
agents/dev/dev-orquestrador-t3.md
agents/qa/{qa-tester,security-reviewer,change-reviewer,bug-fixer}.md
agents/marketing/{campanha,video,carrosseis,suporte}.md
workflows/{rotina-diaria,catadao,pipeline-staging,ideias-cacador-validador,build-in-public-x}.md
templates/{recap-humano,pr-draft,nota-qa-do-projeto,pendencias}.md
```

### Author

Created and maintained by [Gabriel Santos](https://github.com/Gabriel-Silva-7) ([@Bielss02](https://x.com/Bielss02) on X).

### License

MIT. Use, adapt, and share. No warranty.

---

## Português

### O que é

Uma biblioteca pequena de **prompts de sistema** para agentes do Grok Bot, nascida de dois meses tocando projetos reais com o Grok Bot como parceiro diário. Não é um framework: são arquivos Markdown que você cola como instruções de um agente e adapta.

A ideia central: **um agente Dev por projeto, revisores compartilhados entre projetos e um humano que aprova todo passo irreversível.**

- **Agente Dev** — quebra uma feature em tarefas, abre threads paralelas no [T3 Code](https://t3.codes), acompanha cada uma, corrige o que volta e entrega ao humano uma versão **polida** (nunca o rascunho cru do agente). Trabalha em branch e abre PR em **draft**.
- **QAs compartilhados** — QA Tester, Security Reviewer, Change Reviewer e Bug Fixer. Os mesmos quatro para todo projeto, cada um recebendo uma nota curta do projeto.
- **Agentes de marketing** — Campanha, Vídeo, Carrosséis e Suporte. Tudo é rascunho até um humano aprovar.
- **Fluxos** — rotina diária (briefing de manhã e fechamento à noite), catadão de tarefas num tracker, caçador e validador de ideias, build in public com cards de rascunho e um padrão de deploy de staging.

### Princípios de segurança (valem em todos os prompts)

1. **Humano aprova merge, deploy, chaves, pagamentos, DNS/firewall e qualquer envio para fora** (e-mail, chat, post). "OK" de outro agente nunca vale como aprovação.
2. **Nada de push direto na branch principal e nada de force-push.** Trabalho em branch, terminando em PR draft.
3. **Segredo não passa pelo chat.** Vai por campo seguro ou stdin e nunca é exibido, logado ou commitado.
4. **Sem fato inventado.** Sem depoimento, número de usuários, nota, logo de imprensa, urgência ou desconto falsos.
5. **Rascunho primeiro.** Posts, e-mails e campanhas viram rascunho ou card; o humano aperta *Postar/Enviar*.
6. **Diga o que não foi verificado.** "Rodei X e passou" vale mais que "deve funcionar".
7. **Menor privilégio.** Acesso só de leitura a monitoramento e analytics, salvo concessão explícita.

### Como usar

1. Crie um agente no Grok Bot e cole o corpo de um prompt de `agents/` como instruções.
2. Troque todos os `{PLACEHOLDERS}` (`{PROJETO}`, `{REPO}`, `{STACK}`, `{DOMINIO}`…). Cada prompt termina com um exemplo fictício; apague-o na sua cópia.
3. Conecte só as ferramentas de que o agente precisa (repositório, tracker, T3 Code via conector MCP, agenda…).
4. Comece pelo **agente Dev** e um **catadão** (`workflows/catadao.md`). Adicione os QAs quando existir o primeiro PR draft.
5. Guarde as notas de cada projeto num lugar privado. Aqui ficam só os padrões genéricos.

### Convenções dos prompts

Cada arquivo segue a mesma ordem: **Papel → Entradas → Fluxo → Limites e aprovações → Formato de saída → Exemplo fictício**. Os exemplos usam projetos inventados e não representam produtos, clientes ou pessoas reais.

### Contribuindo

Issues e PRs são bem-vindos. Antes de abrir um PR, confira que nada do seu projeto real vazou: nomes, domínios, IPs, repositórios privados, e-mails, chaves ou preços.

### Autoria

Criado e mantido por [Gabriel Santos](https://github.com/Gabriel-Silva-7) ([@Bielss02](https://x.com/Bielss02) no X).

### Licença

MIT.
