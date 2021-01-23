# **Instruções de utilização da aplicação**

É primeiro necessário abrir a consola através do comando cmd na pasta onde estiver guardado o ficheiro covida-server.js.

Seguidamente, utiliza-se o comando seguinte no terminal aberto no passo prévio: node covida-server.js

Depois, abre-se o browser com o seguinte link: http://localhost:8888/

De seguida, o utilizador deverá registar-se na opção "Register" presente no campo superior direito da página, onde irá introduzir um username e password à sua escolha. Caso o servidor não efetuar o login automático, o utilizador deverá selecionar a opção de "Login" e introduzir as suas credenciais. 

Agora, o utilizador encontra-se habilitado a efetuar as funcionalidades disponibilizadas ao mesmo. Começando da esquerda para a direita, encontra as opções "Popular Games", "Search Games", "Create Group" e "List Groups". 

Para a opção de "Popular Games", basta carregar nesta e será brindado com os 10 jogos mais populares. Tem também a opção de adicionar qualquer um dos jogos que apareçam a um dos seus grupos que já se encontrem criados, através do botão "Add to Group" presente abaixo do rating do jogo. 
Nota importante: É possível utilizar esta funcionalidade sem ter o login efetuado.

Para a opção "Search Games", após carregar nela, será presenteado com uma caixa de texto onde deverá introduzir o nome do jogo que deseja procurar. Depois de efetuar esta procura, são listados todos os jogos que possuem a string especificada no nome, bem como a sua rating. Tem também a mesma opção que existe no "Popular games", em que aparece um botão de "Add to Group", que após selecionado adiciona esse jogo a um grupo pré-criado. 
Nota importante: É possível utilizar esta funcionalidade sem ter o login efetuado.

Para a opção "Create Group", após selecionada, o utilizador observa na página duas caixas de texto, sendo que uma diz respeito ao nome do grupo e a outra à descrição deste. Após preencher ambos os campos com o nome e descrição desejados, deverá carregar no botão que diz "Create" para criar o grupo. 

Para a opção "List Groups", após selecionada, o utilizador observará que todos os grupos que possui associados a si serão listados. Para cada grupo, possui quatro opções: Se já tiver um jogo adicionado ao grupo selecionado, poderá remove-lo através do botão "Remove Game". Se possuir mais que um jogo no grupo selecionado, poderá ordena-los por ordem de rating através do botão "Sort Games by Rating". neste caso, deverá indicar a rating mínima e máxima. Possui também a opção de editar o grupo através do botão "Edit Group". Esta opção permite alterar o nome ou descrição do grupo. Para o fazer, deverá selecionar qual dos dois pretende alterar e escrever o nome ou descrição nova. Como última opção, pode também decidir remover um grupo. Neste caso basta apenas selecionar o botão "Remove Group" no grupo que pretende remover.

Para adicionar um jogo ao um grupo, basta pesquisar por este utilizando a função "Search games" e utilizar o botão "Add to group". Alternativamente, pode selecionar a opção de "Popular Games" e adicionar qualquer um dos jogos que apareçam. Depois de selecionada a opção "Add to group", será direcionado para uma página em que serão listados os grupos que existem associados ao utilizador e deverá escolher a qual deseja adicionar o jogo, carrengando no botão "Add" do grupo desejado.

### **Aviso importante:**
Não deverá desligar o servidor antes de efetuar o logout. Se o fizer, ocorrerá um erro e para voltar a utilizar a app deverá desligar o porto 8888.       


# **Descrição da estrutura da aplicação**

O servidor encontra-se separado em seis componentes: WebUI, WebAPI, services, authorization, storage e uma componente de acesso à database da IGDB.
A componente de acesso à database da IGDB fornece os jogos pedidos pelo servidor à database da IGDB através de pedidos HTTP, ou seja, atua como mediadora entre o servidor e a database da IGDB.

A componente de storage usa o módulo elastic-search serve como ferramenta do servidor para realizar as várias funções pedidas pelo servidor, como por exemplo, criação de grupos de jogos, adição de um jogo a um grupo e listagem dos grupos. É através desta componente que maior parte das utilidades disponíveis ao utilizador são efetuadas.

A componente de WebUI recebe os pedidos HTTP através de url encoded e envia-os para a componente service que, após receber a resposta desta, mostra ao utilizador a página pretendida.

A componente de WebAPI recebe os pedidos HTTP através de objetos JSON e envia-os para a componente service que, após receber a resposta desta, devolve o objeto JSON pretendido.

A componente de services liga as componentes WebUI e WebAPI às componentes de acesso à database da IGDB e storage.

A componente de authorization serve para efetuar o registo dos utilizadores e fazer a verificação das suas credenciais.

# **Documentação da API do servidor**

A API armazena todos os pedidos possíveis que possam vir a ser efetuados ao servidor. Começando com o pedido HTTP post de registo: Este tem como parâmetros de entrada o username e a password do utilizador. Se o pedido for efetuado com sucesso, é registado o utilizador. Em caso contrário, retorna um erro.

O pedido HTTP post de login tem como parâmetros de entrada o username e a password do utilizador. Se o pedido for efetuado com sucesso, o utilizador vê a sua sessão iniciada com sucesso. Em caso contrário retorna um erro.

O pedido HTTP post de logout é virtualmente igual ao de login, exceto que não possui parâmetros de entrada.

O pedido HTTP get para a pesquisa dos jogos mais populares, Popular Games, não possui parametros de entrada. Se o pedido for efetuado com sucesso, retorna os 10 jogos mais populares. Em caso contrário, retorna um de dois erros possíveis: o primeiro regista-se se ocorrer um erro de acesso à database de IGDB; o segundo acontece se ocorrer um erro dentro do próprio servidor.

O pedido HTTP post de pesquisa de jogos, Search Games, possui como parâmetro de entrada o nome do jogo que se pretende pesquisar. Se o pedido for efetuado com sucesso, retorna todos os jogos que possuem a string especificada no seu nome. Em caso contrário, retorna um de dois erros possíveis: o primeiro regista-se se ocorrer um erro de acesso à database de IGDB; o segundo acontece se o pedido for efetuado sem parâmetro de entrada.

O pedido HTTP post de criação de grupo, Create Group, possui como parâmetros de entrada as credenciais do utilizador, tanto o username como a password, o nome do grupo e a descrição que se pretende associar a este grupo. Se o pedido for efetuado com sucesso, retorna o grupo criado. Em caso contrário, retorna um de três erros possíveis: o primeiro ocorre se o pedido for efetuado sem o utilizador estar autenticado; O segundo ocorre se faltar o nome do grupo; O terceiro ocorre se se verificar um erro dentro do próprio servidor.

O pedido HTTP get de listagem de grupos, List Groups, possui como parâmetros de entrada as credenciais do utilizador. Se o pedido for efetuado com sucesso, retorna os grupos associados ao utilizador com sessão iniciada. Em caso contrário, retorna um de dois erros possíveis: O primeiro ocorre se o utilizador não se encontrar autenticado; O segundo ocorre se ocorrer uma falha no servidor. Emite também um aviso em caso de não existir nenhum grupo associado ao utilizador com o nome especificado.

O pedido HTTP post de edição de grupo, Edit Group, possui como parâmetros de entrada as credenciais do utilizador, o id do grupo, o parametro a ser modificado (nome ou descrição do grupo) e a string de edição (o novo nome ou descrição do grupo). Se o pedido for efetuado com sucesso, retorna o grupo editado. Em caso contrário, retorna um de seis erros possíveis: O primeiro acontece se o utilizador não se encontrar autenticado; O segundo acontece se o utilizador não se encontrar autorizado a editar o grupo que selecionou; O terceiro acontece se o id do grupo indicado não existir; O quarto acontece se faltar um dos parâmetros de entrada; O quinto acontece se o parâmetro a ser modificado não for o nome nem a descrição; O último ocorre se existir um erro dentro do próprio servidor.

O pedido HTTP post para listagem de um grupo especifico, Show Group, tem como parâmetros as credenciais do utilizador e o id do grupo. Se o pedido for efetuado com sucesso, retorna o grupo desejado. Em caso contrário, retorna um de cinco erros possíveis: O primeiro acontece se o utilizador não se encontrar autenticado; O segundo acontece se o utilizador não se encontrar autorizado a ver o grupo especificado; O terceiro acontece se o id especificado do grupo não existir; O quarto acontece se faltar um dos parâmetros de entrada; O último acontece se ocorrer um erro no próprio servidor.

O pedido HTTP post para adicionar um jogo a um grupo, Add Game, tem como parâmetros de entrada as credenciais do utilizador, o id do grupo e o id do jogo. Se o pedido for efetuado com sucesso retorna o grupo com o jogo adicionado. Em caso contrário retorna um de sete erros possíveis: O primeiro acontece se o utilizador não se encontrar autenticado; O segundo acontece se o utilizador não se encontrar autorizado a editar o grupo especificado; O terceiro acontece se o id especificado do grupo não existir; O quarto acontece se faltar um dos parâmetros de entrada; O quinto acontece se o jogo a ser adicionado já existir no grupo; O sexto se existir um erro na database do IGDB; O último acontece se ocorrer um erro no próprio servidor.

O pedido HTTP post para remover um jogo a um grupo, Remove Game, tem como parâmetros de entrada as credenciais do utilizador, o id do grupo e o id do jogo. Se o pedido for efetuado com sucesso retorna o grupo com o jogo removido. Em caso contrário retorna um de seis erros possíveis: O primeiro acontece se o utilizador não se encontrar autenticado; O segundo acontece se o utilizador não se encontrar autorizado a editar o grupo especificado; O terceiro acontece se o id especificado do grupo não existir; O quarto acontece se faltar um dos parâmetros de entrada; O quinto acontece se o jogo a ser removido não existir no grupo; O último acontece se ocorrer um erro no próprio servidor.

O pedido HTTP post para mostrar uma lista de jogos de um grupo especifico ordenados pela sua classificação, dentro de um intervalo especificado, Games By Rating, tem como parâmetros de entrada as credenciais do utilizador, o id do grupo e o mínimo e máximo do intervalo. Se o pedido for efetuado com sucesso retorna a lista de jogos ordenada. Em caso contrário retorna um de seis erros possíveis: O primeiro acontece se o utilizador não se encontrar autenticado; O segundo acontece se o utilizador não se encontrar autorizado a ver a lista de jogos especificada; O terceiro acontece se o id especificado do grupo não existir; O quarto acontece se faltar um dos parâmetros de entrada; O quinto acontece se o máximo e mínimo do intervalo forem menores que zero, maiores que cem ou se o mínimo for maior que o máximo; O último acontece se ocorrer um erro no próprio servidor.

O pedido HTTP post para remover um grupo, Remove Group, tem como parâmetros de entrada as credenciais do utilizador, o id do grupo. Se o pedido for efetuado com sucesso remove o grupo. Em caso contrário retorna um de cinco erros possíveis: O primeiro acontece se o utilizador não se encontrar autenticado; O segundo acontece se o utilizador não se encontrar autorizado a remover o grupo; O terceiro acontece se o id especificado do grupo não existir; O quarto acontece se faltar um dos parâmetros de entrada; O último acontece se ocorrer um erro no próprio servidor.  

![](https://www.google.com/url?sa=i&url=https%3A%2F%2Frevistamonet.globo.com%2FFilmes%2Fnoticia%2F2019%2F07%2Fjason-statham-exagera-no-figurino-e-nao-aguenta-calor-em-tapete-vermelho-de-hobbs-shaw.html&psig=AOvVaw2aIVDJ8Tu4WRBXw7vCgB18&ust=1611514779651000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCPjBoMjesu4CFQAAAAAdAAAAABAE)



















































































































