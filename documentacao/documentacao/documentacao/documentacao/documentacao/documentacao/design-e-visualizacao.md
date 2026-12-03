# Design e Visualização — BI Monitoramento de Swabs

## 1. Visão geral

O design do BI de Monitoramento de Swabs foi desenvolvido com foco na integração entre visualização de dados, monitoramento microbiológico e representação espacial da estrutura industrial.

A organização das páginas busca proporcionar uma experiência de utilização intuitiva, permitindo que os usuários explorem os resultados microbiológicos a partir de indicadores consolidados, representações gráficas da planta industrial e informações individualizadas dos pontos de coleta.

A solução combina recursos nativos do Microsoft Power BI com visualizações personalizadas desenvolvidas por meio do Synoptic Panel by OKViz.

## 2. Objetivos do design

- Facilitar a interpretação dos resultados microbiológicos.
- Centralizar os principais indicadores.
- Identificar visualmente as não conformidades.
- Facilitar a localização física dos pontos de monitoramento.
- Possibilitar a navegação entre setores.
- Permitir diferentes níveis de detalhamento.
- Evidenciar o histórico de ocorrências.
- Disponibilizar indicadores de tendência.
- Identificar pontos reincidentes.
- Reduzir a necessidade de consultas manuais.
- Preservar a identidade visual institucional.
- Apoiar a tomada de decisão pelo Controle de Qualidade.

## 3. Identidade visual

A identidade visual foi desenvolvida considerando o padrão institucional da organização e a necessidade de apresentação objetiva das informações.

### 3.1. Paleta de cores

| Cor | Aplicação |
|---|---|
| Vermelho | Cabeçalhos e identidade institucional. |
| Branco | Fundo das páginas e áreas de visualização. |
| Cinza claro | Divisões, bordas e organização dos componentes. |
| Preto | Textos, identificações e elementos informativos. |
| Laranja | Linhas dos gráficos de não conformidade. |
| Verde | Pontos sem não conformidades contabilizadas. |
| Amarelo | Primeira faixa de não conformidades. |
| Laranja | Faixa intermediária de não conformidades. |
| Vermelho | Faixa elevada de não conformidades. |
| Roxo | Faixa superior de não conformidades. |

A utilização das cores busca diferenciar os elementos institucionais dos elementos analíticos.

### 3.2. Padronização visual

A estrutura das páginas utiliza:

- Cabeçalho institucional.
- Logotipo da organização.
- Fundo predominantemente branco.
- Cartões de indicadores.
- Bordas discretas.
- Ícones representativos.
- Segmentações de dados.
- Gráficos com identidade visual padronizada.
- Botões de navegação.
- Representações gráficas individualizadas.

A padronização contribui para a continuidade visual entre as páginas e facilita a adaptação dos usuários ao relatório.

## 4. Arquitetura das páginas

O relatório foi organizado em diferentes níveis de exploração das informações.

```text
BI Monitoramento de Swabs
          |
          +-- Planta geral
          |
          +-- Visão Geral
          |       |
          |       +-- Indicadores consolidados
          |       +-- Indicadores de conformidade
          |       +-- Indicadores de tendência
          |       +-- Pontos reincidentes
          |       +-- Distribuição das ocorrências
          |
          +-- Páginas setoriais
          |       |
          |       +-- Planta do setor
          |       +-- Pontos de coleta
          |       +-- Resultados microbiológicos
          |       +-- Histórico mensal
          |       +-- Tooltips personalizados
          |
          +-- Representações complementares
```

Essa organização permite que o usuário transite entre uma visão ampla da estrutura industrial e análises individualizadas.

## 5. Página inicial — Planta geral

### 5.1. Finalidade

A página inicial apresenta a representação geral dos setores industriais monitorados.

Sua finalidade consiste em disponibilizar uma interface de navegação espacial, permitindo identificar as áreas e acessar suas respectivas páginas de detalhamento.

A representação utiliza a planta industrial preparada durante o desenvolvimento gráfico do projeto.

### 5.2. Componentes da página

A estrutura contempla:

- Cabeçalho institucional.
- Título do relatório.
- Representação geral da planta industrial.
- Identificação nominal dos setores.
- Elementos gráficos de navegação.
- Ícones informativos.
- Legenda de classificação das não conformidades.
- Acesso à representação complementar do sistema de Chiller e Re-Chiller.

### 5.3. Navegação espacial

A organização da página inicial permite utilizar a própria representação industrial como interface de exploração.

Os setores são identificados visualmente conforme sua localização física.

A navegação possibilita o acesso às páginas específicas, reduzindo a dependência exclusiva do menu convencional de páginas do Power BI.

### 5.4. Legenda de não conformidades

A página inicial disponibiliza a legenda utilizada para interpretação das classificações visuais.

| Cor | Quantidade de não conformidades |
|---|---:|
| Verde | 0 |
| Amarelo | 1 a 2 |
| Laranja | 3 a 5 |
| Vermelho | 6 a 8 |
| Roxo | Mais de 9, conforme legenda exibida |

A legenda apresenta uma pendência de conferência referente à classificação de exatamente nove ocorrências.

A expressão DAX deve ser consultada para verificar a correspondência entre a classificação implementada e a legenda apresentada.

## 6. Página — Visão Geral

### 6.1. Finalidade

A página de Visão Geral apresenta a consolidação dos resultados microbiológicos e dos principais indicadores de acompanhamento.

Sua estrutura foi desenvolvida para permitir uma análise ampla das informações, independentemente da navegação individual pelos setores industriais.

A página contempla indicadores quantitativos, proporcionais, classificações de tendência e informações relacionadas à reincidência.

### 6.2. Organização da página

```text
+------------------------------------------------------+
| Identidade institucional e filtros                    |
+------------------------------------------------------+
|                                                      |
| Cartões de indicadores consolidados                   |
|                                                      |
+--------------------------+---------------------------+
| NC por ponto             | Distribuição por análise  |
|                          |                           |
+--------------------------+---------------------------+
|                                                      |
| Análise de Tendência      | Tabela de classificação   |
|                          | dos pontos                |
|                          |                           |
+------------------------------------------------------+
```

A distribuição dos componentes permite apresentar inicialmente os indicadores consolidados, seguidos pelas visualizações de distribuição e detalhamento.

## 7. Cartões de indicadores

A página de Visão Geral contempla oito cartões de indicadores.

| Indicador | Finalidade |
|---|---|
| Total Análises | Apresentar o volume total de análises contabilizadas. |
| Conformidades | Apresentar a quantidade de resultados conformes. |
| Não Conformidades | Apresentar a quantidade de resultados não conformes. |
| % Conformidade | Apresentar a proporção de resultados conformes. |
| % Não Conformidade | Apresentar a proporção de resultados não conformes. |
| Pontos Ascendentes | Quantificar os pontos classificados com tendência ascendente. |
| Pontos Descendentes | Quantificar os pontos classificados com tendência descendente. |
| Pontos Reincidentes | Quantificar os pontos classificados como reincidentes. |

Os cartões apresentam os resultados de maneira objetiva, permitindo a identificação imediata dos principais indicadores microbiológicos.

### 7.1. Indicadores quantitativos

Os indicadores quantitativos permitem acompanhar o volume de registros e a distribuição dos resultados conforme a classificação de conformidade.

A apresentação contempla:

- Total de análises.
- Quantidade de conformidades.
- Quantidade de não conformidades.

### 7.2. Indicadores proporcionais

Os indicadores percentuais permitem contextualizar a quantidade de resultados conformes e não conformes em relação ao volume de análises considerado.

A utilização de indicadores proporcionais complementa a análise das quantidades absolutas.

Essa abordagem é especialmente relevante considerando que os pontos possuem diferentes frequências de monitoramento.

A existência dos indicadores percentuais consolidados não implica, necessariamente, a existência de indicadores proporcionais individualizados para todos os pontos.

### 7.3. Indicadores de tendência

Os cartões de pontos ascendentes e descendentes permitem acompanhar a quantidade de pontos enquadrados nas respectivas classificações de tendência.

A lógica de classificação deve ser consultada nas expressões utilizadas no modelo.

A interpretação dos indicadores depende dos períodos, critérios e condições considerados nos cálculos.

### 7.4. Indicador de reincidência

O cartão de pontos reincidentes apresenta a quantidade de pontos classificados conforme os critérios de reincidência utilizados no modelo.

Sua finalidade consiste em facilitar a identificação de ocorrências repetidas.

A definição técnica de reincidência, incluindo quantidade mínima de ocorrências e intervalo temporal, deve ser conferida diretamente na lógica implementada.

### 7.5. Iconografia

Os cartões utilizam elementos gráficos complementares para facilitar a identificação de suas respectivas finalidades.

A utilização de ícones permite diferenciar:

- Volume de análises.
- Conformidades.
- Não conformidades.
- Indicadores proporcionais.
- Tendências.
- Reincidências.

Os elementos gráficos possuem finalidade informativa e complementam os títulos e valores apresentados.

## 8. Segmentações da Visão Geral

A página de Visão Geral utiliza quatro segmentações principais.

| Segmentação | Finalidade |
|---|---|
| Mês | Contextualização temporal dos resultados. |
| Nº PONTO | Seleção individual dos pontos. |
| DESCRIÇÃO DO PONTO | Identificação dos pontos por descrição. |
| Status Tendência | Seleção conforme a classificação de tendência. |

A organização das segmentações no cabeçalho permite preservar a área central para apresentação dos indicadores.

A utilização conjunta dos filtros possibilita diferentes níveis de exploração das informações.

O comportamento de cada visual depende das configurações de interação e do contexto de avaliação das medidas.

## 9. Distribuição das não conformidades por ponto

A visualização intitulada `Qtd NC por Ponto` apresenta a distribuição das não conformidades entre os pontos de monitoramento.

A representação utiliza:

- Identificação dos pontos no eixo horizontal.
- Quantidade de não conformidades como valor analítico.
- Linha de representação na cor laranja.
- Rótulos quantitativos.
- Organização dos pontos conforme os valores apresentados.

A visualização permite identificar os pontos com maior quantidade de ocorrências no contexto exibido.

Como o eixo horizontal representa identificadores de pontos, o gráfico demonstra uma distribuição categórica e não uma evolução cronológica.

A utilização de linhas suavizadas possui finalidade visual e não representa a existência de valores intermediários entre os pontos.

## 10. Distribuição das não conformidades por análise

A página de Visão Geral também apresenta uma visualização destinada à distribuição das não conformidades entre os tipos de análises microbiológicas.

A estrutura permite identificar quais análises concentram maior quantidade de ocorrências no contexto apresentado.

Entre suas aplicações estão:

- Comparação entre tipos de análises.
- Identificação das análises com maior quantidade de ocorrências.
- Contextualização das não conformidades.
- Apoio à investigação microbiológica.

Na versão visualizada, o gráfico possui o título `Qtd NC por Mês`, embora o eixo horizontal apresente categorias de análises microbiológicas.

Recomenda-se adequar o título para `Qtd NC por Análise`, preservando a correspondência entre o conteúdo apresentado e sua identificação.

## 11. Análise de tendência

### 11.1. Visualização gráfica

A página de Visão Geral contempla uma visualização intitulada `Análise de Tendência`.

Na versão documentada, o gráfico apresenta identificadores de pontos no eixo horizontal e quantidades de ocorrências associadas.

A representação permite observar a distribuição dos valores entre os pontos exibidos.

Entretanto, a inclinação da linha não deve ser interpretada isoladamente como uma tendência temporal, considerando que o eixo horizontal não representa datas ou períodos.

### 11.2. Classificação de tendência

Além da representação gráfica, o relatório contempla uma estrutura de classificação individualizada dos pontos.

Essa classificação está associada aos indicadores consolidados e à segmentação de status de tendência.

Entre as classificações identificadas na interface estão:

- Ascendente.
- Descendente.
- Oscilante.

As classificações ascendente e descendente são evidenciadas pelos respectivos cartões de indicadores.

A classificação oscilante está presente na tabela de detalhamento dos pontos.

A metodologia utilizada para determinar cada classificação deve ser documentada a partir das expressões originais do modelo.

### 11.3. Interpretação

A classificação de tendência deve considerar os critérios efetivamente utilizados nos cálculos.

Devem ser conferidos:

- Período de avaliação.
- Quantidade de registros considerados.
- Critérios de comparação.
- Tratamento de períodos sem registros.
- Condições de classificação ascendente.
- Condições de classificação descendente.
- Condições de classificação oscilante.
- Tratamento de empates.
- Comportamento dos filtros.

A documentação visual não substitui a validação das regras analíticas implementadas.

## 12. Tabela de classificação dos pontos

A página de Visão Geral contempla uma tabela destinada à identificação individualizada das classificações de tendência.

### 12.1. Campos apresentados

| Campo | Finalidade |
|---|---|
| Nº PONTO | Identificação individual do ponto. |
| DESCRIÇÃO DO PONTO | Contextualização do equipamento ou local monitorado. |
| Tendência | Classificação analítica associada ao ponto. |

### 12.2. Aplicação

A tabela permite:

- Identificar os pontos associados às classificações.
- Consultar as descrições.
- Complementar os cartões de indicadores.
- Contextualizar os resultados.
- Explorar os pontos por meio das segmentações.
- Apoiar a investigação de alterações no comportamento microbiológico.

A estrutura apresenta recursos de rolagem, permitindo consultar uma quantidade de registros superior à área inicialmente visível.

### 12.3. Linha de totalização

Na versão documentada, a tabela apresenta uma linha de totalização para a classificação de tendência.

Recomenda-se verificar se a classificação exibida no total possui significado analítico válido para o conjunto de pontos.

Caso a classificação seja destinada exclusivamente à análise individual, a totalização poderá ser desabilitada ou tratada na expressão correspondente.

## 13. Páginas setoriais

### 13.1. Finalidade

As páginas setoriais foram desenvolvidas para permitir o acompanhamento individualizado das áreas industriais.

Cada página integra a representação gráfica do setor aos registros microbiológicos e indicadores correspondentes.

A arquitetura permite que o usuário consulte simultaneamente a localização física dos pontos e os resultados associados.

### 13.2. Padronização das páginas

A estrutura de referência contempla:

- Cabeçalho institucional.
- Botão de retorno.
- Segmentação por mês.
- Representação gráfica do setor.
- Pontos de monitoramento identificados.
- Classificação dinâmica por cores.
- Tabela de resultados microbiológicos.
- Gráfico de não conformidades por ponto.
- Gráfico de não conformidades por mês.
- Tooltips personalizados.

As representações gráficas variam conforme as características físicas de cada setor.

### 13.3. Organização visual

```text
+------------------------------------------------------+
| Identidade institucional | Retorno | Filtro de mês   |
+--------------------------+---------------------------+
|                          | Tabela de resultados      |
|                          +---------------------------+
|                          |                           |
| Planta industrial        | Qtd NC por Ponto          |
|                          |                           |
| Pontos interativos       +---------------------------+
|                          |                           |
|                          | Qtd NC por Mês            |
|                          |                           |
+--------------------------+---------------------------+
```

A planta ocupa a área lateral esquerda, enquanto as informações analíticas são apresentadas na área direita.

Essa distribuição permite preservar a legibilidade da representação espacial e disponibilizar os indicadores complementares na mesma página.

## 14. Representações gráficas setoriais

### 14.1. Desenvolvimento

As representações gráficas foram preparadas a partir dos arquivos técnicos da planta industrial.

O processo contemplou:

- Utilização de arquivos DWG.
- Preparação no ZWCAD e DWG TrueView.
- Exportação em PDF.
- Conversão para JPG.
- Preparação gráfica no Figma.
- Posicionamento dos pontos.
- Exportação em SVG.
- Edição manual do código SVG/XML.
- Integração com o Synoptic Panel.

A metodologia detalhada encontra-se no arquivo `mapeamento-espacial.md`.

### 14.2. Identificação visual dos pontos

Os pontos de monitoramento são representados por elementos gráficos posicionados conforme a localização física correspondente.

A representação permite identificar:

- Equipamentos.
- Esteiras.
- Superfícies.
- Áreas de monitoramento.
- Pontos de coleta.
- Estruturas complementares.

As identificações textuais presentes nas plantas auxiliam na localização dos pontos.

### 14.3. Classificação visual

Os elementos gráficos recebem classificações por cores conforme o histórico de não conformidades.

A utilização das cores permite identificar rapidamente os pontos com maior quantidade de ocorrências.

### 14.4. Recursos de exploração

A representação gráfica disponibiliza recursos de ampliação e exploração do mapa, conforme a configuração do visual.

Esses recursos auxiliam na consulta de áreas com maior concentração de equipamentos e pontos de monitoramento.

## 15. Tabela de resultados microbiológicos

As páginas setoriais apresentam tabelas destinadas ao detalhamento dos registros microbiológicos.

### 15.1. Campos apresentados

| Campo | Finalidade |
|---|---|
| Data | Identificação temporal do registro. |
| DESCRIÇÃO DO PONTO | Identificação do local monitorado. |
| ANÁLISE | Identificação da análise microbiológica. |
| RESULTADO (C/NC) | Classificação do resultado. |
| Nº DE R.A. (Quando aplicável) | Referência ao registro de R.A. |

A estrutura permite consultar informações individualizadas relacionadas às ocorrências microbiológicas.

### 15.2. Aplicação

A tabela complementa os indicadores consolidados e o mapeamento espacial.

Sua utilização permite:

- Consultar os registros associados ao setor.
- Identificar a data das ocorrências.
- Identificar o tipo de análise.
- Consultar a classificação do resultado.
- Identificar registros de R.A., quando aplicável.
- Apoiar a investigação das não conformidades.

O comportamento da tabela depende dos filtros e das configurações de interação da página.

## 16. Gráfico de não conformidades por ponto

As páginas setoriais apresentam a visualização `Qtd NC por Ponto`.

A estrutura permite comparar as quantidades de não conformidades associadas aos pontos do setor.

Entre suas características estão:

- Descrição dos pontos no eixo horizontal.
- Quantidade de não conformidades.
- Linha de representação na cor laranja.
- Rótulos quantitativos.
- Apresentação dos pontos conforme o contexto da página.

A visualização complementa o mapeamento espacial, permitindo identificar quantitativamente as diferenças entre os pontos.

Por utilizar categorias de pontos, a linha não representa uma sequência temporal.

## 17. Gráfico de não conformidades por mês

As páginas setoriais apresentam a visualização `Qtd NC por Mês`.

Sua finalidade consiste em disponibilizar a distribuição temporal das não conformidades.

A visualização permite:

- Identificar os meses com ocorrências.
- Acompanhar o comportamento dos resultados.
- Comparar períodos.
- Identificar concentrações temporais.
- Apoiar a investigação de recorrências.

A representação utiliza os meses como eixo temporal e a quantidade de não conformidades como valor analítico.

Na página utilizada como referência, os meses estão apresentados em ordem cronológica, acompanhados de uma categoria em branco.

A existência dessa categoria deve ser investigada considerando os registros de origem, a dimensão Calendário e os relacionamentos.

## 18. Tooltips personalizados

### 18.1. Finalidade

Os tooltips personalizados foram desenvolvidos para disponibilizar informações complementares durante a interação com os pontos de monitoramento.

A utilização desse recurso permite ampliar o detalhamento analítico sem aumentar permanentemente a quantidade de componentes apresentados nas páginas.

### 18.2. Acionamento

Ao posicionar o cursor sobre determinado ponto representado no Synoptic Panel, o relatório apresenta uma estrutura complementar de informações.

O conteúdo é contextualizado conforme o elemento gráfico associado.

### 18.3. Estrutura do tooltip

O tooltip documentado contempla dois componentes principais.

**Tabela de detalhamento:**

- Análise.
- Qtd NC.
- Data.
- Total de não conformidades.

**Visualização temporal:**

- Quantidade de não conformidades por mês.
- Identificação do período correspondente.
- Representação gráfica das ocorrências.

### 18.4. Organização visual

```text
+--------------------------------------+
| Análise       | Qtd NC | Data        |
|--------------------------------------|
| Registro A    |   1    | Data        |
|--------------------------------------|
| Total         |   1                  |
+--------------------------------------+
|                                      |
|          Qtd NC por Mês              |
|                                      |
|                 ●                    |
|                                      |
|               Março                  |
+--------------------------------------+
```

Os valores apresentados possuem finalidade demonstrativa.

### 18.5. Integração com o modelo

O funcionamento dos tooltips depende da correspondência entre:

- Identificador gráfico.
- Tabela auxiliar setorial.
- Mapeamento Geral.
- Registros microbiológicos.
- Relacionamentos.
- Medidas DAX.
- Contexto de filtragem.

A integração permite consultar informações específicas sem necessidade de abandonar a página setorial.

## 19. Navegação e interatividade

O relatório utiliza diferentes recursos de navegação e exploração das informações.

Entre os recursos desenvolvidos estão:

- Navegação pela planta geral.
- Menu de páginas.
- Botões de retorno.
- Segmentações de dados.
- Seleção de elementos gráficos.
- Tooltips personalizados.
- Recursos de detalhamento entre páginas.
- Ampliação das representações gráficas.

A integração desses componentes permite diferentes formas de exploração do relatório.

### 19.1. Navegação entre páginas

Os recursos de navegação permitem acessar as páginas correspondentes aos setores e retornar às estruturas de referência.

### 19.2. Interação com os mapas

A seleção dos elementos gráficos permite contextualizar as informações conforme as configurações de interação estabelecidas.

### 19.3. Interação com filtros

As segmentações permitem restringir o contexto das informações conforme os critérios disponibilizados em cada página.

### 19.4. Detalhamento complementar

Os recursos de tooltip e detalhamento entre páginas permitem consultar informações adicionais sem comprometer a organização da interface principal.

## 20. Níveis de exploração analítica

A arquitetura visual contempla diferentes níveis de exploração.

| Nível | Estrutura | Finalidade |
|---|---|---|
| 1 | Planta geral | Identificação e navegação espacial. |
| 2 | Visão Geral | Acompanhamento consolidado dos indicadores. |
| 3 | Página setorial | Análise individualizada das áreas. |
| 4 | Ponto de monitoramento | Identificação física e classificação visual. |
| 5 | Tooltip e registros | Detalhamento microbiológico e temporal. |

A organização permite que o usuário acesse informações com diferentes níveis de profundidade conforme sua necessidade.

## 21. Integração entre design e regras de negócio

O desenvolvimento visual considera as particularidades do monitoramento microbiológico.

Entre os critérios relevantes estão:

- Diferentes frequências de coleta.
- Múltiplas análises por ponto.
- Preservação do histórico.
- Identificação da condição microbiológica recente.
- Diferenciação entre quantidade absoluta e proporcional.
- Identificação individual dos pontos.
- Acompanhamento das não conformidades.
- Classificação de tendências.
- Identificação de reincidências.

A representação gráfica deve preservar o significado dos indicadores e evitar interpretações incompatíveis com as regras operacionais.

A classificação visual por cores representa o histórico quantitativo das ocorrências, não necessariamente a condição microbiológica atual.

## 22. Experiência do usuário

O desenvolvimento da interface buscou facilitar a utilização do relatório pelos profissionais envolvidos no acompanhamento microbiológico.

Entre os princípios considerados estão:

- Organização hierárquica das informações.
- Padronização entre páginas.
- Identificação visual dos indicadores.
- Navegação intuitiva.
- Redução da necessidade de consultas manuais.
- Disponibilização de informações contextuais.
- Separação entre visão consolidada e detalhamento.
- Utilização de elementos gráficos representativos.
- Preservação da legibilidade.
- Consistência das classificações visuais.

A utilização da planta industrial como interface de navegação aproxima a estrutura analítica do contexto operacional dos usuários.

## 23. Integração com o Power BI Service

O relatório é disponibilizado por meio do Power BI Service.

A publicação permite o acesso às páginas, indicadores, segmentações e recursos de interação conforme as permissões estabelecidas.

A disponibilização dos dados depende da atualização bem-sucedida do modelo semântico.

A manutenção das visualizações deve considerar:

- Permissões de acesso.
- Disponibilidade das fontes.
- Funcionamento das atualizações.
- Compatibilidade dos visuais personalizados.
- Funcionamento dos tooltips.
- Integridade dos recursos de navegação.
- Disponibilidade dos arquivos gráficos.

## 24. Manutenção das visualizações

Antes de realizar alterações no design ou nas estruturas analíticas, recomenda-se:

1. Identificar a finalidade da visualização.
2. Conferir as medidas utilizadas.
3. Verificar os campos associados.
4. Avaliar as interações existentes.
5. Conferir os filtros.
6. Preservar a padronização visual.
7. Verificar a classificação por cores.
8. Conferir os identificadores gráficos.
9. Testar os tooltips.
10. Validar os botões de navegação.
11. Comparar os resultados anteriores e posteriores.
12. Testar o relatório publicado.
13. Registrar as alterações realizadas.

A alteração de uma medida ou relacionamento pode impactar simultaneamente diferentes páginas e visualizações.

## 25. Pontos de atenção identificados

A análise das representações disponibilizadas permitiu identificar aspectos que devem ser considerados durante a manutenção.

| Item | Situação observada | Recomendação |
|---|---|---|
| Legenda de cores | Faixa roxa identificada como mais de 9 | Conferir o tratamento de exatamente nove ocorrências. |
| Gráfico da Visão Geral | Título mensal com categorias de análises | Adequar o título ao conteúdo apresentado. |
| Análise de Tendência | Eixo horizontal composto por pontos | Diferenciar distribuição categórica de tendência temporal. |
| Gráficos por ponto | Utilização de linhas suavizadas | Avaliar gráficos de barras para comparação categórica. |
| Categoria em branco | Presente no gráfico mensal setorial | Investigar a origem dos registros sem correspondência temporal. |
| Totalização da tendência | Classificação textual apresentada no total | Verificar o significado analítico da totalização. |
| Indicadores de tendência | Classificações disponibilizadas na interface | Documentar as expressões e os critérios originais. |
| Pontos reincidentes | Indicador disponibilizado na Visão Geral | Formalizar a definição analítica de reincidência. |
| Indicadores percentuais | Percentuais consolidados disponibilizados | Conferir denominadores e critérios de contagem. |
| Classificação por cores | Dependência de cores para identificação | Avaliar recursos complementares de acessibilidade. |

Os pontos apresentados constituem recomendações de conferência e aprimoramento, não necessariamente falhas nos cálculos implementados.

## 26. Riscos relacionados à visualização

| Risco | Consequência potencial |
|---|---|
| Título incompatível com os dados | Interpretação incorreta do indicador. |
| Classificação visual inadequada | Identificação incorreta das ocorrências. |
| Tooltip com contexto incorreto | Apresentação de informações de outro ponto. |
| Falha na navegação | Dificuldade de acesso às páginas. |
| Planta desatualizada | Representação física incompatível. |
| Identificador gráfico incorreto | Associação dos resultados ao ponto errado. |
| Filtros inconsistentes | Resultados incompatíveis entre visualizações. |
| Ausência de dados interpretada como conformidade | Conclusão microbiológica indevida. |
| Indicadores sem definição formal | Interpretação inadequada dos resultados. |
| Falha de atualização | Apresentação de informações desatualizadas. |
| Alteração indevida do design | Comprometimento da padronização. |

## 27. Diferenciais técnicos

- Desenvolvimento de interface baseada na estrutura física industrial.
- Integração entre indicadores e mapeamento espacial.
- Utilização de plantas industriais interativas.
- Desenvolvimento de representações setoriais.
- Aplicação dinâmica de classificações por cores.
- Desenvolvimento de indicadores quantitativos.
- Desenvolvimento de indicadores proporcionais.
- Classificação de tendências.
- Identificação de pontos reincidentes.
- Segmentação por status de tendência.
- Desenvolvimento de tabelas de classificação individualizada.
- Desenvolvimento de tooltips personalizados.
- Integração entre mapas, gráficos e tabelas.
- Navegação entre diferentes níveis de detalhamento.
- Padronização da identidade visual.
- Aplicação de Business Intelligence ao Controle de Qualidade Industrial.

## 28. Possíveis melhorias futuras

- Desenvolvimento de indicadores proporcionais individualizados por ponto.
- Desenvolvimento de análises de Pareto.
- Aprimoramento das representações temporais de tendência.
- Formalização dos critérios de classificação de tendência.
- Formalização dos critérios de reincidência.
- Desenvolvimento de indicadores de cobertura de monitoramento.
- Acompanhamento das recoletas pendentes.
- Identificação de pontos sem monitoramento.
- Desenvolvimento de indicadores de qualidade dos dados.
- Monitoramento automatizado das atualizações.
- Desenvolvimento de alertas.
- Aprimoramento da acessibilidade das classificações visuais.
- Desenvolvimento de recursos complementares de detalhamento.
- Aprimoramento da documentação das interações.
- Desenvolvimento de um dicionário de indicadores.
- Versionamento das representações gráficas.

As melhorias apresentadas constituem possibilidades de evolução e não necessariamente funcionalidades implementadas.

## 29. Competências técnicas aplicadas

- Business Intelligence.
- Power BI Desktop.
- Power BI Service.
- Design de dashboards.
- Visualização de dados.
- Design de interfaces analíticas.
- Organização hierárquica das informações.
- Desenvolvimento de indicadores.
- Linguagem DAX.
- Modelagem dimensional.
- Análise de tendências.
- Análise de recorrências.
- Formatação condicional.
- Mapeamento espacial.
- Synoptic Panel.
- Figma.
- SVG e XML.
- Desenvolvimento de tooltips.
- Navegação interativa.
- Controle de Qualidade Industrial.
- Monitoramento microbiológico.
- Documentação técnica.

## 30. Evidências visuais do projeto

A documentação visual utiliza páginas representativas da arquitetura desenvolvida.

As evidências contemplam:

1. Página inicial com representação geral da planta industrial.
2. Página de Visão Geral com indicadores consolidados.
3. Página setorial com demonstração do tooltip personalizado.
4. Página setorial com mapa, tabela e gráficos.
5. Representação gráfica complementar de outro setor.

A utilização de páginas representativas permite demonstrar a metodologia de desenvolvimento sem necessidade de reproduzir individualmente todas as páginas existentes.

Para a documentação interna, as evidências podem ser complementadas pelos arquivos originais e pelo relatório publicado.

## 31. Confidencialidade

As representações industriais, resultados microbiológicos, identificadores dos pontos, registros de R.A., logotipos institucionais e demais informações corporativas devem permanecer protegidos.

A disponibilização pública de capturas de tela, arquivos PDF, plantas industriais ou representações gráficas depende da autorização aplicável.

Para fins de portfólio profissional, recomenda-se utilizar dados fictícios e representações gráficas simplificadas.

A documentação apresenta a arquitetura visual, os recursos desenvolvidos e a metodologia utilizada, preservando a confidencialidade das informações operacionais.

## 32. Autoria

**Anne Caroline Marquez Bragante**

Desenvolvimento de soluções de Business Intelligence aplicadas ao Controle de Qualidade Industrial, com integração entre análise de dados, design de interfaces, monitoramento microbiológico e mapeamento espacial interativo.
