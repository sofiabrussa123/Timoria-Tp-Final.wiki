## 🛠️ Diagnóstico y Resolución Técnica

Durante el desarrollo de la segunda preentrega, surgió un problema importante al importar el proyecto en **Eclipse**. A pesar de múltiples intentos de resolución, no fue posible solucionar el error desde el entorno gráfico, por lo que decidimos intervenir desde consola para diagnosticarlo con mayor precisión.

### 🔍 Identificación del Error

Junto con mi compañero, **Stigliano**, detectamos que el origen del conflicto era una dependencia incluida al momento de generar el proyecto. El sitio asociado (`https://s01.oss.sonatype.org/`) arrojaba un error 504 y luego dejó de cargar completamente.

Como solución tentativa, modificamos la versión de la dependencia, lo que permitió compilar el proyecto nuevamente. Sin embargo, la ejecución seguía fallando.

### ⚙️ Reconstrucción del Proyecto

Dado que los errores persistían, decidimos reconstruir el proyecto desde cero usando el generador de proyectos de **LibGDX**. En el proceso, identificamos conflictos con varias librerías externas. Optamos por eliminar aquellas que no eran críticas en esta etapa, conservando solo las imprescindibles o proyectadas para uso cercano.

### 🧨 Librería Conflictiva

- **Versión con error:** `gdx-websockets:common:1.9.10.3`
- **Versión probada:** `gdx-websockets:common:1.9.10.2`

Incluso tras el cambio, la librería seguía generando problemas de compatibilidad y fue descartada.
---

### 🐞 Errores Detectados

- Error en el salto
- Hitboxes mal generadas
- Fallos intermitentes en el render
- Ejecución errónea del audio de daño

## ✅ Soluciones Implementadas

- **Hitboxes mal declaradas:** El jugador no podía saltar sobre algunas plataformas por cómo se habían definido las hitboxes. Al identificar esto, se corrigió la declaración y se agregó una verificación adicional para detectar si el salto se ejecuta correctamente.

- **Render y tamaño de ventana:** El render fallaba de forma intermitente al maximizar la ventana, lo que también generaba conflictos con el audio. Para evitar esto, se establecieron límites mínimos y máximos en el tamaño de la ventana.

- **Sonido de daño en loop:** El sonido de daño se activaba en loop incluso después de perder el nivel, o sin haber recibido daño. Se reubicó la llamada al sonido dentro de la función `recibirDaño()` del personaje, con una lógica que limita su ejecución a una sola vez cada cierto intervalo en milisegundos. Si el jugador no recibe daño nuevo al terminar el sonido, este se desactiva hasta el próximo impacto.

- **Control de posición del jugador:** Pensando en futuras mecánicas con huecos en el suelo, y considerando los problemas previos con el render, se implementó una verificación de posición. Si el jugador se encuentra fuera de los límites visibles definidos por nosotros, se considera una muerte automática. Es decir, si el jugador no es visible en pantalla, equivale a **Game Over**.