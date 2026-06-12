# Azure App Service – Node.js 24 Runtime Ayarı

Aşağıdaki Azure CLI komutlarını App Service oluşturulduktan sonra **bir kez** çalıştır.

## Gereksinimler
- Azure CLI kurulu: `az version`
- Login: `az login`

## App Service Node 24 Ayarı

```bash
# Değişkenleri kendi değerlerinle değiştir
RESOURCE_GROUP="rg-callcenter"
APP_NAME="callcenter-api"        # ya da web/mobil app adın
LOCATION="westeurope"

# App Service Plan (Linux, B1 = geliştirme için yeterli)
az appservice plan create \
  --name "${APP_NAME}-plan" \
  --resource-group "$RESOURCE_GROUP" \
  --sku B1 \
  --is-linux \
  --location "$LOCATION"

# Web App – Node 24 LTS runtime
az webapp create \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --plan "${APP_NAME}-plan" \
  --runtime "NODE:24-lts"

# Node sürümünü doğrula
az webapp config show \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query linuxFxVersion
# Beklenen çıktı: "NODE|24-lts"
```

## Deployment Center – GitHub Actions bağlantısı

Azure Portal → App Service → Deployment Center → GitHub → repo seç → Save

Azure, `.github/workflows/` altına otomatik bir workflow ekler;
ya da mevcut `env-setup.yml` üzerine deploy adımlarını ekleyebilirsin.
