# Build and deploy your first machine learning web app

This repo was cloned from https://github.com/pycaret/deployment-heroku but with updated versions of packages.

## Build and run docker container
To build your app for local testing, run the following:
* `docker build -t <name> .`: This builds the docker container with the image name given. It uses the Dockerfile to create it.
* `docker run -p 5000:5000 -it <name>`: This runs your docker container and exposes port 5000 to acccess the app.

# Proyecto: API de Predicción de Seguros con Despliegue Automatizado

Este repositorio contiene una API de machine learning para predecir cargos de seguros médicos. La aplicación está construida con FastAPI, utiliza un modelo entrenado con PyCaret y está contenedorizada con Docker. Incluye un flujo de trabajo de CI/CD con GitHub Actions para desplegarse automáticamente en Azure Web Apps.

---

## 🚀 Descripción

El objetivo de este proyecto es demostrar un ciclo de vida de MLOps completo y simplificado. A partir de un modelo de regresión pre-entrenado, se expone un endpoint de predicción a través de una API web. Todo el entorno está encapsulado en una imagen de Docker para garantizar la portabilidad y la consistencia entre entornos.

**Funcionalidades principales:**
* **API de Predicción:** Un endpoint `/predict` que recibe datos de un paciente y devuelve una estimación de sus cargos de seguro.
* **Contenedorización:** Un `Dockerfile` para construir una imagen ligera y funcional.
* **Automatización CI/CD:** Un workflow de GitHub Actions que prueba, construye y despliega la aplicación en Azure ante cada cambio en la rama `main`.

---

## 🛠️ Tecnologías Utilizadas

* **Framework de ML:** [PyCaret](https://pycaret.org/)
* **Framework Web/API:** [FastAPI](https://fastapi.tiangolo.com/)
* **Contenedorización:** [Docker](https://www.docker.com/)
* **CI/CD:** [GitHub Actions](https://github.com/features/actions)
* **Plataforma Cloud:** [Azure Web Apps](https://azure.microsoft.com/es-es/products/app-service/web/) & [Azure Container Registry](https://azure.microsoft.com/es-es/products/container-registry/)

---

## ⚙️ Cómo Ejecutar Localmente

Sigue estos pasos para levantar el proyecto en tu máquina local.

### Prerrequisitos
* Python 3.8 o superior
* Docker

### Instalación y Ejecución

1.  **Clona el repositorio:**
    ```bash
    git clone [https://github.com/TU_USUARIO/TU_REPOSITORIO.git](https://github.com/TU_USUARIO/TU_REPOSITORIO.git)
    cd TU_REPOSITORIO
    ```

2.  **Crea un entorno virtual e instala las dependencias:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # En Windows: venv\Scripts\activate
    pip install -r requirements.txt
    ```

3.  **Ejecuta la aplicación con Uvicorn:**
    ```bash
    uvicorn main:app --host 0.0.0.0 --port 8000
    ```
    La API estará disponible en `http://localhost:8000`.

---

## 🐳 Uso con Docker

También puedes construir y ejecutar el proyecto usando Docker.

1.  **Construye la imagen de Docker:**
    ```bash
    docker build -t ml-prediction-api .
    ```

2.  **Ejecuta el contenedor:**
    ```bash
    docker run -d -p 8000:8000 --name ml-api-container ml-prediction-api
    ```
    La API estará disponible en `http://localhost:8000`. Puedes ver la documentación interactiva en `http://localhost:8000/docs`.

---

## 🌐 Endpoints de la API

### `GET /`
* **Descripción:** Endpoint de bienvenida. Devuelve un mensaje de saludo.
* **Respuesta de ejemplo:**
    ```json
    {
      "message": "Welcome to the Insurance Prediction API"
    }
    ```

### `POST /predict`
* **Descripción:** Recibe los datos de un paciente y devuelve la predicción de los cargos del seguro.
* **Cuerpo de la Petición (Request Body):**
    ```json
    {
      "age": 19,
      "sex": "female",
      "bmi": 27.9,
      "children": 0,
      "smoker": "yes",
      "region": "southwest"
    }
    ```
* **Respuesta Exitosa (200 OK):**
    ```json
    {
      "prediction": 16884.92
    }
    ```

---

### Paso 5 (Bonus): Workflow de CI/CD con GitHub Actions

Esta es la parte más avanzada. Crearemos un workflow que se active con cada `push` a la rama `main`, ejecute las pruebas, construya la imagen de Docker, la suba a Azure Container Registry (ACR) y la despliegue en una Azure Web App.

**1. Prerrequisitos en Azure:**
* **Cuenta de Azure:** Necesitas una suscripción activa.
* **Azure CLI:** Instálala en tu máquina si aún no la tienes.
* **Grupo de Recursos:** Un contenedor para todos los recursos de Azure.
* **Azure Container Registry (ACR):** Un registro privado para tus imágenes de Docker.
* **Plan de App Service:** Define la capacidad de cómputo para tu aplicación web.
* **Web App for Containers:** El servicio que ejecutará tu contenedor.

**2. Configurar Secretos en GitHub:**
Para que GitHub Actions pueda autenticarse con Azure, debes guardar tus credenciales como secretos en tu repositorio.
* Ve a tu repositorio en GitHub -> `Settings` -> `Secrets and variables` -> `Actions`.
* Crea un **Service Principal** en Azure para permitir el acceso desde GitHub:
    ```bash
    az ad sp create-for-rbac --name "GitHubActions" --role contributor --scopes /subscriptions/TU_SUBSCRIPTION_ID/resourceGroups/TU_RESOURCE_GROUP --sdk-auth
    ```
    Este comando generará un objeto JSON. Cópialo.
* Crea los siguientes secretos en GitHub:
    * `AZURE_CREDENTIALS`: Pega el JSON completo generado en el paso anterior.
    * `REGISTRY_LOGIN_SERVER`: El nombre de tu servidor de ACR (ej: `miacr.azurecr.io`).
    * `WEBAPP_NAME`: El nombre de tu Web App en Azure (ej: `mi-webapp-ml`).

**3. Crear el Archivo de Workflow:**
* En tu repositorio local, crea la siguiente estructura de carpetas y archivos: `.github/workflows/main.yml`.
* Pega el siguiente código en `main.yml`:

```yaml
# .github/workflows/main.yml

name: Build, Test, and Deploy to Azure

# Se activa en cada push a la rama main
on:
  push:
    branches: [ main ]
  workflow_dispatch: # Permite ejecutarlo manualmente

env:
  REGISTRY_NAME: ${{ secrets.REGISTRY_LOGIN_SERVER }}
  WEBAPP_NAME: ${{ secrets.WEBAPP_NAME }}
  IMAGE_NAME: ${{ secrets.WEBAPP_NAME }}/prediction-api # Nombre de la imagen

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
    # 1. Clona el repositorio
    - name: 'Checkout GitHub Action'
      uses: actions/checkout@v3

    # 2. Configura Python para ejecutar las pruebas
    - name: Set up Python 3.8
      uses: actions/setup-python@v4
      with:
        python-version: 3.8

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install pytest uvicorn httpx

    # 3. Ejecuta las pruebas de validación
    - name: Run tests with pytest
      run: pytest test_main.py

    # 4. Inicia sesión en Azure
    - name: 'Login to Azure'
      uses: azure/login@v1
      with:
        creds: ${{ secrets.AZURE_CREDENTIALS }}

    # 5. Inicia sesión en Azure Container Registry
    - name: 'Login to Azure Container Registry'
      uses: azure/docker-login@v1
      with:
        login-server: ${{ env.REGISTRY_NAME }}
        username: ${{ secrets.REGISTRY_USERNAME }} # Alternativa si no usas creds de ACR
        password: ${{ secrets.REGISTRY_PASSWORD }} # Alternativa si no usas creds de ACR
      # Nota: El login de Azure (paso 4) suele ser suficiente para autenticar con ACR si tienen los permisos correctos.
      # Si falla, puedes crear secretos específicos para el usuario y contraseña de ACR.

    # 6. Construye y publica la imagen de Docker en ACR
    - name: 'Build and push Docker image'
      run: |
        docker build . -t ${{ env.REGISTRY_NAME }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
        docker push ${{ env.REGISTRY_NAME }}/${{ env.IMAGE_NAME }}:${{ github.sha }}

    # 7. Despliega la imagen en Azure Web App
    - name: 'Deploy to Azure Web App'
      uses: azure/webapps-deploy@v2
      with:
        app-name: ${{ env.WEBAPP_NAME }}
        images: '${{ env.REGISTRY_NAME }}/${{ env.IMAGE_NAME }}:${{ github.sha }}'

    # 8. Cierra sesión de Azure (buena práctica)
    - name: 'Logout of Azure'
      if: always()
      run: az logout