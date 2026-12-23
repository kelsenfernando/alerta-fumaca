# Alerta Fumaça – Oeste do Pará

App web (instalável no celular) que mostra:

- **Qualidade do ar / fumaça** (PM2.5) agora e média de 24 h, com as faixas do IQAR (CONAMA 491/2018) e orientações de saúde.
- **Previsão de fumaça** para os próximos dias (modelo Copernicus CAMS, via Open-Meteo).
- **Focos de queimada** num raio de 150 km, no mapa (INPE – Programa Queimadas; NASA FIRMS como alternativa), com aviso dos focos que estão na direção de onde vem o vento.
- **Tempo e risco de fogo estimado** (dias sem chuva, umidade, temperatura e vento).
- Telefones de emergência, dicas de proteção e **notificação** quando o ar fica Ruim ou pior.

Cidades: Santarém, Itaituba, Altamira, Óbidos, Oriximiná, Alenquer, Monte Alegre, Juruti, Belterra, Mojuí dos Campos, Novo Progresso, Rurópolis, Trairão, Jacareacanga, Aveiro, Prainha, Uruará, Placas, Medicilândia, Curuá, Faro, Terra Santa, ou "Minha localização" (GPS).

## Endereço do app

**https://kelsenfernando.github.io/alerta-fumaca/**

(Para funcionar, o GitHub Pages precisa estar ligado em Settings → Pages → Deploy from a branch → `main` / `(root)`.)

## Como instalar no celular

- **Android (Chrome):** abra o endereço e toque em **"Instalar app"** (no topo ou no quadro de instalação). Se não aparecer, use o menu ⋮ → **"Instalar app"** ou **"Adicionar à tela inicial"**.
- **iPhone (Safari):** abra o endereço, toque em **Compartilhar** (quadrado com a seta) → **"Adicionar à Tela de Início"**.

Depois disso o Alerta Fumaça fica com ícone na tela inicial, abre em tela cheia como um aplicativo e mostra os últimos dados mesmo sem internet. Para divulgar, basta mandar o link pelo WhatsApp.

## Anúncios (Google AdSense)

O espaço de anúncio já está pronto no fim da página, longe dos alertas, e fica escondido até ser configurado. Depois que a conta do AdSense for aprovada:

1. Em `index.html`, preencha `ADSENSE_CLIENT` (ex.: `ca-pub-1234567890123456`) e `ADSENSE_SLOT` (código do bloco de anúncio "Display").
2. Crie o arquivo `ads.txt` na raiz do domínio com a linha que o AdSense mostrar (ex.: `google.com, pub-1234567890123456, DIRECT, f08c47fec0942fa0`).

A Política de Privacidade exigida pelo AdSense está em `privacidade.html`.

## Focos de queimada

O app tenta baixar o arquivo diário de focos do INPE. Se o servidor do INPE não permitir o acesso direto pelo navegador, peça uma chave grátis da NASA FIRMS em
https://firms.modaps.eosdis.nasa.gov/api/map_key/ e cole no campo "Configure a chave gratuita da NASA FIRMS" dentro do app.

## Avisos importantes

- O "risco de fogo" é uma estimativa do próprio app. O risco oficial é o do INPE.
- Os dados de satélite e de modelo podem ter atraso de algumas horas. Em emergência, ligue **193** (Bombeiros), **199** (Defesa Civil) ou **192** (SAMU).
- Para alertas oficiais por SMS da Defesa Civil, envie seu CEP para **40199**.
