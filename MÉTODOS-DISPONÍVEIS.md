CONTA

GET

Get Detail

Obtenha os detalhes da sua conta.

GET

Get Created List

Obtenha todas as listas criadas por uma conta. Irá incluir listas privadas se você é o proprietário.

GET

Get Favorite Movies

Obtenha a lista de seus filmes favoritos.

GET

Get Favorite TV Shows

Obtenha a lista de seus programas de TV favoritos.

POST

Mark as Favorite

Esse método permite que você marque um filme ou programa de TV como um item favorito.

GET

Get Rated Movies

Obtenha uma lista de todos os filmes que você classificou.

GET

Get Rated TV Shows

Obtenha uma lista de todos os programas de TV que você classificou.

GET

Get Rated TV Episodes

Obtenha uma lista de todos os episódios de TV que você classificou.

GET

Get Movies Watchlist

Obtenha uma lista de todos os filmes que você adicionou à sua lista de observação.

GET

Get TV Show Watchlist

Obtenha uma lista de todos os programas de TV que você adicionou à sua lista de observação.

POST

Add to Watchlist

Adicione um filme ou programa de TV à sua lista de observação.

AUTENTICAÇÃO

GET

Create Guest Session

Esse método permitirá que você crie uma nova sessão de convidado. As sessões de convidado são um tipo de sessão que permitirá que um usuário classifique filmes e programas de TV, mas não exija que eles tenham uma conta de usuário do TMDB.

GET

Create Request Token

Crie um token de solicitação temporário que possa ser usado para validar um logon de usuário do TMDB.

POST

Create Session

Você pode usar esse método para criar uma ID de sessão totalmente válida depois que um usuário tiver validado o token de solicitação.

POST

Create Session With Login

Esse método permite que um aplicativo valide um token de solicitação inserindo um nome de usuário e senha.

POST

Create Session (from v4 access token)

Use esse método para criar uma ID de sessão v3 se você já tiver um token de acesso v4 válido. O token v4 precisa ser autenticado pelo usuário. Seu "token de leitura" padrão não será validado para criar um ID de sessão.

DELET

Delete Session

Se você quiser excluir (ou "logout") de uma sessão, chame esse método com uma ID de sessão válida.

CERTIFICAÇÃO

GET

Get Movie Certifications

Obtenha uma lista atualizada das certificações de filmes oficialmente suportadas no TMDB.

GET

Get TV Certifications

Obtenha uma lista atualizada das certificações de programas de TV oficialmente suportadas no TMDB.

MODIFICAÇÃO

GET

Get Movie Change List

Obtenha uma lista de todos os IDs de filmes que foram alterados nas últimas 24 horas.

GET

Get TV Change List

Obtenha uma lista de todos os IDs de programas de TV que foram alterados nas últimas 24 horas.

GET

Get Perso Change List

Obtenha uma lista de todos os IDs de pessoas que foram alterados nas últimas 24 horas.

COLEÇÃO

GET

Get Details

Obtenha detalhes da coleção por ID.

GET

Get Images

Obtenha as imagens de uma coleção por ID.

GET

Get Translations

Obtenha as traduções de lista para uma coleção por ID.

COMPANHIAS

GET

Get Details

Obtenha os detalhes de uma empresa por ID.

GET

Get Alternative Names

Obtenha os nomes alternativos de uma empresa.

GET

Get Images

Obtenha logotipos de uma empresa por ID.

CONFIGURAÇÕES

GET

Get API Configuration

Obtenha as informações de configuração de todo o sistema.

GET

Get Countries

Obtenha a lista de países (tags ISO 3166-1) usados em todo o TMDB.

GET

Get Jobs

Obtenha uma lista dos trabalhos e departamentos que usamos no TMDB.

GET

Get Languages

Obtenha a lista de idiomas (tags ISO 639-1) usados em todo o TMDB.

GET

Get Primary Translations

Obtenha uma lista das traduções oficialmente suportadas no TMDB.

GET

Get Timezones

Obtenha a lista de fusos horários usados em todo o TMDB.

CRÉDITOS

GET

Get Details

Obtenha detalhes de crédito de um filme ou TV por ID.

DESCOBRIR

GET

Movie Discover

Descubra filmes por diferentes tipos de dados, como classificação média, número de votos, gêneros e certificações.

GET

TV Discover

Descubra programas de TV por diferentes tipos de dados, como classificação média, número de votos, gêneros, a rede em que foram ao ar e datas de exibição.

ENCONTRAR

GET

Find by ID

Pesquisa de objetos por um ID externo.

GÊNERO

GET

Get Movie List

Obtenha a lista de gêneros oficiais para filmes.

GET

Get TV List

Obtenha a lista de gêneros oficiais para programas de TV.

SESSÕES DE CONVIDADOS

GET

Get Rated Movie

Obtenha os filmes classificados para uma sessão de convidados.

GET

Get Rated TV Show

Obtenha os programas de TV classificados para uma sessão de convidados.

GET

Get Rated TV Episodes

Obtenha os episódios de TV classificados para uma sessão de convidados.

KEYWORDS

GET

Get Details

Não possui especificação

GET

Get Movies

Obtenha os filmes que pertencem a uma palavra-chave.

É altamente recomendável usar o filme descobrir em vez deste método, pois é muito mais flexível.

LISTAS

GET

Get Details

Obtenha os detalhes de uma lista.

GET

Check Item Status

Você pode usar esse método para verificar se um filme já foi adicionado à lista.

POST

Create List

Crie uma lista.

POST

Add Movies

Adicionar um filme a uma lista.

POST

Remove Movies

Remover um filme de uma lista.

POST

Clear List

Limpe todos os itens de uma lista.

DELETE

Delete List

Excluir uma lista.

FILMES

GET

Get Details

Obtenha as informações principais sobre um filme.

GET

Get Account States

Pegue os seguintes estados de conta para uma sessão:

Classificação do filme

Se pertencer à sua lista de observação

Se pertencer à sua lista de favoritos.

GET

Get Alternative Titles

Obtenha todos os títulos alternativos para um filme.

GET

Get Changes

Obtenha as alterações de um filme. Por padrão, apenas as últimas 24 horas são retornadas.

GET

Get Credits

Pegue o elenco e a equipe para um filme.

GET

Get External IDs

Obtenha as IDs externas de um filme. Atualmente, oferecemos suporte às seguintes fontes externas.

GET

Get Images

Obtenha as imagens que pertencem a um filme.

GET

Get Keywords

Obtenha as palavras-chave que foram adicionadas a um filme.

GET

Get Lists

Obtenha uma lista de listas às quais este filme pertence.

GET

Get Recommendations

Obtenha uma lista de filmes recomendados para um filme.

GET

Get Release Dates

Obtenha a data de lançamento juntamente com a certificação de um filme.

As datas de lançamento suportam diferentes tipos: estreia, teatral (limitado), teatral, digital, físico, TV.

GET

Get Reviews

Obtenha as resenhas de usuários de um filme.

GET

Get Similar Movies

Obtenha uma lista de filmes semelhantes. Isso não é o mesmo que o sistema de "Recomendação" que você vê no site.

Esses itens são montados observando palavras-chave e gêneros.

GET

Get Translations

Obtenha uma lista de traduções que foram criadas para um filme.

GET

Get Videos

Obtenha os vídeos que foram adicionados a um filme.

GET

Get Watch Providers

Você pode consultar esse método para obter uma lista das disponibilidades por país por provedor.

POST

Rate Movies

Classifique um filme.

É necessária uma sessão válida ou um ID de sessão de convidado.

DELETE

Delete Rating

Remova a classificação de um filme.

É necessária uma sessão válida ou um ID de sessão de convidado.

GET

Get Latest

Obtenha o filme mais recém-criado. Esta é uma resposta ao vivo e mudará continuamente.

GET

Get Now Playing

Obtenha uma lista de filmes nos cinemas. Esta é uma consulta de tipo de versão que procura todos os filmes que têm um tipo de lançamento de 2 ou 3 dentro do intervalo de datas especificado.

GET

Get Popular

Obtenha uma lista dos filmes populares atuais no TMDB. Esta lista é atualizada diariamente.

GET

Get Top Rated

Obtenha os filmes mais bem classificados no TMDB.

GET

Get Upcoming

Obtenha uma lista dos próximos filmes nos cinemas. Esta é uma consulta de tipo de versão que procura todos os filmes que têm um tipo de lançamento de 2 ou 3 dentro do intervalo de datas especificado.

REDES

GET

Get Details

Obtenha os detalhes de uma rede.

GET

Get Alternative Names

Obtenha os nomes alternativos de uma rede.

GET

Get Image

Obtenha os logotipos da rede de TV por id.

Existem dois formatos de imagem que são suportados para redes, PNG's e SVG's.

TENDÊNCIAS

GET

Get Trending

Obtenha os itens de tendência diários ou semanais. A lista de tendências diárias rastreia itens durante o período de um dia, enquanto os itens têm uma meia-vida de 24 horas. A lista semanal rastreia itens durante um período de 7 dias, com uma meia-vida de 7 dias.

PESSOAS

GET

Get Details

Obtenha os detalhes da pessoa principal por ID.

GET

Get Changes

Obtenha as alterações para uma pessoa. Por padrão, apenas as últimas 24 horas são retornadas.

GET

Get Movie Credits

Obtenha os créditos do filme para uma pessoa.

GET

Get TV Credits

Obtenha os créditos do programa de TV para uma pessoa.

Você pode consultar alguns detalhes extras sobre o crédito com o método de crédito.

GET

Get Combined Credits

Reúna os créditos do filme e da TV em uma única resposta.

GET

Get External IDs

Obtenha os IDs externos de uma pessoa.

GET

Get Images

Obtenha as imagens para uma pessoa.

GET

Get Tagged Images

Obtenha as imagens em que essa pessoa foi marcada.

GET

Get Translations

Obtenha uma lista de traduções que foram criadas para uma pessoa.

GET

Get Latest

Obtenha a pessoa mais recém-criada. Esta é uma resposta ao vivo e mudará continuamente.

GET

Get Popular

Obtenha a lista de pessoas populares no TMDB. Esta lista é atualizada diariamente.

OPINIÕES

GET

Get Details

Recupere os detalhes de uma resenha de filme ou programa de TV.

PROCURAR

GET

Search Companies

Pesquise empresas.

GET

Search Collections

Pesquise coleções.

GET

Search Keywords

Pesquise palavras-chave.

GET

Search Movies

Procure filmes.

GET

Multi Search

Pesquise vários modelos em uma única solicitação. Atualmente, a pesquisa múltipla suporta a pesquisa de filmes, programas de TV e pessoas em uma única solicitação.

GET

Search Peoples

Procure pessoas.

GET

Search TV Shows

Procure um programa de TV.

TV

GET

Get Details

Obtenha os detalhes do programa de TV principal por ID.

GET

Get Account States

Pegue os seguintes estados de conta para uma sessão: classificação de programas de TV, se pertencer à sua lista de observação, se pertencer à sua lista de favoritos

GET

Get Aggregative Credits

Obtenha os créditos agregados (elenco e equipe) que foram adicionados a um programa de TV.

Esta chamada difere da chamada principal na medida em que não retorna a temporada mais recente, mas sim, é uma visão de todo o elenco e equipe para todos os episódios pertencentes a um programa de TV.

GET

Get Alternative Titles

Retorna todos os títulos alternativos de um programa de TV.

GET

Get Changes

Obtenha as alterações para um programa de TV. Por padrão, apenas as últimas 24 horas são retornadas.

GET

Get Content Ratings

Obtenha a lista de classificações de conteúdo (certificações) que foram adicionadas a um programa de TV.

GET

Get Credits

Obtenha os créditos (elenco e equipe) que foram adicionados a um programa de TV.

GET

Get Episode Groups

Obtenha todos os grupos de episódios que foram criados para um programa de TV. Com um ID de grupo, você pode chamar o método get TV episode group details.

GET

Get External IDs

Obtenha os IDs externos de um programa de TV.

GET

Get Images

Obtenha as imagens que pertencem a um programa de TV.

GET

Get Keywords

Obtenha as palavras-chave que foram adicionadas a um programa de TV.

GET

Get Recommendations

Obtenha a lista de recomendações de programas de TV para este item.

GET

Get Reviews

Obtenha os comentários de um programa de TV.

GET

Get Screened Theatrically

Obtenha uma lista de temporadas ou episódios que foram exibidos em um festival de cinema ou teatro.

GET

Get Similar TV Shows

Obtenha uma lista de programas de TV semelhantes. Esses itens são montados observando palavras-chave e gêneros.

GET

Get Translations

Obtenha uma lista das traduções que existem para um programa de TV.

GET

Get Videos

Obtenha os vídeos que foram adicionados a um programa de TV.

GET

Get Watch Providers

você pode consultar esse método para obter uma lista das disponibilidades por país por provedor.

POST

Rate TV Shows

Classifique um programa de TV.

É necessária uma sessão válida ou um ID de sessão de convidado.

DELETE

Delete Rating

Remova a classificação de um programa de TV.

É necessária uma sessão válida ou um ID de sessão de convidado.

GET

Get Latest

Obtenha o programa de TV mais recém-criado. Esta é uma resposta ao vivo e mudará continuamente.

GET

Get TV Airing Today

Obtenha uma lista de programas de TV que estão indo ao ar hoje. Esta consulta é puramente baseada em dia, pois atualmente não suportamos horários de exibição.

Você pode especificar um fuso horário para compensar o cálculo do dia. Sem um fuso horário especificado, essa consulta tem como padrão EST (Hora do Leste UTC-05:00).

GET

Get TV On The Air

Obtenha uma lista de programas que estão atualmente no ar.

Esta consulta procura qualquer programa de TV que tenha um episódio com uma data de exibição nos próximos 7 dias.

GET

Get Popular

Obtenha uma lista dos programas de TV populares atuais no TMDB. Esta lista é atualizada diariamente.

GET

Get Top Rated

Obtenha uma lista dos programas de TV mais bem avaliados no TMDB.

TEMPORADAS DE TV

GET

Get Details

Obtenha os detalhes da temporada de TV por ID.

GET

Get Account States

Retorna todas as classificações de usuários para os episódios da temporada.

GET

Get Aggregative Credits

Obtenha os créditos agregados para a temporada de TV.

Esta chamada difere da chamada principal na medida em que não apenas retorna os créditos da temporada, mas é uma visão de todo o elenco e equipe de todos os episódios pertencentes a uma temporada.

GET

Get Changes

Obtenha as alterações para uma temporada de TV. Por padrão, apenas as últimas 24 horas são retornadas.

GET

Get Credits

Obtenha os créditos para a temporada de TV.

GET

Get External IDs

Obtenha os IDs externos para uma temporada de TV.

GET

Get Images

Obtenha as imagens que pertencem a uma temporada de TV.

GET

Get Translations

Obtenha os créditos para a temporada de TV.

GET

Get Videos

Obtenha os vídeos que foram adicionados a uma temporada de TV.

EPISÓDIOS DE TV

GET

Get Details

Obtenha os detalhes do episódio de TV por ID.

GET

Get Account States

Obtenha sua classificação para um episódio.

GET

Get Changes

Obtenha as alterações para um episódio de TV. Por padrão, apenas as últimas 24 horas são retornadas.

GET

Get Credits

Obtenha os créditos (elenco, equipe e estrelas convidadas) para um episódio de TV.

GET

Get External IDs

Obtenha os IDs externos de um episódio de TV.

GET

Get Images

Obtenha as imagens que pertencem a um episódio de TV.

Consultar imagens com um parâmetro filtrará os resultados.

GET

Get Translations

Obtenha os dados de tradução de um episódio.

POST

Rate TV Episodes

Classifique um episódio de TV.

É necessária uma sessão válida ou um ID de sessão de convidado.

DELETE

Delete Rating

Remova a classificação de um episódio de TV.

É necessária uma sessão válida ou um ID de sessão de convidado.

GET

Get Videos

Obtenha os vídeos que foram adicionados a um episódio de TV.

GRUPOS DE EPISÓDIOS DE TV

GET

Get details

Obtenha os detalhes de um grupo de episódios de TV. Os grupos oferecem suporte a 7 tipos diferentes que são enumerados da seguinte forma: data de exibição original, absoluto, DVD, digital, arco da história, produção, TV

PROVEDORES DE RELÓGIOS

GET

Get Available Regions

Retorna uma lista de todos os países para os quais temos dados do provedor de relógios (OTT/streaming).

GET

Get Movie Providers

Retorna uma lista dos dados do provedor de exibição (OTT/streaming) que temos disponíveis para filmes. Você pode especificar um parâmetro se quiser filtrar ainda mais a lista por país.

GET

Get TV Providers

Retorna uma lista dos dados do provedor de relógios (OTT/streaming) que temos disponíveis para séries de TV. Você pode especificar um parâmetro se quiser filtrar ainda mais a lista por país.