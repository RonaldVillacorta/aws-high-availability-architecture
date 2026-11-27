# Arquitectura de Alta Disponibilidad y Resiliencia en AWS: Application Load Balancer, Auto Scaling y Serverless

> Implementación integral de una infraestructura de alta disponibilidad (*High Availability*), tolerancia a fallos y auto-recuperación (*Self-Healing*) en Amazon Web Services (AWS), diseñada bajo el principio de menor privilegio, segmentación estricta de red y cifrado de extremo a extremo.  
> **Autor:** Ronald Villacorta

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=flat&logo=amazon-aws&logoColor=white)
![Application Load Balancer](https://img.shields.io/badge/AWS-ALB-8C4FFF?style=flat&logo=amazon-aws&logoColor=white)
![Auto Scaling](https://img.shields.io/badge/AWS-Auto%20Scaling-FF4F8B?style=flat&logo=amazon-aws&logoColor=white)
![Lambda](https://img.shields.io/badge/AWS-Lambda-ED592B?style=flat&logo=awslambda&logoColor=white)
![Route 53](https://img.shields.io/badge/AWS-Route%2053-8C4FFF?style=flat&logo=amazon-aws&logoColor=white)
![ACM](https://img.shields.io/badge/AWS-ACM%20(SSL)-00A4A6?style=flat&logo=amazon-aws&logoColor=white)
![Systems Manager](https://img.shields.io/badge/AWS-SSM%20Session%20Manager-232F3E?style=flat&logo=amazon-aws&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## Tabla de Contenidos

1. [Visión General de la Arquitectura](#visión-general-de-la-arquitectura)
2. [Topología y Flujo de Tráfico](#topología-y-flujo-de-tráfico)
3. [Fase 1: Infraestructura de Red y Seguridad Perimetral](#fase-1-infraestructura-de-red-y-seguridad-perimetral)
   - [1.1 Segmentación de VPC en Múltiples Zonas de Disponibilidad](#11-segmentación-de-vpc-en-múltiples-zonas-de-disponibilidad)
   - [1.2 Seguridad por Encadenamiento (Security Group Chaining)](#12-seguridad-por-encadenamiento-security-group-chaining)
4. [Fase 2: Integración Serverless (ALB + AWS Lambda)](#fase-2-integración-serverless-alb--aws-lambda)
   - [2.1 Función Lambda, Control de Versiones y Alias](#21-función-lambda-control-de-versiones-y-alias)
   - [2.2 Target Group y Routing Basado en Rutas (Path-Based Routing)](#22-target-group-y-routing-basado-en-rutas-path-based-routing)
   - [2.3 Resolución de Renderizado HTML en ALB con Lambda](#23-resolución-de-renderizado-html-en-alb-con-lambda)
5. [Fase 3: Gestión DNS, Terminación SSL/TLS y Redirección HTTPS](#fase-3-gestión-dns-terminación-ssltls-y-redirección-https)
   - [3.1 Emisión y Validación de Certificado Wildcard en ACM](#31-emisión-y-validación-de-certificado-wildcard-en-acm)
   - [3.2 Enrutamiento con Route 53: Registros Alias Tipo A](#32-enrutamiento-con-route-53-registros-alias-tipo-a)
   - [3.3 Listener HTTPS (443) y Redirección Forzada HTTP -> HTTPS (301)](#33-listener-https-443-y-redirección-forzada-http---https-301)
6. [Fase 4: Cómputo Privado y Gestión Segura con AWS SSM](#fase-4-cómputo-privado-y-gestión-segura-con-aws-ssm)
   - [4.1 Instancias EC2 en Subredes Privadas sin Bastion Host](#41-instancias-ec2-en-subredes-privadas-sin-bastion-host)
   - [4.2 Acceso Seguro mediante AWS Systems Manager (Zero Port 22 SSH)](#42-acceso-seguro-mediante-aws-systems-manager-zero-port-22-ssh)
   - [4.3 Configuración de Servidor Web Nginx](#43-configuración-de-servidor-web-nginx)
7. [Fase 5: Alta Disponibilidad, Detección de Fallos y Auto Scaling](#fase-5-alta-disponibilidad-detección-de-fallos-y-auto-scaling)
   - [5.1 Validación de Health Checks y Failover entre Instancias](#51-validación-de-health-checks-y-failover-entre-instancias)
   - [5.2 Creación de Golden AMI y Launch Template](#52-creación-de-golden-ami-y-launch-template)
   - [5.3 Auto Scaling Group (ASG): Elasticidad y Auto-Recuperación Activa](#53-auto-scaling-group-asg-elasticidad-y-auto-recuperación-activa)
8. [Conceptos Arquitectónicos y Fundamentos Técnicos](#conceptos-arquitectónicos-y-fundamentos-técnicos)
9. [Decisiones de Diseño y Buenas Prácticas](#decisiones-de-diseño-y-buenas-prácticas)
10. [Diagnóstico de Incidencias y Lecciones Aprendidas (Troubleshooting)](#diagnóstico-de-incidencias-y-lecciones-aprendidas-troubleshooting)

---

## Visión General de la Arquitectura

El propósito principal de este proyecto es implementar y documentar una **arquitectura en la nube altamente disponible, escalable y segura**, capaz de soportar tanto cargas de cómputo tradicionales (*EC2*) como arquitecturas modernas sin servidor (*Serverless / Lambda*), eliminando puntos únicos de fallo (*SPOF*).

### Diagrama General

![Arquitectura de Alta Disponibilidad en AWS](./Arquitectura%20AWS.png)

### Pilares Fundamentales Implementados

* **Alta Disponibilidad Multi-AZ:** Distribución simétrica de componentes a lo largo de dos Zonas de Disponibilidad (AZs) en la región.
* **Seguridad Zero-Trust y Menor Privilegio:** Instancias EC2 aisladas en subredes privadas sin direcciones IP públicas. Eliminación absoluta del puerto SSH 22 mediante túneles seguros cifrados con **AWS Systems Manager (SSM)**.
* **Encadenamiento de Grupos de Seguridad (*Security Group Chaining*):** Las reglas de firewall no dependen de rangos CIDR estáticos; el grupo de seguridad de backend autoriza tráfico exclusivamente si proviene del ID del grupo de seguridad del balanceador.
* **Terminación SSL/TLS Centralizada (SSL Offloading):** El Application Load Balancer asume el costo computacional del cifrado/descifrado HTTPS con certificados gestionados por ACM, garantizando una conexión segura hacia el cliente y simplificando la administración interna.
* **Auto-Recuperación y Auto-Escalado (*Self-Healing & Elasticity*):** Coordinación entre los Health Checks del Target Group a nivel 7 y las políticas del Auto Scaling Group para reemplazar de manera autónoma instancias degradadas o fuera de servicio.

---

## Topología y Flujo de Tráfico

```mermaid
flowchart TD
    Client(["Clientes en Internet"]) -->|"HTTPS (443) / HTTP (80)"| R53["Amazon Route 53<br>(Registro A Alias)"]
    
    subgraph VPC["Virtual Private Cloud (VPC Multi-AZ)"]
        subgraph PublicSubnets["Subredes Públicas (AZ-a / AZ-b)"]
            ALB["Application Load Balancer (Capa 7)<br>• Certificado SSL (ACM)<br>• Redirección HTTP 80 ➔ HTTPS 443<br>• Fallback: Fixed-Response 250"]
        end

        subgraph Security["Seguridad Perimetral"]
            SG_ALB["SG Balanceador<br>In: 80, 443 (0.0.0.0/0)<br>Out: Hacia SG Backend"]
            SG_EC2["SG Instancias EC2<br>In: Port 80 (Solo desde SG_ALB)<br>Out: 0.0.0.0/0"]
            SG_ALB -.->|Security Group Chaining| SG_EC2
        end

        subgraph PrivateSubnets["Subredes Privadas (AZ-a / AZ-b)"]
            subgraph ASG["Auto Scaling Group (ASG)"]
                EC2_1["EC2 Instance 1<br>(Nginx / Port 80)"]
                EC2_2["EC2 Instance 2<br>(Nginx / Port 80)"]
            end
            
            VPC_EP["VPC Endpoints"]
        end

        subgraph Serverless["Servicios AWS"]
            LambdaFn["AWS Lambda Function<br>(Alias de Producción)"]
            SSM["AWS Systems Manager<br>(Session Manager)"]
        end
    end

    R53 -->|"Resolución de Nombre"| ALB
    ALB -->|"Regla Path: /lambda* (TG Lambda)"| LambdaFn
    ALB -->|"Regla Dominio Principal (TG EC2)"| ASG
    SSM -.->|"Túnel TLS / Cero SSH Port 22"| ASG
```

---

## Fase 1: Infraestructura de Red y Seguridad Perimetral

### 1.1 Segmentación de VPC en Múltiples Zonas de Disponibilidad

Para asegurar tolerancia ante contingencias a nivel de centro de datos, se desplegó una VPC personalizada con arquitectura multi-AZ:

* **2 Zonas de Disponibilidad** en la región seleccionada.
* **2 Subredes Públicas:** Destinadas exclusivamente a componentes expuestos como el Application Load Balancer y la pasarela de internet (*Internet Gateway*).
* **4 Subredes Privadas:** Aisladas de internet directo para alojar servidores de aplicaciones y datos.
* **Internet Gateway Regional:** Punto de entrada y salida para el tráfico del ALB público.
* **Resolución y Nombres DNS Habilitados:** Activación de `enableDnsHostnames` y `enableDnsSupport` para permitir la resolución interna de servicios en la VPC.
* **VPC Endpoints:** Interconexión privada y segura hacia servicios AWS sin transitar por la red pública.

| Parámetro | Configuración |
|---|---|
| **VPC CIDR** | Segmentado en subredes `/24` públicas y privadas |
| **Zonas de Disponibilidad** | 2 Zonas independientes (Alta Disponibilidad) |
| **Subredes Públicas** | 2 (1 por cada AZ) |
| **Subredes Privadas** | 4 (2 dedicadas por cada AZ) |
| **DNS Hostnames / Resolution** | Habilitados a nivel VPC |

| Configuración de VPC en Consola | Estado de Creación de Recursos |
|:---:|:---:|
| ![Creación de VPC](images/create_vpc.png) | ![VPC Creada](images/vpc_created.png) |

---

### 1.2 Seguridad por Encadenamiento (Security Group Chaining)

Un error crítico común en implementaciones novatas es reutilizar el Security Group por defecto o abrir puertos en subredes privadas basados en rangos de IP (CIDR). En esta arquitectura se aplicó el patrón **Security Group Chaining**:

1. **Security Group del ALB (`alb-sg`):**
   * **Inbound:** Puertos `80` (HTTP) y `443` (HTTPS) abiertos al mundo (`0.0.0.0/0`).
   * **Outbound:** Tráfico de salida restringido hacia los recursos de backend.
2. **Security Group de Cómputo (`ec2-sg`):**
   * **Inbound:** Puerto `80` permitiendo tráfico **únicamente cuyo origen sea el identificador del Security Group del ALB (`sg-xxxx`)**. Cualquier paquete que no provenga del balanceador es descartado en la capa de red virtual (Hypervisor).
   * **Outbound:** Salida general a internet a través del gateway para descarga de paquetes e instalación de dependencias.

| Configuración de Reglas del Security Group del ALB |
|:---:|
| ![Security Group del ALB](images/alb_sg.png) |

---

## Fase 2: Integración Serverless (ALB + AWS Lambda)

Un Application Load Balancer no solo distribuye tráfico entre servidores convencionales; también permite desacoplar microservicios hacia arquitecturas sin servidor utilizando **AWS Lambda como Target Group**.

### 2.1 Función Lambda, Control de Versiones y Alias

Se implementó una función AWS Lambda siguiendo las mejores prácticas de despliegue inmutable:
* **Publicación de Versiones:** Cada actualización genera una versión numerada inmutable.
* **Creación de Alias (`prod` / `live`):** El balanceador de carga no apunta a la versión `$LATEST` ni a un ID de versión transitorio, sino a un **Alias de Lambda**. Esto permite aplicar despliegues continuos, rollbacks inmediatos o canary deployments modificando el puntero del alias sin necesidad de reconfigurar la infraestructura de red.

| Creación de Función Lambda | Publicación de Versión y Alias |
|:---:|:---:|
| ![Lambda Creado](images/lambda_created.png) | ![Versión de Lambda](images/lambda_version.png) |

---

### 2.2 Target Group y Routing Basado en Rutas (Path-Based Routing)

Se creó un Target Group de tipo **Lambda** vinculándolo directamente al alias de la función. Posteriormente se configuró el ALB:

1. **Configuración Básica de Red del ALB:** Asociación a la VPC personalizada y a las subredes públicas en las 2 AZs.
2. **Listener Inicial HTTP (Puerto 80):**
   * **Acción por Defecto (Default Action):** En lugar de devolver errores `404` o `500` que ensucian las métricas operativas y levantan falsas alarmas en sistemas de monitoreo, se implementó una **Fixed Response** con código `250` y cuerpo *"Recurso no disponible!"*.
3. **Regla de Enrutamiento (Path-Based Rule):**
   * **Condición:** Si la ruta del request coincide con `/lambda` o `/lambda/`.
   * **Acción:** Reenviar (*Forward*) al Target Group de Lambda.
   * **Prioridad:** Asignada en `100`. Mantener intervalos espaciados de prioridad (por ejemplo 10, 20, 100) es una buena práctica operacional para insertar futuras reglas sin necesidad de reordenar la tabla completa.

| Configuración Básica del ALB | Asignación de Red y Subnets |
|:---:|:---:|
| ![Configuración Básica ALB](images/basic_alb.png) | ![Red del ALB](images/network_alb.png) |

| Asignación de Security Group | Configuración del Listener HTTP (80) |
|:---:|:---:|
| ![SG en ALB](images/sg_alb_conf.png) | ![Listener HTTP 80](images/listener_80.png) |

| Creación del Target Group Lambda | Verificación del Recurso ALB Activo |
|:---:|:---:|
| ![Target Group Lambda](images/tg-lambda.png) | ![ALB Creado](images/created_alb.png) |

| Respuesta por Defecto en Puerto 80 | Regla de Enrutamiento para Lambda |
|:---:|:---:|
| ![Respuesta por Defecto ALB](images/salida_alb_http.png) | ![Regla Lambda en ALB](images/rule_lambda.png) |

| Asignación de Prioridad (100) | Agregar Reglas Adicionales |
|:---:|:---:|
| ![Prioridad de Regla](images/priority_rule.png) | ![Agregar Regla](images/add_rule.png) |

---

### 2.3 Resolución de Renderizado HTML en ALB con Lambda

#### Incidencia Identificada
Al invocar la ruta `/lambda` desde el navegador web, en lugar de visualizarse el contenido esperado, el cliente web forzaba la descarga automática de un archivo con el texto plano de la respuesta.

| Descarga Inesperada del Archivo en Navegador |
|:---:|
| ![Error de Descarga en Lambda](images/download_lambda.png) |

#### Causa Raíz
A diferencia de un servidor web tradicional que infiere y adjunta encabezados MIME automáticamente, el Application Load Balancer actúa como un proxy estricto de capa 7. Cuando invoca una función Lambda, espera un objeto JSON estructurado con el contrato estándar de integración de balanceador (`statusCode`, `headers`, `body`, `isBase64Encoded`). Al no especificarse el header `Content-Type: text/html; charset=utf-8`, el navegador interpreta el flujo binario o genérico y lo trata como descarga de archivo (`application/octet-stream`).

#### Solución Implementada
Se actualizó el código de la función Lambda para estructurar explícitamente los headers de respuesta HTTP:

```python
import json

def lambda_handler(event, context):
    html_content = """
    <!DOCTYPE html>
    <html lang="es">
    <head>
        <meta charset="UTF-8">
        <title>AWS Lambda + ALB</title>
        <style>
            body { font-family: Arial, sans-serif; text-align: center; margin-top: 50px; background-color: #f4f6f9; }
            .card { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); display: inline-block; }
            h1 { color: #FF9900; }
        </style>
    </head>
    <body>
        <div class="card">
            <h1>Servicio Serverless Activo</h1>
            <p>Petición procesada exitosamente mediante <b>Application Load Balancer</b> hacia <b>AWS Lambda</b>.</p>
        </div>
    </body>
    </html>
    """
    
    return {
        "statusCode": 200,
        "statusDescription": "200 OK",
        "isBase64Encoded": False,
        "headers": {
            "Content-Type": "text/html; charset=utf-8"
        },
        "body": html_content
    }
```

| Implementación de la Solución en Lambda | Respuesta HTML Renderizada Correctamente |
|:---:|:---:|
| ![Solución en Código Lambda](images/solution_lambda.png) | ![Respuesta Exitosa Lambda](images/http_lambda_succes.png) |

| Integración Completa ALB + Lambda |
|:---:|
| ![Integración ALB y Lambda](images/complete_lambda_alb.png) |

---

## Fase 3: Gestión DNS, Terminación SSL/TLS y Redirección HTTPS

### 3.1 Emisión y Validación de Certificado Wildcard en ACM

Para asegurar las comunicaciones entre los clientes y el balanceador bajo estándares modernos de la industria, se implementó cifrado TLS:

1. **Solicitud de Certificado en AWS Certificate Manager (ACM):** Se emitió un certificado de tipo *Wildcard* cubriendo el dominio raíz y todos sus subdominios (`ejemplo.com` y `*.ejemplo.com`).
2. **Validación por DNS en Route 53:** Se empleó el método de validación automatizado por DNS. Dado que la zona alojada reside en Route 53, la consola de ACM permite aprovisionar automáticamente el registro `CNAME` requerido para autenticar la titularidad del dominio.
3. **Mantenimiento del Registro CNAME:** Dicho registro no debe eliminarse de la zona DNS, ya que ACM lo utiliza de forma periódica y silenciosa para renovar el certificado automáticamente cada 13 meses sin disrupción operativa.

| Dominio en Route 53 | Solicitud de Certificado en ACM |
|:---:|:---:|
| ![Dominio en Route 53](images/dominio_route53.png) | ![Solicitud de Certificado](images/register_domain.png) |

| Petición de Validación DNS | Creación Automatizada de Registros CNAME |
|:---:|:---:|
| ![Validación de Dominio](images/domain_request.png) | ![Validar en Route 53](images/validate_certificate_route53.png) |

| Certificado Emitido y Validado en ACM | Registros CNAME Activos en Route 53 |
|:---:|:---:|
| ![Certificado Emitido](images/issue_certificate.png) | ![Certificado en Route 53](images/certifies_in_route53.png) |

---

### 3.2 Enrutamiento con Route 53: Registros Alias Tipo A

En infraestructuras tradicionales, apuntar un dominio a un balanceador se realizaba con registros `CNAME`. Sin embargo, el estándar DNS (RFC 1034) prohíbe el uso de CNAME en el ápice de la zona (*Zone Apex* o dominio raíz, como `dominio.com`).

Para resolver esta limitación de forma nativa en AWS, se utilizó un **Registro Tipo A de tipo Alias**:
* **Comportamiento:** Route 53 resuelve internamente el nombre DNS cambiante del ALB devolviendo directamente sus direcciones IP públicas a los resolvedores de los clientes, sin incurrir en peticiones DNS adicionales.
* **Seguridad y Abstracción:** Los clientes resuelven el dominio oficial sin necesidad de conocer ni conectarse de manera directa al hostname por defecto del balanceador (`*.elb.amazonaws.com`).

| Creación de Registro A (Alias hacia ALB) | Modificación de Reglas para Tráfico por Dominio |
|:---:|:---:|
| ![Registro Alias en Route 53](images/DnsRoute53_alias_DnsALB.png) | ![Regla Tráfico DNS en ALB](images/http_dnsRoute.png) |

| Acceso Funcional a través del Nombre de Dominio Propio |
|:---:|
| ![Navegación por Dominio](images/web_dnsRoute53.png) |

---

### 3.3 Listener HTTPS (443) y Redirección Forzada HTTP -> HTTPS (301)

Una vez disponible el certificado en ACM, se activó la seguridad en tránsito a nivel del balanceador:

1. **Configuración del Listener HTTPS (Puerto 443):**
   * Asignación del certificado SSL emitido por ACM.
   * Forwarding seguro hacia los Target Groups.
2. **Redirección Canónica en Listener HTTP (Puerto 80):**
   * Se eliminó el reenvío directo de tráfico inseguro en el puerto 80.
   * Se reconfiguró la regla por defecto del listener 80 para ejecutar una **Redirección HTTP 301 (Permanent Redirect)** forzando todas las peticiones entrantes hacia el puerto `443` con protocolo `HTTPS`.
   * **Resultado:** Cumplimiento con auditorías de seguridad perimetral, navegación cifrada transparente para el usuario final y eliminación de alertas de "Sitio No Seguro" en navegadores.

| Configuración del Listener HTTPS (443) | Redirección Forzada HTTP a HTTPS |
|:---:|:---:|
| ![Listener HTTPS en ALB](images/https_listener_alb.png) | ![Redirección HTTP a HTTPS](images/http_to_https_alb.png) |

| Configuración Final de Listeners en el ALB | Tráfico Seguro y Cifrado con Candado HTTPS |
|:---:|:---:|
| ![Listeners Finales del ALB](images/alb_final_listener.png) | ![Navegación HTTPS Segura](images/web_https.png) |

---

## Fase 4: Cómputo Privado y Gestión Segura con AWS SSM

### 4.1 Instancias EC2 en Subredes Privadas sin Bastion Host

Para el nivel de cómputo tradicional, se lanzaron instancias Amazon EC2 bajo estrictos lineamientos de aislamiento:
* **Ubicación:** Subredes privadas en las 2 Zonas de Disponibilidad.
* **IP Pública:** Deshabilitada (`associate_public_ip_address = false`).
* **Reglas de Entrada (Inbound):** Puerto `80` accesible exclusivamente desde el Security Group del ALB.

| Security Group Específico para Instancias EC2 |
|:---:|
| ![Security Group EC2](images/sg_ec2.png) |

---

### 4.2 Acceso Seguro mediante AWS Systems Manager (Zero Port 22 SSH)

En lugar de exponer el puerto 22 a internet y administrar pares de llaves SSH (`.pem`), se aplicó una arquitectura de **acceso federado mediante AWS Systems Manager (SSM) Session Manager**:

1. **Rol IAM e Instance Profile:** Se creó un rol de IAM con la política administrada `AmazonSSMManagedInstanceCore` y se asoció a la instancia EC2 como Instance Profile.
2. **Instalación de SSM Agent vía `user_data`:**
   ```bash
   #!/bin/bash
   snap install amazon-ssm-agent --classic
   systemctl enable snap.amazon-ssm-agent.amazon-ssm-agent.service
   systemctl start snap.amazon-ssm-agent.amazon-ssm-agent.service
   ```
3. **Inicio de Sesión Cifrada:**
   La conexión administrativa se realiza mediante túneles seguros gestionados por el plano de control de AWS:
   ```bash
   aws ssm start-session --target i-000b5bde02d5e5783
   ```

| Instancia Aprovisionada con Soporte SSM | Conexión SSH Eliminada: Sesión Vía SSM y Nginx |
|:---:|:---:|
| ![Instancia EC2 con SSM](images/instannce_created_ssm.png) | ![Nginx Instalado en EC2](images/nginx_ec2.png) |

---

### 4.3 Configuración de Servidor Web Nginx

Dentro de la instancia conectada por SSM, se instaló Nginx y se personalizó la página índice (`/var/www/html/index.html`) para reflejar la dirección IP privada de la máquina.

Posteriormente se integró al balanceador:
1. Creación de un **Target Group de tipo Instancia** (`ec2-tg`) apuntando al puerto HTTP 80.
2. Incorporación de regla en el listener HTTPS del ALB para enrutar el tráfico del dominio principal hacia dicho Target Group.

| Creación del Target Group para EC2 | Configuración de Regla HTTPS para el Target Group EC2 |
|:---:|:---:|
| ![Target Group EC2](images/ec2-tg.png) | ![Regla ALB para EC2](images/alb-ec2-https.png) |

| Validación de Tráfico Exitoso hacia el Target Group | Página Servida Mostrando IP Privada de la Instancia |
|:---:|:---:|
| ![Estado Exitoso en ALB](images/alb-https-ec2-tg.png) | ![IP en Index Nginx](images/ip-index-nginx.png) |

---

## Fase 5: Alta Disponibilidad, Detección de Fallos y Auto Scaling

### 5.1 Validación de Health Checks y Failover entre Instancias

Para verificar la capacidad de detección y tolerancia a fallos del Application Load Balancer:

1. **Generación de Golden Image:** A partir de la instancia EC2 funcional y configurada, se creó una imagen de máquina personalizada (**AMI**).
2. **Despliegue de Instancia Secundaria:** Se lanzó una segunda máquina a partir de dicha AMI en la otra Zona de Disponibilidad y se incorporó al Target Group.
3. **Inyección Controlada de Fallo:** Se detuvo deliberadamente el servicio web Nginx en una de las instancias para alterar la respuesta de los sondeos de salud (*Health Checks*).
4. **Respuesta del Balanceador:**
   * Al fallar los sondeos consecutivos programados (umbral de 5 checks cada 30 segundos), el ALB categorizó automáticamente el nodo como `Unhealthy`.
   * El balanceador drenó el tráfico de la máquina afectada y redirigió el 100% de las nuevas peticiones hacia el nodo saludable de la otra AZ, manteniendo la disponibilidad del servicio sin caída para el usuario.

| Creación de AMI desde la Instancia Base |
|:---:|
| ![Creación de AMI](images/ami-ec2.png) |

| Detección de Instancia Degradada (Unhealthy) | Enrutamiento Automático hacia Instancia Saludable |
|:---:|:---:|
| ![Fallo en Target Group](images/tg-fallo.png) | ![Failover hacia Instancia Healthy](images/health.ec2.png) |

---

### 5.2 Creación de Golden AMI y Launch Template

Para desacoplar la creación manual de servidores y habilitar la escalabilidad horizontal automatizada:

1. Se utilizó la **Golden AMI** que contiene el sistema operativo endurecido, el agente SSM y el servidor Nginx preconfigurado.
2. Se construyó un **Launch Template** que define las especificaciones de hardware (tipo de instancia, EBS optimizado, par de claves ausente), el Security Group (`ec2-sg`) y el IAM Instance Profile para SSM.
3. **Buena Práctica:** Las subredes no se definen estáticamente dentro del Launch Template; la asignación de red se delega al Auto Scaling Group para garantizar portabilidad en múltiples zonas.

| Configuración del Launch Template en AWS |
|:---:|
| ![Launch Template](images/launch-t.png) |

---

### 5.3 Auto Scaling Group (ASG): Elasticidad y Auto-Recuperación Activa

Se desplegó un **Auto Scaling Group** para gobernar el ciclo de vida de la flota de servidores:

* **Distribución de Red:** Configurado para operar sobre las subredes privadas a través de las 2 Zonas de Disponibilidad.
* **Capacidades Definidas:**
  * **Capacidad Deseada (*Desired*):** `2`
  * **Capacidad Mínima (*Minimum*):** `1`
  * **Capacidad Máxima (*Maximum*):** `3`
* **Health Check Grace Period:** Configurado en `220 segundos` para permitir que el agente SSM, dependencias del sistema operativo e inicializaciones de red concluyan antes de que el balanceador inicie las evaluaciones de salud.
* **Integración Nativa con Target Group:** El ASG se vinculó directamente con el Target Group del ALB; cada instancia generada por el grupo se registra y desregistra automáticamente del balanceador sin intervención humana.

| Aprovisionamiento del Auto Scaling Group | Dimensionamiento de Capacidad (Min: 1, Desired: 2, Max: 3) |
|:---:|:---:|
| ![ASG Creado](images/asg_created.png) | ![Capacidad ASG](images/asg_instance.png) |

| Instancias Aprovisionadas Automáticamente por el ASG |
|:---:|
| ![Instancias Creadas por ASG](images/asg_ec2.png) |

#### Prueba de Auto-Recuperación (*Self-Healing Test*)
Se provocó intencionalmente la caída del servicio Nginx en uno de los nodos administrados por el ASG:

1. El balanceador detectó la degradación del health check y notificó al Auto Scaling Group.
2. El ASG declaró la instancia como no apta, inició su terminación controlada y aprovisionó de manera autónoma una nueva instancia idéntica basada en el Launch Template en la Zona de Disponibilidad correspondiente.
3. El balanceador integró el nuevo nodo tan pronto superó el periodo de gracia y los sondeos de salud, restableciendo la capacidad deseada sin intervención manual.

| Simulación de Fallo de Nginx en Nodo Activo | Detección, Terminación y Reemplazo Autónomo en ASG |
|:---:|:---:|
| ![Fallo en Nginx](images/nginx_failed.png) | ![Recuperación Automática ASG](images/asg_recupered.png) |

| Vista del Balanceador Gestionando la Flota Elástica del ASG |
|:---:|
| ![Flota ASG en ALB](images/alb_asg.png) |

---

## Conceptos Arquitectónicos y Fundamentos Técnicos

A continuación se profundiza en los conceptos esenciales que sostienen las decisiones tomadas en esta arquitectura:

### 1. ¿Cómo se diferencian los Security Groups y los Listeners en el puerto 80/443?
* **Security Group (Capa 3/4 - Nivel de Red y Transporte):** Es un firewall virtual con inspección de estado (*stateful*) que opera antes de que la conexión llegue a la aplicación. Si el paquete TCP no coincide con una regla de entrada (por ejemplo, si proviene de una IP no autorizada en el puerto 80), el kernel de AWS descarta el paquete a nivel de red sin responder (*drop silencioso*).
* **Listener (Capa 7 - Nivel de Aplicación):** Es el proceso que escucha y entiende la semántica del protocolo HTTP/HTTPS dentro del balanceador. El listener solo procesa conexiones que el Security Group ya autorizó. Permite inspeccionar encabezados HTTP, rutas URL, parámetros o cookies para redirigir o responder con un payload determinado.

### 2. ¿Cómo funciona la Terminación SSL/TLS (SSL Offloading)?
En un esquema de balanceo capa 7:
* El cliente negocia la sesión criptográfica TLS directamente con el balanceador usando el certificado instalado desde ACM.
* El ALB descifra los paquetes HTTPS y puede inspeccionar la ruta (por ejemplo `/lambda` o `/`) en texto plano.
* Hacia el backend (las instancias EC2 en subredes privadas), el ALB se comunica por HTTP plano (puerto 80). Esto elimina la sobrecarga de consumo de CPU por cifrado en las instancias web y centraliza la rotación y vigencia de certificados en el ALB sin necesidad de instalar llaves privadas en cada servidor.

### 3. ¿Por qué Route 53 utiliza registros Alias tipo A en lugar de CNAME?
* **Limitación del estándar RFC 1034:** Un registro `CNAME` no puede coexistir con otros registros (como SOA o NS) en el vértice del dominio (*Zone Apex* o `ejemplo.com`). Si se usara CNAME en la raíz, se rompería la resolución de nombres del dominio.
* **Registro Alias de AWS:** Es una extensión propietaria de Route 53 que reconoce los endpoints de servicios AWS (ALB, CloudFront, S3). Route 53 consulta periódicamente la IP del balanceador y responde al cliente con una consulta de tipo `A` directa. Esto permite apuntar el vértice de la zona al balanceador, ahorra tiempo de resolución DNS y no tiene costo adicional de consulta dentro de AWS.

### 4. ¿Por qué el Target Group puede enviar tráfico a una instancia Unhealthy?
Si **todas** las instancias dentro de un Target Group son marcadas como `unhealthy` simultáneamente, el balanceador activa un mecanismo de supervivencia por diseño denominado *Failsafe Open*: en lugar de responder inmediatamente con un error HTTP 503 Service Unavailable a todos los usuarios, distribuye las peticiones entre todas las instancias no saludables esperando que alguna pueda procesar la solicitud mientras se recupera. En condiciones normales donde hay al menos un nodo `healthy`, el tráfico se desvía exclusivamente a los nodos sanos.

---

## Decisiones de Diseño y Buenas Prácticas

| Decisión de Arquitectura | Justificación Técnica y Beneficio Operativo |
|---|---|
| **Arquitectura Multi-AZ en 2 Zonas** | Garantiza tolerancia a fallos frente a contingencias eléctricas, de red o de hardware que afecten a un centro de datos completo de AWS. |
| **Instancias en Subredes Privadas** | Reduce la superficie de ataque a cero al no exponer interfaces de red con direccionamiento público en servidores de backend. |
| **Acceso Administrativo vía SSM** | Elimina la necesidad de abrir el puerto 22 SSH hacia el exterior, prescinde de servidores Bastion host y centraliza auditorías de acceso en AWS CloudTrail. |
| **Security Group Chaining** | Elimina dependencias de rangos IP estáticos que pueden cambiar o colisionar en arquitecturas con escalado dinámico. |
| **Respuesta Fija (Fixed Response 250)** | Captura peticiones no enrutadas en el balanceador sin generar códigos de error 4xx o 5xx que saturen de falsos positivos las alertas del monitoreo. |
| **Espaciado en Prioridades de Reglas** | Facilita la inserción de nuevas directivas de enrutamiento sin requerir la reconstrucción de la tabla de listeners. |
| **Alias de AWS Lambda** | Desacopla la versión del código ejecutable del endpoint de enrutamiento del ALB, facilitando actualizaciones y rollbacks continuos. |
| **Certificados Wildcard con Validación DNS** | Permite cubrir múltiples subdominios con una única gestión centralizada y asegura renovación silenciosa y perpetua vía CNAME en Route 53. |
| **Periodo de Gracia de 220s en ASG** | Previene que el ciclo de vida del Auto Scaling termine instancias prematuramente antes de que culminen los scripts de arranque e inicio de servicios. |

---

## Diagnóstico de Incidencias y Lecciones Aprendidas (Troubleshooting)

### 1. Descarga automática de archivos en integración ALB con Lambda
* **Síntoma:** Al invocar la ruta `/lambda`, el navegador descargaba un archivo genérico en lugar de mostrar la interfaz web.
* **Diagnóstico:** El ALB esperaba una estructura de respuesta compatible con su integración de capa 7; la función Lambda retornaba texto plano sin el encabezado `Content-Type: text/html`.
* **Solución:** Se formalizó la estructura del payload devuelto por Lambda incorporando `"headers": { "Content-Type": "text/html; charset=utf-8" }` y `"statusCode": 200`.

### 2. Conflicto entre CNAME y Zone Apex en el registro de Dominio
* **Síntoma:** Imposibilidad de vincular el dominio raíz directamente al balanceador utilizando un registro CNAME clásico.
* **Diagnóstico:** El estándar RFC prohíbe el uso de CNAMEs en el ápice de una zona DNS.
* **Solución:** Se configuró un registro de tipo **A (Alias)** en Route 53 seleccionando como destino el Application Load Balancer regional.

### 3. Redirección de Tráfico Inseguro sin pérdida de Contexto
* **Síntoma:** Los clientes que accedían inicialmente por el puerto 80 navegaban sin cifrado o recibían mensajes de conexión insegura.
* **Diagnóstico:** El listener HTTP operaba de forma independiente al listener HTTPS sin forzar la actualización de protocolo.
* **Solución:** Se reconfiguró el listener 80 para ejecutar una redirección permanente HTTP 301 apuntando al puerto 443 con protocolo HTTPS y preservando la ruta y parámetros de consulta del cliente original.

---

## Repositorio y Versionado

* **Repositorio:** [aws-high-availability-architecture](https://github.com/RonaldVillacorta/aws-high-availability-architecture)
* **Rama Principal:** `main`
* **Licencia:** MIT
