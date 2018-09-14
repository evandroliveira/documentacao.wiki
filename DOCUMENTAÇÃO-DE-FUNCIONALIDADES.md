##  Quem?

 O aplicativo será desenvolvido para clientes que fazem uso do produto supracitado.

## O que? 

O sistema irá fornecer dados do produto para o cliente que está conectado à internet, este aplicativo irá buscar dados registrado em nuvem e através da placa ESP8266 que estará conectada ao wifi local.

## Por que?

O aplicativo será desenvolvido com o objetivo de fornecer informações precisas a respeito do produto ao usuário. 

Cenário 1: Ligar Equipamento
Dado que o equipamento está desligado
E o estado do equipamento consta como desconectado
Quando ligo o equipamento
Então o sistema transmite o comando para o equipamento
E o equipamento liga ao receber o comandos
E envia a confirmação de que foi conectado com sucesso.
Cenário 2: falha na transmissão de dados ou equipamento desconectado
Dado que o equipamento está ligado
E o estado do equipamento consta como desconectado no aplicativo
Quando aciono a conexão
Então o sistema transmite o comando para o equipamento
E o equipamento não conecta
E transmite um erro informando que não pode obter os dados pois não há conexão ou houve erro na transmissão dos dados.
Cenário 3: Conexão feita com sucesso
Dado que o equipamento está conectado a rede e em perfeito funcionamento
Quando solicito a busca dos dados 
Então o sistema transmite o comando para o equipamento
E o sistema traz todos os dados.

## Cenário 4: Salvar dados
Dado que a busca de dados já foi realizada. 
Quando solicito que estes dados sejam salvos 
Então o sistema armazena os dados na memória.
