# LivePix e QR code do Pix

O LivePix é um jeito simples de receber apoio por Pix na live. Com o GB Studio, você conecta a sua conta do LivePix ao OBS, mostra alerta e meta de doação, acompanha os totais e coloca o QR code do Pix na tela, sem abrir o site do LivePix a cada live.

Guia completo no site: [Como usar o LivePix no OBS](https://gbstudio.app/livepix-obs).

## Conectar

1. [Instale e ative](installation.md) o plugin.
2. Abra **Contas e conexões** no plugin e escolha **LivePix**.
3. Clique em **Conectar LivePix** e autorize na página do próprio LivePix.

A conexão usa a integração oficial do LivePix: você não cria aplicativo, não copia token e não cola link nenhum. Para desconectar, é um clique no mesmo lugar, e a autorização é revogada no LivePix.

## Doações no dock Atividades

Cada doação aparece no dock **Atividades** em poucos segundos, com o nome, o valor e a mensagem, junto com os apoios da Twitch, do YouTube, da Kick e da TikTok. O dock também mostra quanto entrou hoje e no mês.

As doações recebidas com o OBS fechado entram no histórico do dock quando você abrir o OBS. O alerta na tela aparece só com o OBS aberto.

## Alerta de doação na tela

Com a fonte de alertas na cena (dock **Controles**, **Na tela da live**, **Alertas**), cada doação vira um alerta na live, com o nome, o valor e a mensagem. No site, em [Na tela da live](https://gbstudio.app/alertas), você escolhe o texto, a imagem ou GIF, o som e cria alertas diferentes por faixa de valor.

## Meta de doação

Crie uma meta em reais que soma as doações do LivePix e, se quiser, os Super Chats do YouTube. A barra sobe sozinha a cada doação e comemora quando a meta é batida. Veja [Alertas e metas](alerts.md).

## QR code do Pix na live

O plugin gera o QR code da sua página do LivePix e mostra na tela. No dock **GB Studio | Controles**, em **Na tela da live**, clique em **QR do Pix**: a fonte entra no canto de baixo da cena. Quem assiste aponta a câmera do celular e cai direto na sua página de doação.

O QR tem três visuais, que você escolhe no site em [Na tela da live → QR do Pix](https://gbstudio.app/alertas#pix):

- **GB Studio:** cartão escuro com "Apoie com Pix", o QR e o seu endereço do LivePix.
- **Minimalista:** só o QR e o endereço, sem fundo, por cima do jogo.
- **Do seu jeito:** você escolhe o texto, as cores, a fonte, os cantos e o que aparece.

O QR fica sempre sobre fundo branco e não aceita cores claras demais, para qualquer celular conseguir ler.

## Perguntas frequentes

**Preciso copiar algum token do LivePix?** Não. A conexão é pela integração oficial: você autoriza na página do LivePix e pronto.

**O QR code muda se eu trocar de conta?** Sim. O QR aponta para a página da conta do LivePix conectada no plugin. Ao conectar outra conta, o QR passa a levar para ela.

**Posso usar o LivePix sem fazer multistream?** Sim. O LivePix funciona com uma plataforma só, ou até sem transmitir pelo plugin, só com os alertas e o QR na tela.

[Voltar ao README](../README.md)
