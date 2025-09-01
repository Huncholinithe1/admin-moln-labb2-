# Azure-infrastruktur med Bicep (dev/test/prod)
**Namn:** Yousef Raoof

## Struktur
```
/src/
  main.bicep
  /modules/
    rg.bicep        # exempel, anropas ej
    storage.bicep
    appservice.bicep
/parameters/
  dev.json
  test.json
  prod.json
```
## Körning (Cloud Shell)
```bash
RG="RG-yusufraoof"

# Dev
az deployment group create --name app-dev --resource-group "$RG"   --template-file ./src/main.bicep --parameters @./parameters/dev.json   --parameters secretValue=""

# Test
az deployment group create --name app-test --resource-group "$RG"   --template-file ./src/main.bicep --parameters @./parameters/test.json   --parameters secretValue=""

# Prod
az deployment group create --name app-prod --resource-group "$RG"   --template-file ./src/main.bicep --parameters @./parameters/prod.json   --parameters secretValue=""
```

## Web App URL:er (exempel från min körning)
- Dev:  https://app-yraoof-dev-6lrx3c5x74nj2.azurewebsites.net
- Test: https://app-yraoof-test-6lrx3c5x74nj2.azurewebsites.net
- Prod: https://app-yraoof-prod-6lrx3c5x74nj2.azurewebsites.net

## Verifiering (CLI)
```bash
az deployment group show -g "$RG" -n app-dev  --query "properties.outputs.webAppUrl.value" -o tsv
az deployment group show -g "$RG" -n app-test --query "properties.outputs.webAppUrl.value" -o tsv
az deployment group show -g "$RG" -n app-prod --query "properties.outputs.webAppUrl.value" -o tsv

az resource list -g "$RG" -o table

az webapp show -g "$RG" -n app-yraoof-prod-6lrx3c5x74nj2 --query httpsOnly
az appservice plan show -g "$RG" -n plan-yraoof-prod-6lrx3c5x74nj2 --query sku.name -o tsv
```
