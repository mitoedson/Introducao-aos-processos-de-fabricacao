# 3.1 — Introdução aos processos

## Conteúdo apresentado

O capítulo organiza processos de fabricação considerando a temperatura e a resistência mecânica como grandezas de transformação, relacionando na Figura 3.1 técnicas como solidificação, sinterização, deformação plástica, ruptura, remoção de material e manufatura aditiva. O texto da seção 3.1 afirma que, na Figura 3.1, a *temperatura* é o principal elemento na transformação acima da temperatura ambiente, descreve grupos associados à *resistência mecânica* ($\sigma_{\text{trabalho}} < \sigma_{\text{ruptura}}$ e $\sigma_{\text{trabalho}} > \sigma_{\text{ruptura}}$) e trata dos regimes térmicos de fusão ($T_{\text{trabalho}} > T_{\text{fusão}}$) e sinterização ($T_{\text{trabalho}} < T_{\text{fusão}}$ combinada a altos valores de pressão)[cite: 12].

<p align=center>**Figura 3.1 – Representação dos vários processos de manufatura classificados em função da aplicação de grandezas de transformação do estado da matéria-prima**

![Figura 3.1](image.png)

<p align=center>Fonte: Lira (2017, p. 38)[cite: 9, 12].

Entre os processos citados no texto da seção 3.1 e na Figura 3.1 estão:

* **Conformação por resistência mecânica ($\sigma_{\text{trabalho}} < \sigma_{\text{ruptura}}$ no texto):** forjamento, extrusão, trefilação, laminação e estampagem.
* **Remoção de material por ação mecânica / abrasiva ($\sigma_{\text{trabalho}} > \sigma_{\text{ruptura}}$ no texto):** torneamento, fresamento, aplainamento, retificação, furação, mandrilamento, brunimento, superacabamento, serramento, roscamento, alargamento, jato d'água, jato abrasivo e fluxo abrasivo.
* **Processos associados à fusão ($T_{\text{trabalho}} > T_{\text{fusão}}$ no texto):** eletroerosão, *laser* e plasma (indicados no texto como processos com remoção de cavacos) e lingotamento e fundição (indicados no texto como sem remoção de cavacos).
* **Consolidação por sinterização ($T_{\text{trabalho}} < T_{\text{fusão}}$ no texto, com altos valores de pressão):** sinterização (indicada no texto em referência à Figura 3.2, mas também presente na Figura 3.1 com $T_{\text{trabalho}} > T_{\text{fusão}}$)[cite: 12].

<p align=center>**Figura 3.2 – Representação dos vários processos de manufatura classificados em função da aplicação de temperatura como grandeza principal na transformação do estado físico da matéria-prima**

![Figura 3.2](image-3.png)

<p align=center>Fonte: Lira (2017, p. 40)[cite: 11, 12].

* **Outras técnicas presentes na Figura 3.1:** técnicas ligadas à adição/consolidação como FDM, SLS, estereolitografia e soldagem, além de ramificações envolvendo metais e polímeros[cite: 12].

---

## Análise crítica da classificação de processos de fabricação segundo temperatura e resistência mecânica

## 1. Contextualização, o que é analisado e ressalvas ao material

A análise incide sobre as Figuras 3.1 e 3.2 e os dois trechos da seção 3.1 ("Introdução") apresentados no livro-base, os quais buscam classificar processos de fabricação segundo as grandezas *temperatura* e *resistência mecânica*. Examina-se aqui tanto a coerência interna entre os diagramas e o texto introdutório quanto a adequação dessas formulações frente à física dos processos e a classificações normativas como a DIN 8580[cite: 11, 12].

Quando o texto analisado ou os diagramas apresentam formulações que divergem da física dos processos ou apresentam contradição interna entre figura e texto, cada ponto deve ser lido com **ressalvas**:

* **Contradição interna sobre a temperatura da sinterização ($T_{\text{trabalho}} > T_{\text{fusão}}$ na Figura 3.1 versus $T_{\text{trabalho}} < T_{\text{fusão}}$ no texto e na Figura 3.2):** a Figura 3.1 associa a sinterização a $T_{\text{trabalho}} > T_{\text{fusão}}$, enquanto o texto da seção 3.1 e a Figura 3.2 corrigem a relação para $T_{\text{trabalho}} < T_{\text{fusão}}$ combinada a altos valores de pressão. Cabe ressalva quanto à leitura isolada da Figura 3.1, pois na sinterização o processamento ocorre em regra abaixo da temperatura de fusão do material base principal (podendo ocorrer em estado sólido ou com fase líquida).
* **Divergência entre a Figura 3.1 e o texto quanto à deformação plástica e à tensão ($\sigma_{\text{trabalho}} < \sigma_{\text{ruptura}}$ no texto versus $\sigma_{\text{trabalho}} > \sigma_{\text{ruptura}}$ na figura):** o texto da seção 3.1 indica que forjamento, extrusão, trefilação, laminação e estampagem ocorrem com $\sigma_{\text{trabalho}} < \sigma_{\text{ruptura}}$, ao passo que a Figura 3.1 liga *Deformação plástica* a $\sigma_{\text{trabalho}} > \sigma_{\text{ruptura}}$ (a mesma condição ligada a *Ruptura*). Mesmo no texto, o uso de $\sigma_{\text{ruptura}}$ como critério único para separar conformação de remoção merece ressalva: a conformação plástica exige superar o limite de escoamento sem romper a peça, e na usinagem convencional ocorre deformação plástica localizada antes da separação do cavaco.
* **Associação da fusão ao uso de resistência elétrica:** o texto da seção 3.1 afirma que a fusão ($T_{\text{trabalho}} > T_{\text{fusão}}$) ocorre com o uso de resistência elétrica acima da temperatura ambiente, citando eletroerosão, *laser*, plasma, lingotamento e fundição. Merece ressalva, pois na prática industrial a fusão nesses processos não se limita ao aquecimento por resistência elétrica, envolvendo outras fontes e mecanismos térmicos (como combustão, arco elétrico, feixe de *laser* ou descarga elétrica/erosão).
* **Designação de eletroerosão, *laser* e plasma como processos "com remoção de cavacos":** o texto da seção 3.1 emprega essa expressão para esses processos, o que exige ressalva porque na engenharia de fabricação o cavaco refere-se tipicamente à remoção mecânica por ferramenta de corte em usinagem convencional, enquanto *laser*, plasma e eletroerosão atuam por mecanismos térmicos (fusão, vaporização ou descarga/erosão térmica).
* **Redução da classificação a temperatura e resistência mecânica:** embora o texto mencione pressão e tempo no caso da sinterização e trate o capítulo como descrição básica das grandezas de transformação e técnicas, o esquema privilegia duas grandezas como eixo central, o que exige ressalva quando usado isoladamente para analisar o comportamento dos materiais[cite: 11, 12].

---

## 2. Fatos sustentados pelas fontes

* A norma DIN 8580 (com edição DIN 8580:2022-12, que substituiu a edição de 2003) organiza os processos de fabricação em seis grupos principais: conformação primária / produção de forma original (*Urformen*), conformação plástica / mudança de forma (*Umformen*), separação (*Trennen*), união (*Fügen*), revestimento (*Beschichten*) e alteração das propriedades do material (*Stoffeigenschaften ändern*).
* A classificação da DIN 8580 apoia-se no critério da coesão do material (*Stoffzusammenhalt*) — verificando se o processo cria, mantém, reduz ou aumenta a coesão — e na natureza da modificação ou do revestimento aplicado.
* Os processos de fabricação podem ser classificados por mecanismos predominantes de transformação, sendo a resposta dos materiais influenciada por variáveis como temperatura, pressão, tempo e condições de resfriamento.
* A sinterização pode ocorrer em estado sólido ou com fase líquida, situando-se geralmente abaixo da temperatura de fusão do constituinte principal.
* Na usinagem convencional, há deformação plástica localizada antes da separação do cavaco[cite: 12].

---

## 3. Interpretações e hipóteses

* A divergência entre $T_{\text{trabalho}} > T_{\text{fusão}}$ na Figura 3.1 e $T_{\text{trabalho}} < T_{\text{fusão}}$ no texto e na Figura 3.2 para a sinterização, bem como a diferença entre o texto ($\sigma_{\text{trabalho}} < \sigma_{\text{ruptura}}$ na conformação e $\sigma_{\text{trabalho}} > \sigma_{\text{ruptura}}$ na remoção) e a Figura 3.1 ($\sigma_{\text{trabalho}} > \sigma_{\text{ruptura}}$ na deformação plástica e na ruptura), sugere falha de revisão ou inconsistência entre a primeira ilustração e o texto introdutório.
* A associação da fusão ao uso de resistência elétrica e o emprego de "remoção de cavacos" para *laser*, plasma e eletroerosão parecem indicar simplificação redacional no texto da seção 3.1 ao agrupar diferentes técnicas sob grandes categorias.
* Em estudo de engenharia, o texto da seção 3.1 e as Figuras 3.1 e 3.2 devem ser lidos como introdução terminológica inicial, exigindo confrontação com classificações normativas (como a DIN 8580) e com os mecanismos físicos reais de cada processo[cite: 11, 12].

---

## 4. Comparação entre as fontes e divergências

**Quadro 1 – Comparação entre o material analisado (seção 3.1) e fontes técnicas e normativas**

| Aspecto avaliado | Texto da seção 3.1 e Figuras 3.1 e 3.2 | Fontes técnicas e normativas (DIN 8580) | Divergência identificada |
| :--- | :--- | :--- | :--- |
| **Temperatura da sinterização** | Figura 3.1 indica $T_{\text{trabalho}} > T_{\text{fusão}}$; texto e Figura 3.2 indicam $T_{\text{trabalho}} < T_{\text{fusão}}$ com altos valores de pressão. | Sinterização ocorre abaixo da temperatura de fusão do material base principal (em estado sólido ou com fase líquida). | Contradição interna entre a Figura 3.1 e o texto/Figura 3.2; a Figura 3.1 diverge do regime típico da sinterização. |
| **Conformação e ruptura** | Texto indica $\sigma_{\text{trabalho}} < \sigma_{\text{ruptura}}$ na conformação e $\sigma_{\text{trabalho}} > \sigma_{\text{ruptura}}$ na remoção; Figura 3.1 associa deformação plástica e ruptura a $\sigma_{\text{trabalho}} > \sigma_{\text{ruptura}}$. | DIN 8580 separa grupos pela coesão do material; na usinagem convencional há deformação plástica localizada antes da separação do cavaco. | Inconsistência entre figura e texto no próprio material e simplificação da fronteira mecânica entre conformação e remoção. |
| **Mecanismo de fusão e remoção** | Texto associa fusão ao uso de resistência elétrica e chama eletroerosão, *laser* e plasma de processos com remoção de cavacos. | Distingue grupos de processos e mecanismos físicos sem restringir a fusão ao aquecimento por resistência elétrica nem chamar processos térmicos de remoção de cavacos. | Imprecisão terminológica e de meio térmico no texto da seção 3.1. |
| **Critério de classificação** | Parte de *temperatura* e *resistência mecânica*, mencionando pressão e tempo para a sinterização. | DIN 8580 estrutura seis grupos principais com base na coesão do material e na natureza da ação/transformação. | Esquema centrado em duas grandezas de condição/esforço frente a taxonomia sistemática por coesão e função[cite: 11, 12]. |

Fonte: Elaborado pelo autor com base em Lira (2017) e nas referências normativas consultadas[cite: 12].

![Sugestão de correção da Figura 3.1](image-7.png)

---

## 5. Referências

CNC24. **Overview of the main production groups according to DIN 8580**. [202-]. Disponível em: <https://www.cnc24.com/overview-of-the-main-production-groups/>. Acesso em: 7 dez. 2026.

GOBA REDAÇÃO. **DIN 8580: Die 6 Hauptgruppen der Fertigungsverfahren**. [202-]. Disponível em: <https://www.goba.de/glossar/din-8580>. Acesso em: 7 dez. 2026.

LASERON. **6 Hauptgruppen der Fertigungsverfahren - einfach erklärt**. 9 fev. 2021. Disponível em: <https://www.laser-on.de/lexikon/fertigungsverfahren/>. Acesso em: 7 dez. 2026.

LIRA, Valdemir Martins. **Princípios dos processos de fabricação utilizando metais e polímeros**. São Paulo: Blucher, 2017. p. 37–40.

MANI, M. et al. **Measurement science needs for real-time control of additive manufacturing powder bed fusion processes**. Gaithersburg: National Institute of Standards and Technology, 2013. (NISTIR 7913).

TECHPILOT. **Manufacturing process: Overview of industrial production**. [202-]. Disponível em: <https://www.techpilot.com/en/lexicon/manufacturing-process>. Acesso em: 7 dez. 2026[cite: 11, 12].