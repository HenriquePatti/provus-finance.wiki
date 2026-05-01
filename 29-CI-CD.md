[[28-Metricas-de-Qualidade]] | [[Home]] | [[30-Bugs-Conhecidos]]

# CI/CD — GitHub Actions

Pipeline automatizado configurado em `.github/workflows/tests.yml`.

## Jobs

| Job | Proposito | Status Esperado |
|---|---|---|
| **Suite de Testes (Node 20)** | 159 passing + 5 pending | Verde |
| **Suite de Testes (Node 22)** | 159 passing + 5 pending | Verde |
| **Bugs Conhecidos (#89, #90)** | Testes sem skip — falhas reproduziveis | Vermelho (esperado) |

## Como Funciona

### Job 1: Suite de Testes
- Roda em push e PR para main
- Matrix: Node.js 20 e 22
- Passos: checkout → install → .env → migrations → `npm test`
- Gera relatorio Mochawesome (Node 22)
- Upload como artefato (30 dias)

### Job 2: Bugs Conhecidos
- `continue-on-error: true` no job — nao bloqueia o pipeline
- Remove `it.skip` dos testes de bugs via `sed`
- Executa apenas os 5 testes de bugs conhecidos
- Falhas esperadas: 4 XSS (#89) + 1 conta inativa (#90)
- Upload do relatorio como artefato separado

## Resultado Visual

```
Suite de Testes (Node 20)     — verde
Suite de Testes (Node 22)     — verde
Bugs Conhecidos (#89, #90)    — vermelho (esperado)

Workflow geral: verde (nao bloqueado)
```

## Artefatos

| Artefato | Conteudo | Retencao |
|---|---|---|
| mochawesome-report | HTML + JSON da suite principal | 30 dias |
| known-failures-report | HTML + JSON dos bugs conhecidos | 30 dias |

Para acessar: va em [GitHub Actions](https://github.com/HenriquePatti/provus-finance/actions), clique no run e role ate "Artifacts".

---

[[28-Metricas-de-Qualidade]] | [[Home]] | [[30-Bugs-Conhecidos]]
