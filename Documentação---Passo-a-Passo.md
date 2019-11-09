### Passos para executar o sistema:

1. Passe pela etapa de [requisitos de sistema](https://github.com/bpereiraalmeida7/reserva-sala-reuniao/wiki/Requisitos-m%C3%ADnimos-do-sistema).
2. Clone o projeto em algum diretório do seu computador fácil de encontrar, utilizando o terminal, ou com uma interface gráfica para Git, de sua preferência.
3. A pasta principal do projeto clonado será: `reserva-sala`. Porém você verá ao entrar nesta pasta principal, mais duas pastas, `api-reserva` e `front-reserva`. O projeto foi dividido desta forma, para melhor entendimento da estrutura de pastas.
4. Configure a API, entrando na pasta `api-reserva`, navegue até o caminho dela (dentro da pasta) no terminal, e instale as dependências: `composer install`. 
5. Depois disto, crie um arquivo `.env`, com as variáveis de configuração da API, na raíz da pasta api-reserva como no exemplo abaixo:

APP_NAME=api-reserva  
APP_ENV=local  
APP_KEY=  
APP_DEBUG=true  
APP_URL=http://localhost  

BROADCAST_DRIVER=log  
CACHE_DRIVER=file  
QUEUE_CONNECTION=sync  
SESSION_DRIVER=file  
SESSION_LIFETIME=120  

REDIS_HOST=127.0.0.1  
REDIS_PASSWORD=null  
REDIS_PORT=6379  

PUSHER_APP_ID=  
PUSHER_APP_KEY=  
PUSHER_APP_SECRET=  
PUSHER_APP_CLUSTER=mt1  

MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"  
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"  

**Se preferir, copie o exemplo acima.**

6. Feito isso, volte para o terminal da API, e rode o comando: `php artisan key:generate`, para que a variável APP_KEY, do arquivo .env, seja preenchida com a chave do projeto.
7. Rode o servidor: `php artisan serve` e espere aparecer o endereço em que ela está sendo executada (default: http://localhost:8000).
8. Sua API está funcionando! 💃 
9. Mantenha o terminal da API aberta e com o último comando executando.
10. Vá até a raiz da pasta `front-reserva`, e abra outro terminal navegando até este caminho (raiz do front)
11. Rode o comando `npm install`, e todas as dependências e bibliotecas utilizadas pelo projeto, serão instaladas.
12. Feito isso, execute o comando: `npm start` ou `ng serve`, para rodar a aplicação cliente (frontend) e deixe rodando.
13. Note que ele irá compilar e executar no endereço default: `http://localhost:4200`.
14. Abra esse endereço, no navegador, e pronto! Sua Aplicação estará pronta para ser [utilizada](https://github.com/bpereiraalmeida7/reserva-sala-reuniao/wiki/Especifica%C3%A7%C3%A3o-e-Documenta%C3%A7%C3%A3o-Geral-do-Projeto).