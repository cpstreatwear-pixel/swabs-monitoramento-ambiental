# Medidas DAX — BI Monitoramento de Swabs

## 1. Visão geral

As medidas DAX do BI de Monitoramento de Swabs foram desenvolvidas para acompanhamento dos resultados microbiológicos, identificação de não conformidades, análise do histórico dos pontos de coleta e integração com o mapeamento espacial da planta industrial.

A utilização da linguagem DAX permite contextualizar dinamicamente os indicadores conforme os filtros aplicados, os relacionamentos existentes e as interações realizadas nas visualizações.

Além dos indicadores analíticos convencionais, as medidas possuem aplicação direta na classificação visual dos pontos de monitoramento representados pelo Synoptic Panel.

## 2. Objetivos

- Quantificar os resultados microbiológicos conformes.
- Quantificar os resultados microbiológicos não conformes.
- Acompanhar o histórico de não conformidades.
- Identificar pontos com maior quantidade de ocorrências.
- Contextualizar os resultados por período.
- Identificar as coletas e análises mais recentes.
- Acompanhar a condição microbiológica dos pontos.
- Desenvolver classificações dinâmicas por cores.
- Integrar os indicadores ao mapeamento espacial.
- Disponibilizar informações complementares por meio de tooltips.
- Apoiar a investigação de não conformidades.
- Facilitar a identificação de recorrências.

## 3. Organização das medidas

As medidas foram centralizadas na tabela `Medidas CMS`, permitindo a organização dos cálculos utilizados no relatório.

A estrutura documentada contempla dez medidas DAX.

| Medida | Grupo analítico |
|---|---|
| Qtd Conforme | Conformidade |
| Qtd Não Conforme | Não conformidade |
| Qtd NC Ano | Análise histórica |
| Qtd NC MAPA | Mapeamento espacial |
| Cor NC Ano | Formatação condicional |
| Status Análise | Classificação |
| Status NC | Classificação |
| Última Análise | Acompanhamento temporal |
| Última Coleta | Acompanhamento temporal |
| Último Status | Condição microbiológica recente |

A centralização das medidas facilita sua localização, reutilização, manutenção e organização dentro do modelo semântico.

## 4. Indicadores de conformidade

### 4.1. Qtd Conforme

**Finalidade:** contabilizar os registros classificados como conformes.

A medida utiliza os registros microbiológicos disponibilizados na tabela `DADOS - GERAL`, considerando a classificação proveniente da base de origem.

Aplicações:

- Acompanhamento dos resultados conformes.
- Análise por ponto de monitoramento.
- Contextualização por período.
- Comparação entre tipos de análises.
- Contextualização por turno.
- Avaliação dos resultados por setor.

A quantidade de registros conformes não representa necessariamente a quantidade de pontos conformes, uma vez que um mesmo ponto pode possuir diversas análises.

### 4.2. Qtd Não Conforme

**Finalidade:** contabilizar os registros classificados como não conformes.

A medida constitui uma das principais referências analíticas do projeto.

Aplicações:

- Identificação de ocorrências microbiológicas.
- Distribuição das não conformidades por ponto.
- Distribuição das não conformidades por tipo de análise.
- Comparação entre setores.
- Análise temporal.
- Identificação de pontos com maior quantidade de ocorrências.
- Composição dos tooltips.
- Acompanhamento das não conformidades registradas.

A classificação dos resultados é proveniente da base de origem.

A medida não realiza uma nova avaliação dos critérios microbiológicos, mas utiliza a classificação disponibilizada nos registros.

## 5. Indicadores de acompanhamento histórico

### 5.1. Qtd NC Ano

**Finalidade:** acompanhar a quantidade de não conformidades acumuladas no contexto anual.

A medida permite contextualizar o histórico microbiológico dos pontos de monitoramento.

Sua utilização possibilita identificar pontos que apresentam maior quantidade de ocorrências durante o período anual considerado.

Aplicações:

- Acompanhamento do histórico anual.
- Identificação de recorrências.
- Comparação entre pontos.
- Classificação visual dos pontos.
- Apoio à investigação de não conformidades.
- Desenvolvimento de análises históricas.

O comportamento da medida em relação aos filtros de mês, ano e demais dimensões depende da expressão DAX implementada.

### 5.2. Interpretação do histórico

A quantidade acumulada de não conformidades representa o histórico de ocorrências registradas.

Esse indicador não deve ser interpretado como a condição microbiológica atual do ponto.

Um ponto pode possuir diversas não conformidades registradas ao longo do ano e apresentar resultado conforme na análise mais recente.

Por esse motivo, o projeto utiliza indicadores distintos para acompanhamento histórico e identificação da condição microbiológica mais recente.

## 6. Indicadores de mapeamento espacial

### 6.1. Qtd NC MAPA

**Finalidade:** disponibilizar a quantidade de não conformidades no contexto específico do mapeamento espacial.

A medida foi desenvolvida para utilização nas representações gráficas implementadas com o Synoptic Panel.

Sua aplicação considera a integração entre:

- Tabela `DADOS - GERAL`.
- Tabela `Mapeamento Geral`.
- Tabelas auxiliares setoriais.
- Identificadores dos pontos.
- Elementos gráficos SVG.
- Contexto de filtragem.
- Configurações de interação dos visuais.

A medida permite associar os resultados microbiológicos aos pontos representados na planta industrial.

Aplicações:

- Contextualização das não conformidades por ponto.
- Integração com o Synoptic Panel.
- Exibição de informações complementares.
- Desenvolvimento de tooltips.
- Análise mensal das ocorrências associadas ao ponto.
- Interação entre mapas, tabelas e gráficos.

### 6.2. Integração analítica

```text
Elemento gráfico SVG
         |
         v
Identificação do ponto
         |
         v
Tabela auxiliar setorial
         |
         v
Mapeamento Geral
         |
         v
DADOS - GERAL
         |
         v
Qtd NC MAPA
         |
         v
Informações apresentadas no mapa
```

A representação demonstra conceitualmente a integração entre os elementos gráficos, o modelo dimensional e os cálculos analíticos.

O funcionamento depende da correspondência entre os identificadores e dos relacionamentos estabelecidos no modelo.

## 7. Classificação dinâmica por cores

### 7.1. Cor NC Ano

**Finalidade:** estabelecer a classificação visual dos pontos de monitoramento conforme a quantidade acumulada de não conformidades no contexto anual.

A medida permite aplicar diferentes cores aos pontos representados nas plantas industriais.

Essa classificação facilita a identificação visual das áreas e dos pontos que apresentam maior quantidade histórica de ocorrências.

### 7.2. Faixas de classificação

| Cor | Quantidade de não conformidades | Interpretação |
|---|---:|---|
| Verde | 0 | Ausência de não conformidades contabilizadas. |
| Amarelo | 1 a 2 | Primeira faixa de ocorrências. |
| Laranja | 3 a 5 | Faixa intermediária de ocorrências. |
| Vermelho | 6 a 8 | Faixa elevada de ocorrências. |
| Roxo | Faixa superior | Maior faixa de ocorrências. |

O limite de entrada na faixa roxa deve ser conferido na expressão DAX original, especialmente para o caso de exatamente nove ocorrências.

As classificações representam faixas quantitativas de não conformidades e não categorias formais de risco microbiológico.

### 7.3. Funcionamento conceitual

```text
Identificação do ponto
         |
         v
Quantidade anual de não conformidades
         |
         v
Avaliação da faixa quantitativa
         |
         v
Definição da cor correspondente
         |
         v
Formatação do elemento gráfico
         |
         v
Representação visual no Synoptic Panel
```

### 7.4. Aplicação no relatório

A classificação dinâmica permite:

- Identificar visualmente pontos com maior quantidade de ocorrências.
- Facilitar a localização física dos pontos.
- Comparar o histórico entre diferentes áreas.
- Apoiar a investigação de recorrências.
- Direcionar a atenção para os pontos com maior volume de registros não conformes.
- Complementar as análises realizadas por meio de tabelas e gráficos.

A utilização das cores não substitui a avaliação técnica dos resultados microbiológicos.

## 8. Indicadores de status

### 8.1. Status Análise

**Finalidade:** disponibilizar informações relacionadas ao status das análises microbiológicas.

A medida integra a estrutura de classificação e acompanhamento dos registros.

Sua interpretação deve considerar os critérios utilizados na expressão original e as informações disponibilizadas pela base de origem.

A medida pode ser utilizada para contextualização dos resultados nas visualizações e nos recursos de detalhamento.

### 8.2. Status NC

**Finalidade:** disponibilizar informações relacionadas à condição de não conformidade dos registros.

A medida integra o conjunto de cálculos utilizados para acompanhamento dos resultados microbiológicos.

A lógica específica de classificação, suas dependências e o comportamento em diferentes contextos de filtragem devem ser conferidos na expressão DAX original.

### 8.3. Último Status

**Finalidade:** identificar a condição de conformidade da análise mais recente associada ao ponto de monitoramento.

A medida permite acompanhar a situação microbiológica mais recente registrada para o ponto.

Aplicações:

- Identificação do último resultado.
- Acompanhamento das recoletas.
- Contextualização da condição microbiológica recente.
- Comparação entre histórico e situação mais recente.
- Apoio à investigação de ocorrências.

A medida deve ser interpretada considerando a data da análise, os registros disponíveis e o contexto de filtragem.

O último status registrado não comprova, isoladamente, a condição microbiológica do ponto em tempo real.

## 9. Indicadores temporais

### 9.1. Última Análise

**Finalidade:** identificar a análise mais recente conforme os critérios estabelecidos na medida.

A utilização desse indicador permite contextualizar as informações microbiológicas associadas ao ponto de monitoramento.

Aplicações:

- Acompanhamento das análises mais recentes.
- Consulta ao histórico microbiológico.
- Contextualização das informações apresentadas.
- Apoio à interpretação do último status.

A expressão original deve ser consultada para identificação do campo retornado e dos critérios utilizados na seleção do registro mais recente.

### 9.2. Última Coleta

**Finalidade:** identificar a coleta mais recente associada ao contexto analisado.

A medida permite acompanhar a última data de coleta registrada para o ponto.

Aplicações:

- Acompanhamento temporal dos monitoramentos.
- Identificação da coleta mais recente.
- Consulta ao histórico dos pontos.
- Apoio à investigação de não conformidades.
- Contextualização dos registros microbiológicos.

A identificação da última coleta não representa necessariamente uma validação do cumprimento da frequência estabelecida para o ponto.

### 9.3. Diferença entre coleta e análise

A coleta e a análise representam etapas distintas do processo de monitoramento microbiológico.

A interpretação dos indicadores deve considerar a estrutura temporal disponível nas bases de dados.

| Indicador | Finalidade |
|---|---|
| Última Coleta | Identificação da coleta mais recente. |
| Última Análise | Identificação da análise mais recente conforme a lógica implementada. |
| Último Status | Identificação da classificação da análise mais recente. |

A utilização conjunta dessas informações permite contextualizar o histórico e a condição mais recente registrada.

## 10. Histórico de não conformidades e condição recente

A diferenciação entre histórico acumulado e condição microbiológica recente constitui uma importante característica analítica do projeto.

A medida `Cor NC Ano` representa o histórico acumulado de não conformidades.

A medida `Último Status` representa a condição de conformidade da análise mais recente.

### Exemplo demonstrativo

| Ponto | NC acumuladas | Cor histórica | Último status |
|---|---:|---|---|
| Ponto A | 0 | Verde | Conforme |
| Ponto B | 2 | Amarelo | Não conforme |
| Ponto C | 4 | Laranja | Conforme |
| Ponto D | 7 | Vermelho | Conforme |
| Ponto E | 12 | Roxo | Não conforme |

Os valores apresentados são fictícios e possuem finalidade exclusivamente demonstrativa.

O Ponto D, por exemplo, apresenta sete não conformidades acumuladas e permanece classificado na faixa vermelha, mesmo que sua análise mais recente esteja conforme.

Essa diferenciação permite preservar a visibilidade do histórico de ocorrências após a realização de novas coletas.

Uma recoleta conforme não elimina as não conformidades anteriormente registradas.

## 11. Contexto de filtragem

As medidas DAX são avaliadas conforme os contextos de filtragem estabelecidos no modelo semântico.

Entre as dimensões utilizadas estão:

- Calendário.
- Dim Análises.
- dTurno.
- Mapeamento Geral.
- Tabelas auxiliares setoriais.

Os indicadores podem ser contextualizados conforme:

- Período.
- Número do ponto.
- Descrição do ponto.
- Tipo de análise.
- Turno.
- Setor.
- Localização.

O comportamento individual de cada medida depende da expressão DAX utilizada.

Medidas destinadas ao acompanhamento anual podem apresentar comportamento diferente das medidas destinadas à análise mensal, especialmente quando utilizam funções de modificação do contexto de filtragem.

## 12. Granularidade dos indicadores

A interpretação das medidas deve considerar a granularidade das informações utilizadas.

| Informação | Unidade de análise |
|---|---|
| Quantidade de resultados conformes | Registros microbiológicos conformes. |
| Quantidade de resultados não conformes | Registros microbiológicos não conformes. |
| Quantidade anual de NC | Ocorrências contabilizadas no contexto anual. |
| Quantidade de pontos | Identificadores distintos de monitoramento. |
| Última coleta | Referência temporal da coleta mais recente. |
| Última análise | Informação da análise mais recente conforme a medida. |
| Último status | Classificação do resultado mais recente. |

Um mesmo ponto pode apresentar diferentes análises, resultados, turnos e datas de coleta.

Por esse motivo, a quantidade de registros não conformes não corresponde necessariamente à quantidade de pontos que apresentaram não conformidade.

## 13. Aplicação das medidas nas visualizações

### 13.1. Visão geral

A página de visão geral utiliza indicadores destinados ao acompanhamento consolidado das não conformidades.

Entre as aplicações estão:

- Distribuição das não conformidades por ponto.
- Distribuição das não conformidades por tipo de análise.
- Identificação dos pontos com maior quantidade de ocorrências.
- Distribuição ordenada das não conformidades.
- Contextualização conforme os filtros selecionados.

A visualização ordenada das ocorrências permite identificar os pontos mais representativos no contexto analisado.

Quando o eixo horizontal representa os números dos pontos, a visualização demonstra uma distribuição entre pontos e não necessariamente uma tendência cronológica.

### 13.2. Páginas setoriais

As páginas setoriais utilizam as medidas para contextualização das informações relacionadas aos respectivos setores.

Entre as aplicações estão:

- Classificação visual dos pontos.
- Quantidade de não conformidades por ponto.
- Quantidade de não conformidades por mês.
- Detalhamento dos registros.
- Análise do histórico.
- Interação entre mapas e demais visualizações.

### 13.3. Mapeamento espacial

O Synoptic Panel utiliza as medidas para integração dos indicadores aos elementos gráficos.

As medidas `Qtd NC MAPA` e `Cor NC Ano` possuem aplicação específica nessa estrutura.

### 13.4. Tooltips personalizados

Os tooltips permitem apresentar informações complementares durante a interação com os pontos de monitoramento.

A estrutura contempla informações como:

- Tipo de análise.
- Quantidade de não conformidades.
- Datas associadas aos registros.
- Total de ocorrências.
- Distribuição mensal das não conformidades.

A medida `Qtd NC MAPA` também é utilizada na contextualização das ocorrências apresentadas no tooltip do ponto.

## 14. Matriz de aplicação das medidas

| Medida | Aplicação principal |
|---|---|
| Qtd Conforme | Acompanhamento da conformidade microbiológica. |
| Qtd Não Conforme | Acompanhamento das ocorrências não conformes. |
| Qtd NC Ano | Análise histórica anual. |
| Qtd NC MAPA | Contextualização dos pontos no mapeamento espacial. |
| Cor NC Ano | Classificação visual por cores. |
| Status Análise | Acompanhamento do status das análises. |
| Status NC | Contextualização das não conformidades. |
| Última Análise | Acompanhamento das análises mais recentes. |
| Última Coleta | Acompanhamento das coletas mais recentes. |
| Último Status | Identificação da condição microbiológica mais recente. |

## 15. Frequência de monitoramento e interpretação dos resultados

Os pontos de monitoramento possuem diferentes frequências de coleta.

Essa característica deve ser considerada durante a interpretação dos indicadores absolutos.

Um ponto monitorado com maior frequência pode apresentar uma quantidade superior de não conformidades simplesmente por possuir maior volume de análises realizadas.

### Exemplo demonstrativo

| Indicador | Ponto A | Ponto B |
|---|---:|---:|
| Total de análises | 100 | 20 |
| Resultados não conformes | 5 | 4 |
| Percentual de não conformidade | 5% | 20% |

Embora o Ponto A apresente maior quantidade absoluta de não conformidades, o Ponto B possui maior proporção de resultados não conformes.

A classificação por cores existente utiliza a quantidade acumulada de ocorrências.

Portanto, sua interpretação deve considerar as diferenças de frequência de monitoramento.

A implementação de indicadores proporcionais constitui uma possibilidade de evolução complementar da solução.

## 16. Tratamento de valores em branco

A interpretação das medidas deve considerar a possibilidade de valores em branco decorrentes de:

- Ausência de registros no contexto selecionado.
- Ausência de correspondência dimensional.
- Identificadores inconsistentes.
- Datas ausentes.
- Resultados não preenchidos.
- Classificações não disponíveis.

A ausência de registros não deve ser interpretada automaticamente como conformidade microbiológica.

A utilização de zero para representação de ausência de não conformidades deve considerar a existência de monitoramentos válidos no contexto analisado.

A ausência de monitoramento e a ausência de resultados não conformes representam situações distintas.

O comportamento atual das medidas em relação a valores em branco deve ser conferido nas expressões originais.

## 17. Validação das medidas

A manutenção das medidas DAX deve considerar procedimentos de conferência dos resultados apresentados.

Entre as verificações recomendadas estão:

- Comparação com os registros de origem.
- Conferência das quantidades de resultados conformes.
- Conferência das quantidades de resultados não conformes.
- Validação dos filtros temporais.
- Validação dos filtros por ponto.
- Conferência dos filtros por tipo de análise.
- Conferência dos filtros por turno.
- Verificação dos relacionamentos.
- Validação da classificação por cores.
- Conferência dos limites das faixas quantitativas.
- Verificação dos valores em branco.
- Validação dos registros mais recentes.
- Conferência da integração com o Synoptic Panel.
- Teste dos tooltips personalizados.

### 17.1. Validação das faixas de cores

A medida `Cor NC Ano` deve ser testada nos limites de transição entre as classificações.

| Quantidade de NC | Resultado esperado |
|---:|---|
| 0 | Verde |
| 1 | Amarelo |
| 2 | Amarelo |
| 3 | Laranja |
| 5 | Laranja |
| 6 | Vermelho |
| 8 | Vermelho |
| 9 | Conferir expressão original |
| 10 | Roxo |

A validação dos valores de transição permite identificar possíveis lacunas ou sobreposições nas condições utilizadas.

Também deve ser conferida a correspondência entre a expressão DAX e a legenda apresentada no relatório.

## 18. Dependências técnicas

O funcionamento das medidas depende da integridade das diferentes estruturas do projeto.

| Estrutura | Dependência |
|---|---|
| Google Planilhas | Disponibilidade e consistência dos registros de origem. |
| Power Query | Preparação e tratamento das informações. |
| DADOS - GERAL | Disponibilização dos registros microbiológicos. |
| Calendário | Contextualização temporal. |
| Dim Análises | Identificação dos tipos de análises. |
| dTurno | Contextualização dos turnos. |
| Mapeamento Geral | Identificação individual dos pontos. |
| Tabelas setoriais | Contextualização dos mapas. |
| Arquivos SVG | Correspondência dos elementos gráficos. |
| Synoptic Panel | Aplicação visual dos indicadores espaciais. |
| Power BI Service | Disponibilização do modelo atualizado. |

Alterações em qualquer uma dessas estruturas podem modificar os resultados apresentados pelas medidas.

## 19. Riscos e pontos de atenção

| Risco | Consequência potencial |
|---|---|
| Classificação incorreta na origem | Contabilização inadequada dos resultados. |
| Duplicidade indevida de registros | Superestimação das ocorrências. |
| Exclusão de registros válidos | Subestimação das ocorrências. |
| Identificadores inconsistentes | Resultados sem associação aos pontos. |
| Datas inválidas | Comprometimento das análises temporais. |
| Alteração dos relacionamentos | Modificação do contexto de filtragem. |
| Alteração das faixas de cores | Classificação visual inadequada. |
| Divergência entre legenda e medida | Interpretação incorreta do mapa. |
| Tratamento inadequado de valores em branco | Interpretação indevida da conformidade. |
| Frequências diferentes de coleta | Comparações absolutas potencialmente distorcidas. |
| Falha na atualização | Apresentação de indicadores desatualizados. |
| Identificador SVG incompatível | Falha na representação visual dos indicadores. |

## 20. Procedimentos de manutenção

Antes de alterar uma medida DAX, recomenda-se:

1. Identificar a finalidade original da medida.
2. Conferir sua expressão.
3. Identificar as tabelas e colunas utilizadas.
4. Verificar a existência de medidas dependentes.
5. Identificar as visualizações que utilizam a medida.
6. Avaliar os impactos sobre o contexto de filtragem.
7. Realizar a alteração em ambiente controlado.
8. Comparar os resultados anteriores e posteriores.
9. Validar as classificações por cores.
10. Conferir os mapas setoriais.
11. Testar os tooltips.
12. Validar os indicadores temporais.
13. Registrar as alterações realizadas.

As medidas destinadas ao mapeamento espacial exigem atenção complementar, considerando sua aplicação direta aos elementos gráficos.

## 21. Possíveis melhorias futuras

### 21.1. Percentual de não conformidade

Desenvolvimento de indicador proporcional para contextualização das não conformidades em relação ao total de resultados classificados.

Exemplo demonstrativo de implementação:

```dax
% Não Conformidade =
DIVIDE(
    [Qtd Não Conforme],
    [Qtd Conforme] + [Qtd Não Conforme]
)
```

A expressão considera que as classificações conforme e não conforme representam categorias mutuamente exclusivas.

A medida deve ser formatada como percentual.

Sua implementação depende da validação dos critérios de contagem das medidas existentes.

### 21.2. Percentual de conformidade

```dax
% Conformidade =
DIVIDE(
    [Qtd Conforme],
    [Qtd Conforme] + [Qtd Não Conforme]
)
```

O indicador representa a proporção de registros conformes entre os resultados classificados.

### 21.3. Outras possibilidades de evolução

- Indicadores de recorrência por ponto.
- Análise de Pareto das não conformidades.
- Comparação proporcional entre setores.
- Identificação de pontos com aumento ou redução de ocorrências.
- Comparação entre períodos equivalentes.
- Acompanhamento da frequência de monitoramento.
- Identificação de recoletas pendentes.
- Monitoramento de pontos sem registros no período.
- Indicadores de integridade dos dados.
- Desenvolvimento de alertas.
- Documentação das dependências entre medidas.
- Desenvolvimento de um dicionário de indicadores.

As expressões e funcionalidades apresentadas nesta seção constituem propostas de evolução e não representam necessariamente recursos já implementados.

## 22. Diferenciais técnicos

- Desenvolvimento de medidas DAX aplicadas ao monitoramento microbiológico.
- Centralização dos cálculos em tabela específica.
- Integração entre indicadores e modelagem dimensional.
- Utilização de medidas em representações espaciais.
- Classificação dinâmica dos pontos por cores.
- Diferenciação entre histórico e condição microbiológica recente.
- Desenvolvimento de indicadores temporais.
- Contextualização dinâmica dos resultados.
- Integração com arquivos SVG.
- Aplicação de indicadores ao Synoptic Panel.
- Desenvolvimento de tooltips personalizados.
- Análise individualizada dos pontos de monitoramento.
- Aplicação de Business Intelligence ao Controle de Qualidade Industrial.

## 23. Competências técnicas aplicadas

- Linguagem DAX.
- Desenvolvimento de indicadores.
- Contexto de filtragem.
- Agregação de dados.
- Modelagem dimensional.
- Análise temporal.
- Formatação condicional.
- Integração de dados e elementos gráficos.
- Análise de conformidade.
- Análise de não conformidades.
- Monitoramento microbiológico.
- Análise de recorrências.
- Visualização de dados.
- Desenvolvimento de dashboards.
- Documentação técnica.

## 24. Confidencialidade e escopo da documentação

A documentação apresenta as finalidades, aplicações e dependências das medidas DAX identificadas no BI de Monitoramento de Swabs.

As expressões originais das dez medidas deverão ser incorporadas mediante conferência direta no modelo semântico.

Os exemplos demonstrativos apresentados não constituem uma reprodução das expressões existentes no ambiente de produção.

Os resultados microbiológicos, identificadores internos, registros operacionais, critérios restritos e demais informações corporativas devem permanecer protegidos.

A documentação possui finalidade técnica, demonstrativa e de transferência de conhecimento.
