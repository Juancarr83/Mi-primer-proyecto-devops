# 🚀 End-to-End DevOps Infrastructure & Cloud-Native Deployment

![AWS](https://img.shields.io/badge/AWS-VPC%20%7C%20EC2%20%7C%20Networking-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Multi--stage-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20--Alpine-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![CI - Validation](https://img.shields.io/github/actions/workflow/status/Juancarr83/Mi-primer-proyecto-devops/ci.yml?branch=main&style=for-the-badge&label=CI%20Pipeline)](https://github.com/Juancarr83/Mi-primer-proyecto-devops/actions)

Un proyecto DevOps integral que demuestra la automatización de infraestructura como código (IaC), la optimización de contenedores y la orquestación de servicios mediante las mejores prácticas de la industria *Cloud Native*.

---

## 📌 Visión General del Proyecto

Este repositorio contiene la arquitectura completa de una aplicación web moderna (Node.js), desplegada desde cero mediante un pipeline de automatización que abarca:

1. **Infraestructura como Código (IaC)**: Provisionamiento de red modular y altamente accesible en **AWS** con **Terraform**.
2. **Contenerización Eficiente**: Construcción de una imagen ultraligera con **Docker Multi-stage builds**.
3. **Orquestación y Alta Disponibilidad**: Despliegue supervisado en **Kubernetes** con sondas en `/healthz`.
4. **Integración Continua (CI)**: Validación automática de Terraform, build de Docker y chequeo de manifiestos en cada PR.

---

### Componentes Clave

* **Red en AWS (Terraform)**:
  * VPC dedicada con división entre subredes públicas y privadas.
  * *Internet Gateway* (IGW) para tráfico entrante y *NAT Gateway* con *Elastic IP* (EIP) para conectividad segura de salida.
  * Tablas de enrutamiento explícitas estableciendo un orden de pasos con `depends_on`.
  * Posibilidad de incremento con servicios como EC2, RDS, S3 a petición.

* **Empaquetado de Aplicación (Node.js + Docker)**:
  * API ligera con endpoint `GET /healthz` (respuesta rápida sin dependencias externas).
  * Arquitectura **Multi-Stage** basada en `node:20-alpine` para reducir la superficie de ataque y optimizar el tamaño de la imagen final.
  * Ejecución bajo un usuario no-root por seguridad.

* **Orquestación en Kubernetes**:
  * **Deployment declarativo** con 2 réplicas para garantizar la tolerancia a fallos.
  * Limite estricto de recursos de CPU y RAM (`requests` / `limits`) para evitar saturación!.
  * **Sondas de Salud**: `livenessProbe` para autorecuperación y `readinessProbe` para balanceo de carga sin caídas de servicio, ambas apuntando a `/healthz`.
  * **Service (NodePort)** para la exposición y balanceo interno en laboratorio.

---

## 🛠️ Tecnologías y Herramientas

| Capa | Tecnología | Descripción |
| :--- | :--- | :--- |
| **Cloud Provider** | AWS | Infraestructura base de red y cómputo |
| **IaC** | Terraform | Automatización declarativa de recursos cloud |
| **Contenedores** | Docker | Construcción multi-stage de imágenes pequeñas y seguras |
| **Orquestación** | Kubernetes (`kind` / `kubectl`) | Gestión del ciclo de vida, réplicas y salud del servicio |
| **CI/CD** | GitHub Actions | Validación en ramas y Pull Requests |
| **Backend** | Node.js / Express | API ligera con enpoint `/healthz`para pruebas |

---

## 📁 Estructura del Repositorio

```bash
.
├── .github/
│   └── workflows/
│       └── ci.yml      # Pipeline CI: Terraform, Docker build y validación K8s
├── terraform/          # Módulo IaC: VPC, Subnets, Gateways, Route Tables
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── README.md
├── docker/             # Definición de contenedor optimizado
│   ├── Dockerfile
│   ├── .dockerignore
│   └── README.md
├── kubernetes/         # Manifiestos de orquestación y red
│   ├── deployment.yaml
│   ├── service.yaml
│   └── README.md
├── app/                # Código fuente de la aplicación Node.js
│   ├── package.json
│   └── app.js
├── README.md           # Documentación principal del proyecto
├── .gitignore
└── .dockerignore
```

---

## 🔎 Decisiones Técnicas y Troubleshooting Real

**Contexto de build en CI:** Al activar GitHub Actions, el docker build falló al buscar package.json en la raíz porque el código está en app/. Se ajustó el contexto del pipeline a ./app y se validó mediante PR hasta dejar el check en verde.
**Flujo de trabajo Git:** Cambios integrados mediante ramas cortas, Pull Requests con checks obligatorios y sincronización limpia de main.
**Estado actual:** Pipeline en verde en main, /healthz operativo y sondas configuradas.

## 🚀 Inicio Rápido / Guía de Despliegue

Cada uno de los módulos principales cuenta con su propia documentación exhaustiva y pasos detallados:

1. 🌐 **Infraestructura AWS**: Consulta [`terraform/README.md`](./terraform/README.md) para el despliegue con IaC.
2. 🐳 **Construcción de Contenedores**: Consulta [`docker/README.md`](./docker/README.md) para empaquetar la aplicación.
3. ☸️ **Orquestación en Kubernetes**: Consulta [`kubernetes/README.md`](./kubernetes/README.md) para desplegar los manifiestos en un clúster local.

---

## 👨‍💻 Autor

Proyecto básico desarrollado como parte de un laboratorio de ingenieria DevOps con el objetivo de aprender las buenas practicas y la estructura y arquitectura cloud correcta.