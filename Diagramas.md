# Diagramas

[← Home](Home)

## 1. Arquitectura hexagonal

<img width="900" height="499" alt="Diagrama sin título-Arquitectura hexagonal drawio" src="https://github.com/user-attachments/assets/b6949740-d828-42a9-8347-db1270f7628b" />

**Cómo leerlo**

| Elemento | Descripción |
|---|---|
| Flecha continua | El componente **llama o usa** a otro |
| Flecha punteada con triángulo | El componente **implementa** una interfaz |
| Flecha punteada "crea e inyecta" | `AppDron` construye los objetos y los conecta |
| Hexágono exterior | Capa de aplicación (puertos y servicios) |
| Hexágono interior | Dominio |


## 2. Diagrama de Dominio

<img width="732" height="602" alt="Dominio drawio" src="https://github.com/user-attachments/assets/04b81f62-0135-416f-9f3c-45551749af00" />


## 3. Arquitectura hexagonal con módulo de clima

<img width="1100" height="500" alt="Diagrama sin título-Arquitectura hexagonal drawio (1)" src="https://github.com/user-attachments/assets/8f2242a7-7b68-4623-98de-965ae481d89b" />

Esta versión incorpora la integración con la API meteorológica y los patrones **Observer** y **Chain of Responsibility**.

| Elemento nuevo | Capa | Descripción |
|---|---|---|
| `Weather`, `WeatherObserver` | Dominio (`dominio.weather`) | Entidad del clima y contrato de los observadores |
| `WeatherHandler` y handlers | Dominio (`dominio.chain`) | Cadena de validación de viabilidad de vuelo |
| `GetWeatherByCityUseCase`, `SuscribirDronUseCase`, `DarBajaDronUseCase` | Aplicación (puertos de entrada) | Consultar clima y suscribir o dar de baja drones |
| `GetWeatherByCityService`, `WeatherNotificationService` | Aplicación (servicios) | Orquestan la consulta y notifican a los observadores |
| `DashboardObserver`, `LoggerObserver`, `ConsoleObserver`, `FlightStatusObserver` | Aplicación (`aplicacion.observer`) | Observadores concretos |
| `GeoApiAdapter`, `OpenWeatherAdapter` | Infraestructura (`infraestructura.weather`) | Adaptadores de salida hacia las APIs externas |

> El dominio solo contiene el modelo del clima y sus reglas de negocio. La API externa, los casos de uso y la interfaz permanecen **fuera del dominio**.


## 4. Diagrama de clases: patrón Chain of Responsibility

<img width="900" height="500" alt="Diagrama sin título-Página-4 drawio" src="https://github.com/user-attachments/assets/979ec6ba-8b20-4f84-b48a-e0dfa7c48cd4" />

**Cómo leerlo**

| Clase | Rol en el patrón |
|---|---|
| `WeatherHandler` | *Handler* abstracto. Su método `handle()` evalúa la regla y, si se cumple, delega en `siguiente` |
| `TemperatureHandler` | Valida temperatura entre 0 °C y 40 °C |
| `HumidityHandler` | Valida humedad ≤ 85 % |
| `WindHandler` | Valida viento ≤ 40 km/h |
| `PressureHandler` | Valida presión entre 950 y 1050 hPa |
| `VisibilityHandler` | Valida visibilidad ≥ 5 km |
| `ResultadoViabilidad` | Resultado de la cadena: `CLIMA APTO...` o `CLIMA NO APTO...` con la regla incumplida |
| `CadenaViabilidad` | Fábrica que arma la cadena en orden |

**Flujo de la cadena**

```
Temperature → Humidity → Wind → Pressure → Visibility
```

Cada handler valida **una sola condición**. Si falla, la cadena se detiene y se registra el motivo del rechazo; si todos aprueban, el sistema informa `CLIMA APTO PARA OPERACIÓN DE DRONES`.


Siguiente: [Capas y Componentes](Capas-y-Componentes)