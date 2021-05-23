Aqui estão os passos necessários para rodar o projeto pela primeira vez.

> :warning: **Atenção:** É necessário que você tenha alguns conhecimentos básicos de terminal para continuar, mas não tenha medo, dê uma olhada em [Como Usar o Terminal](Terminal) caso ache necessário.

Antes de continuar, vamos checar alguns requisitos **importantíssimos**:

- **Git**
  - Parece bobo, mas checa aí se está com o git instalado mesmo.
- **Node.js**
  - Certifique-se de estar com o **Node.js 12.18.2** instalado na sua máquina.
- **Yarn**
  - Certifique-se de estar com o **Yarn** instalado **globalmente** na sua máquina.
- **MySQL**
  - Certifique-se de ter o **MySQL** em sua máquina ou em algum servidor para desenvolvimento.
- **MongoDB**
  - Certifique-se de ter o **MongoDB** em sua máquina ou em algum servidor para desenvolvimento.

Caso você não atenda à alguns (ou nenhum) dos requisitos acima, dê uma olhada na <a href="Home">Home</a>, lá você encontrará os links que precisa.

## Começando

Primeiro de tudo você deve ter o projeto clonado na sua máquina, para fazer isso basta usar o seguinte comando no diretório em que desejar:
```
git clone https://github.com/FaculdadeSenaiJoinville/pes-back.git
```

### - Configurando o ".env"

Você deverá criar um arquivo **".env"** na raiz do projeto, seguindo o modelo do arquivo **".env.example"** presente já na raiz do projeto. Caso tenha dúvida do que colocar nos valores, aqui vai uma breve explicação:

```
JWT_KEY=  <string com dígitos "aleatórios", em ambiente de desenvolvimento pode ser qualquer coisa>

MONGO_USER=  <usuário do mongo>
MONGO_PASSWORD=  <senha do mongo>
MONGO_CLUSTER=  <nome do cluster>
MONGO_URL_CONFIG=  <caracteres (sem contar ".") que ficam entre o nome do cluster e o ".mongodb.net" na url>
MONGO_DATABASE=  <nome da base de dados>

MYSQL_HOST=  <onde o banco está hospedado, em ambiente de desenvolvimento o valor é "localhost">
MYSQL_PORT=  <porta de acesso do banco>
MYSQL_USER=  <usuário do mysql>
MYSQL_PASSWORD=  <senha do mysql>
MYSQL_DATABASE=  <nome da base de dados>
```

Ainda tem dúvidas? Abaixo tem um exemplo com dados preenchidos, mas você também pode dar uma checada na página [Configurando os Bancos](ConfigBancos).

```
JWT_KEY=f2c106ab741b352f77e0bf2c3245291c

MONGO_USER=root
MONGO_PASSWORD=root
MONGO_CLUSTER=teste
MONGO_URL_CONFIG=bhapi
MONGO_DATABASE=db_school

MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=root
MYSQL_DATABASE=db_school
```

### - Instalação

Para instalar as dependências basta somente rodar o seguinte comando na raiz do projeto:
```
yarn install
```

Isso pode demorar um pouco dependendo do tamanho do projeto, então não se preocupe.

### - Fazendo a mágica

Com os valores setados no ".env", agora você deverá rodar o seguinte comando na raiz do projeto:
```
yarn database:magic
```
Este comando irá rodar o que é necessário para finalizar os preparativos do seu ambiente, mas como a intenção aqui é aprender, segue a explicação sobre esse comando:

O "database:magic" é apenas um comando criado dentro do **package.json**, o que ele faz é basicamente rodar uma sequencia de outros comandos (também presentes no **package.json**) referentes aos bancos de dados, sendo eles:

- `ormconfig:generate`
  - Esse comando gera um arquivo chamado **ormconfig.json** na raiz do projeto, ele é essencial para algumas funcionalidades do Typeorm, como a execução de migrations, por exemplo.
- `mysql:migration:run`
  - Esse comando irá rodar todas as migrations já existentes para o MySQL, assim deixando seu banco de dados o mais atualizado o possível para não ter problemas na execução.

Você pode executar qualquer um desses comandos de maneira individual, basta adicionar o **"yarn"** antes do nome do comando e executá-lo na raiz do projeto.

### - Executando o projeto (finalmente)

Basta digitar o seguinte comando no diretório do projeto:
```
yarn dev
```
Pronto =)