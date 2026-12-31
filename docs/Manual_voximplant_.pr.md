



# Voximplant
  
Módulo para enviar SMS com Voximplant  

*Read this in other languages: [English](Manual_voximplant_.md), [Português](Manual_voximplant_.pr.md), [Español](Manual_voximplant_.es.md)*
  
![banner](imgs/Banner_voximplant_.png)
## Como instalar este módulo
  
Para instalar o módulo no Rocketbot Studio, pode ser feito de duas formas:
1. Manual: __Baixe__ o arquivo .zip e descompacte-o na pasta módulos. O nome da pasta deve ser o mesmo do módulo e dentro dela devem ter os seguintes arquivos e pastas: \__init__.py, package.json, docs, example e libs. Se você tiver o aplicativo aberto, atualize seu navegador para poder usar o novo módulo.
2. Automático: Ao entrar no Rocketbot Studio na margem direita você encontrará a seção **Addons**, selecione **Install Mods**, procure o módulo desejado e aperte instalar.  


## Descrição do comando

### Enviar SMS
  
Enviar SMS
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Credenciais|Arquivo de credenciais do VoxImplant|C:/Users/User/credentials.json|
|Número de Origem|Número de origem|447443332211|
|Número de Destino|Número de destino|56955555555|
|Mensagem|Mensagem para enviar|Esta é uma mensagem de teste|
|Timeout opcional (segundos)|Tempo máximo de espera pela resposta da Voximplant, em segundos. Padrão 60 segundos.|60|
