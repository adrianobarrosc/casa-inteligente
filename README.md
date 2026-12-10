# Minha casa

Painel de controle da casa inteligente, com a **Sala** e o **Quarto**. Sozinho, ele funciona em modo **simulado**: os botões mudam a tela, mas não comandam os aparelhos. Conectado a um [Home Assistant](HOME-ASSISTANT.md), ele comanda os aparelhos de verdade.

É uma página única (`index.html`), sem build e sem dependências, que pode ser instalada como app no celular, no tablet ou no computador.

## Aparelhos

| Cômodo | Aparelho | Controlado hoje por |
| --- | --- | --- |
| Sala | Soundbar (ligada numa tomada inteligente) | Smart Life |
| Sala | TV LG (entradas: TV aberta, YouTube, Y7 e Switch, esses dois pelo HDMI) | LG ThinQ |
| Sala | Apple TV 4K (app, reproduzir/pausar e volume) | Apple Home |
| Quarto | Ar-condicionado | Controle Inteligente Positivo |
| Quarto | Extensão inteligente: abajur (lâmpada inteligente Positivo), umidificador, carregamento rápido e portas USB | Coibeu Smart |

O painel tem uma planta baixa que reage aos comandos, duas cenas (Cinema: soundbar e Apple TV 4K; Dormir: ar e abajur no brilho mínimo, luz amarelada), a atividade recente e um monitor de internet. Os ajustes ficam salvos no próprio aparelho (`localStorage`).

## Temperatura

"Sensação lá fora" é a sensação térmica atual em Cajueiro Seco, Jaboatão dos Guararapes (PE), vinda do [Open-Meteo](https://open-meteo.com/) (gratuito, sem chave) e atualizada a cada 15 minutos. A Sala usa esse mesmo valor. As coordenadas ficam na constante `WURL` do `index.html`.

## Monitor de internet

O cartão **Internet** mostra se o aparelho está conectado (e, no Android, se é Wi-Fi ou dados móveis) e mede download, upload e latência usando o servidor público de teste da Cloudflare (`speed.cloudflare.com`). O teste roda ao tocar em **Testar velocidade** e sozinho a cada 30 minutos com o painel aberto. Cada teste baixa cerca de 15 MB e envia 4 MB.

A medição é feita pelo próprio aparelho que está com o painel aberto, então um celular longe do roteador vai medir menos que a velocidade contratada. Se o navegador bloquear o teste (por exemplo, abrindo o arquivo direto do computador), o cartão mostra valores simulados e avisa "simulado".

## Abrir no computador

Basta abrir o `index.html` no navegador. Para testar o modo app e o funcionamento offline, sirva a pasta por HTTP:

```bash
python3 -m http.server 8000
# e abra http://localhost:8000
```

## Publicar com GitHub Pages

1. No repositório, vá em **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Em um ou dois minutos o painel fica em `https://adrianobarrosc.github.io/casa-inteligente/`.

Cada `git push` na `main` atualiza o site.

## Instalar nos aparelhos

- **iPhone ou iPad (Safari):** abra o endereço, toque em **Compartilhar** e depois em **Adicionar à Tela de Início**.
- **Android (Chrome):** abra o endereço, toque no menu **⋮** e depois em **Instalar app** (ou **Adicionar à tela inicial**).
- **Computador (Chrome ou Edge):** clique no ícone de instalar na barra de endereço.

O app abre em tela cheia e funciona mesmo sem internet, porque o `sw.js` guarda uma cópia no aparelho. Ao publicar uma mudança, ele busca a versão nova na próxima vez que o app abrir com internet.

## Arquivos

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | O painel inteiro: visual, planta, aparelhos, cenas e conexão com o Home Assistant |
| `HOME-ASSISTANT.md` | Guia para instalar o Home Assistant e ligar o painel a ele |
| `manifest.webmanifest` | Nome, cores e ícones do app instalado |
| `sw.js` | Cópia offline do app |
| `icons/` | Ícones do app |

## Como adaptar

No `index.html`, dentro do `<script>`:

- `DEVS` lista os aparelhos de cada cômodo (nome, tipo e app que controla).
- `DEF` é o estado inicial de cada aparelho.
- `SCENES` define as cenas e o que cada uma liga ou desliga.

## Controlar os aparelhos de verdade

Uma página estática não consegue falar direto com Smart Life, ThinQ, Coibeu ou a Apple TV. O painel usa o [Home Assistant](https://www.home-assistant.io/) como ponte: toque em **Simulação** no topo, informe o endereço do HA e um token de acesso, e escolha qual entidade do HA é cada aparelho. Os aparelhos sem entidade continuam simulados.

O passo a passo, da instalação do Home Assistant às integrações de cada aparelho, está em [HOME-ASSISTANT.md](HOME-ASSISTANT.md).
