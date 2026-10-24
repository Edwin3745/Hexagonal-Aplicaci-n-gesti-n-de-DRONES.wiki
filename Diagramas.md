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


## 4. Diagrama de clases: patrones Chain of Responsibility y Observer

<img width="900" height="500" alt="Diagrama sin título-Página-4 drawio (1)" src="https://github.com/user-attachments/assets/c4ced0f1-6d3c-4d77-b831-c07605accf18" />

El diagrama muestra los dos patrones que se agregaron al proyecto para integrar la API del clima. Ambos viven en la capa de dominio y aplicación, y no dependen de la API externa.

### Patrón Chain of Responsibility (paquete `dominio.chain`)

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

### Patrón Observer (paquetes `dominio.weather`, `aplicacion.servicio.weather` y `aplicacion.observer`)

**Cómo leerlo**

| Clase | Rol en el patrón |
|---|---|
| `Weather` | Datos que se notifican: temperatura, humedad, viento, presión y visibilidad |
| `WeatherObserver` | *Observer*: interfaz con el método `update(weather)` |
| `WeatherNotificationService` | *Subject*: guarda la lista de observadores y ofrece `subscribe`, `unsubscribe` y `notifyObservers` |
| `GetWeatherByCityService` | Consulta la API y, al recibir el clima, llama a `notifyObservers()` |
| `DashboardObserver` | Muestra el clima en el panel de la interfaz |
| `LoggerObserver` | Registra el clima en un archivo de log |
| `ConsoleObserver` | Imprime el clima en consola |
| `FlightStatusObserver` | Evalúa la viabilidad de vuelo del dron usando la cadena de responsabilidad |

**Flujo del Observer**

```
Consultar clima → GetWeatherByCityService → WeatherNotificationService → update(weather) en cada observador suscrito
```

Los observadores se pueden registrar y eliminar dinámicamente, y cada notificación incluye los cinco aspectos climáticos.

### Cómo se conectan los dos patrones

`FlightStatusObserver` recibe el clima como observador y se lo entrega a la cadena de responsabilidad. De esa forma, cada vez que llega una actualización, el dron suscrito informa si el clima es apto o no para volar.

> Para ver el funcionamiento en la aplicación, con capturas de la consulta del clima y de la suscripción de drones, revisa la página [[Demostración del flujo aplicación]].


Siguiente: [[Demostración del flujo aplicación]]

