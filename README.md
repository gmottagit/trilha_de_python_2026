<h1 align="center">Trilha de Python 2026</h1>

<h2 align="center">Curso de Python ministrado pela for_code para os novos membros</h2>

<img width="1128" height="191" alt="for_code" src="capa.png" />

## Sobre a trilha

A Trilha de Python foi o curso de formação da liga acadêmica for_code para os novos membros, realizado em 2026. Ao longo dela, cada desafio propôs um problema prático para aplicar os assuntos estudados. Este repositório reúne os códigos que desenvolvi em três desses desafios.

## Conteúdo aprendido

1. Entrada e saída de dados, variáveis e conversão de tipos.
2. Estruturas condicionais e operadores lógicos.
3. Tratamento de erros com `try` e `except`.
4. Funções, parâmetros e retorno de valores.
5. Laços `for` e `while`, incluindo o controle de parada com `break`.
6. Listas, tuplas e conjuntos.
7. A função `zip()` e a construção de listas com *list comprehension*.
8. Versionamento de código com Git e GitHub.

## Desafios

### Desafio 1: planejador de viagem

Arquivo: [desafio1/desafio1.py](desafio1/desafio1.py)

Ajuda a decidir se uma viagem cabe no orçamento. O programa recebe o orçamento em reais, o destino, o preço da passagem em reais, o valor da diária da hospedagem em euros e a duração em dias. A hospedagem é convertida para reais com uma cotação fixa de 6,10. Ao final, ele informa o custo total, se a viagem é viável e quanto vai sobrar ou faltar.

### Desafio 2: simulador de batalha de cartas

Arquivo: [desafio2/simulador_tcg.py](desafio2/simulador_tcg.py)

Simula um duelo por turnos entre dois monstros, inspirado em jogos de cartas colecionáveis. O usuário informa o nome, o ataque e o HP de cada um. O primeiro monstro sempre começa, o sobrevivente revida e o placar é exibido a cada rodada, até que um dos dois chegue a 0 de HP.

### Desafio 3: inventário de laboratório

Arquivo: [desafio3/inventario_lab.py](desafio3/inventario_lab.py)

Organiza os dados de frascos de reagentes químicos distribuídos em três listas: nomes, lotes e purezas. O programa une essas listas em uma lista de tuplas, mostra quais reagentes diferentes existem e quantos são, descreve cada frasco e separa os lotes com pureza igual ou superior a 98%.

## Como executar

É necessário ter o Python 3 instalado. Não há dependências externas. Na raiz do repositório, execute o desafio desejado:

```bash
python desafio1/desafio1.py
python desafio2/simulador_tcg.py
python desafio3/inventario_lab.py
```

No desafio 1, use ponto para separar as casas decimais. Os códigos também podem ser executados no Google Colab.

## Licença

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE).
