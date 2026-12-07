# Capítulo 3 — Temperatura em metais como agente de transformação

## Apresentação

Este capítulo estuda processos de fabricação nos quais a temperatura atua como agente de transformação dos materiais metálicos. São abordados processos térmicos de remoção, corte e conformação, além de processos de solidificação e consolidação de pós.

O texto-base é *Princípios dos processos de fabricação utilizando metais e polímeros*, de Valdemir Martins Lira (2017). O conteúdo foi reorganizado em arquivos independentes para facilitar consulta, revisão e manutenção no GitHub. As explicações do livro são preservadas como referência de estudo, mas afirmações técnicas, valores e classificações são confrontados com fontes complementares.

## Sumário

1. [3.1 — Introdução aos processos](03-01-introducao-processos.md)
2. [3.2 — Eletroerosão](03-02-eletroerosao.md)
   - [3.2.1 — Eletroerosão: exemplo](03-02-01-eletroerosao-exemplo.md)
3. [3.3 — Laser](03-03-laser.md)
   - [3.3.1 — Laser: exemplo](03-03-01-laser-exemplo.md)
   - [3.3.2 — Referências originais do livro](03-03-02-laser-referencias-originais.md)
4. [3.4 — Plasma](03-04-plasma.md)
   - [3.4.1 — Plasma: exemplo](03-04-01-plasma-exemplo.md)
   - [3.4.2 — Referências originais do livro](03-04-02-plasma-referencias-originais.md)
5. [3.5 — Fundição](03-05-fundicao.md)
6. [3.6 — Lingotamento](03-06-lingotamento.md)
7. [3.7 — Sinterização](03-07-sinterizacao.md)
8. [3.8 — Exercícios resolvidos](03-08-exercicios-resolvidos.md)
9. [3.9 — Exercícios propostos](03-09-exercicios-propostos.md)

> **Nota sobre a organização:** não foi criado arquivo 3.10. As referências bibliográficas originalmente apresentadas pelo autor e as fontes complementares usadas na análise foram reunidas na bibliografia deste README, conforme decisão editorial.

## Síntese do capítulo

Os processos estudados podem ser agrupados conforme o mecanismo predominante de transformação:

- **Remoção térmica por descarga elétrica:** eletroerosão, que remove material de peças eletricamente condutoras por descargas controladas em um meio dielétrico.
- **Processamento por laser:** aquecimento localizado, corte, gravação e conformação assistida, com resultados dependentes da potência, velocidade, foco, material e estratégia de processamento.
- **Processamento por plasma:** uso de gás ionizado em diferentes aplicações; no corte a plasma, um arco constrito funde o material e o jato expulsa o metal fundido.
- **Fundição:** preenchimento de um molde com metal líquido, seguido de solidificação. O método de moldagem influencia custo, precisão, acabamento, produtividade e limitações geométricas.
- **Lingotamento:** solidificação de metal em lingotes ou, no processo contínuo, produção integrada de semiprodutos como placas e tarugos.
- **Sinterização:** consolidação de pós por aquecimento controlado, com ou sem formação de fase líquida.

Uma leitura transversal do capítulo evidencia que a seleção do processo não depende apenas da temperatura. Também importam composição e microestrutura do material, geometria, tolerâncias, acabamento, volume de produção, energia, segurança, manutenção e controle do processo.

## Pontos técnicos que merecem atenção

1. A ausência de contato mecânico na eletroerosão não significa ausência de efeitos térmicos, tensões residuais ou alterações metalúrgicas.
2. Plasma é uma condição física da matéria e um meio tecnológico, não um processo industrial único.
3. As temperaturas e velocidades apresentadas em exemplos não devem ser tratadas como parâmetros universais.
4. Lingotamento contínuo e fundição de peças são operações relacionadas à solidificação, mas têm finalidades e configurações distintas.
5. Na sinterização de WC-Co, a rota industrial usual envolve sinterização em fase líquida: o ligante de cobalto pode fundir enquanto os grãos de WC permanecem sólidos.
6. Em exercícios, gabaritos e resultados impressos devem ser distinguidos de resoluções tecnicamente revisadas.

## Critérios editoriais

- A numeração original do livro foi preservada nos títulos.
- Cada seção principal ou subseção relevante possui arquivo próprio; subdivisões internas extensas, como as modalidades de fundição, permanecem no arquivo 3.5 para evitar fragmentação excessiva.
- Correções, ressalvas e complementações são identificadas como análise crítica ou inserção complementar.
- Enunciados e alternativas são transcritos conforme o material consultado quando legíveis. Trechos ilegíveis ou não confirmados são explicitamente sinalizados; não são reconstruídos por conjectura.
- As figuras originais devem ser inseridas em `imagens/` quando os arquivos de imagem da digitalização estiverem disponíveis. Nesta versão, não foram substituídas por imagens ilustrativas externas, pois não foi possível extrair com segurança as figuras originais do PDF nesta etapa.

## Bibliografia

### Obra-base

LIRA, Valdemir Martins. *Princípios dos processos de fabricação utilizando metais e polímeros*. São Paulo: Blucher, 2017. Cap. 3, p. 37–63.

### Referências originais do livro

As referências abaixo foram identificadas nas subseções bibliográficas do capítulo. Dados editoriais ou endereços eletrônicos que não estavam legíveis no exemplar não foram completados por inferência.

CHEN, F.; CHANG, J. F. *Lecture notes on principles of plasma processing*. New York: Kluwer Academic/Plenum Publishers, 2003.

LIEBERMAN, Michael A.; LICHTENBERG, Allan J. *Principles of plasma discharges and materials processing*. Hoboken: John Wiley, 1994.

SHUL, R. J.; PEARTON, S. J. (ed.). *Handbook of advanced plasma processing techniques*. Berlin: Springer, 2000.

TELECURSO 2000. *Corte com laser*. Aula 62. [Dados editoriais não identificados no exemplar consultado].

TRUMPF. *Corte, uma das principais aplicações do laser no setor metal-mecânico*. Referência eletrônica citada pelo livro; acesso registrado pelo autor em 2 ago. 2014. URL impressa parcialmente ilegível.

VASCONCELLOS, E. *O laser*. São Paulo, 2001. Referência eletrônica citada pelo livro; URL impressa parcialmente ilegível.

### Referências complementares utilizadas na análise

ABU QUDEIRI, Jaber E. et al. Principles and characteristics of different EDM processes in machining tool and die steels. *Applied Sciences*, Basel, v. 10, n. 6, art. 2082, 2020. DOI: https://doi.org/10.3390/app10062082.

CAMPBELL, John. *Complete casting handbook: metal casting processes, metallurgy, techniques and design*. 2. ed. Oxford: Butterworth-Heinemann, 2015.

EUROPEAN ALUMINIUM ASSOCIATION. *The aluminium automotive manual: manufacturing — casting methods*. 2002. Disponível em: https://european-aluminium.eu/wp-content/uploads/2022/11/aam-manufacturing-1-casting-methods.pdf. Acesso em: 7 dez. 2026.

HURTUK, Donald J. Steel ingot casting. In: ASM INTERNATIONAL. *ASM handbook: casting*. Materials Park: ASM International, 2008. v. 15, p. 911–917. DOI: https://doi.org/10.31399/asm.hb.v15.a0005295.

METAL POWDER INDUSTRIES FEDERATION (MPIF). *Conventional powder metallurgy process*. Princeton: MPIF, [s. d.]. Disponível em: https://www.mpif.org/IntrotoPM/Processes/ConventionalPowderMetallurgy.aspx. Acesso em: 7 dez. 2026.

OPEN UNIVERSITY. *Electrical discharge machining (EDM) and grinding (EDG)*. Milton Keynes: The Open University, 2017.

SOCIETY OF MANUFACTURING ENGINEERS (SME). *Electrical discharge machining: fundamental manufacturing processes video series study guide*. [S. l.]: SME, [s. d.].

STANCIU, Victor I. et al. Reactive sintering of cemented carbides. *Alloys*, v. 4, n. 3, art. 15, 2025. DOI: https://doi.org/10.3390/alloys4030015.

THOMAS, Brian G. Continuous casting. *Yearbook of Science and Technology*. New York: McGraw-Hill, 2004.

THOMAS, Brian G. Continuous casting practices for steel: past, present and future. *Metals*, Basel, v. 12, n. 5, art. 862, 2022. DOI: https://doi.org/10.3390/met12050862.

> **Nota bibliográfica:** as referências complementares acima representam as fontes efetivamente identificadas durante a análise. Antes de uma publicação acadêmica definitiva, recomenda-se conferir edição, paginação, autoria institucional e disponibilidade dos endereços eletrônicos. Não foram inventados URLs para referências impressas ilegíveis.
