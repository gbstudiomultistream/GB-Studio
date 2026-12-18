# Live vertical

A TikTok é vista no celular, em pé, e a Twitch e o YouTube são vistos deitados. O dock **TikTok Vertical** monta uma tela 9:16 para a TikTok dentro do OBS, com a câmera e o jogo no lugar certo, enquanto as outras plataformas continuam recebendo a imagem horizontal.

Guia completo no site: [Como fazer live vertical no TikTok pelo OBS](https://gbstudio.app/live-vertical-tiktok-obs).

## Por que uma tela vertical separada

Mandar a imagem horizontal para a TikTok deixa a live pequena, com faixas pretas em cima e embaixo. Cortar o meio da tela some com a câmera ou com o placar do jogo. O jeito certo é ter uma segunda tela, em 9:16, montada só para o celular, com as mesmas fontes que você já usa no OBS.

## O que você precisa

- **OBS Studio 31.1** ou superior. Esse é o requisito do GB Studio para a tela vertical. Em versões anteriores, o plugin avisa e o resto continua funcionando.
- Conta da TikTok conectada em **Contas e conexões**, ou a chave de transmissão do Produtor de LIVE, descrita pela TikTok em [Como entrar ao vivo na TikTok](https://www.tiktok.com/live/creator-networks/en/blog/how-to-go-live-on-tiktok) (em inglês).
- Internet para duas imagens: a vertical da TikTok soma com as saídas horizontais das outras plataformas. Veja [Requisitos](requirements.md).

## Passo a passo

1. [Instale e ative](installation.md) o plugin.
2. Abra o dock **GB Studio | TikTok Vertical** pelo menu **Docks** do OBS e clique em **Criar tela vertical**.
3. Escolha um modelo pronto: **Câmera em cima**, **Câmera no canto** ou **Tela cheia**. O plugin usa as fontes que já estão na sua cena.
4. Ajuste na prévia. Arraste para mover e puxe os cantos para redimensionar. **Ctrl+Z** desfaz, **Ctrl+Y** refaz, **Delete** remove e **F2** renomeia a camada, só nesta tela.
5. Nas configurações da saída da TikTok, escolha **Vertical 9:16 · tela do TikTok**. Na próxima vez que iniciar, a TikTok recebe a imagem vertical.

## Uma versão vertical para cada cena

Cada cena do OBS ganha a sua versão vertical. Com **Seguir a cena no ar** ligado, quando você troca de cena no OBS, a TikTok troca junto para a versão vertical dela. Uma cena de "Só conversando" pode ter a câmera em tela cheia, e a de jogo, a câmera em cima e o jogo embaixo.

Gostou de uma montagem? Salve em **Meus modelos** e aplique em outras cenas com um clique. O cadeado trava uma camada no lugar, para não mover sem querer.

## Clipes verticais

A mesma tela vertical serve para os clipes: o dock **Clipes** salva o momento em 9:16, pronto para Shorts, TikTok e Reels. Veja [Clipes](clips.md).

## Perguntas frequentes

**Preciso de dois OBS abertos?** Não. A tela vertical fica no mesmo OBS, ao lado da horizontal, e usa as mesmas fontes.

**Mexer na vertical muda a horizontal?** Não. Posição, tamanho e ordem das camadas são só da tela vertical. Os filtros, como fundo verde, são da fonte e valem nas duas.

**A TikTok aceita a live pela conta?** O plugin cria a LIVE pela sua conta. Não é uma integração oficial da TikTok, e ela pode mudar ou restringir esse acesso. Com a chave do Produtor de LIVE, você usa a forma oficial.

[Voltar ao README](../README.md)
