# Hiperesfera en red

> *Siento la embriaguez de lo que no se mueve, la ilusión de haber conquistado el espacio sin salir de mi habitación: una especie de omnipresencia divina y miserable. Todo está a mi alcance y nada puedo tocar. Y es que no estoy en la red: soy su límite…*

Pieza de arte generativo para navegador. Muestra una red de nodos sobre una hiperesfera que gira en 4, 5, 7 y 24 dimensiones, proyectada a tres. La acompañan un poema, música generativa y consolas de código que leen la animación en tiempo real.

Lo que ves en pantalla no es una esfera: es la sombra en tres dimensiones de un objeto que vive en más dimensiones. Los nodos aparecen y desaparecen al escapar por direcciones invisibles. Dos nodos se unen solo cuando están cerca en esas dimensiones ocultas, nunca por estar cerca en la pantalla. Todo parece al alcance y, sin embargo, nada se toca.

---

## Cómo verla

**En línea:** activa GitHub Pages (instrucciones abajo) y abre la dirección que te dé GitHub.

**En tu computadora:** descarga `index.html` y ábrelo en un navegador moderno (Chrome, Firefox, Safari o Edge). Necesita conexión a internet la primera vez, porque carga Three.js y las tipografías desde CDN.

Para escuchar la música, toca el botón **Sonido**: los navegadores no permiten que una página suene sin un clic previo.

---

## Elementos de la obra

### La hiperesfera
- 540 nodos sobre una esfera de 4 dimensiones (S³) que gira al mismo tiempo en los planos xw, yz y zw.
- Se proyecta a tres dimensiones. Cuando un nodo se aleja por las dimensiones ocultas, se hunde hacia el centro y se apaga; al volver, se enciende en otro lugar.
- Dos nodos se enlazan si su distancia en el espacio de más dimensiones es menor que un umbral. Cuando tres nodos están muy próximos, forman un triángulo translúcido.
- Lo que está al frente se ve nítido y lo del fondo se desenfoca, como en una fotografía. Una niebla interior y un polvo en el borde dan atmósfera.

### Las dimensiones
El botón **Dimensiones** cambia entre:

| Dimensión | Esfera | Planos de giro | Dimensiones ocultas |
|---|---|---|---|
| 4D | S³ | 3 | 1 |
| 5D | S⁴ | 5 | 2 |
| 7D | S⁶ | 8 | 4 |
| 24D | S²³ | 42 | 21 |

En cada dimensión se ajustan el brillo y el radio de conexión para que la red siga viéndose. La 24D, la dimensión de la red de Leech, se desbloquea solo cuando el poema termina por primera vez. Ahí la red se disuelve a propósito: quedan nudos pequeños y una niebla espesa.

### El poema
Los versos aparecen uno por uno y la red reacciona a ellos:
- *“Todo está a mi alcance y nada puedo tocar”*: los enlaces se encogen y la red se deshace en puntos sueltos.
- *“Y es que no estoy en la red”*: los enlaces regresan.
- *“soy su límite…”*: la cámara se aleja, los nodos se apagan y solo brilla la frontera de la esfera.

### Las consolas
Cuatro consolas se escriben solas, carácter por carácter, con colores de editor de código (paleta One Dark):

| Consola | Posición | Qué muestra |
|---|---|---|
| `rot4d.log` | arriba a la izquierda | Semilla de la visita, ángulos de giro y matriz de rotación (4×4, 5×5, 7×7 o un fragmento de 24×24) |
| `nodos.stream` | arriba a la derecha | Coordenadas de nodos al azar en la hiperesfera y en 3D, su luz, enlaces vivos y cada nota que suena |
| `parse(verso)` | abajo a la izquierda | Análisis de cada verso en formato de sesión de Python: palabras, sílabas, palabras clave y efecto sobre la red |
| `proyectar.js` | abajo a la derecha | El código que proyecta la hiperesfera a tres dimensiones |

En pantallas angostas solo se muestran la primera y la tercera.

### La música
- Solo suenan notas, sin fondo continuo ni ritmo fijo, y únicamente cuando nace un enlace.
- La altura del enlace en la esfera decide la nota, su posición horizontal decide el lado del que suena, y su brillo y cercanía deciden el volumen.
- Cada verso elige un acorde, y las notas se toman de él.
- La imagen escucha la música: cada nota hace destellar su enlace, la esfera late y la niebla titila.

### Ninguna visita se repite
Cada vez que se abre la página, la red nace de una semilla distinta, tomada de la fecha y la hora más un número al azar. La consola la muestra al inicio, por ejemplo `semilla = 20261203.1404-a3f1`.

---

## Controles

| Control | Función |
|---|---|
| Arrastrar | Girar la cámara |
| Rueda del ratón | Acercar o alejar |
| **Guía** | Abre la explicación de la obra (se abre sola en la primera visita) |
| **Pausa** | Detiene o reanuda el giro |
| **Texto** | Muestra u oculta el poema |
| **Sonido** | Activa o silencia la música |
| **Dimensiones** | Cambia entre 4D, 5D, 7D y 24D |
| Giro 4D | Velocidad de la rotación en las dimensiones ocultas |
| Conexiones | Qué tan cerca deben estar dos nodos para unirse |
| Profundidad | Cuánto se desenfoca lo que está lejos |

Si el sistema tiene activada la opción de reducir el movimiento, la obra empieza en pausa y el poema aparece completo y fijo.

---

## Tecnología

- Un solo archivo, `index.html`, sin compilación ni dependencias locales.
- [Three.js r128](https://threejs.org/) desde cdnjs, con shaders propios para los nodos y el desenfoque.
- Web Audio API para la música, sin bibliotecas.
- Tipografías de Google Fonts: Cormorant Garamond, Jost y JetBrains Mono.

### La matemática
- Los nodos se generan como vectores aleatorios normalizados en ℝⁿ. Parte de ellos se agrupa alrededor de centros, también aleatorios, para formar los racimos densos.
- La rotación se compone de giros en planos de coordenadas (rotaciones de Givens) aplicados en secuencia.
- La proyección a 3D toma la dirección de las tres coordenadas visibles y hunde el nodo según la norma de las coordenadas ocultas: `r = 1 − 0.16 · ‖oculto‖`.
- El brillo de cada nodo decrece de forma suave con esa misma norma.

---

## Publicar con GitHub Pages

1. Sube `index.html` y `README.md` a la raíz del repositorio.
2. En el repositorio, ve a **Settings → Pages**.
3. En **Source**, elige **Deploy from a branch**; luego elige la rama `main` y la carpeta `/ (root)`, y guarda.
4. En uno o dos minutos, la obra estará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

---

## Créditos

- Concepto y texto: (agrega tu nombre)
- Desarrollo: hecho con la ayuda de Claude (Anthropic)

## Licencia

Aún sin licencia. Si quieres que otras personas puedan usar o modificar la obra, agrega un archivo `LICENSE`: por ejemplo MIT para el código o Creative Commons para el texto y la obra.
