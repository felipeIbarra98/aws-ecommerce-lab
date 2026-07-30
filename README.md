# Arquitectura segura en AWS para una aplicación web

Laboratorio práctico desarrollado en **AWS Academy Learner Lab** para diseñar, implementar y documentar una infraestructura web segmentada, con controles de seguridad en red, cómputo y almacenamiento.

**Estado:** completado  
**Entorno:** AWS Academy Learner Lab  
**Año:** 2025  
**Enfoque:** Cloud Security, redes y arquitectura AWS

> Este repositorio presenta un caso técnico documentado. Los recursos temporales del laboratorio y los archivos originales de configuración ya no se conservan; la evidencia disponible corresponde al informe técnico y al diagrama de arquitectura extraído de dicho informe.

## Objetivo

Diseñar una arquitectura segura para una aplicación web de comercio electrónico, separando la capa web de la capa de datos y aplicando principios de segmentación, mínimo privilegio, trazabilidad y defensa en profundidad.

## Arquitectura implementada

![Diagrama de arquitectura AWS](assets/aws-secure-web-architecture.png)

La infraestructura documentada incluye:

| Componente | Implementación |
| --- | --- |
| Red | VPC personalizada `10.0.0.0/16` |
| Segmentación | Dos subredes públicas y dos privadas distribuidas entre `us-east-1a` y `us-east-1b` |
| Acceso a Internet | Internet Gateway para las subredes públicas |
| Salida privada | NAT Gateway para permitir actualizaciones desde la subred privada |
| Capa web | Dos instancias EC2 con Amazon Linux 2023 y Apache |
| Capa de datos | Instancia EC2 privada con MariaDB, sin dirección IP pública |
| Acceso administrativo | Conexión por salto desde una instancia pública hacia la instancia privada |
| Almacenamiento | Buckets S3 con versionado, cifrado SSE-S3 y registro de accesos |

## Controles de seguridad aplicados

- Separación de recursos entre subredes públicas y privadas.
- Restricción de SSH a una dirección de administración.
- Acceso a MariaDB permitido solamente desde la capa web mediante Security Groups.
- NACL diferenciadas para subredes públicas y privadas.
- Base de datos sin exposición directa a Internet.
- Cifrado en reposo y versionado de objetos en Amazon S3.
- Registro de accesos de S3 en un bucket de auditoría independiente.
- Validación de conectividad mediante acceso controlado por jump host.

## Validaciones realizadas

- Acceso HTTP a las dos instancias web.
- Instalación y ejecución de Apache en Amazon Linux.
- Instalación y ejecución de MariaDB en la instancia privada.
- Conexión a MariaDB desde la capa web utilizando la dirección privada.
- Acceso SSH a la instancia privada mediante una instancia pública.
- Comprobación del versionado y cifrado de objetos en S3.
- Comprobación de la generación de logs de acceso en el bucket de auditoría.

## Restricciones del laboratorio

AWS Academy Learner Lab restringía determinadas acciones administrativas. Durante la práctica no fue posible:

- Crear usuarios IAM adicionales.
- Aplicar una política pública al bucket del sitio estático debido a restricciones de `access-analyzer:ValidatePolicy`.

Estas limitaciones se documentaron como parte del ejercicio. El laboratorio tampoco incluyó balanceador de carga, Auto Scaling ni replicación de la base de datos; por tanto, se presenta como una **arquitectura web segura y distribuida entre dos zonas de disponibilidad**, no como una plataforma productiva de alta disponibilidad completa.

## Evidencia disponible

- [Informe técnico sanitizado](docs/aws-secure-web-architecture-report.pdf)
- [Diagrama de arquitectura](assets/aws-secure-web-architecture.png)

El informe conserva el proceso, las configuraciones y las pruebas realizadas. Las credenciales temporales utilizadas durante el laboratorio fueron eliminadas de la versión pública.

## Competencias demostradas

- Diseño de redes en AWS.
- VPC, subredes, tablas de enrutamiento, Internet Gateway y NAT Gateway.
- EC2, S3, Security Groups y Network ACL.
- Segmentación de capas web y datos.
- Administración básica de Amazon Linux, Apache y MariaDB.
- Aplicación de controles de seguridad y documentación técnica.
- Diagnóstico de restricciones en entornos administrados de AWS.

## Autor

**Adrián Felipe Ibarra López**  
Ingeniero electrónico orientado a Cloud, DevOps y seguridad de infraestructura.

- [GitHub](https://github.com/felipeIbarra98)
- [LinkedIn](https://www.linkedin.com/in/adrian-felipe-ibarra-lopez)
- [Insignias verificadas en Credly](https://www.credly.com/users/adrian-felipe-ibarra-lopez)
