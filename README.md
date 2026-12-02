# Despliegue Automatizado en AWS S3 y CloudFront con GitHub Actions y Federación OIDC

> Proyecto práctico de **CI/CD**, **Seguridad en la Nube** y **Entrega de Contenido Global** desarrollado por **Ronald Villacorta**.

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=flat&logo=amazon-aws&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-Storage-569A31?style=flat&logo=amazons3&logoColor=white)
![CloudFront](https://img.shields.io/badge/Amazon_CloudFront-CDN-8C4FFF?style=flat&logo=amazon-aws&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=flat&logo=github-actions&logoColor=white)
![OIDC](https://img.shields.io/badge/Security-AWS_OIDC_Federation-green.svg?style=flat&logo=openid)
![Astro](https://img.shields.io/badge/Astro-Web_App-BC52EE?style=flat&logo=astro&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## Descripción del Proyecto

Este proyecto implementa un flujo completo de **Integración y Despliegue Continuo (CI/CD)** para una aplicación web estática construida con **Astro**, automatizando su compilación, publicación en **Amazon S3** e invalidación de caché en **Amazon CloudFront** mediante **GitHub Actions**.

A diferencia de implementaciones tradicionales que dependen de credenciales estáticas de larga duración (`AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY`), este proyecto adopta el estándar de seguridad empresarial recomendado por AWS y GitHub: **autenticación federada sin claves mediante OpenID Connect (OIDC)**, asumiendo un rol de IAM con permisos estrictos de mínimo privilegio.

Asimismo, el proyecto resuelve desafíos reales de ingeniería DevOps:
1. **Aislamiento de origen en S3:** Bucket 100% privado protegido con **Origin Access Control (OAC)** y política de recursos exclusiva para CloudFront.
2. **Cifrado TLS y DNS personalizado:** Certificados SSL *Wildcard* emitidos por **AWS Certificate Manager (ACM)** con validación DNS automatizada y registros **Tipo A (Alias)** en **Amazon Route 53**.
3. **Autenticación federada OIDC con Claims Inmutables:** Configuración del proveedor de identidad en IAM aplicando el estándar de seguridad de GitHub (identificadores numéricos `user_id` y `repository_id`) para prevenir ataques de *repo squatting*.
4. **Políticas IAM de Mínimo Privilegio:** Permisos granulares restringidos exclusivamente a las acciones necesarias de S3 (`ListBucket`, `PutObject`, `DeleteObject`) y CloudFront (`CreateInvalidation`).
5. **Estrategia Multi-Entorno con GitHub Environments:** Despliegue dinámico por ramas (`develop` y `production`) utilizando `github.ref_name` y variables de entorno de GitHub, con actualización de la *Trust Policy* de IAM para autorizar entornos específicos.

---

## Índice

1. [Arquitectura del Proyecto](#arquitectura-del-proyecto)
2. [Fase 1: Gestión de Dominio y Certificados SSL/TLS con ACM](#fase-1-gestión-de-dominio-y-certificados-ssltls-con-acm)
   - [1.1 Zona Alojada en Route 53](#11-zona-alojada-en-route-53)
   - [1.2 Solicitud de Certificado Wildcard en ACM](#12-solicitud-de-certificado-wildcard-en-acm)
   - [1.3 Validación Automatizada por Registros DNS](#13-validación-automatizada-por-registros-dns)
   - [1.4 Emisión Exitosa del Certificado SSL](#14-emisión-exitosa-del-certificado-ssl)
   - [1.5 Persistencia de Registros CNAME para Renovación Automática](#15-persistencia-de-registros-cname-para-renovación-automática)
3. [Fase 2: Almacenamiento Privado en S3 y Distribución CloudFront](#fase-2-almacenamiento-privado-en-s3-y-distribución-cloudfront)
   - [2.1 Creación del Bucket S3 Privado](#21-creación-del-bucket-s3-privado)
   - [2.2 Asociación de Dominio y Certificado en CloudFront](#22-asociación-de-dominio-y-certificado-en-cloudfront)
   - [2.3 Enrutamiento DNS Apex mediante Registro Tipo A (Alias)](#23-enrutamiento-dns-apex-mediante-registro-tipo-a-alias)
   - [2.4 Aislamiento del Origen con Origin Access Control (OAC)](#24-aislamiento-del-origen-con-origin-access-control-oac)
   - [2.5 Verificación de la Política de Recursos en S3](#25-verificación-de-la-política-de-recursos-en-s3)
   - [2.6 Despliegue Inicial Manual de la Aplicación](#26-despliegue-inicial-manual-de-la-aplicación)
4. [Fase 3: Autenticación Federada sin Claves (AWS OIDC + IAM)](#fase-3-autenticación-federada-sin-claves-aws-oidc--iam)
   - [3.1 Creación del Proveedor de Identidad OIDC para GitHub](#31-creación-del-proveedor-de-identidad-oidc-para-github)
   - [3.2 Creación del Rol IAM para GitHub Actions](#32-creación-del-rol-iam-para-github-actions)
   - [3.3 Verificación del Rol Creado](#33-verificación-del-rol-creado)
   - [3.4 Claims Inmutables en la Trust Policy (Prevención de Repo Squatting)](#34-claims-inmutables-en-la-trust-policy-prevención-de-repo-squatting)
   - [3.5 Ajuste de la Trust Policy con IDs Numéricos](#35-ajuste-de-la-trust-policy-con-ids-numéricos)
   - [3.6 Política de Permisos IAM de Mínimo Privilegio](#36-política-de-permisos-iam-de-mínimo-privilegio)
5. [Fase 4: Diseño del Pipeline CI/CD con GitHub Actions](#fase-4-diseño-del-pipeline-cicd-con-github-actions)
   - [4.1 Estructura Base del Workflow](#41-estructura-base-del-workflow)
   - [4.2 Diagnóstico de Error: Permisos de Token OIDC (`id-token: write`)](#42-diagnóstico-de-error-permisos-de-token-oidc-id-token-write)
   - [4.3 Ejecución Exitosa del Pipeline y Sincronización](#43-ejecución-exitosa-del-pipeline-y-sincronización)
   - [4.4 Verificación de la Aplicación Actualizada en Producción](#44-verificación-de-la-aplicación-actualizada-en-producción)
6. [Fase 5: Estrategia Multi-Entorno con Ramas y GitHub Environments](#fase-5-estrategia-multi-entorno-con-ramas-y-github-environments)
   - [5.1 Parametrización Dinámica de Environments](#51-parametrización-dinámica-de-environments)
   - [5.2 Actualización de la Trust Policy para GitHub Environments](#52-actualización-de-la-trust-policy-para-github-environments)
   - [5.3 Flujo de Pull Request hacia la Rama `develop`](#53-flujo-de-pull-request-hacia-la-rama-develop)
   - [5.4 Ejecución Exitosa del Pipeline en Entorno `develop`](#54-ejecución-exitosa-del-pipeline-en-entorno-develop)
   - [5.5 Validación del Sitio Web Desplegado](#55-validación-del-sitio-web-desplegado)
7. [Estructura del Repositorio](#estructura-del-repositorio)
8. [Decisiones Técnicas Relevantes](#decisiones-técnicas-relevantes)
9. [Problemas Encontrados y Lecciones Aprendidas (Troubleshooting)](#problemas-encontrados-y-lecciones-aprendidas-troubleshooting)
10. [Posibles Mejoras y Roadmap hacia Producción](#posibles-mejoras-y-roadmap-hacia-producción)
11. [Referencias Oficiales](#referencias-oficiales)

---

## Arquitectura del Proyecto

El siguiente diagrama ilustra la integración completa entre el flujo de **CI/CD en GitHub Actions** mediante autenticación federada **OIDC**, el almacenamiento privado en **Amazon S3** y la entrega global segura a través de **Amazon CloudFront** y **Route 53**:

```mermaid
flowchart TD
    Dev(["Desarrollador"]) -->|"git push / Pull Request<br>(develop / production)"| GH["Repositorio GitHub<br>(Aplicación Astro)"]

    subgraph CICD["GitHub Actions (CI/CD Runner)"]
        Build["Build & Test<br>npm ci && npm run build"]
        OIDC["Token JWT OIDC<br>(id-token: write)"]
    end

    subgraph IAM["AWS IAM (Zero Static Keys)"]
        Provider["OIDC Identity Provider<br>(token.actions.githubusercontent.com)"]
        Role["IAM Role: gh-action-role<br>• Trust Policy: Claims Inmutables / Environments<br>• Permissions: S3 Put/Delete + CF Invalidation"]
    end

    subgraph AWSInfra["Infraestructura de Entrega en AWS"]
        S3["Amazon S3 Bucket (Privado)<br>• Block Public Access: ENABLED<br>• Origin Access Control (OAC)"]
        CF["Amazon CloudFront CDN<br>• Certificado SSL Wildcard (ACM)<br>• Caché Global Edge Locations"]
        R53["Amazon Route 53<br>(Registro A Alias)"]
    end

    Client(["Usuarios Finales"])

    GH -->|"Dispara Workflow"| Build
    Build --> OIDC
    OIDC -->|"AssumeRoleWithWebIdentity"| Provider
    Provider --> Role
    Role -->|"aws s3 sync ./dist --delete"| S3
    Role -->|"aws cloudfront create-invalidation"| CF
    CF -->|"Acceso Privado Firmado (OAC)"| S3
    R53 -->|"Resolución DNS Apex"| CF
    Client <-->|"HTTPS (443)"| R53
```

---

## Fase 1: Gestión de Dominio y Certificados SSL/TLS con ACM

### 1.1 Zona Alojada en Route 53

El proyecto parte de una zona alojada pública (*Hosted Zone*) administrada en **Amazon Route 53** (`022660490790.realhandsonlabs.net`), desde donde se centraliza la resolución DNS y la validación criptográfica del dominio.

![Zona alojada del dominio en Amazon Route 53](imagenes/route53_dominio.png)

### 1.2 Solicitud de Certificado Wildcard en ACM

Se solicitó un certificado SSL/TLS público en **AWS Certificate Manager (ACM)** en la región `us-east-1` (requisito obligatorio para distribuciones globales de CloudFront), cubriendo tanto el dominio raíz como todos sus subdominios (`*.022660490790.realhandsonlabs.net`).

![Solicitud de certificado SSL Wildcard en ACM](imagenes/certified.png)

### 1.3 Validación Automatizada por Registros DNS

Se seleccionó el método **DNS Validation**. Al estar gestionado el dominio en Route 53 dentro de la misma cuenta, se utilizó la opción **"Create records in Route 53"** para aprovisionar automáticamente el registro `CNAME` requerido sin errores manuales.

![Validación DNS en espera y creación automática de registros CNAME](imagenes/wait_validate_certified.png)

### 1.4 Emisión Exitosa del Certificado SSL

Una vez propagado el registro DNS, ACM verificó la titularidad del dominio y cambió el estado del certificado a **Issued** (Emitido).

![Certificado SSL emitido correctamente en estado Issued](imagenes/validate_certified.png)

### 1.5 Persistencia de Registros CNAME para Renovación Automática

En Route 53 se comprueba la presencia del registro `CNAME` generado por ACM. **Este registro no debe eliminarse**, ya que AWS lo utiliza para renovar el certificado de forma automática y silenciosa cada 13 meses sin interrumpir el servicio.

![Registro CNAME de validación persistente en Route 53](imagenes/register_acm.png)

---

## Fase 2: Almacenamiento Privado en S3 y Distribución CloudFront

### 2.1 Creación del Bucket S3 Privado

Se creó el bucket en **Amazon S3** (`amzn-s3-bucket-ronald-web`) manteniendo activo el bloqueo de acceso público (**Block Public Access**). Ningún usuario puede acceder directamente a los objetos a través de la URL pública del bucket.

![Creación del bucket S3 privado con acceso público bloqueado](imagenes/s3_index.png)

### 2.2 Asociación de Dominio y Certificado en CloudFront

Se configuró la distribución de **Amazon CloudFront** asociando el dominio personalizado (*Alternate Domain Name*), el certificado SSL emitido por ACM y la redirección automática de HTTP a HTTPS.

![Configuración de dominio personalizado y certificado SSL en CloudFront](imagenes/dns_cloudfront.png)

### 2.3 Enrutamiento DNS Apex mediante Registro Tipo A (Alias)

Dado que el estándar DNS (RFC 1034) prohíbe el uso de registros `CNAME` en el vértice de una zona (*Zone Apex*), se configuró en Route 53 un **Registro Tipo A con funcionalidad Alias** apuntando directamente a la distribución de CloudFront.

![Registro Tipo A Alias en Route 53 apuntando a CloudFront](imagenes/route53_to_cloudfront.png)

### 2.4 Aislamiento del Origen con Origin Access Control (OAC)

En la configuración de origen de CloudFront se habilitó **Origin Access Control (OAC)**, el mecanismo recomendado por AWS para firmar criptográficamente las peticiones hacia S3 y restringir el acceso únicamente a la distribución CDN.

![Configuración de Origin Access Control (OAC) en CloudFront](imagenes/policy_s3.png)

### 2.5 Verificación de la Política de Recursos en S3

Se aplicó la **Bucket Policy** generada por CloudFront en los permisos del bucket S3, autorizando la acción `s3:GetObject` exclusivamente cuando el origen de la petición coincida con el ARN de la distribución (`AWS:SourceArn`).

![Política de recursos aplicada en el bucket S3](imagenes/policy_created_s3.png)

### 2.6 Despliegue Inicial Manual de la Aplicación

Antes de automatizar el flujo, se subieron manualmente los archivos compilados de la aplicación en **Astro** al bucket S3 y se validó su entrega segura a través de CloudFront con HTTPS.

![Archivos de la aplicación Astro cargados en el bucket S3](imagenes/s3_bucket_astro.png)

![Visualización inicial del sitio web servido a través de CloudFront](imagenes/web_inicial.png)

---

## Fase 3: Autenticación Federada sin Claves (AWS OIDC + IAM)

Para que **GitHub Actions** pueda subir archivos al bucket S3 e invalidar la caché de CloudFront de forma automática, el runner de GitHub necesita autenticarse contra nuestra cuenta de AWS.

La forma tradicional —y desaconsejada— consiste en generar un usuario IAM con claves estáticas (`AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY`) y guardarlas en los *Secrets* del repositorio. Sin embargo, esas claves no expiran y representan un riesgo grave si se filtran.

La alternativa segura y recomendada por AWS es la **autenticación federada mediante OpenID Connect (OIDC)**:
1. GitHub Actions solicita un **token JWT temporal** firmado criptográficamente para esa ejecución específica.
2. AWS IAM verifica ese token contra un **Proveedor de Identidad (IdP)** configurado previamente.
3. Si las condiciones de la **Trust Policy** coinciden (repositorio, rama o entorno), AWS otorga credenciales temporales mediante `sts:AssumeRoleWithWebIdentity` que expiran al terminar el job.

### 3.1 Creación del Proveedor de Identidad OIDC para GitHub

El primer paso es registrar a GitHub como un proveedor de identidad de confianza dentro de **AWS IAM**, apuntando al emisor oficial (`https://token.actions.githubusercontent.com`) con audiencia `sts.amazonaws.com`. Sin este proveedor, AWS rechazará cualquier token emitido por GitHub Actions.

### 3.2 Creación del Rol IAM para GitHub Actions

Una vez creado el proveedor OIDC, se crea el rol IAM (`gh-action-role`) que será asumido por el pipeline. Este rol actúa como puente: define **quién** puede asumirlo (*Trust Policy*) y **qué acciones** tiene permitido ejecutar en AWS (*Permissions Policy*).

![Configuración del rol IAM para GitHub Actions](imagenes/role_github.png)

### 3.3 Verificación del Rol Creado

Se confirma la creación exitosa del rol en la consola de IAM, obteniendo su ARN (`arn:aws:iam::019511185059:role/gh-action-role`) para referenciarlo posteriormente en el workflow de GitHub Actions.

![Rol IAM creado y listo para ser asumido vía OIDC](imagenes/role_github_created.png)

### 3.4 Claims Inmutables en la Trust Policy (Prevención de Repo Squatting)

A partir del **15 de julio de 2026**, los nuevos repositorios de GitHub emiten un claim `sub` con identificadores numéricos inmutables (`user_id` y `repository_id`) en lugar de depender únicamente del nombre legible del usuario o repositorio, previniendo ataques de secuestro de nombres (*repo squatting*).

![Documentación de claims OIDC inmutables en GitHub](imagenes/policy_oidc.png)

### 3.5 Ajuste de la Trust Policy con IDs Numéricos

Se inspeccionaron los metadatos del repositorio para obtener el `user_id` (`132775200`) y `repository_id` (`1480142631`) exactos, y se actualizó la **Trust Policy** del rol IAM para validar criptográficamente el claim `sub` inmutable emitido por el runner de GitHub.

> **Nota técnica:** En la condición `StringLike` de `token.actions.githubusercontent.com:sub` es necesario declarar explícitamente los patrones repetidos cubriendo tanto las ramas (`ref:refs/heads/...`) como los entornos (`environment:...`), ya que la evaluación estricta de AWS IAM requiere coincidencia exacta con el formato de claim emitido en cada contexto de ejecución.

![Actualización de la Trust Policy del rol IAM con identificadores inmutables](imagenes/change_poilicy_role_github.png)

### 3.6 Política de Permisos IAM de Mínimo Privilegio

Aplicando el principio de **mínimo privilegio**, se reemplazaron permisos amplios por una política granular que autoriza únicamente:
* Listar el bucket específico (`s3:ListBucket`).
* Subir y eliminar objetos en el bucket de despliegue (`s3:PutObject`, `s3:DeleteObject`).
* Crear invalidaciones en la distribución específica de CloudFront (`cloudfront:CreateInvalidation`).

```json
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "ListDeploymentBucket",
			"Effect": "Allow",
			"Action": [
				"s3:ListBucket"
			],
			"Resource": [
				"arn:aws:s3:::amzn-s3-bucket-ronald-web",
				"arn:aws:s3:::amzn-s3-bucket-ronald-web/*"
			]
		},
		{
			"Sid": "ManageWebsiteObjects",
			"Effect": "Allow",
			"Action": [
				"s3:PutObject",
				"s3:DeleteObject"
			],
			"Resource": [
				"arn:aws:s3:::amzn-s3-bucket-ronald-web",
				"arn:aws:s3:::amzn-s3-bucket-ronald-web/*"
			]
		},
		{
			"Sid": "InvalidateCloudFrontCache",
			"Effect": "Allow",
			"Action": [
				"cloudfront:CreateInvalidation"
			],
			"Resource": [
				"arn:aws:cloudfront::019511185059:distribution/E1FT2PMDU81T7J"
			]
		}
	]
}
```

![Política de permisos IAM de mínimo privilegio para S3 y CloudFront](imagenes/change_policy_s3_cloudfront.png)

---

## Fase 4: Diseño del Pipeline CI/CD con GitHub Actions

Con la infraestructura de entrega lista (S3 + CloudFront + Route 53) y la autenticación federada configurada (OIDC + IAM Role), se procede a construir el pipeline de despliegue automático en `.github/workflows/aws-s3-cf-deploy.yml` de forma incremental:

1. **Disparador y contexto:** El workflow se ejecuta automáticamente en cada `push` a la rama `main`, mostrando en GitHub Actions qué rama y usuario dispararon el despliegue (`github.ref_name` y `github.actor`).
2. **Preparación y Build de Astro:** El runner (`ubuntu-latest`) clona el código (`actions/checkout@v7`), configura Node.js 24 (`actions/setup-node@v7`), instala dependencias deterministas con `npm ci` y compila el sitio estático en `./dist` con `npm run build`.
3. **Autenticación OIDC en AWS:** Mediante `aws-actions/configure-aws-credentials@v6`, el runner intercambia su token JWT por credenciales temporales asumiendo `gh-action-role`.
4. **Despliegue y Purga de Caché:** Se sincroniza `./dist` hacia S3 con `aws s3 sync --delete` (subiendo cambios nuevos y eliminando archivos obsoletos) y se ejecuta `aws cloudfront create-invalidation` para que los Edge Locations sirvan la nueva versión de inmediato.

### 4.1 Estructura Base del Workflow

```yaml
name: AWS S3 and CloudFront Deployment
run-name: Despliegue en ${{ github.ref_name }} por ${{ github.actor }}

on:
  push:
    branches:
      - main

permissions:
  id-token: write   # Necesario para pedir el JWT a GitHub
  contents: read    # Necesario para hacer actions/checkout

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v7

      - name: Configure setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 24

      - name: Install dependencies
        run: npm ci

      - name: Build Project
        run: npm run build

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::019511185059:role/gh-action-role
          aws-region: us-east-1

      - name: Deploy to S3
        run: aws s3 sync ./dist s3://amzn-s3-bucket-ronald-web --delete

      - name: Invalidate CloudFront Cache
        run: aws cloudfront create-invalidation --distribution-id E1FT2PMDU81T7J --paths "/*"
```

### 4.2 Diagnóstico de Error: Permisos de Token OIDC (`id-token: write`)

En la primera ejecución del pipeline, el paso de autenticación contra AWS falló al intentar solicitar el token JWT a GitHub.

![Error en GitHub Actions por falta de permisos OIDC](imagenes/error_gh.png)

* **Causa Raíz:** Por seguridad, el `GITHUB_TOKEN` por defecto no tiene permiso para solicitar tokens OIDC.
* **Solución:** Se añadió explícitamente el bloque `permissions` a nivel del workflow:
  ```yaml
  permissions:
    id-token: write   # Necesario para solicitar el JWT OIDC a GitHub
    contents: read    # Necesario para clonar el repositorio con actions/checkout
  ```

### 4.3 Ejecución Exitosa del Pipeline y Sincronización

Tras añadir los permisos OIDC, el workflow se ejecutó de principio a fin sin errores: compiló el proyecto Astro, asumió el rol en AWS, sincronizó `./dist` con S3 e invalidó la caché de CloudFront.

![Ejecución exitosa del pipeline CI/CD en GitHub Actions](imagenes/gh_actions_succes.png)

### 4.4 Verificación de la Aplicación Actualizada en Producción

Al recargar el dominio en el navegador, se comprobó que los cambios empujados al repositorio se reflejaron automáticamente en la web servida por CloudFront.

![Aplicación web actualizada automáticamente tras el despliegue](imagenes/pag_update_succes.png)

---

## Fase 5: Estrategia Multi-Entorno con Ramas y GitHub Environments

### 5.1 Parametrización Dinámica de Environments

Para soportar múltiples entornos (`develop` y `production`) sin duplicar código ni llenar el YAML de condicionales complejos, se adoptó una convención directa: **nombrar los *GitHub Environments* exactamente igual que las ramas** (`develop` y `production`), referenciándolos dinámicamente mediante `environment: ${{ github.ref_name }}`.

Además, se configuró `paths-ignore` para evitar ejecuciones innecesarias ante cambios en documentación (`README.md`, `.gitignore`) y se parametrizaron el bucket S3 y el ID de CloudFront mediante variables de entorno (`${{ vars.S3_BUCKET_NAME }}`, `${{ vars.CLOUDFRONT_DISTRIBUTION_ID }}`):

```yaml
name: AWS S3 and CloudFront Deployment
run-name: Despliegue en ${{ github.ref_name }} por ${{ github.actor }}

on:
  push:
    branches:
      - production
      - develop
    paths-ignore:
      - 'README.md'
      - '.gitignore'

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ github.ref_name }}
    steps:
      - name: Checkout code
        uses: actions/checkout@v7

      - name: Configure setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 24

      - name: Install dependencies
        run: npm ci

      - name: Build Project
        run: npm run build

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::019511185059:role/gh-action-role
          aws-region: us-east-1

      - name: Deploy to S3
        run: aws s3 sync ./dist s3://${{ vars.S3_BUCKET_NAME }} --delete

      - name: Invalidate CloudFront Cache
        run: aws cloudfront create-invalidation --distribution-id ${{ vars.CLOUDFRONT_DISTRIBUTION_ID }} --paths "/*"
```

### 5.2 Actualización de la Trust Policy para GitHub Environments

Al introducir `environment:` en el job, GitHub modifica el formato del claim `sub` en el token JWT OIDC (incluyendo `environment:<nombre_entorno>` en lugar de `ref:refs/heads/<rama>`). Se consultó la documentación oficial para ajustar la condición de la *Trust Policy*.

![Documentación oficial sobre el formato del claim sub para GitHub Environments](imagenes/documentation_environment.png)

Se actualizó la *Trust Policy* del rol `gh-action-role` en AWS IAM para autorizar los entornos `develop` y `production` de forma explícita junto con los identificadores inmutables:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Federated": "arn:aws:iam::019511185059:oidc-provider/token.actions.githubusercontent.com"
            },
            "Action": "sts:AssumeRoleWithWebIdentity",
            "Condition": {
                "StringEquals": {
                    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
                },
                "StringLike": {
                    "token.actions.githubusercontent.com:sub": [
                        "repo:RonaldVillacorta@132775200/aws-s3-cloudfront-github-actions-oidc@1480142631:ref:refs/heads/develop",
                        "repo:RonaldVillacorta@132775200/aws-s3-cloudfront-github-actions-oidc@1480142631:ref:refs/heads/production",
                        "repo:RonaldVillacorta@132775200/aws-s3-cloudfront-github-actions-oidc@1480142631:environment:develop",
                        "repo:RonaldVillacorta@132775200/aws-s3-cloudfront-github-actions-oidc@1480142631:environment:production"
                    ]
                }
            }
        }
    ]
}
```

![Trust Policy del rol IAM actualizada para autorizar GitHub Environments](imagenes/trust_policy_role_github.png)

### 5.3 Flujo de Pull Request hacia la Rama `develop`

Se realizaron cambios en la aplicación Astro y se creó un **Pull Request** hacia la rama `develop` para validar la integración de código antes de disparar el despliegue automático.

![Pull Request creado hacia la rama develop](imagenes/pull_request_created.png)

### 5.4 Ejecución Exitosa del Pipeline en Entorno `develop`

Al aprobar y fusionar (*merge*) el Pull Request en `develop`, GitHub Actions disparó automáticamente el pipeline utilizando las variables del entorno `develop` y completó el despliegue sin errores.

![Pipeline ejecutado exitosamente en el entorno develop](imagenes/pipeline_develop_succes.png)

### 5.5 Validación del Sitio Web Desplegado

Se verificó en el navegador que la nueva versión de la aplicación Astro se encontraba publicada y accesible mediante HTTPS tras el merge en `develop`.

![Sitio web actualizado exitosamente tras el despliegue desde develop](imagenes/web_develop_succes.png)

---

## Estructura del Repositorio

```text
.
├── App/
│   ├── .github/
│   │   └── workflows/
│   │       └── aws-s3-cf-deploy.yml   # Pipeline CI/CD con OIDC y Environments
│   ├── public/                        # Activos estáticos públicos
│   ├── src/
│   │   ├── layouts/
│   │   │   └── Layout.astro           # Layout principal de Astro
│   │   └── pages/
│   │       └── index.astro            # Página principal de la aplicación
│   ├── astro.config.mjs               # Configuración de Astro
│   ├── package.json                   # Dependencias y scripts de build
│   ├── package-lock.json              # Lockfile para instalaciones deterministas (npm ci)
│   └── tsconfig.json                  # Configuración de TypeScript
├── imagenes/                          # Evidencias visuales de AWS y GitHub Actions
├── .gitignore                         # Exclusión de node_modules, dist, .astro y borradores
└── README.md                          # Documentación técnica del proyecto
```

---

## Decisiones Técnicas Relevantes

| Decisión Técnica | Justificación y Beneficio |
|---|---|
| **Federación OIDC vs. Secrets Estáticos** | Elimina el riesgo de filtración de claves `AWS_ACCESS_KEY_ID` de larga duración; los tokens JWT son efímeros y válidos solo durante la ejecución del job. |
| **Claims Inmutables en Trust Policy** | Vincula la confianza IAM a los IDs numéricos (`user_id` y `repository_id`) de GitHub, mitigando ataques de *repo squatting*. |
| **Mínimo Privilegio en IAM** | Restringe el rol exclusivamente a `s3:ListBucket`, `s3:PutObject`, `s3:DeleteObject` sobre el bucket objetivo y `cloudfront:CreateInvalidation` sobre la distribución exacta. |
| **Bucket S3 Privado + OAC** | Garantiza que el almacenamiento de origen nunca sea accesible directamente desde internet, canalizando todo el tráfico por CloudFront. |
| **`npm ci` en lugar de `npm install`** | Asegura builds reproducibles y deterministas en el runner respetando exactamente el árbol de dependencias de `package-lock.json`. |
| **`aws s3 sync --delete`** | Sincroniza únicamente archivos modificados y elimina artefactos obsoletos de compilaciones anteriores, manteniendo el bucket limpio. |
| **Convención Rama = Environment** | Simplifica el workflow usando `environment: ${{ github.ref_name }}` y variables por entorno (`vars.S3_BUCKET_NAME`), evitando lógica condicional compleja. |

---

## Problemas Encontrados y Lecciones Aprendidas (Troubleshooting)

### 1. Error de autenticación OIDC en GitHub Actions (`id-token: write`)
* **Problema:** El paso `aws-actions/configure-aws-credentials` fallaba al intentar obtener el token OIDC de GitHub.
* **Causa:** El token por defecto del workflow carece de permisos para emitir tokens JWT OIDC.
* **Solución:** Se declaró explícitamente `permissions: { id-token: write, contents: read }` en la cabecera del workflow.

### 2. Fallo de `AssumeRoleWithWebIdentity` tras incorporar `environment:`
* **Problema:** Al agregar `environment: ${{ github.ref_name }}`, AWS IAM rechazó la autenticación que antes funcionaba en la rama `main`.
* **Causa:** Cuando un job utiliza *GitHub Environments*, el claim `sub` del token JWT cambia de formato (`repo:...:ref:refs/heads/main` pasa a `repo:...:environment:develop`).
* **Solución:** Se actualizó la *Trust Policy* del rol IAM para autorizar los claims `environment:develop` y `environment:production`.

### 3. Persistencia de caché tras actualizar archivos en S3
* **Problema:** Tras sincronizar el nuevo build en S3, CloudFront continuaba sirviendo la versión anterior desde sus Edge Locations (*Cache HIT*).
* **Solución:** Se integró `aws cloudfront create-invalidation` como paso final automatizado del pipeline para purgar la caché inmediatamente después de cada despliegue.

---

## Posibles Mejoras y Roadmap hacia Producción

1. **Aprobaciones Manuales para Producción (*Required Reviewers*):**  
   Configurar reglas de protección en el *GitHub Environment* `production` exigiendo aprobación manual de un revisor antes de ejecutar el despliegue.
2. **Validación Previa en Pull Requests (CI Check):**  
   Agregar un job de validación (`npm ci` + `npm run build` + linter/tests) que se ejecute en cada Pull Request antes de permitir el merge.
3. **Infraestructura como Código (IaC) con Terraform:**  
   Gestionar el bucket S3, la distribución CloudFront, el OAC, los registros Route 53, el certificado ACM y el rol IAM OIDC mediante módulos de Terraform versionados.
4. **Invalidación Selectiva y Políticas de Caché Optimizadas:**  
   Configurar `Cache-Control: no-cache` para `index.html` y TTLs largos (`max-age=31536000, immutable`) para los activos con hash en `/_astro/`, reduciendo la necesidad de invalidar `/*`.

---

## Referencias Oficiales

- [AWS Builder — De credenciales estáticas a OIDC: conecta GitHub Actions con AWS de forma segura](https://builder.aws.com/content/3LvAWXgcgVQXY0vlyAgj3um85zx/de-credenciales-estaticas-a-oidc-conecta-github-actions-con-aws-de-forma-segura)
- [AWS Builder — Automating AWS Deployments with GitHub Actions, Amazon S3, and CloudFront](https://builder.aws.com/content/3Lr41jBZFrtT6Etg5Y1RbSZt4br/automating-aws-deployments-with-github-actions-amazon-s3-and-cloudfront-a-practical-cicd-guide)
- [GitHub Docs — Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- [AWS Actions — Configure AWS Credentials Action for GitHub Actions](https://github.com/aws-actions/configure-aws-credentials)
- [AWS Documentation — Restricting access to an Amazon S3 origin using Origin Access Control (OAC)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
