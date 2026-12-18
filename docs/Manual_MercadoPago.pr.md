



# MercadoPago
  
Módulo para interagir com o Mercado Pago a partir do Rocketbot.  

*Read this in other languages: [English](Manual_MercadoPago.md), [Português](Manual_MercadoPago.pr.md), [Español](Manual_MercadoPago.es.md)*
  
![banner](imgs/Banner_MercadoPago.jpg)
## Como instalar este módulo
  
Para instalar o módulo no Rocketbot Studio, pode ser feito de duas formas:
1. Manual: __Baixe__ o arquivo .zip e descompacte-o na pasta módulos. O nome da pasta deve ser o mesmo do módulo e dentro dela devem ter os seguintes arquivos e pastas: \__init__.py, package.json, docs, example e libs. Se você tiver o aplicativo aberto, atualize seu navegador para poder usar o novo módulo.
2. Automático: Ao entrar no Rocketbot Studio na margem direita você encontrará a seção **Addons**, selecione **Install Mods**, procure o módulo desejado e aperte instalar.  


## Descrição do comando

### Acesso
  
Insira o token de acesso
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Token de Acesso|| |
|Timeout opcional (segundos)|Tempo máximo para estabelecer uma conexão com o Mercado Pago, em segundos. Padrão 30 segundos.|30|

### Buscar pagamentos
  
Obtenha os IDs de todos os pagamentos
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID de referência externa|| |
|Critérios|| |
|Ordenar|| |
|Variável|| |

### Obter Pagamento
  
Obtém detalhes do pagamento a partir de um id obtido no comando buscar pagamentos
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Pagamento|| |
|Variável|| |
