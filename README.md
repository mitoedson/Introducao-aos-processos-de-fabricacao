# Introducao-aos-processos-de-fabricacao

** Ementa:**<br>
Processamento de materiais; processos de fundição, processos de sinterização, processos de soldagem, processos de conformação plástica, processamento de polímeros; construção de moldes e matrizes e ferramentas; processos de usinagem; manufatura de placas de circuito impresso (usinagem química, eletroquímica, eletro-erosão), prototipagem rápida.

# Introdução aos Processos de Fabricação

> Material de estudo baseado na estrutura temática do livro *Princípios dos Processos de Fabricação Utilizando Metais e Polímeros* (Valdemir Martins Lira, Blucher, 2017), cobrindo os capítulos 1 a 6.

## Sumário

1. [Introdução aos Sistemas de Fabricação](#1-introdução-aos-sistemas-de-fabricação)
2. [Sistema Produtivo](#2-sistema-produtivo)
3. [Temperatura em Metais como Agente de Transformação](#3-temperatura-em-metais-como-agente-de-transformação)
4. [Resistência Mecânica e Temperatura como Agentes de Transformação](#4-resistência-mecânica-e-temperatura-como-agentes-de-transformação)
5. [Temperatura em Polímeros como Agente de Transformação](#5-temperatura-em-polímeros-como-agente-de-transformação)
6. [Processo de Fabricação por Adição de Material](#6-processo-de-fabricação-por-adição-de-material)

---

## 1. Introdução aos Sistemas de Fabricação

Fabricar significa transformar matérias-primas em produtos acabados por meio de processos físicos, químicos ou mecânicos. Esse conceito é a base de toda a engenharia de manufatura.

### 1.1 Breve histórico evolutivo da fabricação e da tecnologia

A história da fabricação acompanha a própria história da humanidade:

- **Pré-história (≈ 3500 a.C.)**: surgimento da roda e do arado; primeiros utensílios de bronze e cobre.
- **Idade do Bronze (≈ 1000 a.C.)**: aparecimento dos primeiros tornos rudimentares.
- **Idade do Ferro (≈ 700 a.C.)**: difusão de utensílios de ferro na Europa Ocidental.
- **Século XVIII**: com a máquina a vapor de James Watt (1769) e invenções como a máquina de tear e o descaroçador de algodão, dá-se início à mecanização industrial.
- **Revolução Industrial (a partir de 1780)**: chamada de "revolução do carvão e do ferro", marca a transição da produção artesanal para a produção mecanizada em larga escala.
- **Segunda Revolução Industrial (a partir de 1860)**: "revolução do aço e da eletricidade", trazendo novos materiais e fontes de energia para os processos produtivos.

Ao longo desse processo, o foco evoluiu: primeiro buscou-se **dominar o processo de fabricação em si** (produzir em massa), depois **otimizar o chão de fábrica** — surgindo o **taylorismo** (organização científica do trabalho) e, em seguida, o **fordismo** (linha de produção em série e produção em escala para o mercado consumidor).

### 1.2 Século XX: o século da tecnologia

O século XX consolidou a industrialização com avanços como a automação, a eletrônica, a informática e, mais tarde, a integração entre sistemas produtivos e tecnologia da informação — preparando o terreno para conceitos modernos como manufatura enxuta, automação flexível e, atualmente, a Indústria 4.0.

---

## 2. Sistema Produtivo

Com a globalização dos mercados, o conhecimento e a gestão eficiente do sistema produtivo tornaram-se fatores estratégicos de competitividade, permitindo reduzir custos, encurtar prazos e aumentar a qualidade dos produtos.

### 2.1 Sistema de produção

Um sistema de produção pode ser representado de forma simplificada como:

```
ENTRADAS → PROCESSO PRODUTIVO → SAÍDAS
```

- **Entradas (fatores de produção)**: matéria-prima, insumos, ferramentas, energia e mão de obra.
- **Processo produtivo**: conjunto de recursos e decisões — capacidade de produção (PCP), instalações, tecnologia empregada, integração de informações, recursos humanos, gestão da qualidade, fluxo de materiais e medidas de desempenho.
- **Saídas**: os produtos acabados.

A gestão adequada dessas variáveis (muitas vezes apoiada em técnicas como **PERT-CPM**, **Kanban** e **estudo de gargalos**) é essencial para racionalizar a alocação de máquinas e recursos.

### 2.2 A ocupação da mão de obra e os setores de produção

A mão de obra se distribui tradicionalmente em três setores:

| Setor | Atividade |
|---|---|
| **Primário** | Extração de matérias-primas (agricultura, mineração, pesca) |
| **Secundário** | Transformação industrial da matéria-prima em produtos |
| **Terciário** | Prestação de serviços e comércio |

### 2.3 Tipos de indústrias

As indústrias podem ser classificadas segundo diferentes critérios, como o tipo de transformação realizada (indústrias de base, de bens de capital, de bens de consumo) ou o grau de processamento da matéria-prima.

### 2.4 Tipos de produção

Os sistemas produtivos costumam ser classificados pela relação **volume × variedade** de produtos:

- **Produção contínua**: grandes volumes, baixa variedade (ex.: refinarias, siderúrgicas).
- **Produção em massa (repetitiva em lote)**: volumes médios/altos com variedade controlada.
- **Produção sob encomenda (unitária/artesanal)**: baixo volume, alta variedade e customização.

Essa classificação define diretamente a forma como o processo de transformação deve ser gerenciado.

### 2.5 Automação da manufatura

A automação é a aplicação de sistemas mecânicos, eletrônicos e computacionais para executar e controlar a produção com mínima intervenção humana. Ela abrange desde a automação rígida (linhas dedicadas a um único produto) até a automação flexível (células e sistemas reconfiguráveis, como CNC e robótica), permitindo ganhos de produtividade, repetibilidade e qualidade.

### 2.6 Referências

Seção do livro dedicada às fontes bibliográficas consultadas para a fundamentação teórica do capítulo.

---

## 3. Temperatura em Metais como Agente de Transformação

Neste capítulo, a **temperatura** (acima da temperatura ambiente) é analisada como a principal grandeza física responsável pela transformação do metal — atuando por fusão/solidificação ou por sinterização, em processos onde a matéria-prima muda de estado ou é consolidada termicamente.

### 3.1 Introdução

Os processos térmicos em metais dividem-se, de forma geral, entre aqueles que fundem o material (temperatura de trabalho acima da temperatura de fusão) e aqueles que consolidam partículas sem fusão completa (sinterização).

### 3.2 Eletroerosão

Processo de usinagem não convencional (EDM – *Electrical Discharge Machining*) que remove material por meio de descargas elétricas controladas entre um eletrodo e a peça, imersos em fluido dielétrico. É indicado para materiais condutores de alta dureza e geometrias complexas, especialmente na fabricação de moldes e matrizes.

### 3.3 Laser

Utiliza um feixe de luz coerente e de alta densidade energética para cortar, soldar, gravar ou tratar superfícies metálicas. Destaca-se pela precisão, pela ausência de contato mecânico com a peça e pela possibilidade de automação em sistemas CNC.

### 3.4 Plasma

O corte a plasma emprega um gás ionizado a alta temperatura (o plasma) para fundir e expelir o metal ao longo da linha de corte. É amplamente usado no corte de chapas metálicas condutoras, sendo mais econômico que o laser para espessuras maiores.

### 3.5 Fundição

Processo em que o metal é fundido e vazado em um molde com a geometria desejada, solidificando-se em seguida. Inclui variantes como fundição em areia, fundição em casca (*shell molding*) e fundição sob pressão, cada uma adequada a diferentes volumes de produção, tolerâncias e acabamentos.

### 3.6 Lingotamento

Processo de solidificação do metal fundido em formas intermediárias (lingotes ou tarugos), que servirão de matéria-prima para processos posteriores de conformação mecânica, como laminação e forjamento.

### 3.7 Sinterização

Consolidação de pós metálicos por meio de aquecimento abaixo da temperatura de fusão, promovendo a união das partículas por difusão atômica. É a base da metalurgia do pó, usada para produzir peças com geometria complexa e boa precisão dimensional, com baixo desperdício de material.

### 3.8–3.10 Exercícios resolvidos, propostos e referências

Seções de fixação de conteúdo com problemas práticos de seleção de processo, e a bibliografia de apoio ao capítulo.

---

## 4. Resistência Mecânica e Temperatura como Agentes de Transformação

Este capítulo trata dos processos em que a **resistência mecânica** do material é o principal agente de transformação — podendo ocorrer com ou sem remoção de material.

### 4.1 Forjamento

Conformação mecânica por aplicação de forças de compressão (martelamento ou prensagem), a quente ou a frio, que altera a forma do metal sem removê-lo. Resulta em peças com boa resistência mecânica devido ao refinamento e à orientação da estrutura granular.

### 4.2 Extrusão de metal

O metal é forçado a passar através de uma matriz com a seção transversal desejada, produzindo perfis contínuos (barras, tubos, perfis estruturais). Pode ser direta ou indireta, a quente ou a frio.

### 4.3 Trefilação

Redução da seção transversal de um fio, barra ou tubo ao puxá-lo através de uma matriz (fieira). É o processo típico para a fabricação de arames e fios metálicos com alta precisão dimensional.

### 4.4 Laminação

Redução da espessura do material ao passá-lo entre dois rolos que giram em sentidos opostos, aplicando compressão contínua. É amplamente usada na produção de chapas, placas e perfis a partir de lingotes.

### 4.5 Estampagem

Conjunto de operações (corte, dobra, repuxo) realizadas em chapas metálicas por meio de ferramentas (punção e matriz) em prensas, muito utilizado na indústria automobilística para peças de carroceria.

### 4.6 Torneamento

Processo de usinagem por remoção de material em que a peça gira em torno de seu eixo enquanto uma ferramenta de corte estacionária remove o material, gerando superfícies de revolução (cilíndricas, cônicas, roscadas).

### 4.7 Fresamento

Usinagem com ferramenta rotativa multicortante (fresa) que remove material da peça, geralmente estacionária ou com movimento de avanço controlado, permitindo gerar superfícies planas, ranhuras, rebaixos e perfis complexos.

### 4.8 Aplainamento

Usinagem por remoção de material em movimento retilíneo alternativo, usada para gerar superfícies planas, especialmente em peças de grandes dimensões.

### 4.9 Furação

Processo de usinagem que gera furos cilíndricos por meio de uma ferramenta rotativa (broca) com movimento de avanço axial.

### 4.10 Serramento

Corte de material por meio de uma lâmina dentada (serra), usado tipicamente para seccionar barras, tubos e chapas antes de outras operações.

### 4.11 Alargamento

Operação de usinagem que aumenta e refina o diâmetro e o acabamento de um furo previamente executado, utilizando uma ferramenta chamada alargador.

### 4.12 Brochamento

Processo de usinagem que utiliza uma ferramenta multicortante (brocha) com dentes de tamanho crescente, empurrada ou puxada através da peça, para gerar perfis internos ou externos com alta precisão em uma única passada.

### 4.13 Roscamento

Geração de roscas internas ou externas em peças, por meio de ferramentas específicas (machos, cossinetes ou insertos de roscar), podendo ser feito manualmente ou em máquinas-ferramenta.

### 4.14 Mandrilamento

Usinagem interna de furos já existentes, utilizada para melhorar a precisão dimensional, o alinhamento e o acabamento de furos de grande diâmetro.

### 4.15 Retificação

Processo de acabamento por abrasão, no qual um rebolo abrasivo remove pequenas quantidades de material, proporcionando alta precisão dimensional e excelente acabamento superficial.

### 4.16 Brunimento

Processo de acabamento superficial de furos cilíndricos, utilizando pedras abrasivas com movimento combinado de rotação e vaivém, aplicado tipicamente em cilindros de motores.

### 4.17 Superacabamento

Técnica de acabamento fino que reduz a rugosidade superficial a níveis muito baixos, utilizando pedras abrasivas de granulometria fina com movimento oscilatório de curto curso.

### 4.18 Polimento

Processo final de acabamento que confere brilho e reduz a rugosidade da superfície, geralmente por meio de abrasivos finos e panos ou rodas de polimento.

### 4.19 Lapidação

Processo de acabamento de altíssima precisão, utilizado quando se exige tolerâncias dimensionais e geométricas extremamente apertadas, empregando partículas abrasivas soltas entre a peça e uma ferramenta (lapidadeira).

### 4.20 Jato d'água, jato abrasivo e fluxo abrasivo

- **Jato d'água**: corte por meio de um jato de água em altíssima pressão, podendo ser combinado com partículas abrasivas para cortar materiais duros.
- **Jato abrasivo**: projeção de partículas abrasivas a alta velocidade contra a superfície, usada para limpeza, texturização ou corte.
- **Fluxo abrasivo**: método de acabamento interno em que uma pasta abrasiva é forçada a fluir através de canais e furos internos de geometria complexa.

### 4.21–4.22 Exercícios propostos e referências

Seção de exercícios práticos de seleção de processos de conformação e usinagem, seguida das referências bibliográficas do capítulo.

---

## 5. Temperatura em Polímeros como Agente de Transformação

Os processos deste capítulo utilizam a temperatura para levar o polímero à condição de fusão ou amolecimento (geralmente por resistência elétrica), permitindo conformá-lo na forma desejada.

### 5.1 Extrusão

Processo mais comum no processamento de termoplásticos: o polímero é fundido por calor e cisalhamento em uma rosca (monorrosca ou dupla-rosca) e forçado através de uma matriz, gerando perfis contínuos como tubos, filmes, chapas e perfis de geometria complexa. Também é a base para a preparação de *blendas* (misturas de dois ou mais materiais) usadas em processos subsequentes, como injeção, termoformagem e rotomoldagem.

### 5.2 Injeção de termoplástico

O polímero é fundido e injetado sob pressão em um molde fechado, onde se solidifica ao resfriar, reproduzindo com precisão a geometria da cavidade. É o processo mais utilizado para a fabricação em larga escala de peças plásticas complexas.

### 5.3 Termoformagem

Uma chapa termoplástica é aquecida até amolecer e, em seguida, conformada sobre um molde por meio de vácuo, pressão de ar ou mecanismo mecânico, sendo muito usada na fabricação de embalagens e peças de grande área e pequena espessura.

### 5.4 Rotomoldagem

O polímero em pó é colocado dentro de um molde oco que gira biaxialmente enquanto é aquecido, permitindo que o material se distribua uniformemente nas paredes internas antes de resfriar. É indicada para peças ocas de grande porte, como tanques e reservatórios.

### 5.5 Injeção de termofixo

Semelhante à injeção de termoplástico, mas aplicada a polímeros termofixos (termorrígidos), nos quais ocorre uma reação química de cura (reticulação) dentro do molde aquecido, tornando a transformação irreversível.

### 5.6–5.7 Referências e exercícios propostos

Seções de bibliografia de apoio e exercícios de fixação sobre os processos de transformação de polímeros.

---

## 6. Processo de Fabricação por Adição de Material: Temperatura em Polímeros e Metais como Agente de Transformação

A fabricação por adição de material — hoje popularmente chamada de **manufatura aditiva** ou **impressão 3D** — constrói peças camada sobre camada, ao invés de remover material (usinagem) ou conformá-lo em um molde. Essa técnica, também conhecida historicamente como **prototipagem rápida**, surgiu no final da década de 1980 com o objetivo de reduzir custos e tempo no desenvolvimento de produtos.

### 6.1 Estereolitografia (SLA)

Um dos processos pioneiros de prototipagem rápida. Uma resina fotopolimérica líquida é solidificada seletivamente por exposição a um laser ultravioleta, camada por camada, sobre uma plataforma que se move gradualmente dentro do reservatório de resina. Ao final, a peça é removida, lavada e submetida a uma cura adicional em forno de luz UV.

### 6.2 Fused Deposition Modeling (FDM)

Um filamento termoplástico é fundido e depositado seletivamente, camada por camada, por um bico extrusor aquecido, solidificando-se ao resfriar. É uma das tecnologias de impressão 3D mais acessíveis e difundidas.

### 6.3 Selective Laser Sintering (SLS)

Um leito de pó (polimérico ou metálico) é sinterizado seletivamente por um laser, camada por camada, sem necessidade de estruturas de suporte adicionais, já que o próprio pó não sinterizado sustenta a peça durante a construção.

### 6.4 Processo por adição – FDM e estereolitografia: exemplo prático

Seção do livro dedicada a comparar, na prática, a aplicação dos dois processos (FDM e SLA) na construção de um mesmo protótipo, evidenciando diferenças de precisão, acabamento e custo.

### 6.5 Soldagem

Processo de união de materiais por meio de fusão localizada (com ou sem adição de material de aporte), classificado dentro do fluxo de "adição de material". Existem diversas técnicas, como solda por arco elétrico, TIG, MIG/MAG e solda a laser, cada uma adequada a diferentes espessuras, materiais e exigências de qualidade da junta.

### 6.6–6.8 Exercícios resolvidos, propostos e referências

Seções de fixação com problemas práticos envolvendo seleção de processos aditivos e de soldagem, seguidas das referências bibliográficas do capítulo.

---

## Referência bibliográfica principal

### Bibliografia Básica:

CALLISTER JR., W.D.; Materials science and engineering - an introduction, 2th Ed., J. Wiley, 1991.
HELMAN, H.; CETLIN, P. Roberto; Fundamentos da Conformação Mecânica dos Metais, 448 Artliber, São Paulo, 2005.
LIRA, Valdemir Martins. **Princípios dos Processos de Fabricação Utilizando Metais e Polímeros**. São Paulo: Blucher, 2017. ISBN 978-85-212-1085-6.
MANRICH, Silvio; Processamento de termoplásticos: rosca única, extrusão e matrizes, injeção e moldes. São Paulo: Artliber Editora, 2005. 431 p. ISBN 858809830-x. 

### Bibliografia Complementar:

NOVASKI, O.; MENDES, L.C.; Introdução à Engenharia de Fabricação Mecânica. São Paulo: Edgard Blucher, 1994.
FERRARESI, Dino; Fundamentos da usinagem dos metais. São Paulo: Edgar Blücher, 1970. 751 p. ISBN 852120257-1.
KALPAKJIAN, S.; Manufacturing engineering & tecnology, 4th Ed., Addison Wesley, 2000.
KRAJEWSKI, L.; RITZMAN, L.; MALHOTRA, M.; Administração de produção e operações. São Paulo: Prentice Hall, 2006.
SLACK, N.; CHAMBERS, S.; JOHNSTON, R.; Administração da produção. São Paulo: Atlas, 2002. ISBN: 8522432503.
