# Aplicación de gestión de drones

Wiki del proyecto **Gestión de Drones**, migrado de una arquitectura **MVC** a una **arquitectura hexagonal** (puertos y adaptadores).

> **Materia:** <nombre de la materia> · **Institución:** <institución>
> **Integrantes:** <nombres>

---

## Navegación

| Sección | Qué encontrarás |
|---|---|
| [Arquitectura Hexagonal](Arquitectura-Hexagonal) | Qué es, reglas de dependencia y por qué se usó |
| [Diagramas](Diagramas) | Diagrama de la arquitectura y flujos principales |
| [Capas y Componentes](Capas-y-Componentes) | Responsabilidad de cada capa, puerto y adaptador |
| [Casos de Uso](Casos-de-Uso) | Los 5 casos de uso del dron |
| [Patrones de Diseño](Patrones-de-Diseno) | Singleton, Factory e inyección de dependencias |
| [Estructura del Proyecto](Estructura-del-Proyecto) | Paquetes y carpetas |
| [Migración de MVC a Hexagonal](Migracion-MVC-a-Hexagonal) | Qué cambió y por qué |
| [Base de Datos y Configuración](Base-de-Datos-y-Configuracion) | PostgreSQL, scripts SQL y archivo `.env` |
| [Guía de Instalación](Guia-de-Instalacion) | Cómo ejecutar el proyecto |
| [Pruebas](Pruebas) | Estrategia de pruebas |
| [Glosario](Glosario) | Términos usados en la wiki |

---
## Video Funcionalidad de la aplicación

https://youtu.be/76qKDAMZRt0

## Resumen del proyecto

- **Dominio:** `Dron` (abstracto), `Agricultura`, `Vigilancia`, `Piloto`, `Sensor`, `Mision`.
- **Casos de uso:** registrar, listar uno, listar varios, actualizar y eliminar dron.
- **Adaptador de entrada:** interfaz JavaFX (`DronTecnologia` + `DronAdaptador`).
- **Adaptador de salida:** persistencia JDBC con PostgreSQL (`PostgresDronRepository`).
- **Patrones:** Singleton (`ConexionBD`) e inyección de dependencias (`AppDron`).
