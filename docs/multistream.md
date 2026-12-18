# Multistream

Multistream é transmitir em várias plataformas ao mesmo tempo, com a mesma imagem e o mesmo áudio. O OBS Studio, sozinho, envia a transmissão para um destino só. O GB Studio cria uma saída para cada plataforma, direto do OBS, sem serviço de retransmissão no meio.

Guia completo no site: [Como fazer multistream no OBS](https://gbstudio.app/multistream-obs).

## Como funciona

O OBS envia uma cópia da live para cada plataforma. Isso exige mais internet de envio do que uma transmissão só, mas você controla a qualidade de cada saída e não depende de outro serviço. Veja quanto upload você precisa em [Requisitos](requirements.md).

## Passo a passo

1. [Instale e ative](installation.md) o plugin e abra o dock **GB Studio | Controles**.
2. Em **Configurações > Contas e conexões**, entre com a sua conta da Twitch, do YouTube, da Kick e da TikTok. O plugin pega a chave de transmissão de cada uma sozinho, sem você copiar nada.
3. **Deixe a qualidade com o plugin.** O GB Studio mede a sua internet de envio e escolhe a resolução, os quadros e o bitrate de cada saída, dentro do limite de cada plataforma. Com pouca internet, ele desce para 720p ou 30 fps em vez de travar a live.
4. Clique em **Iniciar todas** ou inicie cada saída separadamente. O dock mostra o tempo no ar, o bitrate, os quadros perdidos e os espectadores de cada saída.

Se uma saída cair, as outras continuam. Reinicie só a que caiu.

## Informações da live

Com várias plataformas, é preciso atualizar título e categoria em cada uma. No dock **Informações da live**, você define o título e a categoria uma vez e envia para as plataformas.

Os **modelos** de título e categoria também ficam no site, em [Live e clipes](https://gbstudio.app/live). Guarde um modelo para cada tipo de live e use **Aplicar agora** para trocar nas plataformas de uma vez, com o OBS aberto.

## TikTok

Ao iniciar a saída da TikTok, o plugin cria a LIVE na sua conta, com o título, o tópico e o jogo que você definir em **Informações da live**, e a encerra quando você para a saída. Você escolhe o formato: vertical 9:16 ou horizontal (veja [Live vertical](vertical-streaming.md)).

A entrada pela conta não é uma integração oficial da TikTok, e a TikTok pode mudar ou restringir esse acesso. Se a sua conta tem a chave do Produtor de LIVE, também dá para usar o servidor e a chave, que é a forma oficial, descrita pela TikTok em [Como entrar ao vivo na TikTok](https://www.tiktok.com/live/creator-networks/en/blog/how-to-go-live-on-tiktok) (em inglês).

## Áudio do VOD na Twitch

Para tocar música na live da Twitch sem ela ficar no VOD:

1. Coloque a música numa faixa de áudio separada do OBS.
2. Nas configurações da saída da Twitch, escolha em **Áudio do VOD (Twitch)** a faixa sem música.

A live sai com a música e o VOD fica sem. Só a Twitch tem esse recurso: nas outras plataformas, o VOD guarda o mesmo áudio da live.

## Gravação e controles do OBS

O dock **Controles** também tem a gravação da tela (com qualidade, formato e pasta, e a opção de gravar junto quando a live começa), o botão da transmissão principal do OBS, a câmera virtual, o modo estúdio, o replay e um atalho para as configurações do OBS. Dá para fechar o painel **Controles do OBS** e usar só o dock do GB Studio.

## Cuidados antes de começar

- **Regras das plataformas:** confira as diretrizes atuais de cada uma sobre transmissão simultânea, principalmente se você tem contrato ou exclusividade com alguma delas.
- **Teste antes:** faça uma live curta para conferir imagem, áudio e estabilidade em todas as plataformas.

## Fontes oficiais

[Twitch](https://help.twitch.tv/s/article/broadcasting-guidelines) · [YouTube](https://support.google.com/youtube/answer/2853702?hl=pt-BR) · [Kick](https://help.kick.com/en/articles/7066931-how-to-stream-on-kick-com) · [TikTok](https://www.tiktok.com/live/creator-networks/en/blog/how-to-go-live-on-tiktok) · [OBS Studio](https://obsproject.com/kb/quick-start-guide)

[Voltar ao README](../README.md)
