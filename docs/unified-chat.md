# Chat unificado

Quem transmite em várias plataformas acaba com várias abas de chat abertas e perde mensagens. O **Multi Chat** do GB Studio junta o chat da Twitch, do YouTube, da Kick e da TikTok em um dock só, dentro do OBS, onde você também responde.

Guia completo no site: [Como juntar o chat no OBS](https://gbstudio.app/chat-unificado-obs).

## Como funciona

O Multi Chat se conecta às plataformas com a sua conta e mostra todas as mensagens em ordem, em uma lista só. Cada mensagem traz a marca da plataforma de origem. O dock fica no próprio OBS, e você o posiciona onde quiser, ao lado da prévia da live. Não é preciso deixar o navegador aberto.

## Passo a passo

1. [Instale e ative](installation.md) o plugin.
2. No menu **Docks** do OBS, ative o **GB Studio | Multi Chat**.
3. Em **Contas e conexões**, entre com a sua conta da Twitch, do YouTube, da Kick e da TikTok. Não é preciso criar aplicativos nem chaves de API, e na Kick não é preciso digitar o nome do canal.
4. Leia e responda. Ao enviar, você escolhe mandar para todas as plataformas ou só para uma.

No YouTube, o chat aparece quando a live está ao vivo ou agendada com o chat ativado. O plugin acha a sua live sozinho, sem você colar o link.

## Espectadores de cada plataforma

No topo do Multi Chat, cada plataforma mostra quantos espectadores estão assistindo naquele momento. O total somado também pode aparecer na live, com a fonte de contador de espectadores (veja [Alertas e metas](alerts.md)).

## Mostrar o chat na tela da live

O mesmo chat pode aparecer para quem assiste, na própria imagem da live. No dock **GB Studio | Controles**, em **Na tela da live**, clique em **Chat**: a fonte entra na cena atual com algumas mensagens de exemplo, para você ver onde ficou.

- Só as mensagens de quem assiste vão para a tela. Os avisos do plugin ficam só no dock.
- Mensagem apagada ou pessoa banida na Twitch, na Kick ou no YouTube sai da tela também.
- Clicando de novo em **Chat**, você esconde o chat na hora, sem tirar a fonte da cena.

O visual (fundo GB Studio ou sem fundo), a fonte, o tamanho e os filtros (como esconder comandos, links, bots e palavras que você escolher) ficam no site, em [Na tela da live](https://gbstudio.app/alertas#chat).

## TikTok

Com a conta da TikTok conectada, o plugin cria a LIVE quando você inicia a saída da TikTok, e o chat dela aparece no Multi Chat junto com as outras plataformas. Você também responde a TikTok pelo Multi Chat enquanto a LIVE dela estiver no ar. Os presentes, seguidores e compartilhamentos aparecem no dock **Atividades**.

A entrada pela conta não é uma integração oficial da TikTok, e a TikTok pode mudar ou restringir esse acesso.

## Perguntas frequentes

**O chat unificado funciona sem fazer multistream?** Sim. Mesmo transmitindo em uma plataforma só, você pode usar o Multi Chat para acompanhar o chat dentro do OBS e mostrar o chat na tela.

**Consigo responder só uma plataforma?** Sim. Ao enviar, você escolhe mandar para todas ou para uma plataforma específica.

[Voltar ao README](../README.md)
