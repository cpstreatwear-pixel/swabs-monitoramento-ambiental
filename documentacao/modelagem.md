# Modelagem de Dados — BI Monitoramento de Swabs

## 1. Visão geral

A modelagem de dados do BI de Monitoramento de Swabs foi desenvolvida com base nos princípios da modelagem dimensional, utilizando uma tabela fato central, dimensões analíticas e tabelas auxiliares destinadas ao mapeamento espacial da estrutura industrial.

A arquitetura permite integrar os registros de monitoramento microbiológico às informações temporais, aos tipos de análises, aos turnos e à localização física dos pontos de coleta.

Além da estrutura analítica convencional, o modelo contempla relacionamentos específicos destinados ao funcionamento das representações gráficas interativas desenvolvidas com o Synoptic Panel.

## 2. Objetivos da modelagem

- Centralizar os registros de monitoramento microbiológico.
- Organizar as informações em estruturas analíticas.
- Garantir a identificação individual dos pontos de coleta.
- Possibilitar a análise por período, turno e tipo de análise.
- Integrar os registros microbiológicos às plantas industriais.
- Permitir a propagação dos filtros entre as tabelas.
- Apoiar o desenvolvimento das medidas DAX.
- Possibilitar a navegação entre setores e pontos de monitoramento.
- Facilitar a manutenção e evolução do modelo.
- Preservar a integridade dos relacionamentos.

## 3. Arquitetura dimensional

O modelo possui uma estrutura central baseada no conceito de esquema estrela (Star Schema), complementada por tabelas auxiliares de mapeamento espacial.

A arquitetura é composta por três grupos principais:

| Grupo | Finalidade |
|---|---|
| Tabela fato | Armazenamento dos registros de monitoramento microbiológico. |
| Dimensões analíticas | Contextualização dos registros por data, análise, turno e ponto. |
| Tabelas auxiliares | Integração dos pontos de monitoramento às representações gráficas dos setores. |

A presença das tabelas auxiliares amplia a estrutura dimensional convencional, permitindo atender às necessidades específicas de interação com os arquivos SVG.

## 4. Tabela fato

### 4.1. DADOS - GERAL

A tabela `DADOS - GERAL` constitui a principal estrutura de armazenamento dos registros de monitoramento microbiológico.

Sua finalidade é disponibilizar as informações operacionais utilizadas no desenvolvimento dos indicadores e visualizações.

Entre as informações contempladas estão:

- Número do ponto de coleta.
- Descrição do ponto.
- Data da coleta.
- Tipo de análise microbiológica.
- Resultado da análise.
- Classificação de conformidade.
- Turno.
- Localização do ponto.
- Número da R.A., quando aplicável.
- Informações complementares provenientes da origem.

### 4.2. Granularidade

A granularidade da tabela fato está associada aos registros individuais de monitoramento microbiológico.

Um mesmo ponto pode apresentar múltiplos registros em decorrência de:

- Diferentes datas de coleta.
- Diferentes tipos de análises.
- Diferentes turnos.
- Frequências específicas de monitoramento.
- Novas coletas.
- Recoletas decorrentes de resultados não conformes.

A repetição do número do ponto na tabela fato é esperada e não representa necessariamente uma duplicidade.

A identificação de duplicidades deve considerar o conjunto de informações que caracteriza cada registro.

### 4.3. Aplicação analítica

A tabela fato constitui a principal referência para desenvolvimento dos indicadores relacionados a:

- Quantidade de resultados conformes.
- Quantidade de resultados não conformes.
- Histórico de análises.
- Distribuição temporal das ocorrências.
- Não conformidades por ponto.
- Não conformidades por tipo de análise.
- Não conformidades por setor.
- Última coleta.
- Última análise.
- Condição microbiológica mais recente.

## 5. Dimensões analíticas

### 5.1. Calendário

A dimensão `Calendário` foi incorporada ao modelo para organização e contextualização temporal dos registros.

Sua finalidade é permitir a análise das informações conforme diferentes períodos.

A dimensão possibilita:

- Segmentação por data.
- Segmentação por mês.
- Contextualização anual.
- Organização cronológica dos resultados.
- Análise da evolução das não conformidades.
- Desenvolvimento de indicadores temporais.
- Comparação entre períodos.

O relacionamento com a tabela fato utiliza a data de coleta como referência temporal.

A dimensão Calendário possui relacionamento ativo, com cardinalidade de um para muitos e direção de filtragem da dimensão para a tabela fato.

### 5.2. Dim Análises

A dimensão `Dim Análises` possui a finalidade de identificar e contextualizar os diferentes tipos de análises microbiológicas realizadas.

A utilização de uma dimensão específica permite:

- Organizar os tipos de análises.
- Padronizar a identificação das análises.
- Facilitar a aplicação de filtros.
- Analisar a distribuição das não conformidades.
- Comparar resultados entre diferentes análises.
- Apoiar a manutenção do cadastro analítico.

O relacionamento utiliza o identificador correspondente ao tipo de análise.

A dimensão possui relacionamento ativo, com cardinalidade de um para muitos e direção de filtragem da dimensão para a tabela fato.

### 5.3. dTurno

A dimensão `dTurno` foi desenvolvida para contextualização dos registros conforme os turnos de coleta.

Sua utilização permite:

- Segmentação dos resultados por turno.
- Comparação entre turnos.
- Identificação da distribuição das ocorrências.
- Contextualização dos registros operacionais.
- Desenvolvimento de análises específicas.

Um mesmo ponto pode ser monitorado em diferentes turnos.

O relacionamento possui cardinalidade de um para muitos, encontra-se ativo e utiliza direção de filtragem da dimensão para a tabela fato.

### 5.4. Mapeamento Geral

A tabela `Mapeamento Geral` constitui a principal dimensão de identificação dos pontos de monitoramento microbiológico.

Essa estrutura centraliza o cadastro dos pontos existentes na planta industrial.

Cada número de ponto é representado de maneira única na tabela, sem duplicidade do identificador.

Sua finalidade é integrar as informações operacionais à localização física dos pontos.

Entre suas principais aplicações estão:

- Identificação individual dos pontos.
- Associação dos pontos aos registros microbiológicos.
- Contextualização das descrições.
- Identificação da localização.
- Integração com as tabelas setoriais.
- Associação aos elementos gráficos.
- Propagação dos filtros.
- Desenvolvimento dos indicadores espaciais.

O relacionamento com a tabela `DADOS - GERAL` utiliza o número do ponto como identificador.

A cardinalidade é de um para muitos, considerando que um ponto cadastrado pode possuir diversos registros de monitoramento.

O relacionamento encontra-se ativo e possui direção de filtragem da dimensão para a tabela fato.

## 6. Tabelas auxiliares de mapeamento espacial

### 6.1. Finalidade

As tabelas auxiliares foram desenvolvidas para atender às necessidades específicas de integração com o Synoptic Panel.

Cada tabela setorial representa os pontos associados à respectiva área industrial.

Essas tabelas são utilizadas diretamente nas páginas correspondentes aos setores, permitindo a associação entre os elementos gráficos dos arquivos SVG e os registros existentes no modelo.

A estrutura possibilita:

- Individualização dos setores.
- Organização dos pontos de monitoramento.
- Integração com diferentes arquivos SVG.
- Aplicação de filtros específicos.
- Desenvolvimento de mapas setoriais.
- Classificação visual dos pontos.
- Interação com os registros microbiológicos.
- Desenvolvimento de páginas de detalhamento.

### 6.2. Estrutura das tabelas setoriais

As tabelas setoriais utilizam o cadastro de pontos como referência para identificação dos elementos associados a cada representação gráfica.

A tabela `Mapeamento Geral` centraliza todos os pontos de monitoramento, enquanto as tabelas setoriais disponibilizam os pontos necessários ao funcionamento de cada página.

A separação permite utilizar diferentes representações gráficas sem comprometer a centralização do cadastro geral.

Cada tabela setorial possui aplicação específica no Synoptic Panel da respectiva página.

### 6.3. Relacionamentos setoriais

Os relacionamentos entre as tabelas setoriais e a tabela `Mapeamento Geral` utilizam, predominantemente, cardinalidade de um para um e direção de filtragem bidirecional.

Essa configuração permite a integração entre os pontos presentes nas representações gráficas e os registros microbiológicos associados.

A seleção de um ponto no mapa pode contextualizar as informações analíticas apresentadas na página, conforme as configurações de interação dos visuais.

A utilização de relacionamentos bidirecionais está associada às necessidades específicas do mapeamento espacial.

Essa configuração deve ser avaliada cuidadosamente durante alterações no modelo, considerando a possibilidade de criação de caminhos de filtragem ambíguos.

### 6.4. Mãos entrada geral

A tabela `Mãos entrada geral` integra a estrutura de tabelas auxiliares utilizadas no mapeamento espacial.

Sua finalidade segue a mesma lógica das demais tabelas setoriais, disponibilizando os pontos correspondentes à respectiva representação gráfica.

Não constitui uma tabela fato independente.

Sua utilização está associada à integração dos pontos de monitoramento com o Synoptic Panel e às necessidades de contextualização das informações de localização.

A configuração de seus relacionamentos possui particularidades relacionadas aos campos de localização, que devem ser preservadas durante a manutenção do modelo.

### 6.5. Setores em Comum

A tabela `Setores em Comum` integra a estrutura complementar de mapeamento espacial.

Sua utilização permite atender às necessidades de organização e contextualização dos pontos associados às representações gráficas correspondentes.

O modelo contempla um relacionamento ativo entre essa tabela e a tabela `Mapeamento Geral`, além de um relacionamento inativo com a tabela `Mãos entrada geral`.

A existência de um relacionamento inativo deve ser considerada durante alterações na arquitetura, evitando a criação de caminhos de filtragem conflitantes.

## 7. Relacionamentos do modelo

### 7.1. Relacionamentos dimensionais

| Dimensão | Tabela fato | Cardinalidade | Direção | Status |
|---|---|---|---|---|
| Calendário | DADOS - GERAL | 1:N | Unidirecional | Ativo |
| Dim Análises | DADOS - GERAL | 1:N | Unidirecional | Ativo |
| dTurno | DADOS - GERAL | 1:N | Unidirecional | Ativo |
| Mapeamento Geral | DADOS - GERAL | 1:N | Unidirecional | Ativo |

Os relacionamentos dimensionais permitem que as seleções realizadas nas dimensões contextualizem os registros da tabela fato.

### 7.2. Relacionamentos de mapeamento espacial

| Estrutura | Cardinalidade predominante | Direção | Status |
|---|---|---|---|
| Mapeamento Geral e tabelas setoriais | 1:1 | Bidirecional | Ativo |
| Mapeamento Geral e Setores em Comum | 1:1 | Bidirecional | Ativo |
| Setores em Comum e Mãos entrada geral | Relacionamento auxiliar | Conforme configuração do modelo | Inativo |

A tabela `Mãos entrada geral` também possui relacionamento auxiliar com `Mapeamento Geral`, utilizando informações de localização.

A configuração detalhada desse relacionamento deve ser consultada diretamente no modelo semântico antes de qualquer alteração.

## 8. Representação conceitual do modelo

```text
                    Calendário
                         |
                         v
Dim Análises ----> DADOS - GERAL <---- dTurno
                         ^
                         |
                  Mapeamento Geral
                         |
                         |
             Tabelas auxiliares setoriais
                         |
                         v
                   Synoptic Panel
                         |
                         v
              Representações gráficas
```

A representação apresenta a integração conceitual entre a estrutura dimensional e o mapeamento espacial.

Os arquivos SVG e o Synoptic Panel constituem componentes da camada de visualização e não tabelas físicas do modelo semântico.

## 9. Identificadores e chaves

### 9.1. Número do ponto

O número do ponto constitui o principal identificador utilizado na integração espacial.

Esse campo permite associar:

- Cadastro geral dos pontos.
- Registros de monitoramento microbiológico.
- Tabelas auxiliares.
- Elementos gráficos.
- Indicadores de conformidade.
- Histórico de não conformidades.

A unicidade do número do ponto na tabela `Mapeamento Geral` é fundamental para manutenção dos relacionamentos.

### 9.2. Identificador da análise

O identificador da análise permite associar os registros microbiológicos à dimensão `Dim Análises`.

A consistência desse campo é necessária para garantir a correta distribuição dos indicadores por tipo de análise.

### 9.3. Data de coleta

A data de coleta permite estabelecer a integração entre os registros microbiológicos e a dimensão Calendário.

A compatibilidade dos tipos de dados e a validade das datas são necessárias para o correto funcionamento das análises temporais.

### 9.4. Identificação do turno

O identificador do turno permite contextualizar os registros conforme o período operacional correspondente.

A padronização desse campo contribui para a correta propagação dos filtros.

### 9.5. Identificadores gráficos

Os arquivos SVG possuem identificadores atribuídos aos elementos gráficos utilizados na representação dos pontos e setores.

Esses identificadores devem ser compatíveis com os valores utilizados na configuração do Synoptic Panel.

A correspondência entre os identificadores gráficos e os campos utilizados no modelo é fundamental para garantir o funcionamento da interatividade.

O identificador gráfico não precisa ser necessariamente idêntico ao número do ponto, desde que exista uma correspondência adequada na estrutura utilizada pelo visual.

## 10. Integração com o Synoptic Panel

A integração entre o modelo semântico e o Synoptic Panel constitui uma etapa fundamental da arquitetura do projeto.

O funcionamento considera a associação entre os elementos gráficos e os campos utilizados na identificação dos pontos.

```text
Elemento gráfico SVG
         |
         v
Identificador gráfico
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
Medidas DAX e indicadores
```

Essa estrutura permite utilizar os registros microbiológicos para contextualização dinâmica dos elementos gráficos.

A integração possibilita:

- Identificação dos pontos.
- Aplicação de classificação por cores.
- Exibição de informações complementares.
- Seleção individual dos pontos.
- Contextualização das tabelas de resultados.
- Interação com gráficos.
- Análise do histórico de ocorrências.
- Desenvolvimento de tooltips personalizados.

## 11. Propagação dos filtros

A propagação dos filtros ocorre conforme os relacionamentos estabelecidos no modelo.

### 11.1. Filtragem temporal

A seleção de períodos na dimensão Calendário contextualiza os registros microbiológicos e as medidas associadas.

### 11.2. Filtragem por análise

A seleção de um tipo de análise permite contextualizar os registros relacionados à respectiva classificação microbiológica.

### 11.3. Filtragem por turno

A seleção de um turno permite restringir os registros ao contexto operacional correspondente.

### 11.4. Filtragem espacial

A seleção de um ponto no Synoptic Panel utiliza a estrutura de mapeamento para contextualizar os registros associados.

O comportamento das visualizações depende dos relacionamentos, das medidas DAX e das configurações de interação estabelecidas em cada página.

### 11.5. Relacionamentos bidirecionais

Os relacionamentos bidirecionais utilizados nas tabelas auxiliares atendem às necessidades específicas do mapeamento espacial.

Sua utilização deve permanecer restrita às situações necessárias, considerando os possíveis impactos sobre:

- Ambiguidade de filtragem.
- Desempenho.
- Contexto de avaliação das medidas.
- Interação entre visualizações.
- Integridade dos resultados apresentados.

## 12. Integração com as medidas DAX

A modelagem disponibiliza a estrutura necessária para desenvolvimento dos indicadores analíticos.

| Medida | Aplicação no modelo |
|---|---|
| Qtd Conforme | Contabilização dos resultados conformes. |
| Qtd Não Conforme | Contabilização dos resultados não conformes. |
| Qtd NC Ano | Contextualização anual das não conformidades. |
| Qtd NC MAPA | Integração dos indicadores de não conformidade ao mapa. |
| Cor NC Ano | Classificação visual dos pontos conforme o histórico anual. |
| Status Análise | Contextualização do status das análises. |
| Status NC | Contextualização das não conformidades. |
| Última Análise | Identificação da análise mais recente. |
| Última Coleta | Identificação da coleta mais recente. |
| Último Status | Identificação da condição de conformidade da análise mais recente. |

O funcionamento dessas medidas depende da correta identificação dos registros, da granularidade das tabelas e da propagação dos filtros.

A documentação detalhada dos indicadores encontra-se no arquivo `medidas-dax.md`.

## 13. Granularidade das estruturas

| Estrutura | Granularidade |
|---|---|
| DADOS - GERAL | Registro de monitoramento microbiológico. |
| Calendário | Data individual. |
| Dim Análises | Identificador de análise. |
| dTurno | Identificador de turno. |
| Mapeamento Geral | Número individual do ponto de monitoramento. |
| Tabelas setoriais | Pontos associados à respectiva representação gráfica. |
| Elementos SVG | Elementos gráficos identificados para interação. |

A diferenciação entre as granularidades é necessária para evitar interpretações incorretas dos indicadores.

A quantidade de registros microbiológicos não representa necessariamente a quantidade de pontos monitorados.

Um ponto pode possuir diversas análises e ocorrências ao longo do período.

## 14. Integridade referencial

A integridade referencial constitui um requisito fundamental para o funcionamento do modelo.

Devem ser considerados:

- Unicidade dos identificadores nas dimensões.
- Compatibilidade dos tipos de dados.
- Existência dos pontos na tabela Mapeamento Geral.
- Correspondência entre os registros e os tipos de análises.
- Correspondência entre as datas de coleta e o Calendário.
- Correspondência entre os registros e os turnos.
- Compatibilidade dos identificadores gráficos.
- Consistência dos relacionamentos setoriais.
- Tratamento de registros sem correspondência.

Registros associados a identificadores inexistentes podem comprometer a distribuição dos resultados e gerar categorias em branco nas visualizações.

A existência dessas categorias deve ser investigada antes de qualquer exclusão ou alteração dos registros.

## 15. Inclusão de novos pontos

A inclusão de novos pontos de monitoramento exige avaliação das diferentes estruturas que compõem a solução.

O procedimento de manutenção deve considerar:

1. Identificação do novo ponto.
2. Verificação da disponibilidade e unicidade do número.
3. Inclusão no cadastro geral de pontos.
4. Associação à respectiva localização.
5. Inclusão na tabela setorial correspondente.
6. Atualização da representação gráfica, quando necessária.
7. Configuração do identificador no arquivo SVG.
8. Atualização do arquivo utilizado no Synoptic Panel.
9. Conferência dos relacionamentos.
10. Validação da associação entre o elemento gráfico e os registros microbiológicos.
11. Conferência dos indicadores e tooltips.
12. Atualização do modelo semântico.

A inclusão do ponto somente na base operacional pode ser insuficiente para garantir sua disponibilização no mapeamento espacial.

## 16. Alteração dos pontos existentes

Alterações nas informações dos pontos devem considerar os impactos sobre o histórico e a representação gráfica.

Entre as situações que exigem atenção estão:

- Alteração do número do ponto.
- Alteração da descrição.
- Mudança de localização.
- Alteração do setor associado.
- Inclusão de novos equipamentos.
- Modificação da estrutura industrial.
- Desativação de pontos.
- Alteração dos identificadores gráficos.

A reutilização de identificadores para representar pontos diferentes pode comprometer a interpretação do histórico microbiológico.

Sempre que necessário, deve ser avaliada uma estratégia de preservação do histórico.

## 17. Riscos e pontos de atenção

| Risco | Consequência potencial |
|---|---|
| Duplicidade de pontos na dimensão | Comprometimento dos relacionamentos. |
| Ponto inexistente no cadastro geral | Registro sem associação dimensional. |
| Identificador SVG incompatível | Falha na associação gráfica. |
| Alteração da cardinalidade | Modificação do comportamento dos filtros. |
| Alteração da direção de filtragem | Resultados inconsistentes nas visualizações. |
| Ativação indevida de relacionamento | Possibilidade de caminhos ambíguos. |
| Data inválida | Comprometimento das análises temporais. |
| Tipo de análise sem correspondência | Distribuição inadequada dos indicadores. |
| Exclusão indevida de registros | Perda de informações históricas. |
| Alteração da estrutura setorial | Falhas na representação espacial. |
| Alteração das bases de origem | Falhas no Power Query ou nos relacionamentos. |
| Reutilização de identificadores | Associação incorreta do histórico de resultados. |

## 18. Manutenção do modelo

A manutenção da arquitetura deve considerar a dependência existente entre as fontes de dados, as consultas, as tabelas dimensionais, os relacionamentos, as medidas DAX e os elementos gráficos.

Alterações realizadas em uma dessas estruturas podem impactar diferentes componentes do relatório.

Antes da publicação de alterações, recomenda-se:

- Conferir os relacionamentos existentes.
- Verificar a unicidade das chaves.
- Validar a correspondência dos pontos.
- Conferir os registros sem associação.
- Testar os filtros.
- Validar os indicadores.
- Conferir as classificações por cores.
- Testar os elementos gráficos.
- Conferir os tooltips.
- Validar a navegação entre páginas.
- Verificar a atualização do modelo.

## 19. Benefícios da arquitetura

- Centralização dos registros microbiológicos.
- Organização dimensional das informações.
- Separação entre registros operacionais e cadastros.
- Identificação individualizada dos pontos.
- Integração entre dados e localização física.
- Reutilização das dimensões analíticas.
- Desenvolvimento de indicadores dinâmicos.
- Análise individualizada dos setores.
- Flexibilidade para inclusão de novos pontos.
- Suporte à investigação de não conformidades.
- Facilidade de exploração das informações.
- Organização das dependências técnicas.

## 20. Diferenciais técnicos

O principal diferencial da arquitetura consiste na integração entre a modelagem dimensional e as estruturas auxiliares de mapeamento espacial.

A solução ultrapassa a utilização convencional de tabelas, gráficos e indicadores, permitindo associar informações microbiológicas à localização física dos pontos monitorados.

Entre os diferenciais estão:

- Estrutura dimensional centralizada.
- Cadastro geral de pontos sem duplicidade.
- Tabelas auxiliares destinadas aos mapas setoriais.
- Relacionamentos específicos para integração espacial.
- Integração com arquivos SVG personalizados.
- Utilização de identificadores gráficos.
- Aplicação de medidas DAX ao mapeamento.
- Classificação dinâmica das não conformidades.
- Interação entre elementos gráficos e registros analíticos.
- Navegação entre diferentes níveis de detalhamento.

## 21. Possíveis melhorias futuras

- Desenvolvimento de um dicionário de dados.
- Documentação individualizada dos campos.
- Monitoramento automatizado da integridade referencial.
- Identificação de pontos sem correspondência.
- Identificação de elementos gráficos sem associação.
- Revisão dos relacionamentos bidirecionais.
- Avaliação de desempenho do modelo.
- Desenvolvimento de indicadores de cobertura de monitoramento.
- Versionamento do cadastro de pontos.
- Controle histórico das alterações de localização.
- Desenvolvimento de procedimentos automatizados de validação.
- Aprimoramento da governança das estruturas dimensionais.

As melhorias apresentadas constituem possibilidades de evolução e não representam necessariamente funcionalidades já implementadas.

## 22. Confidencialidade

A documentação apresenta a arquitetura conceitual e técnica do modelo de dados desenvolvido para monitoramento microbiológico industrial.

Os registros operacionais, identificadores internos, resultados microbiológicos, plantas industriais e demais informações corporativas devem permanecer protegidos.

A disponibilização pública dessas informações depende da autorização aplicável.

A estrutura apresentada possui finalidade técnica, demonstrativa e de transferência de conhecimento.
