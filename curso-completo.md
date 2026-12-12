# Geometría diferencial

> Curvas y superficies con el cálculo: curvatura y torsión, el triedro de Frenet, las formas fundamentales, la aplicación de Gauss, el teorema egregio, las superficies regladas, las geodésicas, Gauss-Bonnet y una introducción a la geometría riemanniana.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-geometria-diferencial/

---

# Tabla de contenido

*Los 10 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria-diferencial/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Curvas

Una curva queda determinada, salvo movimientos rígidos, por cuánto se dobla y cuánto se tuerce en cada punto.

### 01. Curvas planas: longitud y curvatura

Curvas parametrizadas, longitud de arco, curvatura con signo y el círculo osculador.

- Curvas parametrizadas y curvas regulares
- Reparametrización y la longitud de arco (la integral de longitud está en Cálculo en varias variables)
- La curvatura con signo y el círculo osculador
- La evoluta y la involuta
- El teorema fundamental de las curvas planas: la curvatura determina la curva
- Curvas cerradas: el índice de rotación y el teorema de los cuatro vértices (enunciados)

**Laboratorios**

- Círculo osculador: desliza un punto por una curva y mira el círculo que mejor la aproxima, con su radio 1/κ
- Dibuja la curvatura: traza una función κ(s) con el dedo y mira la curva que la tiene, construida en vivo
- Evoluta e involuta: desliza un punto por una elipse o una cicloide y mira el centro de curvatura trazar la evoluta; desenrolla un hilo tenso y mira la involuta
- Longitud de arco: reparametriza una curva y mira cómo los puntos igualmente espaciados en t se amontonan, y los de s quedan a la misma distancia
- Índice de rotación: dibuja una curva cerrada y mira girar su vector tangente; la página cuenta las vueltas y marca los vértices

**Prácticas**

- Con NumPy y `scipy.integrate.solve_ivp`, reconstruye la curva plana que tiene curvatura κ(s) = s (la clotoide). Qué observar: la espiral de Cornu, la curva que se usa en las transiciones de carreteras y vías de tren

**La idea clave:** La curvatura es la velocidad a la que gira la tangente cuando se recorre la curva a velocidad uno.

### 02. Curvas en el espacio: el triedro de Frenet

Curvatura y torsión, las fórmulas de Frenet-Serret y la clasificación de las curvas por congruencia.

- El vector tangente, la normal principal y la binormal
- Curvatura y torsión
- Las fórmulas de Frenet-Serret
- La forma canónica local: cómo se ve una curva cerca de un punto
- El teorema fundamental: curvatura y torsión determinan la curva salvo movimientos rígidos (usa existencia y unicidad de Ecuaciones diferenciales ordinarias)
- Hélices y curvas de pendiente constante

**Laboratorios**

- El triedro móvil: desliza el triedro de Frenet a lo largo de una hélice o de un nudo de trébol y mira girar T, N y B
- Curvatura y torsión a mano: elige κ y τ constantes o variables y mira la curva que resulta
- La forma canónica local: acércate a un punto de una curva y mira su proyección sobre los planos osculador, normal y rectificante: una parábola, una cúspide y una cúbica
- Pendiente constante: dibuja una curva en el plano, elévala con una pendiente fija y mira el cociente τ/κ quedarse constante, como dice el teorema de Lancret

**Prácticas**

- Con SymPy, calcula la curvatura y la torsión de la hélice (a cos t, a sen t, bt) y de la curva (t, t², t³). Qué observar: que en la hélice ambas son constantes y en la cúbica alabeada no

**La idea clave:** Una curva en el espacio queda determinada por su curvatura y su torsión: dos funciones bastan.

## Parte 2 · Superficies en R³

La primera forma mide sobre la superficie, la segunda mide cómo se dobla en el espacio, y Gauss descubrió que una parte de la segunda depende solo de la primera.

### 03. Superficies regulares

Qué es una superficie, cómo se parametriza y qué es su plano tangente.

- Superficies regulares: parametrizaciones locales y cartas
- Gráficas de funciones y conjuntos de nivel (el teorema de la función implícita está en Cálculo en varias variables)
- Cambio de parámetros
- Funciones diferenciables sobre superficies
- El plano tangente y la diferencial de una aplicación
- Ejemplos que recorren el curso: esfera, cilindro, cono, toro, catenoide, helicoide y silla

**Laboratorios**

- Parametrizaciones: mueve los parámetros (u, v) por un rectángulo y mira la cuadrícula deformarse sobre la esfera, el toro o el helicoide
- El plano tangente: arrastra un punto sobre una superficie y mira el plano tangente y los vectores de la base
- Cambio de parámetros: cubre la esfera con las dos cartas estereográficas y mira la función de transición en la zona donde se solapan
- ¿Es regular? Elige una parametrización (el cono con vértice, la silla, una superficie con cúspide) y mira a la página buscar los puntos donde xᵤ × xᵥ se anula

**Prácticas**

- Con SymPy, calcula el vector normal de la parametrización del toro y encuentra los puntos donde se anula. Qué observar: que no hay ninguno, así que la parametrización es regular en todo el toro

**La idea clave:** Una superficie es un conjunto que localmente se ve como un pedazo del plano deformado de manera diferenciable.

### 04. La primera forma fundamental: medir sobre la superficie

Longitudes, ángulos y áreas desde adentro, la orientación y las isometrías.

- La primera forma fundamental: E, F y G
- Longitud de curvas y ángulos sobre la superficie
- El área (la integral de superficie está en Cálculo en varias variables)
- Orientación y la banda de Möbius
- Isometrías locales: el plano y el cilindro son la misma geometría
- Aplicaciones conformes y los mapas: Mercator y la proyección estereográfica

**Laboratorios**

- Desenrolla un cilindro y un cono sobre el plano y mira que las distancias medidas en la superficie no cambian
- Mapas del mundo: compara Mercator, estereográfica y de áreas iguales, con los círculos de Tissot que muestran qué deforma cada una
- Calculadora de E, F y G: escribe una parametrización, traza una curva u(t), v(t) sobre ella y mira las derivadas, los productos y la longitud calculados paso a paso
- Orientación: lleva un vector normal alrededor de la banda de Möbius y del cilindro, lado a lado, y mira que en la banda vuelve invertido

**Prácticas**

- Con SymPy, calcula E, F y G de la proyección de Mercator y verifica que E = G y F = 0. Qué observar: que conserva ángulos (es conforme) pero el factor de escala crece sin cota hacia los polos

**La idea clave:** La primera forma fundamental es la regla para medir sin salir de la superficie.

### 05. Curvas en una superficie y la aplicación de Gauss

La segunda forma fundamental, las curvaturas principales y las curvaturas de Gauss y media.

- Curvatura normal y geodésica de una curva sobre la superficie; el teorema de Meusnier
- La aplicación de Gauss y su diferencial, el operador de forma
- La segunda forma fundamental
- Curvaturas principales y la fórmula de Euler
- Curvatura de Gauss y curvatura media
- Puntos elípticos, hiperbólicos, parabólicos y planos; la indicatriz de Dupin
- Líneas de curvatura y líneas asintóticas

**Laboratorios**

- La aplicación de Gauss: pinta una región de la superficie y mira su imagen sobre la esfera, con el cociente de áreas que se acerca a K
- Curvatura normal: gira una dirección tangente en un punto y mira la curvatura de la sección normal oscilar entre κ₁ y κ₂
- La indicatriz de Dupin: mueve un punto por el toro de afuera hacia adentro y mira la indicatriz pasar de elipse a par de rectas y a hipérbolas
- Líneas de curvatura y asintóticas: mira las dos familias sobre una silla y un elipsoide, y dónde se cortan en ángulo recto
- Meusnier: inclina un plano que contiene una dirección tangente fija y mira el radio de curvatura de la sección cambiar como el coseno del ángulo

**Prácticas**

- Con SymPy, calcula la curvatura de Gauss y la media del toro y grafica K sobre la superficie con un mapa de colores en Matplotlib. Qué observar: que K es positiva afuera, negativa adentro y cero en los círculos de arriba y de abajo

**La idea clave:** La curvatura de Gauss es el producto de las curvaturas principales: positiva en una cúpula, negativa en una silla.

### 06. El teorema egregio de Gauss

La curvatura de Gauss depende solo de la primera forma fundamental: por qué no existe un mapa plano y fiel de la Tierra.

- El triedro de Darboux y los símbolos de Christoffel
- Las ecuaciones de Gauss y de Codazzi-Mainardi
- El teorema egregio, con su demostración
- Consecuencias: ningún mapa de la esfera conserva distancias
- La pizza doblada: por qué al curvar en una dirección se pone rígida en la otra
- El teorema de Bonnet: las formas fundamentales determinan la superficie (enunciado)

**Laboratorios**

- Aplana un trozo de esfera: intenta extenderlo sobre el plano y mira dónde se estira o se arruga, según K
- La pizza: dobla una superficie plana en una dirección y mira cómo se vuelve imposible doblarla en la perpendicular sin estirar
- Christoffel en vivo: escribe una parametrización y mira a la calculadora obtener los símbolos de Christoffel y K solo con E, F y G, junto al K que da la segunda forma
- Del catenoide al helicoide: mueve un deslizador que deforma una superficie en la otra y mira que cada punto conserva su curvatura de Gauss mientras la forma cambia

**Prácticas**

- Con SymPy, calcula K a partir solo de E, F y G con la fórmula de Brioschi para la esfera y el catenoide, y compárala con el producto de las curvaturas principales. Qué observar: que coinciden, y que el helicoide, isométrico localmente al catenoide, tiene la misma K

**La idea clave:** La curvatura de Gauss es intrínseca: una hormiga puede medirla sin salir de la superficie.

### 07. Superficies regladas y desarrollables

Superficies hechas de rectas, cuáles se pueden desenrollar sobre el plano y la línea de estricción.

- Superficies regladas: una recta que se mueve a lo largo de una curva
- Ejemplos: el hiperboloide, el paraboloide hiperbólico y el helicoide
- La línea de estricción y el parámetro de distribución
- Superficies desarrollables: cilindros, conos y superficies tangentes
- Una reglada es desarrollable si y solo si su curvatura de Gauss es cero
- Aplicaciones: chapas, techos y la arquitectura de Gaudí

**Laboratorios**

- Arma una superficie reglada: dibuja la curva directriz y la dirección de la recta, y mira la superficie y su curvatura
- Desarrolla: corta un cono o una superficie tangente y extiéndela sobre el plano sin estirar
- La línea de estricción: mueve las reglas de un hiperboloide o de un helicoide y mira en cada recta el punto más cercano a la vecina, que traza la línea de estricción
- ¿Desarrollable? Elige una reglada, predice si K = 0 y mira el plano tangente a lo largo de una regla, que se mantiene fijo o gira

**Prácticas**

- Con SymPy, calcula K para la superficie tangente de una hélice y para el helicoide. Qué observar: que la primera tiene K = 0 en todo punto (es desarrollable) y la segunda no, aunque las dos están hechas de rectas

**La idea clave:** Hecha de rectas no basta para desenrollarse: hace falta que el plano tangente sea el mismo a lo largo de cada recta.

## Parte 3 · Geometría intrínseca

Lo que se puede medir desde adentro: caminos más cortos, la suma de los ángulos de un triángulo y los espacios curvos abstractos.

### 08. Derivada covariante y geodésicas

Las rectas de una superficie curva: curvas sin aceleración tangente que minimizan la distancia localmente.

- La derivada covariante y el transporte paralelo
- Curvatura geodésica
- Geodésicas y sus ecuaciones (la existencia y unicidad viene de Ecuaciones diferenciales ordinarias)
- Las geodésicas de la esfera, el cilindro y el cono
- Superficies de revolución y la relación de Clairaut
- La aplicación exponencial y las coordenadas geodésicas polares
- Las geodésicas minimizan la longitud localmente

**Laboratorios**

- Geodésicas en el toro: dispara una geodésica desde un punto con el ángulo que elijas y mira si se cierra, se queda en una banda o llena la superficie
- Transporte paralelo en la esfera: lleva un vector por un triángulo geodésico y mira cuánto vuelve girado
- Clairaut: dispara geodésicas sobre un florero de revolución y mira r·sen ψ conservarse mientras la geodésica rebota en los paralelos donde el ángulo se acaba
- La aplicación exponencial: dispara geodésicas de la misma longitud desde un punto de la esfera en todas las direcciones y mira el círculo geodésico, que se cierra en el antípoda
- ¿Minimizan? Arrastra un camino entre dos puntos de la esfera y compara su longitud con el arco corto y el arco largo del círculo máximo

**Prácticas**

- Con `solve_ivp`, integra las ecuaciones de las geodésicas sobre un elipsoide o un toro y dibújalas con Matplotlib. Qué observar: que la cantidad de Clairaut r cos θ se mantiene constante a lo largo de cada geodésica de la superficie de revolución

**La idea clave:** Una geodésica es una curva que no gira vista desde la superficie: la recta de un mundo curvo.

### 09. El teorema de Gauss-Bonnet

La curvatura total de una superficie cerrada depende solo de su número de agujeros.

- Triángulos geodésicos: la suma de los ángulos y la curvatura encerrada
- El teorema de Gauss-Bonnet local, demostrado
- Triangulaciones y la característica de Euler (la topología de las superficies se usa aquí; los espacios topológicos están en Topología)
- El teorema de Gauss-Bonnet global
- Consecuencias: la curvatura total de la esfera es 4π, la del toro es 0
- El índice de un campo de vectores y el teorema de Poincaré-Hopf (enunciado)

**Laboratorios**

- Triángulo en la esfera: arrastra los vértices y mira cómo el exceso de la suma de los ángulos sobre 180° es el área del triángulo
- Deforma una esfera en una papa: mira cómo la curvatura cambia de lugar mientras la integral total se queda en 4π
- La característica de Euler: triangula una esfera, un toro o un doble toro, refina la triangulación y mira que V − A + C no cambia
- Poincaré-Hopf: dibuja un campo de vectores en la esfera y mira la suma de los índices de sus ceros, que siempre da 2
- Gauss-Bonnet local: dibuja una región en una superficie y mira las tres cuentas, la integral de K, la curvatura geodésica del borde y los ángulos exteriores, sumar 2π

**Prácticas**

- Con SciPy (`dblquad`), integra la curvatura de Gauss sobre el toro y sobre un elipsoide con varios semiejes. Qué observar: que el toro da 0 y el elipsoide siempre 4π, sin importar los semiejes

**La idea clave:** Integrar la curvatura, que es local, da un número topológico, que es global: 2π por la característica de Euler.

### 10. Introducción a la geometría riemanniana

Una métrica sin espacio ambiente: el plano hiperbólico, las variedades y la curvatura en dimensión mayor.

- Una métrica abstracta: la primera forma fundamental sin superficie
- El plano hiperbólico: el semiplano de Poincaré y el disco
- Geodésicas hiperbólicas y la geometría no euclídea
- Variedades diferenciables, en su idea
- El tensor de curvatura de Riemann y la curvatura seccional
- Hacia la relatividad general: el espacio-tiempo curvo

**Laboratorios**

- El disco de Poincaré: traza geodésicas entre dos puntos, construye un triángulo y mira que sus ángulos suman menos de 180°
- Paralelas hiperbólicas: dada una recta y un punto, mira las infinitas rectas por el punto que no la cortan
- Semiplano y disco lado a lado: mueve un triángulo en el semiplano de Poincaré y míralo a la vez en el disco con la transformación de Cayley
- Una métrica abstracta: escribe E, F y G y mira círculos geodésicos del mismo radio repartidos por el plano, que se agrandan o se encogen según la métrica

**Prácticas**

- Con NumPy y Matplotlib, dibuja un mosaico del disco de Poincaré aplicando reflexiones en geodésicas a un triángulo inicial. Qué observar: que todos los triángulos son congruentes en la métrica hiperbólica aunque en el dibujo se vean cada vez más pequeños cerca del borde

**La idea clave:** La geometría vive en la métrica, no en el espacio donde se dibuja: basta una forma de medir para tener curvatura.
