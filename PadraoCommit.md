Commita direito essa joça

## Corpo do commit:
```
<tipo>(<escopo>): <mensagem> #<tarefa>
```

### < tipo >
- **feature**: novas funcionalidades para o sistema que impactam no produto final para o usuário.
- **fix**: correções de erros.
- **style**: alterações no estilo do código, como remoção de espaços extras, adição de ";" etc.
- **refactor**: refatorações no código que não afetarão o produto final.
- **test**: alterações em arquivos de testes.
- **chore**: alterações de arquivos que não fazem parte de um escopo em específico, como package.json, eslinrc, env etc.
- **merge**: merges/resoluções de conflitos.

### < escopo >
O escopo é o "todo" daquilo que está recebendo uma alteração, é difícil explicar assim, mas olha esses exemplos:
- Uma alteração no arquivo `user.service.ts`, o escopo dessa alteração é "users".
- Uma alteração em algum arquivo do módulo de autenticação, o escopo é "auth".
- Uma alteração em alguma configuração de banco de dados, o escopo é "database".

Obs: Tome cuidado com pequenos detalhes, como por exemplo uma alteração na entity de usuários (`user.entity.ts`). Essa alteração será realizada dentro do diretório "database", porém se trata de uma alteração que impacta no escopo de usuários, logo o escopo dessa alteração é "users".

### < mensagem >
Uma mensagem curta e objetiva sobre o que está sendo feito nessa alteração. Não é necessário ser detalhista, apenas uma visão geral já basta.

Obs: Não é obrigatório commitar em inglês, mas é indicado pois mantém um certo padrão e também a maioria das empresas no mercado de trabalho usam o inglês como o idioma padrão no desenvolvimento de sistemas.

### < tarefa >

É simplesmente o código gerado automaticamente que acompanha o card no Jira. É importante que ele seja adicionado ao commit pois assim é possível identificar a qual tarefa o mesmo se refere. Se você fizer uma alteração que não tenha relação com a atividade em si por alguma necessidade, é necessário adicionar o código da tarefa mesmo assim, dessa forma é possível identificar que a alteração foi feita durante a realização de uma determinada tarefa.

## Exemplos de commits:

```
feature(users): creating api endpoints #PES-01
chore(package.json): removing unused package #PES-12
style(users): removing unnecessary comma #PES-14
```