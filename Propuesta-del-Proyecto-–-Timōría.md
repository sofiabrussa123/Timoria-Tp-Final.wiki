# Propuesta del Proyecto – Timōría

## Integrantes
- Sofía Brussa  
- Juan Ferrando  
- Enzo Stigliano  

**Curso:** 6to 2da  
**Fecha:** 21/04/2025  

---

## 1. Introducción

El presente documento tiene como fin presentar la propuesta de un videojuego titulado **"Timōría"**, desarrollado en Java utilizando la librería LibGDX, en el marco de la materia Programación de Redes. El proyecto se centrará en una experiencia narrativa y cooperativa con un enfoque mitológico, psicológico y aventurero.

---

## 1.1 Objetivo

Desarrollar un videojuego 2D con fuerte carga narrativa, inspirado en la mitología griega y con elementos de aventura, plataformas, resolución de acertijos y cooperación entre jugadores.

---

## 1.2 Alcance

El videojuego contará con múltiples niveles conectados, personajes de distintas épocas, una narrativa ramificada y un sistema de progreso basado en recolección de objetos, resolución de puzzles y cooperación estratégica. Se jugará en modo multijugador para 2 o 3 personas (idealmente 3).

---

### 1.2.1 Alcance Mínimo

#### _Niveles y narrativa_
- Un nivel jugable completo con estética definida.
- Historia introductoria sin ramificaciones.
- Un solo jefe final al final del nivel.

#### _Mecánicas implementadas_
- Movimiento lateral, saltar y agacharse.
- Interacción con objetos básicos como palancas o puertas.
- Un solo tipo de enemigo básico.

#### _Funcionalidad multijugador_
- Juego local o red local para 2 jugadores.
- Comunicación mediante emojis predeterminados.

#### _Progresión del jugador_
- Recolección de dracmas limitada a una mejora posible (por ejemplo, vida o velocidad).
- Tienda con un objeto disponible para compra.

#### _Recursos visuales y sonoros_
- Personajes diferenciados por color.
- Sprite base para jugador y enemigo.
- Una pista musical principal y efectos básicos para acciones clave.


---

### 1.2.2 Alcance Máximo

#### _Niveles y narrativa_
- Tres niveles con ambientaciones distintas (Miedo, Ira, Tristeza).
- Jefes únicos por nivel con habilidades especiales.
- Narrativa parcialmente ramificada con cambios en diálogos o situaciones
según elecciones del jugador.

#### _Mecánicas implementadas_
- Todas las previstas: doble salto, puzles cooperativos, tienda, inventario persistente, habilidades desbloqueables, interacción prolongada con el entorno.

#### _Funcionalidad multijugador_
- Juego para 3 jugadores conectados en red.
- Interacción cooperativa avanzada en desafíos que requieren sincronización.
- Sistema de comunicación mediante emotes ampliado.

#### _Progresión del jugador_
- Tienda con variedad de objetos y mejoras desbloqueables.
- Recolección de dracmas y memoria con impacto directo en la jugabilidad y narrativa.
- Estadísticas configurables: vida, velocidad, ataque.

#### _Recursos visuales y sonoros_
- Diseño gráfico coherente entre niveles, con arte personalizado.
- Tres pistas musicales distintas, una por nivel.
- Efectos sonoros para ataques, interacciones y ambiente.

---

## 2. Descripción General

**Timōría** es un videojuego de plataformas 2D de scrolling contínuo con una fuerte carga narrativa, ambientado en el inframundo griego. El jugador controla a un alma que ha fallecido y llega al más allá, enfrentando desafíos en un intento por obtener una segunda oportunidad en la vida. Sin embargo, no está solo: otras almas comparten su destino, y el camino hacia la redención se ve empañado por una competencia mortal.

---

## 2.1 Tácticas de Trabajo

- Distribución de roles: programación, narrativa, arte, testing.
- Herramientas: Java, LibGDX.
- Metodología ágil: desarrollo semanal en etapas (prototipo → desarrollo → prueba → revisión).

---

## 2.2 Bocetos Ilustrativos

![image](https://github.com/user-attachments/assets/ea8a03c0-32f0-477e-a2bc-eb8444fe74e7)
![image](https://github.com/user-attachments/assets/eb82d83a-6b01-4e4c-8b29-21d875d819e2)
![image](https://github.com/user-attachments/assets/5a949d70-312a-4fbb-991a-a6295f6f9700)


---

## 2.3 Mecánicas de Juego

### _Movimiento_
- A / D: moverse (Hacia izquierda o derecha)
- W: apuntar hacia arriba
- S: agacharse
- Espacio: saltar

### _Interacción con el entorno_
- E (presionar): Activar interruptores, recoger objetos, interactuar con mecanismos.
- E (mantener): Interacciones prolongadas (mover plataformas, liberar jugadores atrapados).

### _Acciones especiales_
- Tecla Q: : Ejecutar emotes o señales de comunicación no verbal (ej. "ven aquí", "peligro", "ayuda").

### _Inventario_
- Inventario persistente que conserva equipamiento tras morir.
- Acceso manual: doble click o click derecho + "Equipar".
- Sección de habilidades con números para acceso rápido, solo se muestra dentro del inventario

### _Tienda_
- Ubicada en distintos puntos de niveles.
- Compra de objetos que mejoran estadísticas y habilidades.
- Objetos especiales para puzzles requieren cierto nivel de memoria, reflejado en diálogos narrativos.

### _Sistema de progresión_
- Progresión Simbólica: basada en la compra de objetos que proporcionan ventajas.

#### _Mejoras y Habilidades_
  - Recolección de dracmas para:
  - Comprar armas con habilidades especiales (doble salto, mayor velocidad).
  - Adquirir objetos emocionales que desbloquean recuerdos, profundizando en la narrativa

### _Diseño de niveles_
![image](https://github.com/user-attachments/assets/fa87f417-367b-44c7-9718-cae904d2f97a)

### _Estadísticas de personaje_
- Vida: determina la resistencia.
- Memoria: contador que desbloquea nuevas opciones de tienda.
- Mejoras con dracmas: velocidad, salto, potencia de ataque.


### _Interacción entre jugadores_
- Emotes predeterminados
- Desafíos cooperativos

### _Condiciones de victoria/derrota_
- Victoria: un jugador elimina a los demás
- Derrota: mueren atrapados o se eliminan mutuamente

---

## 2.4 Referencias de Audio

- Playlist: 
- [Soundtrack_1](https://youtube.com/playlist?list=PLYgLX_Ij3lO7h986FMxYamFjNE7n5fvMw&si=sdg6xqHN1zw24Hda)
- [Soundtrack_2](https://www.youtube.com/watch?v=CUa26PtD-Bg&list=PLgDTUoRbykKI5RKVq-Ge71XMFWENVy0E_)
- [Soundtrack_3](https://www.youtube.com/watch?v=qX5RqGm712E)

---

## 3. Aportes

### _Referencias e inspiraciones_
- Undertale  
- Hollow Knight  
- Barotrauma  
- Mitología Griega  
- Saga Percy Jackson

**_Diferenciadores clave:_**

- Mientras Percy Jackson utiliza la mitología como contexto moderno, "Timōría" la transforma en una experiencia simbólica, sombría y existencial.
- Los objetos obtenidos desbloquean recuerdos emocionales del pasado de los personajes, entrelazando narrativa y mecánicas.
- La estética multi epocal de los personajes refuerza su diversidad narrativa y visual.
- El sistema de tienda permitirá a los jugadores obtener objetos o habilidades que no solo ayudan a avanzar, sino también a profundizar su vínculo con la historia y su personaje.

