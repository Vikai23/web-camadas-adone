# ADO 1 - Hospedagem de Banco de Dados

**Projeto:** RateYourAlbums

**Aluno:** Vinícius Sousa

**Disciplina:** Aplicações Web em Camadas

---

## 1. Banco de dados local

Antes de hospedar o banco na Aiven, o projeto usava o MySQL do meu próprio computador.

O `.env` era assim:

```env
DATABASE_URL="mysql://root:*****@localhost:3306/rateyouralbums"
JWT_SECRET="*****"
```

O arquivo `.env` real não foi enviado para o GitHub porque tem dados sensíveis.

Print do `schema.prisma` com os models do projeto:

![Schema Prisma](./imgs/schema-prisma.png)

Print do `.env.example`:

![Env Example](./imgs/env-example.png)

Banco no Prisma Studio mostrando os models:

![Prisma Studio Models](./imgs/prisma-studio-models.png)

---

## 2. Opções de hospedagem pesquisadas

### Aiven

A Aiven permite criar banco MySQL na nuvem. Escolhi essa opção porque já conhecia ela do meu trabalho de PI fora que meu projeto já usava MySQL com Prisma, então eu não precisei mudar o banco para PostgreSQL.

### Railway

O Railway também permite hospedar banco de dados e aplicações. Eu considerei essa opção, mas preferi a Aiven pois eu já conhecia e achei que seria mais prático para criar um banco MySQL à parte.

### Supabase

O Supabase tem plano gratuito e usa PostgreSQL. Descartei essa opção logo de cara porque meu projeto estava feito com MySQL, eu também já conhecia a Aiven, achei melhor continuar com MySQL porque assim eu não precisava mudar a configuração do banco no projeto.

---

## 3. Hospedagem escolhida: Aiven

A hospedagem escolhida foi a Aiven.

Aproveitei que já tinha uma conta na plataforma e criei um novo serviço MySQL gratuito para o projeto RateYourAlbums.

Serviço criado na Aiven:

![Serviço Aiven](./imgs/aiven-servico.png)

Na tela de conexão da Aiven encontrei o host, porta, usuário, senha, nome do banco e a service URI.

Tela de conexão, com a senha oculta:

![Connection Aiven](./imgs/aiven-connection.png)

Depois eu copiei o link de conexão que a Aiven gerou e coloquei no `.env`, no lugar da URL que usava o banco local.

A estrutura ficou assim:

```env
DATABASE_URL="mysql://usuario:senha@host:porta/defaultdb?ssl-mode=REQUIRED"
JWT_SECRET="*****"
```

Depois rodei o comando:

```bash
npx prisma migrate deploy
```

Esse comando aplicou as migrations no banco remoto.

Terminal com as migrations funcionando:

![Migrate Deploy](./imgs/migrate-deploy.png)

Após usar o comando, as tabelas apareceram no banco remoto.

Tabela `Album`:

![Tabela Album](./imgs/tabela-album.png)

Tabela `Review`:

![Tabela Review](./imgs/tabela-review.png)

Tabela `Track`:

![Tabela Track](./imgs/tabela-track.png)

Tabela `User`:

![Tabela User](./imgs/tabela-user.png)

Depois de fazer isso, fiz uma requisição pela API para testar se ela estava usando o banco remoto mesmo.

Requisição funcionando:

![Requisição API](./imgs/requisicao-api.png)

---

## 4. O que muda do local para o remoto

No banco local, a API se conectava com o MySQL diretamente do meu próprio computador usando `localhost`.

No banco remoto, a API se conecta com o servidor da Aiven mesmo usando uma connection string.

A connection string é tipo o link que a API usa para encontrar o banco. É aqui que ficam as informaçoes para conectar, tipo usuário, senha, endereço do servidor, porta e nome do banco.

Exemplo:

```txt
mysql://usuario:senha@host:porta/nome_do_banco
```

O `.env` não vai para o GitHub pois ele tem dados sensíveis como a senha do banco por exemplo. Por isso eu deixei só o `.env.example` no repositório.

Os dados que estavam no banco local não foram automaticamente para o banco remoto. As migrations criaram as tabelas, mas os registros precisaram ser cadastrados novamente pela API.

Durante o processo, tive erro nas migrations. Algumas tabelas estavam escritas em minúsculo nas migrations, como `album`, mas no banco remoto elas estavam como `Album`. No MySQL remoto isso deu erro porque ele diferenciou maiúsculas e minúsculas.

Para resolver, precisei corrigir os nomes das tabelas nas migrations para ficarem iguais aos nomes criados pelo Prisma, daí só rodei novamente:

```bash
npx prisma migrate deploy
```

Depois disso, o banco remoto funcionou corretamente.
