# Rádio CARNIÇA — Web Player

Homepage estática em arquivo único (`index.html`) para a **Rádio CARNIÇA**, com identidade visual dark/metal/blood, player HTML5 e leitura em tempo real de metadados (ID3 / Icecast2).

## Recursos
- **Arquivo único (`index.html`)**: logo embutida em base64, CSS e JS integrados.
- **ID3 / Now Playing em tempo real**: lê `/status-json.xsl` do Icecast2 (tratando campos vazios não-quotados do Icecast 2.4.4) e alterna automaticamente entre **Auto-DJ 24/7** (`/carnica-autodj`) e **Ao Vivo** (`/carnica`).
- **Compatível com Vercel (`vercel.json`)**: proxy de `/api/status` e `/stream` para evitar bloqueio de Mixed Content (HTTPS -> HTTP).

> **Nota para produção 24/7 na Vercel**: proxies serverless têm limite de tempo de conexão para streams contínuos de áudio. Se o stream cortar após alguns minutos via `/stream` na Vercel, configure HTTPS direto na VPS (subdomínio + Caddy/Nginx fazendo proxy para `127.0.0.1:8000`) e aponte `DIRECT_STREAM` no `index.html` para `https://seu-dominio/carnica`.
