# Requisitos

## Sistema

- **Windows** 64 bits.
- **OBS Studio 31** ou superior.
- A **tela vertical** (TikTok Vertical) e os **clipes verticais** pedem o **OBS Studio 31.1** ou superior. Em versões anteriores, o plugin avisa e o resto continua funcionando.

## Conta e assinatura

- Uma **assinatura ativa** ou um período de teste concedido pelo GB Studio. Sem ela, o plugin pode bloquear o uso dos recursos e o início de novas saídas. Saídas que já estejam no ar não são interrompidas.
- Login no site com **Discord ou Google**, para acompanhar a assinatura, baixar o instalador e ativar o plugin.
- A licença permite **uma instalação ativa por conta**. Para usar em outro computador, revogue o atual no painel e ative no novo.
- O plugin consulta a licença ao iniciar e periodicamente. Sem conexão, ele continua liberado por até **24 horas** desde a última verificação, sem ultrapassar o vencimento da assinatura.

## Contas nas plataformas

- Para o chat, as atividades e as informações da live, você entra com a conta de cada plataforma, direto pelo plugin. **Não é preciso criar aplicativos nem chaves de API.**
- As saídas de transmissão usam o servidor e a chave de transmissão de cada plataforma, como em qualquer multistream. O plugin busca a chave quando a conta está conectada.
- O **LivePix** é opcional e é conectado pela integração oficial dele, sem copiar chaves.
- Na **TikTok**, a entrada pela conta não é uma integração oficial da TikTok e pode mudar ou ser restringida por ela. Quem tem a chave do Produtor de LIVE também pode usá-la.

## Internet

O que importa é a velocidade de **envio (upload)**, não a de download. Quando o OBS manda a live direto para cada plataforma, cada uma recebe a sua própria cópia, e as taxas se somam.

| Plataforma | Teto usado pelo GB Studio em 1080p · 60 fps |
|---|---|
| Twitch | 6 Mbps |
| Kick | 8 Mbps |
| YouTube | 12 Mbps |
| **Total** | **26 Mbps de envio** |

Essas faixas seguem a documentação oficial: [Twitch](https://help.twitch.tv/s/article/broadcasting-guidelines), [Kick](https://help.kick.com/en/articles/7066931-how-to-stream-on-kick-com) e [YouTube](https://support.google.com/youtube/answer/2853702?hl=pt-BR). As plataformas podem mudar essas regras.

Deixe uma folga de cerca de 30% para a conexão não ficar no limite. No exemplo acima, o ideal é ter pelo menos 35 Mbps de upload estável. Essa folga é uma regra do próprio GB Studio, não uma exigência das plataformas. Com menos internet, o plugin baixa sozinho a qualidade de cada saída.

Dica: faça um teste de velocidade com cabo de rede, sem outros downloads rodando. O Wi-Fi costuma oscilar em horário de pico.

## Desempenho do computador

Cada saída e cada formato de clipe ligado usa um pouco mais da placa de vídeo durante a live. Se a transmissão engasgar, veja [Solução de problemas](troubleshooting.md).

[Voltar ao README](../README.md)
