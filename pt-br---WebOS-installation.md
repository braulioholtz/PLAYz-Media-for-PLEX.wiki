Some quick instructions to get this application up and running on an LG 2014 WebOS television. The below instructions were provided by Plex Forum users yepecece, allof21, and fkick.
Algumas instruções rápidas para instalar e funcionar este aplicativo numa TV LG WebOS. As instruções abaixo foram fornecidas pelos usuários do Fórum do Plex yepecece, allof21, e fkick.

### Introdução: Configurando uma conta LG Developer Account e fazendo o Download do SDK
1) Instale o Webos SDK (pode ser apenas SDK-CLI) e Oracle JDK
[http://developer.lge.com/webOSTV/sdk/web-sdk/sdk-installation/](http://developer.lge.com/webOSTV/sdk/web-sdk/sdk-installation/)
[http://www.oracle.com/technetwork/java/javase/downloads/index.html](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
[http://developer.lge.com/webOSTV/sdk/web-sdk/](http://developer.lge.com/webOSTV/sdk/web-sdk/)

### Download o arquivo ZIP do GitHub e prepare seu arquivo ipk
1) Visite [https://github.com/braulioholtz/PLAYz-Media-for-PLEX](https://github.com/braulioholtz/PLAYz-Media-for-PLEX) e download o repositório como arquivo ZIP. Descompacte o arquivo ZIP.

2) Abra o **webOS TV CLI** que o LG SDK criou, irá abrir um terminal prompt. Para criar seu arquivo appinfo.json, digite o seguinte código:
 `ares-generate -t webappinfo existWebApp`

3) O arquivo appinfo.json será criado no seu diretório home. Abra com um editor de texto como um bloco de notas e modifique o parametro ID para algo customizado. Não modifique outras informações deste arquivo, ao menos saiba as informações do SDK, como parametros de imagens, titulo, etc [http://developer.lge.com/webOSTV/develop/web-app/app-developer-guide/app-metadata/](http://developer.lge.com/webOSTV/develop/web-app/app-developer-guide/app-metadata/). Salve.

4) Coloque o arquivo appinfo.json na pasta do App que contem seus arquivos

5) Escreva no terminal: ares-package _/path_ para a pasta que contem o seu app. Exemplo
`ares-package /~/PLEX-for-LG-Home-Theater-master/WebContent`
O caminho completo funciona também, caso execute do menu iniciar, neste caso com todo o caminho C:/....

6) Faça o upload do arquivo .ipk para o site de desenvolvedor da LG Developer, em "App Test". [http://developer.lge.com/apptest/retrieveApptestList.dev](http://developer.lge.com/apptest/retrieveApptestList.dev)
App type: Native, Sub type: H13 (webOS)
Você também pode fazer upload de uma imagem ícone do aplicativo (pelo menos 200 x 200 pixels) 

7) Faça o upload do arquivo, depois de realizado, selecione o arquivo appinfo.json em Main Run File. Salve

8) Baixe o aplicativo de teste DRM (do site da LG) e descompacte

9) Formate um dispositivo USB para FAT

10) Criar a pasta developer/apps/usr/palm/applications
Copie a pasta do aplicativo de teste para a última pasta

11) Faça o login com sua Conta WebOS na TV

12) Insira o dispositivo USB na TV

13) Vá para o menu home da sua TV e veja seu app de teste

### Para modificar o seu app de teste
1) Realize as modificações nos arquivos ou substitua seus arquivos fazendo o download da última versão do GitHub.

2)  Siga o passo 5 do passo acima para alterar

2) Com seu novo arquivo .ipk, faça o login no site de desenvolvedor da LG e visite a seção App Test. [http://developer.lge.com/apptest/retrieveApptestListView.dev#%23%23](http://developer.lge.com/apptest/retrieveApptestListView.dev#%23%23)
 
3) Na página Test App, vá até onde você pode ver seu teste de aplicativo existente, e clique no aplicativo na coluna "App Title".
 
4) Clique em “Modify”
 
5) Aqui é onde você fazer upload de seu novo arquivo ipk. Sob File Upload, clique em Escolher arquivo e selecione seu novo ipk, em seguida, clique no botão File Upload. Terminado o processo, nos itens abaixo clique em appinfo.json e clique em Select Main Run File.
 
6) Você também precisa fazer upload de um ícone de aplicação. Eu só uso um dos fornecidos por simon.
 
7) Salve.
 
8) Faça o download novamente do seu arquivo DRM da LG e carregue no arquivo USB como quando criou.