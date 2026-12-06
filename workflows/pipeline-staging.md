# Padrão de pipeline de staging: dispare à mão, com SHA completo

> Padrão genérico para quem deixa um agente cuidar de CI/CD, mantendo o humano no controle do que sobe. Os nomes (`{AMBIENTE}`, `{SERVIDOR}`, `{BRANCH_DE_INTEGRACAO}`) são placeholders.

---

## Objetivo

Colocar uma versão exata do código em um ambiente de staging com **rastreabilidade**, **trava por branch**, **migration protegida**, **smoke test** e **rollback automático**, sem nenhuma credencial de banco passando pelo CI.

## Princípios

1. **Disparo manual** (`workflow_dispatch`), nunca em todo push.
2. **Entrada = SHA completo** (40 caracteres). O job confere que o commit existe, pertence à `{BRANCH_DE_INTEGRACAO}` e é o que será implantado. Sem "latest", sem nome de branch.
3. **Trava por branch:** o ambiente só aceita jobs vindos de `{BRANCH_DE_INTEGRACAO}`. A branch principal (que representa produção) **não** dispara staging.
4. **Menor privilégio:** a chave SSH do CI é exclusiva dele, entra no `authorized_keys` do usuário de deploy com a opção `restrict` (e, se possível, `command=` que só roda o script de deploy). Segredos do ambiente ficam no cofre do GitHub e entram por stdin, nunca em arquivo ou log.
5. **Quem aprova:** produção exige aprovação humana explícita. Em staging, use *required reviewers* se o seu plano do GitHub permitir; se não permitir, a trava por branch é a única barreira, e isso deve estar escrito no README do pipeline.
6. **Segredos de banco não passam pelo CI.** O servidor tem o seu próprio arquivo de ambiente; o CI só aciona o script.

## Etapas do job

1. **Validar entrada:** SHA completo, existe, está na branch permitida.
2. **Build e testes** no commit exato (runner compatível com a arquitetura do servidor).
3. **Backup lógico** antes de qualquer migration; guarde o identificador do backup no resumo.
4. **Migration protegida:** só migrations novas e numeradas; revisão automática que **recusa** comandos destrutivos (`DROP`, `TRUNCATE`, `DELETE` sem `WHERE`) sem uma marca explícita aprovada por humano; rode primeiro em banco descartável.
5. **Deploy** da imagem/artefato do SHA com troca atômica (symlink, tag de container ou equivalente), guardando a versão anterior.
6. **Smoke tests** contra a URL de staging `{STAGING_BASE}`: saúde (`/healthz`), página inicial e uma rota que exercita o banco.
7. **Rollback automático** se qualquer smoke test falhar: volta ao artefato anterior, reexecuta o health check e **falha o job** com o motivo. Rollback de banco só com procedimento humano.
8. **Resumo do job:** SHA implantado, SHA anterior, resultado de cada etapa, tempo, id do backup.

## Papel do agente

O agente (Dev ou DevOps) **escreve e mantém** o workflow e o script, abre PR draft, roda o disparo **depois que o humano autorizou** aquele deploy e reporta o resultado. Ele nunca:

- cria chave ou segredo fora de canal seguro nem os exibe;
- dispara produção;
- apaga segredos, branches ou servidores sem pedir;
- altera a trava de branch para "fazer passar".

## Checklist de configuração (humano)

- [ ] Ambiente `{AMBIENTE}` criado no repositório, restrito à `{BRANCH_DE_INTEGRACAO}`.
- [ ] Chave do CI gerada e instalada com `restrict`; cópia local apagada.
- [ ] Segredos: `{HOST}`, `{CHAVE_SSH}`, `{HOSTS_CONHECIDOS}`. Variáveis: `{STAGING_BASE}` e as públicas do front.
- [ ] Reviewers obrigatórios ligados (ou documentada a ausência).
- [ ] Primeiro disparo supervisionado; smoke e rollback testados de propósito (quebre um smoke e veja o rollback).

## Exemplo fictício

> **Projeto:** *Horta Viva*. Ambiente `staging`, branch `integ/release-2`.
> O humano dispara o workflow com o SHA `9f2c…(40 caracteres)`. O job confere que o commit está em `integ/release-2`, faz o backup, aplica a migration `016` (revisada, sem comandos destrutivos), implanta e roda os smoke tests em `{STAGING_BASE}`. O smoke de `/healthz` passa, o da página inicial falha → rollback automático para o SHA anterior, job vermelho, resumo com o motivo. O agente reporta e abre uma tarefa de correção; **não** tenta de novo sozinho.
