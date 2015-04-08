<html>
	<head>
		<h1><title> Requisitos Funcionais </title></h1>		
	</head>
          <h5> Aqui estão definidas as funções que o sistema deve realizar. Os requisitos estão agrupados de acordo com suas características.</h5>

<h5> Por convenção, os requisitos são indicados e referenciados por um indicador no formato [RFxx], para os requisitos funcionais, e no formato [RNFxx], para os não funcionais, onde xx se refere ao número do requisito. Os requisitos também possuirão os nomes dos casos de uso relacionados. </h5>
<br><br>
<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>
</tr>
<tr>
<td>[RF01] Cadastrar Usuário (clientes)</td>
<td>[UC 01]</td>
<td> Permite que o usuário se cadastre para realizar compras. Cada usuário deve informar um nome completo, CPF, RG e data de Nascimento. O CPF será seu ID. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF02] Cadastrar Empresa</td>
<td>[UC 02]</td>
<td> Permite a empresa se cadastre no sistema da agência. Para isso, deve informar CNPJ, razão social, cidades origem e destino e senha. Somente através deste cadastro, a empresa terá acesso à suas informações. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF03] Cadastrar viagens</td>
<td>[UC 03]</td>
<td> Permite que uma linha aérea cadastre as viagens que estão previstas. Em cada viagem, a empresa deverá especificar o destino, dia e hora do voo e valor das passagens. Para isso, a empresa deve estar logada no sistema. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF04] Cadastrar aviões</td>
<td>[UC 04]</td>
<td> Permite que uma linha aérea cadastre os seus aviões. Neste cadastro, a empresa deverá especificar o número de identificação de cada avião, ano de fabricação e quantidade de assentos. Para isso, a empresa deve estar logada no sistema. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF05] Login Empresa</td>
<td>[UC 05]</td>
<td> Permite que a empresa tenha acesso a seus dados, acrescente informação ou edite seus dados. Para isso, a empresa deve informar  CNPJ e senha. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF06] Login Cliente</td>
<td>[UC 06]</td>
<td> Permite que o usuário tenha acesso a seus dados, acrescente informação, edite seus dados e compre passagens. Para isso, ele deve informar CPF e senha. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF07] Logoff Empresa</td>
<td>[UC 07]</td>
<td> Permite a empresa sair do sistema. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF08] Logoff Cliente</td>
<td>[UC 08]</td>
<td>Permite o usuário sair do sistema. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF09] Cancelar Viagens</td>
<td>[UC 09]</td>
<td>Em caso de cancelamento de viagem, ela poderá ser excluída. Apenas o administrador ou a empresa dona da viagem pode excluí-la. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF10] Visualizar empresas cadastradas</td>
<td>[UC 10]</td>
<td>Permite que um cliente tenha acesso à lista de todas as linhas aéreas. Para isso, o cliente deve estar logado no sistema. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF11] Listar viagens</td>
<td>[UC 11]</td>
<td>Permite que um cliente tenha acesso às viagens cadastradas anteriormente pelas linhas aéreas. Podendo escolher entre uma delas para comprar passagens.  Para isso, o cliente deve estar logado no sistema. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>
</tr>
<tr>
<td>[RF12] Procurar viagens</td>
<td>[UC 12]</td>
<td>Permite que um cliente tenha acesso às viagens marcadas para determinado dia. Para isso, o cliente deve estar logado no sistema e informar a data em que deseja realizar a viagem. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF13] Buscar cidades </td>
<td>[UC 13]</td>
<td>O usuário poderá buscar cidades origem e destino previamente cadastrados pelas linhas aéreas. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>
</tr>
<tr>
<td>[RF14] Selecionar viagem </td>
<td>[UC 14]</td>
<td>Permite que um cliente selecione a viagem em que deseja fazer compra de passagem. Para isso, o cliente deve estar logado no sistema. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF15] Escolher assento </td>
<td>[UC 15]</td>
<td>Permite que um cliente selecione qualquer assento que estiver disponível. Para isso, o cliente deve estar logado no sistema e ter selecionado uma viagem. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF16] Adicionar nova passagem </td>
<td>[UC 16]</td>
<td>Se desejar, um cliente pode adicionar outras passagens para a mesma viagem. Para esta opção, o cliente deve estar logado no sistema e ter feito a compra de pelo menos uma passagem. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF17] Finalizar compra </td>
<td>[UC 17]</td>
<td>Conclui a compra de passagens. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF18] Escolher forma de pagamento</td>
<td>[UC 18]</td>
<td>Permite que um cliente selecione qual a forma de pagamento das passagens. Para isso, o cliente deve estar logado no sistema e ter finalizado a compra. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF19] Imprimir voucher</td>
<td>[UC 19]</td>
<td>Ao finalizar a compra, o cliente pode imprimir seu recibo de compra. Ele será o identificador na hora do embarque. </td>
</table>

<table>
<tr>
<td><h5>Identificação:</h5></td>
<td><h5>Casos de Uso relacionados:</h5></td>
<td><h5>Descrição:</h5></td>

</tr>
<tr>
<td>[RF19] Imprimir voucher</td>
<td>[UC 19]</td>
<td>Ao finalizar a compra, o cliente pode imprimir seu recibo de compra. Ele será o identificador na hora do embarque. </td>
</table>
</html>