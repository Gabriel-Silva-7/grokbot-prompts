# Formato de pendência (`docs/PENDENCIAS.md`)

> Quando uma tarefa trava por algo externo (conta, chave, aparelho, billing, decisão), o agente anota e **segue para a próxima tarefa independente**. Cada pendência usa este formato.

```
### {ID} — {título curto}
- **Bloqueio:** {o que falta e quem resolve}
- **Decidido por padrão:** {o que o agente assumiu para não parar}
- **Onde mudar:** {arquivo/flag/variável que troca a decisão}
- **Seguimos assim?** {pergunta fechada para o humano}
- **Desde:** {data} · **Impacto se demorar:** {baixo | médio | alto}
```

## Exemplo fictício

```
### HV-5 — Remetente do e-mail de aviso
- **Bloqueio:** falta um endereço remetente verificado; só {PESSOA} cria.
- **Decidido por padrão:** envio desligado atrás da flag `NOTIFY_SWAP_EMAIL`.
- **Onde mudar:** variável `MAIL_FROM` e a flag acima.
- **Seguimos assim?** Posso entregar a tela sem o aviso por e-mail e ligar depois?
- **Desde:** 12/03 · **Impacto se demorar:** baixo
```
