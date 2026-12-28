# Mais Códigos em python

## Conteúdo dos exercícios

* **Classificação de notas (detalhada)**: lê uma nota com `float(input())` e exibe mensagens diferentes conforme faixas de valores (`> 10.1`, `> 9.5`, `> 8`, `> 7`, `> 6.0`, `< 4.9`, `< 5.9`)[cite: 1].
* **Verificação simples de aprovação**: lê uma nota e avalia condições independentes com `if` (`>= 9.5`, `>= 6`, `<= 5`)[cite: 2].
* **Faixa etária**: lê a idade e classifica em criança (`< 13`), adolescente (`< 18`), adulto (`< 60`) ou idoso (`else`) usando `if` / `elif` / `else`[cite: 3].
* **Maioridade**: lê a idade como número inteiro (`int`) e verifica se é maior ou menor usando `if` e `else`[cite: 6, 8].
* **Verificação de nome**: lê um nome (`input`) e compara com `"Danilo"` usando `==` em uma estrutura `if` / `else`[cite: 7].
* **Apresentação com `f-string`, operações e `print` básico**:
  * Lê `nome` e `idade` e monta uma frase formatada com `f"..."`[cite: 4].
  * Lê dois números decimais (`float`), calcula soma e subtração e exibe os resultados com `f-string`[cite: 4].
  * Exercícios iniciais com `print` exibindo mensagens de texto na tela[cite: 4, 5].

## Como executar

1. Tenha o **Python 3** instalado no computador ou abra um ambiente como o Jupyter Notebook / Google Colab.
2. Abra o arquivo ou célula correspondente ao exercício desejado.
3. Execute o código e digite os valores solicitados no terminal ou na saída da célula.

## Pontos de atenção observados nos testes

* **Erro de digitação na faixa etária**: na linha de criança aparece `80print("Você é criança")`, o que causa erro de sintaxe; o correto é manter apenas `print("Você é criança")`[cite: 3].
* **Múltiplos `if` independentes**: no código simplificado de notas, usar vários `if` seguidos faz com que uma nota como `10` atenda a mais de uma condição (`>= 9.5` e `>= 6`), imprimindo mais de uma mensagem[cite: 2].
* **Limites nas faixas de notas**: no código detalhado, valores exatos como `6.0`, `4.9` ou `5.9` não entram nas comparações estritas (`>` ou `<`) definidas ali[cite: 1].