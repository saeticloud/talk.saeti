# 🚀 Deploy Chatwoot Customizado no EasyPanel

## **1. 📁 Estrutura de Arquivos Necessários**

Crie uma pasta para seu projeto customizado:

```bash
mkdir chatwoot-custom
cd chatwoot-custom
```

### **Arquivo: docker-compose.yml**
```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: chatwoot-app
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - RAILS_ENV=production
      - NODE_ENV=production
      - INSTALLATION_ENV=docker
      - SECRET_KEY_BASE=${SECRET_KEY_BASE}
      - FRONTEND_URL=${FRONTEND_URL}
      - DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}
      - REDIS_URL=redis://redis:6379
      - REDIS_PASSWORD=${REDIS_PASSWORD}
      - MAILER_SENDER_EMAIL=${MAILER_SENDER_EMAIL}
      - SMTP_ADDRESS=${SMTP_ADDRESS}
      - SMTP_USERNAME=${SMTP_USERNAME}
      - SMTP_PASSWORD=${SMTP_PASSWORD}
      - SMTP_PORT=${SMTP_PORT}
      - SMTP_AUTHENTICATION=plain
      - SMTP_ENABLE_STARTTLS_AUTO=true
      - ACTIVE_STORAGE_SERVICE=local
      - RAILS_LOG_TO_STDOUT=true
      # Configurações de Branding Customizadas
      - BRAND_NAME=${CUSTOM_BRAND_NAME:-"Seu Chat"}
      - LOGO_THUMBNAIL=${CUSTOM_LOGO_THUMBNAIL:-"/brand-assets/logo_thumbnail.svg"}
      - LOGO=${CUSTOM_LOGO:-"/brand-assets/logo.svg"}
      - LOGO_DARK=${CUSTOM_LOGO_DARK:-"/brand-assets/logo_dark.svg"}
      - BRAND_URL=${CUSTOM_BRAND_URL:-"https://seusite.com"}
      - WIDGET_BRAND_URL=${CUSTOM_WIDGET_BRAND_URL:-"https://seusite.com"}
    depends_on:
      - postgres
      - redis
    volumes:
      - storage_data:/app/storage
      - ./logs:/app/log
    entrypoint: ["docker/entrypoints/rails.sh"]
    command: ["bundle", "exec", "rails", "s", "-p", "3000", "-b", "0.0.0.0"]

  worker:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: chatwoot-worker
    restart: unless-stopped
    environment:
      - RAILS_ENV=production
      - NODE_ENV=production
      - SECRET_KEY_BASE=${SECRET_KEY_BASE}
      - DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}
      - REDIS_URL=redis://redis:6379
      - REDIS_PASSWORD=${REDIS_PASSWORD}
      - RAILS_LOG_TO_STDOUT=true
    depends_on:
      - postgres
      - redis
    volumes:
      - storage_data:/app/storage
    entrypoint: ["docker/entrypoints/rails.sh"]
    command: ["bundle", "exec", "sidekiq", "-C", "config/sidekiq.yml"]

  postgres:
    image: pgvector/pgvector:pg16
    container_name: chatwoot-postgres
    restart: unless-stopped
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 30s
      timeout: 10s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: chatwoot-redis
    restart: unless-stopped
    command: ["sh", "-c", "redis-server --requirepass \"$REDIS_PASSWORD\""]
    environment:
      - REDIS_PASSWORD=${REDIS_PASSWORD}
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 30s
      timeout: 10s
      retries: 5

volumes:
  postgres_data:
  redis_data:
  storage_data:
```

### **Arquivo: Dockerfile**
```dockerfile
# Use a imagem base do Chatwoot
FROM chatwoot/chatwoot:latest

# Definir diretório de trabalho
WORKDIR /app

# Copiar suas modificações customizadas
COPY ./customizations/ /app/

# Copiar logos customizados
COPY ./brand-assets/ /app/public/brand-assets/

# Copiar configurações de tema customizadas
COPY ./theme/ /app/theme/

# Copiar configurações do Tailwind customizadas
COPY ./tailwind.config.js /app/tailwind.config.js

# Definir permissões
RUN chmod +x docker/entrypoints/rails.sh

# Recompilar assets com suas modificações
RUN if [ "$RAILS_ENV" = "production" ]; then \
  SECRET_KEY_BASE=precompile_placeholder RAILS_LOG_TO_STDOUT=enabled bundle exec rake assets:precompile; \
  fi

# Expor porta
EXPOSE 3000
```

### **Arquivo: .env**
```env
# === CONFIGURAÇÕES BÁSICAS ===
SECRET_KEY_BASE=sua_chave_secreta_muito_longa_e_segura_aqui_pelo_menos_64_caracteres
FRONTEND_URL=https://seudominio.com
RAILS_ENV=production
NODE_ENV=production

# === BANCO DE DADOS ===
POSTGRES_DB=chatwoot_production
POSTGRES_USER=chatwoot
POSTGRES_PASSWORD=senha_super_segura_postgres

# === REDIS ===
REDIS_PASSWORD=senha_super_segura_redis

# === EMAIL CONFIGURAÇÃO ===
MAILER_SENDER_EMAIL=noreply@seudominio.com
SMTP_ADDRESS=smtp.gmail.com
SMTP_USERNAME=seu_email@gmail.com
SMTP_PASSWORD=sua_senha_app_gmail
SMTP_PORT=587

# === BRANDING CUSTOMIZADO ===
CUSTOM_BRAND_NAME=Seu Chat Personalizado
CUSTOM_BRAND_URL=https://seusite.com
CUSTOM_WIDGET_BRAND_URL=https://seusite.com
CUSTOM_LOGO=/brand-assets/logo.svg
CUSTOM_LOGO_DARK=/brand-assets/logo_dark.svg
CUSTOM_LOGO_THUMBNAIL=/brand-assets/logo_thumbnail.svg

# === STORAGE ===
ACTIVE_STORAGE_SERVICE=local

# === LOGS ===
RAILS_LOG_TO_STDOUT=true
LOG_LEVEL=info
```

## **2. 🎨 Estrutura de Customizações**

Crie as seguintes pastas e arquivos:

```
chatwoot-custom/
├── docker-compose.yml
├── Dockerfile
├── .env
├── customizations/           # Suas modificações de código
│   ├── app/
│   │   └── javascript/
│   │       └── dashboard/
│   └── config/
├── brand-assets/            # Seus logos customizados
│   ├── logo.svg
│   ├── logo_dark.svg
│   └── logo_thumbnail.svg
├── theme/                   # Suas cores customizadas
│   └── colors.js
└── tailwind.config.js       # Configurações do Tailwind
```

### **Exemplo: theme/colors.js (Cores Customizadas)**
```javascript
const { colors: radixColors } = require('@radix-ui/colors');

export const colors = {
  // Sua paleta de cores personalizada
  woot: {
    25: '#f0f9ff',    // Azul muito claro
    50: '#e0f2fe',    // Azul claro
    100: '#bae6fd',   // Azul médio claro
    200: '#7dd3fc',   // Azul médio
    300: '#38bdf8',   // Azul
    400: '#0ea5e9',   // Azul escuro
    500: '#0284c7',   // Azul principal (SUA COR PRINCIPAL)
    600: '#0369a1',   // Azul mais escuro
    700: '#075985',   // Azul muito escuro
    800: '#0c4a6e',   // Azul escuríssimo
    900: '#082f49',   // Azul quase preto
  },
  
  // Manter outras cores do sistema
  ...radixColors,
  
  n: {
    brand: '#0284c7', // SUA COR DE MARCA PRINCIPAL
    // ... resto das configurações
  }
};
```

## **3. 🚀 Deploy no EasyPanel**

### **Opção A: Via Interface Web do EasyPanel**

1. **Acesse o EasyPanel**
   ```
   https://seu-servidor.com:3000
   ```

2. **Criar Novo Projeto**
   - Clique em "New Project"
   - Nome: `chatwoot-custom`
   - Tipo: `Docker Compose`

3. **Upload dos Arquivos**
   - Faça upload do `docker-compose.yml`
   - Configure as variáveis de ambiente
   - Adicione os volumes necessários

4. **Deploy**
   - Clique em "Deploy"
   - Aguarde o processo de build e inicialização

### **Opção B: Via CLI (Linha de Comando)**

1. **Conectar no Servidor**
   ```bash
   ssh usuario@seu-servidor.com
   ```

2. **Navegar para Diretório do EasyPanel**
   ```bash
   cd /opt/easypanel/projects
   mkdir chatwoot-custom
   cd chatwoot-custom
   ```

3. **Transferir Arquivos**
   ```bash
   # Via SCP
   scp -r ./chatwoot-custom/* usuario@servidor:/opt/easypanel/projects/chatwoot-custom/
   
   # Ou via Git (se você subiu para um repositório)
   git clone https://github.com/seuusuario/chatwoot-custom.git .
   ```

4. **Executar Deploy**
   ```bash
   # Gerar chave secreta
   export SECRET_KEY_BASE=$(openssl rand -hex 64)
   
   # Fazer build das imagens
   docker-compose build
   
   # Inicializar banco de dados
   docker-compose run --rm app bundle exec rails db:chatwoot_prepare
   
   # Subir os serviços
   docker-compose up -d
   ```

## **4. 🔧 Configuração Pós-Deploy**

### **Configurar Nginx Reverse Proxy**

Crie arquivo `/etc/nginx/sites-available/chatwoot`:

```nginx
server {
    listen 80;
    server_name seudominio.com;
    
    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name seudominio.com;
    
    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/seudominio.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/seudominio.com/privkey.pem;
    
    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    
    # Chatwoot specific
    underscores_in_headers on;
    client_max_body_size 100M;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_redirect off;
        proxy_read_timeout 36000s;
    }
}
```

Ativar o site:
```bash
sudo ln -s /etc/nginx/sites-available/chatwoot /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### **Configurar SSL com Let's Encrypt**
```bash
sudo certbot --nginx -d seudominio.com
```

## **5. 📊 Monitoramento e Logs**

### **Visualizar Logs**
```bash
# Logs da aplicação
docker-compose logs -f app

# Logs do worker
docker-compose logs -f worker

# Logs do banco
docker-compose logs -f postgres
```

### **Comandos Úteis**
```bash
# Reiniciar serviços
docker-compose restart

# Atualizar aplicação
docker-compose pull
docker-compose up -d

# Backup do banco
docker-compose exec postgres pg_dump -U chatwoot chatwoot_production > backup.sql

# Restaurar banco
docker-compose exec -T postgres psql -U chatwoot chatwoot_production < backup.sql

# Console Rails
docker-compose exec app bundle exec rails c

# Executar migrações
docker-compose exec app bundle exec rails db:migrate
```

## **6. 🔄 Processo de Atualização**

Quando você fizer novas modificações:

1. **Atualizar Código**
   ```bash
   # Rebuild da imagem
   docker-compose build app worker
   
   # Restart dos serviços
   docker-compose up -d
   ```

2. **Se Houver Mudanças no Banco**
   ```bash
   docker-compose exec app bundle exec rails db:migrate
   ```

## **7. ⚡ Otimizações de Performance**

### **Configurações de Produção no .env**
```env
# Performance
RAILS_MAX_THREADS=5
WEB_CONCURRENCY=2
MALLOC_ARENA_MAX=2

# Cache
REDIS_CACHE_URL=redis://redis:6379/1

# Assets
RAILS_SERVE_STATIC_FILES=true
```

### **Configurar Cache Redis**
Adicione ao docker-compose.yml:
```yaml
  redis-cache:
    image: redis:7-alpine
    container_name: chatwoot-redis-cache
    restart: unless-stopped
    command: ["redis-server", "--maxmemory", "256mb", "--maxmemory-policy", "allkeys-lru"]
    volumes:
      - redis_cache_data:/data
```

## **8. 🛡️ Segurança**

### **Firewall**
```bash
# Permitir apenas portas necessárias
sudo ufw allow 22    # SSH
sudo ufw allow 80    # HTTP
sudo ufw allow 443   # HTTPS
sudo ufw enable
```

### **Backup Automatizado**
Crie script de backup `/opt/backup-chatwoot.sh`:
```bash
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/opt/backups/chatwoot"

mkdir -p $BACKUP_DIR

# Backup banco de dados
docker-compose exec -T postgres pg_dump -U chatwoot chatwoot_production > $BACKUP_DIR/db_$DATE.sql

# Backup arquivos
tar -czf $BACKUP_DIR/storage_$DATE.tar.gz -C /opt/easypanel/projects/chatwoot-custom/storage .

# Manter apenas últimos 7 backups
find $BACKUP_DIR -type f -mtime +7 -delete

echo "Backup completed: $DATE"
```

Adicionar ao crontab:
```bash
sudo crontab -e
# Adicionar linha:
0 2 * * * /opt/backup-chatwoot.sh
```

## **9. 🚨 Troubleshooting**

### **Problemas Comuns**

1. **Erro de Permissão**
   ```bash
   sudo chown -R 1000:1000 storage/
   ```

2. **Assets não Carregam**
   ```bash
   docker-compose exec app bundle exec rails assets:precompile
   ```

3. **Banco não Conecta**
   ```bash
   docker-compose exec postgres pg_isready -U chatwoot
   ```

4. **Redis não Conecta**
   ```bash
   docker-compose exec redis redis-cli ping
   ```

### **Logs de Debug**
```bash
# Habilitar logs detalhados
echo "LOG_LEVEL=debug" >> .env
docker-compose restart
```

## **10. ✅ Checklist Final**

- [ ] Todas as modificações aplicadas
- [ ] Logos customizados funcionando
- [ ] Cores personalizadas ativas
- [ ] SSL configurado
- [ ] Backup automatizado
- [ ] Monitoramento ativo
- [ ] Firewall configurado
- [ ] Performance otimizada
- [ ] Logs funcionando
- [ ] Domínio apontando corretamente

---

## **🎯 Resultado Final**

Com este setup você terá:
- ✅ Chatwoot totalmente customizado
- ✅ Deploy automatizado no EasyPanel
- ✅ SSL e segurança configurada
- ✅ Backup automatizado
- ✅ Monitoramento completo
- ✅ Performance otimizada

Seu Chatwoot customizado estará rodando em `https://seudominio.com` com todas suas modificações aplicadas!