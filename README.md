

# Proyecto Red Team

## Descripción

Este proyecto consiste en la realización de un ejercicio de **Red Team**, dividido en dos partes:

1. **Reconocimiento y enumeración de una organización real (Shopify)**
2. **Construcción de un laboratorio con Command and Control (C&C)**

El objetivo es aplicar técnicas de ciberseguridad para identificar la superficie de ataque y simular un entorno de ataque controlado.

---

## Objetivos

* Identificar activos expuestos de una organización
* Aplicar técnicas OSINT y enumeración
* Analizar posibles vectores de acceso
* Construir un laboratorio de Red Team funcional
* Implementar un Command and Control (Havoc)

---

## Ejercicio 1: Reconocimiento

Se ha realizado un análisis sobre el dominio:

* https://www.shopify.com

### Técnicas utilizadas

* OSINT (información pública)
* Enumeración de subdominios
* Análisis de certificados TLS
* Web scraping
* Enumeración de URLs históricas
* Escaneo de puertos
* Fingerprinting de tecnologías

### Herramientas

* ShuffleDNS
* CTFR
* Katana
* GAU
* httpx
* Masscan
* Nmap
* WhatWeb
* wafw00f

### Resultados

* Identificación de múltiples subdominios
* Detección de servicios web (HTTP/HTTPS)
* Uso de CDN (Cloudflare, CloudFront)
* Presencia de WAF
* Priorización de activos críticos (accounts, admin, api)

### Vectores de acceso (teóricos)

* Ataques de credenciales
* Exposición de APIs
* Configuración incorrecta de subdominios
* Ingeniería social

---

## Ejercicio 2: Laboratorio Red Team

### Entorno

* Máquina atacante: Linux (Debian)
* Máquina víctima: Windows 10

Ambas máquinas están en la misma red.

### Componentes

* Command and Control: Havoc
* Servidor web (Python)
* Payload personalizado

### Proceso

1. Instalación de herramientas en Debian
2. Configuración de red y conectividad
3. Instalación de Havoc
4. Creación de payload
5. Transferencia a máquina Windows
6. Ejecución y conexión con el C&C

### Resultado

* Se consigue comunicación entre la máquina atacante y la víctima
* Control remoto mediante Havoc
* Ejecución del payload sin detección del antivirus (en entorno de laboratorio)

---

## Conclusiones

* La fase de reconocimiento es clave para identificar la superficie de ataque
* Las organizaciones modernas utilizan medidas como CDN y WAF para protegerse
* Un laboratorio permite simular ataques reales de forma controlada
* El uso de C&C demuestra cómo un atacante puede mantener acceso persistente

---

## Aviso

Este proyecto ha sido realizado con fines educativos en un entorno controlado.
No se han realizado ataques reales ni acciones intrusivas sobre sistemas externos.

---
