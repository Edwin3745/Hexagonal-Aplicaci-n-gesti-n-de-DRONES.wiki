[← Home](Home)

Esta página muestra, paso a paso, cómo funciona la aplicación con la integración del clima: la consulta a la API externa y la suscripción de drones al notificador (patrón **Observer**).

## Paso 1. Consultar el clima de una ciudad

1. En la sección **Clima (Observer)** escribimos el nombre de la ciudad en el campo de texto (en el ejemplo, `afganistan`).
2. Presionamos **Consultar clima**.
3. La aplicación consulta primero la API de geocodificación para obtener las coordenadas de la ciudad y luego la API de clima actual.
4. El resultado aparece en el panel inferior con los cinco aspectos meteorológicos.

<img width="969" height="1028" alt="image" src="https://github.com/user-attachments/assets/d86a59c2-e537-42f0-8730-7df49072303d" />

| Aspecto | Valor del ejemplo |
|---|---|
| Temperatura | 32,5 °C |
| Humedad | 11 % |
| Viento | 14,4 km/h |
| Presión | 1010 hPa |
| Visibilidad | 10,0 km |

## Paso 2. Suscribir un dron

1. Seleccionamos un dron en la tabla (en el ejemplo, `AGR-002`). Sus datos se cargan en el formulario.
2. Presionamos **Suscribir dron**.
3. El dron queda registrado como observador del notificador. A partir de ese momento recibirá cada actualización del clima.
4. En el panel inferior queda el registro del cambio, por ejemplo `Dron AGR-002 suscrito.`

Si intentamos suscribir un dron que ya está suscrito, la aplicación no lo duplica y muestra un aviso: **"El dron AGR-002 ya está suscrito."**
<img width="969" height="1026" alt="image" src="https://github.com/user-attachments/assets/bb3ad8b5-95f9-4c46-8d6b-67b6490212da" />

## Paso 3. Desuscribir un dron

1. Con el dron seleccionado, presionamos **Desuscribir dron**.
2. El dron se elimina de la lista de observadores y deja de recibir notificaciones.
3. El panel inferior registra el cambio: `Dron AGR-002 desuscrito.`

Si el dron ya no está suscrito, la aplicación muestra el aviso **"El dron AGR-002 no está suscrito."**

<img width="969" height="1028" alt="image" src="https://github.com/user-attachments/assets/e23c4568-517d-4342-8e05-68a76b0aecbf" />

## Registro de cambios en pantalla

El panel inferior funciona como bitácora de la sesión. En la demostración quedó así:

```
Clima en afganistan
  Temperatura: 32,5 °C
  Humedad: 11 %
  Viento: 14,4 km/h
  Presión: 1010 hPa
  Visibilidad: 10,0 km
Dron AGR-001 suscrito.
Dron AGR-002 suscrito.
Dron AGR-002 desuscrito.
```

## Resumen del flujo

| Acción del usuario | Qué ocurre | Patrón |
|---|---|---|
| Escribe la ciudad y presiona **Consultar clima** | Se consultan las APIs y se notifica a los observadores suscritos con los cinco datos | Observer (Subject) |
| Presiona **Suscribir dron** | El dron se agrega a la lista de observadores | Observer (`subscribe`) |
| Presiona **Desuscribir dron** | El dron se elimina de la lista de observadores | Observer (`unsubscribe`) |
| Dron suscrito o ya suscrito / no suscrito | Se muestra el aviso y se registra el cambio en el panel inferior | Validación en la interfaz |

Anterior: [Diagramas](Diagramas)