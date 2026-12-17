# We_VR_Ded
### Explorando A-Frame para el desarrollo de experiencias WebVR

## 1. Introducción

**We_VR_Ded** es una propuesta para explorar el desarrollo de experiencias inmersivas utilizando **A-Frame**, una herramienta que permite crear entornos tridimensionales e interactivos directamente desde el navegador.

El objetivo es evaluar A-Frame como una alternativa para desarrollar proyectos de realidad virtual (VR), especialmente experiencias educativas, simulaciones y entornos interactivos.

## 2. ¿Qué pasó con 8th Wall?

8th Wall era una plataforma especializada principalmente en experiencias de realidad aumentada (AR), que permitía desarrollar aplicaciones inmersivas desde la web.

Sin embargo, la plataforma comercial anunció su cierre y transición hacia herramientas de código abierto.

**Fechas importantes:**

- **28 de febrero de 2026:** cierre de la plataforma alojada, incluyendo inicio de sesión, editor en la nube y Studio web.
- **28 de febrero de 2027:** finalización del servicio de alojamiento de experiencias publicadas.
- **Después del cierre:** 8th Wall continúa como un conjunto de herramientas XR gratuitas, con componentes de código abierto.

**Limitaciones de la nueva versión:**

- El motor de código abierto no incluye SLAM.
- SLAM continúa disponible mediante un motor binario distribuido, con una licencia diferente.
- VPS, Maps y Hand Tracking no están incluidos.
- Los proyectos existentes pueden requerir modificaciones para migrar a otras tecnologías.

## 3. ¿Qué es A-Frame?

A-Frame es un framework de código abierto que permite desarrollar experiencias de realidad virtual y entornos 3D utilizando tecnologías web.

Está basado en HTML, JavaScript y Three.js.

Una de sus principales ventajas es que permite crear escenarios tridimensionales sin necesidad de utilizar motores de desarrollo complejos.

**Características principales:**

- Desarrollo de escenarios 3D mediante HTML.
- Compatibilidad con navegadores web.
- Soporte para dispositivos de realidad virtual compatibles con WebXR.
- Incorporación de modelos 3D, imágenes, videos y sonidos.
- Interacción con objetos mediante JavaScript.
- Movimiento dentro de entornos virtuales.
- Posibilidad de crear experiencias educativas y simulaciones.
- Uso gratuito y de código abierto.

## 4. A-Frame como alternativa a 8th Wall

A-Frame puede ser una alternativa para determinados proyectos, especialmente aquellos enfocados en realidad virtual.

Sin embargo, no reemplaza todas las funcionalidades de 8th Wall.

| Característica | 8th Wall | A-Frame |
|---|---|---|
| Enfoque principal | Realidad aumentada | Realidad virtual y 3D |
| Desarrollo web | Sí | Sí |
| Código abierto | Parcial, según componente | Sí |
| Editor visual | Studio web, descontinuado | Inspector integrado |
| Programación | JavaScript y herramientas XR | HTML y JavaScript |
| Experiencias VR | Posibles | Soporte especializado |
| Seguimiento SLAM | Disponible en motor binario | No integrado |
| Modelos 3D | Sí | Sí |
| Interactividad | Sí | Sí |
| Acceso desde navegador | Sí | Sí |

### Limitaciones de A-Frame

- No cuenta con un editor visual completo como Unity o Blender.
- El desarrollo se realiza principalmente mediante código.
- El Inspector permite modificar posiciones, tamaños y rotaciones de objetos, pero no sustituye un editor de proyectos completo.
- No incluye seguimiento SLAM para colocar objetos de forma estable en espacios físicos.
- La compatibilidad con VR inmersiva depende del dispositivo y navegador.
- En iPhone y iPad se pueden visualizar escenas 3D, pero no se dispone del mismo soporte de VR inmersiva que en dispositivos compatibles con WebXR.

## 5. ¿Cómo utilizar A-Frame?

### Paso 1. Instalar Visual Studio Code

Descargar e instalar Visual Studio Code.

Esta herramienta permite crear y modificar archivos HTML, CSS y JavaScript.

### Paso 2. Instalar Live Server

Dentro de Visual Studio Code:

1. Abrir Extensions.
2. Buscar **Live Server**.
3. Instalar la extensión.
4. Abrir la carpeta del proyecto.
5. Seleccionar **Go Live** para ejecutar el proyecto desde un servidor local.

### Paso 3. Crear el proyecto

Crear una carpeta llamada:

**We_VR_Ded**

Dentro de la carpeta, crear un archivo llamado:

**index.html**

Este archivo contendrá la estructura principal del escenario virtual.

### Paso 4. Agregar A-Frame

Incluir la biblioteca de A-Frame en la sección `<head>` del documento HTML.

Para esta prueba se utiliza la versión 1.7.0:

`https://aframe.io/releases/1.7.0/aframe.min.js`

### Paso 5. Crear el escenario

A-Frame utiliza elementos HTML especiales para construir ambientes tridimensionales.

Algunos ejemplos son:

| Elemento | Función |
|---|---|
| `a-scene` | Contenedor principal del escenario |
| `a-box` | Crear objetos cúbicos |
| `a-sphere` | Crear esferas |
| `a-plane` | Crear superficies y pisos |
| `a-cylinder` | Crear cilindros |
| `a-text` | Agregar texto en 3D |
| `a-camera` | Definir la perspectiva del usuario |
| `a-light` | Agregar iluminación |
| `a-entity` | Agrupar objetos y componentes |

### Paso 6. Ejecutar el proyecto

1. Guardar los cambios.
2. Seleccionar **Go Live**.
3. Abrir el proyecto en el navegador.
4. Explorar el escenario utilizando el teclado y el mouse.

### Paso 7. Utilizar A-Frame Inspector

Presionar:

**Ctrl + Alt + I**

El Inspector permite:

- Seleccionar objetos.
- Modificar su posición.
- Cambiar su tamaño.
- Ajustar su rotación.
- Modificar propiedades visuales.
- Visualizar los cambios directamente en el escenario.

Es importante guardar los cambios necesarios en el código del proyecto para conservarlos.

## 6. ¿Cómo hacer interactivo un escenario?

Una escena 3D permite visualizar un entorno virtual, pero para convertirla en una experiencia interactiva es necesario agregar funcionalidades.

Estas pueden desarrollarse utilizando JavaScript y los componentes de A-Frame.

**Ejemplos de interactividad:**

1. **Movimiento:** permitir que el usuario camine dentro del escenario.
2. **Selección:** hacer clic sobre objetos para activar acciones.
3. **Animaciones:** abrir puertas, mover objetos o cambiar elementos.
4. **Información:** mostrar contenido cuando se selecciona un objeto.
5. **Audio:** reproducir instrucciones o explicaciones.
6. **Evaluaciones:** incorporar preguntas y actividades.
7. **Retroalimentación:** mostrar respuestas correctas o incorrectas.
8. **Navegación:** cambiar entre diferentes escenarios virtuales.

## 7. Proyecto de prueba: Aula virtual interactiva

### Objetivo

Desarrollar un aula virtual donde el usuario asuma el papel de estudiante y participe en una experiencia de aprendizaje inmersiva.

El proyecto permitirá explorar las capacidades de A-Frame para crear ambientes educativos interactivos.

### Elementos del escenario

El aula incluirá:

- Escritorios y sillas.
- Pizarrón interactivo.
- Escritorio del profesor.
- Iluminación.
- Ventanas y paredes.
- Material educativo.
- Cámara para representar la perspectiva del estudiante.

### Funcionalidades propuestas

**Primera etapa: Escenario 3D**

Construcción del aula virtual y configuración del movimiento del estudiante.

**Segunda etapa: Interactividad**

Incorporación de elementos seleccionables, como el pizarrón y materiales educativos.

**Tercera etapa: Contenido educativo**

Presentación de lecciones directamente dentro del entorno virtual.

**Cuarta etapa: Evaluaciones**

Implementación de preguntas de opción múltiple, respuestas y puntuaciones.

**Quinta etapa: Experiencia inmersiva**

Pruebas con dispositivos VR compatibles para evaluar navegación, interacción y comodidad del usuario.

## 8. Posibles aplicaciones

Además del aula virtual, A-Frame podría utilizarse para desarrollar:

- **Capacitaciones virtuales:** entrenamiento mediante escenarios simulados.
- **Recorridos interactivos:** exploración de instalaciones y espacios.
- **Simulaciones educativas:** representación de situaciones de aprendizaje.
- **Exhibiciones virtuales:** presentación de productos y modelos 3D.
- **Experiencias de onboarding:** recorridos de bienvenida para nuevos integrantes.
- **Laboratorios virtuales:** prácticas y actividades dentro de ambientes simulados.

## 9. Ventajas y desafíos

### Ventajas

- Es gratuito y de código abierto.
- Utiliza tecnologías web conocidas.
- Permite desarrollar experiencias sin instalar una aplicación específica para cada usuario.
- Facilita la creación de prototipos.
- Puede integrarse con JavaScript para desarrollar interacciones personalizadas.
- Permite experimentar con realidad virtual desde un navegador.

### Desafíos

- Requiere conocimientos de HTML y JavaScript.
- Las experiencias complejas necesitan mayor desarrollo.
- El rendimiento depende del dispositivo.
- No todos los navegadores ofrecen las mismas capacidades de realidad virtual.
- Los modelos 3D de gran tamaño pueden afectar el rendimiento.
- La publicación y el alojamiento deben gestionarse por separado.

## 10. Próximos pasos

Para continuar con We_VR_Ded se propone:

1. Finalizar el escenario del aula virtual.
2. Agregar interactividad al pizarrón.
3. Incorporar contenido educativo.
4. Implementar actividades y evaluaciones.
5. Agregar un profesor virtual.
6. Integrar audio e instrucciones.
7. Realizar pruebas desde computadora.
8. Evaluar la compatibilidad con dispositivos VR.
9. Optimizar el rendimiento.
10. Publicar una versión demostrativa.

## 11. Conclusión

A-Frame representa una alternativa accesible para desarrollar experiencias de realidad virtual utilizando tecnologías web.

Aunque no sustituye todas las capacidades de 8th Wall, ofrece herramientas suficientes para construir escenarios tridimensionales, incorporar interactividad y desarrollar experiencias inmersivas.

El proyecto **We_VR_Ded** permitirá evaluar estas capacidades mediante la creación de un aula virtual interactiva.

El propósito es pasar de un escenario 3D estático a una experiencia educativa en la que el estudiante pueda explorar, interactuar y aprender dentro de un entorno virtual.
