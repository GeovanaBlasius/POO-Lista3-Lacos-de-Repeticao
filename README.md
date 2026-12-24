# Lista 3 · Laços de Repetição

Exercícios de laços de repetição em Java (`for`, `while`, `do-while`): validação de entrada, séries, contagens, médias e menus.

![Java](https://img.shields.io/badge/Java-17%2B-orange)

## Contexto

Lista 3 da disciplina **Programação Orientada a Objetos I** (Ciência da Computação, IFC Campus Rio do Sul). Cada pasta é um exercício independente com um `src/Main.java`. Os números 4 e 25 não existem na lista.

## Exercícios

| Nº | Pasta | O que faz |
|---|---|---|
| 1 | `1-ValidaNota/` | Pede a nota até ela estar entre 0 e 10 |
| 2 | `2-NomeSenha/` | Pede nome e senha e não aceita senha igual ao nome |
| 3 | `3-ValidaInformacao/` | Valida nome (mais de 3 letras), idade (0 a 150), salário, sexo e estado civil |
| 5 | `5-Numero1a20/` | Imprime de 1 a 20 na horizontal e na vertical |
| 6 | `6- Impar1e50/` | Imprime os ímpares de 1 a 50 |
| 7 | `7-Intervalo/` | Lista os números entre dois valores |
| 8 | `8-SomaDoIntervalo/` | Soma os números entre dois valores |
| 9 | `9-GeradorDeTabuada/` | Tabuada de 1 a 10 de um número |
| 10 | `10-BaseExp/` | Potência calculada com laço (base elevada ao expoente) |
| 11 | `11-ParImpar/` | Lê 10 números e conta pares e ímpares |
| 12 | `12-Fibonacci/` | Mostra os N primeiros termos de Fibonacci |
| 13 | `13-Fatorial/` | Fatorial de um número |
| 14 | `14-Sequencia/` | Série S = 1/1 + 2/3 + 3/5 + ... com N termos |
| 15 | `15-SerieDeNumeros/` | Série S = (37×38)/1 + (36×37)/2 + ... com N termos |
| 16 | `16-ConjuntoDeNumeros/` | Menor, maior e soma de um conjunto de N números |
| 17 | `17-PrimouOUnao/` | Diz se o número é primo |
| 18 | `18-NumDivisiveis/` | Diz se é primo e lista os divisores |
| 19 | `19-Primo1eN/` | Primos de 1 a N e total de divisões feitas |
| 20 | `20-MediaNotas/` | Média de N notas |
| 21 | `21-MediaIdade/` | Média de idade de N pessoas: turma jovem, adulta ou idosa |
| 22 | `22-Candidatos/` | Votação entre 3 candidatos e contagem de votos |
| 23 | `23-AlunosPorTurma/` | Média de alunos por turma (máximo 40 por turma) |
| 24 | `24-CDs/` | Sem código-fonte (a pasta só tinha a configuração do IntelliJ) |
| 26 | `26-PanificadoraSrManoel/` | Tabela de preços de 1 a 50 pães (R$ 0,18 cada) |
| 27 | `27-LojasTabajara/` | Caixa: soma produtos até digitar 0 e calcula o troco |
| 28 | `28-Temperaturas/` | Menor, maior e média das temperaturas (000 encerra) |
| 29 | `29-Tabuada/` | Tabuada de um número entre um início e um fim escolhidos |
| 30 | `30-Academia/` | Cadastro de clientes (código, altura, peso): mais alto, mais magro e médias |
| 31 | `31-AlunoAlto/` | Entre 10 alunos, o mais alto e o mais baixo |
| 32 | `32-Acidentes/` | Estatísticas de acidentes de trânsito em 5 cidades |
| 33 | `33-Divida/` | Tabela de parcelamento de uma dívida com juros de 0% a 25% |
| 34 | `34-intervalo/` | Conta quantos números caem nas faixas 0-25, 26-50, 51-75 e 76-100 |
| 35 | `35-Lanchonete/` | Pedido na lanchonete por código do cardápio, com total |
| 36 | `36-Eleicao/` | Eleição com 4 candidatos, nulos e brancos, totais e percentuais |
| 37 | `37-Notas/` | Corrige provas de 10 questões com gabarito fixo; maior e menor acerto e média da turma |
| 37 | `37-NotasGabaritoProf/` | Mesmo exercício, mas o professor digita o gabarito antes |
| – | `Extra/` | Mostra um número inteiro positivo invertido |

## Pré-requisitos

- JDK 17 ou superior (testado com JDK 21)

## Como rodar

A partir da pasta do exercício:

```bash
cd 12-Fibonacci
javac -encoding UTF-8 -d out src/*.java
java -cp out Main
```

No IntelliJ IDEA: **File > Open** na pasta do exercício, marque `src` como *Sources Root* se preciso e rode `Main`.

## Estrutura

```
.
├── 1-ValidaNota/src/Main.java
├── ...
├── 37-NotasGabaritoProf/src/Main.java
└── Extra/src/Main.java
```

## Problemas conhecidos

- `37-NotasGabaritoProf`: **não compila**, há uma chave `}` sobrando no fim do arquivo.
- `24-CDs`: pasta sem código.

## Status e próximos passos

Concluído (exercícios de aula). Ideias:

- Corrigir a chave sobrando do 37 e escrever ou remover o 24
- Tratar entrada inválida com `try/catch` de `InputMismatchException`
- GitHub Actions que compila todas as pastas a cada push

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
