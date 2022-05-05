# Configuração de áudio e microfone na Raspberry

Para a configuração do microfone e do alto-falante devemos colocar estes comandos no terminal da Raspberry:

-Localizar os dispositivos de captação de áudio (microfone)
>$ arecord -l

Este comando lista todos os dispositivos de captação de áudio.Após esse comando o terminal retorna a seguinte mensagem:

![image](https://user-images.githubusercontent.com/99743576/167028997-e18d456f-efe8-4d92-9ca8-1ecafb869354.png)

Neste exemplo, a captação de áudio está sendo realizada por uma webcam. 
Logo após devemos anotar as informações contidas no card e  no device. No exemplo seria card 1: e device 0.

Agora vamos localizar os dispositivos de emissão de áudio(alto falante) com o comando
>$ aplay -l
Após esse comando, o terminal retorna a seguinte mensagem:
![image](https://user-images.githubusercontent.com/99743576/167029319-1377036b-4ea5-49e0-98ed-11fccb90f0d1.png)
Novamente anotamos o card e o device (no exemplo card 0 e device 0).


Logo após, é necessário criar um arquivo  oculto de configurações de áudio com os dados encontrados:
```

pcm.!default {
  type asym
  capture.pcm "mic"
  playback.pcm "speaker"
}
pcm.mic {
  type plug
  slave {
    pcm "hw:<card number>,<device number>"
  }
}
pcm.speaker {
  type plug
  slave {
    pcm "hw:<card number>,<device number>"
  }
}

No exemplo utilizado:
pcm.!default {
  type asym
  capture.pcm "mic"
  playback.pcm "speaker"
}
pcm.mic {
  type plug
  slave {
    pcm "hw 1,0"
  }
}
pcm.speaker {
  type plug
  slave {
    pcm "hw: 0,0"
  }
}

```
Em seguida deve-se salvar este arquivo no diretório **/home/pi** nomeando-o como **.asoundrc**, tornando-o um arquivo oculto.
A partir desse momento já é possível utilizar tanto o alto-falante como o microfone. Agora é necessário fazer os ajustes necessários para o bom funcionamento dos mesmos.

## Ajustando o volume de áudio
Para ajustar volume de áudio digite no terminal:
>$ alsamixer

Após este comando, irá abrir a seguinte janela:
![image](https://user-images.githubusercontent.com/99743576/167031269-0c83a3e0-cfa6-4056-b257-ef23d842480d.png)

Neste ajuste aumentamos o volume com a seta para cima do  teclado e diminuímos o volume com a seta para baixo.

Para testar a emissão de áudio utilizamos o comando:
>$ speaker-test -t wav

Para testar o microfone pode-se gravar um áudio com o comando:
>$ arecord --format=S16_LE --duration=5 --rate=16000 --file-type=raw out.raw

 reproduzir áudio gravado com o comando:
>$ aplay --format=S16_LE --rate=16000 out.raw







