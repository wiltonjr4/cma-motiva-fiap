# CMA | Centro Inteligente de Monitoramento de Ativos

**CHALLENGE 2026.2 · MOTIVA + FIAP**  
**Sprint 1 · Pesquisa, modelagem e arquitetura**  
**Versão 1.0.0 | Sprint 1 concluída | 02/12/2026**

> **Questão norteadora:** como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco?

## 1. Identificação da equipe

**Equipe:** Wilton Bezerra Campos Junior | RM 575311

**Escopo:** pesquisa e desenho do sistema. Não há aplicação funcional nesta entrega. Todos os ativos, medições, limites e pesos numéricos abaixo são simulados ou propostas acadêmicas, não dados internos, parâmetros homologados ou metas contratuais da Motiva.

## 2. Contexto, problema e proposta

A operação rodoviária depende de equipamentos que ajudam o Centro de Controle Operacional (CCO) a identificar ocorrências, comunicar alertas e mobilizar atendimento. A Motiva descreve a atuação do CCO na gestão de recursos e ocorrências em seus serviços públicos; o Regulamento das Concessões Rodoviárias da ANTT também contempla sistemas de monitoramento e controle de tráfego [1–3].

O enunciado apresenta um problema de integração: informações de alarmes, funcionamento e intervenções podem estar dispersas. Uma simples contagem de alarmes não representa necessariamente a gravidade da falha: dezenas de alertas repetidos de comunicação podem ter menor impacto que uma única perda de função de um equipamento sem redundância.

**Proposta:** construir um CMA de apoio à decisão que consolide registros, calcule um índice de saúde (IS), identifique tendências de degradação, estime uma prioridade relativa e explique cada recomendação. O CMA complementa o CCO e o processo de manutenção; não comanda equipamentos de campo nem substitui protocolos de emergência.

**Objetivos específicos:**
- Consolidar o cadastro, as observações e os históricos por identificador único.
- Diferenciar condição técnica, risco de degradação, criticidade operacional e qualidade dos dados.
- Ordenar intervenções por impacto e evidência, não apenas pelo volume de alertas.
- Apresentar tendências, localização, disponibilidade e justificativas verificáveis.
- Preservar evidências, versões das regras e decisões humanas para auditoria.

## 3. Frente 1 — Contexto e problema

### 3.1 Equipamentos, falhas e impactos

Os sistemas de transporte inteligente (ITS) integram sensores, comunicação e equipamentos de apoio ao tráfego. A literatura técnica de operação rodoviária e a documentação da Motiva/ANTT fundamentam as funções abaixo [1–5]. Os modos de falha e as métricas são hipóteses de engenharia a validar com fabricantes e operadores.

| Ativo | Função operacional | Falhas possíveis | Dados de condição propostos | Impacto da indisponibilidade |
| --- | --- | --- | --- | --- |
| CFTV (câmeras) | Verificar incidentes, filas e condições de pista | Perda de vídeo, lente obstruída, falha de alimentação ou de movimento PTZ | Heartbeat, perda de pacotes, quadros válidos, teste PTZ, temperatura | Atraso na identificação e confirmação de ocorrências |
| PMV (painel de mensagens variáveis) | Informar obras, acidentes, desvios e restrições | LEDs inoperantes, mensagem ilegível, falha de fonte, falha de comunicação | Confirmação de mensagem, autoteste, proporção de módulos funcionais, tensão, temperatura | Motorista pode deixar de receber aviso importante |
| SAT (sistema de análise/sensoriamento de tráfego) | Medir fluxo, velocidade, ocupação ou classificação de veículos | Sensor descalibrado, perda de amostras, contagem inconsistente | Amostras válidas, autodiagnóstico, latência, divergência com referência | Planejamento de tráfego e detecção de filas prejudicados |
| SCA (estação meteorológica, conforme enunciado) | Medir chuva, temperatura, umidade e/ou visibilidade | Sensor obstruído, deriva, bateria descarregada, telemetria interrompida | Integridade das amostras, bateria, calibração, heartbeat | Menor capacidade de antecipar condições climáticas adversas |
| Callbox (telefonia de emergência) | Permitir contato de emergência com a operação | Falha de áudio, botão, alimentação ou enlace | Testes de chamada controlados, áudio, heartbeat, bateria | Usuário pode perder um meio de pedir auxílio, sobretudo sem alternativa próxima |

Temperatura ambiente elevada, chuva intensa ou fluxo alto não são, por si, falhas do ativo. São variáveis contextuais. O diagnóstico deve distinguir um evento na rodovia de um defeito no equipamento que o observa. Uma perda de comunicação também pode refletir problema compartilhado de rede, não defeito individual.

### 3.2 Estratégias de manutenção

| Estratégia | Gatilho | Exemplo no CMA | Benefício | Limitação |
| --- | --- | --- | --- | --- |
| Corretiva | Defeito identificado ou função perdida | Reparar Callbox que falhou em teste de comunicação | Restaura o serviço | Pode gerar indisponibilidade não planejada |
| Preventiva | Calendário, horas de serviço ou procedimento predefinido | Limpar lente de CFTV periodicamente | Reduz falhas evitáveis | Pode antecipar troca de componentes ainda saudáveis |
| Preditiva | Evidência de degradação e estimativa de evolução | Investigar PMV com queda progressiva de saúde | Permite planejar recursos antes da falha | Depende de dados representativos e validação |

O acompanhamento contínuo permite identificar mudanças entre inspeções e apoiar programação de intervenções [6]. As três estratégias são complementares: mesmo um sistema preditivo exige inspeções preventivas e reparos corretivos quando necessários. Benefícios de redução de custos ou indisponibilidade são hipóteses a medir, não ganhos já comprovados.

### 3.3 Aprofundamento C — três cenários operacionais

Os três ativos pertencem à fictícia Rodovia DEMO-01. Todos os indicadores representam a janela móvel de 24 horas encerrada em 02/12/2026 às 12h UTC. A fórmula de saúde e as regras estão nas seções 4 e 5.

| Evidência | CFTV-001 · normal | PMV-002 · atenção | CBX-003 · crítica |
| --- | ---: | ---: | ---: |
| Local simulado | km 12, norte | km 35, sul | km 48, norte |
| Estado atual confirmado | Operante | Degradado | Indisponível |
| Disponibilidade (%) | 99,8 | 98,0 | 90,0 |
| Alarmes únicos leves/médios/graves (24 h) | 2 / 0 / 0 | 3 / 3 / 0 | 0 / 0 / 4 |
| Qualidade funcional Q (%) | 98 | 75 | 0 |
| Cobertura da janela (%) | 100 | 100 | 100 |
| Criticidade operacional (1–5) | 3 | 4 | 5 |
| Índice de saúde | 96,32 | 73,70 | 36,00 |
| Previsão elegível | Não (histórico insuficiente) | Sim, queda de 2,925 pontos/dia | Não (falha já confirmada) |
| Prioridade relativa (0–100) | 2,21 | 37,72 | 64,00 |
| Ação | Monitorar | Programar manutenção com inspeção | Priorizar atendimento imediato |

**Cenário 1: operação normal (CFTV-001).** A câmera transmite imagens utilizáveis e registrou dois alertas leves e breves. Há uma câmera próxima com cobertura parcial, o que reduz o impacto operacional. A pequena indisponibilidade acumulada merece registro, mas não justifica mobilização urgente. A equipe deve manter o monitoramento e a manutenção preventiva vigente.

**Cenário 2: degradação (PMV-002).** O painel ainda opera, mas 75% dos testes funcionais da janela passaram, com ocorrências de módulos intermitentes. O histórico apresenta queda sustentada do IS. Há risco de mensagens incompletas, especialmente em um trecho de alto fluxo. Recomenda-se inspeção dos módulos, fonte e comunicação, reserva de peças e manutenção programada antes do cruzamento estimado do limite crítico. Se a mensagem ficar ilegível ou houver perda de função essencial, a regra de segurança prevalece sobre o modelo e exige escalonamento.

**Cenário 3: falha crítica (CBX-003).** O dispositivo não completa chamadas de teste e a falha foi confirmada pela operação. A fonte de monitoramento continua registrando o estado indisponível, portanto cobertura de dados não equivale à disponibilidade do equipamento. A disponibilidade de 90% corresponde a 144 minutos de indisponibilidade na janela; o ativo continua indisponível no instante avaliado. O trecho foi simulado sem alternativa próxima de Callbox. É necessário comunicar o CCO, ativar a contingência prevista pela operação, priorizar reparo e verificar a recuperação com teste funcional antes de encerrar a ocorrência.

**Análise própria:** a decisão não decorre do número bruto de alarmes. O PMV tem seis eventos contra quatro do Callbox, mas o último perdeu uma função essencial. Já o PMV merece ação antes da falha, pela combinação de condição degradada, tendência e contexto operacional. Essa distinção orienta o algoritmo e a arquitetura da proposta.

## 4. Frente 2 — Base técnica e organização dos dados

### 4.1 Aprofundamento A — estruturação dos registros

A proposta separa informações relativamente estáveis do cadastro de eventos históricos. Assim, alterações de localização, criticidade ou manutenção não eliminam as evidências usadas em decisões anteriores. O modelo lógico relacional, apoiado em chaves primárias e estrangeiras [7], permite consolidar fontes diferentes sem duplicar o cadastro a cada medição.

![Modelo de dados do CMA](assets/modelo-dados.png)

| Entidade | Campos principais | Finalidade |
| --- | --- | --- |
| `ativos` | `ativo_id` (PK), tipo, rodovia, km, sentido, latitude, longitude, fabricante, modelo, data_instalacao, criticidade, justificativa_criticidade | Inventário e contexto operacional |
| `observacoes` | `observacao_id` (PK), `ativo_id` (FK), inicio_utc, fim_utc, ultima_telemetria_utc, estado, falha_essencial_confirmada, disponibilidade_pct, qualidade_funcional_pct, cobertura_pct, horas_operacao_acumuladas, fonte | Série temporal de condição e cobertura |
| `alarmes` | `alarme_id` (PK), `ativo_id` (FK), ocorrido_utc, encerrado_utc, codigo, severidade, descricao, origem | Episódios únicos de falha ou alerta |
| `manutencoes` | `manutencao_id` (PK), `ativo_id` (FK), abertura_utc, fechamento_utc, tipo, descricao, status, resultado | Inspeções, reparos, histórico de intervenção |
| `diagnosticos` | `diagnostico_id` (PK), `ativo_id` e `observacao_id` (FK), avaliado_utc, IS, condição, tendência, previsão, risco_proxy, criticidade_snapshot, prioridade, ação, evidências, versão_regra | Resultado calculado e rastreável |
| `decisoes` | `decisao_id` (PK), `diagnostico_id` (FK), responsável, data_utc, ação_aprovada, justificativa | Aprovação, revisão ou rejeição humana |

PK = chave primária; FK = chave estrangeira. As cardinalidades e restrições estão no [dicionário de dados](docs/dicionario-dados.md). Os registros da base de revisão são amostras, não um dump completo do banco de produção.

**Exemplo de observação simulada (JSON):**

```json
{
  "observacao_id": "OBS-PMV-002-D6",
  "ativo_id": "PMV-002",
  "fim_utc": "2026-12-02T12:00:00Z",
  "estado": "degradado",
  "disponibilidade_pct": 98.0,
  "qualidade_funcional_pct": 75.0,
  "cobertura_pct": 100.0,
  "horas_operacao_acumuladas": 6400,
  "fonte": "simulacao"
}
```

Os alarmes associados são armazenados em tabela própria. Por exemplo, três leves e três médios geram penalidade ponderada de 12. O diagnóstico referencia os IDs de alarmes e a observação, em vez de sobrescrever os dados brutos.

**Organização e atualização:** receber registros CSV/JSON, verificar identidade e intervalo temporal, padronizar unidades e datas em UTC, eliminar duplicidade por identificador/evento de origem e inserir o histórico. O cadastro corrente pode ser atualizado com justificativa e registro de alteração. Diagnósticos históricos devem conservar o contexto usado naquele momento. Registros inválidos entram em quarentena; dados atrasados provocam recálculo versionado da janela afetada. Não converter ausência de informação em zero ou em estado normal.

**Amostras disponíveis:** [cadastro](data/ativos.csv), [observações atuais](data/observacoes.csv), [alarmes](data/alarmes.csv), [manutenções](data/manutencoes.csv), [série PMV](data/serie_pmv.csv) e [resultados esperados](data/diagnosticos_esperados.csv). As coordenadas são ilustrativas, não localizações reais de equipamentos.

### 4.2 Estruturas de dados e algoritmos

| Estrutura / algoritmo | Aplicação | Custo típico |
| --- | --- | --- |
| Dicionário (`dict`) indexado por ID | Localizar cadastro e agrupar registros | Busca média O(1) |
| Lista de observações | Percorrer, filtrar e calcular métricas por janela | Busca linear O(n) |
| Conjunto (`set`) | Detectar identificadores duplicados durante importação | Consulta média O(1) |
| Busca binária em lista temporal ordenada | Localizar início de intervalo histórico | O(log n), exige ordenação prévia |
| Ordenação por chave (`sorted`) | Classificar fila por classe de ação, prioridade e criticidade | O(n log n) no pior caso |
| Banco relacional com índices | Consulta persistente por ativo e tempo | Depende do índice, volume e plano de execução |

As estruturas nativas de Python apoiam prototipação e ordenação por múltiplas chaves [8–9]. Em SQLite, recomenda-se indexar `(ativo_id, fim_utc)` para observações e `(ativo_id, ocorrido_utc)` para alarmes, evitando varreduras completas em consultas seletivas [10]. O banco mantém a persistência; listas e dicionários são representações em memória para processamento.

**Consultas previstas:** buscar ativo por ID; filtrar por tipo, trecho e condição; recuperar observações por período; agrupar alarmes por severidade; ordenar a fila; localizar a última manutenção. Uma atualização de cadastro não deve remover registros históricos.

### 4.3 Indicadores e índice de saúde (modelo proposto v0.1)

O índice de saúde (IS) mede condição técnica em uma escala de 0 a 100, sendo 100 a melhor condição. Não inclui criticidade operacional, para permitir comparação da condição técnica sem confundir saúde e impacto.

| Símbolo | Definição e unidade |
| --- | --- |
| A | Disponibilidade funcional (%) = 100 × minutos operantes ou degradados com função básica disponível / minutos com estado conhecido. Janela de 24 h. |
| Q | Qualidade funcional (%) = 100 × verificações válidas aprovadas / verificações válidas realizadas; teste específico do tipo de ativo. |
| L, M, G | Quantidade de episódios únicos leves, médios e graves iniciados ou ainda ativos na janela de 24 h; cada episódio contado uma vez. |
| E | Penalidade de alarmes = L + 3M + 5G (pontos ponderados). |
| S | Pontuação de alarmes = max(0, 100 − 5E). |
| K | Cobertura de estados (%) = 100 × minutos com estado conhecido / 1.440 minutos esperados. |

**Fórmula:** `IS = 0,40 × A + 0,30 × S + 0,30 × Q`.

Os pesos 40/30/30 favorecem a disponibilidade e mantêm sensibilidade à qualidade e aos alarmes. São escolhas iniciais explicáveis, sem calibração empírica. Há correlação potencial entre falhas, disponibilidade e testes; a Sprint 2 deverá avaliar sensibilidade e, futuramente, calibrar os pesos por tipo de equipamento.

| Ativo | Cálculo de E | S | Substituição | IS |
| --- | --- | ---: | --- | ---: |
| CFTV-001 | 2 + 3×0 + 5×0 = 2 | 90 | 0,4×99,8 + 0,3×90 + 0,3×98 | 96,32 |
| PMV-002 | 3 + 3×3 + 5×0 = 12 | 40 | 0,4×98 + 0,3×40 + 0,3×75 | 73,70 |
| CBX-003 | 0 + 3×0 + 5×4 = 20 | 0 | 0,4×90 + 0,3×0 + 0,3×0 | 36,00 |

**Condição:** normal se IS ≥ 80; atenção se 60 ≤ IS < 80; crítica se IS < 60. Falha essencial confirmada impõe condição crítica, independentemente da pontuação. Valores são classificados antes do arredondamento de exibição.

**Qualidade e segurança:** se K < 95%, se a última telemetria esperada estiver atrasada mais de 15 min (parâmetro demonstrativo), se não houver testes válidos ou se faltar informação obrigatória, não emitir novo IS confiável: marcar `indeterminada`, sinalizar verificação de dados e mostrar o último valor com data. Uma falha essencial confirmada permanece crítica mesmo com dados incompletos. Alarmes não confirmados devem ser investigados, não tratados automaticamente como falha física.

**Indicadores complementares:** disponibilidade por tipo/trecho (minutos conhecidos agregados), cobertura, quantidade de ativos críticos, intervenções abertas, tendência em pontos/dia, tempo médio de reparo (MTTR = horas de reparo ativo / reparos encerrados com registro válido) e MTBF (horas de operação observadas / falhas funcionais reparáveis observadas, com janela e população comparáveis). MTTR/MTBF são opcionais na Sprint 2, pois a amostra não permite estimativa representativa.

### 4.4 Lógica computacional

Funções isolam validação, cálculo, classificação, previsão e priorização; laços processam cada ativo; condicionais aplicam regras com precedência explícita. O fluxograma abaixo descreve o algoritmo sem exigir código executável nesta etapa.

![Fluxograma do diagnóstico](assets/fluxograma.png)

```text
para cada ativo do cadastro:
    coletar janela de observações, alarmes e manutenções
    validar campos, cobertura, atualidade e duplicidade
    se falha essencial confirmada:
        classificar como crítica e priorizar atendimento
        calcular IS e prioridade somente se dados suficientes
    senão se dados insuficientes:
        marcar indeterminada e verificar dados
    senão:
        calcular IS e classificar condição
        avaliar elegibilidade e ajustar tendência, se possível
        calcular risco relativo e prioridade
        aplicar regras de ação
    salvar diagnóstico, evidências e versão de regras
ordenar recomendações e apresentar no painel
```

## 5. Frente 3 — Arquitetura e inteligência de decisão

### 5.1 Arquitetura proposta

![Arquitetura conceitual do CMA](assets/arquitetura.png)

| Camada | Responsabilidade |
| --- | --- |
| Aquisição | Receber arquivos simulados; futuramente, adaptadores para APIs ou telemetria autorizada |
| Qualidade e integração | Validar schema, ID, datas, unidades, completude e duplicidade; separar registros inválidos |
| Persistência | Armazenar cadastro, observações, alarmes, manutenção e diagnósticos versionados |
| Motor analítico | Calcular indicadores, detectar condição anormal e ajustar regressão por ativo |
| Motor de decisão | Combinar condição, previsão, criticidade e precedência de segurança, explicar ação |
| Apresentação e revisão | Mostrar painel, fila, histórico, localização e revisão humana |

Fluxo: fontes → ingestão/validação → banco → análise → decisão → painel → registro de decisão humana. Uma intervenção ou inspeção produz novos registros e realimenta a análise. O acesso a fontes reais deve ser autorizado, inicialmente somente leitura; o protótipo não transmitirá comandos a equipamentos. Na evolução, separar permissões de visualização e aprovação, proteger credenciais, controlar acessos e limitar dados coletados à telemetria necessária (sem imagens, placas ou áudio de usuários no MVP).

### 5.2 Aprofundamento B — análise de tendências e previsão

A regressão linear simples ajusta uma reta a pares de valores observados, minimizando a soma dos quadrados dos resíduos [11–12]. Para o CMA, pode estimar a direção e intensidade da degradação do IS ao longo do tempo.

**Variáveis:** `x` = dias desde o primeiro registro válido; `y` = IS observado em cada dia; `ŷ` = IS estimado; `a` = intercepto (IS estimado no dia zero); `b` = inclinação em pontos de IS por dia.

Modelo: `ŷ = a + b × x`

- `b = Σ[(xᵢ − x̄)(yᵢ − ȳ)] / Σ[(xᵢ − x̄)²]`
- `a = ȳ − b × x̄`
- `R² = 1 − Σ(yᵢ − ŷᵢ)² / Σ(yᵢ − ȳ)²`, quando a variância de y é positiva.

**Histórico simulado do PMV-002:** sete observações diárias válidas, sem manutenção ou alteração de regra durante o período. Os valores históricos anteriores ao dia 6 são índices simulados diretamente para exemplificar a regressão; o último é calculado a partir da telemetria e dos alarmes atuais.

| Data (2026) | x (dias) | IS observado | IS ajustado |
| --- | ---: | ---: | ---: |
| 26/11 | 0 | 91,0 | 90,875 |
| 27/11 | 1 | 88,0 | 87,950 |
| 28/11 | 2 | 85,0 | 85,025 |
| 29/11 | 3 | 82,0 | 82,100 |
| 30/11 | 4 | 79,0 | 79,175 |
| 01/12 | 5 | 76,0 | 76,250 |
| 02/12 | 6 | 73,7 | 73,325 |

Para os sete pares, x̄ = 3, ȳ ≈ 82,1, Σ(xᵢ−x̄)² = 28 e Σ[(xᵢ−x̄)(yᵢ−ȳ)] = −81,9. Logo, `b = −81,9/28 = −2,925` e `a = 90,875`.

**Resultados do ajuste:** `ŷ = 90,875 − 2,925x`; R² ≈ 0,9989. O valor estimado no dia 13 (09/12, sete dias após a última observação) é 52,85. O cruzamento de IS = 60 ocorre em `x = (60 − 90,875)/−2,925 ≈ 10,56`, aproximadamente 4,56 dias após 02/12, entre 06 e 07/12/2026. A faixa crítica, pelo modelo, começaria logo após esse cruzamento.

![Histórico e tendência do PMV-002](assets/tendencia-pmv.png)

**Interpretação:** o PMV ainda se encontra em atenção, mas a projeção aponta deterioração. A equipe pode antecipar inspeção e reservar recursos antes que o painel perca a função. O número previsto é uma extrapolação do índice de saúde, não data comprovada de falha nem probabilidade de quebra.

**Critérios iniciais de uso:** pelo menos sete pontos diários válidos consecutivos, mesma versão de regra, cobertura suficiente em cada janela, nenhum reparo relevante entre os pontos, `b ≤ −1` ponto/dia, `R² ≥ 0,70`, e horizonte máximo de sete dias. Séries constantes são tratadas sem R² interpretável e sem alerta de queda. Não utilizar previsão de um ativo já indisponível nem extrapolar indefinidamente. Limitar projeções exibidas à faixa 0–100. Se não elegível, utilizar somente condição atual. Se cruzamento projetado exceder sete dias, não apresentar data operacional de cruzamento.

**Limitações:** o modelo pode falhar em quebras abruptas, sazonalidade, dados ausentes, tendências não lineares ou alterações ambientais. R² mede ajuste histórico, não precisão futura; o valor elevado neste exemplo decorre de dados construídos com tendência quase linear. Em dados reais, avaliar resíduos, erro absoluto médio (MAE) em validação cronológica, comparar com previsão ingênua (último valor), medir falsos alertas e revisar os critérios com especialistas. Não há garantia de vida útil remanescente com sete observações.

### 5.3 Diagnóstico, criticidade, risco e priorização

A criticidade operacional `C` é registrada em escala 1–5, considerando função, redundância disponível, impacto à segurança, cobertura e contexto do trecho. A regra proposta utiliza julgamento técnico documentado: 1 = impacto mínimo e substituição imediata; 2 = impacto localizado com alternativa suficiente; 3 = impacto moderado ou alternativa parcial; 4 = impacto elevado na operação ou cobertura limitada; 5 = função essencial sem alternativa suficiente, com potencial impacto à segurança. O nível mais grave aplicável prevalece; o responsável revisa a classificação quando o contexto muda.

**Proxy de risco de degradação (F):** se houver previsão elegível, `F = max(100 − IS, 100 − IS_previsto_7d)`; caso contrário, `F = 100 − IS`. **Prioridade numérica:** `P = F × C / 5`. Ambos variam de 0 a 100; F não é probabilidade calibrada de falha. P é um índice de ordenação relativa que combina evidência de condição e consequência operacional, não uma matriz probabilística nem um SLA.

| Ativo | F | C | P | Justificativa |
| --- | ---: | ---: | ---: | --- |
| CFTV-001 | 3,68 | 3 | 2,21 | Saúde elevada e cobertura parcial alternativa |
| PMV-002 | 47,15 | 4 | 37,72 | Projeção de 52,85 eleva risco acima de 26,30 atual |
| CBX-003 | 64,00 | 5 | 64,00 | Perda de função essencial confirmada; prioridade imediata |

As regras são avaliadas em ordem, usando a primeira aplicável. A condição atual não é substituída pela previsão: um ativo saudável com tendência negativa pode receber ação preventiva.

| Precedência | Regra | Ação / classe |
| ---: | --- | --- |
| 1 | Falha essencial confirmada ou (condição crítica e C ≥ 4) | Priorizar atendimento imediato (P0) |
| 2 | Dados insuficientes, sem falha essencial confirmada | Verificar dados/inspecionar (P1 se C ≥ 4; senão P2) |
| 3 | Condição crítica restante ou P ≥ 60 | Inspecionar com urgência (P1) |
| 4 | Previsão elegível de IS < 60 em até 7 dias, ou P ≥ 30 | Programar manutenção com inspeção (P2) |
| 5 | Condição atenção ou previsão elegível de IS < 80 em 7 dias | Inspecionar (P2) |
| 6 | Demais casos | Monitorar (P3) |

Ordenar por classe (P0 primeiro), prioridade numérica decrescente, criticidade decrescente e ID crescente como desempate; valores nulos ficam por último dentro da classe. Casos com falha confirmada têm precedência operacional mesmo quando o IS é desconhecido. Classes e limiares são propostas de triagem, não prazos de atendimento contratados.

**Rastreabilidade:** salvar ID da avaliação, timestamp, IDs dos registros usados, valores de entrada, pesos/limiares, regra acionada, versão do modelo, criticidade no momento da avaliação, resultado e justificativa humana. Por exemplo: “PMV-002: IS 73,70; inclinação −2,925; projeção 52,85; C=4; regra 4 → P2”. A manutenção aprovadora pode discordar, mas deve registrar motivo sem apagar o diagnóstico original.

### 5.4 Painel operacional proposto

![Proposta de painel — não é uma aplicação funcional](assets/painel-conceitual.png)

| Visualização | Decisão apoiada |
| --- | --- |
| Cards: total de ativos, condições, cobertura | Identificar panorama e lacunas de telemetria |
| Fila de prioridade com regra, motivo e ação | Definir sequência de inspeções e reparos |
| Barras de IS por ativo/tipo | Comparar saúde técnica e localizar piores condições |
| Série temporal e regressão (observado vs. previsto) | Verificar degradação e horizonte de ação |
| Mapa por localização, com legenda e filtros | Planejar deslocamentos e identificar concentração de ocorrências |
| Detalhe do ativo: alarmes, inspeções, manutenção, evidências | Investigar causas e registrar decisão humana |

Filtros: rodovia, trecho, tipo, condição, criticidade, classe de ação e período. O painel deve mostrar o instante da última atualização, distinguir estado indeterminado e diferenciar observações de previsões. Usar rótulos e símbolos além de cores; a visualização inicial pode ser um esquema local de km/sentido caso não haja mapas disponíveis.

### 5.5 Papel da computação e da inteligência artificial

A computação integra registros, aplica algoritmos e transforma medições em indicadores reproduzíveis. Regras determinísticas executam triagem explicável; são programação convencional, não aprendizado de máquina. A regressão linear é um modelo estatístico que pode ser empregado como aprendizado supervisionado para estimar valores contínuos. É o primeiro componente de análise preditiva da proposta, escolhido pela interpretabilidade e baixo custo de implementação.

Em fases posteriores, com histórico rotulado suficiente, podem ser avaliados modelos de detecção de anomalias ou previsão multivariada. Eles devem ser comparados com a linha de base, avaliados por ativo/tipo e monitorados quanto a mudanças de distribuição. A equipe humana permanece responsável pelas intervenções; nenhuma previsão autoriza um comando automático em campo.

## 6. Plano de implementação — Sprint 2

**Objetivo:** desenvolver um MVP local que reproduza os casos simulados, calcule saúde, estime tendências, ordene ações e apresente resultados com evidências.

| Sequência | Entrega | Tecnologias propostas | Critério de aceitação |
| --- | --- | --- | --- |
| 1 | Definir schema, importar CSV e validar entradas | Python, SQLite, `csv`/pandas | IDs únicos, FKs válidas, registros inválidos separados |
| 2 | Implementar métricas e IS | Python, funções puras | Reproduzir 96,32; 73,70; 36,00 com tolerância de 0,01 |
| 3 | Implementar classificação e prioridade | Python | CFTV P3, PMV P2, CBX P0; falha essencial prevalece |
| 4 | Implementar regressão e elegibilidade | scikit-learn ou cálculo de mínimos quadrados | PMV b≈−2,925, previsão 52,85; dados insuficientes sem alerta indevido |
| 5 | Registrar diagnósticos e revisão | SQLite, Python | Entradas, versão, regra, motivo e decisões recuperáveis |
| 6 | Desenvolver painel e filtros | Streamlit, pandas, Plotly; mapa com Streamlit/PyDeck | Cards, fila, gráfico de tendência e localização; estados vazios tratados |
| 7 | Testar e documentar | pytest, Git/GitHub | Testes de limite, ausência de dados, duplicidade, ordenação e integração; execução documentada |

Python facilita o uso dos conceitos de algoritmos e funções da disciplina. SQLite reduz dependências de infraestrutura e permite consultas SQL e integridade relacional; ativar `PRAGMA foreign_keys=ON` em cada conexão [7]. Pandas auxilia importação e agrupamentos [13]; scikit-learn oferece regressão por mínimos quadrados [12]; Streamlit oferece gráficos e visualizações geográficas [14]. Para operação em escala real, reavaliar concorrência, banco, segurança, integração e arquitetura de implantação. A versão das dependências será fixada após validação do ambiente de desenvolvimento.

**Critérios de teste adicionais:** IS exatamente 60 e 80; zero alarmes; evento grave único; cobertura abaixo de 95%; telemetria atrasada; teste funcional ausente; série constante; data duplicada; manutenção no período de ajuste; ativo com IS alto mas falha essencial; empate de fila; alteração de criticidade; reprodução de diagnóstico histórico. O documento [casos de aceitação](docs/testes-aceitacao.md) detalha os resultados esperados.

**Fora do MVP:** integração real com a Motiva, acionamento de dispositivos, previsão calibrada de probabilidade de falha, SLA automático, autenticação corporativa, arquitetura distribuída e gestão integral de ordens de serviço. São possibilidades para avaliação posterior.

## 7. Conclusão

O CMA proposto transforma dados dispersos em recomendações explicáveis a partir de três dimensões: condição técnica atual, tendência de degradação e impacto operacional. Os cenários simulados demonstram por que uma fila guiada apenas por alarmes é insuficiente e como a regressão pode apoiar intervenções antecipadas. A arquitetura, o modelo de dados e as regras oferecem uma base verificável para a Sprint 2, sem confundir uma demonstração acadêmica com um sistema validado em campo.

## 8. Referências consultadas

Consultas realizadas em 02/12/2026. Os identificadores entre colchetes no texto apontam para estas fontes. Fórmulas do IS, critérios, exemplos e diagramas são elaboração própria da proposta acadêmica; as fontes não homologam esses parâmetros.

1. **Motiva.** [Serviços disponíveis na Autoban](https://rodovias.motiva.com.br/autoban/servicos/servicos-motiva/). Contexto do CCO e atendimento.
2. **Motiva.** [28 anos como eixo estratégico da mobilidade e desenvolvimento em São Paulo](https://rodovias.motiva.com.br/autoban/noticias/2026/maio/28-anos-como-eixo-estrategico-da-mobilidade-e-desenvolvimento-em/). 2026. Exemplo de infraestrutura e Callboxes.
3. **ANTT.** [Resolução nº 6.000, de 1º de dezembro de 2022](https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&cod_menu=5408&cod_modulo=161&numeroAto=00006000&orgao=DG%2FANTT%2FMI&pesquisa=true&seqAto=000&tipo=RES&valorAno=2022). Referência de sistemas operacionais em concessões federais; aplicar conforme contrato e atos pertinentes, sem pressupor incidência uniforme sobre todas as concessões.
4. **FHWA.** [TMC/EOC/FC Handbook — Processes and Operations](https://ops.fhwa.dot.gov/publications/fhwahop09003/tmc2_3.htm). Sistemas de gestão de tráfego e informação meteorológica.
5. **FHWA.** [Traffic Detector Handbook, 3rd ed., vol. I, chapter 2](https://www.fhwa.dot.gov/publications/research/operations/its/06108/02a.cfm). Tecnologias de detecção e câmeras.
6. **IBM.** [What is predictive maintenance?](https://www.ibm.com/think/topics/predictive-maintenance) e [What is maintenance scheduling?](https://www.ibm.com/think/topics/maintenance-scheduling). Estratégias e acompanhamento de condições.
7. **SQLite.** [Foreign Key Support](https://sqlite.org/foreignkeys.html). Integridade referencial.
8. **Python Software Foundation.** [Data Structures](https://docs.python.org/3/tutorial/datastructures.html). Listas, conjuntos e dicionários.
9. **Python Software Foundation.** [Sorting Techniques](https://docs.python.org/3/howto/sorting.html). Ordenação por chaves.
10. **SQLite.** [Query Planning](https://sqlite.org/queryplanner.html). Busca, índices e ordenação.
11. **NIST/SEMATECH.** [Engineering Statistics Handbook — Linear Least Squares Regression](https://www.itl.nist.gov/div898/handbook/pmd/section1/pmd141.htm). Fundamentos matemáticos.
12. **Scikit-learn.** [LinearRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html). Implementação de mínimos quadrados.
13. **pandas.** [Documentação oficial](https://pandas.pydata.org/docs/). Manipulação e análise de dados.
14. **Streamlit.** [st.map e API de visualização](https://docs.streamlit.io/develop/api-reference/charts/st.map). Apresentação geográfica e opções de gráficos.
15. **FIAP/Motiva.** Enunciado do Challenge 2026.2 fornecido nesta atividade. Fonte dos requisitos e terminologia CMA; apresentação oficial não disponibilizada à equipe de elaboração deste rascunho.

