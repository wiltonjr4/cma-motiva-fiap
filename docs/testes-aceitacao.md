# Casos de aceitação — Sprint 2

Casos planejados, ainda não executados em um aplicativo. Os cálculos numéricos da Sprint 1 foram conferidos separadamente.

| ID | Entrada ou cenário | Resultado esperado |
| --- | --- | --- |
| T01 | CFTV-001 da amostra | IS 96,32; normal; P=2,208; P3 |
| T02 | PMV-002 da amostra | IS 73,70; atenção; b=−2,925; R²≈0,9989; previsão 52,85; P=37,72; P2 |
| T03 | CBX-003 da amostra | IS 36,00; crítica; P=64; P0 |
| T04 | IS=80; C=1; sem tendência | normal; monitorar |
| T05 | IS=60; C=1; sem tendência | atenção; inspecionar |
| T06 | IS=59,99; C=1; sem tendência | crítica; P1 |
| T07 | A=Q=100; nenhum alarme | IS=100, não erro |
| T08 | E≥20 | S=0, não negativo |
| T09 | Cobertura 94,9% ou última telemetria atrasada >15 min | indeterminada, IS nulo; verificar dados |
| T10 | Falha essencial confirmada com IS alto ou incompleto | crítica, P0; preservar evidência |
| T11 | Q ausente ou sem teste válido | indeterminada, não converter nulo em zero |
| T12 | Série constante, seis pontos, data repetida, reparo durante a série ou R²<0,70 | previsão não elegível; usar condição atual |
| T13 | Reimportação de alarme idêntico | não duplicar penalidade |
| T14 | Ativo inexistente em observação | rejeitar/quarentena; sem registro órfão |
| T15 | Fila com P0, P2, P3 | P0 antes de P2 antes de P3; desempates conforme README |
| T16 | Mesma pontuação; criticidade diferente | maior C primeiro; depois ID crescente |
| T17 | Alteração de criticidade ou de regra | diagnóstico anterior preservado e reproduzível |
| T18 | Revisão humana divergente | decisão registrada com motivo; não apagar diagnóstico |
| T19 | Tela sem dados após filtro | estado vazio informativo; sem gráfico enganoso |
| T20 | Projeção menor que zero ou maior que 100 | limitar somente valor exibido/usado; preservar coeficientes do ajuste |
| T21 | Dados atrasados válidos alteram janela | novo diagnóstico versionado, anterior preservado |
| T22 | Cobertura exatamente 95%, atraso exatamente 15 min, outros campos válidos | dados elegíveis para IS |

## Definição de pronto

Testes automatizados e instruções de reprodução, importação idempotente, painel ligado ao banco, histórico e justificativas recuperáveis. Não confundir a conferência matemática desta Sprint com teste de software ou validação em campo.
