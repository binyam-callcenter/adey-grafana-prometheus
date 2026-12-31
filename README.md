# adey-grafana-prometheus

ነፃ እና ክፍት ምንጭ (Open-Source) የራስ-አስተናጋጅ **Grafana + Prometheus + Node Exporter** የክትትል (monitoring) ውቅር ለ **`grafana.adeyapps.com.et`**።

## የተካተቱ አገልግሎቶች (Official Images)
- `grafana/grafana:latest` — ዳሽቦርድ እና እይታ (ወደ `127.0.0.1:3000` ብቻ የታሰረ)
- `prom/prometheus:latest` — የሜትሪክስ መሰብሰቢያ እና ማከማቻ (ውስጣዊ አውታረ መረብ ብቻ)
- `prom/node-exporter:latest` — የአገልጋይ CPU/RAM/Disk ሜትሪክስ (ውስጣዊ አውታረ መረብ ብቻ)

ሁሉም አገልግሎቶች ቋሚ `volumes` እና `healthcheck` አላቸው።

## አጀማመር (Setup)

1. `.env.example` ን ወደ `.env` ይቅዱና ጠንካራ የይለፍ ቃል ያስገቡ (ሚስጥራዊ ቁልፎችን ወደ Git አይላኩ)፦
   ```bash
   cp .env.example .env
   ```
2. አገልግሎቶቹን ያስነሱ፦
   ```bash
   docker compose up -d
   docker compose ps
   ```

## Reverse Proxy ማስታወሻ (`grafana.adeyapps.com.et`)

Grafana በ `127.0.0.1:3000` ላይ ብቻ ስለሚሰራ በነባር ቀጥታ ድረ-ገጾች (live sites) ላይ ሳይጋጭ በ Reverse Proxy (HTTPS) ማገናኘት ይቻላል፦

**Caddy ምሳሌ (`Caddyfile`)፦**
```caddy
grafana.adeyapps.com.et {
    reverse_proxy 127.0.0.1:3000
}
```

**Nginx ምሳሌ፦**
```nginx
server {
    listen 80;
    server_name grafana.adeyapps.com.et;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

> **ማሳሰቢያ፦** Prometheus (`9090`) እና Node Exporter (`9100`) ወደ ውጭ አልተከፈቱም፤ Grafana በውስጣዊ Docker አውታረ መረብ በኩል በቀጥታ ከ Prometheus ጋር ይገናኛል።
