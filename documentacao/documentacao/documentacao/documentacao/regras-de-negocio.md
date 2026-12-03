# Regras de Negócio — BI Monitoramento de Swabs

## 1. Visão geral

As regras de negócio do BI de Monitoramento de Swabs foram estabelecidas considerando as características do monitoramento microbiológico industrial, a organização das bases de dados, a identificação dos pontos de coleta e a necessidade de acompanhamento dos resultados pelo Controle de Qualidade.

A solução integra registros microbiológicos, informações temporais, tipos de análises, turnos e localização física dos pontos, permitindo o acompanhamento das não conformidades por meio de indicadores analíticos e representações gráficas interativas.

A documentação contempla as regras operacionais conhecidas, os critérios de interpretação dos indicadores e os procedimentos recomendados para preservação da integridade da solução.

## 2. Objetivos das regras de negócio

- Garantir a correta interpretação dos registros microbiológicos.
- Preservar a identificação individual dos pontos.
- Padronizar a interpretação dos indicadores.
- Garantir a consistência entre as bases e o modelo analítico.
- Preservar o histórico das não conformidades.
- Diferenciar a condição microbiológica recente do histórico acumulado.
- Considerar as particularidades das frequências de monitoramento.
- Garantir a integração entre os registros e o mapeamento espacial.
- Orientar a manutenção das estruturas.
- Reduzir riscos de interpretações incorretas.
- Apoiar a continuidade operacional da solução.

## 3. Identificação dos pontos de monitoramento

### RN-001 — Identificação individual dos pontos

Cada ponto de monitoramento microbiológico possui um número de identificação.

Esse identificador permite estabelecer a correspondência entre:

- Registros de coleta.
- Resultados microbiológicos.
- Cadastro geral de pontos.
- Tabelas auxiliares setoriais.
- Representações gráficas.
- Elementos SVG.
- Indicadores analíticos.

O número do ponto constitui a principal referência para integração entre a camada de dados e o mapeamento espacial.

### RN-002 — Unicidade no cadastro geral

A tabela `Mapeamento Geral` deve possuir apenas um registro cadastral para cada número de ponto.

A existência de duplicidades nessa estrutura pode comprometer os relacionamentos e a associação dos registros microbiológicos.

A unicidade deve ser preservada durante a inclusão, alteração ou manutenção dos pontos.

### RN-003 — Repetição dos pontos na tabela fato

A repetição do número do ponto na tabela `DADOS - GERAL` é esperada.

Um mesmo ponto pode possuir diversos registros em decorrência de:

- Diferentes datas de coleta.
- Diferentes tipos de análises.
- Diferentes turnos.
- Monitoramentos periódicos.
- Novas coletas.
- Recoletas.

A repetição do identificador não caracteriza, isoladamente, duplicidade indevida.

## 4. Frequência de monitoramento

### RN-004 — Frequências específicas de coleta

Os pontos de monitoramento possuem diferentes frequências de coleta, conforme os critérios operacionais estabelecidos pelo Controle de Qualidade.

Nem todos os pontos são monitorados com a mesma periodicidade.

A frequência pode variar conforme as características do ponto, do processo e do monitoramento estabelecido.

O BI deve preservar essas diferenças durante a interpretação dos indicadores.

### RN-005 — Interpretação das quantidades absolutas

A quantidade absoluta de não conformidades deve ser interpretada considerando o volume de monitoramentos realizados.

Pontos monitorados com maior frequência podem apresentar maior quantidade de ocorrências em razão do número superior de análises.

Exemplo demonstrativo:

| Indicador | Ponto A | Ponto B |
|---|---:|---:|
| Análises realizadas | 100 | 20 |
| Não conformidades | 5 | 4 |
| Percentual de não conformidade | 5% | 20% |

Embora o Ponto A apresente maior quantidade absoluta de não conformidades, o Ponto B apresenta maior proporção de resultados não conformes.

Os valores apresentados são fictícios.

A classificação histórica existente no BI utiliza a quantidade acumulada de ocorrências, não o percentual de não conformidade.

## 5. Tipos de análises microbiológicas

### RN-006 — Múltiplas análises por ponto

Um mesmo ponto de monitoramento pode receber diferentes tipos de análises microbiológicas.

A identificação do ponto não deve ser utilizada como referência exclusiva para determinar o tipo de análise realizada.

Cada registro deve preservar a identificação da análise correspondente.

### RN-007 — Identificação das análises

Os tipos de análises devem permanecer compatíveis com os identificadores utilizados na tabela `Dim Análises`.

A consistência dessa informação permite:

- Aplicação de filtros.
- Distribuição das não conformidades.
- Análise individualizada dos resultados.
- Comparação entre tipos de análises.
- Contextualização dos registros microbiológicos.

Alterações nos identificadores devem ser avaliadas considerando os relacionamentos existentes.

### RN-008 — Independência dos resultados

Os resultados de diferentes análises realizadas em um mesmo ponto devem ser preservados individualmente.

A existência de resultado conforme em determinada análise não implica conformidade automática das demais análises associadas ao ponto.

A avaliação microbiológica deve respeitar os critérios aplicáveis a cada análise.

## 6. Classificação dos resultados

### RN-009 — Classificação proveniente da origem

A classificação dos resultados microbiológicos como conformes ou não conformes é proveniente dos registros disponibilizados nas bases de origem.

O BI utiliza essas classificações para desenvolvimento dos indicadores.

A solução não substitui a avaliação microbiológica realizada pelo Controle de Qualidade ou pelo laboratório responsável.

### RN-010 — Resultados conformes

Os registros classificados como conformes são considerados nos indicadores correspondentes.

A medida `Qtd Conforme` possui finalidade de contabilização dos resultados classificados nessa condição.

A quantidade de registros conformes não representa necessariamente a quantidade de pontos conformes.

### RN-011 — Resultados não conformes

Os registros classificados como não conformes são considerados nos indicadores de acompanhamento das ocorrências.

A medida `Qtd Não Conforme` constitui uma das principais referências para análise dessas informações.

Os registros podem ser contextualizados conforme:

- Ponto.
- Setor.
- Período.
- Tipo de análise.
- Turno.
- Localização.

### RN-012 — Ausência de classificação

A ausência de resultado ou classificação não deve ser interpretada automaticamente como conformidade.

Devem ser diferenciadas as seguintes situações:

- Resultado conforme.
- Resultado não conforme.
- Resultado não informado.
- Ausência de registro.
- Registro inconsistente.

O comportamento atual das medidas diante de valores em branco deve ser conferido diretamente nas expressões DAX.

## 7. Não conformidades e recoletas

### RN-013 — Realização de novas coletas

A identificação de resultados microbiológicos não conformes pode exigir a realização de novas coletas, conforme os procedimentos estabelecidos pelo Controle de Qualidade.

Os novos registros permitem acompanhar a evolução da condição microbiológica do ponto.

O BI auxilia na consulta e contextualização desses resultados.

### RN-014 — Preservação das ocorrências anteriores

A realização de uma recoleta com resultado conforme não elimina a não conformidade anteriormente registrada.

O histórico deve permanecer disponível para análise de recorrências e acompanhamento das condições microbiológicas.

Exemplo demonstrativo:

| Registro | Resultado |
|---|---|
| Coleta inicial | Não conforme |
| Recoleta | Conforme |

Nesse exemplo, a condição mais recente é conforme, mas a não conformidade inicial permanece contabilizada no histórico correspondente.

### RN-015 — Acompanhamento das recoletas

O acompanhamento das novas coletas deve considerar os registros associados ao ponto, ao tipo de análise e ao contexto temporal.

A existência de um resultado posterior conforme não comprova, isoladamente, o encerramento formal de uma não conformidade.

A conclusão do acompanhamento depende dos procedimentos operacionais aplicáveis.

Não está confirmada a existência de uma estrutura automatizada de vinculação individual entre cada não conformidade e sua respectiva recoleta.

### RN-016 — Registro de R.A.

O número da R.A., quando aplicável, deve permanecer associado ao registro microbiológico correspondente.

A ausência desse número não deve ser interpretada automaticamente como erro, considerando que nem todos os registros exigem sua formalização.

O BI permite consultar a informação quando disponibilizada na origem.

## 8. Turnos de monitoramento

### RN-017 — Monitoramento em diferentes turnos

Um mesmo ponto pode ser monitorado em diferentes turnos.

O turno constitui uma informação complementar para contextualização dos registros.

A identificação do turno deve permanecer compatível com a tabela `dTurno`.

### RN-018 — Interpretação das ocorrências por turno

A distribuição das não conformidades por turno deve considerar as características do monitoramento realizado.

Diferenças na quantidade de análises entre turnos podem influenciar a quantidade absoluta de ocorrências.

A identificação de maior quantidade de não conformidades em determinado turno não comprova, isoladamente, relação causal entre o turno e o resultado microbiológico.

## 9. Contextualização temporal

### RN-019 — Data de coleta

A data de coleta constitui a principal referência temporal utilizada na integração dos registros com a dimensão `Calendário`.

A informação permite:

- Segmentação por período.
- Análise mensal.
- Contextualização anual.
- Acompanhamento do histórico.
- Identificação das coletas mais recentes.

A data deve permanecer válida e compatível com o relacionamento estabelecido no modelo.

### RN-020 — Histórico disponível

As análises históricas estão limitadas aos registros disponibilizados nas bases integradas ao modelo.

No escopo originalmente documentado, não havia histórico de anos anteriores incorporado à solução.

A ausência de registros de períodos anteriores não deve ser interpretada como ausência de não conformidades nesses períodos.

A ampliação do histórico depende da disponibilização e preparação das respectivas bases.

### RN-021 — Análise mensal

A distribuição mensal das não conformidades permite acompanhar as ocorrências conforme os períodos disponíveis.

Os meses devem ser organizados cronologicamente para garantir a correta interpretação das visualizações temporais.

Categorias em branco devem ser investigadas quanto à existência de datas ausentes ou inconsistências nos relacionamentos.

### RN-022 — Contextualização anual

A medida `Qtd NC Ano` possui finalidade de acompanhamento das não conformidades no contexto anual.

O comportamento da medida em relação aos filtros mensais e anuais depende da expressão DAX implementada.

A interpretação do indicador deve considerar o período efetivamente contemplado pelo cálculo.

## 10. Classificação visual das não conformidades

### RN-023 — Classificação por quantidade acumulada

A classificação visual dos pontos utiliza a quantidade acumulada de não conformidades no contexto anual.

A medida `Cor NC Ano` é responsável pela lógica de classificação utilizada na representação gráfica.

A classificação conhecida contempla as seguintes faixas:

| Cor | Quantidade de não conformidades |
|---|---:|
| Verde | 0 |
| Amarelo | 1 a 2 |
| Laranja | 3 a 5 |
| Vermelho | 6 a 8 |
| Roxo | Faixa superior |

O limite exato de entrada na faixa roxa deve ser conferido na expressão DAX original e na legenda do relatório.

Existe uma pendência de conferência referente ao tratamento de exatamente nove não conformidades.

### RN-024 — Finalidade das cores

As cores representam faixas quantitativas de ocorrências microbiológicas.

Sua finalidade consiste em facilitar:

- Identificação visual dos pontos.
- Localização das ocorrências.
- Comparação do histórico.
- Identificação de recorrências.
- Direcionamento das investigações.
- Priorização da análise dos registros.

As cores não constituem, isoladamente, uma classificação formal de risco microbiológico.

### RN-025 — Preservação da classificação histórica

A classificação visual histórica deve permanecer independente da condição microbiológica mais recente.

Uma nova análise conforme não elimina as ocorrências anteriores.

Exemplo demonstrativo:

| Informação | Resultado |
|---|---|
| Não conformidades acumuladas | 7 |
| Classificação histórica | Vermelho |
| Última análise | Conforme |

O ponto permanece classificado na faixa vermelha em razão do histórico acumulado, mesmo apresentando resultado conforme na análise mais recente.

### RN-026 — Ausência de ocorrências e ausência de monitoramento

A ausência de não conformidades contabilizadas não deve ser confundida com ausência de monitoramento.

Devem ser diferenciadas as situações:

- Ponto monitorado sem resultados não conformes.
- Ponto sem registros no período selecionado.
- Ponto com registros incompletos.
- Ponto com falha de correspondência no modelo.

A cor verde representa zero não conformidades contabilizadas, mas não comprova, isoladamente, que todas as coletas previstas foram realizadas.

O tratamento visual de pontos sem registros deve ser conferido nas medidas existentes.

## 11. Condição microbiológica mais recente

### RN-027 — Última coleta

A medida `Última Coleta` possui finalidade de identificação da coleta mais recente associada ao contexto analisado.

A informação permite contextualizar temporalmente os registros do ponto.

A identificação da última coleta não representa, isoladamente, uma validação do cumprimento da frequência de monitoramento.

### RN-028 — Última análise

A medida `Última Análise` permite identificar a análise mais recente conforme a lógica implementada.

A interpretação deve considerar os registros disponíveis e os critérios utilizados na expressão original.

### RN-029 — Último status

A medida `Último Status` identifica a condição de conformidade da análise mais recente associada ao ponto.

O indicador deve ser interpretado separadamente do histórico acumulado.

Quando existem diferentes tipos de análises associados ao mesmo ponto, o último status não representa necessariamente a condição de todas as análises realizadas.

### RN-030 — Limitação temporal dos resultados

O último resultado registrado representa a condição identificada no monitoramento correspondente.

A informação não comprova a condição microbiológica do ponto em tempo real.

A interpretação deve considerar a data da coleta, a disponibilidade dos resultados e a atualização do modelo.

## 12. Mapeamento espacial

### RN-031 — Correspondência dos identificadores

Os identificadores utilizados nos arquivos SVG devem possuir correspondência com os valores utilizados nas tabelas auxiliares e na configuração do Synoptic Panel.

A incompatibilidade entre os identificadores pode comprometer:

- A seleção dos pontos.
- A aplicação das cores.
- A contextualização dos resultados.
- A exibição dos tooltips.
- A interação entre mapas e gráficos.

### RN-032 — Cadastro centralizado

A tabela `Mapeamento Geral` constitui a referência central para identificação dos pontos de monitoramento.

As tabelas setoriais possuem finalidade complementar e são utilizadas nas representações gráficas correspondentes.

A manutenção dessas estruturas deve preservar a consistência dos identificadores.

### RN-033 — Representações setoriais

Cada tabela auxiliar setorial disponibiliza os pontos utilizados na respectiva representação gráfica.

A inclusão ou alteração de pontos deve considerar as dependências existentes entre:

- Cadastro geral.
- Tabela setorial.
- Arquivo SVG.
- Synoptic Panel.
- Medidas DAX.
- Tooltips.
- Visualizações associadas.

### RN-034 — Localização e contexto operacional

A representação espacial identifica a localização dos pontos monitorados.

Um mesmo ponto pode estar associado a diferentes contextos operacionais, conforme as características do equipamento ou da área monitorada.

A localização física não deve ser utilizada isoladamente para estabelecer a origem ou a causa de uma não conformidade.

### RN-035 — Alterações na planta industrial

Alterações físicas na estrutura industrial podem exigir atualização das representações gráficas utilizadas no relatório.

Entre as situações relevantes estão:

- Inclusão de equipamentos.
- Alteração de equipamentos.
- Mudança de localização dos pontos.
- Inclusão de novos pontos.
- Alteração de setores.
- Modificação da estrutura física.
- Desativação de pontos.

A atualização dos registros operacionais não implica atualização automática dos arquivos SVG.

A manutenção gráfica constitui um procedimento complementar.

## 13. Inclusão e alteração dos pontos

### RN-036 — Inclusão de novos pontos

A inclusão de um novo ponto deve considerar a atualização das estruturas necessárias ao funcionamento do modelo.

O procedimento recomendado contempla:

1. Definição do número de identificação.
2. Verificação da unicidade.
3. Inclusão no cadastro geral.
4. Identificação da descrição e localização.
5. Associação à estrutura setorial.
6. Atualização da representação gráfica.
7. Configuração do identificador SVG.
8. Atualização do Synoptic Panel.
9. Conferência dos relacionamentos.
10. Validação dos indicadores e tooltips.

A inclusão do ponto exclusivamente na base de registros pode ser insuficiente para garantir sua representação no mapa.

### RN-037 — Alteração dos identificadores

Alterações no número de identificação dos pontos devem ser avaliadas considerando o impacto sobre os registros históricos.

A reutilização de um identificador para representar outro ponto pode comprometer a interpretação das informações.

Recomenda-se preservar a rastreabilidade das alterações cadastrais.

### RN-038 — Desativação de pontos

A desativação de um ponto não deve resultar automaticamente na exclusão dos registros históricos associados.

A preservação do histórico permite manter a rastreabilidade dos monitoramentos realizados.

A forma de representação dos pontos desativados deve ser definida conforme os procedimentos de manutenção adotados.

## 14. Interatividade e detalhamento

### RN-039 — Seleção dos pontos

A seleção de elementos gráficos permite contextualizar as informações relacionadas ao ponto correspondente, conforme as configurações de interação do relatório.

O funcionamento depende da consistência dos relacionamentos e dos identificadores.

### RN-040 — Tooltips personalizados

Os tooltips disponibilizam informações complementares durante a interação com os pontos.

Entre as informações apresentadas estão:

- Tipo de análise.
- Quantidade de não conformidades.
- Datas associadas aos registros.
- Total de ocorrências.
- Distribuição mensal das não conformidades.

As informações devem respeitar o contexto de filtragem estabelecido para o elemento selecionado.

### RN-041 — Navegação setorial

A navegação entre as páginas permite acessar diferentes níveis de detalhamento.

A estrutura contempla:

- Representação geral da planta industrial.
- Visão consolidada dos resultados.
- Páginas setoriais.
- Detalhamento dos pontos.
- Informações complementares.

A manutenção dos recursos de navegação deve preservar a correspondência entre os elementos gráficos e as páginas de destino.

## 15. Validações microbiológicas complementares

### RN-042 — Separação dos monitoramentos

As validações microbiológicas específicas, incluindo avaliações relacionadas aos processos de higienização e CIP, são acompanhadas em solução complementar.

O BI de Monitoramento de Swabs possui escopo direcionado ao acompanhamento dos registros de monitoramento microbiológico dos pontos.

A integração de resultados provenientes de validações específicas deve ser avaliada considerando suas características e critérios próprios.

### RN-043 — Avaliações antes e após higienização

As avaliações microbiológicas realizadas antes e após procedimentos de higienização possuem objetivos específicos.

Esses registros não devem ser incorporados indiscriminadamente aos indicadores de monitoramento de rotina sem avaliação das diferenças metodológicas.

A separação das estruturas contribui para preservar a interpretação adequada dos resultados.

## 16. Integridade das informações

### RN-044 — Consistência das bases de origem

A confiabilidade dos indicadores depende da qualidade dos registros disponibilizados nas bases de origem.

Devem ser considerados:

- Preenchimento dos campos necessários.
- Identificação correta dos pontos.
- Validade das datas.
- Identificação das análises.
- Classificação dos resultados.
- Identificação dos turnos.
- Consistência das informações de localização.
- Registro da R.A., quando aplicável.

O BI não substitui os procedimentos de conferência e validação das informações operacionais.

### RN-045 — Tratamento de duplicidades

A identificação de duplicidades deve respeitar a granularidade de cada estrutura.

A repetição do número do ponto na tabela fato não constitui motivo suficiente para exclusão de registros.

A duplicidade no cadastro geral, por outro lado, pode comprometer a unicidade necessária aos relacionamentos.

### RN-046 — Registros sem correspondência

Registros que não possuem correspondência com as dimensões devem ser investigados.

Entre as possíveis situações estão:

- Pontos não cadastrados.
- Identificadores incorretos.
- Tipos de análises não cadastrados.
- Datas incompatíveis.
- Turnos não identificados.

Essas situações podem resultar em categorias em branco ou ausência de informações nas representações gráficas.

A ocultação dessas categorias não representa correção da inconsistência.

### RN-047 — Preservação dos resultados originais

O tratamento dos dados deve preservar o significado dos resultados microbiológicos.

Alterações de classificação, substituição de valores e exclusão de registros devem respeitar os procedimentos aplicáveis.

O processo de transformação não deve converter automaticamente registros incompletos ou inválidos em resultados conformes.

## 17. Atualização das informações

### RN-048 — Dependência das fontes

A atualização do BI depende da disponibilidade das bases de dados integradas ao Power Query.

Alterações nas permissões, credenciais ou estruturas das planilhas podem comprometer a atualização do modelo.

### RN-049 — Atualização do modelo semântico

A alteração dos registros no Google Planilhas não implica disponibilização imediata das informações no relatório.

A apresentação dos dados atualizados depende da execução bem-sucedida da atualização do modelo semântico.

### RN-050 — Validação da atualização

A conclusão bem-sucedida da atualização não comprova, isoladamente, a integridade das informações.

Também devem ser considerados:

- Qualidade do preenchimento das bases.
- Correspondência dos identificadores.
- Preservação dos registros válidos.
- Funcionamento dos relacionamentos.
- Consistência dos indicadores.
- Funcionamento das representações gráficas.

O histórico de atualização do Power BI Service deve ser utilizado como recurso de acompanhamento técnico.

## 18. Interpretação dos indicadores

A interpretação dos resultados deve considerar as características das informações disponíveis.

| Indicador | Interpretação adequada |
|---|---|
| Quantidade de conformes | Total de registros classificados como conformes. |
| Quantidade de não conformes | Total de registros classificados como não conformes. |
| Não conformidades anuais | Histórico acumulado no contexto anual da medida. |
| Cor do ponto | Faixa quantitativa de ocorrências históricas. |
| Última coleta | Referência temporal da coleta mais recente. |
| Última análise | Informação da análise mais recente conforme a lógica implementada. |
| Último status | Classificação da análise mais recente. |
| Não conformidades por setor | Distribuição das ocorrências associadas ao setor. |
| Não conformidades por análise | Distribuição das ocorrências conforme o tipo de análise. |
| Não conformidades por mês | Distribuição temporal das ocorrências. |

Os indicadores constituem recursos de apoio à análise e não substituem a avaliação técnica microbiológica.

## 19. Matriz consolidada das regras de negócio

| Código | Regra | Categoria |
|---|---|---|
| RN-001 | Identificação individual dos pontos | Cadastro |
| RN-002 | Unicidade no cadastro geral | Integridade |
| RN-003 | Repetição dos pontos na tabela fato | Granularidade |
| RN-004 | Frequências específicas de coleta | Monitoramento |
| RN-005 | Interpretação das quantidades absolutas | Indicadores |
| RN-006 | Múltiplas análises por ponto | Monitoramento |
| RN-007 | Identificação das análises | Cadastro |
| RN-008 | Independência dos resultados | Microbiologia |
| RN-009 | Classificação proveniente da origem | Conformidade |
| RN-010 | Resultados conformes | Indicadores |
| RN-011 | Resultados não conformes | Indicadores |
| RN-012 | Ausência de classificação | Integridade |
| RN-013 | Realização de novas coletas | Monitoramento |
| RN-014 | Preservação das ocorrências anteriores | Histórico |
| RN-015 | Acompanhamento das recoletas | Monitoramento |
| RN-016 | Registro de R.A. | Rastreabilidade |
| RN-017 | Monitoramento em diferentes turnos | Monitoramento |
| RN-018 | Interpretação das ocorrências por turno | Indicadores |
| RN-019 | Data de coleta | Temporal |
| RN-020 | Histórico disponível | Temporal |
| RN-021 | Análise mensal | Temporal |
| RN-022 | Contextualização anual | Temporal |
| RN-023 | Classificação por quantidade acumulada | Mapeamento |
| RN-024 | Finalidade das cores | Visualização |
| RN-025 | Preservação da classificação histórica | Histórico |
| RN-026 | Ausência de ocorrências e de monitoramento | Integridade |
| RN-027 | Última coleta | Temporal |
| RN-028 | Última análise | Temporal |
| RN-029 | Último status | Conformidade |
| RN-030 | Limitação temporal dos resultados | Interpretação |
| RN-031 | Correspondência dos identificadores | Mapeamento |
| RN-032 | Cadastro centralizado | Modelagem |
| RN-033 | Representações setoriais | Mapeamento |
| RN-034 | Localização e contexto operacional | Mapeamento |
| RN-035 | Alterações na planta industrial | Manutenção |
| RN-036 | Inclusão de novos pontos | Manutenção |
| RN-037 | Alteração dos identificadores | Rastreabilidade |
| RN-038 | Desativação de pontos | Histórico |
| RN-039 | Seleção dos pontos | Interatividade |
| RN-040 | Tooltips personalizados | Visualização |
| RN-041 | Navegação setorial | Visualização |
| RN-042 | Separação dos monitoramentos | Escopo |
| RN-043 | Avaliações antes e após higienização | Escopo |
| RN-044 | Consistência das bases de origem | Integridade |
| RN-045 | Tratamento de duplicidades | Integridade |
| RN-046 | Registros sem correspondência | Integridade |
| RN-047 | Preservação dos resultados originais | Integridade |
| RN-048 | Dependência das fontes | Atualização |
| RN-049 | Atualização do modelo semântico | Atualização |
| RN-050 | Validação da atualização | Governança |

A numeração foi estabelecida para facilitar a documentação, a rastreabilidade e a manutenção.

A matriz reúne regras operacionais conhecidas, critérios de interpretação e controles recomendados. Não representa cinquenta validações automatizadas implementadas no modelo.

## 20. Riscos operacionais e analíticos

| Risco | Consequência potencial |
|---|---|
| Identificação incorreta do ponto | Associação dos resultados à localização incorreta. |
| Classificação incorreta na origem | Indicadores de conformidade inconsistentes. |
| Exclusão de registros históricos | Perda de rastreabilidade. |
| Remoção indevida de duplicidades | Subestimação das ocorrências. |
| Duplicidade cadastral | Comprometimento dos relacionamentos. |
| Datas inválidas | Análises temporais inconsistentes. |
| Comparação sem considerar a frequência | Interpretação inadequada das ocorrências. |
| Confusão entre histórico e último status | Avaliação incorreta da condição microbiológica. |
| Divergência entre medida e legenda | Classificação visual inadequada. |
| Identificadores SVG incompatíveis | Falha na integração espacial. |
| Alteração física sem atualização gráfica | Representação desatualizada da planta. |
| Ausência de registros interpretada como conformidade | Conclusão microbiológica indevida. |
| Falha nas credenciais | Interrupção da atualização. |
| Falha na atualização do modelo | Disponibilização de informações desatualizadas. |
| Alteração das estruturas de origem | Comprometimento das consultas. |

## 21. Procedimentos recomendados de manutenção

A manutenção da solução deve considerar as regras operacionais e as dependências técnicas documentadas.

Antes de realizar alterações, recomenda-se:

1. Identificar a finalidade da alteração.
2. Avaliar as regras de negócio relacionadas.
3. Conferir os registros de origem.
4. Verificar os impactos nas consultas.
5. Conferir as tabelas dimensionais.
6. Avaliar os relacionamentos.
7. Identificar as medidas dependentes.
8. Conferir os identificadores gráficos.
9. Validar as representações setoriais.
10. Comparar os resultados anteriores e posteriores.
11. Testar os filtros e tooltips.
12. Verificar a atualização do modelo.
13. Registrar as alterações realizadas.

Alterações nos critérios microbiológicos devem ser previamente avaliadas pelos responsáveis técnicos competentes.

## 22. Possíveis melhorias futuras

- Desenvolvimento de indicadores proporcionais de não conformidade.
- Monitoramento automatizado das frequências de coleta.
- Identificação de pontos sem monitoramento no período.
- Desenvolvimento de indicadores de cobertura.
- Vinculação estruturada entre não conformidades e recoletas.
- Identificação de recoletas pendentes.
- Monitoramento automatizado das recorrências.
- Desenvolvimento de análises de Pareto.
- Ampliação do histórico temporal.
- Controle de alterações cadastrais.
- Versionamento das plantas industriais.
- Monitoramento da integridade dos identificadores.
- Desenvolvimento de alertas de inconsistências.
- Monitoramento automatizado das atualizações.
- Desenvolvimento de indicadores de qualidade dos dados.
- Formalização de um dicionário de regras de negócio.

As melhorias apresentadas constituem possibilidades de evolução e não representam necessariamente funcionalidades implementadas.

## 23. Confidencialidade

As regras documentadas apresentam os princípios técnicos e operacionais utilizados na estruturação do BI de Monitoramento de Swabs.

Os critérios microbiológicos específicos, procedimentos internos, resultados laboratoriais, frequências individuais de monitoramento, identificadores corporativos, registros de não conformidades e plantas industriais devem permanecer protegidos.

A disponibilização pública de informações operacionais depende da autorização aplicável.

A documentação possui finalidade técnica, demonstrativa e de transferência de conhecimento, não substituindo os procedimentos oficiais de monitoramento microbiológico da organização.
