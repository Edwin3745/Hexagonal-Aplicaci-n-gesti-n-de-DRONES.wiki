# Arquitectura Hexagonal

[← Home](Home)

La **arquitectura hexagonal** (puertos y adaptadores) separa la lógica de negocio de los detalles técnicos, como la interfaz gráfica o la base de datos. El núcleo de la aplicación no sabe nada de JavaFX, JDBC ni SQL.

## Idea central

- El **dominio** y los **casos de uso** forman el núcleo.
- Los **puertos** son interfaces que definen cómo se entra y se sale del núcleo.
- Los **adaptadores** son implementaciones concretas de esas interfaces (UI, base de datos, etc.).

## Tipos de puertos

| Tipo | Quién lo define | Quién lo implementa | En este proyecto |
|---|---|---|---|
| **Puerto de entrada** (*driving*) | Aplicación | Servicios de aplicación | `RegistrarDronUseCase`, `ListarDronesUseCase`, ... |
| **Puerto de salida** (*driven*) | Aplicación | Adaptador de salida | `DronRepository` |

## Regla de dependencias

Las dependencias siempre apuntan **hacia adentro**:

```
Tecnología → Adaptador de entrada → Puertos de entrada → Servicios → Dominio
                                                            ↓
                      Adaptador de salida ──implementa──→ Puerto de salida
```

Reglas que se respetan:

1. El **dominio** no depende de ninguna otra capa.
2. La **aplicación** solo depende del dominio y de sus propias interfaces (puertos).
3. La **infraestructura** (UI, persistencia) depende de la aplicación, nunca al revés.
4. El adaptador de entrada usa **interfaces** `UseCase`, no las clases de servicio concretas.
5. El servicio usa la interfaz `DronRepository`, no la clase JDBC.
6. Los objetos concretos se crean y conectan **fuera del hexágono**, en `AppDron`.
7. Ni el dominio ni la aplicación contienen código de JavaFX, JDBC o SQL.

## Ventajas para este proyecto

- Se puede cambiar PostgreSQL por otra base de datos sin tocar el dominio.
- Se puede probar la lógica con un repositorio falso, sin base de datos.
- La interfaz JavaFX puede reemplazarse (consola, web) sin cambiar los casos de uso.

Ver también: [Diagramas](Diagramas) · [Capas y Componentes](Capas-y-Componentes)