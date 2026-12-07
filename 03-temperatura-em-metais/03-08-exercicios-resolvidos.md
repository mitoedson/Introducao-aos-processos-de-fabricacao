# 3.8 — Exercícios resolvidos

**Livro-base:** Lira (2017), p. 61–63.

> **Nota de transcrição:** os enunciados abaixo foram recompostos a partir do trecho consultado e do registro de análise. A digitalização disponível não permitiu confirmar todos os caracteres e elementos gráficos. A afirmação IV do exercício 3.8.1 não foi localizada com segurança e, por isso, não foi inventada. As figuras originais 3.23 e 3.24 devem ser inseridas quando os recortes da digitalização estiverem disponíveis.

## 3.8.1 — Verdadeiro ou falso

### Enunciado

Analise as frases e assinale V (verdadeiro) ou F (falso).

I. **Eletroerosão:** processo de usinagem em que a remoção controlada de material é feita por intermédio de fusão ou vaporização por conta das faíscas elétricas de alta frequência.

II. **Eletroquímica:** quando se aciona o interruptor de um aparelho movido a pilha, fecha-se o circuito de uma corrente elétrica alimentada pela reação química que ocorre no interior das pilhas.

III. **Laser:** “amplificação da luz por emissão estimulada de radiação”, obtida por um dispositivo que produz radiação eletromagnética.

IV. **Não transcrita:** o trecho correspondente não foi confirmado na digitalização consultada.

V. **Arco plasma:** é um estado da matéria similar ao gás, no qual certa porção das partículas é ionizada. A premissa básica é que o aquecimento de um gás provoca a dissociação das suas ligações moleculares.

**Gabarito registrado no livro:** V, V, V, V. A ausência da afirmação IV na transcrição impede associar com segurança cada resposta a uma frase.

### Resolução e análise crítica

- **Eletroerosão:** correta em linhas gerais. A remoção ocorre por descargas elétricas controladas, com fusão e vaporização localizadas, em meio dielétrico.
- **Eletroquímica:** correta como explicação geral de uma pilha, que converte energia química em elétrica. Não define, por si só, usinagem eletroquímica.
- **Laser:** correta quanto à expansão da sigla.
- **Plasma:** exige ressalva. Dissociação molecular e ionização são fenômenos diferentes; a dissociação isoladamente não caracteriza plasma.

## 3.8.2 — Seleção do processo de fabricação

### Enunciado

Na Figura 3.23, tem-se um coletor turbo usado em automóvel. Para a fabricação do produto, pede-se assinalar o processo mais adequado.

a) Fundição de precisão pelo processo de cera perdida.

b) Fundição em casca (*shell molding*).

c) Fundição em coquilha.

d) Fundição por lingotamento.

e) Fundição centrífuga.

**Figura 3.23 — Coletor turbo usado em automóvel.**  
*[Inserir aqui o recorte original da Figura 3.23, extraído da página impressa correspondente. Não substituir por imagem ilustrativa sem identificação.]*

### Resposta registrada

Alternativa **b — fundição em casca**.

### Análise crítica

A fundição em casca é uma escolha plausível por oferecer acabamento superficial e precisão dimensional adequados a determinadas peças. Contudo, a imagem não permite determinar inequivocamente a rota industrial real. Coletores automotivos podem ser produzidos por diferentes processos, dependendo do material, geometria interna, volume e requisitos.

A resposta deve ser entendida como a alternativa esperada no exercício, não como regra geral para coletores automotivos.

## 3.8.3 — Cálculo aplicado à fundição centrífuga

### Enunciado

O material deve ser fundido centrifugado no molde mostrado na Figura 3.24. Pede-se determinar:

a) força centrípeta (\(F_c\));

b) velocidade mínima do molde (\(v_{min}\));

c) rotação mínima do molde (\(n_{min}\)), para impedir que o material perca contato com a superfície interna do molde;

d) rotação no eixo do molde (\(n_{molde}\)).

**Dados fornecidos:**

- motor AC: 2 CV;
- rotação do motor: 1.750 rpm;
- diâmetro do molde: 150 mm;
- diâmetro da polia motora \(D_1\): 50 mm;
- diâmetro da polia movida \(D_2\): 120 mm;
- gravidade: \(g=10\ m/s^2\).

**Figura 3.24 — Esquema do molde e da transmissão.**  
*[Inserir aqui o recorte original da Figura 3.24.]*

### Resolução

#### a) Força centrípeta

A relação física é:

\[
F_c = m\frac{v^2}{R}
\]

Na condição de contato apresentada pelo exercício, a força centrípeta é fornecida pela resultante entre a força normal e o peso, conforme a orientação do sistema.

Como a massa do material não foi informada, não é possível determinar um valor numérico de força. Pode-se, porém, resolver a velocidade mínima, pois a massa se cancela.

#### b) Velocidade mínima

Na condição-limite, a força normal é nula:

\[
m\frac{v_{\min}^2}{R}=mg
\]

\[
v_{\min}=\sqrt{Rg}
\]

O raio do molde é:

\[
R=\frac{150}{2}=75\ mm=0{,}075\ m
\]

\[
v_{\min}=\sqrt{0{,}075\times10}
\]

\[
\boxed{v_{\min}=0{,}866\ m/s}
\]

#### c) Rotação mínima

\[
\omega_{\min}=\frac{v_{\min}}{R}
=\frac{0{,}866}{0{,}075}
=11{,}55\ rad/s
\]

Conversão correta para rpm:

\[
n_{\min}=\omega_{\min}\frac{60}{2\pi}
\]

\[
\boxed{n_{\min}\approx110{,}3\ rpm}
\]

**Correção identificada:** o livro apresenta 692,8 rpm. Esse valor resulta de multiplicar rad/s por 60 sem dividir por \(2\pi\). A conversão correta exige considerar \(2\pi\) radianos por volta.

#### d) Rotação efetiva do molde

Para transmissão ideal por correia, sem escorregamento:

\[
n_{motor}D_1=n_{molde}D_2
\]

\[
n_{molde}=1750\frac{50}{120}
\]

\[
\boxed{n_{molde}=729{,}2\ rpm}
\]

A rotação calculada é superior à rotação mínima corrigida. A conclusão vale sob as hipóteses simplificadoras do exercício.

### Observações críticas

- A massa é necessária para calcular numericamente a força centrípeta.
- A potência do motor não é necessária para a relação de velocidades das polias; seria útil para avaliar torque, potência disponível e aceleração.
- A transmissão foi considerada ideal, sem perdas ou escorregamento.
- A condição de rotação mínima é uma simplificação do comportamento real do metal líquido.

## Referências

LIRA, Valdemir Martins. *Princípios dos processos de fabricação utilizando metais e polímeros*. São Paulo: Blucher, 2017. p. 61–63.

INDIAN INSTITUTE OF TECHNOLOGY (IIT). *Design for casting*. National Programme on Technology Enhanced Learning (NPTEL), [s. d.]. Disponível em: https://archive.nptel.ac.in/content/storage2/courses/112101005/modules/lec3-2/1.11.html. Acesso em: 7 dez. 2026.
