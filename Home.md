
O cenário é de uma empresa que oferece o produto cartão e recebe propostas de agentes de negócio do varejo. Para que um cartão seja emitido é preciso enviar as informações do cliente e uma proposta. Que será analisada e se aprovada o cartão será gerado.

Este cenário está representado na figura abaixo, onde foram identificados 2 subcontextos cartão e cliente. Uma vez que a empresa possuiu outros produtos além do cartão e o cliente interage com vários outros produtos e serviços que a empresa oferece, logo representar o cliente em um contexto e o cartão em outro faz total sentido para este cenário.

![contexto](https://github.com/cgentilin/ProjetoTeste/assets/47865895/26c680e2-32b2-431e-a1e8-ebb4e9922474)

Dessa forma foram implementados dois microserviços que representam os contextos separados cliente e cartão, cada um deles executa em um container independente, que se utilizada uma fila de mensagens aumentaria a resiliência de todo sistema, o banco de dados Mysql também é executado em um container independente, existem duas base de dados db_cliente e db_cartao uma para cada microserviço.

As seguintes ações ou usos do sistema podem ser realizadas pelo usuário, exceto uma que é executada por um worker o processo que analisa as propostas que se aprovadas gera um cartão se reprovadas não. 

![contexto](https://github.com/cgentilin/ProjetoTeste/assets/47865895/15e8b4f4-115b-43cc-91e5-35aea2f2c7d9)


![3container-solucao-rodando](https://github.com/cgentilin/ProjetoTeste/assets/47865895/9e84cd1e-1b7a-4c56-9c24-240d8ca5a599)

Swagger do serviço cliente

![swagger_projeto_cliente](https://github.com/cgentilin/ProjetoTeste/assets/47865895/ac3d70e4-51ec-4dc5-98ff-9ace4f79bf35)

Swagger do serviço cartao

![swagger_projeto_cartao](https://github.com/cgentilin/ProjetoTeste/assets/47865895/98ca23e1-9d19-4a28-9fb0-5678c3f5807b)


Testes contexto cliente - microserviço
![testesunitariosprojetocliente](https://github.com/cgentilin/ProjetoTeste/assets/47865895/cec85e3e-802a-4faf-9778-e80c6f5f31cd)

Tests contexto cartão - microserviço

![testesunitariosprojetocartaoproposta](https://github.com/cgentilin/ProjetoTeste/assets/47865895/1d93dca0-2404-4d08-ac75-9b85374c0a72)

Worker que analisa as propostas rodando no container mscartao

![wrokerrodandonocontianer](https://github.com/cgentilin/ProjetoTeste/assets/47865895/0e6b6d2e-89b9-40ae-b116-a7b446fcbf7a)
