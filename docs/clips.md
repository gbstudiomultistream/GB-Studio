# Clipes

O lance aconteceu e já passou. Com o dock **Clipes**, você aperta uma tecla, sem sair do jogo, e o GB Studio salva os últimos segundos da live e continua gravando pelo tempo que você escolheu para depois. O clipe pode sair na horizontal, na vertical (para Shorts, TikTok e Reels) ou nas duas ao mesmo tempo.

Guia completo no site: [Como fazer clipes da live no OBS com uma tecla](https://gbstudio.app/clipes-obs).

## Como funciona

Com os clipes ligados, o plugin guarda os últimos minutos da live na memória. Quando você aperta a tecla, ele salva um vídeo com alguns segundos antes e alguns depois do momento, numa pasta do seu computador. Não é preciso configurar o buffer de replay do OBS, e as suas configurações de gravação ficam como estão.

## Passo a passo

1. [Instale e ative](installation.md) o plugin.
2. Abra o dock **GB Studio | Clipes** pelo menu **Docks** do OBS e ligue a chave. Os clipes vêm desligados. Eles começam sozinhos quando você entra ao vivo, ou na hora, com **Ligar agora**.
3. Escolha a tecla em **Ajustes dos clipes**. Vale uma tecla, uma combinação ou o botão lateral do mouse, e funciona com o jogo aberto.
4. Aperte a tecla no lance. O dock mostra o tempo que falta e o clipe aparece na lista, pronto para abrir ou mostrar na pasta.

## Ajustes

| Ajuste | Opções |
|---|---|
| O que salvar | Horizontal 16:9, vertical 9:16 ou os dois |
| Quanto tempo | Segundos antes e depois da tecla |
| Qualidade | Leve, Equilibrada, Máxima ou Manual |
| Áudio | Quais faixas de áudio do OBS entram |
| Arquivo | MP4 ou MKV, e o nome do arquivo |

O botão **Deixar pronto para Shorts, TikTok e Reels** aplica vertical, MP4, 45 segundos antes e 15 depois. O YouTube aceita vídeos verticais como Shorts, com até 3 minutos, como explica a [ajuda do YouTube](https://support.google.com/youtube/answer/10059070?hl=pt-BR).

Parte dos ajustes também fica no site, em [Live e clipes](https://gbstudio.app/live#clipes). Os arquivos ficam no seu computador.

Vai postar direto? Recomendamos deixar só a faixa de áudio 1, porque nem todas as redes sociais tocam as outras faixas do vídeo.

## Clipe vertical

O clipe vertical usa a tela que você monta no dock **TikTok Vertical**, então a câmera e o jogo já saem enquadrados para o celular, sem editar depois. Ele precisa do **OBS Studio 31.1** ou superior. Veja [Live vertical](vertical-streaming.md).

## Desempenho

Cada formato ligado usa um pouco mais da placa de vídeo durante a live. Se a transmissão engasgar com os clipes ligados, tente ligar só um formato. Veja [Solução de problemas](troubleshooting.md).

## Perguntas frequentes

**Preciso ligar o buffer de replay do OBS?** Não. Os clipes do GB Studio têm memória própria e não mexem nas configurações de gravação nem no replay do OBS.

**A tecla funciona com o jogo em tela cheia?** Sim. A tecla escolhida funciona com o jogo aberto, inclusive o botão lateral do mouse.

**Posso salvar horizontal e vertical do mesmo momento?** Sim. Escolha **Os dois** em **O que salvar**, e cada tecla gera os dois vídeos.

**Preciso estar ao vivo para clipar?** Não. Os clipes ligam sozinhos quando você entra ao vivo, mas o botão **Ligar agora** liga antes, para gravar treino ou gameplay sem live.

[Voltar ao README](../README.md)
