<div align="center">

<a href="https://gbstudio.app">
  <img src="assets/branding/banner-github.png" alt="GB Studio: plugin para OBS Studio feito para streamers" width="100%">
</a>

# GB Studio

**Plugin para OBS Studio feito para streamers e criadores de conteúdo.**<br>
Transmita na Twitch, no YouTube, na Kick e na TikTok ao mesmo tempo, com chat unificado, alertas, metas, clipes e live vertical, tudo dentro do OBS.

[Site oficial](https://gbstudio.app) · [Documentação](docs/introduction.md) · [Novidades](CHANGELOG.md) · [Comunidade no Discord](https://discord.gg/epSuB8X3yV)

</div>

---

## O que é

O GB Studio é um plugin para o OBS Studio, no Windows, que reúne em docks do próprio OBS o que quem transmite em várias plataformas costuma montar com várias ferramentas: as saídas de transmissão, o chat de todas as plataformas, os alertas e as metas na tela, os clipes e a tela vertical para a TikTok.

Ele é um produto comercial, vendido por assinatura, com documentação e suporte em português do Brasil.

> **Não confunda:** este GB Studio é um plugin para OBS Studio. O GB Studio usado para criar jogos de Game Boy (gbstudio.dev) é outro produto.

<div align="center">
  <img src="assets/illustrations/visao-geral.png" alt="Ilustração: uma transmissão no OBS Studio, com uma saída para cada plataforma" width="100%">
</div>

## O problema que ele resolve

Transmitir em várias plataformas costuma significar juntar peças que não conversam entre si:

- um serviço de retransmissão ou várias saídas configuradas à mão, uma por plataforma;
- várias abas de chat abertas, e mensagens perdidas em alguma delas;
- alertas e metas que pedem conta em outro site e links colados no OBS;
- título e categoria para atualizar em cada plataforma, a cada live.

O GB Studio coloca tudo isso dentro do OBS, com uma configuração só, e deixa o ajuste fino do que o público vê em um editor no site.

## Para quem é

- **Streamers e criadores de conteúdo** que transmitem, ou querem transmitir, em mais de uma plataforma.
- Quem quer fazer **live vertical para a TikTok** sem abrir mão da imagem horizontal nas outras.
- Quem recebe apoio por **Pix pelo LivePix** e quer alertas, metas e QR code na tela.
- Quem também **grava vídeos** e quer o OBS ajustado para isso, com cenas prontas.

## Principais funcionalidades

| Funcionalidade | O que faz | Documentação |
|---|---|---|
| **Multitransmissão** | Uma saída para cada plataforma, com qualidade ajustada à sua internet e botão para iniciar todas de uma vez | [Multistream](docs/multistream.md) |
| **Chat unificado** | Mensagens da Twitch, do YouTube, da Kick e da TikTok numa lista só, com resposta para todas ou para uma plataforma | [Chat unificado](docs/unified-chat.md) |
| **Feed de atividades** | Seguidores, inscrições, apoios e doações em tempo real, com as últimas atividades salvas | [Alertas e metas](docs/alerts.md) |
| **Alertas e metas na tela** | Alertas, barras de meta, chat na tela e contador de espectadores, configurados no site e postos na cena com um clique | [Alertas e metas](docs/alerts.md) |
| **LivePix e QR code do Pix** | Doações no feed, alerta e meta na tela e QR code da sua página de doação | [LivePix](docs/livepix.md) |
| **TikTok Vertical** | Uma tela 9:16 própria para a TikTok, com modelos prontos de câmera e jogo | [Live vertical](docs/vertical-streaming.md) |
| **Clipes** | Uma tecla salva a jogada com o que veio antes e depois, na horizontal, na vertical ou nas duas | [Clipes](docs/clips.md) |
| **Informações da live** | Título e categoria definidos uma vez e enviados para as plataformas | [Multistream](docs/multistream.md) |
| **GB Jukebox** | Quem assiste escolhe uma música do YouTube e paga por Pix no seu LivePix; quem paga mais toca antes | [Introdução](docs/introduction.md) |
| **Gravação e cenas prontas** | Modos "Fazer live" e "Gravar vídeos" e cenas prontas para começar | [Introdução](docs/introduction.md) |

## Plataformas compatíveis

| Plataforma | Transmissão | Chat | Atividades e alertas |
|---|:---:|:---:|:---:|
| Twitch | Sim | Sim | Sim |
| YouTube | Sim | Sim | Sim |
| Kick | Sim | Sim | Sim |
| TikTok | Sim¹ | Sim | Sim |

Doações pelo **LivePix** também entram no feed, nos alertas e nas metas.

¹ Na TikTok, a entrada pela conta não é uma integração oficial da TikTok e pode mudar ou ser restringida por ela. Quem tem a chave de transmissão do Produtor de LIVE também pode usá-la. Os eventos disponíveis em cada plataforma dependem do que ela informa.

## Requisitos

- **Windows** 64 bits.
- **OBS Studio 31.1** ou superior.
- **Assinatura ativa** (ou período de teste concedido pelo GB Studio).
- Contas nas plataformas em que você transmite. O LivePix é opcional.
- Internet com **envio (upload)** suficiente para a soma das saídas que você ligar.

Mais detalhes em [Requisitos](docs/requirements.md).

## A interface

O GB Studio adiciona ao OBS docks nativos, que você posiciona onde quiser:

| Dock | Para que serve |
|---|---|
| **Controles** | Saídas de cada plataforma, gravação, controles do OBS e os quadrados "Na tela da live" |
| **Multi Chat** | O chat de todas as plataformas, em um lugar só |
| **Atividades** | Seguidores, inscrições, apoios e doações em tempo real |
| **Informações da live** | Título e categoria para as plataformas |
| **TikTok Vertical** | A versão em pé da sua live |
| **Clipes** | Os clipes da live, com tecla de atalho |
| **Jukebox** | Os pedidos de música pagos por Pix |

Uma demonstração ilustrada da interface está em [gbstudio.app](https://gbstudio.app).

## Como começar

1. Escolha um plano em [gbstudio.app](https://gbstudio.app/#planos) e entre com Discord ou Google.
2. Baixe o instalador no seu painel e execute com o OBS fechado.
3. No OBS, ative os docks do GB Studio no menu **Docks** e ative o plugin com a sua conta.
4. Conecte suas contas em **Contas e conexões** e comece a transmitir.

Passo a passo completo em [Instalação](docs/installation.md). Há também 1 mês de acesso pelo programa de Boost no servidor do Discord, conforme as regras do programa.

## Documentação

| | |
|---|---|
| [Introdução](docs/introduction.md) | O que é o GB Studio e como as partes se encaixam |
| [Requisitos](docs/requirements.md) | Sistema, OBS, conta e internet |
| [Instalação](docs/installation.md) | Instalar, ativar e atualizar |
| [Multistream](docs/multistream.md) | Saídas, qualidade e informações da live |
| [Chat unificado](docs/unified-chat.md) | Ler e responder o chat de todas as plataformas |
| [Alertas e metas](docs/alerts.md) | Alertas, metas, chat e contador na tela |
| [LivePix](docs/livepix.md) | Doações, alerta, meta e QR code do Pix |
| [Live vertical](docs/vertical-streaming.md) | A tela 9:16 para a TikTok |
| [Clipes](docs/clips.md) | Clipes horizontais e verticais |
| [Solução de problemas](docs/troubleshooting.md) | Dúvidas e problemas comuns |

Os guias completos também estão no site: [multistream no OBS](https://gbstudio.app/multistream-obs), [chat unificado](https://gbstudio.app/chat-unificado-obs), [alertas e metas](https://gbstudio.app/alertas-obs), [LivePix](https://gbstudio.app/livepix-obs), [live vertical no TikTok](https://gbstudio.app/live-vertical-tiktok-obs) e [clipes](https://gbstudio.app/clipes-obs).

## Suporte e comunidade

- **Discord:** [entre na comunidade](https://discord.gg/epSuB8X3yV) para tirar dúvidas, acompanhar novidades e falar com a equipe.
- **E-mail:** [contato@gbstudio.app](mailto:contato@gbstudio.app)
- **Redes sociais (@gbstudioapp):** [YouTube](https://www.youtube.com/@gbstudioapp) · [Instagram](https://www.instagram.com/gbstudioapp/) · [TikTok](https://www.tiktok.com/@gbstudioapp) · [Threads](https://www.threads.com/@gbstudioapp) · [Facebook](https://www.facebook.com/gbstudioapp)
- **Novidades das versões:** [CHANGELOG](CHANGELOG.md) · **Direção do produto:** [ROADMAP](ROADMAP.md)
- **Segurança:** veja [SECURITY.md](SECURITY.md) para reportar uma vulnerabilidade.

## Licença e uso

O GB Studio é um produto **comercial**, oferecido por assinatura. As condições de uso do plugin e do serviço estão nos [Termos de Serviço](https://gbstudio.app/termos) (a licença do plugin está descrita na seção 8), e a [Política de Privacidade](https://gbstudio.app/privacidade) explica como os dados são tratados.

Este repositório reúne apenas **apresentação e documentação**: ele **não contém o código-fonte** do plugin nem de outros componentes do serviço. Textos, imagens, logo e identidade visual são do GB Studio e **todos os direitos estão reservados**; leia o [LICENSE](LICENSE).

## Marcas

OBS Studio, Twitch, YouTube, Kick, TikTok e LivePix são marcas de seus respectivos titulares, citadas apenas para indicar compatibilidade. O GB Studio é um produto independente e **não é afiliado, patrocinado nem endossado** por eles.

<div align="center">
  <sub>© 2026 GB Studio · <a href="https://gbstudio.app">gbstudio.app</a></sub>
</div>
