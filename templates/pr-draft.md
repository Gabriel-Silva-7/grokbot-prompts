# Template de PR em draft

````
## O que mudou
{2–4 linhas, no imperativo}

## Por quê
{link da tarefa e o critério de pronto}

## Como testar
1. {passo}
2. {passo}

## Flags e configuração
- {FLAG}: desligada por padrão · variáveis novas: {nomes, sem valores}

## Verificação (resultado real)
```{comando e resumo do log}```

## Evidências
{prints/vídeos: larguras {320/390/1440}, com `prefers-reduced-motion` quando houver animação}

## Riscos e rollback
{o que pode dar errado e como desfazer; migration: número e reversibilidade}

## Fora do escopo (de propósito)
- ...

## Checklist
- [ ] Sem segredos no diff
- [ ] Nada na branch protegida
- [ ] Teste novo falha sem a mudança
- [ ] Draft: **merge só com aprovação humana**
````
