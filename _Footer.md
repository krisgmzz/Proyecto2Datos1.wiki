# Introducción

El sistema Árbol Genealógico es una aplicación de escritorio diseñada para ayudarte a construir y visualizar un árbol familiar de forma interactiva.
Permite agregar personas, definir relaciones, ver la estructura familiar en un árbol gráfico, explorar ubicaciones en un mapa y consultar estadísticas relacionadas con la distancia entre miembros del grupo familiar.

Este manual explica cómo usar la aplicación paso a paso, describiendo lo que encontrarás en cada pantalla y cómo utilizar correctamente las funciones disponibles.

# Requisitos del sistema

Windows 10 o superior

.NET 8 Desktop Runtime

WebView2 Runtime (si no está presente, la app usa un fallback automático con Chromium – CefSharp)

Espacio en disco para almacenar fotos, datos y exportaciones

Permisos de lectura/escritura para trabajar con archivos JSON

# Pantalla de Inicio (FormInicio)

Esta es la pantalla que aparece al abrir la aplicación.
Es el centro de navegación y te permite acceder rápidamente a las funciones principales:

Crear una nueva familia

Cargar un archivo JSON existente

Cambiar entre tema claro y oscuro

Abrir el mapa interactivo

Exportar el proyecto actual

Salir de la aplicación

A continuación se muestran las capturas de esta pantalla en sus diferentes estados.

## Vista general — Tema claro

Esta es la presentación inicial de la aplicación en tema claro.
Aquí verás los botones principales alineados en la pantalla y listos para usarse.

<img width="814" height="613" alt="1 1 Pantalla completa del FormInicio" src="https://github.com/user-attachments/assets/adc389ee-a6e7-4be4-b2ca-57fa7effb5d2" />

## Cargar familia desde un archivo JSON

Al presionar Cargar familia, se abre un explorador de archivos como este, donde deberás seleccionar el archivo .json que contiene la familia previamente guardada.

Se muestra la ventana de selección.

<img width="810" height="613" alt="1 2 FamilyPickerForm" src="https://github.com/user-attachments/assets/e83a4adf-3766-4f87-b834-1cce9f733265" />

## Tema oscuro

El botón Cambiar tema alterna entre el modo claro y oscuro.
Todo el programa adopta el tema seleccionado.

<img width="810" height="605" alt="9 2 FormInicio en tema oscuro" src="https://github.com/user-attachments/assets/0b75225f-60a1-4cf3-9917-af722611044a" />

# Gestión de Personas (FormPrincipal → Personas)

La pestaña Personas es donde ingresás y administrás toda la información de quienes forman parte del árbol familiar.

Aquí podés:

Ver la lista completa de personas

Crear nuevos registros

Editar información existente

Eliminar personas

Seleccionar cuál persona está activa

Agregar una foto

Ingresar coordenadas para el mapa

Ver la edad calculada automáticamente

## Vista general de la pestaña Personas

La pantalla contiene una tabla con todas las personas, un formulario lateral para editar/crear y botones para administrar registros.

<img width="1151" height="769" alt="2 1 FormPrincipal en la pestaña “Personas”" src="https://github.com/user-attachments/assets/197f46f1-b5e1-4ef4-8571-7c271200a18e" />

## Crear una nueva persona

Para agregar una persona:

Abrí la pestaña Personas.

Presioná Agregar persona.

Se abrirá un formulario donde completar información básica y opcional.

Si lo deseás, podés añadir una foto desde tu computadora.

Guardá el registro para que aparezca en la lista.
Botón para agregar persona:


<img width="593" height="121" alt="2 2 Botón “Agregar persona”" src="https://github.com/user-attachments/assets/e721a8ea-ae19-4628-bcb4-23c520826d8a" />


## Formulario para crear persona

En este formulario completás datos como:

Nombre y apellidos

Cédula (ID única)

Fecha de nacimiento

Si está fallecida (con fecha)

Ubicación (país, ciudad)

Coordenadas (para aparecer en el mapa)

Foto

<img width="447" height="699" alt="2 3 Form para crear persona" src="https://github.com/user-attachments/assets/0499e062-cc6b-48e0-852a-9180978dfe0a" />

## Selección de foto

Al presionar el botón de seleccionar foto, aparece el explorador donde podés elegir la imagen a asociar con la persona.

<img width="1161" height="774" alt="2 4 Selector de foto" src="https://github.com/user-attachments/assets/159290dd-05c6-4b95-9266-40319a2acaa1" />

## Editar persona existente

Para modificar los datos:

Seleccioná la persona en la tabla.

Ajustá los campos necesarios.

Guardá los cambios.

Los datos se actualizarán en el árbol, el mapa y las estadísticas.

<img width="450" height="665" alt="2 5 Edición de persona" src="https://github.com/user-attachments/assets/6649dd87-4080-4ec1-ab69-1db42d4986bb" />

# Relaciones familiares (FormPrincipal → Relaciones)

La pestaña Relaciones permite definir los vínculos entre las personas: padre, madre e hijo.

Sin estas relaciones, el árbol no puede organizarse correctamente.

Para crear una relación:

Ingresá a Relaciones.

Seleccioná al padre.

Seleccioná a la madre (opcional).

Seleccioná al hijo.

Presioná Vincular.

Podés crear tantas relaciones como necesites.

<img width="1154" height="770" alt="3 1 Pestaña Relaciones completa" src="https://github.com/user-attachments/assets/9cab352b-8a7f-43cf-a196-bbe6ce81de07" />

# Árbol Genealógico (vista gráfica)

El árbol muestra toda la estructura familiar con nodos y líneas.

Características:

Cada nodo representa una persona

Las fotos se muestran dentro de los nodos

Las líneas unen padres con hijos

El zoom se controla con la rueda del mouse

Podés mover la vista arrastrando con el mouse

Se actualiza automáticamente al editar o agregar personas

Vista completa:
<img width="1152" height="772" alt="4 1 Árbol completo" src="https://github.com/user-attachments/assets/3de2b14c-9f63-478b-a9d0-72b9192b3e1f" />

# Mapa Interactivo (FormMapa)

El mapa muestra a cada persona según su latitud y longitud.
Esto permite ver la distribución geográfica de la familia.

Funciones principales:

Marcadores con la foto de cada persona

Popup al presionar un marcador

Distancias calculadas automáticamente (Haversine)

Vista moderna basada en WebView2

Fallback a Chromium si WebView2 no está disponible

Vista del mapa:
<img width="1156" height="780" alt="5 1 Vista principal del mapa" src="https://github.com/user-attachments/assets/d8c4a1a7-ff91-43d6-aa77-dc0970b13fdc" />

Popup al seleccionar una persona:
<img width="1149" height="771" alt="5 2 Popup de persona (cuando se hace clic en un marcador)" src="https://github.com/user-attachments/assets/efb6ae14-4e58-4183-97c4-9fa1b6740257" />

# Estadísticas

Esta pestaña resume la información del grafo familiar para entender mejor cómo se relacionan las personas geográficamente.

Incluye:

Par más cercano

Par más lejano

Distancia promedio entre nodos

Vista completa:
<img width="1150" height="775" alt="6 1 Pantalla completa de Estadísticas" src="https://github.com/user-attachments/assets/871e2777-4aef-44bf-9807-8d23efcf1e60" />

# Exportación del proyecto (JSON)

La función de exportar genera un archivo .json con todos los datos del proyecto:

Personas

Relaciones

Rutas de fotos

Tema visual

Fechas de creación/modificación

Podés cargar este archivo más adelante desde la pantalla de inicio.

Ventana de Guardar JSON:

<img width="812" height="604" alt="7 1 Diálogo de Guardar JSON (cuando exportás un proyecto)" src="https://github.com/user-attachments/assets/b6637119-ea2a-4373-b293-3473e8dc3b2f" />

