# Dicionário de dados — CMA

Proposta lógica v0.1. Os CSVs são fixtures de revisão, não exportações da Motiva. Datas ISO 8601 em UTC; decimal com ponto; arquivos UTF-8. IDs são textos estáveis. Nenhum dado pessoal é necessário.

| Entidade/campo | Tipo | Validação e interpretação |
| --- | --- | --- |
| ativos.ativo_id | texto PK | único, obrigatório e imutável |
| ativos.tipo | enum | CFTV, PMV, SAT, SCA, CBX |
| ativos.rodovia / sentido | texto | identificador de rodovia e orientação |
| ativos.km | decimal | ≥ 0; referência linear |
| ativos.latitude / longitude | decimal ou nulo | par válido: −90 a 90 / −180 a 180; localização ilustrativa nos exemplos |
| ativos.fabricante / modelo | texto ou nulo | não inventar se desconhecido |
| ativos.data_instalacao | data ou nulo | não posterior ao cadastro |
| ativos.criticidade | inteiro | 1–5, com justificativa obrigatória |
| observacoes.observacao_id | texto PK | único |
| observacoes.ativo_id | texto FK | ativo cadastrado |
| observacoes.inicio_utc / fim_utc | timestamp | fim > início; janela diária de 24 h; único por ativo e fim na versão corrente |
| observacoes.ultima_telemetria_utc | timestamp | ≤ fim_utc; pode ser nulo se desconhecida |
| observacoes.estado | enum | operante, degradado, indisponivel, desconhecido |
| observacoes.falha_essencial_confirmada | booleano | 0/1; evidência operacional, não inferida de ausência de sinal |
| observacoes.disponibilidade_pct | decimal ou nulo | 0–100; denominador de minutos conhecidos, não imputar ausentes |
| observacoes.qualidade_funcional_pct | decimal ou nulo | 0–100; proporção de testes aprovados; sem testes, nulo |
| observacoes.cobertura_pct | decimal | 0–100; minutos conhecidos / 1440 × 100 |
| observacoes.horas_operacao_acumuladas | decimal ou nulo | ≥ 0; reinício de contador deve ser registrado |
| observacoes.fonte | texto | origem autorizada ou simulacao |
| alarmes.alarme_id | texto PK | episódio único; deduplicar por origem/ID |
| alarmes.ativo_id | texto FK | ativo existente |
| alarmes.ocorrido_utc / encerrado_utc | timestamp | encerramento ≥ início; nulo se aberto |
| alarmes.codigo / descricao / origem | texto | código de origem, descrição e procedência |
| alarmes.severidade | enum | leve, medio, grave; mapeamento versionado por tipo |
| manutencoes.manutencao_id | texto PK | único |
| manutencoes.ativo_id | texto FK | ativo existente |
| manutencoes.abertura_utc / fechamento_utc | timestamp | fechamento ≥ abertura ou nulo |
| manutencoes.tipo | enum | corretiva, preventiva, preditiva, inspecao |
| manutencoes.status | enum | aberta, em_execucao, encerrada, cancelada |
| manutencoes.descricao / resultado | texto | resultado obrigatório para encerramento |
| diagnosticos.diagnostico_id | texto PK | único; não sobrescrever avaliação anterior |
| diagnosticos.ativo_id / observacao_id | texto FK | ambos devem corresponder ao mesmo ativo |
| diagnosticos.avaliado_utc | timestamp | instante de avaliação |
| diagnosticos.is / risco_proxy / prioridade | decimal ou nulo | 0–100; sem dados suficientes, nulos |
| diagnosticos.condicao | enum | normal, atencao, critica, indeterminada |
| diagnosticos.inclinacao / r2 / previsao_7d | decimal ou nulo | pontos/dia, ajuste 0–1 quando definido e previsão limitada a 0–100 |
| diagnosticos.criticidade_snapshot | inteiro | 1–5; preservar justificativa e contexto de cadastro |
| diagnosticos.classe / acao / regra | texto | P0–P3, recomendação e identificador da regra |
| diagnosticos.evidencias / versao_regra | texto/JSON | IDs de origem, entradas, parâmetros, versão e motivo |
| decisoes.decisao_id | texto PK | único |
| decisoes.diagnostico_id | texto FK | diagnóstico existente |
| decisoes.responsavel / data_utc | texto / timestamp | identificador autorizado, data da revisão |
| decisoes.acao_aprovada / justificativa | texto | decisão e justificativa obrigatórias |

## Relações e persistência

- Um ativo pode ter zero ou muitas observações, alarmes, manutenções e diagnósticos. Cada registro depende de um ativo existente.
- Uma observação pode ter múltiplas versões de diagnóstico; um diagnóstico pode ter várias revisões humanas. As decisões são append-only.
- Índices: observações (ativo_id, fim_utc), alarmes (ativo_id, ocorrido_utc), manutenções (ativo_id, abertura_utc), diagnósticos (ativo_id, avaliado_utc). Habilitar FKs por conexão no SQLite.
- Para reimportação idempotente, comparar ID e conteúdo: duplicata idêntica não cria evento; divergência exige revisão e nova versão, sem apagar original. Para observações corrigidas, manter versão/snapshot e vínculo com a versão anterior na implementação.
- Dados históricos do PMV em `serie_pmv.csv` são índices diretamente simulados, não telemetria bruta; o ponto final coincide com o IS calculado da observação. No MVP real, a série deve ser calculada a partir de diagnósticos históricos válidos.
- O cadastro corrente não substitui contexto histórico: salvar alterações e snapshots em diagnósticos. No MVP, campos de coordenadas são demonstrativos; não utilizar como instrução de deslocamento.
