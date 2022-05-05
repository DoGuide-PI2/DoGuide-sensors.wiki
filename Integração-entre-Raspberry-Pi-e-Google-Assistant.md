# Integração

Agora devemos integrar o Google Assistant para acessar todas as funções disponíveis:
Primeiramente é necessário criar um projeto na Console da Google Cloud

Para isso acessamos o endereço:
[Google Assistant](https://developers.google.com/assistant/sdk/guides/service/python/embed/config-dev-project-and-account)
Desejamos acessar a API do google assistant, para isto clicamos em:

![image](https://user-images.githubusercontent.com/99743576/167032281-31cc0adf-3e18-41f9-a121-b8ede06abbc8.png)


Logo após clicamos em “New Project”:

![image](https://user-images.githubusercontent.com/99743576/167032311-c7e5a5ba-6895-483a-9f30-830afab2d579.png)


Escolhemos o nome e importamos o projeto:

![image](https://user-images.githubusercontent.com/99743576/167032351-16435453-75cb-4e02-90fe-edaf2029acbd.png)


Registramos o dispositivo:

![image](https://user-images.githubusercontent.com/99743576/167032572-50fecd46-51a8-4852-a792-ffd542b72959.png)



Baixamos as credenciais:

![image](https://user-images.githubusercontent.com/99743576/167032613-8a545d58-03b4-4249-b6c6-35a771355a96.png)


 Este arquivo de credenciais deve ir para o diretório **/home/pi/**

Logo após,  copiamos o “Id Model” para a integração com a Raspberry.

![image](https://user-images.githubusercontent.com/99743576/167032943-cfd9d518-f4a9-4e7f-923c-8d5351668da7.png)


Depois voltamos a url inicial e clicamos em Enable API:

![image](https://user-images.githubusercontent.com/99743576/167032985-4f762eb7-a6a9-49be-973c-1608c94217b4.png)


E depois ir em credenciais e colocar o email e o nome do projeto.

![image](https://user-images.githubusercontent.com/99743576/167033034-502bdf4c-1f8b-4c9d-91eb-574609ceb8c3.png)






Agora devemos fazer a instalação do SDK da Google Assistant
Primeiro atualizamos o sistema da raspberry com o comando:
>$ sudo apt-get update

Depois é necessário instalar Ambiente PyTHON 3 com os comandos:
>$ sudo apt-get install python3-dev python3-venv              
>$ python3 -m venv env
>$env/bin/python -m pip install --upgrade pip setuptools wheel

Acessamos o ambiente de desenvolvimento com o comando:
$source env/bin/activate

-Instalar os recursos de áudio
>$ sudo apt-get install portaudio19-dev libffi-dev libssl-dev

-Instalar a última versão
>$ python -m pip install --upgrade google-assistant-sdk[samples]

-Instalar a ferramenta de autorização
>$ python -m pip install --upgrade google-auth-oauthlib[tool]

-Habilitar sua placa Raspberry Pi a acessar o Google Assistant fazendo referência ao arquivo credencial que você fez o download
(A autenticação é válida apenas para secção do terminal que foi aberto)
´´´
google-oauthlib-tool --scope https://www.googleapis.com/auth/assis... \
      --save --headless --client-secrets /path/to/client_secret_client-id.json
´´´

Executar um projeto Exemplo

-Habilitar sua placa Raspberry Pi a acessar o Google Assistant fazendo referência ao arquivo credencial que você fez o download
(A autenticação é válida apenas para secção do terminal que foi aberto)
```
$ google-oauthlib-tool --scope https://www.googleapis.com/auth/assis... \
      --save --headless --client-secrets /path/to/client_secret_client-id.json
```
-Acessar o seu projeto na Google Cloud (Substitua pelo ID do seu projeto e ID do seu Modelo - Ver passos anteriores no vídeo)
>$ googlesamples-assistant-pushtotalk --project-id my-dev-project --device-model-id my-model

Após estes passos o API já está devidamente funcional e operacional
