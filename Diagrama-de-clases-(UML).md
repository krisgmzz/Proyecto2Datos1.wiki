# Diagramas
## Arquitectura

![66](https://github.com/user-attachments/assets/43bfc76e-94c9-42be-8d60-ce62b3713982)


Descripción

Este diagrama muestra la arquitectura general de la aplicación.
Se divide en cuatro módulos principales:

WinForms
Interfaz gráfica principal: formularios, controles personalizados y ventanas auxiliares.

Servicios
Lógica interna, manejo de estado (AppState), serialización (JsonDataStore), generación de mapas (MapExporter), temas visuales (ThemeManager) y animaciones (WindowTransitions).

Modelo de datos (DTOs serializables)
Estructuras como ProjectData, PersonData, RelationshipData y MapPerson, que representan el proyecto y permiten guardarlo/exportarlo.

Módulo de Grafo
Implementación propia para cálculos geográficos: nodos, aristas y operaciones estadísticas.

Las flechas del diagrama indican dependencias reales: quién usa a quién y en qué dirección fluye la información dentro del código.

## Diagrama de clases Core


![77](https://github.com/user-attachments/assets/a4d0f75b-add1-4d7f-9005-577b2f47f4bb)

Descripción

Este diagrama describe las clases principales del proyecto y cómo interactúan entre sí.

La UI (formularios WinForms) utiliza servicios como:

AppState: mantiene el estado global del proyecto (personas, relaciones, autosave).

JsonDataStore: guarda y carga archivos JSON del proyecto.

MapExporter: genera el HTML usado para mostrar el mapa.

ThemeManager: aplica el tema claro/oscuro a la interfaz.

ControlArbolGenealogico: control personalizado para dibujar el árbol genealógico.

Este diagrama refleja cómo la aplicación está organizada en capas,
y cómo los formularios se apoyan en los servicios para funcionar correctamente.

## Diagrama de clases del Grafo

![88](https://github.com/user-attachments/assets/c381faea-9f0b-4acd-a151-33157bc689c3)


Descripción

Este diagrama modela el grafo implementado desde cero en el proyecto.

Incluye:

NodoGrafo: representa una persona con ubicación geográfica y datos básicos.

AristaGrafo: representa una conexión entre dos nodos y calcula distancia usando la fórmula de Haversine.

Grafo: administra la lista de nodos y aristas, y calcula estadísticas como:

par más cercano,

par más lejano,

distancia promedio entre conexiones.

Este módulo funciona de forma independiente y alimenta las estadísticas visibles en la pestaña correspondiente de la aplicación.