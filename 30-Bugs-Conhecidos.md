[[29-CI-CD]] | [[Home]]

# Bugs Conhecidos

## Visao Geral

| Issue | Descricao | Tipo | Severidade | Status |
|---|---|---|---|---|
| [#89](https://github.com/HenriquePatti/provus-finance/issues/89) | Campos de texto aceitam HTML/JS sem sanitizacao | Melhoria | Media | Planejada (pre-Fase 7) |
| [#90](https://github.com/HenriquePatti/provus-finance/issues/90) | PUT transacao aceito em conta inativa (RT-057) | Bug | Media | Correcao planejada |

## Issue #89 — Sanitizacao XSS (Melhoria)

**Classificacao:** Melhoria de seguranca, nao bug.

**Justificativa:**
- Nenhuma regra de negocio especifica sanitizacao de HTML
- A API armazena e devolve texto conforme especificado
- O risco so se materializa com frontend (Fase 7)
- Nao impede o uso da plataforma

**Testes:** 4 testes em `api/tests/api/usuarios/xss.test.js` (skip)

**Plano de correcao:**
1. ✅ Identificado via sessao exploratoria 001
2. ✅ Documentado com reproducao completa
3. ✅ Testes automatizados criados (skip)
4. ⬜ Implementar sanitizacao
5. ⬜ Remover skip e validar
6. ⬜ PR de correcao

## Issue #90 — Conta Inativa (Bug)

**Classificacao:** Bug — regra RT-057 nao implementada.

**Descricao:** `PUT /api/transacoes/:id` permite atualizar transacoes em contas desativadas. Deveria retornar 422 CONTA_INATIVA.

**Teste:** 1 teste em `api/tests/api/transacoes/conta-inativa.test.js` (skip)

**Plano de correcao:**
1. ✅ Identificado via sessao exploratoria 002
2. ✅ Documentado com reproducao completa
3. ✅ Teste automatizado criado (skip)
4. ⬜ Adicionar verificacao em `transacao.service.js > atualizar()`
5. ⬜ Remover skip e validar
6. ⬜ PR de correcao

## Descoberta

Ambos foram descobertos via sessoes exploratorias documentadas:
- [[26-Sessoes-Exploratorias]]

---

[[29-CI-CD]] | [[Home]]
