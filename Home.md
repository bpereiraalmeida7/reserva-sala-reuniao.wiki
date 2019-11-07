
##  Especificação e Documentação Geral do Projeto

[Fluxo funcional](https://1drv.ms/u/s!AmCRtJPBeEWnhnWZBABBd1-k5iDy?e=b7XvuO)

O sistema de uma forma geral, conta com um CRUD dos itens Colaborador e Sala, permitindo criação quando necessário, edição e exclusão dos registros.

###### Arquitetura de Referência:
   A aplicação foi desenvolvida no modelo cliente-servidor, onde o backend é uma aplicação REST que se "comunica" com um banco não relacional, e expõe o resultado das requisições em uma interface web.

###### Collections (BD)
 - Colaborador:
   Os campos persistidos na base Firebase, do Colaborador são: id, nome, email e telefone. Todos obrigatórios no formulário. O id é incrementado pelo sistema na base, a cada novo registro.

 - Sala:
   Os campos persistidos na base Firebase, da Sala são: id, nome, quantidade, computador, projeto e video. Sendo quantidade = quantidade de cadeiras na sala, e os últimos 3 campos mencionados, recebem um valor booleano, representando se a sala possui esses itens ou não. O id é incrementado pelo sistema na base, a cada novo registro.

 - Agendamento:
    Os campos persistidos na base Firebase, do Agendamento são: id, sala_id, colaborador_id, data_reserva, hora_inicial e hora_final. Representando quem é o solicitante (colaborador), qual sala ele reservou, e as informações de data e horário da reunião. O id é incrementado pelo sistema na base, a cada novo registro.

