# Fabricação Mecânica: guia de estudo

Repositório de estudo da disciplina **Introdução à Fabricação Mecânica**, organizado a partir do livro de Lira (2017).

> **Referência base:** LIRA, Valdemir Martins. **Princípios dos processos de fabricação utilizando metais e polímeros**. São Paulo: Blucher, 2017.

As páginas indicadas em todo o repositório são as **páginas impressas do livro** (não as do PDF escaneado).

## Ideia central

O livro classifica os processos pelo **agente de transformação**, isto é, o que age sobre o material para dar forma à peça: temperatura, resistência mecânica (força/corte) ou adição de material. Estudar por agente, e não por lista de processos, facilita comparar e escolher um processo para cada peça.

## Mapa do conteúdo

| Bloco | Capítulos do livro | Páginas | Arquivo |
|---|---|---|---|
| Base | 1 Introdução aos sistemas de fabricação; 2 Sistema produtivo | 19–33 | [01-fundamentos](docs/01-fundamentos.md) |
| Temperatura em metais | 3 | 37–65 | [02-temperatura-metais](docs/02-temperatura-metais.md) |
| Resistência mecânica e temperatura | 4 | 67–140 | [03-conformacao-usinagem](docs/03-conformacao-usinagem.md) |
| Temperatura em polímeros | 5 | 141–181 | [04-temperatura-polimeros](docs/04-temperatura-polimeros.md) |
| Adição de material e soldagem | 6 | 187–210 | [05-adicao-soldagem](docs/05-adicao-soldagem.md) |
| Exercícios | 7 e 8 | 211–232 | [06-exercicios](docs/06-exercicios.md) |

## Ordem de estudo sugerida

1. **Fundamentos** (Cap. 1–2): leitura rápida; fixar tipos de produção e o papel da automação.
2. **Temperatura em metais** (Cap. 3) e **em polímeros** (Cap. 5): processos de princípio mais direto.
3. **Conformação e usinagem** (Cap. 4): o maior capítulo; estudar em três etapas (conformação, usinagem, acabamento).
4. **Adição de material e soldagem** (Cap. 6).
5. **Exercícios** (Cap. 7): revisão geral. Os exercícios de cada capítulo são feitos logo após a leitura dele.

## Método por processo

Cada processo recebe uma ficha preenchida a partir de [`templates/ficha-processo.md`](templates/ficha-processo.md), com o mesmo roteiro: agente de transformação, materiais, grandezas e fórmulas, vantagens e limitações, aplicações e tipo de produção.

## Estrutura do repositório

```text
.
├── README.md
├── docs/
│   ├── 01-fundamentos.md
│   ├── 02-temperatura-metais.md
│   ├── 03-conformacao-usinagem.md
│   ├── 04-temperatura-polimeros.md
│   ├── 05-adicao-soldagem.md
│   └── 06-exercicios.md
├── templates/
│   └── ficha-processo.md
└── fichas/            # fichas preenchidas, uma por processo
```

## Progresso

Acompanhe o avanço pelas caixas de seleção (`- [ ]` / `- [x]`) em cada arquivo de `docs/`.
