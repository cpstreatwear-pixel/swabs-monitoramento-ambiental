# Mapeamento Espacial — BI Monitoramento de Swabs

## 1. Visão geral

O mapeamento espacial constitui um dos principais diferenciais técnicos do BI de Monitoramento de Swabs.

A solução foi desenvolvida com o objetivo de integrar os registros de monitoramento microbiológico à representação física da planta industrial, permitindo a identificação visual dos pontos de coleta e a contextualização dos resultados conforme sua localização.

O desenvolvimento contemplou a utilização de ferramentas de desenho técnico, edição gráfica, manipulação de arquivos vetoriais, edição manual de código SVG/XML e integração com o Microsoft Power BI por meio do Synoptic Panel by OKViz.

A arquitetura permite transformar uma representação originalmente estática da planta industrial em um recurso analítico interativo, associado diretamente aos registros microbiológicos.

## 2. Objetivos do mapeamento espacial

- Representar visualmente a estrutura industrial.
- Identificar a localização física dos pontos de monitoramento.
- Integrar os registros microbiológicos aos respectivos pontos.
- Facilitar a identificação das não conformidades.
- Evidenciar pontos com maior quantidade histórica de ocorrências.
- Permitir a navegação entre setores industriais.
- Disponibilizar informações individualizadas.
- Desenvolver representações gráficas interativas.
- Integrar medidas DAX aos elementos gráficos.
- Facilitar a investigação de recorrências.
- Apoiar a tomada de decisão pelo Controle de Qualidade.
- Reduzir a dependência de consultas exclusivamente tabulares.

## 3. Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| ZWCAD | Visualização, preparação e adequação das plantas industriais. |
| Autodesk DWG TrueView | Visualização e exportação dos arquivos DWG. |
| DWG | Formato original dos arquivos técnicos. |
| PDF | Formato intermediário de exportação das plantas. |
| JPG | Formato utilizado na preparação gráfica das imagens. |
| Figma | Edição gráfica, organização das plantas e posicionamento dos pontos. |
| SVG | Formato utilizado para representação dos elementos gráficos interativos. |
| XML | Estrutura de marcação utilizada na edição dos arquivos SVG. |
| Synoptic Panel by OKViz | Integração entre os elementos gráficos e o modelo de dados. |
| Power BI Desktop | Desenvolvimento e configuração das visualizações. |
| Power Query | Preparação das estruturas de dados utilizadas no mapeamento. |
| DAX | Desenvolvimento dos indicadores e classificações dinâmicas. |
| Power BI Service | Publicação e disponibilização do relatório. |

## 4. Arquitetura do desenvolvimento

O desenvolvimento do mapeamento espacial foi organizado em etapas complementares de preparação técnica, transformação gráfica, edição de código e integração analítica.

```text
Arquivo original DWG
         |
         v
ZWCAD / Autodesk DWG TrueView
         |
         v
Preparação da planta industrial
         |
         v
Exportação em PDF
         |
         v
Conversão para JPG
         |
         v
Importação no Figma
         |
         v
Adequação gráfica da planta
         |
         v
Posicionamento dos pontos de coleta
         |
         v
Exportação em SVG
         |
         v
Edição manual do código SVG/XML
         |
         v
Configuração dos elementos interativos
         |
         v
Synoptic Panel by OKViz
         |
         v
Integração com o modelo dimensional
         |
         v
Aplicação das medidas DAX
         |
         v
Mapeamento espacial interativo
```

A arquitetura combina duas estruturas independentes e complementares:

- Estrutura gráfica, responsável pela representação física dos pontos.
- Estrutura analítica, responsável pela disponibilização dos registros e indicadores microbiológicos.

A integração ocorre por meio da correspondência entre os identificadores gráficos e os campos utilizados no modelo de dados.

## 5. Preparação dos arquivos DWG

### 5.1. Arquivos técnicos de origem

As plantas industriais utilizadas no projeto foram disponibilizadas originalmente em formato DWG.

Esses arquivos possuem informações relacionadas à estrutura física da unidade industrial, incluindo elementos como:

- Divisões setoriais.
- Equipamentos.
- Áreas produtivas.
- Estruturas físicas.
- Corredores.
- Elementos técnicos.
- Representações de fluxos.
- Informações complementares de engenharia.

A quantidade de informações presentes nos arquivos técnicos pode dificultar sua utilização direta em uma representação destinada ao monitoramento microbiológico.

Por esse motivo, foi necessária uma etapa de preparação e adequação visual.

### 5.2. Utilização do ZWCAD

O ZWCAD foi utilizado como ferramenta de acesso e preparação dos arquivos técnicos.

O trabalho contemplou a adequação das representações industriais às necessidades do projeto.

Entre os objetivos dessa preparação estavam:

- Identificar as áreas relevantes.
- Separar as representações setoriais.
- Reduzir elementos visuais desnecessários.
- Preservar as referências físicas importantes.
- Facilitar a identificação dos equipamentos.
- Preparar as plantas para exportação.
- Melhorar a legibilidade das representações.

A preparação gráfica não constitui uma alteração oficial dos projetos de engenharia.

As plantas utilizadas no BI possuem finalidade analítica e demonstrativa, direcionada ao monitoramento microbiológico.

### 5.3. Utilização do Autodesk DWG TrueView

O Autodesk DWG TrueView foi utilizado como ferramenta complementar para visualização e exportação dos arquivos DWG.

Sua utilização permite acessar as representações técnicas e preparar arquivos intermediários para as etapas posteriores.

O processo de exportação pode considerar a seleção individualizada das áreas industriais, permitindo trabalhar com representações específicas de cada setor.

## 6. Exportação e conversão dos arquivos

### 6.1. Exportação em PDF

Após a preparação das plantas, os arquivos foram exportados em formato PDF.

A exportação permite disponibilizar as representações industriais em formato intermediário, facilitando sua utilização nas ferramentas de edição gráfica.

O procedimento de exportação pelo DWG TrueView pode ser realizado utilizando:

1. Abertura do arquivo DWG.
2. Acesso ao comando `PLOT` ou ao atalho `Ctrl + P`.
3. Seleção da configuração `DWG To PDF.pc3`.
4. Seleção da área de impressão por meio da opção `Window`.
5. Delimitação da região desejada.
6. Ajuste da escala de impressão.
7. Utilização da opção `Fit to Paper`, quando aplicável.
8. Centralização por meio da opção `Center the Plot`.
9. Conferência da visualização.
10. Exportação do arquivo PDF.

As configurações devem ser adequadas conforme as características de cada planta.

### 6.2. Conversão para JPG

Os arquivos PDF foram convertidos para JPG, permitindo a importação das representações industriais no ambiente de edição gráfica.

Essa etapa possibilitou trabalhar com as plantas como imagens de referência.

A qualidade da conversão deve preservar a legibilidade dos equipamentos, divisões e demais elementos necessários ao posicionamento dos pontos.

### 6.3. Limitações da conversão

A conversão de PDF para JPG transforma a representação em uma imagem rasterizada.

Consequentemente, os elementos técnicos originais não permanecem necessariamente disponíveis como objetos vetoriais independentes.

A exportação posterior em SVG não transforma automaticamente todos os elementos da imagem em vetores editáveis.

No projeto, a imagem da planta funciona como referência gráfica, enquanto os elementos destinados à interação são preparados separadamente.

## 7. Preparação gráfica no Figma

### 7.1. Finalidade

O Figma foi utilizado para preparação das representações gráficas e posicionamento dos pontos de monitoramento microbiológico.

A ferramenta permitiu organizar visualmente as plantas antes da exportação dos arquivos SVG.

### 7.2. Importação das plantas

As imagens das plantas industriais foram importadas para o ambiente de edição do Figma.

A preparação considerou a necessidade de preservar as referências físicas relevantes para identificação dos pontos.

Entre os procedimentos relacionados à preparação gráfica estão:

- Organização das imagens.
- Adequação das dimensões.
- Preparação das representações setoriais.
- Ajustes de posicionamento.
- Organização dos elementos gráficos.
- Identificação das regiões monitoradas.
- Preparação dos pontos de coleta.

### 7.3. Posicionamento dos pontos

Os pontos de monitoramento foram adicionados manualmente às representações industriais utilizando o Figma.

O posicionamento considera a localização física correspondente ao cadastro de monitoramento.

Cada elemento gráfico deve representar corretamente o ponto associado.

A identificação visual pode considerar:

- Equipamento monitorado.
- Área de coleta.
- Localização dentro do setor.
- Número do ponto.
- Contexto operacional.
- Proximidade com outros elementos.

A precisão do posicionamento é fundamental para evitar interpretações incorretas da localização das ocorrências microbiológicas.

### 7.4. Organização dos elementos gráficos

Os elementos destinados ao monitoramento devem permanecer individualizados durante a preparação gráfica.

Essa organização permite que os pontos recebam identificadores específicos após a exportação.

A estrutura pode contemplar:

- Imagem de fundo.
- Elementos representativos dos pontos.
- Identificações visuais.
- Regiões de navegação.
- Elementos complementares.

A separação entre a imagem de fundo e os elementos interativos facilita a edição posterior do código SVG.

## 8. Exportação dos arquivos SVG

### 8.1. Formato SVG

SVG é um formato gráfico baseado em XML que permite representar imagens, formas geométricas, textos e elementos identificáveis.

Sua utilização possibilita a manipulação individual de determinados elementos gráficos.

No projeto, o formato SVG foi utilizado para integração das representações industriais com o Synoptic Panel.

### 8.2. Exportação pelo Figma

Após o posicionamento dos pontos e a preparação das plantas, as representações foram exportadas em formato SVG.

A exportação constitui uma etapa intermediária entre o desenvolvimento gráfico e a configuração dos elementos interativos.

O arquivo exportado pode conter diferentes estruturas, como:

- Imagens incorporadas.
- Grupos de elementos.
- Formas geométricas.
- Textos.
- Coordenadas.
- Transformações.
- Atributos gráficos.
- Identificadores.

A organização do arquivo depende das características dos elementos utilizados no Figma e das configurações de exportação.

### 8.3. Limitações da exportação automática

A exportação do arquivo pelo Figma não garante, isoladamente, sua compatibilidade com o mapeamento analítico.

Os identificadores gerados automaticamente podem não corresponder aos valores utilizados nas tabelas do Power BI.

Por esse motivo, foi necessária uma etapa complementar de edição manual do código SVG.

## 9. Edição manual do código SVG/XML

### 9.1. Finalidade

Após a exportação dos arquivos SVG, foi realizada a edição manual de sua estrutura de código.

Essa etapa permitiu adequar os elementos gráficos às necessidades de integração com o Synoptic Panel.

O trabalho contemplou a identificação dos elementos destinados à interação e a adequação dos identificadores utilizados no mapeamento.

A edição manual constitui um diferencial técnico do projeto, pois permite controlar diretamente a estrutura dos elementos gráficos sem depender exclusivamente das ferramentas automáticas de preparação de mapas.

### 9.2. Estrutura básica de um arquivo SVG

Um arquivo SVG utiliza uma estrutura de marcação XML.

Exemplo simplificado:

```xml
<svg xmlns="http://www.w3.org/2000/svg"
     width="800"
     height="500"
     viewBox="0 0 800 500">

    <rect
        x="0"
        y="0"
        width="800"
        height="500"
        fill="#FFFFFF"
    />

    <circle
        id="P001"
        cx="150"
        cy="200"
        r="8"
        fill="#00AA00"
    />

</svg>
```

O exemplo apresenta uma representação gráfica simplificada contendo um elemento circular identificado como `P001`.

O atributo `id` permite identificar individualmente o elemento.

Os atributos `cx` e `cy` definem sua posição, enquanto `r` define o raio do círculo.

O exemplo é demonstrativo e não representa uma reprodução do código industrial original.

### 9.3. Principais atributos SVG

| Atributo | Finalidade |
|---|---|
| id | Identificação individual do elemento. |
| x | Posicionamento horizontal. |
| y | Posicionamento vertical. |
| cx | Coordenada horizontal do centro de um círculo. |
| cy | Coordenada vertical do centro de um círculo. |
| r | Raio do círculo. |
| width | Largura do elemento. |
| height | Altura do elemento. |
| fill | Preenchimento do elemento. |
| stroke | Contorno do elemento. |
| stroke-width | Espessura do contorno. |
| opacity | Opacidade do elemento. |
| transform | Transformação de posição, escala ou rotação. |
| viewBox | Definição do sistema de coordenadas da representação. |

A estrutura efetivamente utilizada deve ser consultada nos arquivos SVG originais.

### 9.4. Identificação individual dos pontos

A identificação dos elementos gráficos constitui uma das principais etapas da integração espacial.

Exemplo demonstrativo:

```xml
<circle
    id="P001"
    cx="120"
    cy="180"
    r="8"
/>

<circle
    id="P002"
    cx="250"
    cy="220"
    r="8"
/>

<circle
    id="P003"
    cx="380"
    cy="160"
    r="8"
/>
```

Cada elemento possui um identificador individual.

Esses identificadores devem possuir correspondência com os valores utilizados na configuração do Synoptic Panel.

A identificação permite associar os elementos gráficos aos registros existentes no modelo dimensional.

### 9.5. Individualização dos elementos

Os elementos destinados à interação devem ser identificáveis separadamente.

A organização inadequada dos grupos ou identificadores pode comprometer a associação dos elementos gráficos.

Entre os pontos que devem ser avaliados durante a edição estão:

- Identificadores duplicados.
- Elementos sem identificação.
- Agrupamentos inadequados.
- Sobreposição de elementos.
- Compatibilidade das coordenadas.
- Correspondência com os campos do modelo.
- Integridade da estrutura XML.

A edição deve preservar os elementos necessários à representação da planta.

### 9.6. Elementos interativos

A preparação dos elementos interativos permite que o Synoptic Panel reconheça as áreas associadas aos registros analíticos.

A interatividade não depende exclusivamente da existência de um atributo `id`.

Também é necessária a configuração adequada do arquivo, a correspondência dos identificadores e a integração com os campos utilizados pelo visual.

A seleção, a formatação dinâmica e a apresentação das informações são controladas pela integração entre o arquivo SVG, o Synoptic Panel e o Power BI.

Não é necessário incorporar JavaScript ao arquivo SVG para representar a lógica analítica do projeto.

## 10. Identificação gráfica e identificação analítica

A correspondência entre os identificadores constitui o principal vínculo entre a representação física e o modelo de dados.

```text
Elemento gráfico
       |
       v
Identificador SVG
       |
       v
Campo utilizado no Synoptic Panel
       |
       v
Tabela auxiliar setorial
       |
       v
Mapeamento Geral
       |
       v
Registros microbiológicos
```

### Exemplo demonstrativo

| Identificador gráfico | Número do ponto | Descrição |
|---|---|---|
| P001 | 001 | Equipamento A |
| P002 | 002 | Equipamento B |
| P003 | 003 | Superfície C |

Os identificadores apresentados são fictícios.

A correspondência pode ser realizada por meio de identificadores iguais ou de campos preparados especificamente para integração.

A regra fundamental consiste em garantir que o valor utilizado pelo Synoptic Panel corresponda ao elemento gráfico correto.

## 11. Organização das representações industriais

### 11.1. Planta geral

A planta geral constitui a representação ampla da estrutura industrial.

Sua finalidade é permitir a identificação das áreas monitoradas e facilitar a navegação entre os setores.

A estrutura funciona como uma interface inicial de exploração espacial.

Entre suas aplicações estão:

- Identificação dos setores.
- Contextualização das áreas industriais.
- Visualização geral das ocorrências.
- Navegação para páginas específicas.
- Acesso às informações complementares.

### 11.2. Plantas setoriais

As plantas setoriais foram desenvolvidas para permitir o detalhamento individualizado das áreas industriais.

Cada representação contempla os pontos associados ao respectivo setor.

A separação das plantas possibilita:

- Melhor organização visual.
- Redução da concentração de elementos.
- Identificação individual dos equipamentos.
- Posicionamento mais preciso dos pontos.
- Desenvolvimento de páginas específicas.
- Aplicação de filtros contextualizados.
- Integração com tabelas e gráficos.
- Desenvolvimento de tooltips personalizados.

### 11.3. Hierarquia de navegação

```text
Planta geral
     |
     +-- Setor A
     |      |
     |      +-- Equipamentos
     |      +-- Pontos de coleta
     |      +-- Resultados microbiológicos
     |
     +-- Setor B
     |      |
     |      +-- Equipamentos
     |      +-- Pontos de coleta
     |      +-- Resultados microbiológicos
     |
     +-- Setor C
            |
            +-- Equipamentos
            +-- Pontos de coleta
            +-- Resultados microbiológicos
```

A representação utiliza nomes fictícios para preservar a confidencialidade da estrutura industrial.

## 12. Integração com o Synoptic Panel

### 12.1. Finalidade do visual

O Synoptic Panel by OKViz foi utilizado como recurso de integração entre os arquivos SVG e o modelo semântico do Power BI.

O visual permite associar elementos gráficos identificados a valores provenientes das tabelas e medidas.

Essa integração possibilita transformar a planta industrial em uma representação analítica interativa.

### 12.2. Configuração conceitual

O processo de configuração contempla:

1. Inserção do Synoptic Panel no relatório.
2. Disponibilização do arquivo SVG correspondente.
3. Associação do campo de identificação dos pontos.
4. Configuração das medidas utilizadas.
5. Definição das classificações visuais.
6. Configuração das interações.
7. Associação dos tooltips.
8. Conferência dos elementos gráficos.
9. Validação da correspondência dos pontos.
10. Teste dos filtros e indicadores.

A configuração deve ser realizada individualmente para cada representação, considerando a estrutura da respectiva página.

### 12.3. Integração com as tabelas setoriais

As tabelas auxiliares setoriais foram desenvolvidas especificamente para disponibilizar os pontos utilizados nas representações gráficas.

Cada página utiliza a estrutura correspondente ao setor apresentado.

Essa arquitetura permite manter a individualização dos mapas sem substituir o cadastro central de pontos.

### 12.4. Integração com o Mapeamento Geral

A tabela `Mapeamento Geral` centraliza a identificação dos pontos de monitoramento.

Os relacionamentos entre essa tabela, a tabela fato e as estruturas setoriais permitem contextualizar os registros associados aos elementos gráficos.

O funcionamento depende da integridade dos identificadores e da configuração dos relacionamentos.

## 13. Integração entre arquitetura gráfica e analítica

A solução foi desenvolvida considerando duas linhas de processamento complementares.

```text
ARQUITETURA GRÁFICA          ARQUITETURA ANALÍTICA

Planta DWG                   Google Planilhas
     |                              |
     v                              v
PDF / JPG                    Power Query
     |                              |
     v                              v
Figma                        DADOS - GERAL
     |                              |
     v                              v
Arquivo SVG                  Mapeamento Geral
     |                              |
     v                              v
Edição SVG/XML               Tabelas setoriais
     |                              |
     v                              v
Identificadores              Medidas DAX
     |                              |
     +--------------+---------------+
                    |
                    v
              Synoptic Panel
                    |
                    v
          Mapeamento interativo
```

A estrutura gráfica disponibiliza os elementos físicos.

A estrutura analítica disponibiliza os registros, relacionamentos e indicadores.

O Synoptic Panel constitui o componente responsável pela integração visual dessas estruturas.

## 14. Integração com as medidas DAX

As medidas DAX permitem contextualizar os elementos gráficos conforme os registros microbiológicos.

Entre as principais medidas relacionadas ao mapeamento estão:

| Medida | Aplicação |
|---|---|
| Qtd NC MAPA | Contextualização das não conformidades nos pontos. |
| Qtd NC Ano | Acompanhamento do histórico anual de ocorrências. |
| Cor NC Ano | Classificação visual dos elementos gráficos. |
| Qtd Não Conforme | Detalhamento das ocorrências. |
| Última Coleta | Contextualização da coleta mais recente. |
| Última Análise | Contextualização da análise mais recente. |
| Último Status | Identificação da condição microbiológica mais recente. |

A aplicação específica de cada medida depende das configurações do visual, dos tooltips e das demais visualizações associadas.

## 15. Classificação dinâmica por cores

### 15.1. Finalidade

A classificação dinâmica por cores permite representar visualmente a quantidade acumulada de não conformidades dos pontos monitorados.

A lógica foi desenvolvida por meio de medidas DAX integradas ao mapeamento espacial.

### 15.2. Faixas de classificação

| Cor | Quantidade de não conformidades |
|---|---:|
| Verde | 0 |
| Amarelo | 1 a 2 |
| Laranja | 3 a 5 |
| Vermelho | 6 a 8 |
| Roxo | Faixa superior de ocorrências |

O limite exato de entrada na faixa roxa deve ser conferido na expressão DAX original e na legenda apresentada no relatório.

### 15.3. Funcionamento

```text
Identificação do ponto
         |
         v
Consulta aos registros associados
         |
         v
Contabilização das não conformidades
         |
         v
Avaliação da faixa quantitativa
         |
         v
Definição da classificação
         |
         v
Aplicação da cor ao elemento gráfico
```

A classificação permite identificar visualmente os pontos com maior quantidade histórica de ocorrências.

### 15.4. Independência da condição recente

A classificação histórica não representa necessariamente a condição microbiológica mais recente.

Um ponto pode apresentar resultado conforme na última análise e permanecer destacado em razão das ocorrências acumuladas.

Essa característica permite preservar a visibilidade do histórico após a realização de novas coletas.

### 15.5. Formatação estática e dinâmica

As cores inicialmente utilizadas durante a preparação dos elementos no Figma não constituem, necessariamente, a classificação final apresentada no Power BI.

A classificação analítica é determinada pela configuração do visual e pelos indicadores associados.

Dessa forma, a representação pode ser atualizada conforme os registros disponíveis no modelo, sem necessidade de alterar manualmente a cor de cada ponto no arquivo SVG.

## 16. Interatividade dos elementos gráficos

Os elementos gráficos foram preparados para permitir interação com as informações microbiológicas.

A integração possibilita:

- Seleção individual dos pontos.
- Identificação visual das ocorrências.
- Contextualização das informações.
- Interação com tabelas.
- Interação com gráficos.
- Aplicação de filtros.
- Exibição de informações complementares.
- Navegação entre páginas.
- Exploração do histórico.

O comportamento depende das configurações de interação estabelecidas no Power BI.

A seleção de um ponto deve ser validada considerando os registros efetivamente associados ao elemento gráfico.

## 17. Tooltips personalizados

### 17.1. Finalidade

Os tooltips personalizados foram desenvolvidos para ampliar o detalhamento das informações apresentadas durante a interação com os pontos.

Ao posicionar o cursor sobre determinado elemento gráfico, o usuário pode consultar informações complementares relacionadas ao contexto selecionado.

### 17.2. Informações apresentadas

A estrutura de detalhamento contempla:

- Tipo de análise.
- Quantidade de não conformidades.
- Datas associadas aos registros.
- Total de ocorrências.
- Distribuição mensal das não conformidades.

O recurso utiliza informações provenientes do modelo semântico e das medidas DAX.

### 17.3. Integração analítica

```text
Cursor sobre o ponto
         |
         v
Identificação do elemento gráfico
         |
         v
Contextualização dos registros
         |
         v
Avaliação das medidas DAX
         |
         v
Exibição do tooltip personalizado
```

A utilização dos tooltips permite disponibilizar informações complementares sem comprometer a organização visual da planta industrial.

## 18. Integração com tabelas e gráficos

As páginas setoriais foram desenvolvidas para permitir a análise conjunta do mapeamento espacial e dos indicadores convencionais.

A estrutura contempla representações gráficas associadas a:

- Tabelas de resultados microbiológicos.
- Quantidade de não conformidades por ponto.
- Quantidade de não conformidades por mês.
- Informações relacionadas às análises.
- Registros de R.A., quando aplicável.
- Filtros temporais.

A integração permite que a localização física seja utilizada como recurso de exploração das informações analíticas.

## 19. Particularidades do mapeamento industrial

### 19.1. Equipamentos associados a diferentes produtos

Determinados equipamentos podem estar associados a diferentes produtos ou contextos produtivos.

A existência de múltiplos produtos relacionados a um equipamento não implica, necessariamente, a existência de múltiplos pontos físicos.

O cadastro deve preservar a identificação do ponto e as informações operacionais correspondentes.

### 19.2. Múltiplas análises por ponto

Um mesmo ponto pode receber diferentes tipos de análises microbiológicas.

O elemento gráfico representa a localização física, enquanto os registros analíticos preservam as particularidades de cada análise.

A quantidade de elementos gráficos não corresponde necessariamente à quantidade de registros microbiológicos.

### 19.3. Alterações físicas

A estrutura industrial pode sofrer modificações relacionadas a equipamentos, áreas e processos.

Essas alterações podem exigir atualização das representações gráficas e dos cadastros associados.

A manutenção deve considerar a correspondência entre a situação física atual e as informações disponibilizadas no BI.

## 20. Inclusão de novos pontos de monitoramento

A inclusão de novos pontos exige atualização coordenada das estruturas analíticas e gráficas.

### 20.1. Etapa cadastral

1. Identificar o novo ponto.
2. Definir seu número de identificação.
3. Conferir a unicidade do identificador.
4. Registrar a descrição.
5. Identificar o equipamento ou área correspondente.
6. Atualizar o cadastro geral.
7. Atualizar a estrutura setorial.

### 20.2. Etapa gráfica

1. Identificar a localização física do ponto.
2. Acessar a representação correspondente no Figma.
3. Adicionar o elemento gráfico.
4. Posicionar o ponto corretamente.
5. Exportar a representação em SVG.
6. Acessar a estrutura XML do arquivo.
7. Configurar o identificador correspondente.
8. Verificar a existência de identificadores duplicados.
9. Preservar os demais elementos interativos.

### 20.3. Etapa de integração

1. Atualizar o arquivo utilizado pelo Synoptic Panel.
2. Conferir a tabela setorial.
3. Verificar os relacionamentos.
4. Conferir a associação do identificador.
5. Testar a seleção do ponto.
6. Validar a classificação por cores.
7. Conferir os tooltips.
8. Testar a interação com tabelas e gráficos.
9. Verificar os indicadores.
10. Publicar a versão atualizada após validação.

A inclusão exclusivamente na base de monitoramento pode não ser suficiente para disponibilizar o novo ponto na representação gráfica.

## 21. Alteração das plantas industriais

A atualização das plantas pode ser necessária em situações como:

- Inclusão de equipamentos.
- Remoção de equipamentos.
- Mudança de localização.
- Alteração de setores.
- Modificação de linhas produtivas.
- Inclusão de novos pontos.
- Desativação de pontos.
- Alterações na estrutura física.

### Procedimento recomendado

```text
Identificação da alteração física
               |
               v
Obtenção da planta atualizada
               |
               v
Preparação do arquivo técnico
               |
               v
Exportação da representação
               |
               v
Atualização no Figma
               |
               v
Revisão do posicionamento dos pontos
               |
               v
Exportação em SVG
               |
               v
Revisão dos identificadores
               |
               v
Atualização do Synoptic Panel
               |
               v
Validação da integração
```

A obtenção das plantas atualizadas depende da disponibilização dos arquivos pelos responsáveis pela documentação técnica da estrutura industrial.

## 22. Preservação dos identificadores durante alterações

A alteração da representação gráfica não deve comprometer a associação dos registros históricos.

Sempre que possível, os identificadores existentes devem ser preservados.

A exportação de uma nova versão pelo Figma pode modificar a organização interna dos elementos e gerar novos identificadores automáticos.

Por esse motivo, recomenda-se conferir o código SVG após cada nova exportação.

A manutenção deve considerar:

- Identificadores existentes.
- Novos identificadores.
- Elementos removidos.
- Alterações de posição.
- Correspondência com as tabelas.
- Integridade dos relacionamentos.
- Preservação do histórico.
- Funcionamento dos elementos interativos.

A reutilização de identificadores para representar pontos fisicamente diferentes deve ser avaliada cuidadosamente.

## 23. Validação dos arquivos SVG

Antes da utilização de uma nova representação gráfica, recomenda-se verificar:

| Item | Critério de conferência |
|---|---|
| Estrutura XML | Arquivo corretamente estruturado. |
| Identificadores | Elementos individualmente identificáveis. |
| Unicidade | Ausência de identificadores duplicados. |
| Correspondência | Compatibilidade com os campos do modelo. |
| Imagem de fundo | Representação corretamente disponibilizada. |
| Posicionamento | Pontos associados às localizações corretas. |
| Escala | Representação visual adequada. |
| Sobreposição | Ausência de interferências indevidas entre elementos. |
| Seleção | Elementos reconhecidos pelo visual. |
| Formatação | Aplicação adequada das cores. |
| Tooltips | Informações correspondentes ao ponto. |
| Filtros | Contextualização adequada dos registros. |
| Navegação | Funcionamento das interações configuradas. |

A validação deve contemplar tanto a integridade gráfica quanto a correspondência analítica.

## 24. Diagnóstico de falhas

| Situação | Possíveis causas | Procedimento recomendado |
|---|---|---|
| Ponto não aparece no mapa | Elemento ausente ou problema gráfico | Conferir o arquivo SVG e o posicionamento. |
| Ponto aparece sem informação | Identificador sem correspondência | Conferir o cadastro e o campo utilizado no visual. |
| Ponto não responde à seleção | Configuração inadequada do elemento ou do visual | Revisar o SVG e as interações. |
| Cor incorreta | Problema na medida ou no contexto de filtragem | Conferir a expressão DAX e os registros associados. |
| Tooltip incorreto | Contexto de filtragem inadequado | Conferir os relacionamentos e a configuração do tooltip. |
| Dados de outro ponto | Associação incorreta dos identificadores | Revisar o cadastro e o código SVG. |
| Planta desatualizada | Alteração física não incorporada | Solicitar a representação técnica atualizada. |
| Arquivo não reconhecido | Estrutura SVG incompatível ou inválida | Conferir a estrutura XML e a compatibilidade do visual. |
| Indicadores desatualizados | Falha na atualização do modelo | Conferir o Power BI Service e as fontes de dados. |
| Ponto sem classificação | Ausência de dados ou problema de associação | Investigar a origem antes de interpretar como conformidade. |

As situações apresentadas constituem possibilidades de diagnóstico e não representam necessariamente falhas identificadas no ambiente atual.

## 25. Dependências técnicas

O funcionamento do mapeamento espacial depende da integração entre diferentes componentes.

| Componente | Dependência |
|---|---|
| Arquivo DWG | Disponibilidade da documentação técnica atualizada. |
| PDF e JPG | Qualidade da representação exportada. |
| Figma | Disponibilidade dos arquivos de edição gráfica. |
| SVG | Integridade dos elementos e identificadores. |
| XML | Compatibilidade da estrutura de código. |
| Mapeamento Geral | Unicidade e consistência dos pontos. |
| Tabelas setoriais | Correspondência com os mapas individuais. |
| DADOS - GERAL | Disponibilidade dos registros microbiológicos. |
| Relacionamentos | Propagação adequada dos filtros. |
| Medidas DAX | Correta avaliação dos indicadores. |
| Synoptic Panel | Compatibilidade e configuração do visual. |
| Power BI Service | Disponibilização do modelo atualizado. |

A alteração de qualquer componente pode impactar o funcionamento das demais estruturas.

## 26. Riscos e pontos de atenção

| Risco | Consequência potencial |
|---|---|
| Planta industrial desatualizada | Representação física incorreta. |
| Posicionamento incorreto | Associação visual à localização inadequada. |
| Identificador duplicado | Ambiguidade na associação dos elementos. |
| Identificador incompatível | Falha na integração analítica. |
| Alteração indevida do SVG | Comprometimento da interatividade. |
| Perda dos arquivos editáveis | Dificuldade de manutenção gráfica. |
| Reexportação sem conferência | Alteração dos identificadores existentes. |
| Alteração dos relacionamentos | Modificação do comportamento dos filtros. |
| Erro nas medidas DAX | Classificação visual incorreta. |
| Divergência entre legenda e medida | Interpretação inadequada das ocorrências. |
| Novo ponto sem atualização gráfica | Ausência do ponto no mapa. |
| Alteração física sem atualização cadastral | Inconsistência entre localização e registros. |
| Ausência de dados interpretada como conformidade | Conclusão microbiológica indevida. |
| Falha na atualização do modelo | Representação de informações desatualizadas. |
| Alteração ou indisponibilidade do visual | Comprometimento da representação interativa. |

## 27. Preservação dos arquivos de desenvolvimento

Para garantir a continuidade da manutenção, recomenda-se preservar os arquivos utilizados nas diferentes etapas do desenvolvimento.

A estrutura de armazenamento pode ser organizada da seguinte forma:

```text
mapeamento-espacial/
|
|-- plantas-originais/
|   |-- arquivos DWG
|
|-- exportacoes/
|   |-- arquivos PDF
|   |-- arquivos JPG
|
|-- arquivos-editaveis/
|   |-- referencias dos projetos Figma
|
|-- svg/
|   |-- planta-geral.svg
|   |-- setor-a.svg
|   |-- setor-b.svg
|   |-- setor-c.svg
|
|-- documentacao/
|   |-- mapeamento-espacial.md
|   |-- cadastro-de-identificadores
|   |-- historico-de-alteracoes
```

A estrutura apresentada constitui uma proposta de organização para manutenção e transferência de conhecimento.

Os arquivos industriais originais devem permanecer armazenados em ambiente corporativo autorizado.

## 28. Controle de versões

O versionamento das representações gráficas constitui uma prática recomendada para preservação da rastreabilidade.

Cada alteração pode ser documentada considerando:

- Data da alteração.
- Responsável.
- Setor afetado.
- Identificação do ponto.
- Descrição da alteração.
- Arquivo gráfico correspondente.
- Alterações cadastrais.
- Alterações no modelo.
- Resultado da validação.

### Exemplo demonstrativo

| Versão | Alteração | Situação |
|---|---|---|
| 1.0 | Desenvolvimento inicial da representação | Exemplo |
| 1.1 | Inclusão de novo ponto | Exemplo |
| 1.2 | Alteração da localização de um equipamento | Exemplo |
| 1.3 | Revisão dos identificadores SVG | Exemplo |

A tabela possui finalidade demonstrativa e não representa o histórico real de versões do projeto.

## 29. Benefícios do mapeamento espacial

- Integração entre dados e localização física.
- Identificação visual das ocorrências.
- Facilidade de localização dos pontos.
- Organização individualizada dos setores.
- Acompanhamento do histórico microbiológico.
- Identificação de pontos com maior quantidade de não conformidades.
- Redução da dependência de consultas tabulares.
- Exploração interativa das informações.
- Integração com indicadores analíticos.
- Disponibilização de informações complementares.
- Suporte à investigação de recorrências.
- Apoio à tomada de decisão.
- Melhoria da experiência de utilização do relatório.

## 30. Diferenciais técnicos

O desenvolvimento do mapeamento espacial envolveu a integração de diferentes áreas de conhecimento.

Entre os principais diferenciais estão:

- Interpretação de plantas industriais.
- Utilização de ferramentas de desenho técnico.
- Preparação de arquivos DWG.
- Conversão entre formatos gráficos.
- Desenvolvimento de representações no Figma.
- Posicionamento manual dos pontos de coleta.
- Exportação de arquivos SVG.
- Edição manual de código XML.
- Individualização dos elementos gráficos.
- Configuração de identificadores.
- Desenvolvimento de elementos interativos.
- Integração com modelagem dimensional.
- Desenvolvimento de tabelas auxiliares setoriais.
- Aplicação de medidas DAX ao mapeamento.
- Classificação dinâmica por cores.
- Desenvolvimento de tooltips personalizados.
- Navegação entre representações industriais.
- Aplicação de Business Intelligence ao monitoramento microbiológico.

O projeto demonstra a integração entre análise de dados, desenvolvimento gráfico e conhecimento operacional do Controle de Qualidade Industrial.

## 31. Possíveis melhorias futuras

- Desenvolvimento de um cadastro centralizado dos identificadores gráficos.
- Validação automatizada dos identificadores SVG.
- Identificação de pontos cadastrados sem representação gráfica.
- Identificação de elementos gráficos sem correspondência no modelo.
- Versionamento das plantas industriais.
- Formalização do histórico de alterações.
- Desenvolvimento de procedimentos padronizados de inclusão de pontos.
- Desenvolvimento de representações simplificadas para portfólio.
- Avaliação da compatibilidade das representações com novas versões do visual.
- Desenvolvimento de indicadores proporcionais de não conformidade.
- Monitoramento automatizado da cobertura dos pontos.
- Aprimoramento da classificação visual de pontos sem dados.
- Desenvolvimento de mecanismos de conferência das localizações.
- Aprimoramento da governança dos arquivos gráficos.

As melhorias apresentadas constituem possibilidades de evolução e não representam necessariamente funcionalidades implementadas.

## 32. Competências técnicas aplicadas

- Business Intelligence.
- Modelagem dimensional.
- Power BI.
- Power Query.
- Linguagem DAX.
- Synoptic Panel.
- ZWCAD.
- Autodesk DWG TrueView.
- Figma.
- Interpretação de desenhos técnicos.
- Preparação de plantas industriais.
- Manipulação de arquivos DWG.
- Conversão de formatos gráficos.
- Desenvolvimento de arquivos SVG.
- Edição manual de XML.
- Design de interfaces analíticas.
- Mapeamento espacial.
- Visualização de dados.
- Desenvolvimento de elementos interativos.
- Controle de Qualidade Industrial.
- Monitoramento microbiológico.
- Documentação técnica.

## 33. Confidencialidade

As plantas industriais, arquivos DWG, representações gráficas, localizações de equipamentos, pontos de monitoramento, identificadores internos e demais informações relacionadas à estrutura física da organização possuem caráter corporativo.

A disponibilização desses arquivos em repositórios públicos depende da autorização aplicável.

Para fins demonstrativos e de portfólio profissional, recomenda-se utilizar representações fictícias ou simplificadas, preservando os conceitos técnicos sem expor a estrutura industrial original.

Os exemplos de código SVG apresentados nesta documentação possuem finalidade exclusivamente demonstrativa.

A documentação apresenta a metodologia utilizada no desenvolvimento da solução, sem reproduzir os arquivos técnicos industriais originais.

## 34. Autoria

**Anne Caroline Marquez Bragante**

Desenvolvimento da integração entre modelagem dimensional, monitoramento microbiológico, preparação de plantas industriais, edição gráfica, manipulação de arquivos SVG/XML e visualização analítica interativa no Microsoft Power BI.
