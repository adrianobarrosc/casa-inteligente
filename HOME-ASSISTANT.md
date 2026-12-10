# Ligar o painel ao Home Assistant

O painel "Minha casa" é uma página só, sem servidor, então não fala direto com Smart Life, ThinQ, Coibeu, Positivo ou a Apple TV. O [Home Assistant](https://www.home-assistant.io/) (HA) faz essa ponte: ele fica ligado na rede de casa, conversa com todos esses aparelhos, e o painel conversa com ele.

Sem o Home Assistant, o painel continua funcionando como antes, em modo simulado.

## 1. Instalar o Home Assistant

Escolha uma destas opções (todas grátis no software):

- **Home Assistant Green**: uma caixinha pronta, vendida pela própria equipe do HA. É ligar no roteador por cabo e na tomada. É a opção mais simples.
- **Raspberry Pi 4 ou 5**, ou **um mini PC / notebook velho**: grave o Home Assistant OS seguindo o [guia oficial de instalação](https://www.home-assistant.io/installation/).

Depois de ligado, abra no navegador `http://homeassistant.local:8123` (se não abrir, use o IP do aparelho, por exemplo `http://192.168.0.50:8123`, que aparece na lista de aparelhos do roteador) e crie seu usuário.

## 2. Adicionar os aparelhos

Tudo fica em **Configurações → Dispositivos e serviços → Adicionar integração**.

| Aparelho | Integração no HA | Observações |
| --- | --- | --- |
| Tomada da soundbar (Smart Life) | **Tuya** | No app Smart Life, pegue o código de usuário em **Eu → Configurações → Conta e segurança → Código de usuário**. Digite no HA e leia o QR code com o app. |
| TV LG | **LG webOS TV** | A TV precisa estar ligada; aceite o pedido que aparece na tela. Ela controla volume e entradas. Para **ligar** a TV, ative na TV "Ligar via Wi-Fi" e crie a automação de Wake on LAN que a [página da integração](https://www.home-assistant.io/integrations/webostv/) explica. A integração **LG ThinQ** também existe e pode ligar a TV. |
| Apple TV 4K | **Apple TV** | O HA encontra a Apple TV sozinho; digite o código que aparece na TV. O volume só funciona se a Apple TV controlar o volume da TV ou da soundbar. |
| Extensão Coibeu (USB, umidificador, carregamento rápido, abajur) | **Tuya** | O app Coibeu Smart é feito sobre a plataforma Tuya, mas a integração oficial só aceita contas do **Smart Life** ou **Tuya Smart**. O caminho mais comum é remover a extensão do app Coibeu e parear de novo pelo Smart Life. |
| Lâmpada do abajur e controle do ar (Positivo) | **Tuya** | Mesmo caso: o app Positivo Casa Inteligente também é Tuya. Pareie a lâmpada e o controle no Smart Life. Existe ainda uma [integração da comunidade para a Positivo](https://github.com/rgsilva/homeassistant-positivo), instalada pelo HACS. |

**Sobre o ar-condicionado:** o controle Positivo comanda o ar por infravermelho. A integração Tuya oficial nem sempre transforma esse controle num "termostato" (entidade `climate`), que é o que o painel espera. Se isso acontecer, a integração da comunidade [Tuya Smart IR AC](https://github.com/EnzoD86/tuya-smart-ir-ac) (pelo HACS) cria essa entidade. Como é infravermelho, o HA não sabe se alguém mudou o ar pelo controle remoto comum.

Antes de passar para o painel, teste cada aparelho no próprio HA.

## 3. Criar o token de acesso

1. No HA, clique no seu nome no canto inferior esquerdo (Perfil).
2. Abra a aba **Segurança**.
3. Em **Tokens de acesso de longa duração**, clique em **Criar token**, dê o nome "Painel" e copie o texto. Ele só aparece uma vez.

Esse token dá controle total da casa. Guarde só nos seus aparelhos. Se perder um celular, apague o token nessa mesma tela.

## 4. Abrir o painel de um jeito que alcance o HA

O painel publicado no GitHub Pages abre em `https://`. Por segurança, o navegador não deixa uma página `https://` falar com um endereço `http://` como `http://homeassistant.local:8123`. Por isso há dois caminhos:

### Opção A: abrir o painel pelo próprio Home Assistant (grátis, só em casa)

1. No HA, instale o add-on **File editor** (ou **Samba share**) em **Configurações → Complementos**.
2. Crie a pasta `www/painel` dentro da pasta `config` e copie para lá `index.html`, `manifest.webmanifest`, `sw.js` e a pasta `icons`.
3. Abra `http://homeassistant.local:8123/local/painel/index.html` e instale como app (veja o README).

Assim o endereço do HA já vem preenchido. Funciona só na rede de casa. Para atualizar o painel, copie os arquivos de novo.

### Opção B: endereço https para o HA (funciona de qualquer lugar)

- **Home Assistant Cloud (Nabu Casa)**: assinatura paga que dá um endereço `https://….ui.nabu.casa` e ainda ajuda a equipe do HA. Ative em **Configurações → Home Assistant Cloud**.
- Alternativas grátis e mais técnicas: DuckDNS com Let's Encrypt, ou um túnel da Cloudflare.

Com o endereço https, o painel do GitHub Pages (`https://adrianobarrosc.github.io/casa-inteligente/`) conecta direto.

## 5. Conectar o painel

1. No topo do painel, toque em **Simulação**.
2. Preencha o **endereço do Home Assistant** e cole o **token**. Toque em **Conectar**.
3. O painel lista as entidades do HA e sugere uma para cada aparelho pelo nome. Confira e troque o que estiver errado. O que ficar em "simulado" continua só na tela.
4. Na TV LG, diga qual entrada do HA é cada botão do painel (por exemplo Y7 → `HDMI 1`, Switch → `HDMI 2`, TV aberta → `Live TV`). Na Apple TV, faça o mesmo com os apps.

Pronto: os aparelhos reais ganham a marca **HA** no painel, os botões comandam a casa e o painel acompanha mudanças feitas por outros apps ou pelo controle. A temperatura do Quarto passa a ser a medida pelo ar, se ele informar.

O endereço, o token e as escolhas ficam salvos só no aparelho onde você configurou (`localStorage`, chave `painel-casa-ha-v1`). Em cada celular ou tablet é preciso configurar uma vez. **Desconectar e voltar à simulação** apaga o endereço e o token desse aparelho.

## O que o painel manda para o HA

| No painel | Serviço do Home Assistant |
| --- | --- |
| Ligar e desligar qualquer aparelho | `homeassistant.turn_on` / `turn_off` |
| Entrada da TV, app da Apple TV | `media_player.select_source` |
| Volume | `media_player.volume_set` |
| Reproduzir / pausar | `media_player.media_play` / `media_pause` |
| Temperatura, modo e ventilação do ar | `climate.set_temperature`, `set_hvac_mode`, `set_fan_mode` |
| Brilho e cor do abajur | `light.turn_on` com `brightness_pct` e `color_temp_kelvin` (quente 2700 K, neutra 4000 K, fria 6000 K) |

Tudo passa pela [API WebSocket](https://developers.home-assistant.io/docs/api/websocket) do HA, que também avisa o painel quando um aparelho muda.
