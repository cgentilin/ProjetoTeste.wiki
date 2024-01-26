

![fluxoacoes](https://github.com/cgentilin/ProjetoTeste/assets/47865895/136fa6ea-1c1b-4ae8-898d-a41754e31e38)

![contexto](https://github.com/cgentilin/ProjetoTeste/assets/47865895/ca3c0731-25f3-4373-834d-cbc54a6c890f)

Este projeto contém dois microserviços que representam os contextos separados cliente e cartão, cada um deles executa em um container separado, que fazem parte de uma network juntamente com o container que executa o Mysql, existem duas base de dados db_cliente e db_cartao uma para cada microserviço. O nome dos containers e as portas mapeadas podem ser vistos no print a seguir. 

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
