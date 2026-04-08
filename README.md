<p align="center">
  <img src="logoHomeServer.png" alt="Home Server" width="200"/>
</p>

# Home Server — Servidor Pessoal de Produção

Guia completo para transformar uma máquina doméstica em servidor de produção, resolvendo o problema do **CGNAT** com Cloudflare Tunnel e automatizando deploys com Watchtower + GitHub Actions.

Toda a configuração é genérica e reutilizável para qualquer aplicação containerizada.

---

## Por que um servidor doméstico?

Plataformas como AWS e Oracle Cloud têm free tiers com limitações. Quando se precisa de mais recursos sem aumentar o custo, uma máquina parada em casa resolve — com controle total da infraestrutura.

| Infraestrutura | Custo/mês |
|---|---|
| AWS (EC2 + RDS) | ~$24 (~R$140) |
| Home server (energia) | ~R$55–70 |
| Domínio (.com.br) | ~R$3,30 (R$40/ano) |
| **Total home server** | **~R$60–75/mês** |

---

## Hardware e Sistema

Qualquer máquina x86-64 com pelo menos 4GB de RAM serve. Exemplos viáveis:

- PC/notebook antigo
- Mini PC (Intel NUC, etc.)
- Desktop reciclado

**Sistema operacional recomendado:** Ubuntu 24.04 LTS (instalação limpa, dedicado ao servidor)

---

## O problema do CGNAT

A maioria das operadoras residenciais no Brasil usa **CGNAT** (Carrier-Grade NAT) — vários clientes compartilham o mesmo IP público. Isso impede qualquer exposição de portas ao exterior, tornando inviável hospedar serviços acessíveis pela internet via roteador convencional.

**Solução: Cloudflare Tunnel**

O Cloudflare Tunnel cria uma conexão de saída do servidor para a rede da Cloudflare — sem abrir nenhuma porta no roteador, sem IP público, sem configuração de firewall. O tráfego externo é roteado pela Cloudflare até o servidor de forma transparente.

Benefícios adicionais:
- SSL/TLS gerenciado automaticamente pela Cloudflare
- Proteção DDoS incluída no plano gratuito
- SSH remoto pelo mesmo tunnel, sem VPN

---

## Arquitetura

```
Internet
    │
    ▼
Cloudflare (DNS + SSL + Tunnel)
    │
    ▼
cloudflared (daemon no servidor)
    │
    ▼
Nginx (reverse proxy, porta 80)
    │
    ▼
Aplicação (container Docker)
```

---

## Pré-requisitos

- Domínio registrado com DNS na Cloudflare (gratuito para gerenciar)
- Conta na Cloudflare (plano gratuito suficiente)
- Docker instalado no servidor
- GitHub Actions configurado no repositório da aplicação

---

## 1. Instalar Docker

```bash
sudo apt update && sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu noble stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER && newgrp docker
```

---

## 2. Configurar Cloudflare Tunnel

### Instalar o cloudflared

```bash
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb -o cloudflared.deb
sudo dpkg -i cloudflared.deb
```

### Criar o tunnel

```bash
# Autenticar com a conta Cloudflare (abre o browser)
cloudflared tunnel login

# Criar o tunnel (escolha um nome)
cloudflared tunnel create meu-servidor

# Rotear subdomínios para o tunnel
cloudflared tunnel route dns meu-servidor app.seudominio.com.br
cloudflared tunnel route dns meu-servidor ssh.seudominio.com.br
```

### Arquivo de configuração

Crie `/etc/cloudflared/config.yml`:

```yaml
tunnel: <TUNNEL_ID>
credentials-file: /etc/cloudflared/<TUNNEL_ID>.json

ingress:
  - hostname: app.seudominio.com.br
    service: http://localhost:80
  - hostname: ssh.seudominio.com.br
    service: ssh://localhost:22
  - service: http_status:404
```

### Instalar como serviço (inicia com o sistema)

```bash
sudo mkdir -p /etc/cloudflared
sudo cp ~/.cloudflared/config.yml /etc/cloudflared/
sudo cp ~/.cloudflared/<TUNNEL_ID>.json /etc/cloudflared/
sudo cloudflared service install
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
```

---

## 3. Estrutura de arquivos no servidor

```
~/servidor/
└── minha-app/
    ├── docker-compose.prod.yml
    ├── nginx/
    │   └── nginx.prod.conf
    └── .env                    # segredos — nunca no git
```

Clone o repositório da aplicação nesse diretório. O `.env` é criado manualmente no servidor.

---

## 4. Nginx como reverse proxy

O SSL é gerenciado pela Cloudflare — o Nginx escuta apenas HTTP na porta 80.

`nginx/nginx.prod.conf`:

```nginx
server {
    listen 80;
    server_name app.seudominio.com.br;

    location / {
        proxy_pass http://minha-app:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## 5. docker-compose.prod.yml (template)

```yaml
services:
  minha-app:
    image: seu-usuario/minha-app:${IMAGE_TAG:-latest}
    container_name: minha-app
    restart: unless-stopped
    expose:
      - "8080"
    environment:
      - VARIAVEL_1=${VARIAVEL_1}
      - VARIAVEL_2=${VARIAVEL_2}
    networks:
      - app-network

  nginx:
    image: nginx:alpine
    container_name: app-nginx
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.prod.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - minha-app
    networks:
      - app-network

  watchtower:
    image: containrrr/watchtower
    container_name: app-watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    command: --interval 30 minha-app

networks:
  app-network:
    driver: bridge
```

> `restart: unless-stopped` garante que todos os containers sobem automaticamente após queda de energia ou reboot.

---

## 6. Deploy automático com Watchtower + GitHub Actions

O **Watchtower** monitora o Docker Hub a cada 30 segundos. Quando detecta uma nova imagem, faz pull e reinicia o container automaticamente — sem acesso manual ao servidor.

### Fluxo completo

```
git push → main
    ↓
GitHub Actions (build + test + docker push)
    ↓
Docker Hub atualizado
    ↓
Watchtower detecta nova imagem (~30s)
    ↓
pull + restart automático no servidor
```

### GitHub Actions (`.github/workflows/deploy.yml`)

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Login no Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build e push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: seu-usuario/minha-app:latest
```

Configure os secrets `DOCKERHUB_USERNAME` e `DOCKERHUB_TOKEN` no repositório do GitHub.

---

## 7. Acesso SSH remoto

Via Cloudflare Tunnel — sem VPN, sem portas abertas:

```bash
# Instalar cloudflared na máquina cliente também
# Rede local
ssh usuario@192.168.x.x

# Acesso remoto (qualquer lugar)
ssh -o "ProxyCommand cloudflared access ssh --hostname ssh.seudominio.com.br" usuario@ssh.seudominio.com.br
```

Para simplificar, adicione ao `~/.ssh/config` da máquina cliente:

```
Host meu-servidor
  HostName ssh.seudominio.com.br
  User usuario
  ProxyCommand cloudflared access ssh --hostname %h
```

Depois é só `ssh meu-servidor`.

---

## 8. Subir os containers

```bash
cd ~/servidor/minha-app
docker compose -f docker-compose.prod.yml up -d
```

---

## Resiliência

| Situação | Comportamento |
|---|---|
| Queda de energia | Containers sobem automaticamente com o sistema (`restart: unless-stopped`) |
| Novo deploy | Watchtower detecta e reinicia sem intervenção |
| Falha de container | Docker reinicia automaticamente |

---

## Limitações

- Dependente da conexão residencial (uptime não garantido)
- Sem SLA — não substitui infraestrutura profissional para aplicações críticas
- Hardware com capacidade limitada comparado a instâncias cloud escaláveis
- Requer manutenção manual do hardware e do sistema operacional

---

## Referências

- [Cloudflare Tunnel — documentação oficial](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [Watchtower](https://containrrr.dev/watchtower/)
- [Docker — instalação no Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
