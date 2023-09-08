Para a API de filmes da Move Home funcionar tem um passo a passo para seguir:

Primeiro é preciso tirar a pasta de migração do banco que possui já existe no projeto, pois não irá funcionar com o existente.
> ![Migração existente](https://github.com/SthephanySouza/App_Filmes/assets/101808324/cfb8e169-915b-4c06-8309-84b8080eeca1)

***

Em seguida é necessário criar uma nova migração da seguinte maneira:

No PackageManeger Console, adicionar a migração utilizando o seguinte comando:
### Add-Migration Banco -Context DBFilmesContext.
> ![Adicionar migração](https://github.com/SthephanySouza/App_Filmes/assets/101808324/f73b415a-9519-4c24-a7d5-9777f97f4241)

Onde `Banco` é o nome que quer dar para a migração e `DBFilmesContext` é o nome do Contexto.

Ainda no PackageManeger Console, criar as tabelas usando o seguinte comando:
### Update-Database -Context DBFilmesContext.
> ![Criar tabelas](https://github.com/SthephanySouza/App_Filmes/assets/101808324/c20394b5-f3f5-4e62-8517-4ec733d60733)

Onde `DBFilmesContext` é o nome do Contexto.

***

A migração é criada a partir do projeto pronto, ou seja, as tabelas são criadas de acordo com as classes.

E, antes de colocar para funcionar, modificar o nome de onde será criado o banco.
> ![Integrar banco](https://github.com/SthephanySouza/App_Filmes/assets/101808324/7d250f64-6f9e-4568-9aca-7aed51367b38)

Onde `Server` é onde será criado o banco e `Database` é o nome do banco que será criado.

***

E está pronto para ser utilizado. Porém, irá vir vazio. Contudo, poderá ser adicionado alguns dados pré-prontos no banco criado ou adicionar os dados normalmente na API.
> ![Adicionar infos](https://github.com/SthephanySouza/App_Filmes/assets/101808324/b92f2bf7-412e-45ce-8ab5-1745d71ef62a)

**Obs:** A capa foi retirada, pois não saberia como armazenar no banco nem na API.