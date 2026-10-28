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

## 5. Arquitectura hexagonal con patrones Strategy y Command

<img width="1000" height="459" alt="arquitectura_hexagonal_actualizada" src="https://github.com/user-attachments/assets/e1a91ffa-9fc9-4bf8-9d66-4e835149d0f0" />

Esta versión agrega a la arquitectura los patrones **Strategy** (cálculo de consumo del dron) y **Command** (programación y ejecución de misiones). La interfaz tiene ahora tres secciones: **Clima** (Observer), **Consumo** (Strategy) y **Misión** (Command).

| Elemento nuevo | Capa | Descripción |
|---|---|---|
| `CalcularConsumoUseCase` | Aplicación (`puerto.entrada.consumo`) | Puerto de entrada para calcular el consumo de un dron |
| `ProgramarMisionUseCase` | Aplicación (`puerto.entrada.mision`) | Puerto de entrada para programar tareas y ejecutar la misión |
| `CalcularConsumoServicio` | Aplicación (`servicio.consumo`) | Rol *Context* del Strategy: mantiene la estrategia elegida y delega el cálculo |
| `ProgramadorTareas` | Aplicación (`servicio.mision`) | Rol *Invoker* del Command: guarda la cola de comandos y los ejecuta |
| `DroneOperacionService` | Aplicación (`servicio.mision`) | Rol *Receiver* del Command: ejecuta las operaciones sobre el dron |
| `ConsumoStrategy` y estrategias | Dominio (`dominio.strategy`) | Algoritmos intercambiables de consumo |
| `DroneCommand` y comandos | Dominio (`dominio.command`) | Tareas encapsuladas como objetos |
| `RutaPort`, `DistanciaPort` | Aplicación (`puerto.salida.ruta`) | Puertos de salida para la ruta y la distancia |
| `JsonRutaLoader`, `HaversineUtil` | Infraestructura (`loader`, `util`) | Adaptadores de salida: leen `ruta.json` (origen y destino) y calculan la distancia |

**Cambios en el adaptador de entrada**

`DronAdaptador` (rol *Client*) expone ahora tres operaciones nuevas, además de las del clima:

| Operación | Patrón | Descripción |
|---|---|---|
| `calcularConsumo(dron, estrategia)` | Strategy | Calcula el consumo con la estrategia elegida |
| `programarTarea(comando)` | Command | Agrega un comando a la cola de la misión |
| `ejecutarMision()` | Command | Ejecuta en orden todos los comandos programados |

`AppDron` sigue siendo el punto de composición: crea e inyecta los adaptadores, los servicios, las estrategias y los comandos.

> Las flechas y los colores nuevos de la leyenda identifican los patrones agregados: **Strategy** y **Command**. Lo existente (Observer, Chain of Responsibility y CRUD) conserva su notación.


## 6. Diagrama de Dominio: patrones Strategy y Command

<img width="1000" height=" 698 " alt="Diagrama sin título" src="https://github.com/user-attachments/assets/1aae2af0-0210-4468-9fa2-5e2383240860" />

El diagrama de dominio incorpora los paquetes `dominio.strategy` y `dominio.command`. Ambos contienen solo reglas y contratos del negocio; los servicios que los usan (`CalcularConsumoServicio`, `ProgramadorTareas`, `DroneOperacionService`) están **fuera del dominio**, en la capa de aplicación.

### Patrón Strategy (paquete `dominio.strategy`)

**Cómo leerlo**

| Clase | Rol en el patrón |
|---|---|
| `ConsumoStrategy` | *Strategy*: interfaz que define el cálculo de consumo de un dron |
| `AhorroStrategy` | Estrategia que prioriza el ahorro de energía |
| `NormalStrategy` | Estrategia de consumo estándar |
| `AltoRendimientoStrategy` | Estrategia que prioriza el rendimiento |
| `PuntoGeografico` | Objeto de valor con latitud y longitud |

**Flujo del Strategy**

```
Elegir estrategia → CalcularConsumoServicio (Context) → ConsumoStrategy.calcularConsumo(dron, ...) → consumo
```

Para cambiar la forma de calcular no se modifica el servicio: basta con entregarle otra estrategia.



Siguiente: [[Demostración del flujo aplicación]]

> Para ver el funcionamiento en la aplicación, con capturas de la consulta del clima y de la suscripción de drones, revisa la página [[Demostración del flujo aplicación]].


Siguiente: [[Demostración del flujo aplicación]]

