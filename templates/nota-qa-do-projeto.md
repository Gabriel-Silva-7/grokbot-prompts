# Nota do projeto para os QAs compartilhados

> Os QAs têm o mesmo prompt de sistema em todos os projetos. Esta nota é o **contexto extra** que o Dev anexa a cada entrega. Uma página, no máximo.

```
# Nota para os QAs: {PROJETO}

**O projeto em 3 linhas:** {o que é, stack, quem usa}
**Como subir local:** {comandos}
**Como verificar:** {lint/testes/build, nesta ordem}
**Entregas chegam como:** PR draft do Dev. **Ninguém faz merge sem {PESSOA}.**

## QA Tester
- Fluxos críticos: {lista}
- Larguras: {320 / 390 / 1440}; reduced-motion; teclado
- Flags para testar ligadas e desligadas: {lista}

## Security Reviewer
- Superfície: {rotas, formulários, webhooks}
- Dados pessoais: {quais} · Regras: {LEI_DE_PRIVACIDADE}
- Segredos: só em variáveis do ambiente; nunca no cliente

## Change Reviewer
- Branches protegidas: {lista}
- Migrations: próximo número livre {N}; reservados: {lista}
- PRs que se sobrepõem: {lista}

## Copy e marca (todos)
- Sem depoimento, número de usuários, nota, logo de imprensa ou métrica inventados
- Sem escassez falsa
- Sem link para projetos privados

## Bug Fixer
- Só com defeito concreto, na mesma branch e PR, com teste que reproduz. Sem merge.
```
