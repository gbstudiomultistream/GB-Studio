# Solução de problemas

Se o seu caso não estiver aqui, fale com a equipe no [Discord](https://discord.gg/epSuB8X3yV) ou por [contato@gbstudio.app](mailto:contato@gbstudio.app). Informe a versão do GB Studio, a versão do OBS e o que aconteceu. **Nunca envie senhas, tokens nem chaves de transmissão.**

## Instalação e docks

**Não vejo os docks do GB Studio no OBS.**
No menu **Docks** do OBS, ative os docks que começam com **GB Studio**. Se o plugin acabou de ser instalado, abra o OBS de novo.

**O OBS continua pedindo atualização mesmo depois de instalar.**
Atualize para o GB Studio 1.0.33 ou mais novo: essa versão corrigiu o local de instalação do plugin e passou a remover as cópias antigas.

**Como atualizo o plugin?**
O plugin avisa quando existe versão nova. Baixe o instalador no painel, com a assinatura ativa, e execute com o **OBS fechado**.

## Assinatura e ativação

**O plugin bloqueou os recursos ou o início de novas saídas.**
Se a assinatura expirou, foi suspensa ou cancelada, o plugin pode bloquear o uso dos recursos e o início de novas saídas. Ele **não interrompe** saídas que já estejam no ar. Confira o status no painel.

**Troquei de computador.**
A licença permite uma instalação ativa por conta. Revogue a instalação atual no painel e ative no novo computador.

**Estou sem internet.**
O plugin continua liberado por até 24 horas desde a última verificação bem-sucedida da licença, sem ultrapassar o vencimento da assinatura.

## Transmissão

**A live engasga ou a qualidade caiu.**
- Confira se o **upload** cobre a soma das saídas, com folga de cerca de 30%. Veja [Requisitos](requirements.md).
- Com pouca internet, o plugin reduz sozinho a qualidade de cada saída (por exemplo, para 720p ou 30 fps).
- Use cabo de rede e feche downloads. O Wi-Fi costuma oscilar em horário de pico.
- Cada saída e cada formato de clipe ligado usam um pouco mais da placa de vídeo. Se o computador estiver no limite, tente ligar só um formato de clipe ou transmitir para menos plataformas ao mesmo tempo.

**Uma saída caiu.**
As outras continuam. Reinicie só a que caiu.

## Chat

**O chat do YouTube não aparece.**
O chat do YouTube aparece quando a live está ao vivo ou agendada com o chat ativado. O plugin acha a sua live sozinho, sem você colar o link.

## Alertas e QR do Pix

**O alerta não aparece na tela.**
- Confira, no dock **Controles**, em **Na tela da live**, se o quadrado **Alertas** está verde (a fonte está na cena atual).
- Use **Testar no OBS** no editor do site para conferir na sua cena.
- Lembre que o alerta precisa de assinatura ativa e que as mudanças feitas no site chegam ao OBS em alguns segundos.

**Os resgates de pontos da Twitch não viram alerta.**
Na Twitch, desconecte e conecte a conta de novo para liberar os resgates.

**O QR do Pix não entra na cena.**
O QR do Pix depende do LivePix conectado. Conecte o LivePix em **Contas e conexões**. Veja [LivePix](livepix.md).

**As doações não aparecem com o OBS fechado.**
Elas entram no histórico do dock **Atividades** quando você abrir o OBS. O alerta na tela aparece só com o OBS aberto.

## Live vertical e clipes verticais

**O dock TikTok Vertical avisa que o OBS não tem tela vertical.**
A tela vertical e o clipe vertical precisam do **OBS Studio 31.1** ou superior. Atualize o OBS. Nas versões anteriores, o resto do plugin funciona normalmente.

**Aparece um aviso de que o OBS não prepara a tela vertical com uma live ou gravação no ar.**
Pare a transmissão e a gravação, ligue os clipes de novo ou reabra o OBS.

## TikTok

**A entrada pela conta da TikTok deixou de funcionar.**
Esse acesso não é uma integração oficial da TikTok, e ela pode mudar ou restringir o serviço. Se a sua conta tem a chave de transmissão do Produtor de LIVE, use o servidor e a chave, que é a forma oficial, descrita pela TikTok em [Como entrar ao vivo na TikTok](https://www.tiktok.com/live/creator-networks/en/blog/how-to-go-live-on-tiktok) (em inglês).

[Voltar ao README](../README.md)
