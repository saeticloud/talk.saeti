# 🎨 Exemplo Prático de Customização para EasyPanel

## **📁 Estrutura de Pastas Completa**

```
chatwoot-custom/
├── docker-compose.yml
├── Dockerfile
├── .env
├── .gitignore
├── README.md
├── customizations/
│   ├── app/
│   │   ├── javascript/
│   │   │   ├── dashboard/
│   │   │   │   └── components/
│   │   │   │       └── app/
│   │   │   │           └── Sidebar.vue
│   │   │   └── shared/
│   │   │       └── components/
│   │   │           └── Branding.vue
│   │   └── views/
│   │       └── layouts/
│   │           └── vueapp.html.erb
│   ├── config/
│   │   └── locales/
│   │       └── pt-BR.yml
│   └── lib/
├── brand-assets/
│   ├── logo.svg
│   ├── logo_dark.svg
│   ├── logo_thumbnail.svg
│   ├── favicon.png
│   └── og-image.png
├── theme/
│   ├── colors.js
│   └── fonts.js
├── tailwind.config.js
└── scripts/
    ├── deploy.sh
    ├── backup.sh
    └── update.sh
```

## **🎨 Exemplo 1: Customização de Cores**

### **theme/colors.js**
```javascript
const {
  blue,
  blueDark,
  green,
  greenDark,
  slate,
  slateDark,
  red,
  redDark,
} = require('@radix-ui/colors');

export const colors = {
  // SUA PALETA PERSONALIZADA
  woot: {
    25: '#f0f9ff',   // Azul muito claro
    50: '#e0f2fe',   // Azul claro  
    75: '#bae6fd',   // Azul médio claro
    100: '#7dd3fc',  // Azul médio
    200: '#38bdf8',  // Azul
    300: '#0ea5e9',  // Azul escuro
    400: '#0284c7',  // Azul principal - SUA COR PRIMÁRIA
    500: '#0369a1',  // Azul mais escuro
    600: '#075985',  // Azul muito escuro
    700: '#0c4a6e',  // Azul escuríssimo
    800: '#082f49',  // Azul quase preto
    900: '#020617',  // Azul preto
  },

  // Cores de sucesso (verde)
  green: {
    50: '#f0fdf4',
    100: '#dcfce7',
    200: '#bbf7d0',
    300: '#86efac',
    400: '#4ade80',   // Verde principal
    500: '#22c55e',
    600: '#16a34a',
    700: '#15803d',
    800: '#166534',
    900: '#14532d',
  },

  // Cores de erro (vermelho)
  red: {
    50: '#fef2f2',
    100: '#fee2e2',
    200: '#fecaca',
    300: '#fca5a5',
    400: '#f87171',
    500: '#ef4444',   // Vermelho principal
    600: '#dc2626',
    700: '#b91c1c',
    800: '#991b1b',
    900: '#7f1d1d',
  },

  // Cores neutras customizadas
  slate: {
    25: '#fefefe',
    50: '#f8fafc',
    75: '#f1f5f9',
    100: '#e2e8f0',
    200: '#cbd5e1',
    300: '#94a3b8',
    400: '#64748b',
    500: '#475569',   // Cinza principal
    600: '#334155',
    700: '#1e293b',
    800: '#0f172a',
    900: '#020617',
  },

  // Sistema de cores novo (n.)
  n: {
    slate: {
      1: 'rgb(var(--slate-1) / <alpha-value>)',
      2: 'rgb(var(--slate-2) / <alpha-value>)',
      3: 'rgb(var(--slate-3) / <alpha-value>)',
      4: 'rgb(var(--slate-4) / <alpha-value>)',
      5: 'rgb(var(--slate-5) / <alpha-value>)',
      6: 'rgb(var(--slate-6) / <alpha-value>)',
      7: 'rgb(var(--slate-7) / <alpha-value>)',
      8: 'rgb(var(--slate-8) / <alpha-value>)',
      9: 'rgb(var(--slate-9) / <alpha-value>)',
      10: 'rgb(var(--slate-10) / <alpha-value>)',
      11: 'rgb(var(--slate-11) / <alpha-value>)',
      12: 'rgb(var(--slate-12) / <alpha-value>)',
    },

    // COR DE MARCA PRINCIPAL
    brand: '#0284c7',      // Sua cor primária
    background: 'rgb(var(--background-color) / <alpha-value>)',
    
    // Cores sólidas
    solid: {
      1: 'rgb(var(--solid-1) / <alpha-value>)',
      2: 'rgb(var(--solid-2) / <alpha-value>)',
      3: 'rgb(var(--solid-3) / <alpha-value>)',
      active: 'rgb(var(--solid-active) / <alpha-value>)',
      brand: '#0284c7',    // Repetir sua cor aqui
    },
  },
};
```

## **🖼️ Exemplo 2: Logos Customizados**

### **brand-assets/logo.svg**
```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg width="200" height="50" viewBox="0 0 200 50" xmlns="http://www.w3.org/2000/svg">
  <!-- Substitua por seu logo -->
  <rect width="200" height="50" fill="#0284c7"/>
  <text x="100" y="30" text-anchor="middle" fill="white" font-family="Arial" font-size="18" font-weight="bold">
    SEU LOGO
  </text>
</svg>
```

### **brand-assets/logo_dark.svg**
```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg width="200" height="50" viewBox="0 0 200 50" xmlns="http://www.w3.org/2000/svg">
  <!-- Versão escura do seu logo -->
  <rect width="200" height="50" fill="#ffffff"/>
  <text x="100" y="30" text-anchor="middle" fill="#0284c7" font-family="Arial" font-size="18" font-weight="bold">
    SEU LOGO
  </text>
</svg>
```

## **⚙️ Exemplo 3: Tailwind Customizado**

### **tailwind.config.js**
```javascript
const { colors } = require('./theme/colors');
const defaultTheme = require('tailwindcss/defaultTheme');

module.exports = {
  darkMode: 'class',
  content: [
    './customizations/app/javascript/**/*.vue',
    './customizations/app/javascript/**/*.js',
    './customizations/app/views/**/*.html.erb',
  ],
  theme: {
    extend: {
      // Suas cores customizadas
      colors: colors,
      
      // Fontes customizadas
      fontFamily: {
        sans: ['Inter', 'system-ui', ...defaultTheme.fontFamily.sans],
        brand: ['Montserrat', 'system-ui', ...defaultTheme.fontFamily.sans],
      },
      
      // Espaçamentos customizados
      spacing: {
        '18': '4.5rem',
        '88': '22rem',
      },
      
      // Bordas customizadas
      borderRadius: {
        'xl': '1rem',
        '2xl': '1.5rem',
        '3xl': '2rem',
      },
      
      // Sombras customizadas
      boxShadow: {
        'brand': '0 10px 25px -3px rgba(2, 132, 199, 0.1), 0 4px 6px -2px rgba(2, 132, 199, 0.05)',
        'brand-lg': '0 25px 50px -12px rgba(2, 132, 199, 0.25)',
      },
      
      // Animações customizadas
      animation: {
        'fade-in': 'fadeIn 0.5s ease-in-out',
        'slide-up': 'slideUp 0.3s ease-out',
      },
      
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideUp: {
          '0%': { transform: 'translateY(10px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
      },
    },
  },
  plugins: [
    require('@tailwindcss/typography'),
    require('@tailwindcss/forms'),
  ],
};
```

## **🎯 Exemplo 4: Componente Customizado**

### **customizations/app/javascript/shared/components/Branding.vue**
```vue
<script>
import globalConfigMixin from 'shared/mixins/globalConfigMixin';

export default {
  mixins: [globalConfigMixin],
  props: {
    disableBranding: {
      type: Boolean,
      default: false,
    },
  },
  computed: {
    brandName() {
      return this.globalConfig.brandName || 'Seu Chat';
    },
    logoThumbnail() {
      return this.globalConfig.logoThumbnail || '/brand-assets/logo_thumbnail.svg';
    },
    brandUrl() {
      return this.globalConfig.widgetBrandURL || 'https://seusite.com';
    },
  },
};
</script>

<template>
  <div
    v-if="brandName && !disableBranding"
    class="px-4 py-3 flex justify-center items-center bg-gradient-to-r from-woot-400 to-woot-500"
  >
    <a
      :href="brandUrl"
      rel="noreferrer noopener nofollow"
      target="_blank"
      class="flex items-center space-x-2 text-white hover:text-gray-200 transition-colors duration-200 no-underline"
    >
      <img
        class="w-6 h-6 rounded"
        :alt="brandName"
        :src="logoThumbnail"
      />
      <span class="text-sm font-medium">
        Powered by {{ brandName }}
      </span>
    </a>
  </div>
</template>
```

## **🌐 Exemplo 5: Tradução Customizada**

### **customizations/config/locales/pt-BR.yml**
```yaml
pt-BR:
  # Suas traduções customizadas
  POWERED_BY: "Desenvolvido por %{installationName}"
  
  # Mensagens customizadas
  messages:
    welcome: "Bem-vindo ao nosso atendimento!"
    offline: "Estamos offline no momento, mas responderemos em breve."
    
  # Labels customizados
  labels:
    chat: "Conversa"
    support: "Suporte"
    help: "Ajuda"
    
  # Botões customizados
  buttons:
    start_chat: "Iniciar Conversa"
    send_message: "Enviar Mensagem"
    close_chat: "Fechar Chat"
```

## **🚀 Scripts de Automação**

### **scripts/deploy.sh**
```bash
#!/bin/bash

# Script de deploy automatizado
set -e

echo "🚀 Iniciando deploy do Chatwoot customizado..."

# Verificar se está no diretório correto
if [ ! -f "docker-compose.yml" ]; then
    echo "❌ Erro: docker-compose.yml não encontrado!"
    exit 1
fi

# Gerar SECRET_KEY_BASE se não existir
if ! grep -q "SECRET_KEY_BASE=" .env; then
    echo "🔑 Gerando SECRET_KEY_BASE..."
    echo "SECRET_KEY_BASE=$(openssl rand -hex 64)" >> .env
fi

# Build das imagens
echo "🔨 Fazendo build das imagens..."
docker-compose build --no-cache

# Parar serviços existentes
echo "⏹️ Parando serviços existentes..."
docker-compose down

# Inicializar banco de dados
echo "🗄️ Inicializando banco de dados..."
docker-compose run --rm app bundle exec rails db:chatwoot_prepare

# Subir serviços
echo "⬆️ Subindo serviços..."
docker-compose up -d

# Aguardar serviços ficarem prontos
echo "⏳ Aguardando serviços ficarem prontos..."
sleep 30

# Verificar se está funcionando
echo "✅ Verificando se está funcionando..."
if curl -f http://localhost:3000/api > /dev/null 2>&1; then
    echo "🎉 Deploy realizado com sucesso!"
    echo "🌐 Acesse: http://localhost:3000"
else
    echo "❌ Erro: Serviço não está respondendo!"
    echo "📋 Logs:"
    docker-compose logs --tail=50
    exit 1
fi
```

### **scripts/backup.sh**
```bash
#!/bin/bash

# Script de backup automatizado
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="./backups"
mkdir -p $BACKUP_DIR

echo "💾 Iniciando backup - $DATE"

# Backup do banco de dados
echo "🗄️ Fazendo backup do banco..."
docker-compose exec -T postgres pg_dump -U chatwoot chatwoot_production > $BACKUP_DIR/db_$DATE.sql

# Backup dos arquivos de storage
echo "📁 Fazendo backup dos arquivos..."
tar -czf $BACKUP_DIR/storage_$DATE.tar.gz -C ./storage .

# Backup das configurações
echo "⚙️ Fazendo backup das configurações..."
cp .env $BACKUP_DIR/env_$DATE.backup
cp docker-compose.yml $BACKUP_DIR/docker-compose_$DATE.yml

# Limpar backups antigos (manter últimos 7)
echo "🧹 Limpando backups antigos..."
find $BACKUP_DIR -type f -mtime +7 -delete

echo "✅ Backup concluído: $BACKUP_DIR/"
ls -la $BACKUP_DIR/
```

### **scripts/update.sh**
```bash
#!/bin/bash

# Script de atualização
set -e

echo "🔄 Iniciando atualização..."

# Fazer backup antes da atualização
echo "💾 Fazendo backup..."
./scripts/backup.sh

# Parar serviços
echo "⏹️ Parando serviços..."
docker-compose down

# Rebuild das imagens
echo "🔨 Rebuilding imagens..."
docker-compose build --no-cache

# Executar migrações
echo "🗄️ Executando migrações..."
docker-compose run --rm app bundle exec rails db:migrate

# Recompilar assets
echo "🎨 Recompilando assets..."
docker-compose run --rm app bundle exec rails assets:precompile

# Subir serviços
echo "⬆️ Subindo serviços..."
docker-compose up -d

echo "✅ Atualização concluída!"
```

## **📝 Arquivo .gitignore**

### **.gitignore**
```gitignore
# Environment files
.env
.env.local
.env.production

# Docker volumes
storage/
logs/
backups/

# Node modules
node_modules/
npm-debug.log*

# OS files
.DS_Store
Thumbs.db

# IDE files
.vscode/
.idea/
*.swp
*.swo

# Temporary files
tmp/
*.tmp
*.log
```

## **📖 README.md**

### **README.md**
```markdown
# 🚀 Chatwoot Customizado

Versão personalizada do Chatwoot com branding e cores customizadas.

## 🎨 Customizações Aplicadas

- ✅ Logo e branding personalizados
- ✅ Paleta de cores customizada
- ✅ Tradução para português brasileiro
- ✅ Componentes visuais personalizados
- ✅ Configurações otimizadas para produção

## 🚀 Deploy Rápido

1. **Clonar repositório**
   ```bash
   git clone https://github.com/seuusuario/chatwoot-custom.git
   cd chatwoot-custom
   ```

2. **Configurar variáveis**
   ```bash
   cp .env.example .env
   nano .env  # Editar suas configurações
   ```

3. **Deploy**
   ```bash
   chmod +x scripts/deploy.sh
   ./scripts/deploy.sh
   ```

## 🔧 Comandos Úteis

- **Deploy**: `./scripts/deploy.sh`
- **Backup**: `./scripts/backup.sh`  
- **Atualizar**: `./scripts/update.sh`
- **Logs**: `docker-compose logs -f app`
- **Console**: `docker-compose exec app bundle exec rails c`

## 🌐 Acesso

- **Aplicação**: http://localhost:3000
- **Admin**: http://localhost:3000/super_admin
- **API**: http://localhost:3000/api

## 📞 Suporte

Para suporte, entre em contato: suporte@seusite.com
```

---

## **🎯 Como Usar Este Exemplo**

1. **Copie a estrutura** para sua pasta de projeto
2. **Personalize as cores** em `theme/colors.js`
3. **Substitua os logos** em `brand-assets/`
4. **Ajuste as traduções** em `customizations/config/locales/`
5. **Configure o .env** com suas informações
6. **Execute o deploy** com `./scripts/deploy.sh`

Este exemplo fornece uma base sólida para suas customizações no EasyPanel!