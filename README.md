# Alerta Fumaça – Oeste do Pará

App web (instalável no celular) que mostra:

- **Qualidade do ar / fumaça** (PM2.5) agora e média de 24 h, com as faixas do IQAR (CONAMA 491/2018) e orientações de saúde.
- **Previsão de fumaça** para os próximos dias (modelo Copernicus CAMS, via Open-Meteo).
- **Focos de queimada** num raio de 150 km, no mapa (INPE – Programa Queimadas; NASA FIRMS como alternativa), com aviso dos focos que estão na direção de onde vem o vento.
- **Tempo e risco de fogo estimado** (dias sem chuva, umidade, temperatura e vento).
- Telefones de emergência, dicas de proteção e **notificação** quando o ar fica Ruim ou pior.

Cidades: Santarém, Itaituba, Altamira, Óbidos, Oriximiná, Alenquer, Monte Alegre, Juruti, Belterra, Mojuí dos Campos, Novo Progresso, Rurópolis, Trairão, Jacareacanga, Aveiro, Prainha, Uruará, Placas, Medicilândia, Curuá, Faro, Terra Santa, ou "Minha localização" (GPS).

## Como colocar no ar (grátis, GitHub Pages)

1. Crie uma conta em github.com e um repositório novo (ex.: `alerta-fumaca`), público.
2. Envie os arquivos `index.html`, `manifest.json`, `sw.js` e `icon.svg` (botão "Add file → Upload files").
3. Em **Settings → Pages**, escolha "Deploy from a branch", branch `main`, pasta `/ (root)` e salve.
4. Em 1–2 minutos o app estará em `https://SEU-USUARIO.github.io/alerta-fumaca/`.
5. No celular, abra o link no Chrome e toque em **"Adicionar à tela inicial"**. Pronto: vira um ícone como um aplicativo.

Também funciona em Netlify ou Vercel (é só arrastar a pasta).

## Focos de queimada

O app tenta baixar o arquivo diário de focos do INPE. Se o servidor do INPE não permitir o acesso direto pelo navegador, peça uma chave grátis da NASA FIRMS em
https://firms.modaps.eosdis.nasa.gov/api/map_key/ e cole no campo "Configure a chave gratuita da NASA FIRMS" dentro do app.

## Avisos importantes

- O "risco de fogo" é uma estimativa do próprio app. O risco oficial é o do INPE.
- Os dados de satélite e de modelo podem ter atraso de algumas horas. Em emergência, ligue **193** (Bombeiros), **199** (Defesa Civil) ou **192** (SAMU).
- Para alertas oficiais por SMS da Defesa Civil, envie seu CEP para **40199**.
