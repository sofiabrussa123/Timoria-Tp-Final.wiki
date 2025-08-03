# 📌 Preentrega Nº2 – Informe de Progreso

---

## 🖼️ Diseño de Pantallas

Para comenzar con el sistema de pantallas, elegimos como fondo principal una **imagen con estética de cueva**, que establece la ambientación inicial.

### 🚪 Pantalla de Inicio

Funciona como pantalla de carga y menú principal. Incluye dos botones básicos:

- **Jugar**
- **Salir**

Este setup permite empezar con la navegación entre pantallas.

### 🎓 Nivel Inicial (Tutorial)

Al presionar **"Jugar"**, se carga un único nivel simple. Su propósito es que el jugador explore libremente los movimientos y mecánicas disponibles sin riesgo de frustración, anticipando futuras ampliaciones.

### 🎮 Menú In-Game

Al presionar `ESC` (o `"P"`), se despliega un menú contextual con opciones:

- **Reiniciar nivel**
- **Mostrar instrucciones**
- **Salir al menú principal**

Esto permite al jugador mantener control sin reiniciar el juego completo.

[Instrucciones que aparecen tanto en el menu de pausa como en el de inicio]
<img width="1920" height="1080" alt="fgdfd (1)" src="https://github.com/user-attachments/assets/3d74c90c-63e0-4bb7-ac28-b5334638169c" />

### ☠️ Pantalla de Muerte

Al morir, se muestra una pantalla con otra imagen y frases personalizadas como:

> “Caíste, pero el vacío aún te llama.”  
> “Un susurro apagó tu llama.”

Incluye botones de control:

- **Reiniciar nivel**
- **Silenciar/activar música**
- **Volver al menú principal**

Este flujo asegura continuidad y evita frustraciones.

---

## 🧠 Diseño de Mecánicas

El jugador se mueve con **A/D** y salta con **W**. Las animaciones acompañan cada acción. La cámara sigue al jugador suavemente, reforzando la inmersión. Las hitboxes están diseñadas cuidadosamente para evitar colisiones erróneas.

Los enemigos detectan al jugador, lo persiguen y atacan de forma reactiva. El sistema de botones permite interacciones claras. La condición de victoria está definida sin ambigüedades.

---

## 🎨 Entorno y Estética

Se integraron fondos personalizados para el nivel y el menú de inicio. Los `Viewports` aseguran proporciones correctas en todas las resoluciones. Las plataformas están ubicadas tanto por desafío como por estética.

![Fondo](https://github.com/user-attachments/assets/d8fb3750-48da-4de5-9be0-1ef2ae679d88)
![FondoNivel1](https://github.com/user-attachments/assets/15aee5c0-109b-4d5f-a15b-bd3694fd8907)
---

## 🧭 Navegación entre Pantallas

El sistema garantiza navegación reversible entre:

- Menú principal
- Pantalla de instrucciones
- Menú de pausa
- Pantalla de muerte

Cada pantalla conserva el contexto de retorno, evitando cortes en la experiencia.

---

## 🔊 Sonido e Interacción

La música de fondo acompaña sin saturar. Los efectos de sonido enfatizan momentos clave como el daño. Los menús permiten activar o desactivar música y efectos, dando control al jugador.

---

## ⚙️ Control del Sistema

La implementación del `InputProcessor` permite un control quirúrgico del input. No hay interferencias ni glitches al cambiar de pantalla, pausar o morir. Se asegura la restauración perfecta del estado de juego.
