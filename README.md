# Historia de Usuario Infraestructura

## Descripción General

Este repositorio contiene la infraestructura para desplegar la aplicación "Historia de Usuario", un sistema compuesto por un backend API y un frontend web. El backend está desarrollado en .NET 9 e integra servicios de IA como Azure OpenAI y Anthropic para el procesamiento de historias de usuario. El frontend es una aplicación Angular 19 servida por Nginx.

La infraestructura soporta despliegues locales mediante Docker Compose y despliegues en Kubernetes utilizando Helm charts y ArgoCD para GitOps.

## Arquitectura

La aplicación sigue una arquitectura de microservicios con dos componentes principales:

- **Backend (historia-usuario-api)**: API REST desarrollada en .NET 9 que maneja la lógica de negocio, integración con IA y procesamiento de transcripciones.
- **Frontend (historia-usuario-web)**: Interfaz de usuario desarrollada en Angular 19, servida por Nginx con configuración de proxy para las llamadas a la API.

### Funcionalidades Principales

#### Backend API
- **Integración con IA**:
  - Azure OpenAI para procesamiento de lenguaje natural
  - Anthropic Claude para generación avanzada de contenido
- **Procesamiento de Transcripciones**:
  - Directorio de entrada configurable para archivos de audio/texto
  - Directorio de salida para resultados procesados
  - Persistencia opcional de archivos de salida
- **Health Checks**: Endpoint `/health` para monitoreo de estado
- **Configuración Segura**: Manejo de secretos para claves de API

#### Frontend Web
- **Interfaz Angular 19**: Aplicación de una sola página (SPA)
- **Proxy de API**: Configuración automática de proxy para rutas `/api/` hacia el backend
- **Servidor Nginx**: Optimizado para servir contenido estático y manejar proxies
- **Ingress**: Configuración opcional para exposición externa con dominio personalizado

## Despliegue Local (Docker Compose)

### Prerrequisitos
- Docker y Docker Compose instalados
- Variables de entorno configuradas (ver sección de configuración)

### Pasos de Despliegue
1. Clona el repositorio
2. Configura las variables de entorno en un archivo `.env`:
   ```
   AZURE_DEPLOYMENT_NAME=tu-deployment
   AZURE_ENDPOINT=https://tu-endpoint.openai.azure.com/
   AZURE_API_KEY=tu-api-key
   ANTHROPIC_API_KEY=tu-anthropic-key
   ANTHROPIC_MODEL_ID=claude-3-5-sonnet-20240620
   INPUT_DIRECTORY=Inputs
   OUTPUT_DIRECTORY=Outputs
   ```
3. Ejecuta `docker-compose up -d`
4. Accede a la aplicación en `http://localhost` (frontend) y `http://localhost:8080` (API)

### Servicios
- **backend**: historia-usuario-api en puerto 8080
- **frontend**: historia-usuario-web en puerto 80
- **Volúmenes**: backend-outputs para persistencia de archivos procesados

## Despliegue en Kubernetes (Helm + ArgoCD)

### Prerrequisitos
- Cluster Kubernetes
- ArgoCD instalado
- Helm 3
- NGINX Ingress Controller (opcional para ingress)

### Estructura de Charts
```
charts/
├── historia-usuario-api/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       ├── secret.yaml
│       └── service.yaml
└── historia-usuario-web/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── configmap.yaml
        ├── deployment.yaml
        ├── ingress.yaml
        └── service.yaml
```

### Despliegue con ArgoCD
1. Aplica las aplicaciones ArgoCD:
   ```bash
   kubectl apply -f argo-apps/historia-api.yaml
   kubectl apply -f argo-apps/historia-web.yaml
   ```
2. Las aplicaciones se sincronizarán automáticamente desde el repositorio Git.

### Configuración de Charts

#### historia-usuario-api
**Valores principales:**
- `replicaCount`: Número de réplicas (default: 1)
- `image`: Configuración de imagen Docker
- `azureOpenAI`: Credenciales de Azure OpenAI
- `anthropic`: Credenciales de Anthropic
- `transcriptionSettings`: Directorios de entrada/salida
- `persistence`: Configuración de almacenamiento persistente

**Recursos:**
- Requests: 512Mi RAM, 250m CPU
- Limits: 1Gi RAM, 500m CPU

#### historia-usuario-web
**Valores principales:**
- `replicaCount`: Número de réplicas (default: 1)
- `image`: Configuración de imagen Docker
- `backendService`: Referencia al servicio del backend
- `ingress`: Configuración de ingress (host, TLS)

**Recursos:**
- Requests: 128Mi RAM, 100m CPU
- Limits: 256Mi RAM, 200m CPU

### Configuración de Secrets
Los secretos para las claves de API deben configurarse de forma segura:
- En ArgoCD: Usar la interfaz web o SealedSecrets
- En Helm: Proporcionar valores en `values.yaml` o usar `--set`

## Configuración

### Variables de Entorno (Backend)
- `AzureOpenAI__DeploymentName`: Nombre del deployment de Azure OpenAI
- `AzureOpenAI__Endpoint`: Endpoint de Azure OpenAI
- `AzureOpenAI__ApiKey`: Clave de API de Azure OpenAI
- `Anthropic__ApiKey`: Clave de API de Anthropic
- `Anthropic__ModelId`: ID del modelo de Anthropic (default: claude-3-5-sonnet-20240620)
- `TranscriptionSettings__InputDirectory`: Directorio de entrada (default: Inputs)
- `TranscriptionSettings__OutputDirectory`: Directorio de salida (default: Outputs)

### Ingress
Para exposición externa, configura:
- `ingress.host`: Dominio personalizado
- `ingress.className`: Clase del ingress controller (default: nginx)
- `ingress.tls`: Habilitar TLS si es necesario

## Monitoreo y Salud

### Health Checks
- Backend: HTTP GET en `/health` puerto 8080
- Frontend: HTTP GET en `/` puerto 80

### Logs
Los logs de la aplicación están disponibles en los pods de Kubernetes o contenedores Docker.

## Desarrollo

### Estructura del Proyecto
```
.
├── docker-compose.yml          # Configuración local
├── argo-apps/                  # Aplicaciones ArgoCD
│   ├── historia-api.yaml
│   └── historia-web.yaml
└── charts/                     # Charts Helm
    ├── historia-usuario-api/
    └── historia-usuario-web/
```

### Versiones
- .NET 9 para backend
- Angular 19 para frontend
- Nginx para servidor web
- Kubernetes 1.19+ para despliegue
- Helm 3 para gestión de paquetes
