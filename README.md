# Arquitectura de Alta Disponibilidad en AWS: Application Load Balancer, Auto Scaling y Serverless

> Proyecto práctico de infraestructura en la nube, resiliencia y alta disponibilidad desarrollado por **Ronald Villacorta**.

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

## Descripción del Proyecto

Este proyecto documenta la implementación paso a paso de una **arquitectura de alta disponibilidad (High Availability), tolerancia a fallos y auto-recuperación (Self-Healing)** desplegada en Amazon Web Services (AWS), diseñada bajo principios de arquitectura limpia, segmentación estricta de red y mínimo privilegio.

A lo largo del proyecto se abordan problemáticas críticas de infraestructura empresarial:
1. **Diseño de red perimetral Multi-AZ:** Segmentación en subredes públicas y privadas distribuidas en múltiples Zonas de Disponibilidad con VPC Endpoints para comunicación interna.
2. **Encadenamiento de Grupos de Seguridad (*Security Group Chaining*):** Aislamiento de capas de cómputo donde el backend solo acepta tráfico si proviene del Security Group del balanceador, eliminando dependencias de rangos IP estáticos.
3. **Enrutamiento inteligente de Capa 7 (ALB):** Distribución de tráfico hacia arquitecturas híbridas: microservicios sin servidor (*AWS Lambda*) mediante enrutamiento por rutas (*Path-Based Routing*) y servidores web tradicionales (*Nginx en EC2*) mediante enrutamiento por host/dominio.
4. **Gestión de DNS y Cifrado TLS de Extremo a Extremo:** Emisión de certificados SSL Wildcard mediante **AWS Certificate Manager (ACM)**, resolución eficiente con registros Alias de **Route 53** y redirección canónica forzada de HTTP (80) a HTTPS (443).
5. **Cómputo privado con Zero Trust (Sin puerto 22 SSH):** Despliegue de servidores en subredes privadas sin IP pública y administración remota cifrada mediante **AWS Systems Manager (SSM) Session Manager**.
6. **Resiliencia y Auto-Escalado (*Auto Scaling Group & Health Checks*):** Creación de Golden AMIs, definición de Launch Templates y configuración de grupos de auto-escalado capaces de detectar degradaciones en servicios web y reemplazar instancias de forma autónoma.

---

## Índice

1. [Arquitectura del Proyecto](#arquitectura-del-proyecto)
2. [Fase 1: Infraestructura de Red y VPC Multi-AZ](#fase-1-infraestructura-de-red-y-vpc-multi-az)
   - [1.1 Creación y Segmentación de la VPC](#11-creación-y-segmentación-de-la-vpc)
   - [1.2 Verificación de Recursos de Red Aprovisionados](#12-verificación-de-recursos-de-red-aprovisionados)
3. [Fase 2: Seguridad Perimetral y Encadenamiento (Security Group Chaining)](#fase-2-seguridad-perimetral-y-encadenamiento-security-group-chaining)
   - [2.1 Configuración del Security Group para el ALB](#21-configuración-del-security-group-para-el-alb)
4. [Fase 3: Integración Serverless con AWS Lambda](#fase-3-integración-serverless-con-aws-lambda)
   - [3.1 Creación de la Función Lambda](#31-creación-de-la-función-lambda)
   - [3.2 Versionado Inmutable y Creación de Alias](#32-versionado-inmutable-y-creación-de-alias)
   - [3.3 Creación del Target Group apuntando al Alias](#33-creación-del-target-group-apuntando-al-alias)
5. [Fase 4: Aprovisionamiento Inicial del Application Load Balancer (ALB)](#fase-4-aprovisionamiento-inicial-del-application-load-balancer-alb)
   - [4.1 Configuración Básica del Balanceador](#41-configuración-básica-del-balanceador)
   - [4.2 Asignación de Red y Subredes Públicas](#42-asignación-de-red-y-subredes-públicas)
   - [4.3 Asociación del Security Group del ALB](#43-asociación-del-security-group-del-alb)
   - [4.4 Listener HTTP (80) con Respuesta Fija de Respaldo](#44-listener-http-80-con-respuesta-fija-de-respaldo)
   - [4.5 Estado Activo del Balanceador y Prueba de Acceso](#45-estado-activo-del-balanceador-y-prueba-de-acceso)
6. [Fase 5: Enrutamiento Basado en Rutas (Path-Based Routing) para Lambda](#fase-5-enrutamiento-basado-en-rutas-path-based-routing-para-lambda)
   - [5.1 Configuración de Regla de Enrutamiento para Lambda](#51-configuración-de-regla-de-enrutamiento-para-lambda)
   - [5.2 Asignación de Prioridad en la Regla](#52-asignación-de-prioridad-en-la-regla)
   - [5.3 Diagnóstico: Descarga Inesperada de Archivo en Navegador](#53-diagnóstico-descarga-inesperada-de-archivo-en-navegador)
   - [5.4 Solución: Formato de Respuesta y Encabezados MIME](#54-solución-formato-de-respuesta-y-encabezados-mime)
   - [5.5 Verificación Exitosa de la Integración Serverless](#55-verificación-exitosa-de-la-integración-serverless)
7. [Fase 6: Gestión DNS con Route 53 y Certificado SSL en ACM](#fase-6-gestión-dns-con-route-53-y-certificado-ssl-en-acm)
   - [6.1 Dominio Alojado en Route 53](#61-dominio-alojado-en-route-53)
   - [6.2 Solicitud de Certificado Wildcard en ACM](#62-solicitud-de-certificado-wildcard-en-acm)
   - [6.3 Solicitud de Validación por DNS](#63-solicitud-de-validación-por-dns)
   - [6.4 Creación Automatizada de Registros CNAME en Route 53](#64-creación-automatizada-de-registros-cname-en-route-53)
   - [6.5 Emisión Exitosa del Certificado SSL](#65-emisión-exitosa-del-certificado-ssl)
   - [6.6 Persistencia de Registros CNAME para Renovación Automática](#66-persistencia-de-registros-cname-para-renovación-automática)
8. [Fase 7: Enrutamiento Apex con Alias Route 53 y Cifrado HTTPS](#fase-7-enrutamiento-apex-con-alias-route-53-y-cifrado-https)
   - [7.1 Registro Tipo A (Alias) hacia el ALB](#71-registro-tipo-a-alias-hacia-el-alb)
   - [7.2 Enrutamiento por Dominio en el Listener HTTP](#72-enrutamiento-por-dominio-en-el-listener-http)
   - [7.3 Verificación de Acceso mediante el Nombre de Dominio](#73-verificación-de-acceso-mediante-el-nombre-de-dominio)
   - [7.4 Habilitación del Listener HTTPS (443) con Certificado ACM](#74-habilitación-del-listener-https-443-con-certificado-acm)
   - [7.5 Redirección Canónica Permanente HTTP a HTTPS (301)](#75-redirección-canónica-permanente-http-a-https-301)
   - [7.6 Verificación de Tráfico Cifrado con Candado HTTPS](#76-verificación-de-tráfico-cifrado-con-candado-https)
9. [Fase 8: Cómputo Seguro en Subred Privada con AWS SSM](#fase-8-cómputo-seguro-en-subred-privada-con-aws-ssm)
   - [8.1 Security Group Específico para Instancias EC2](#81-security-group-específico-para-instancias-ec2)
   - [8.2 Aprovisionamiento de EC2 con Rol IAM para SSM](#82-aprovisionamiento-de-ec2-con-rol-iam-para-ssm)
   - [8.3 Conexión vía SSM Session Manager e Instalación de Nginx](#83-conexión-vía-ssm-session-manager-e-instalación-de-nginx)
   - [8.4 Creación del Target Group para Instancias EC2](#84-creación-del-target-group-para-instancias-ec2)
   - [8.5 Configuración de Regla HTTPS para el Target Group EC2](#85-configuración-de-regla-https-para-el-target-group-ec2)
   - [8.6 Validación de Tráfico hacia el Servidor Nginx](#86-validación-de-tráfico-hacia-el-servidor-nginx)
   - [8.7 Identificación de IP Privada de la Instancia](#87-identificación-de-ip-privada-de-la-instancia)
10. [Fase 9: Resiliencia, Health Checks y Auto-Recuperación con ASG](#fase-9-resiliencia-health-checks-y-auto-recuperación-con-asg)
   - [9.1 Creación de Golden AMI desde la Instancia Base](#91-creación-de-golden-ami-desde-la-instancia-base)
   - [9.2 Prueba de Detección de Fallo y Failover en Target Group](#92-prueba-de-detección-de-fallo-y-failover-en-target-group)
   - [9.3 Redirección Automática hacia Nodo Saludable](#93-redirección-automática-hacia-nodo-saludable)
   - [9.4 Creación del Launch Template](#94-creación-del-launch-template)
   - [9.5 Aprovisionamiento del Auto Scaling Group (ASG)](#95-aprovisionamiento-del-auto-scaling-group-asg)
   - [9.6 Dimensionamiento y Creación Automática de Instancias](#96-dimensionamiento-y-creación-automática-de-instancias)
   - [9.7 Verificación de Tags y Gestión por Auto Scaling](#97-verificación-de-tags-y-gestión-por-auto-scaling)
   - [9.8 Prueba de Auto-Recuperación (Self-Healing) ante Caída de Servicio](#98-prueba-de-auto-recuperación-self-healing-ante-caída-de-servicio)
   - [9.9 Reemplazo Automático de Instancia Degradada](#99-reemplazo-automático-de-instancia-degradada)
   - [9.10 Flota Elástica Activa en el Application Load Balancer](#910-flota-elástica-activa-en-el-application-load-balancer)
11. [Decisiones Técnicas Relevantes](#decisiones-técnicas-relevantes)
12. [Problemas Encontrados y Lecciones Aprendidas (Troubleshooting)](#problemas-encontrados-y-lecciones-aprendidas-troubleshooting)
13. [Posibles Mejoras y Roadmap](#posibles-mejoras-y-roadmap)

---

## Arquitectura del Proyecto

El siguiente diagrama ilustra la arquitectura de alta disponibilidad, seguridad perimetral y desacoplamiento implementada en AWS:

![Arquitectura de Alta Disponibilidad en AWS](./Arquitectura%20AWS.png)

### Flujo de Tráfico y Componentes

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

## Fase 1: Infraestructura de Red y VPC Multi-AZ

### 1.1 Creación y Segmentación de la VPC

Para garantizar alta disponibilidad frente a desastres en centros de datos completos, se diseñó una **VPC personalizada distribuida en 2 Zonas de Disponibilidad (Multi-AZ)**:
* **2 Subredes Públicas:** Asignadas una a cada AZ para alojar exclusivamente los nodos públicos del Application Load Balancer y la salida a internet.
* **4 Subredes Privadas:** Dos por cada AZ, dedicadas al aislamiento estricto de las cargas de cómputo y servicios de backend.
* **Internet Gateway Regional:** Punto de entrada para el tráfico de clientes externos hacia el balanceador.
* **Resolución y Nombres de Dominio DNS:** Habilitación explícita de `enableDnsHostnames` y `enableDnsSupport` para permitir la comunicación interna por nombres entre servicios de la VPC.
* **VPC Endpoints:** Configurados para permitir la interacción segura y privada con APIs de servicios AWS sin transitar por internet.

![Creación de VPC con Subredes Públicas y Privadas en 2 Zonas de Disponibilidad](images/create_vpc.png)

### 1.2 Verificación de Recursos de Red Aprovisionados

Se comprueba la creación correcta del árbol de red completo: la VPC personalizada con sus tablas de ruteo asociadas, subredes públicas con salida al Internet Gateway y subredes privadas aisladas del acceso público directo.

![Verificación de VPC y recursos de red creados exitosamente](images/vpc_created.png)

---

## Fase 2: Seguridad Perimetral y Encadenamiento (Security Group Chaining)

### 2.1 Configuración del Security Group para el ALB

Nunca debe utilizarse el Security Group por defecto (`default`) de una VPC en entornos de producción, ya que suele contener reglas genéricas o compartidas. Se creó un grupo de seguridad dedicado para el balanceador (`alb-sg`):

* **Reglas de Entrada (Inbound):** Se habilitan los puertos `80` (HTTP) y `443` (HTTPS) abiertos al tráfico público general (`0.0.0.0/0`).
* **Reglas de Salida (Outbound):** Aplicando el principio de **menor privilegio**, el tráfico de salida no se deja abierto arbitrariamente, sino que se restringe hacia las IPs de las subredes privadas o directamente hacia el Security Group de las instancias de destino mediante **Security Group Chaining**.

![Configuración del Security Group para el Application Load Balancer](images/alb_sg.png)

---

## Fase 3: Integración Serverless con AWS Lambda

### 3.1 Creación de la Función Lambda

El Application Load Balancer permite balancear y enrutar tráfico tanto a instancias como a funciones sin servidor. Se procedió a crear la función en **AWS Lambda** para actuar como backend de microservicio.

![Creación de la función AWS Lambda](images/lambda_created.png)

### 3.2 Versionado Inmutable y Creación de Alias

En entornos profesionales, nunca se debe vincular un balanceador de carga directamente a la versión mutable `$LATEST` de una función Lambda.

* Se publicó una **versión inmutable** numerada de la función.
* Se configuró un **Alias de Lambda** (por ejemplo, `prod`). De esta manera, el ALB apunta de forma fija al Alias. Ante futuras actualizaciones de código, únicamente se modifica el puntero del Alias, garantizando despliegues continuos sin interrupciones ni modificaciones en el balanceador.

![Publicación de versión inmutable y creación de Alias en Lambda](images/lambda_version.png)

### 3.3 Creación del Target Group apuntando al Alias

Para que el ALB pueda remitir solicitudes hacia Lambda, se creó un **Target Group** con tipo de destino *Lambda function*. En la configuración se especificó el **Alias** creado en el paso anterior.

![Creación del Target Group para AWS Lambda utilizando el Alias](images/tg-lambda.png)

---

## Fase 4: Aprovisionamiento Inicial del Application Load Balancer (ALB)

### 4.1 Configuración Básica del Balanceador

Se inició el asistente de creación del Application Load Balancer seleccionando el esquema orientado a internet (*Internet-facing*) y la familia de direcciones IPv4.

![Configuración básica del Application Load Balancer](images/basic_alb.png)

### 4.2 Asignación de Red y Subredes Públicas

Un ALB requiere operar como mínimo en dos Zonas de Disponibilidad para ofrecer redundancia física. Se asoció la VPC creada y se seleccionaron las **2 subredes públicas** correspondientes a cada AZ.

![Selección de VPC y subredes públicas en múltiples AZs para el ALB](images/network_alb.png)

### 4.3 Asociación del Security Group del ALB

Se vinculó el grupo de seguridad `alb-sg` previamente configurado, asegurando que el balanceador únicamente admita conexiones a través de los puertos autorizados (80 y 443).

![Asignación del Security Group dedicado al balanceador](images/sg_alb_conf.png)

### 4.4 Listener HTTP (80) con Respuesta Fija de Respaldo

Se configuró el primer listener en el puerto HTTP `80`:
* **Acción por Defecto (Default Action):** En lugar de responder con errores `404` o `500` que generan alertas erróneas en herramientas de monitoreo y logs de seguridad, se implementó una **Fixed Response** con código HTTP `250` y el mensaje *"Recurso no disponible!"*.
* Esta regla actúa como captura de contingencia (*catch-all*) para cualquier solicitud que no cumpla con las condiciones de enrutamiento establecidas.

![Configuración del listener HTTP 80 con respuesta fija personalizada](images/listener_80.png)

### 4.5 Estado Activo del Balanceador y Prueba de Acceso

Una vez completado el aprovisionamiento, el ALB pasa a estado `Active` y proporciona su nombre de DNS canónico generado por AWS (`*.elb.amazonaws.com`).

![Application Load Balancer aprovisionado y en estado activo](images/created_alb.png)

Al ingresar a través del navegador web utilizando el DNS del ALB mediante HTTP en el puerto 80, se comprueba la respuesta fija configurada (`Recurso no disponible!`), mostrando la advertencia natural de sitio no seguro (HTTP sin TLS).

![Respuesta fija del balanceador observada en el navegador web](images/salida_alb_http.png)

---

## Fase 5: Enrutamiento Basado en Rutas (Path-Based Routing) para Lambda

### 5.1 Configuración de Regla de Enrutamiento para Lambda

Para enrutar tráfico hacia la función Serverless, se accede a la gestión de reglas del listener en el ALB y se añade una nueva directiva de enrutamiento.

![Adición de una nueva regla de listener en el balanceador](images/add_rule.png)

Se establece la condición de ruta (*Path pattern*): cuando una solicitud entrante coincida con `/lambda` o `/lambda/`, el balanceador reenviará el tráfico al Target Group de Lambda.

![Configuración de condición de ruta /lambda hacia el Target Group](images/rule_lambda.png)

### 5.2 Asignación de Prioridad en la Regla

Se asignó una **prioridad de 100** a la regla. En administración de infraestructura es una buena práctica utilizar valores numéricos espaciados (10, 20, 100) en lugar de números consecutivos (1, 2, 3), lo que otorga flexibilidad para insertar reglas intermedias a futuro sin necesidad de reordenar las directivas existentes.

![Asignación de prioridad 100 a la regla de enrutamiento](images/priority_rule.png)

### 5.3 Diagnóstico: Descarga Inesperada de Archivo en Navegador

Al probar el acceso a la ruta `/lambda` en el navegador, se presentó una falla: el cliente web descargó automáticamente un archivo de texto plano en lugar de renderizar la página HTML.

![Navegador web descargando archivo en lugar de renderizar HTML](images/download_lambda.png)

* **Causa Raíz:** El Application Load Balancer opera en Capa 7 y entrega la respuesta del backend tal como este la estructura. La función Lambda original devolvía una cadena de texto sin los encabezados HTTP adecuados. Al carecer de `Content-Type: text/html`, el navegador interpretó la respuesta como un flujo binario/genérico y forzó la descarga local.

### 5.4 Solución: Formato de Respuesta y Encabezados MIME

Se modificó la función Lambda para respetar el contrato de integración esperado por el balanceador, estructurando el código de estado `200` y el encabezado `Content-Type: text/html; charset=utf-8`:

```python
def lambda_handler(event, context):
    html = "<h1>Servicio Serverless Activo - AWS Lambda + ALB</h1>"
    return {
        "statusCode": 200,
        "statusDescription": "200 OK",
        "isBase64Encoded": False,
        "headers": {
            "Content-Type": "text/html; charset=utf-8"
        },
        "body": html
    }
```

![Actualización del código Lambda estructurando encabezados HTTP y Content-Type](images/solution_lambda.png)

### 5.5 Verificación Exitosa de la Integración Serverless

Tras la actualización del código en Lambda, el navegador procesa los encabezados correctamente y renderiza el contenido HTML de forma inmediata sin forzar descargas.

![Renderizado exitoso de la respuesta HTML servida por Lambda](images/http_lambda_succes.png)

En la consola de AWS se confirma la directiva completa del balanceador operando sobre el Target Group de Lambda.

![Resumen de la regla de enrutamiento hacia Lambda operando en el ALB](images/complete_lambda_alb.png)

---

## Fase 6: Gestión DNS con Route 53 y Certificado SSL en ACM

Para migrar de HTTP plano hacia un canal seguro HTTPS, se requiere un nombre de dominio y un certificado digital emitido por una entidad de certificación confiable.

### 6.1 Dominio Alojado en Route 53

Se cuenta con una zona alojada pública configurada en **Amazon Route 53** para la gestión de registros DNS.

![Zona alojada del dominio gestionada en Amazon Route 53](images/dominio_route53.png)

### 6.2 Solicitud de Certificado Wildcard en ACM

Se ingresó a **AWS Certificate Manager (ACM)** para solicitar un certificado público de tipo **Wildcard**, el cual cubre tanto el dominio raíz como cualquier subdominio de primer nivel (`ejemplo.com` y `*.ejemplo.com`).

![Solicitud de certificado público Wildcard en AWS Certificate Manager](images/register_domain.png)

### 6.3 Solicitud de Validación por DNS

Para validar la propiedad del dominio, ACM ofrece validación por correo o validación por DNS. Se seleccionó **DNS Validation** por ser el mecanismo más robusto, automatizable y compatible con renovaciones desatendidas.

![Selección de método de validación por registros DNS](images/domain_request.png)

### 6.4 Creación Automatizada de Registros CNAME en Route 53

Al residir la zona en Route 53, la consola de ACM permite la inserción directa del registro `CNAME` de validación con un solo clic (*Create records in Route 53*), evitando la necesidad de copiar valores de forma manual. Como el certificado es Wildcard para el mismo dominio, un único registro CNAME valida tanto la raíz como los subdominios.

![Creación automática del registro de validación CNAME en Route 53](images/validate_certificate_route53.png)

### 6.5 Emisión Exitosa del Certificado SSL

Una vez propagado el registro DNS en Route 53, ACM valida la propiedad del dominio y cambia el estado del certificado a **Issued** (Emitido), quedando listo para ser utilizado por balanceadores o distribuciones CloudFront.

![Certificado SSL emitido correctamente en estado Issued](images/issue_certificate.png)

### 6.6 Persistencia de Registros CNAME para Renovación Automática

En la consola de Route 53 se constata la presencia del registro `CNAME` creado por ACM. **Este registro no debe eliminarse**, ya que AWS lo utiliza de forma periódica y silenciosa para renovar el certificado SSL automáticamente cada 13 meses sin requerir intervención humana.

![Registro CNAME de validación persistente en la zona de Route 53](images/certifies_in_route53.png)

---

## Fase 7: Enrutamiento Apex con Alias Route 53 y Cifrado HTTPS

### 7.1 Registro Tipo A (Alias) hacia el ALB

El estándar DNS (RFC 1034) prohíbe el uso de registros `CNAME` en el ápice o raíz de un dominio (*Zone Apex*, por ejemplo `dominio.com`). Para apuntar el dominio raíz hacia el balanceador sin romper el estándar, se utilizó un **Registro Tipo A con funcionalidad Alias** de Route 53:

* Un registro Alias no apunta a un nombre externo como un CNAME; Route 53 reconoce internamente el recurso AWS (en este caso el ALB) y resuelve directamente sus direcciones IP públicas a los clientes sin latencia adicional.
* Además, protege el DNS por defecto del balanceador, permitiendo abstraer los nombres de infraestructura interna.

![Creación de registro Tipo A con Alias apuntando al Application Load Balancer](images/DnsRoute53_alias_DnsALB.png)

### 7.2 Enrutamiento por Dominio en el Listener HTTP

Se actualizaron las reglas del listener HTTP (80) para admitir peticiones orientadas específicamente al nombre de dominio configurado en Route 53.

![Actualización de reglas para tráfico orientado al nombre de dominio](images/http_dnsRoute.png)

### 7.3 Verificación de Acceso mediante el Nombre de Dominio

Se realiza una prueba de conexión en el navegador utilizando el dominio personalizado; la petición se resuelve mediante Route 53 hacia el ALB y devuelve la respuesta fija esperada.

![Acceso funcional a través del nombre de dominio configurado](images/web_dnsRoute53.png)

### 7.4 Habilitación del Listener HTTPS (443) con Certificado ACM

Con el certificado emitido en ACM, se procedió a habilitar el listener seguro en el puerto `443` (HTTPS):
* Se asoció el certificado SSL emitido por ACM.
* Se configuró el Target Group de Lambda y la respuesta fija para peticiones no contempladas.

![Configuración del listener HTTPS 443 con certificado SSL en el ALB](images/https_listener_alb.png)

### 7.5 Redirección Canónica Permanente HTTP a HTTPS (301)

Por seguridad y buenas prácticas de cumplimiento, no se debe permitir tráfico plano en el puerto 80. Se eliminaron las reglas de respuesta directa en el listener 80 y se reconfiguró su acción por defecto para ejecutar una **Redirección HTTP 301 (Permanent Redirect)** forzando todo el tráfico hacia el listener HTTPS (puerto 443).

![Configuración de redirección HTTP 301 automática hacia HTTPS 443](images/http_to_https_alb.png)

La consola del balanceador refleja la configuración final optimizada: el puerto 80 redirige incondicionalmente a HTTPS 443, donde residen las reglas de enrutamiento seguras.

![Estructura final de listeners en el Application Load Balancer](images/alb_final_listener.png)

### 7.6 Verificación de Tráfico Cifrado con Candado HTTPS

Al acceder a través del navegador, la conexión se actualiza automáticamente a HTTPS, mostrando el candado de seguridad y validando el cifrado de la sesión.

![Navegación segura con certificado SSL activo y validado](images/web_https.png)

---

## Fase 8: Cómputo Seguro en Subred Privada con AWS SSM

### 8.1 Security Group Específico para Instancias EC2

Para el nivel de cómputo de servidores web, se configuró un Security Group independiente (`ec2-sg`):
* **Regla de Entrada (Inbound):** Puerto `80` (HTTP) admitiendo como origen **únicamente el Security Group del ALB** (`sg-alb`). Ninguna máquina ni cliente de internet puede enviar tráfico directamente a la instancia.
* **Regla de Salida (Outbound):** Salida total para descarga de paquetes y comunicación saliente hacia endpoints.

![Configuración del Security Group para instancias EC2 con origen exclusivo en ALB](images/sg_ec2.png)

### 8.2 Aprovisionamiento de EC2 con Rol IAM para SSM

Se desplegó una instancia Amazon EC2 en una de las subredes privadas respetando una política de **cero puertos de administración expuestos (Zero Port 22 SSH)**:

* No se le asignó dirección IP pública.
* Se le asoció un **IAM Instance Profile** con la política `AmazonSSMManagedInstanceCore`.
* En el script de inicio (*User Data*), se instaló y activó el agente de AWS Systems Manager:
  ```bash
  #!/bin/bash
  snap install amazon-ssm-agent --classic
  systemctl start snap.amazon-ssm-agent.amazon-ssm-agent.service
  ```

![Instancia EC2 aprovisionada en subred privada con IAM Instance Profile de SSM](images/instannce_created_ssm.png)

### 8.3 Conexión vía SSM Session Manager e Instalación de Nginx

En lugar de requerir clientes SSH, llaves privadas `.pem` o túneles mediante servidores Bastion, se inició sesión administrativa segura a través de **AWS Systems Manager Session Manager**:

```bash
aws ssm start-session --target i-000b5bde02d5e5783
```

Una vez dentro de la terminal cifrada, se instaló el servidor web **Nginx** para procesar peticiones en el puerto 80.

![Sesión interactiva abierta mediante AWS SSM e instalación de Nginx](images/nginx_ec2.png)

### 8.4 Creación del Target Group para Instancias EC2

Se creó un Target Group de tipo **Instances** (`ec2-tg`) configurado sobre el protocolo HTTP en el puerto 80 con sus respectivos sondeos de salud (*Health Checks*).

![Creación del Target Group para instancias de cómputo EC2](images/ec2-tg.png)

### 8.5 Configuración de Regla HTTPS para el Target Group EC2

En el listener HTTPS (443) del ALB, se añadió una regla de enrutamiento basada en host: cuando la petición se realice hacia el dominio principal, el balanceador redirigirá el tráfico al Target Group `ec2-tg`.

![Adición de regla HTTPS en el balanceador enrutando tráfico al Target Group EC2](images/alb-ec2-https.png)

### 8.6 Validación de Tráfico hacia el Servidor Nginx

Al ingresar al dominio mediante HTTPS, el ALB descifra el tráfico TLS y lo reenvía internamente por el puerto 80 hacia la instancia privada, sirviendo la página de bienvenida de Nginx exitosamente.

![Acceso exitoso al servidor Nginx privado mediante HTTPS a través del ALB](images/alb-https-ec2-tg.png)

### 8.7 Identificación de IP Privada de la Instancia

Se personalizó el archivo `/var/www/html/index.html` del servidor Nginx para reflejar la dirección IP privada interna de la instancia. Esto permite verificar visualmente qué nodo físico específico está respondiendo a las peticiones del balanceador.

![Página web modificada reflejando la IP privada interna de la instancia EC2](images/ip-index-nginx.png)

---

## Fase 9: Resiliencia, Health Checks y Auto-Recuperación con ASG

### 9.1 Creación de Golden AMI desde la Instancia Base

Para escalar horizontalmente de manera confiable, se generó una **Amazon Machine Image (AMI)** a partir de la instancia configurada, garantizando que los nuevos servidores nazcan con Nginx, el agente SSM y las configuraciones del sistema preinstaladas.

![Creación de una Golden AMI a partir de la instancia EC2 configurada](images/ami-ec2.png)

### 9.2 Prueba de Detección de Fallo y Failover en Target Group

Se aprovisionó una segunda instancia basada en la AMI en la otra Zona de Disponibilidad y se registró en el Target Group. Para poner a prueba la tolerancia a fallos del balanceador:
* Se detuvo deliberadamente el servicio web Nginx en una de las instancias.
* El sondeo de salud del ALB envió 5 peticiones consecutivas cada 30 segundos; al no recibir respuesta HTTP 200, marcó automáticamente el nodo como **Unhealthy**.

![Detección de fallo en sondeo de salud: instancia marcada como Unhealthy](images/tg-fallo.png)

### 9.3 Redirección Automática hacia Nodo Saludable

Al quedar una instancia fuera de servicio, el ALB drenó el tráfico de la máquina degradada y canalizó el 100% de las nuevas solicitudes hacia el nodo saludable (*Healthy*) en la otra Zona de Disponibilidad, manteniendo la continuidad operativa sin caídas.

![Failover inmediato del balanceador hacia la instancia saludable disponible](images/health.ec2.png)

### 9.4 Creación del Launch Template

Para automatizar el ciclo de vida de la flota se construyó un **Launch Template**:
* Se seleccionó la Golden AMI generada.
* Se asoció el Security Group `ec2-sg` y el perfil IAM de SSM.
* **Buena Práctica:** No se definió ninguna subred estática en la plantilla de lanzamiento; la ubicación de red se delega al Auto Scaling Group para permitir despliegues multi-zona dinámicos.

![Creación del Launch Template utilizando la Golden AMI y perfiles de seguridad](images/launch-t.png)

### 9.5 Aprovisionamiento del Auto Scaling Group (ASG)

Se creó el **Auto Scaling Group** integrándolo con la VPC, distribuyéndolo a lo largo de las subredes privadas de las 2 Zonas de Disponibilidad y vinculándolo directamente al Target Group del balanceador. Se activaron los **Health Checks del ALB** con un periodo de gracia (*Grace Period*) de **220 segundos** para permitir el arranque completo de los servicios antes de evaluar la salud de cada instancia.

![Aprovisionamiento del Auto Scaling Group con integración de Health Checks del ALB](images/asg_created.png)

### 9.6 Dimensionamiento y Creación Automática de Instancias

Se establecieron las políticas de capacidad del grupo:
* **Capacidad Deseada (*Desired Capacity*):** `2`
* **Capacidad Mínima (*Minimum Capacity*):** `1`
* **Capacidad Máxima (*Maximum Capacity*):** `3`

El ASG aprovisionó inmediatamente las dos instancias requeridas de forma simétrica entre las Zonas de Disponibilidad.

![Definición de capacidades mínima, deseada y máxima en el ASG](images/asg_instance.png)

### 9.7 Verificación de Tags y Gestión por Auto Scaling

Al inspeccionar las instancias en la consola de EC2, se comprueba que han sido creadas automáticamente por el Auto Scaling Group mediante las etiquetas (*Tags*) de administración asignadas por el servicio.

![Instancias EC2 etiquetadas y gobernadas activamente por el Auto Scaling Group](images/asg_ec2.png)

### 9.8 Prueba de Auto-Recuperación (Self-Healing) ante Caída de Servicio

Para comprobar la capacidad de auto-recuperación de la arquitectura:
* Se detuvo intencionalmente el servicio Nginx en una de las instancias gestionadas por el ASG.
* El balanceador de carga detectó la degradación del health check y notificó al Auto Scaling Group.

![Simulación de falla deteniendo el servicio web Nginx en una instancia activa](images/nginx_failed.png)

### 9.9 Reemplazo Automático de Instancia Degradada

El Auto Scaling Group detectó el estado no saludable de la máquina, inició su terminación controlada y aprovisionó inmediatamente un nuevo servidor en su reemplazo basado en el Launch Template.

![Auto Scaling Group terminando la instancia fallida y creando una nueva instancia sana](images/asg_recupered.png)

### 9.10 Flota Elástica Activa en el Application Load Balancer

Desde la consola del Application Load Balancer se confirma que la nueva instancia aprovisionada por el ASG completó satisfactoriamente los sondeos de salud y fue registrada en el Target Group, restableciendo la capacidad deseada sin intervención humana.

![Flota de instancias saludables gestionada y balanceada de manera elástica](images/alb_asg.png)

---

## Decisiones Técnicas Relevantes

| Decisión Técnica | Justificación y Beneficio |
|---|---|
| **Arquitectura Multi-AZ en 2 Zonas** | Elimina puntos únicos de fallo (SPOF) a nivel de infraestructura física, garantizando tolerancia ante contingencias en centros de datos completos de AWS. |
| **Instancias en Subredes Privadas** | Reduce la superficie de ataque al no asignar direcciones IPv4 públicas a los servidores de backend. |
| **Administración mediante AWS SSM** | Prescinde de la apertura del puerto 22 SSH hacia internet, elimina la administración y riesgo de filtración de llaves `.pem`, y centraliza las auditorías de acceso en CloudTrail. |
| **Security Group Chaining** | Las reglas de firewall enlazan IDs de Security Groups en lugar de bloques CIDR estáticos, adaptándose de forma elástica a la creación y destrucción de instancias en el ASG. |
| **Respuesta Fija (Fixed Response 250)** | Captura peticiones no coincidentes en el balanceador evitando códigos de error 4xx o 5xx que saturen de falsos positivos los tableros de monitoreo. |
| **Intervalos de Prioridad (100)** | Establece una convención de numeración espaciada en las directivas del listener, facilitando la inserción de nuevas reglas intermedias sin reordenamientos. |
| **Alias de AWS Lambda** | Permite que el balanceador apunte a un puntero inmutable de producción, habilitando actualizaciones de código continuas y rollbacks instantáneos. |
| **Registros Tipo A (Alias) en Route 53** | Cumple con el estándar RFC 1034 al evitar el uso de CNAMEs en el Zone Apex, resolviendo internamente las IPs del balanceador sin costo de consulta adicional. |
| **Terminación SSL/TLS (SSL Offloading)** | Centraliza el cifrado HTTPS en el ALB con certificados gestionados por ACM, aliviando la carga de cómputo por criptografía en los servidores Nginx. |
| **Grace Period de 220s en ASG** | Otorga una ventana de tiempo suficiente para la inicialización del sistema operativo y arranque de Nginx antes de que los health checks inicien la evaluación. |

---

## Problemas Encontrados y Lecciones Aprendidas (Troubleshooting)

### 1. Descarga automática de archivos en navegador con AWS Lambda y ALB
* **Problema:** Al consultar la ruta `/lambda`, el cliente web descargaba un archivo en texto plano en lugar de visualizar la página web.
* **Causa:** El ALB actúa como un proxy Capa 7 que no infiere tipos MIME automáticamente. Al no retornar un objeto estructurado con el encabezado `Content-Type: text/html`, el navegador interpretó el payload como contenido binario/descargable.
* **Solución:** Se formalizó la respuesta de la función Lambda retornando un diccionario con `"statusCode": 200`, `"headers": {"Content-Type": "text/html; charset=utf-8"}` y el cuerpo HTML en `"body"`.

### 2. Incompatibilidad de CNAME en el Dominio Raíz (Zone Apex)
* **Problema:** No es posible crear un registro CNAME en el vértice de la zona DNS (`ejemplo.com`) para apuntar al balanceador sin violar las especificaciones DNS.
* **Causa:** El estándar RFC 1034 prohíbe que un registro CNAME coexista con otros registros indispensables del dominio raíz (como SOA y NS).
* **Solución:** Se implementó un registro de tipo **A (Alias)** en Route 53, permitiendo mapear el Zone Apex directamente hacia el recurso ALB de forma transparente y optimizada.

### 3. Redirección Insegura en Puerto 80
* **Problema:** Peticiones HTTP iniciales al balanceador navegaban sin cifrar o generaban alertas de advertencia en los clientes.
* **Causa:** Los listeners 80 y 443 operaban de manera aislada sin directivas de actualización de protocolo.
* **Solución:** Se reconfiguró la regla por defecto del listener 80 como una redirección permanente **HTTP 301** apuntando al puerto 443 con protocolo HTTPS, preservando la ruta y argumentos originales de la solicitud.

### 4. Detección y Comportamiento de Health Checks en Target Groups
* **Problema:** En pruebas de caída de servicios, surgía la duda de por qué un balanceador podría remitir tráfico a instancias marcadas como *Unhealthy*.
* **Causa:** Por diseño de resiliencia (*Failsafe Open*), si **todas** las instancias de un Target Group fallan simultáneamente los health checks, el ALB distribuye el tráfico entre todos los nodos no saludables en lugar de responder inmediatamente con un error 503 a todos los usuarios, maximizando las probabilidades de procesamiento. Cuando al menos una instancia está sana (*Healthy*), el tráfico se canaliza con exclusividad a los nodos sanos.

---

## Posibles Mejoras y Roadmap

Para continuar elevando esta infraestructura hacia un estándar 100% de producción empresarial:

1. **Automatización Integral con Terraform (IaC):**  
   Codificar la totalidad de los recursos demostrados (VPC, ALB, ASG, Launch Template, Target Groups, Route 53 y ACM) en código HCL modular y reutilizable.
2. **Protección Perimetral con AWS WAF:**  
   Asociar una Web Application Firewall (WAF) al Application Load Balancer con reglas administradas de AWS (*Core Rule Set*, protección contra inyecciones SQL y mitigación de ataques de denegación de servicio Layer 7).
3. **Métricas y Alarmas en Amazon CloudWatch:**  
   Definir alarmas para métricas clave del balanceador (`HTTPCode_Target_5XX_Count`, `TargetResponseTime`, `UnHealthyHostCount`) con notificaciones automatizadas vía Amazon SNS.
4. **Almacenamiento Compartido con Amazon EFS:**  
   Montar un sistema de archivos elástico y distribuido en las instancias EC2 privadas para centralizar el contenido de Nginx de forma sincronizada entre todas las Zonas de Disponibilidad.
5. **Políticas de Escalado Dinámico Basadas en Demanda:**  
   Configurar políticas de escalado por seguimiento de objetivos (*Target Tracking Scaling Policies*) en el ASG basadas en el número de solicitudes por segundo por nodo (`ALBRequestCountPerTarget`).

---

## Referencias

- [AWS Documentation — What is an Application Load Balancer?](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [AWS Documentation — Auto Scaling Groups](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-groups.html)
- [AWS Documentation — Using AWS Lambda with an Application Load Balancer](https://docs.aws.amazon.com/lambda/latest/dg/services-alb.html)
- [AWS Systems Manager — Session Manager User Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Amazon Route 53 — Choosing Between Alias and Non-Alias Records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html)
- [AWS Certificate Manager — DNS Validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
