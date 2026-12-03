# BI — Monitoramento de Swabs | Controle Microbiológico Industrial

## 1. Sobre o projeto

Projeto de Business Intelligence desenvolvido para monitoramento dos resultados de análises microbiológicas de swabs em ambiente industrial.

A solução integra informações de coletas, resultados laboratoriais, pontos de monitoramento, setores e equipamentos, permitindo o acompanhamento das condições microbiológicas por meio de indicadores analíticos e do mapeamento espacial interativo da planta industrial.

O projeto foi desenvolvido com foco na centralização das informações, identificação de não conformidades, acompanhamento de recorrências e suporte à tomada de decisão pelo Controle de Qualidade.

Seu principal diferencial consiste na integração entre a modelagem de dados e a representação gráfica da estrutura industrial, permitindo a localização visual dos pontos de monitoramento e a análise individualizada dos resultados.

## 2. Objetivos

- Centralizar os registros de monitoramento microbiológico.
- Facilitar a identificação de resultados não conformes.
- Monitorar o histórico de análises por ponto de coleta.
- Identificar pontos com recorrência de não conformidades.
- Avaliar a distribuição das ocorrências por setor.
- Acompanhar os resultados por tipo de análise.
- Possibilitar análises temporais.
- Facilitar a localização física dos pontos monitorados.
- Apoiar a investigação de não conformidades.
- Auxiliar no acompanhamento das recoletas.
- Reduzir a dependência de consultas manuais às planilhas operacionais.
- Disponibilizar informações para tomada de decisão.

## 3. Tecnologias utilizadas

### Business Intelligence e tratamento de dados

- Microsoft Power BI Desktop.
- Microsoft Power BI Service.
- Power Query.
- Linguagem DAX.
- Google Planilhas.
- Modelagem dimensional.
- Transformação e integração de dados.

### Desenvolvimento gráfico e mapeamento espacial

- ZWCAD.
- Autodesk DWG TrueView.
- Figma.
- Synoptic Panel by OKViz.
- SVG — Scalable Vector Graphics.
- XML — Extensible Markup Language.
- Edição manual do código SVG.
- Conversão de arquivos PDF, JPG e SVG.
- Preparação de plantas industriais.
- Desenvolvimento de elementos gráficos interativos.

## 4. Fontes de dados

O modelo utiliza informações provenientes das bases de monitoramento microbiológico disponibilizadas em Google Planilhas.

As informações contemplam registros relacionados a:

- Número do ponto de coleta.
- Descrição do ponto.
- Data da coleta.
- Setor.
- Equipamento ou local monitorado.
- Turno.
- Tipo de análise microbiológica.
- Resultado da análise.
- Classificação de conformidade.
- Número da R.A., quando aplicável.

A estrutura também contempla tabelas auxiliares destinadas à identificação dos pontos e à integração com as representações gráficas dos setores industriais.

## 5. Arquitetura da solução

```text
Google Planilhas
       |
       v
Power Query
       |
       v
Tratamento e transformação
       |
       v
Modelo dimensional
       |
       v
Medidas DAX
       |
       v
Power BI
       |
       +-- Indicadores analíticos
       |
       +-- Análises temporais
       |
       +-- Mapeamento espacial
       |
       +-- Detalhamento dos pontos
```

A arquitetura gráfica foi desenvolvida de forma complementar à arquitetura de dados.

```text
Planta industrial — DWG
       |
       v
ZWCAD / DWG TrueView
       |
       v
Exportação em PDF
       |
       v
Conversão para JPG
       |
       v
Preparação gráfica no Figma
       |
       v
Posicionamento dos pontos
       |
       v
Exportação em SVG
       |
       v
Edição manual do código SVG/XML
       |
       v
Synoptic Panel
       |
       v
Power BI
```

A integração entre as duas estruturas permite associar os registros microbiológicos aos elementos gráficos correspondentes.

## 6. Modelagem de dados

A modelagem foi desenvolvida utilizando uma estrutura dimensional, complementada por tabelas auxiliares de mapeamento espacial.

### Tabela fato

| Tabela        | Finalidade                                                   |
| ------------- | ------------------------------------------------------------ |
| DADOS - GERAL | Armazenamento dos registros de monitoramento microbiológico. |

### Dimensões principais

| Tabela           | Finalidade                                                    |
| ---------------- | ------------------------------------------------------------- |
| Calendário       | Contextualização temporal dos registros.                      |
| Dim Análises     | Identificação dos tipos de análises microbiológicas.          |
| dTurno           | Identificação dos turnos de coleta.                           |
| Mapeamento Geral | Identificação e contextualização dos pontos de monitoramento. |

### Tabelas auxiliares

As tabelas auxiliares representam os pontos associados aos diferentes setores da estrutura industrial.

Essas tabelas possuem aplicação específica na integração com o Synoptic Panel, permitindo a representação individualizada dos setores e seus respectivos pontos de coleta.

A estrutura contempla relacionamentos ativos e inativos, com diferentes cardinalidades e direções de filtragem, conforme a finalidade de cada tabela.

## 7. Tratamento dos dados

A etapa de transformação foi desenvolvida utilizando Power Query.

Entre os procedimentos realizados estão:

- Conexão com Google Planilhas.
- Adequação dos tipos de dados.
- Remoção de linhas e colunas desnecessárias.
- Tratamento de valores nulos.
- Tratamento de erros.
- Tratamento de duplicidades.
- Padronização das informações.
- Tratamento dos campos de data.
- Desenvolvimento de colunas condicionais.
- Preparação de tabelas auxiliares.
- Adequação dos campos utilizados nos relacionamentos.

O tratamento busca garantir a compatibilidade entre as informações operacionais, as dimensões analíticas e os elementos gráficos utilizados no relatório.

## 8. Indicadores e medidas DAX

As medidas DAX foram desenvolvidas para acompanhamento da conformidade microbiológica, identificação de ocorrências e integração com o mapeamento espacial.

| Medida           | Finalidade                                                                       |
| ---------------- | -------------------------------------------------------------------------------- |
| Qtd Conforme     | Quantidade de resultados conformes.                                              |
| Qtd Não Conforme | Quantidade de resultados não conformes.                                          |
| Qtd NC Ano       | Acompanhamento das não conformidades no contexto anual.                          |
| Qtd NC MAPA      | Indicador de não conformidades aplicado ao mapeamento espacial.                  |
| Cor NC Ano       | Classificação visual dos pontos conforme o histórico anual de não conformidades. |
| Status Análise   | Identificação do status relacionado à análise.                                   |
| Status NC        | Contextualização das não conformidades.                                          |
| Última Análise   | Identificação da análise mais recente conforme a lógica da medida.               |
| Última Coleta    | Acompanhamento da coleta mais recente.                                           |
| Último Status    | Identificação da condição de conformidade da análise mais recente do ponto.      |

As medidas permitem a análise dinâmica dos resultados conforme os filtros e relacionamentos existentes no modelo.

## 9. Mapeamento espacial interativo

O mapeamento espacial constitui um dos principais diferenciais técnicos do projeto.

A representação gráfica da planta industrial foi preparada a partir dos arquivos técnicos existentes, utilizando ferramentas de desenho, visualização e edição gráfica.

O desenvolvimento contemplou:

- Acesso e visualização dos arquivos DWG.
- Exportação das plantas industriais.
- Conversão dos formatos gráficos.
- Adequação visual das plantas.
- Preparação das imagens no Figma.
- Posicionamento dos pontos de coleta.
- Desenvolvimento de elementos gráficos.
- Exportação dos arquivos SVG.
- Edição manual do código SVG/XML.
- Atribuição de identificadores aos elementos gráficos.
- Configuração dos elementos clicáveis.
- Integração com o Synoptic Panel.
- Associação dos pontos aos registros do modelo dimensional.

A utilização do SVG permite transformar a representação gráfica em um recurso analítico interativo, associado diretamente às informações microbiológicas.

## 10. Identificação dos pontos de coleta

Cada ponto de monitoramento possui um identificador utilizado na integração entre os registros analíticos e o mapeamento espacial.

A tabela Mapeamento Geral centraliza a identificação dos pontos.

A representação dos pontos nos setores industriais permite contextualizar os resultados conforme:

- Localização física.
- Setor.
- Equipamento.
- Área monitorada.
- Histórico de resultados.
- Tipos de análises realizadas.
- Ocorrências de não conformidade.

Um mesmo ponto pode estar associado a diferentes análises microbiológicas, turnos ou contextos operacionais.

A identificação do ponto deve permanecer consistente entre as bases de dados e os elementos gráficos.

## 11. Classificação visual das não conformidades

O projeto utiliza uma classificação por cores para representar o histórico acumulado de não conformidades dos pontos de monitoramento.

| Cor      | Quantidade de não conformidades |
| -------- | ------------------------------- |
| Verde    | 0                               |
| Amarelo  | 1 a 2                           |
| Laranja  | 3 a 5                           |
| Vermelho | 6 a 8                           |
| Roxo     | Faixa superior de recorrência   |

A classificação permite identificar visualmente os pontos que apresentam maior quantidade acumulada de não conformidades.

A condição histórica do ponto é analisada separadamente do resultado da análise mais recente.

Dessa forma, um ponto pode apresentar resultado conforme na última análise e continuar destacado em razão do histórico acumulado de ocorrências.

O limite exato de entrada na faixa roxa deve ser conferido na expressão DAX e na legenda do relatório.

## 12. Regras de monitoramento microbiológico

O acompanhamento considera as particularidades do processo de monitoramento industrial.

Entre as regras aplicáveis estão:

- Os pontos possuem diferentes frequências de coleta.
- Um mesmo ponto pode receber diferentes tipos de análises microbiológicas.
- Os pontos podem ser monitorados em diferentes turnos.
- A classificação de conformidade é proveniente dos registros de origem.
- Resultados não conformes podem exigir novas coletas.
- O histórico de ocorrências deve ser diferenciado da condição microbiológica mais recente.
- A quantidade absoluta de não conformidades deve ser interpretada considerando a frequência de monitoramento.

As validações microbiológicas específicas, como avaliações relacionadas à higienização e ao CIP, são acompanhadas em solução complementar.

## 13. Estrutura das visualizações

O relatório foi organizado em diferentes níveis de navegação e detalhamento.

### Página inicial

A página inicial apresenta a representação geral da planta industrial, permitindo a navegação entre os setores monitorados.

A estrutura contempla elementos gráficos interativos e a identificação visual das áreas industriais.

### Visão geral

A página de visão geral permite o acompanhamento consolidado dos resultados microbiológicos.

Entre os recursos desenvolvidos estão:

- Distribuição das não conformidades por ponto.
- Distribuição das não conformidades por tipo de análise.
- Visualização da distribuição das ocorrências entre os pontos monitorados.
- Filtros por período.
- Filtros por número do ponto.
- Filtros por descrição do ponto.
- Recursos de navegação.

### Páginas setoriais

As páginas setoriais apresentam o detalhamento individualizado das áreas industriais.

A estrutura contempla:

- Representação gráfica do setor.
- Identificação dos pontos de monitoramento.
- Classificação visual das não conformidades.
- Tabelas de resultados.
- Gráficos de acompanhamento.
- Análise temporal.
- Filtros.
- Navegação entre páginas.
- Interação com os elementos gráficos.

## 14. Tooltips e interatividade

Foram desenvolvidos tooltips personalizados para apresentação de informações complementares durante a interação com os pontos de coleta.

Ao posicionar o cursor sobre os elementos gráficos, o usuário pode consultar informações relacionadas ao respectivo ponto.

Os tooltips contemplam informações como:

- Tipo de análise.
- Quantidade de não conformidades.
- Datas associadas aos registros.
- Total de ocorrências.
- Distribuição mensal das não conformidades.

A utilização de tooltips permite ampliar o detalhamento analítico sem comprometer a organização visual das páginas.

O relatório também utiliza recursos de navegação e detalhamento entre páginas, permitindo diferentes níveis de exploração das informações.

## 15. Análise temporal e recorrência

A utilização da dimensão Calendário permite contextualizar os resultados conforme os períodos selecionados.

As visualizações temporais auxiliam no acompanhamento das ocorrências microbiológicas e na identificação de possíveis alterações no comportamento dos pontos monitorados.

A análise contempla:

- Distribuição mensal das não conformidades.
- Histórico de ocorrências por ponto.
- Identificação dos pontos com maior quantidade de registros não conformes.
- Comparação entre períodos.
- Acompanhamento da condição microbiológica mais recente.

A distribuição ordenada das ocorrências por ponto complementa a análise temporal, permitindo identificar os pontos mais representativos no contexto selecionado.

## 16. Atualização e manutenção

A disponibilização das informações utiliza a integração entre as bases de origem, o Power Query e o Power BI Service.

A manutenção da solução depende de:

- Disponibilidade das bases de dados.
- Permissões de acesso.
- Validade das credenciais.
- Compatibilidade das estruturas das planilhas.
- Consistência dos identificadores dos pontos.
- Integridade dos relacionamentos.
- Funcionamento das medidas DAX.
- Compatibilidade dos arquivos SVG.
- Funcionamento das atualizações programadas.

Alterações nas fontes de dados ou nos identificadores dos pontos devem ser avaliadas considerando seus impactos sobre o modelo analítico e o mapeamento espacial.

## 17. Diferenciais técnicos

- Integração entre dados microbiológicos e localização física.
- Modelagem dimensional associada ao mapeamento espacial.
- Desenvolvimento de plantas industriais interativas.
- Manipulação de arquivos DWG, PDF, JPG e SVG.
- Preparação gráfica utilizando Figma.
- Edição manual de código SVG/XML.
- Integração com Synoptic Panel by OKViz.
- Classificação dinâmica por cores.
- Análise histórica de não conformidades.
- Identificação da condição microbiológica mais recente.
- Navegação setorial.
- Desenvolvimento de tooltips personalizados.
- Integração com Google Planilhas.
- Atualização programada pelo Power BI Service.
- Aplicação de Business Intelligence ao Controle de Qualidade Industrial.

## 18. Estrutura do repositório

```text
bi-monitoramento-swabs/
|
|-- README.md
|
|-- documentacao/
|   |-- modelagem.md
|   |-- power-query.md
|   |-- medidas-dax.md
|   |-- regras-de-negocio.md
|   |-- mapeamento-espacial.md
|   |-- design-e-visualizacao.md
|
|-- dashboard/
|
|-- imagens/
```

A documentação técnica foi organizada em arquivos específicos para facilitar a compreensão, manutenção e evolução da solução.

## 19. Possíveis melhorias futuras

- Desenvolvimento de indicadores proporcionais de não conformidade.
- Análise de Pareto dos pontos de monitoramento.
- Identificação automatizada de recorrências.
- Monitoramento da frequência de coletas.
- Desenvolvimento de indicadores de integridade dos dados.
- Acompanhamento de recoletas pendentes.
- Monitoramento automatizado das atualizações.
- Desenvolvimento de alertas de não conformidade.
- Ampliação do histórico temporal.
- Padronização complementar dos identificadores.
- Desenvolvimento de mecanismos de validação das bases.
- Aprimoramento da documentação das medidas DAX.

As melhorias apresentadas representam possibilidades de evolução e não necessariamente funcionalidades implementadas.

## 20. Competências técnicas aplicadas

- Business Intelligence.
- Análise de dados.
- Power BI.
- Power Query.
- Linguagem DAX.
- Modelagem dimensional.
- Processos de ETL.
- Integração de dados.
- Visualização de dados.
- Design de dashboards.
- Mapeamento espacial.
- Manipulação de arquivos SVG.
- Edição de código XML.
- Figma.
- Interpretação de plantas industriais.
- Controle de Qualidade.
- Monitoramento microbiológico.
- Análise de não conformidades.
- Documentação técnica.

## 21. Confidencialidade

Este repositório possui finalidade demonstrativa e profissional.

As informações operacionais, resultados microbiológicos, registros de não conformidades, plantas industriais, identificadores internos e demais informações corporativas devem permanecer protegidos.

A disponibilização pública de imagens, arquivos gráficos, códigos ou dados depende da autorização aplicável.

A documentação apresenta os conceitos técnicos, a arquitetura e as metodologias utilizadas no desenvolvimento da solução, preservando a confidencialidade das informações industriais.

## 22. Autoria

**Anne Caroline Marquez Bragante**

Desenvolvimento de soluções de Business Intelligence aplicadas ao Controle de Qualidade Industrial, com foco em análise de dados, modelagem, transformação de informações, visualização e desenvolvimento de recursos analíticos interativos.
