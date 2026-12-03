# BI — Monitoramento Microbiológico de Swabs

## Visão geral

Projeto de Business Intelligence desenvolvido para o monitoramento de resultados microbiológicos de Swabs em ambiente industrial, com foco na gestão da qualidade, identificação de não conformidades, análise de tendências e acompanhamento dos pontos de coleta.

A solução integra dados analíticos e representações espaciais do ambiente produtivo, possibilitando a identificação visual de pontos críticos e auxiliando na tomada de decisões preventivas e corretivas.

## Objetivos

- Centralizar as informações relacionadas às análises microbiológicas.
- Monitorar os índices de conformidade e não conformidade.
- Identificar pontos com maior incidência de resultados não conformes.
- Acompanhar a evolução dos resultados microbiológicos.
- Identificar tendências ascendentes, descendentes, estáveis e oscilantes.
- Identificar pontos com reincidência de não conformidades.
- Facilitar a localização física dos pontos de coleta.
- Apoiar a priorização de ações preventivas e corretivas.

## Tecnologias utilizadas

- Microsoft Power BI Desktop
- Power BI Service
- Power Query (linguagem M)
- DAX — Data Analysis Expressions
- Microsoft Excel
- Figma
- SVG — Scalable Vector Graphics
- Synoptic Panel — OKViz

## Funcionalidades

### Gestão de indicadores

- Quantidade total de análises classificadas.
- Quantidade de resultados conformes e não conformes.
- Percentual de conformidade.
- Percentual de não conformidade.
- Quantidade de pontos com tendência ascendente.
- Quantidade de pontos com tendência descendente.
- Quantidade de pontos reincidentes.

### Monitoramento espacial

Desenvolvimento de plantas industriais interativas utilizando arquivos SVG, com identificação individual dos pontos de coleta por meio de IDs associados ao modelo de dados.

A estrutura permite a navegação entre diferentes níveis de detalhamento, incluindo visão geral da unidade, setores produtivos, equipamentos e pontos de coleta.

### Classificação visual de não conformidades

Os pontos de coleta são classificados visualmente conforme a quantidade acumulada de não conformidades no ano.

| Quantidade de NC | Classificação visual |
|---|---|
| 0 | Verde |
| 1 a 2 | Amarelo |
| 3 a 5 | Laranja |
| 6 a 8 | Vermelho |
| Acima de 8 | Roxo |

### Análise de tendências

Implementação de medidas DAX para avaliação do comportamento dos resultados nos três últimos meses completos.

Os pontos são classificados conforme a evolução da quantidade de não conformidades:

- Ascendente
- Descendente
- Estável
- Oscilante
- Dados insuficientes

A reincidência é monitorada de forma independente, permitindo identificar pontos que apresentaram não conformidades em pelo menos dois dos três meses analisados.

### Interatividade

- Segmentações por período.
- Segmentações por número e descrição do ponto.
- Segmentação por status de tendência.
- Navegação entre páginas e setores.
- Tooltips personalizados.
- Detalhamento dos resultados microbiológicos.
- Gráficos de evolução mensal por ponto de coleta.

## Diferenciais técnicos

- Integração entre dados microbiológicos e localização física dos pontos.
- Identificação individual dos resultados por meio de chave composta.
- Padronização de diferentes códigos de análises laboratoriais.
- Desenvolvimento de mapas interativos personalizados.
- Implementação de regras de classificação utilizando DAX.
- Estruturação de indicadores voltados ao monitoramento preventivo.
- Utilização de dimensões auxiliares para classificação e filtragem dos resultados.

## Documentação técnica

A documentação complementar apresenta a arquitetura da solução, modelagem de dados, transformações realizadas no Power Query, medidas DAX, regras de negócio, desenvolvimento das plantas interativas e procedimentos de validação e manutenção.

## Confidencialidade

Projeto desenvolvido em contexto industrial. Bases de dados, informações operacionais, plantas e demais materiais de caráter confidencial não devem ser disponibilizados publicamente sem autorização da organização responsável.
