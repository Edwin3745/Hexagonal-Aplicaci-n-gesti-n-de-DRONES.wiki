# Aplicación de gestión de drones

Wiki del proyecto **Gestión de Drones**, migrado de una arquitectura **MVC** a una **arquitectura hexagonal** (puertos y adaptadores), e integrado con una **API meteorológica externa** mediante los patrones **Observer** y **Chain of Responsibility**.

> **Materia:** INGENIERIA DE SOFTWARE 2 · **Institución:** POLITÉCNICO GRANCOLOMBIANO
> **Integrantes:** Edwin Reyes, Darikson Camargo

---

## Navegación

| Sección | Qué encontrarás |
|---|---|
| [Arquitectura Hexagonal](Arquitectura-Hexagonal) | Qué es, reglas de dependencia y por qué se usó |
| [Diagramas](Diagramas) | Diagrama de la arquitectura hexagonal, diagrama de dominio y diagrama de clases de la cadena de responsabilidad |
| [Demostración del flujo](PEGAR_AQUI_NOMBRE_DE_LA_PAGINA) | Recorrido con capturas: consultar el clima, suscribir y desuscribir drones |

---
## Video Funcionalidad de la aplicación

https://youtu.be/76qKDAMZRt0

## Resumen del proyecto

- **Dominio:** `Dron` (abstracto), `Agricultura`, `Vigilancia`, `Piloto`, `Sensor`, `Mision`.
- **Dominio del clima:** `Weather` y `WeatherObserver` (`dominio.weather`), y la cadena de validación `WeatherHandler` con `TemperatureHandler`, `HumidityHandler`, `WindHandler`, `PressureHandler` y `VisibilityHandler` (`dominio.chain`).
- **Casos de uso:** registrar, listar uno, listar varios, actualizar y eliminar dron; consultar el clima por ciudad, suscribir y dar de baja drones, y evaluar la viabilidad de vuelo.
- **Adaptador de entrada:** interfaz JavaFX (`DronTecnologia` + `DronAdaptador`), con la sección **Clima (Observer)**.
- **Adaptadores de salida:** persistencia JDBC con PostgreSQL (`PostgresDronRepository`) y consumo de la API del clima (`GeoApiAdapter` y `OpenWeatherAdapter`).
- **Patrones:** Singleton (`ConexionBD`), inyección de dependencias (`AppDron`), **Observer** (`WeatherNotificationService` notifica a `DashboardObserver`, `LoggerObserver`, `ConsoleObserver` y `FlightStatusObserver`) y **Chain of Responsibility** (validación de las cinco condiciones climáticas).

### Reglas de viabilidad de vuelo

| Aspecto | Condición para volar |
|---|---|
| Temperatura | Entre 0 °C y 40 °C |
| Humedad | ≤ 85 % |
| Velocidad del viento | ≤ 40 km/h |
| Presión atmosférica | Entre 950 y 1050 hPa |
| Visibilidad | ≥ 5 km |

Si todas se cumplen, el sistema informa **CLIMA APTO PARA OPERACIÓN DE DRONES**. Si alguna falla, la cadena se detiene e informa **CLIMA NO APTO PARA OPERACIÓN DE DRONES** indicando la regla incumplida.