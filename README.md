## → Calculadora de ITBI em Java

Está Classe implementa uma Calculadora de ITBI (Imposto de Transmissão de Bens Imóveis) utilizando a classe JOptionPane para interação com o usuário.
O programa solicita os valores de transação, valor venal e a porcentagem do ITBI, e então calcula o imposto com base no maior valor entre a transação e o valor venal, conforme a legislação brasileira.

## → Descrição do Programa

A classe ClassCalculaItbi realiza as seguintes etapas:

Solicita ao usuário:↓

→ Valor de transação do imóvel;↓

→ Valor venal do imóvel;↓

→ Percentual de ITBI aplicado pelo município.↓

Determina automaticamente o maior valor entre o valor de transação e o valor venal, utilizando o método Math.max().

Calcula o valor do imposto ITBI com base na fórmula:

Exibe uma mensagem com:

A base de cálculo utilizada;

O valor total do imposto a pagar.

Trata possíveis erros de entrada, como valores não numéricos, exibindo mensagens amigáveis ao usuário.

## → Tecnologias Utilizadas

Linguagem: Java

Biblioteca: javax.swing.JOptionPane (para entrada e saída de dados gráficas)

## → Como Executar

Ter o Java JDK instalado em sua máquina.

Salve o arquivo com o nome ClassCalculaItbi.java.

Compile a Classe:

Execute a Classe:

Preencha os campos conforme solicitado e visualize o resultado do cálculo.

→ Exemplo de Entrada

Valor de transação: 390000

Valor venal: 230000

Valor ITBI: 3

→ Exemplo da Saída

Base de cálculo: R$ 390000,00

Imposto ITBI: R$ 11700,00

## → Usuário digitar algo que não seja um número válido

Mensagem → Digite apenas números.

## → Autor

Clauciano Weber
Projeto de uma Classe para fim educacional em Java — Cálculo de Imposto ITBI
