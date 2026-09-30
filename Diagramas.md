# Diagramas

[← Home](Home)

## 1. Arquitectura hexagonal

<img width="1518" height="842" alt="Diagrama sin título-Arquitectura hexagonal drawio" src="https://github.com/user-attachments/assets/b6949740-d828-42a9-8347-db1270f7628b" />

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


Siguiente: [Capas y Componentes](Capas-y-Componentes)