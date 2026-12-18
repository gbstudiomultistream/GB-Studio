# Alertas e metas na tela

Alertas de seguidor e doação, barras de meta, chat na tela e contador de espectadores costumam pedir uma conta em outro site e vários links colados no OBS. No GB Studio, tudo isso é desenhado pelo próprio plugin, dentro do OBS: não há link de widget para copiar e colar nem conta em outro serviço.

Guia completo no site: [Como colocar alertas, metas e chat na tela](https://gbstudio.app/alertas-obs).

## O que dá para mostrar

| Na tela | O que mostra |
|---|---|
| **Alertas** | Seguidores, inscrições, presentes, apoios, raids, Super Chat, presentes da TikTok, doações do LivePix e resgates de pontos |
| **Metas** | Uma barra de progresso para cada meta que você criar |
| **Chat** | As mensagens de todas as plataformas, para quem assiste ler |
| **Espectadores** | O total de espectadores somado, com o ícone das plataformas no ar |
| **QR do Pix** | O QR code da sua página do LivePix, para apoiar pelo celular |

## Pôr na cena com um clique

1. [Instale e ative](installation.md) o plugin e conecte suas contas em **Contas e conexões**.
2. Abra o dock **GB Studio | Controles** e desça até **Na tela da live**.
3. Clique no que quer mostrar. O quadrado fica verde quando a fonte está na cena atual.

Cada fonte entra num canto que já faz sentido, e você pode arrastar e redimensionar como qualquer fonte do OBS. Clicar num quadrado verde abre as opções daquela fonte, como esconder o chat na hora ou mostrar mensagens de exemplo.

## Alertas

Os alertas aparecem um de cada vez, em fila, com texto, imagem ou GIF e som. Cada tipo de evento tem o seu próprio alerta, e você pode criar faixas por valor, como um alerta diferente para doações acima de um valor que você escolher.

- **Twitch:** seguidor, inscrição, reinscrição, inscrição de presente, bits, raid e resgate de pontos do canal.
- **YouTube:** membro, marco de membro, membro de presente, Super Chat e Super Sticker.
- **Kick:** seguidor, inscrição, inscrição de presente, Kicks e resgate de recompensa.
- **TikTok:** seguidor, presente, compartilhamento e curtidas.
- **LivePix:** doações, com o valor e a mensagem.

Os eventos disponíveis dependem do que cada plataforma informa. Você edita o texto, a mídia, o som, a duração e o visual de cada alerta no site, em [Na tela da live](https://gbstudio.app/alertas).

**Testar:** o botão **Testar no OBS**, no editor do site, mostra o alerta na sua cena na hora, sem precisar estar ao vivo. Durante a live, o dock **Atividades** tem **Pausar** e **Pular**.

**Resgates de pontos:** quando alguém resgata uma recompensa que você criou na Twitch ou na Kick, o resgate pode virar alerta na tela e também aparece no Multi Chat e no dock Atividades, com um texto, uma imagem e um som diferentes para cada recompensa. Na Twitch, para liberar os resgates, desconecte e conecte a conta de novo.

## Metas

Crie metas de seguidores, inscrições, bits, Kicks, moedas e curtidas da TikTok, membros e Super Chat do YouTube, ou doações do LivePix. Uma meta pode somar várias plataformas, contar desde uma data, usar o total do canal ou seguir a meta que você já criou na Twitch.

Os modelos são **Barra**, **Compacta** e **Minimalista**, com as suas cores e fonte. Cada meta vira uma fonte própria no OBS. Quando a meta é batida, ela comemora e some, ou fica na tela, como você preferir.

## Chat na tela

Mostra as mensagens da Twitch, do YouTube, da Kick e da TikTok numa lista só, com fundo GB Studio ou sem fundo. Os filtros escondem comandos, links, bots e palavras que você escolher. Veja [Chat unificado](unified-chat.md).

## Contador de espectadores

Soma os espectadores de todas as plataformas que estão ao vivo e mostra o ícone de cada uma. Fora do ar, ele fica apagado. Há dois layouts, **Clássico** e **GB Studio**, e no site você escolhe as cores, o tamanho, o fundo e quais plataformas entram na conta.

## QR code do Pix

Com o LivePix conectado, o quadrado **QR do Pix** põe na cena o QR code da sua página de doação. Veja [LivePix](livepix.md).

## Onde mudo o visual?

No site, em [gbstudio.app/alertas](https://gbstudio.app/alertas). O que você salva chega ao OBS em alguns segundos, sem reiniciar nada.

## Perguntas frequentes

**Preciso de StreamElements ou Streamlabs?** Não. Os alertas, as metas, o chat e o contador são do próprio GB Studio e funcionam dentro do OBS, sem conta em outro site e sem link de widget.

**Os alertas funcionam na TikTok?** Sim. Com a conta da TikTok conectada e a LIVE no ar pelo plugin, seguidores, presentes, compartilhamentos e curtidas viram alertas e contam nas metas.

[Voltar ao README](../README.md)
