# Preentrega Nº2 – Informe de Progreso

Durante el desarrollo de la segunda preentrega, nos enfrentamos a un problema importante relacionado con la importación de nuestro proyecto en Eclipse. A pesar de múltiples intentos de resolución, no pudimos solucionar el error de forma directa mediante el entorno de desarrollo, por lo que decidimos intervenir desde la consola para diagnosticar el problema con mayor precisión.

## Diagnóstico del Problema

Junto con mi compañero, Stigliano, detectamos que el error provenía de una dependencia incluida al momento de la creación del proyecto. Inicialmente, al intentar acceder a la página correspondiente a dicha dependencia, el sitio (`https://s01.oss.sonatype.org/`) arrojaba un error 504 indicando que estaba caído. Posteriormente, dejó de cargar por completo.

Como primer intento de solución, se modificó la versión de la dependencia, lo que permitió que el proyecto volviera a compilarse y mostrarse como ejecutable. Sin embargo, durante la ejecución, la aplicación fallaba y no funcionaba correctamente.

## Decisión Técnica

Dado que los errores persistían, optamos por reconstruir el proyecto desde cero utilizando el generador de proyectos de **LibGDX**. Durante este proceso, identificamos que varias librerías externas también generaban conflictos. Dado que muchas de ellas no eran esenciales en esta etapa inicial del desarrollo, decidimos eliminar las dependencias de terceros que ocasionaban errores.

Nos quedamos únicamente con aquellas librerías que consideramos imprescindibles o que proyectamos utilizar en el corto o mediano plazo.

## Librería Conflictiva

**Versión con error:** `gdx-websockets:common:1.9.10.3`

**Versión alternativa:** `gdx-websockets:common:1.9.10.2`


No obstante, incluso tras este cambio, la librería seguía generando problemas de compatibilidad y ejecución, por lo cual fue descartada en esta segunda instancia del proyecto.

## Diseño de Pantallas – Preentrega

Para comenzar a trabajar con el sistema de pantallas, elegimos como fondo principal una **imagen con estilo de cueva**, la cual nos permite establecer una ambientación inicial adecuada al juego.

### Pantalla de Inicio (Carga)

La primera pantalla que verá el usuario al iniciar el juego será una **pantalla de carga**, que además funcionará como **menú principal**. Este menú incluirá, como mínimo, dos botones:

- **Jugar**
- **Salir**

Estos elementos nos permiten comenzar a trabajar con la navegación básica entre pantallas.

### Nivel Inicial (Tutorial)

Al presionar **"Jugar"**, se accederá a un único nivel disponible en esta etapa del desarrollo. La intención es que este nivel actúe como un **tutorial interactivo**, incorporando textos o carteles superpuestos que indiquen al jugador cómo controlar al personaje.

Por ejemplo, se mostrarán instrucciones simples como:

- `"Usá las teclas de flecha para moverte"`  
- `"Presioná espacio para saltar"`

Esto facilitará que cualquier persona pueda entender la mecánica del juego sin necesidad de instrucciones externas.

### Menú In-Game

Durante la partida, al presionar la tecla `ESC` (u otra que definamos), se desplegará un **menú contextual** que ofrecerá las siguientes opciones:

- **Reiniciar nivel**
- **Salir al menú principal**

Este menú servirá para brindar control al jugador sin necesidad de reiniciar el juego por completo.

### Pantalla de Muerte

En caso de que el jugador muera dentro del nivel, se mostrará una **pantalla de muerte** con otra imagen distinta. Esta incluirá:

- Una **frase personalizada** (por ejemplo: `"Caíste, pero el vacío aún te llama."`, `"Un susurro apagó tu llama."`)
- Dos botones:
  - **Reiniciar nivel**
  - **Volver al menú principal**

Este flujo asegura una experiencia de usuario continua y clara, permitiendo reintentos rápidos o la salida al inicio sin frustración.

---

Con esto, buscamos establecer una estructura básica de navegación que pueda expandirse en próximas entregas.

### Ejemplo de fondo para el inicio
<img width="647" height="408" alt="image" src="https://github.com/user-attachments/assets/6c1ff91f-3ba2-4dc2-a683-426685c1cebf" />


