
[Fluxo funcional](https://1drv.ms/u/s!AmCRtJPBeEWnhnWZBABBd1-k5iDy?e=b7XvuO)

O sistema de uma forma geral, conta com um CRUD dos itens Colaborador e Sala, permitindo criação quando necessário, edição e exclusão dos registros. Itens esses que irão possibilitar a inserção de agendamentos, a partir de um filtro. O filtro funciona possibilitando ao usuário buscar as salas disponíveis de acordo com as características que a sala precisa ter para atender a reunião (computador, projetor e vídeo), e se ela(s) estão disponíveis na data, hora inicial e final escolhidas.

###### Arquitetura de Referência:
   A aplicação foi desenvolvida no modelo cliente-servidor, onde o backend é uma aplicação REST que se "comunica" com um banco não relacional, e expõe o resultado das requisições em uma interface web.

###### Tecnologias utilizadas:
   * Laravel 6 (API)
   * Angular 8 (Frontend) + Bootstrap 4
   * Firebase Realtime (Base de Dados)
   * SDK Firebase-PHP

###### Collections (BD)
 - Colaborador:
   Os campos persistidos na base Firebase, do Colaborador são: id, nome, email e telefone. Todos obrigatórios no formulário. O id é incrementado pelo sistema na base, a cada novo registro.

 - Sala:
   Os campos persistidos na base Firebase, da Sala são: id, nome, quantidade, computador, projeto e video. Sendo quantidade = quantidade de cadeiras na sala, e os últimos 3 campos mencionados, recebem um valor booleano, representando se a sala possui esses itens ou não. O id é incrementado pelo sistema na base, a cada novo registro.

 - Agendamento:
    Os campos persistidos na base Firebase, do Agendamento são: id, sala_id, colaborador_id, data_reserva, hora_inicial e hora_final. Representando quem é o solicitante (colaborador), qual sala ele reservou, e as informações de data e horário da reunião. O id é incrementado pelo sistema na base, a cada novo registro.

As consultas foram utilizadas baseadas no SDK Firebase-PHP, já que não se trata de um banco relacional. Segue a documentação: [Documentação do SDK utilizado: Firebase-PHP](https://firebase-php.readthedocs.io/en/stable/)     
  
[Entenda também o funcionamento do Firebase Realtime](https://firebase.google.com/docs/database/?authuser=0)

***

### Observações (Instalação)

Algumas observações importantes:
- Ao fazer a configuração dos requisitos, para que os frameworks rodem (segue link de cada um nos Readme de cada sub-projeto, no site oficial), siga apenas a aba de pré-requisitos.
- Ao fazer a instalação nos dois ambientes, perceba que eles irão gerar duas pastas, no Laravel gera a pasta 'vendor', e no Angular, a pasta 'node_modules'. Em ambas estão todas os códigos-fonte das bibliotecas de terceiros e as oficias de cada framework, para o bom funcionamento de módulos exportados (ex: animação, requisições http, biblioteca para integração com Firebase, e etc).
- A estrutura principal das pastas na ordem, quando é feita uma requisição é:

 1. Começa no front (html), com a interação do usuário.
 2. O html se comunica com o componente.
 3. O componente se comunica com o *data.service* (onde se encontra as rotas da api).
 4. O *data.service* chama a rota da API, relacionada com o tipo de requisição feita pelo usuário.
 5. A api, procura pela rota em *routes/api.php*, que por sua vez chama o método no controller designado.
 6. O controller, se comunica com a classe *LaraFirebase.php* (que ler o arquivo json com as credenciais do banco, que está na pasta *secret* e executa as queries próprias do SKD). E então retorna o resultado para o controller, que retorna para o front (Angular), como requisições REST.

*Para comunicação de sistemas que rodam em portas diferentes, é necessário a criação do [CORS](https://github.com/bpereiraalmeida7/reserva-sala-reuniao/blob/master/api-reserva/app/Http/Middleware/CorsMiddleware.php), habilitando a comunicação do front com a API.*

**Instalações rápidas:**

[Front](https://github.com/bpereiraalmeida7/reserva-sala-reuniao/blob/master/front-reserva/README.md)  
[API](https://github.com/bpereiraalmeida7/reserva-sala-reuniao/blob/master/api-reserva/README.md)

*Autora: Bianca Pereira*