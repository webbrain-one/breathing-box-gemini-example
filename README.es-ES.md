# **Widget de Relajación Breathing Box**

## **Descripción General**

El Breathing Box es una herramienta de relajación basada en la web diseñada para guiar a los usuarios a través de ejercicios de respiración rítmica. Utiliza la API de Canvas de HTML5 para renderizar una señal visual —un cuadrado que se expande y contrae— sincronizada con instrucciones de texto ("Inhala", "Exhala"). La aplicación está contenida en un único archivo HTML para facilitar su despliegue y portabilidad.

## **Características**

* **Guía Visual**: Un cuadrado azul suave se anima utilizando un patrón de onda sinusoidal para imitar los ritmos naturales de la respiración.  
* **Texto Sincronizado**: Las señales de texto se actualizan dinámicamente basándose en la fase de la animación (expansión vs. contracción).  
* **Velocidad Ajustable**: Los usuarios pueden modificar la duración del ciclo de respiración (que oscila entre 2 y 8 segundos) en tiempo real mediante un deslizador de rango.  
* **Soporte para Alta DPI**: La implementación del canvas tiene en cuenta la relación de píxeles del dispositivo, asegurando un renderizado nítido en pantallas de alta resolución (Retina, etc.).  
* **Diseño Responsivo**: El widget se ajusta al ancho del contenedor manteniendo su relación de aspecto.

## **Implementación Técnica**

El proyecto está construido utilizando tecnologías web estándar sin pasos de compilación ni dependencias complejas:

* **HTML5 Canvas**: Gestiona el renderizado del cuadrado, los efectos de sombra y el texto.  
* **JavaScript (ES6)**: Administra el bucle de animación (requestAnimationFrame), la lógica de estado y los escuchadores de eventos.  
* **CSS / Tailwind**: Las clases de utilidad (cargadas vía CDN) gestionan el diseño, la tipografía y el estilo de los componentes de la interfaz de usuario.

### **Funciones Clave**

* `animate(timestamp)`: El bucle principal que calcula el tiempo transcurrido y determina el tamaño actual del cuadro basándose en una onda coseno.  
* `resizeCanvas()`: Ajusta la resolución interna del canvas y el tamaño de visualización para coincidir con el contenedor padre y la densidad de píxeles del dispositivo.  
* `draw(factor, text)`: Renderiza el cuadro, limpiando el estado anterior y dibujando el rectángulo redondeado y la superposición de texto.

## **Uso**

1. Descargue el archivo index.html.  
2. Abra el archivo en cualquier navegador web moderno (Chrome, Firefox, Safari, Edge).  
3. Utilice el deslizador en la parte inferior del widget para ajustar la velocidad de respiración.

O

1. Utilice la instancia de GitHub Pages.

## **Personalización**

Para modificar el comportamiento predeterminado, edite las constantes de configuración dentro del bloque \<script\>:  
`// Example Configuration`  
`const BASE_COLOR = '#93C5FD'; // Cambie el color del cuadro`  
`const TEXT_COLOR = '#1E3A8A'; // Cambie el color del texto`  
`let cycleDuration = 4000;     // Duración inicial predeterminada (ms)`

## **Dependencias**

* **Tailwind CSS**: Importado vía CDN para el estilo. No se requiere instalación local.

---

> Generado por Google Gemini 3 Pro
