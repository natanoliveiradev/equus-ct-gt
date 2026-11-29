# CLAUDE.md — EQUUS

> Instruções permanentes para sessões Claude neste projeto.

## Início de sessão

1. Ler `docs/PROJECT_CONTEXT.md` antes de qualquer implementação.
2. Consultar `docs/CHANGELOG.md` (entradas recentes) para entender o estado atual.
3. Após compactação de contexto, recuperar estado de `G. Estado Atual` do PROJECT_CONTEXT.

## Fluxo de trabalho obrigatório

- **Dev primeiro:** toda feature vai para `Equus-dev/` e é aprovada antes de ir para produção.
- **Propagação manual:** após aprovação, aplicar as mesmas mudanças em `Equus-v2/` e `Equus-v2-gt/` via Edit (nunca copiar arquivo inteiro).
- **Sem push/deploy sem autorização explícita** do usuário.
- Após cada feature: bump SW (`equus-dev-X` em dev, `equus-v2.X-prod` / `equus-v2.X+1-prod` em prod).
- Após `node --check app.js` passar, implementação pode ir para prod.

## Checklist obrigatório antes de cada commit de produção

Quando o usuário autorizar o deploy/commit nos ambientes produtivos, executar SEMPRE esta sequência — nesta ordem, sem exceção:

1. **Atualizar `Equus-dev/docs/CHANGELOG.md`** — adicionar entrada com: data, módulos afetados, o que foi implementado/corrigido, arquivos modificados, bugs corrigidos, pendências.
2. **Atualizar seção `G. Estado Atual` em `Equus-dev/docs/PROJECT_CONTEXT.md`** — data, última tarefa, estado dos repos, próxima ação recomendada.
3. **Copiar** os arquivos atualizados para `Equus-v2/docs/` e `Equus-v2-gt/docs/`.
4. **Incluir os arquivos `docs/`** no staging antes de criar o commit (`git add docs/`).
5. Só então criar o commit e aguardar autorização de push.

Nunca criar commit de produção sem completar os itens 1–4. A documentação faz parte do commit, não é pós-trabalho opcional.

## Economia de tokens

- Usar mapeamento de código de PROJECT_CONTEXT para localizar funções — não varrer o arquivo inteiro.
- Ler apenas o trecho necessário do `app.js` (offset + limit).
- Não reler arquivos já lidos na sessão, salvo se modificados.
- Preferir Edit a Write para modificações. Nunca reescrever `app.js` completo.
- Não carregar CHANGELOG completo — ler últimas N entradas quando necessário.

## Padrões do projeto

- Código terse: funções em uma linha, sem comentários explicativos.
- Dinheiro: class `money-input` (texto), helper `moneyDisplay`, `amount()`. Nunca `type=number` para R$.
- Datas: class `date-input` (dd/mm/aaaa), `isoToBR`/`brToISO`. Armazenar ISO `YYYY-MM-DD`.
- IDs: `uid('prefix')` — `prefix_timestamp_random`.
- Modais: `modal(title, subtitle, body, footer, large?)`. Body tem class `modal-body`.
- Ações: `data-action` no HTML, dispatcher em `handleAction`.
- Forms: `data-action` no submit, handler em `submitForm`.

## Regras de segurança e dados

- Nunca armazenar credenciais, tokens ou chaves nos arquivos de documentação.
- Nunca executar operações destrutivas em banco de dados de produção sem autorização explícita.
- Nunca fazer `git push` ou `git push --force` sem autorização do usuário.
- Não inventar estado do sistema — validar no código quando crítico.

## Atualização de documentação

A documentação é atualizada automaticamente como parte do checklist de deploy (ver acima). Nunca registrar como concluída uma tarefa que ainda não foi validada em dev.
