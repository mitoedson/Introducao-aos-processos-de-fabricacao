# 3.2 — Eletroerosão e estudo de caso aplicado

## 1. Conteúdo apresentado no livro-base

### 1.1 Fundamentos e modalidades (Seção 3.2, p. 39–42)

* **Definição e princípio:** processo térmico de fabricação caracterizado pela remoção de material por meio de descargas elétricas entre um eletrodo/fio e uma peça eletricamente condutora, sem contato físico convencional, conhecido pela sigla EDM (*electrical discharge machining*).
* **Escala de produção e aplicações:** indicado para peças isoladas ou pequenas séries, moldes e matrizes para estampos e ferramentas com materiais de alta dureza, ponto de fusão bem definido, elevado calor latente e difícil usinagem convencional.
* **Vantagens e desvantagens apontadas no livro:** o texto destaca como vantagens a obtenção de superfícies de alta qualidade praticamente sem distorções ou alterações microestruturais, e como desvantagens a baixa taxa de remoção de material, a formação de camadas refundidas e dificuldades no descarte dos fluidos dielétricos (como óleo mineral e querosene, ressaltando que o querosene é inflamável, exala odor forte e é prejudicial à saúde e ao ambiente)[cite: 13].

<p align=center>**Figura 3.3 – Representação esquemática do equipamento utilizado na eletroerosão por penetração e a fio**

![Figura 3.3](image-1.png)

<p align=center>Fonte: Lira (2017, p. 41)[cite: 11, 13].

* **Estratégias de operação (Figura 3.3):**
  * **Eletroerosão por penetração:** um eletrodo percorrido por cargas elétricas aproxima-se da peça submersa em fluido dielétrico, reproduzindo formas geométricas (como moldes de injeção, gravações e logotipos) com controle de movimento no eixo Z.
  * **Eletroerosão a fio:** um fio metálico (citado no livro como fio de latão eletricamente carregado) atravessa a peça previamente furada e submersa, percorrendo trajetórias programadas em X e Y por controle CNC para cortar perfis vazados (como matrizes de extrusão).
* **Folga de trabalho (GAP) e rugosidade:** distância mínima entre peça e ferramenta na qual ocorre a centelha, dependente da corrente aplicada. O livro indica que uma GAP maior reduz o tempo de usinagem e aumenta a rugosidade superficial, enquanto uma GAP menor eleva o tempo de usinagem e reduz a rugosidade.
* **Condições operacionais e grandezas citadas (p. 42):** o texto aborda a polarização dos eletrodos (indicando que a polaridade positiva resulta em menor velocidade de usinagem, mas protege o eletrodo contra desgaste excessivo), o controle da potência de abertura do arco, a afirmação de que a temperatura teria pouca influência devido à peça estar submersa e de que o processo seria isento de forças e tensões por ausência de contato físico, além da limitação de exigir materiais eletricamente condutivos. Lista ainda grandezas típicas de máquina (curso X/Y de $300 \times 250$, curso Z de $200$, peso da peça de $400$ a $2000\text{ kg}$, corrente de erosão de $60\text{ A}$, potência de $4{,}5\text{ kVA}$ e rugosidade de $0{,}18\ \mu\text{m } Ra$)[cite: 13].

### 1.2 Exemplo de aplicação (Seção 3.2.1, p. 43)

<p align=center>**Figura 3.5 – Representação esquemática do processo de manufatura de eletroerosão por penetração da parte frontal de um molde de um aparelho telefônico**

![Figura 3.5](image-2.png)

<p align=center>Fonte: Lira (2017, p. 43)[cite: 10, 13].

* **Caso apresentado (Figura 3.5):** confecção de molde via eletroerosão por penetração para a parte frontal de um telefone sem fio.
* **Argumento do livro:** destaca que o eletrodo possui o formato geométrico complementar do produto, apontando isso como vantagem do processo por penetração em relação aos processos de usinagem por fresamento[cite: 13].

---

## 2. Análise crítica e ressalvas ao texto e às figuras do livro

Quando o texto ou as ilustrações das páginas 39 a 43 apresentam contradições internas, imprecisões conceituais ou erros de rotulagem frente à engenharia de fabricação, cada ponto exige **ressalva**:

* **Correção da Figura 3.2 (p. 40) em relação à Figura 3.1 (p. 38):** na Figura 3.2 (*Temperatura em metais*), a **Sinterização** aparece corretamente vinculada a $T_{\text{trabalho}} < T_{\text{fusão}}$ e à coluna *Sem remoção de material*, corrigindo a inconsistência da Figura 3.1 (que associava sinterização a $T_{\text{trabalho}} > T_{\text{fusão}}$). Contudo, a Figura 3.2 mantém *Eletroerosão, laser, plasma* sob $T_{\text{trabalho}} > T_{\text{fusão}}$ e *Com remoção de material* como processos derivados de fusão térmica, o que exige ressalva porque a eletroerosão remove material por descargas elétricas pulsadas localizadas (fusão e vaporização pontual sob dielétrico), e não por fusão volumétrica da matéria-prima.
* **Legenda incorreta na Figura 3.3 (p. 41 — "Erosão por fresamento"):** na parte inferior da Figura 3.3, o diagrama à direita — que ilustra o corte com fio atravessando um furo inicial na matéria-prima (*Furo para passagem do fio/eletrodo*, *Erosão a fio*) — está rotulado na legenda interna como **"Erosão por fresamento"**. Trata-se de erro editorial evidente de legenda: o desenho representa a **eletroerosão a fio**, não existindo "erosão por fresamento" como modalidade representada ali.
* **Contradição interna sobre efeitos térmicos e alterações microestruturais (p. 39 vs. p. 42):** na página 39, o livro afirma que o processo gera superfícies praticamente sem alterações microestruturais, mas logo na frase seguinte reconhece como desvantagem a formação de **camadas refundidas** (*recast layer*). Na página 42, afirma ainda que *"a temperatura tem pouca influência nesse processo"* porque a peça está submersa. Essa afirmação merece forte ressalva: embora o fluido dielétrico promova rápida dissipação térmica e resfriamento entre pulsos, cada descarga gera temperaturas pontuais elevadíssimas (suficientes para fundir e vaporizar metal), originando camada refundida, zona afetada pelo calor (ZAC) e potenciais microtrincas.
* **Afirmação de que o processo é "isento de forças e tensões" (p. 42):** o livro sustenta que não há forças nem tensões porque não existe contato físico entre eletrodo e peça. Deve ser lida com ressalva: embora não existam forças mecânicas de corte como na usinagem convencional, ocorrem forças impulsivas associadas ao colapso das bolhas de plasma/gás da descarga e, sobretudo, **tensões residuais térmicas** elevadas decorrentes do aquecimento e resfriamento abrupto da camada refundida.
* **Imprecisão nas unidades e notações das grandezas (p. 42):** a lista de grandezas omite unidades lineares nos cursos da mesa ($300 \times 250$), cabeçote ($200$) e distância ($200$), grafa a corrente como `60ª` em vez de `60 A` e expressa a rugosidade como `0,18 um/Ra` em vez de $0{,}18\ \mu\text{m}$ ($R_a$).
* **Generalização do uso de querosene como fluido dielétrico (p. 39):** embora historicamente utilizado, o querosene apresenta severos riscos de inflamabilidade, emissão de vapores/aerossóis e insalubridade ocupacional, sendo substituído na prática industrial atual por óleos dielétricos sintéticos/hidrocarbonetos específicos (na penetração) e água deionizada com condutividade controlada (no corte a fio).
* **Superioridade absoluta sugerida sobre o fresamento no exemplo do molde de telefone (Seção 3.2.1, p. 43):** o exemplo conclui que o formato complementar do eletrodo torna a penetração vantajosa sobre o fresamento. Merece ressalva: a EDM por penetração é competitiva em cavidades profundas, cantos vivos internos e aços já temperados, mas exige a usinagem prévia do próprio eletrodo (frequentemente por fresamento CNC) e apresenta baixa taxa de remoção, de modo que o fresamento direto em alta velocidade pode ser mais rápido e econômico dependendo da geometria e dureza[cite: 13].

---

## 3. Fatos sustentados pelas fontes

* A eletroerosão (EDM) remove material eletricamente condutor por meio de uma série de descargas elétricas discretas e controladas através de uma folga (GAP) preenchida por fluido dielétrico entre o eletrodo (ferramenta) e a peça (ABU QUDEIRI et al., 2020; OPEN UNIVERSITY, 2017).
* Cada centelha converte energia elétrica em energia térmica altamente localizada, fundindo e vaporizando microvolumes de material da peça e, em menor grau, desgastando o eletrodo; ao término do pulso, o colapso do canal de plasma e o fluxo do dielétrico expelem os detritos erodidos (ABU QUDEIRI et al., 2020; SME, [s. d.]).
* O controle dinâmico do GAP por servomecanismo é essencial para a estabilidade do processo: folgas excessivamente reduzidas provocam curtos-circuitos, enquanto folgas excessivas impedem a ionização do dielétrico e a abertura do arco (OPEN UNIVERSITY, 2017; SME, [s. d.]).
* A camada superficial resultante da EDM apresenta tipicamente uma camada refundida (*recast layer*) dura e quebradiça, seguida de uma zona termicamente afetada (ZAC) e tensões residuais de tração que podem comprometer a vida em fadiga do componente se não houver acabamento posterior (ABU QUDEIRI et al., 2020).
* Na eletroerosão por penetração empregam-se fluidos dielétricos à base de hidrocarbonetos (óleos minerais refinados ou sintéticos de alto ponto de fulgor), enquanto na eletroerosão a fio utiliza-se predominantemente água deionizada com condutividade monitorada (ABU QUDEIRI et al., 2020; OPEN UNIVERSITY, 2017)[cite: 13].

---

## 4. Interpretações e hipóteses

* A ocorrência da legenda *"Erosão por fresamento"* na Figura 3.3 (p. 41) e das falhas tipográficas na página 42 (`60ª`, `0,18 um/Ra`) indica falha de revisão editorial e diagramação na obra de Lira (2017), e não a existência de um processo híbrido com esse nome naquele esquema.
* A afirmação do livro de que a temperatura tem pouca influência na EDM reflete uma confusão entre a **temperatura global da peça** (que permanece próxima à do banho dielétrico devido ao resfriamento contínuo) e a **temperatura microscópica pontual da descarga** (que atinge milhares de graus Celsius e governa a remoção e a formação da camada refundida).
* Do ponto de vista de controle e automação industrial, a EDM configura um sistema em malha fechada cujo desempenho depende do acoplamento entre a fonte pulsada (tensão, corrente, *pulse-on* e *pulse-off*), o servocontrole de posição do GAP e o sistema de filtragem e circulação do dielétrico[cite: 13].

---

## 5. Comparação entre as fontes e divergências

**Quadro 1 – Comparação entre Lira (2017, p. 39–43) e a literatura técnica especializada sobre eletroerosão**

| Aspecto avaliado | Texto e figuras de Lira (2017, p. 39–43) | Literatura técnica especializada (EDM) | Divergência identificada |
| :--- | :--- | :--- | :--- |
| **Influência da temperatura** | Afirma na p. 42 que a temperatura tem pouca influência e na p. 39 que quase não há alterações microestruturais, embora cite camadas refundidas. | Reconhece temperaturas pontuais extremas na centelha, gerando camada refundida (*recast layer*), ZAC e alteração metalúrgica superficial (ABU QUDEIRI et al., 2020). | Contradição interna no livro e subestimação dos efeitos térmicos superficiais na p. 42. |
| **Forças e tensões** | Declara na p. 42 que o processo é isento de forças e tensões por não haver contato físico. | Ausência de forças mecânicas de corte, mas presença de forças impulsivas da descarga e elevadas tensões residuais térmicas (ABU QUDEIRI et al., 2020). | O livro confunde ausência de contato mecânico direto com ausência de tensões residuais. |
| **Nomenclatura das modalidades** | Figura 3.3 rotula o esquema de corte a fio como *"Erosão por fresamento"*. | Divide a EDM clássica em penetração (*die-sinking EDM*) e a fio (*wire EDM*), além de furação rápida por EDM (OPEN UNIVERSITY, 2017). | Erro de legenda na Figura 3.3 do livro-base. |
| **Fluido dielétrico** | Cita óleo mineral e querosene de forma geral (p. 39). | Diferencia hidrocarbonetos específicos na penetração e água deionizada no corte a fio, desaconselhando querosene por segurança (OPEN UNIVERSITY, 2017). | Falta de distinção do dielétrico por modalidade e menção a fluido obsoleto/arriscado. |
| **Escolha entre EDM e fresamento** | Aponta o formato do eletrodo na penetração como vantagem direta sobre o fresamento (p. 43). | Avalia o *trade-off* entre custo/tempo de fabricação do eletrodo, taxa de remoção, dureza e geometria (SME, [s. d.]). | Visão simplificada no exemplo do livro frente à análise econômica e produtiva completa[cite: 13]. |

Fonte: Elaborado pelo autor com base em Lira (2017) e nas fontes técnicas consultadas[cite: 13].

---

## 6. Referências

ABU QUDEIRI, Jaber E. et al. Principles and characteristics of different EDM processes in machining tool and die steels. *Applied Sciences*, Basel, v. 10, n. 6, art. 2082, 2020. Disponível em: <https://doi.org/10.3390/app10062082>. Acesso em: 7 dez. 2026.

LIRA, Valdemir Martins. **Princípios dos processos de fabricação utilizando metais e polímeros**. São Paulo: Blucher, 2017. p. 39–43.

OPEN UNIVERSITY. **Electrical discharge machining (EDM) and grinding (EDG)**. Milton Keynes: The Open University, 2017.

SOCIETY OF MANUFACTURING ENGINEERS (SME). **Electrical discharge machining: fundamental manufacturing processes video series study guide**. [S. l.]: SME, [s. d.][cite: 13].