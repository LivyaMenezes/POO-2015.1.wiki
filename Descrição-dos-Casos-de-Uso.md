<html>
	<head>
		<h1><title> Descrição dos Casos de Uso </title></h1>		
	</head>
          <h5> Por convenção, os casos de uso são indicados e referenciados por um indicador no formato [UCxx], onde xx se refere ao número do caso de uso.</h5>

<h3>Estrutura dos casos de uso</h3>
<h4>Cada caso de uso terá o seguinte formato:</h4>
  • Atores: Os modelos de usuário que utilizarão o caso de uso; <br> 
  • Prioridade: Prioridade de implementação deste caso de uso; <br>
  • Entradas: Variáveis que serão passadas ao sistema; <br>
  • Pré-condições: Condições que devem ser satisfeitas antes de o caso de uso ser executado; <br>
  • Fluxo de eventos: O passo a passo das ações realizadas para que o caso de uso seja concluído, podendo incluir fluxos de eventos secundários e/ou alternativos; <br>
  • Saídas: Saídas que devem ser fornecidas pelo sistema quando o caso de uso for executado; <br>
  • Pós-condições: Condições que devem ser satisfeitas depois de o caso de uso ser finalizado. <br>
<br><br>
<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
</tr>
<tr>
<td>[UC01]</td>
<td>Insere um novo usuário no sistema</td>
<td> Usuário </td>
<td>  </td>
<td> Depois de cadastrado no sistema, o usuário terá acesso a algumas funcionalidades do sistema. </td>
<td> 1.	O ator seleciona no menu “Novo Usuário” a opção “Cadastrar”; <br>
2.	O sistema exibe o formulário de cadastro de um novo usuário;<br>
3.	O ator informa os dados do usuário a ser cadastrado;<br>
4.	O ator clica no botão “OK”;<br>
5.	O sistema cadastra as informações na base e retorna para o formulário de cadastro apresentando os campos limpos.<br>
 </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
</tr>
<tr>
<td>[UC02]</td>
<td>Insere uma nova empresa no sistema</td>
<td> Empresa </td>
<td>  </td>
<td> Depois de cadastrado no sistema, a empresa terá acesso a algumas funcionalidades do sistema. </td>
<td> 1.	O ator seleciona no menu “Nova Empresa” a opção “Cadastrar”; <br>
2.	O sistema exibe o formulário de cadastro de uma nova empresa;<br>
3.	O ator informa os dados da empresa a ser cadastrada;<br>
4.	O ator clica no botão “OK”;<br>
5.	O sistema cadastra as informações na base e retorna para o formulário de cadastro apresentando os campos limpos.
<br>
 </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
</tr>
<tr>
<td>[UC03]</td>
<td>Insere um novo usuário no sistema</td>
<td> Empresa </td>
<td>Para ter acesso a essa funcionalidade, o ator deve estar previamente cadastrado no sistema.  </td>
<td> O ator poderá cadastrar novas viagens, se estas obedecerem ao padrão. </td>
<td> 1.	O ator seleciona no menu “Nova Viagem” a opção “Cadastrar”;<br>
2.	O sistema exibe o formulário de cadastro de uma nova viagem;<br>
3.	O ator informa os dados da viagem  a ser cadastrada;<br>
4.	O ator clica no botão “OK”;<br>
5.	O sistema cadastra as informações na base e retorna para o formulário de cadastro apresentando os campos limpos.
<br>
 </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
</tr>
<tr>
<td>[UC04]</td>
<td>Insere um novo avião no sistema</td>
<td> Empresa </td>
<td>Para ter acesso a essa funcionalidade do sistema, a empresa deve estar cadastrada no sistema. </td>
<td>Depois de cadastrado no sistema, estes aviões terão destinos para ir  </td>
<td> 1.	O ator seleciona no menu “Novo Avião” a opção “Cadastrar”;<br>
2.	O sistema exibe o formulário de cadastro de um novo avião;<br>
3.	O ator informa os dados do avião a ser cadastrado;<br>
4.	O ator clica no botão “OK”;<br>
5.	O sistema cadastra as informações na base e retorna para o formulário de cadastro apresentando os campos limpos.
<br>
 </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
<td><h5>Fluxo de Eventos Secundário 1: </h5></td>
<td><h5>Fluxo de Eventos Secundário 2: </h5></td>
</tr>
<tr>
<td>[UC05]</td>
<td>Autentica a empresa no sistema.</td>
<td> Empresa </td>
<td>Não se aplica. </td>
<td>O ator terá acesso às funcionalidades do sistema que lhe dizem respeito. </td>
<td> 1.	Estando na tela inicial do sistema, o ator deve preencher os campos “login” e “senha”;<br>
2.	O ator então clica no botão “OK”.<br> </td>
<td> 1.	O ator fornece um login não cadastrado no sistema;<br>
2.	A mensagem “Empresa inexistente” é exibida.<br> </td>
<td> 1.	O ator fornece um login e uma senha não correspondentes;<br>
2.	A mensagem “Senha incorreta” é exibida.<br> </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
<td><h5>Fluxo de Eventos Secundário 1: </h5></td>
<td><h5>Fluxo de Eventos Secundário 2: </h5></td>
</tr>
<tr>
<td>[UC06]</td>
<td>Autentica o usuário no sistema.</td>
<td> Usuários e Administradores </td>
<td>Não se aplica. </td>
<td>O ator terá acesso às funcionalidades do sistema que lhe dizem respeito. </td>
<td> 1.	Estando na tela inicial do sistema, o ator deve preencher os campos “login” e “senha”;<br>
2.	O ator então clica no botão “OK”.<br> </td>
<td> 1.	O ator fornece um login não cadastrado no sistema;<br>
2.	A mensagem “Usuário inexistente” é exibida.<br> </td>
<td> 1.	O ator fornece um login e uma senha não correspondentes;<br>
2.	A mensagem “Senha incorreta” é exibida.<br> </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
</tr>
<tr>
<td>[UC07]</td>
<td>Finaliza o acesso ao sistema.</td>
<td> Empresa </td>
<td>O ator deve estar logado no sistema no momento da execução dessa operação.  </td>
<td>O ator deixa de ter acesso às funcionalidades do sistema. O sistema retorna à tela inicial. </td>
<td> 1.	O ator clica no botão “Sair”;<br>
2.	O sistema finaliza todas as operações que estão em execução devido às requisições feitas por esse ator. <br>
 </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
</tr>
<tr>
<td>[UC08]</td>
<td>Finaliza o acesso ao sistema.</td>
<td> Usuários e Administradores </td>
<td>O ator deve estar logado no sistema no momento da execução dessa operação.  </td>
<td>O ator deixa de ter acesso às funcionalidades do sistema. O sistema retorna à tela inicial. </td>
<td> 1.	O ator clica no botão “Sair”;<br>
2.	O sistema finaliza todas as operações que estão em execução devido às requisições feitas por esse ator. <br>
 </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
<td><h5>Fluxo Secundário 1: </h5></td>
<td><h5>Fluxo Secundário 2: </h5></td>
</tr>
<tr>
<td>[UC09]</td>
<td>Remove uma viagem do sistema e todos os registros relativos a ele.</td>
<td> Empresa e Administrador </td>
<td>A viagem  que se deseja remover deve estar cadastrado no sistema. E o ator deve estar logado no sistema. </td>
<td>O registro da viagem e todos os outros registros relativos  a ele não se encontrarão mais no sistema.</td>
<td> 1.	Incluir o fluxo de eventos do caso de uso “[UC11] Listar Viagem”;<br>
2.	O ator seleciona o ícone de remoção de uma das entradas presentes na lista de Viagens;<br>
3.	O sistema exibe uma tela contendo um formulário com as informações da respectiva viagem e o botão “Excluir”;<br>
4.	O ator seleciona o botão “Excluir”;<br>
5.	O sistema exibe uma mensagem informando que a viagem e outros registros relacionados a ela serão removidos do sistema e pede a confirmação do ator;<br>
6.	O ator confirma a exclusão;<br>
7.	O sistema remove os devidos registros e retorna para a tela de listar viagens.<br> </td>
<td> 1.	No passo quatro do fluxo principal, o ator seleciona o botão “Cancelar”;<br>
2.	O sistema retorna para a tela de listar usuários.<br></td>
<td> 1.	No passo seis do fluxo principal, o ator não confirma a exclusão;<br>
2.	O sistema retorna para a tela de listar usuários.<br> </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
<td><h5>Fluxo Secundário 1: </h5></td>
</tr>
<tr>
<td>[UC10]</td>
<td>Lista as viagens que estão cadastradas no sistema.</td>
<td> Empresa e Usuários </td>
<td>O ator deve estar logado no sistema. </td>
<td>Nenhum registro do sistema deve ser alterado pela realização dessa funcionalidade. </td>
<td> 1.	O ator seleciona no menu “Viagem” a opção “Listar”;<br>
2.	O sistema exibe uma tela com a lista completa de viagens.<br> </td>
<td> 1.	No primeiro passo do fluxo principal, não há nenhuma viagem cadastrada;<br>
2.	O sistema permanece na mesma tela e exibe uma mensagem informando que não existe nenhuma viagem cadastrada.<br> </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
<td><h5>Fluxo Secundário 1: </h5></td>
</tr>
<tr>
<td>[UC11]</td>
<td>Faz uma busca de uma viagem pesquisada.</td>
<td> Usuário e  Empresa. </td>
<td> O ator deve estar logado no sistema. </td>
<td>Nenhum registro do sistema deve ser alterado pela realização dessa funcionalidade. </td>
<td> 1.	O ator seleciona no menu “Procurar Viagem” e digita o nome do destino e clica o botão “Procurar”;<br>
2.	O sistema exibe uma tela com todas as informações da viagem procurada.<br> </td>
<td> 1.	No primeiro passo do fluxo principal, não há nenhuma viagem cadastrada;<br>
2.	O sistema permanece na mesma tela e exibe uma mensagem informando que não existe nenhuma viagem cadastrada. <br> </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
<td><h5>Fluxo Secundário 1: </h5></td>
</tr>
<tr>
<td>[UC12]</td>
<td>Faz a busca por uma cidade.</td>
<td> Usuário e  Empresa. </td>
<td> O ator deve estar logado no sistema. </td>
<td>Nenhum registro do sistema deve ser alterado pela realização dessa funcionalidade. </td>
<td> 1.	O ator seleciona no menu “Buscar cidade” e digita o nome da cidade e clica o botão “Buscar”;<br>
2.	O sistema exibe uma tela com todas as informações da viagem que possua essa cidade como destino ou saída.<br> </td>
<td> 1.	No primeiro passo do fluxo principal, não há nenhuma cidade com esse nome cadastrada;<br>
2.	O sistema permanece na mesma tela e exibe uma mensagem informando que não existe nenhuma viagem que possua essa cidade.
 <br> </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
<td><h5>Fluxo Secundário 1: </h5></td>
</tr>
<tr>
<td>[UC13]</td>
<td>Permiti a ao ator fazer a compra de uma viagem</td>
<td> Usuário. </td>
<td> O ator deve estar logado no sistema. </td>
<td>Depois de selecionada o ator terá uma passagem comprada. </td>
<td> 1.	O ator selecionará o caso de uso “[UC11] Listar Viagens”;<br>
2.	O ator seleciona o ícone de comprar passagem de uma das entradas presentes na lista de viagens;<br>
3.	O sistema exibe uma pedindo confirmação e o botão “Confirma”;<br>
4.	O ator seleciona o botão “Confirma”;<br>
5.	O sistema persiste a compra da passagem. <br> </td>
<td> 1.	No passo quatro do fluxo principal, o ator seleciona o botão “Cancelar”;<br>
2.	O sistema retorna para a tela de listar viagens. <br> </td>
</table>
<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
<td><h5>Fluxo Secundário 1: </h5></td>
</tr>
<tr>
<td>[UC14]</td>
<td>Escolhe o assento e classe de uma viagem</td>
<td> Usuário. </td>
<td> O ator deve estar logado no sistema. </td>
<td>Depois de executada, o assento escolhido não poderá ser escolhido por outro ator. </td>
<td> 1.	O ator deverá estar  no caso de uso “[UC14] Selecionar Viagem”;<br>
2.	O sistema exibe uma tela com os assentos disponíveis para aquele destino.<br>
3.	O ator seleciona o assento e clica o botão “Confirma”.<br>
4.	O assento será retirado das opções validas do sistema. <br> </td>
<td> 1.	No terceiro passo do fluxo principal, o ator não confirma o assento;<br>
2.	O sistema permanece na mesma tela. <br> </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
<td><h5>Fluxo Secundário 1: </h5></td>
</tr>
<tr>
<td>[UC15]</td>
<td>Adiciona passagens para o ator</td>
<td> Usuário. </td>
<td> O ator deve estar logado no sistema. </td>
<td>Depois de executada, é adiciona  uma passagem para o ator. </td>
<td> 1.	O ator deverá estar  no caso de uso “[UC14] Selecionar Viagem”;<br>
2.	O sistema exibe uma tela com os destinos escolhidos.<br>
3.	O ator seleciona a passagem e clica o botão “Confirma”. <br> </td>
<td> 1.	No terceiro passo do fluxo principal, as passagens para aquele destino pode ter sido esgotadas;<br>
2.	O sistema permanece na mesma tela.
 <br> </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
<td><h5>Fluxo Secundário 1: </h5></td>
</tr>
<tr>
<td>[UC16]</td>
<td>Permiti a ao ator escolher a  forma de pagamento de sua viagem.</td>
<td> Usuário. </td>
<td> O usuário deve estar logado no sistema. </td>
<td>O ator deve ter comprado uma passagem.</td>
<td> 1.	O ator deverá estar  no caso de uso “[UC14] Selecionar Viagem”;<br>
2.	O sistema exibe uma tela com as formas de pagamento disponíveis.<br>
3.	O ator seleciona a forma de pagamento e clica o botão “Confirma”. <br> </td>
<td> 1.	No passo três do fluxo principal, o ator seleciona o botão “Cancelar”;<br>
2.	O sistema retorna para a tela de listar viagens. <br> </td>
</table>

<table>
<tr>
<td><h5>Identificador:</h5></td>
<td><h5>Descrição:</h5></td>
<td><h5>Ator:</h5></td>
<td><h5>Pré-condições:</h5></td>
<td><h5>Pós-condições:</h5></td>
<td><h5>Fluxo de Eventos Principal: </h5></td>
<td><h5>Fluxo Secundário 1: </h5></td>
</tr>
<tr>
<td>[UC17]</td>
<td>Permiti a ao ator imprimir um comprovante de pagamento</td>
<td> Usuário. </td>
<td> O usuário deve estar logado no sistema. </td>
<td>O ator deve ter comprado uma passagem.</td>
<td> 1.	O ator deverá estar  no caso de uso “[UC18] Forma de Pagamento”;<br>
2.	O ator seleciona a opção imprimir e clica o botão “Confirma”. <br> </td>
<td> 1.	No passo dois do fluxo principal, o ator seleciona o botão “Cancelar”;<br>
2.	O sistema retorna para a tela de listar viagens. <br> </td>
</table>

</html>