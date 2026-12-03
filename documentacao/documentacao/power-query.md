# Power Query — BI Monitoramento de Swabs

## 1. Visão geral

A etapa de extração, tratamento e transformação dos dados do BI de Monitoramento de Swabs foi desenvolvida utilizando Power Query, integrado ao Microsoft Power BI.

O processo tem como finalidade transformar os registros operacionais de monitoramento microbiológico em estruturas adequadas para análise, modelagem dimensional e integração com o mapeamento espacial da planta industrial.

O tratamento dos dados constitui uma etapa fundamental para garantir a consistência das informações utilizadas nos indicadores, relacionamentos, medidas DAX e representações gráficas interativas.

## 2. Objetivos

- Integrar as bases de monitoramento microbiológico.
- Automatizar a extração das informações.
- Padronizar os registros provenientes das fontes.
- Adequar os tipos de dados.
- Tratar erros e inconsistências.
- Organizar os registros para utilização analítica.
- Preparar as tabelas dimensionais.
- Preparar as tabelas auxiliares de mapeamento.
- Garantir a compatibilidade dos identificadores.
- Facilitar a atualização periódica das informações.
- Reduzir a necessidade de tratamentos manuais.
- Apoiar a manutenção do modelo semântico.

## 3. Arquitetura do processo ETL

O processo ETL contempla as etapas de extração, transformação e carregamento das informações.

| Etapa | Descrição |
|---|---|
| Extract — Extração | Conexão com as bases de dados disponibilizadas em Google Planilhas. |
| Transform — Transformação | Limpeza, padronização, tratamento e organização das informações. |
| Load — Carregamento | Disponibilização das tabelas tratadas no modelo semântico do Power BI. |

### Fluxo de processamento

```text
Bases de monitoramento microbiológico
                |
                v
Google Planilhas / Google Drive
                |
                v
Conexão com Power Query
                |
                v
Extração dos registros
                |
                v
Limpeza e transformação
                |
                v
Padronização dos identificadores
                |
                v
Preparação das tabelas
                |
                v
Modelo dimensional
                |
                v
Medidas DAX
                |
                v
Power BI Desktop
                |
                v
Power BI Service
```

A preparação gráfica das plantas industriais constitui um processo complementar, documentado separadamente no arquivo `mapeamento-espacial.md`.

## 4. Fontes de dados

As bases utilizadas no projeto são disponibilizadas em Google Planilhas, permitindo a integração com o Power BI e a atualização periódica das informações.

Os registros contemplam informações relacionadas a:

- Número do ponto de coleta.
- Descrição do ponto.
- Data da coleta.
- Tipo de análise microbiológica.
- Resultado da análise.
- Classificação de conformidade.
- Turno.
- Localização.
- Equipamento ou área monitorada.
- Número da R.A., quando aplicável.
- Informações complementares do monitoramento.

As estruturas auxiliares também disponibilizam informações necessárias à identificação dos pontos e à integração com as representações gráficas.

## 5. Conexão com Google Planilhas

A utilização do Google Planilhas como fonte de dados permite centralizar os registros operacionais em ambiente compartilhado.

A conexão estabelecida no Power Query possibilita a extração das informações sem necessidade de importação manual dos arquivos a cada atualização.

Entre os benefícios dessa arquitetura estão:

- Centralização das fontes.
- Disponibilidade compartilhada das informações.
- Redução da dependência de arquivos locais.
- Possibilidade de atualização programada.
- Reutilização das etapas de transformação.
- Facilidade de manutenção das consultas.
- Integração com o Power BI Service.

O funcionamento da conexão depende da disponibilidade das planilhas, da validade das credenciais e das permissões concedidas à conta utilizada.

## 6. Organização das consultas

As consultas foram organizadas considerando as diferentes finalidades das estruturas utilizadas no modelo.

| Estrutura | Finalidade |
|---|---|
| DADOS - GERAL | Disponibilização dos registros de monitoramento microbiológico. |
| Dim Análises | Identificação dos tipos de análises microbiológicas. |
| dTurno | Contextualização dos turnos. |
| Mapeamento Geral | Centralização do cadastro dos pontos. |
| Tabelas setoriais | Preparação das estruturas utilizadas nos mapas individuais. |
| Estruturas auxiliares | Apoio à organização e integração das informações. |

A dimensão Calendário integra o modelo semântico e permite contextualizar temporalmente os registros.

A documentação não pressupõe que todas as dimensões tenham sido criadas exclusivamente no Power Query.

## 7. Adequação dos tipos de dados

A definição dos tipos de dados constitui uma das etapas necessárias para o funcionamento das consultas e dos relacionamentos.

A tipagem deve considerar a finalidade de cada informação.

| Campo | Tipo esperado |
|---|---|
| Número do ponto | Tipo compatível com o cadastro de pontos. |
| Descrição do ponto | Texto. |
| Data da coleta | Data. |
| Tipo de análise | Texto ou identificador correspondente. |
| Resultado | Conforme o formato da informação de origem. |
| Classificação de conformidade | Texto. |
| Turno | Tipo compatível com a dimensão de turnos. |
| Localização | Texto. |
| Número da R.A. | Tipo compatível com o identificador de origem. |

Os tipos apresentados representam as características esperadas dos campos.

A configuração física de cada coluna deve ser conferida diretamente nas consultas.

A incompatibilidade entre os tipos de dados pode comprometer os relacionamentos, as medidas e a distribuição dos resultados.

## 8. Remoção de linhas desnecessárias

As bases operacionais podem apresentar linhas que não correspondem a registros efetivos de monitoramento.

A etapa de tratamento contempla a remoção de linhas desnecessárias, considerando a estrutura e a finalidade das informações.

Entre as situações que devem ser avaliadas estão:

- Linhas totalmente vazias.
- Linhas auxiliares.
- Registros utilizados exclusivamente para organização visual.
- Informações que não pertencem à estrutura analítica.
- Registros incompatíveis com os critérios definidos para a consulta.

A remoção deve preservar os registros válidos de monitoramento.

Registros parcialmente preenchidos não devem ser excluídos indiscriminadamente, considerando a possibilidade de perda de informações operacionais relevantes.

## 9. Remoção de colunas desnecessárias

A seleção das colunas utilizadas no modelo busca preservar as informações necessárias ao funcionamento da solução.

A remoção de campos desnecessários contribui para:

- Organização das consultas.
- Redução da complexidade das tabelas.
- Melhoria da legibilidade.
- Redução do volume de informações carregadas.
- Facilitação da manutenção.
- Organização das dependências.

Antes da exclusão de uma coluna, devem ser avaliadas suas possíveis dependências com:

- Etapas posteriores do Power Query.
- Relacionamentos.
- Medidas DAX.
- Colunas calculadas.
- Segmentações.
- Visualizações.
- Tooltips.
- Identificadores utilizados no mapeamento espacial.

## 10. Tratamento de valores nulos

A existência de valores nulos deve ser considerada durante a transformação dos registros.

As informações ausentes podem decorrer de características das bases operacionais, campos não preenchidos ou inconsistências nas informações de origem.

O tratamento deve respeitar a finalidade de cada campo.

Entre as situações relevantes estão:

- Ausência do número do ponto.
- Ausência da data de coleta.
- Ausência do resultado microbiológico.
- Ausência da classificação de conformidade.
- Ausência do tipo de análise.
- Ausência da identificação do turno.
- Ausência de informações de localização.
- Ausência do número da R.A.

A ausência do número da R.A. pode ser válida quando o registro não exige sua formalização.

Valores nulos não devem ser automaticamente interpretados como resultados conformes ou ausência de não conformidades.

## 11. Tratamento de erros

O Power Query contempla procedimentos destinados ao tratamento de erros identificados durante a extração e transformação das informações.

Entre as possíveis origens dos erros estão:

- Incompatibilidade de tipos de dados.
- Datas inválidas.
- Erros provenientes de fórmulas das planilhas.
- Alterações na estrutura das fontes.
- Valores incompatíveis com as transformações.
- Campos inexistentes.
- Alterações nos nomes das colunas.
- Inconsistências nos identificadores.

O tratamento deve considerar a origem e o impacto do erro.

A remoção ou substituição de valores deve ser avaliada de maneira criteriosa, evitando que inconsistências sejam ocultadas ou interpretadas como informações válidas.

## 12. Tratamento de duplicidades

O tratamento de duplicidades foi considerado durante a preparação das estruturas analíticas.

A identificação de registros duplicados deve respeitar a granularidade de cada tabela.

### 12.1. Tabela fato

Na tabela `DADOS - GERAL`, a repetição do número do ponto é esperada.

Um mesmo ponto pode possuir:

- Diferentes datas de coleta.
- Diferentes análises microbiológicas.
- Diferentes resultados.
- Registros em diferentes turnos.
- Novas coletas.
- Recoletas.

A remoção de duplicidades não deve utilizar exclusivamente o número do ponto como critério.

A identificação de registros efetivamente duplicados deve considerar as informações que caracterizam cada ocorrência.

### 12.2. Cadastro geral de pontos

Na tabela `Mapeamento Geral`, o número do ponto constitui um identificador único.

A existência de identificadores duplicados nessa estrutura pode comprometer os relacionamentos com a tabela fato e as tabelas auxiliares.

### 12.3. Tabelas auxiliares

As tabelas setoriais devem preservar a granularidade necessária ao funcionamento das respectivas representações gráficas.

A existência de duplicidades deve ser avaliada considerando os relacionamentos e os campos utilizados no Synoptic Panel.

## 13. Tratamento das datas

O tratamento dos campos temporais permite a integração dos registros com a dimensão Calendário.

A preparação das datas deve considerar:

- Conversão para tipos compatíveis.
- Identificação de valores inválidos.
- Tratamento de valores ausentes.
- Compatibilidade com os relacionamentos.
- Preservação da data efetiva da coleta.

A data da coleta constitui a principal referência temporal utilizada na modelagem.

A correta preparação desse campo permite:

- Segmentação por período.
- Análise mensal.
- Contextualização anual.
- Identificação das coletas mais recentes.
- Acompanhamento do histórico.
- Desenvolvimento de indicadores temporais.

Registros com datas ausentes ou incompatíveis podem gerar categorias em branco ou deixar de ser contemplados em determinadas análises temporais.

## 14. Padronização das informações

A padronização busca garantir a consistência dos campos utilizados nas consultas, relacionamentos e visualizações.

Devem ser considerados:

- Identificadores dos pontos.
- Descrições dos pontos.
- Identificação dos tipos de análises.
- Identificação dos turnos.
- Classificações de conformidade.
- Informações de localização.
- Identificadores utilizados nas tabelas auxiliares.

Diferenças de representação entre as fontes podem comprometer a associação dos registros às dimensões.

A padronização deve preservar o significado das informações originais.

## 15. Desenvolvimento de colunas condicionais

As colunas condicionais foram utilizadas como recurso complementar durante a transformação dos dados.

Sua finalidade consiste em organizar ou derivar informações conforme critérios estabelecidos durante o desenvolvimento das consultas.

Entre suas possíveis aplicações estão:

- Organização de classificações.
- Padronização de informações.
- Tratamento de situações específicas.
- Adequação de campos para utilização analítica.
- Preparação de informações complementares.

A lógica das condições deve respeitar as regras de negócio aplicáveis ao monitoramento microbiológico.

A classificação original dos resultados deve ser preservada conforme os registros de origem.

A existência de uma coluna condicional não implica a realização de uma nova avaliação microbiológica pelo Power Query.

As expressões e condições específicas devem ser consultadas diretamente nas consultas existentes.

## 16. Preparação da tabela DADOS - GERAL

A tabela `DADOS - GERAL` constitui a principal estrutura analítica do projeto.

Sua preparação busca disponibilizar os registros de monitoramento microbiológico em formato adequado para integração com as dimensões.

O tratamento contempla procedimentos relacionados à:

- Organização dos registros.
- Adequação dos tipos de dados.
- Tratamento de erros.
- Tratamento de valores nulos.
- Remoção de informações desnecessárias.
- Tratamento de duplicidades.
- Preparação dos campos de relacionamento.
- Organização das informações utilizadas nos indicadores.

A granularidade da tabela deve preservar os registros individuais de monitoramento.

A tabela tratada constitui a principal referência para desenvolvimento das medidas DAX relacionadas à conformidade e às não conformidades.

## 17. Preparação das dimensões analíticas

As dimensões analíticas permitem contextualizar os registros microbiológicos conforme diferentes critérios.

### 17.1. Dim Análises

A dimensão permite organizar os tipos de análises microbiológicas existentes no modelo.

Sua estrutura deve preservar a unicidade dos identificadores utilizados nos relacionamentos.

A consistência dessa dimensão permite a correta distribuição dos resultados por tipo de análise.

### 17.2. dTurno

A dimensão permite contextualizar os registros conforme os turnos de coleta.

A identificação dos turnos deve permanecer compatível com os registros existentes na tabela fato.

### 17.3. Calendário

A dimensão Calendário permite a organização temporal das informações.

Independentemente de sua forma de criação, a estrutura depende da correta preparação das datas existentes na tabela fato.

A integração entre essas estruturas permite a aplicação de filtros e o desenvolvimento de indicadores temporais.

## 18. Preparação da tabela Mapeamento Geral

A tabela `Mapeamento Geral` centraliza o cadastro dos pontos de monitoramento microbiológico.

Cada ponto possui um identificador individual, utilizado na integração entre os registros operacionais e o mapeamento espacial.

A preparação dessa estrutura deve considerar:

- Unicidade dos números dos pontos.
- Consistência das descrições.
- Identificação da localização.
- Compatibilidade com os registros da tabela fato.
- Compatibilidade com as tabelas setoriais.
- Preservação dos identificadores utilizados no mapeamento.

A tabela constitui um elemento central da arquitetura, permitindo a integração entre a camada analítica e a camada gráfica.

Alterações em seus identificadores podem comprometer simultaneamente os relacionamentos e o funcionamento dos mapas.

## 19. Preparação das tabelas auxiliares setoriais

As tabelas auxiliares foram desenvolvidas para atender às necessidades específicas das representações gráficas dos setores industriais.

Cada estrutura disponibiliza os pontos associados à respectiva página do relatório.

Sua preparação permite:

- Organizar os pontos por representação gráfica.
- Individualizar os setores.
- Integrar os identificadores utilizados nos arquivos SVG.
- Contextualizar os registros microbiológicos.
- Apoiar a configuração do Synoptic Panel.
- Facilitar a manutenção dos mapas.

As tabelas auxiliares não substituem a tabela fato nem o cadastro geral dos pontos.

Sua finalidade está associada à integração espacial e à contextualização das visualizações.

## 20. Integração entre Power Query e mapeamento espacial

A integração espacial depende da compatibilidade entre os dados preparados no Power Query e os elementos gráficos desenvolvidos para o Synoptic Panel.

```text
Registros microbiológicos
           |
           v
Power Query
           |
           v
DADOS - GERAL
           |
           v
Mapeamento Geral
           |
           v
Tabelas auxiliares setoriais
           |
           v
Correspondência dos identificadores
           |
           v
Synoptic Panel
```

A representação apresenta as dependências conceituais entre os componentes da solução, não a direção física dos relacionamentos.

O Power Query é responsável pela preparação das estruturas de dados.

A criação, edição e configuração dos arquivos SVG ocorre em uma etapa gráfica independente.

## 21. Preparação gráfica complementar

A preparação das plantas industriais utiliza ferramentas externas ao Power Query.

O processo contempla:

- Visualização dos arquivos DWG.
- Utilização do ZWCAD e Autodesk DWG TrueView.
- Exportação das plantas em PDF.
- Conversão para JPG.
- Preparação gráfica no Figma.
- Posicionamento dos pontos de coleta.
- Exportação em SVG.
- Edição manual do código SVG/XML.
- Configuração dos elementos interativos.
- Integração com o Synoptic Panel.

Embora essa etapa não faça parte do processo ETL, seu funcionamento depende da consistência dos identificadores disponibilizados pelas tabelas do modelo.

A documentação detalhada desse processo encontra-se no arquivo `mapeamento-espacial.md`.

## 22. Carregamento das informações

Após a execução das etapas de transformação, as tabelas destinadas ao modelo são disponibilizadas no Power BI.

O carregamento permite:

- Estabelecimento dos relacionamentos.
- Organização da estrutura dimensional.
- Desenvolvimento de medidas DAX.
- Aplicação de filtros.
- Construção das visualizações.
- Integração com os mapas.
- Desenvolvimento de tooltips.
- Publicação do relatório.

A alteração das etapas de transformação pode modificar as estruturas carregadas e impactar os componentes dependentes.

Por esse motivo, mudanças nas consultas devem ser avaliadas considerando toda a arquitetura do projeto.

## 23. Gerenciamento das credenciais

A conexão com as bases disponibilizadas em Google Planilhas depende de credenciais válidas e permissões adequadas.

O gerenciamento das credenciais deve considerar:

- Conta utilizada na conexão.
- Permissão de acesso às planilhas.
- Disponibilidade dos documentos.
- Validade da autenticação.
- Configuração da conexão no Power BI Desktop.
- Configuração da conexão no Power BI Service.

Alterações nas senhas, permissões ou contas utilizadas podem comprometer a atualização das informações.

A retirada do acesso às bases também pode impedir a manutenção das consultas e a investigação de falhas.

## 24. Atualização programada

O Power BI Service permite a configuração de atualizações programadas do modelo semântico.

A atualização executa novamente as consultas e as etapas de transformação configuradas no Power Query.

O processo depende da disponibilidade das fontes e do funcionamento das conexões.

```text
Atualização dos registros na origem
                |
                v
Google Planilhas
                |
                v
Atualização do modelo semântico
                |
                v
Execução das consultas
                |
                v
Aplicação das transformações
                |
                v
Disponibilização dos dados atualizados
```

A atualização das informações na planilha de origem não implica atualização imediata do modelo semântico.

A disponibilização dos novos registros depende da conclusão bem-sucedida da atualização no Power BI Service.

## 25. Monitoramento das atualizações

O acompanhamento das atualizações deve considerar o histórico de execução disponibilizado pelo Power BI Service.

Entre os pontos relevantes estão:

- Data e horário da última atualização.
- Status da execução.
- Existência de falhas.
- Mensagens de erro.
- Disponibilidade das fontes.
- Validade das credenciais.
- Compatibilidade das estruturas.
- Funcionamento das consultas.

Uma atualização bem-sucedida não comprova, isoladamente, a integridade dos dados operacionais.

As informações apresentadas também dependem da qualidade do preenchimento das bases.

## 26. Correção de falhas de atualização

A investigação de falhas deve considerar as diferentes etapas da arquitetura.

| Situação | Procedimento recomendado |
|---|---|
| Credenciais inválidas | Verificar e reautenticar a conexão. |
| Permissão removida | Solicitar a regularização do acesso. |
| Fonte indisponível | Verificar a disponibilidade da planilha. |
| Coluna inexistente | Conferir alterações na estrutura da origem. |
| Erro de conversão | Identificar os valores incompatíveis. |
| Cabeçalho alterado | Verificar as etapas dependentes da consulta. |
| Relacionamento comprometido | Conferir tipos de dados e unicidade das chaves. |
| Dados desatualizados | Verificar o histórico de atualização. |
| Ponto sem correspondência | Conferir o cadastro geral e os identificadores. |

Falhas de autenticação relacionadas à conexão com serviços Google podem exigir a renovação das credenciais utilizadas pelo Power BI Service.

A correção deve ser realizada considerando a mensagem específica apresentada durante a execução.

## 27. Integridade dos dados

A integridade das informações depende da consistência entre as fontes, as consultas e as estruturas do modelo.

Devem ser considerados:

- Validade das datas.
- Existência dos identificadores dos pontos.
- Unicidade das chaves dimensionais.
- Correspondência dos tipos de análises.
- Correspondência dos turnos.
- Consistência das classificações.
- Preservação dos registros válidos.
- Compatibilidade dos identificadores gráficos.
- Disponibilidade das informações necessárias.

A existência de categorias em branco nas visualizações pode indicar ausência de informações, inconsistências nos identificadores ou falhas de correspondência entre tabelas.

Essas situações devem ser investigadas antes da aplicação de filtros destinados exclusivamente à ocultação dos registros.

## 28. Validação das transformações

A manutenção das consultas deve contemplar procedimentos de conferência dos resultados.

Entre as verificações recomendadas estão:

- Comparação do volume de registros entre origem e destino.
- Conferência dos registros removidos.
- Verificação dos tipos de dados.
- Identificação de erros remanescentes.
- Conferência dos valores nulos.
- Validação das chaves dimensionais.
- Verificação dos pontos sem correspondência.
- Conferência das classificações de conformidade.
- Comparação dos resultados microbiológicos.
- Verificação da integração com as tabelas setoriais.
- Conferência dos indicadores apresentados.

A validação deve considerar tanto as informações carregadas quanto os resultados exibidos no relatório.

## 29. Responsabilidades das camadas

| Camada | Responsabilidade |
|---|---|
| Google Planilhas | Armazenamento e manutenção dos registros operacionais. |
| Power Query | Extração, tratamento e preparação das informações. |
| Modelo dimensional | Organização das tabelas e relacionamentos. |
| DAX | Desenvolvimento dos cálculos e indicadores. |
| Figma e SVG/XML | Preparação dos elementos gráficos. |
| Synoptic Panel | Integração visual dos dados ao mapeamento espacial. |
| Power BI Desktop | Desenvolvimento e configuração do relatório. |
| Power BI Service | Publicação, disponibilização e atualização do modelo. |

A separação das responsabilidades facilita a identificação da origem de inconsistências e falhas.

Problemas relacionados ao preenchimento das bases não devem ser automaticamente atribuídos às medidas DAX ou às visualizações.

Da mesma forma, problemas de associação gráfica podem decorrer de incompatibilidades nos identificadores, mesmo quando os registros microbiológicos estão corretos.

## 30. Riscos e pontos de atenção

| Risco | Consequência potencial |
|---|---|
| Alteração dos cabeçalhos | Falha nas etapas de transformação. |
| Alteração dos tipos de dados | Erros nas consultas e relacionamentos. |
| Exclusão de colunas | Comprometimento das estruturas dependentes. |
| Remoção indevida de duplicidades | Perda de registros microbiológicos válidos. |
| Substituição inadequada de valores nulos | Interpretação incorreta dos resultados. |
| Alteração dos números dos pontos | Comprometimento da integração espacial. |
| Duplicidade no cadastro geral | Falha nos relacionamentos dimensionais. |
| Ausência de correspondência dimensional | Categorias em branco ou indicadores incompletos. |
| Alteração das credenciais | Falha de atualização. |
| Retirada das permissões | Indisponibilidade das fontes. |
| Falha na atualização programada | Disponibilização de informações desatualizadas. |
| Alteração das tabelas setoriais | Comprometimento do funcionamento dos mapas. |

## 31. Procedimentos de manutenção

Antes de realizar alterações nas consultas, recomenda-se:

1. Identificar a origem da informação.
2. Verificar as etapas de transformação existentes.
3. Avaliar as dependências entre consultas.
4. Conferir os campos utilizados nos relacionamentos.
5. Identificar as medidas e visualizações dependentes.
6. Realizar a alteração necessária.
7. Verificar a existência de erros.
8. Conferir os registros resultantes.
9. Validar os relacionamentos.
10. Conferir os indicadores.
11. Testar os mapas e tooltips.
12. Verificar o funcionamento da atualização.
13. Registrar as alterações realizadas.

A manutenção deve preservar a continuidade operacional e a confiabilidade das informações.

## 32. Diferenciais técnicos

- Integração com fontes de dados em nuvem.
- Desenvolvimento de processos ETL.
- Preparação de estruturas dimensionais.
- Tratamento de diferentes tipos de inconsistências.
- Organização dos registros microbiológicos.
- Preservação da granularidade analítica.
- Preparação de tabelas auxiliares setoriais.
- Integração entre dados e elementos gráficos.
- Utilização de identificadores para mapeamento espacial.
- Configuração de atualizações programadas.
- Gerenciamento de credenciais.
- Investigação de falhas de atualização.
- Aplicação de tratamento de dados ao Controle de Qualidade Industrial.

## 33. Possíveis melhorias futuras

- Desenvolvimento de um dicionário de dados.
- Documentação das expressões originais em linguagem M.
- Desenvolvimento de consultas específicas para identificação de inconsistências.
- Monitoramento automatizado de registros incompletos.
- Identificação de pontos sem correspondência dimensional.
- Validação automatizada dos identificadores.
- Monitoramento de duplicidades no cadastro geral.
- Desenvolvimento de indicadores de qualidade dos dados.
- Implementação de alertas de falhas de atualização.
- Monitoramento da cobertura dos pontos de coleta.
- Versionamento das estruturas de origem.
- Aprimoramento da governança das fontes de dados.
- Desenvolvimento de mecanismos de reconciliação entre origem e modelo.
- Documentação das dependências entre consultas.

As melhorias apresentadas representam possibilidades de evolução e não necessariamente funcionalidades implementadas.

## 34. Competências técnicas aplicadas

- Power Query.
- Processos ETL.
- Transformação de dados.
- Integração com Google Planilhas.
- Tratamento de erros.
- Tratamento de valores nulos.
- Padronização de informações.
- Adequação de tipos de dados.
- Tratamento de duplicidades.
- Preparação de estruturas dimensionais.
- Desenvolvimento de tabelas auxiliares.
- Qualidade de dados.
- Integração de dados e mapeamento espacial.
- Gerenciamento de credenciais.
- Configuração de atualizações.
- Investigação de falhas.
- Documentação técnica.

## 35. Confidencialidade

A documentação apresenta os procedimentos técnicos e os princípios utilizados na preparação dos dados do BI de Monitoramento de Swabs.

Os endereços das fontes, identificadores internos dos documentos, credenciais, registros microbiológicos, plantas industriais e demais informações corporativas devem permanecer protegidos.

A disponibilização pública de expressões, consultas ou estruturas que contenham informações restritas depende da autorização aplicável.

A documentação possui finalidade técnica, demonstrativa e de transferência de conhecimento.
