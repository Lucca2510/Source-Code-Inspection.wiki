<h1>1	Engenharia de Requisitos</h1>

As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere uma quantia para comprar passagens. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.O cliente poderá comprar varias passagens em uma operação.

<h2>1.1	Catálogo dos Atores</h2>
<table>
<tr>
<td>
Ator
</td>
<td>
Descrição
</td>
</tr>
<tr>

<td>Cliente</td><td>Usuário da máquina de vender bilhetes.</td>
</tr>
</table>

<h2>1.2	Diagrama dos Casos de Uso</h2>

 ![](https://github.com/lufe123/Source-Code-Inspection/blob/master/ImagesWiki/casodeuso.png)


<h2>1.3	Especificação dos Casos de Uso</h2>

<h3>1.3.1	CSU01 – Inserir dinheiro</h3>
<table>
<tr><td>Identificador</td>	<td>CSU01</td></tr>
<tr><td>Nome</td>	<td>Inserir dinheiro</td></tr>
<tr><td>Atores</td>	<td>Cliente</td></tr>
<tr><td>Sumário</td>	<td>Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.</td></tr>
<tr><td>Complexidade</td>	<td>Médio</td></tr>
<tr><td>Regras de Negócio</td>	<td>N/D</td></tr>
<tr><td>Pré-condições	N/D</td></tr>
<tr><td>Pós-condição</td>	<td>O valor inserido é adicionado ao saldo total disponível.</td></tr>
<tr><td>Pontos de Inclusão</td>	<td>N/D</td></tr>
<tr><td>Pontos de Extensão</td>	<td>N/D</td></tr>

<tr><th colspan="2">Fluxo Principal</th></tr>
<tr><td>Ações do Ator</td>	<td>Ações do Sistema</td></tr>
<tr><td>1. O Cliente insere uma nota de papel-moeda.</td></tr>	
<tr>	<td></td><td>2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.</td></tr>
<tr>	<td></td><td>3. O Sistema valida a nota de papel-moeda inserida.</td></tr>
<tr>	<td></td><td>4. O Sistema adiciona o valor ao saldo disponível.</td></tr>
<tr>	<td></td><td>5. O Sistema informa que a nota de papel-moeda foi aceita.</td></tr>
<tr>	<td></td><td>6. O sistema informa o saldo atual. Caso de Uso é encerrado.</td></tr>

<tr><th colspan="2">Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.</th></tr>
<tr><td>Ações do Ator</td>	<td>Ações do Sistema</td></tr>
<tr> <td></td>       <td>	1. O Sistema devolve a nota de papel-moeda.</td></tr>
<tr> <td></td>       <td>	2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.</td></tr>
<tr><td>3. O Cliente retira a nota de papel-moeda.</td>  <td></td> </tr>	
<tr> <td></td>   <td>4. Volta ao passo 6 do Fluxo Principal.</td></tr>

</table>
<h3>1.3.2	CSU02 – Solicitar bilhete</h3>
<table>
<tr><td>Identificador</td>	<td>CSU02</td></tr>
<tr><td>Nome</td>	<td>Solicitar bilhete</td></tr>
<tr><td>Atores</td>	<td>Cliente</td></tr>
<tr><td>Sumário</td>	<td>Um único bilhete de transporte é impresso.<td></tr>
<tr><td>Complexidade</td>	<td>Fácil</td></tr>
<tr><td>Regras de Negócio</td>	<td>N/D</td></tr>
<tr><td>Pré-condições</td>	<td>N/D</td></tr>
<tr><td>Pós-condição</td>	<td>Um bilhete é impresso e seu valor é debitado do saldo disponível.</td></tr>
<tr><td>Pontos de Inclusão</td>	<td>N/D</td></tr>
<tr><td>Pontos de Extensão</td>	<td>N/D</td></tr>

<tr><th colspan="2">Fluxo Principal</th></tr>
<tr>Ações do Ator	Ações do Sistema</tr>
<tr><td>1. O Cliente solicita impressão do bilhete de transporte.</td><td></td></tr>	
<tr>	<td></td><td>2. O Sistema verifica o saldo e emite o bilhete.</td></tr>
<tr>	<td></td><td>3. O sistema informa o saldo atual. Caso de Uso é encerrado.</td></tr>

<tr><th colspan="2">Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.</th></tr>
<tr><td>Ações do Ator</td>	<td>Ações do Sistema</td></tr>
<tr>    <td></td><td>1. O Sistema informa que o saldo é insuficiente.</td></tr>
<tr>	<td></td><td>2. Volta ao passo 3 do Fluxo Principal.</td></tr>

</table>

<h3>1.3.2	CSU03 – Solicitar troco</h3>
<table>
<tr><td>Identificador</td>	<td>CSU03</td></tr>
<tr><td>Nome</td>	<td>Solicitar troco</td></tr>
<tr><td>Atores</td>	<td>Cliente</td></tr>
<tr><td>Sumário</td>	<td>O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda.</td></tr>
<tr><td>Complexidade</td>	<td>Fácil</td></tr>
<tr><td>Regras de Negócio</td>	<td>N/D</td></tr>
<tr><td>Pré-condições</td>	<td>N/D</td></tr>
<tr><td>Pós-condição</td>	<td>O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.</td></tr>
<tr><td>Pontos de Inclusão</td>	<td>N/D</td></tr>
<tr><td>Pontos de Extensão</td>	<td>N/D</td></tr>

<tr><th colspan="2">Fluxo Principal</th></tr>
<tr><td>Ações do Ator</td>	<td>Ações do Sistema</td></tr>
<tr><td>1. O Cliente solicita devolução do saldo restante como troco.</td><td></td></tr>	
<tr><td></td><td>	2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.</td></tr>
<tr><td></td><td>	3. O Sistema zera o valor do saldo.</td></tr>
<tr><td></td><td>	3. O sistema informa o saldo atual. Caso de Uso é encerrado.</td></tr>
</table>


<h2>1.4	Protótipos</h2>

<h3>1.4.1	Tela principal</h3>


![](https://github.com/lufe123/Source-Code-Inspection/blob/master/ImagesWiki/telaPrinc1.png)
 


<h1>2	Projeto Orientado a Objetos</h1>

<h2>2.1	Diagrama de Classes Principal</h2>
![](https://github.com/lufe123/Source-Code-Inspection/blob/master/ImagesWiki/diagramaClasses.png)
 


<h2>2.2	Diagrama de Classes de interação</h2>
![](https://github.com/lufe123/Source-Code-Inspection/blob/master/ImagesWiki/classesIteracao.png)
 
<h2>2.3	Diagrama de Seqüência – Inserir dinheiro</h2>

 ![](https://github.com/lufe123/Source-Code-Inspection/blob/master/ImagesWiki/seqDinheiro.png)

<h2>2.4	Diagrama de Seqüência – Solicitar bilhete</h2>

 ![](https://github.com/lufe123/Source-Code-Inspection/blob/master/ImagesWiki/seqBilhete.png)
 

<h2>2.5	Diagrama de Seqüência – Solicitar troco</h2>

 

 ![](https://github.com/lufe123/Source-Code-Inspection/blob/master/ImagesWiki/seqTroco.png)

É importante salientar que estes diagramas representam apenas o fluxo principal dos casos de uso.


***