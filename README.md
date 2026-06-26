
# EXAMEN FINAL

---

## Información del proyecto

### Nombre del proyecto

$0.00

### Autora

Marianne Balkenhol

---

# Descripción objetiva

## ¿Qué es el proyecto?

Este proyecto es un sistema visual interactivo desarrollado en p5.js que busca representar una crítica hacia la cosificación de la mujer y la manera en que el cuerpo femenino puede ser tratado como un producto dentro de una lógica de consumo.

La obra toma como referencia visual el pasillo de carnes de un supermercado, las etiquetas de precio, los códigos de barras, los envases plásticos y los lectores de código. A través de estos elementos, el sistema transforma simbólicamente a la mujer en un objeto empacado, pesado, escaneado y valorizado.

El proyecto funciona mediante tres estados o pantallas: una pantalla de inicio, una pantalla de instrucciones y una pantalla de interacción. En la interacción principal, el usuario se enfrenta a una mujer/maniquí dentro de un paquete de carne, rodeada por relojes, códigos de barras, una etiqueta de supermercado y un lector de código que activa distintas respuestas visuales y sonoras.

---

## ¿Qué se ve en pantalla?

En pantalla aparecen tres momentos principales:

### Pantalla 1: Inicio

Se presenta la portada del proyecto y una estética vinculada al supermercado.

### Pantalla 2: Instrucciones

Se explican las reglas básicas de interacción.   

### Pantalla 3: Interacción

Se ve un pasillo de carnes de supermercado. En el centro aparece una bandeja rosada cubierta con plástico transparente, similar a un envase de carne. Dentro del paquete se encuentra una figura femenina/maniquí, presentada como si fuera un producto expuesto para la venta.

También aparecen relojes, códigos de barras, una etiqueta con información de producto, un lector de código y elementos gráficos que se alteran a medida que el usuario interactúa con la pantalla.

---

## ¿Qué elementos visuales aparecen?

Los principales elementos visuales del sistema son:

* Paquete de carne.
* Bandeja rosada con plástico transparente.
* Maniquí o cuerpo femenino dentro del envase.
* Pasillo de carnes de supermercado.
* Etiqueta de supermercado.
* Código de barras.
* Lector de código.
* Relojes animados.
* Códigos generados de forma aleatoria.
* Texto con la palabra “MUJER”.
* Mensajes como “valor” o “NO EN VENTA”.
* Cambios visuales según la cercanía del mouse.
* Música o sonido que se altera durante la interacción.

---

# Descripción conceptual

## Idea central del proyecto y relación con el sistema diseñado

La idea central del proyecto es representar cómo la mujer muchas veces es reducida socialmente a un objeto de consumo. El cuerpo femenino aparece sometido a una lógica de mercado donde se observa, se evalúa, se clasifica y se le asigna un valor.

El uso del paquete de carne permite hacer una relación directa entre cuerpo, consumo y deshumanización. La mujer aparece envasada como si fuera un producto de supermercado, lo que evidencia la violencia simbólica de convertir un cuerpo en mercancía.

La etiqueta, el peso, la fecha, el precio y el código de barras refuerzan esta idea. Son elementos que normalmente pertenecen a productos de venta, pero en este proyecto se aplican sobre una figura femenina. Esto genera una tensión visual incómoda, porque muestra cómo la mujer deja de ser vista como sujeto y pasa a ser tratada como objeto.

El pasillo de carnes funciona como escenario principal porque es un lugar asociado al consumo de cuerpos fragmentados, pesados, empacados y expuestos. Al trasladar esa lógica hacia la representación de una mujer, el sistema hace visible la crítica hacia la cosificación femenina.

Los relojes representan la presión del tiempo sobre el cuerpo femenino. A medida que el usuario se acerca a la muñeca, el tiempo se acelera, aludiendo a la presión social por mantenerse joven, deseable y disponible dentro de una lógica visual de consumo.

El lector de código funciona como un símbolo de validación comercial. Escanear el cuerpo significa intentar convertirlo en precio. Sin embargo, cuando el usuario presiona tres veces la tecla E, el sistema rompe esa lógica y aparece el mensaje de que la mujer no está en venta.

---

## Regla de oro del sistema

### Regla principal

Mientras más cerca está el mouse de la muñeca, más se altera el sistema.

La cercanía del usuario representa la mirada invasiva sobre el cuerpo femenino. Cuando el usuario se aproxima, los relojes se aceleran, los códigos aparecen con mayor intensidad y la música se vuelve más alta, rápida o incómoda.

Esto busca mostrar que la observación del cuerpo no es neutral. Mientras más se acerca el usuario, más evidente se vuelve la violencia de mirar, clasificar y consumir visualmente a la mujer.

---

### Segunda regla importante

Cuando el usuario se acerca al código o a la etiqueta, aparece un cuadro de escaneo que intenta asignarle un valor a la mujer.

Esta acción representa el momento en que el cuerpo femenino es leído como producto. El lector de código transforma simbólicamente a la mujer en mercancía, como si pudiera ser pesada, medida, escaneada y vendida.

---

### Tercera regla importante

Si el usuario presiona tres veces la tecla E, la interacción cambia de sentido y aparece el mensaje “LA MUJER NO ESTÁ EN VENTA” o “NO EN VENTA”.

Esta regla funciona como una ruptura dentro del sistema. Después de haber construido una lógica de consumo, el proyecto la niega. La tecla E permite cerrar la interacción con una respuesta crítica, rechazando la idea de que el cuerpo femenino pueda tener precio.

---

## ¿Cómo se relaciona esta lógica con la problemática de género elegida?

La problemática principal del proyecto es la cosificación de la mujer.

El sistema representa cómo el cuerpo femenino puede ser tratado como un objeto visual, comercial o deseable, perdiendo su identidad y su condición humana. El paquete de carne, el código de barras, la etiqueta y el lector de supermercado son elementos que normalmente pertenecen a productos de consumo, pero aquí se aplican sobre una figura femenina.

La mujer aparece como algo que puede ser exhibido, medido, observado, escaneado y valorizado.

La interacción también involucra al usuario dentro de la crítica. Al mover el mouse, acercarse a la muñeca y activar el lector de código, el usuario participa en la acción de mirar y consumir. Sin embargo, el sistema responde con incomodidad: los relojes se aceleran, la música se altera y los códigos aparecen con mayor frecuencia.

De esta manera, el proyecto muestra que la cosificación no es solo una imagen, sino también una acción. Mirar, medir, valorar y clasificar el cuerpo femenino son gestos que forman parte de una lógica de género que reduce a la mujer a producto.

---

# Input / Output y sistema

### INPUT

Los inputs principales del sistema son:

* Posición del mouse.
* Distancia entre el mouse y la muñeca.
* Distancia entre el mouse y el código de barras.
* Click del mouse para avanzar entre pantallas o activar interacciones.
* Tecla E, sirve para escanear código y es utilizada como acción final del sistema.
* Cantidad de veces que se presiona la tecla E.
* Valores aleatorios generados con `random()`.
* Variables integradas de p5.js como `width`, `height`, `mouseX` y `mouseY`.
* Sonido o música que cambia según la interacción.

---

### ¿Cómo se procesan y transforman?

El sistema procesa la posición del mouse para medir qué tan cerca está el usuario de la muñeca. Esa distancia se transforma en intensidad visual y sonora: mientras más cerca está el mouse, más rápido giran los relojes, más se alteran los códigos y más intensa se vuelve la música.

La cercanía al código de barras activa una lectura simbólica del cuerpo. Cuando el usuario se aproxima a la etiqueta o al código, aparece un cuadro de escaneo que muestra que el sistema está intentando asignarle un valor a la mujer.

La tecla E funciona como un contador. Cada vez que el usuario la presiona, el sistema registra una acción. Al presionarla tres veces, se activa el estado final, donde la lógica de venta se rompe y aparece el mensaje “NO EN VENTA”.

Los valores aleatorios permiten generar códigos nuevos, haciendo que el sistema parezca producir constantemente nuevas formas de clasificación, como si la mujer pudiera ser codificada una y otra vez.

---

### OUTPUT

Las respuestas visuales y sonoras del sistema son:

* Cambio entre pantalla de inicio, instrucciones e interacción.
* Aparición del paquete de carne con la figura femenina dentro.
* Movimiento y aceleración de los relojes.
* Generación de códigos de barras aleatorios.
* Aparición de un cuadro de escaneo.
* Alteración de la música.
* Aumento de velocidad e intensidad sonora al acercarse a la muñeca.
* Aparición de mensajes relacionados con valor o venta.
* Activación del mensaje final “NO EN VENTA”.
* Transformación del sistema desde una lógica de consumo hacia una crítica directa.

---

# Pensamiento computacional

## Reglas que gobiernan el sistema

* Si el usuario está en la pantalla de inicio y hace click, avanza a instrucciones y se activa la música de supermercado.
* Si el usuario está en instrucciones y hace click, entra a la interacción.
* Si el mouse se acerca a la muñeca, los códigos se generan con mayor velocidad y frecuencia.
* Si el mouse se acerca a la muñeca, la música de supermercado aumenta su volumen y se vuelve más veloz.
* Si el usuario presiona la tecla T, comienzan a generarse relojes en la pantalla.
* Si el mouse se acerca a la muñeca, las manillas de los relojes se aceleran y se vuelven más inestables.
* Si el usuario mantiene presionado el mouse, los códigos y los relojes cambian de dirección y comienzan a subir.
* Si el usuario mantiene presionado el mouse, las manillas de los relojes giran al revés.
* Si el mouse se acerca al código de barras de la muñeca, aparece un rectángulo rojo de escaneo.
* Si aparece el rectángulo rojo y el usuario mantiene presionada la tecla E, el sistema escanea el código.
* Si el sistema escanea el código por primera vez, se escucha una voz que dice “Mujer, precio de venta cero pesos”.
* Si el sistema escanea el código por segunda vez, se vuelve a repetir la lectura de valor.
* Si el sistema escanea el código por tercera vez, aparece el mensaje final “MUJER NO EN VENTA”.
* Si aparece “MUJER NO EN VENTA”, dejan de generarse códigos y relojes.
* Si aparece “MUJER NO EN VENTA”, el sistema se calma y se rompe la lógica de venta.
* Si el usuario presiona la tecla R, el sistema vuelve a la pantalla inicial.


---

## Explicación de la interactividad

La interactividad del sistema busca que el usuario no sea solo un espectador, sino parte del problema representado. Al mover el mouse hacia la muñeca, el usuario se acerca simbólicamente al cuerpo femenino y activa una respuesta incómoda del sistema.

Los relojes acelerados representan la presión del tiempo, el envejecimiento y la exigencia constante sobre el cuerpo de la mujer. Los códigos de barras representan la clasificación y la pérdida de identidad. La música alterada refuerza la incomodidad de la escena y transforma la interacción en una experiencia más tensa.

El lector de código representa la acción de convertir el cuerpo en producto. Cuando el usuario intenta escanear, el sistema evidencia la violencia de asignarle valor comercial a una persona.

Finalmente, la tecla E permite romper la lógica del sistema. Al presionarla tres veces, la obra deja de funcionar como una simulación de venta y aparece el mensaje “NO EN VENTA”. Esta acción transforma el cierre del proyecto en una negación directa de la cosificación femenina.

---

# Referentes

### Mujer empaquetada 
<img width="736" height="957" alt="Fresh Face" src="https://github.com/user-attachments/assets/ef4a4de6-9af6-4ce9-8ebf-4d0bcffdae2b" />


### Etiqueta de carne

La etiqueta de carne funciona como referente visual directo para construir la estética del proyecto. De este referente se toman elementos como el código de barras, la fecha, el peso, el precio y la estructura gráfica propia de un producto de supermercado.

<img width="950" height="511" alt="image" src="https://github.com/user-attachments/assets/c68d5205-7735-4a23-aeaf-34be015a3e8e" />

---

### Vanessa Beecroft

Vanessa Beecroft trabaja con cuerpos femeninos presentados de manera repetitiva, rígida y casi maniquizada. Sus obras sirven como referente para pensar la pérdida de identidad individual y la manera en que el cuerpo femenino puede ser observado como objeto visual.

<img width="2048" height="1624" alt="image" src="https://github.com/user-attachments/assets/c5badb8f-9ebd-4ecc-9890-ad3f8b5e8797" />


---


# Diagrama de Flujo

<img width="3925" height="8192" alt="Untitled diagram-2026-06-26-044145" src="https://github.com/user-attachments/assets/c4a6b80b-98b2-4121-945e-ed5d4078ecb7" />


MÁS CÁLIDAD
[diagrama examen.pdf](https://github.com/user-attachments/files/29367274/diagrama.examen.pdf)












---

# Código p5.js

En esta sección se debe insertar el código final del proyecto en p5.js.

El código debe incluir:

* Variables propias para controlar estados, códigos, velocidad, contador de tecla E y elementos visuales.
* Variables integradas de p5.js como `width`, `height`, `mouseX` y `mouseY`.
* Tres estados principales: inicio, instrucciones e interacción.
* Imágenes del paquete, la muñeca, el pasillo de carnes o los elementos visuales principales.
* Generación aleatoria de códigos mediante `random()`.
* Transformaciones mediante `map()` para relacionar distancia del mouse con velocidad, sonido o movimiento.
* Condicionales `if`, `else if` y `else` para controlar los estados del sistema.
* Un bucle `for` para generar códigos, relojes o patrones visuales.
* Funciones propias para ordenar el sistema, como dibujar relojes, generar códigos, mostrar pantallas y detectar interacción.
* Función `windowResized()` para que el sistema sea responsivo.

```javascript
// PEGAR AQUÍ EL CÓDIGO FINAL DEL SKETCH
```

---

# Link editable del sketch

PEGAR AQUÍ EL LINK FINAL DEL SKETCH DE P5.JS
