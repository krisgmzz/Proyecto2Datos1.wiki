<p align="justify">
La arquitectura de esta aplicación de árbol genealógico en C# está organizada siguiendo un enfoque por capas, lo que facilita la separación de responsabilidades, la mantenibilidad y la escalabilidad del sistema. Cada capa cumple funciones claramente delimitadas y se comunica únicamente con las capas adyacentes.
</p>

<img width="2078" height="2343" alt="Cartel Póster científico Corporativo Azul (55 x 62 cm) (1)" src="https://github.com/user-attachments/assets/b8740b4b-daec-42b0-82b4-fd728cd2df8e" />


---

**1. Capa de Presentación (UI - WinForms)**

<p align="justify">
La capa de presentación corresponde a la interfaz gráfica desarrollada con Windows Forms. Su función principal es permitir la interacción directa con el usuario mediante formularios específicos para cada funcionalidad.
</p>

<p align="justify">
El acceso a la aplicación inicia desde <b>FormInicio</b>, que actúa como punto de entrada hacia los demás formularios:
</p>

* **FormPrincipal**: encargado de visualizar la pantalla de añadir persona, con acceso a botones para ir al mapa, panel de estadísticas y mapa.  
* **FamilyPickerForm**: utilizado para cargar o eliminar archivos de familias previamente creadas.  
* **FormMapa**: encargado de inicializar el mapa y su HTML.  
* **FormMapaCef**: encargado de desplegar la vista del mapa interactivo.  

<p align="justify">
Esta capa se limita exclusivamente a presentar información y capturar acciones del usuario; toda la lógica se delega en la capa correspondiente.
</p>

---

**2. Capa de Lógica de la Aplicación (C#)**

<p align="justify">
La capa lógica constituye el núcleo del sistema. En el diagrama está representada únicamente por los nombres de las carpetas principales del proyecto —Aplicacion, Aplicacion.WinForms, Dominio, Infraestructura y Nucleo—, pero dentro de ellas residen múltiples subcarpetas y archivos de código que implementan la funcionalidad real.
</p>

<p align="justify">
Esta capa contiene las reglas de negocio del árbol genealógico, la administración de relaciones familiares, el cálculo de estadísticas, las funciones de navegación en el mapa y los servicios necesarios para coordinar todo el funcionamiento interno de la aplicación.
</p>

<p align="justify">
Un elemento importante aquí es la integración con un servicio externo de mapas interactivos basado en <b>OpenStreetMap</b>, el cual se consume desde esta misma capa. Esto permite que el formulario de mapa pueda mostrar ubicaciones relevantes del árbol genealógico sin que la UI tenga que gestionar la obtención o el procesamiento de los datos cartográficos.
</p>

---

**3. Capa de Datos**

<p align="justify">
La capa de datos está centrada en la persistencia de información utilizando un componente llamado <b>JsonDataStore</b>. Este módulo permite:
</p>

* Guardar la información del árbol en archivos JSON.  
* Cargar los datos nuevamente cuando la aplicación inicia.  
* Realizar los procesos de serialización y deserialización, transformando los objetos internos del proyecto en archivos JSON y viceversa.  

<p align="justify">
Gracias a esta capa, la lógica de la aplicación no necesita conocer detalles técnicos sobre cómo se almacenan los datos; simplemente solicita guardar o recuperar la información y recibe los objetos correspondientes.
</p>

---

**4. Módulo para Pruebas Unitarias (MSTest)**

<p align="justify">
Finalmente, la arquitectura incorpora un módulo dedicado exclusivamente a las pruebas unitarias, implementadas con <b>MSTest</b>. Este módulo se organiza en diferentes conjuntos de pruebas, entre ellos:
</p>

* **DistanciasPruebas**: validar cálculos relacionados con la distancia dentro del árbol.  
* **EdadesPruebas**: comprobar el cálculo de edades y fechas dentro de las genealogías.  
* **GrafoPruebas**: validar estructuras y relaciones de la clase Grafo.  
* **GrafoAdicionalPruebas**: validar más estructuras y relaciones de la clase Grafo.  

<p align="justify">
Este módulo asegura la robustez y estabilidad del sistema, detectando errores antes de que lleguen a la capa de presentación o al usuario final.
</p>
