# Criar e Configurar uma Conta de Serviço no Google Cloud para Cloud Run e Cloud SQL

## Passo 1: Criar a Conta de Serviço

Execute o seguinte comando para criar uma nova conta de serviço:

```sh
gcloud iam service-accounts create quickstart-service-account \
  --display-name="Quickstart Service Account"
```

## Passo 2: Adicionar Permissões

### Conceder o Papel Cloud SQL Client

```sh
gcloud projects add-iam-policy-binding ${GOOGLE_CLOUD_PROJECT} \
  --member="serviceAccount:quickstart-service-account@${GOOGLE_CLOUD_PROJECT}.iam.gserviceaccount.com" \
  --role="roles/cloudsql.client"
```

### Conceder o Papel Usuário da Instância do Cloud SQL

```sh
gcloud projects add-iam-policy-binding ${GOOGLE_CLOUD_PROJECT} \
  --member="serviceAccount:quickstart-service-account@${GOOGLE_CLOUD_PROJECT}.iam.gserviceaccount.com" \
  --role="roles/cloudsql.instanceUser"
```

### Conceder o Papel Gravador de Registros

```sh
gcloud projects add-iam-policy-binding ${GOOGLE_CLOUD_PROJECT} \
  --member="serviceAccount:quickstart-service-account@${GOOGLE_CLOUD_PROJECT}.iam.gserviceaccount.com" \
  --role="roles/logging.logWriter"
```

---

Agora sua conta de serviço está configurada corretamente para se conectar ao Cloud SQL a partir do Cloud Run.
