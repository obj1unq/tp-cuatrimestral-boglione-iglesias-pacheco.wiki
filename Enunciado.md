Programación con Objetos I
Trabajo práctico integrador: Capos de la lucha y hechicería.
Se trata de un videojuego de estrategia medieval similar a "Heroes of might and magic" pero
con reglas simplificadas. Es un juego en el cual aparecen varios personajes, cada uno de ellos,
denominados Capos, es líder de un escuadrón de batalla.
Entrega 1:
La entrega incluye tanto el código fuente de los objetos (*.wlk) como los tests. Los ejemplos
que se mencionan, además de ayudar a entender el problema, son buenos escenarios para
testear. Por supuesto, se pueden agregar más casos, o, si no hay ejemplo provisto en el
enunciado, se debe diseñar el/los escenario/s de prueba.
TIP: El punto 1 debería ser resuelto antes que los demás. Los puntos 2.1, 2.2 y 3 podrían ser
resueltos en paralelo.
Punto 1: Un capo y sus habilidades de lucha y hechicería
El capo Rolando posee dos habilidades: lucha y hechicería. Cada una de estas habilidades es
un número que se debe calcular a partir de la suma de dos cosas: un valor base que le
corresponde al capo y un valor extra que lo aportan los distintos artefactos que posee. Los
valores base para Rolando comienzan en 3 para lucha y 1 para hechicería, pero pueden ir
cambiando a medida que transcurre el juego. Un capo puede tener muchos artefactos.
Si bien por el momento solamente vamos a programar a Rolando, hay pensar que los
artefactos podrían ser utilizados por otros Capos que van a ser requeridos en entregas
posteriores
Artefactos:
●
Espada del destino
​
: Otorga 3 puntos de lucha.
●
Libro de hechizos
​
: Otorga los mismo puntos de hechicería que su hechicería base.
●
Collar divino
​
: Suma 1 punto de lucha y 1 de hechicería.
Requerimientos:
●
Incrementar el valor base de lucha de Rolando (se le suma 1)
●
Incrementar el valor base de hechicería  de Rolando (se le suma 1)
●
Que Rolando obtenga un artefacto
●
Saber el valor de hechicería de Rolando
●
Saber el valor de lucha de Rolando.
Ejemplo:
Rolando comienza con 3 puntos básicos de lucha y 1 de hechicería:
Puntos de lucha: 3 + 0 = 3
Puntos de hechicería: 1 + 0 = 1
Rolando incrementa los puntos básicos de hechicería
Puntos de lucha: 3 + 0 = 3
Puntos de hechicería: 2 + 0 = 2
Rolando obtiene el collar divino
Puntos de lucha: 3 + 1 = 4
Puntos de hechicería: 2 + 1 = 3
Rolando obtiene el libro de hechizos:
Puntos de lucha: 3 + 1 = 4
Puntos de hechicería: 2 + (1 + 2) = 5
Rolando obtiene la espada del destino:
Puntos de lucha: 3 + (1 + 3) = 7
Puntos de hechicería: 2 + (1 + 2) = 5
Punto 2: Artefactos avanzados
2.1 Armadura:
​
 El artefacto armadura otorga 2 puntos de lucha siempre, pero además puede
sumar más puntos (de lucha y/o hechicería) según el refuerzo que tenga. Solo puede tener un
refuerzo a la vez. Estos son los refuerzos posibles.:
●
Cota de malla: suma 1 punto más al de lucha (total 3 de lucha)
●
Bendición: Suma 1 punto de hechicería (total, 2 de lucha y uno de hechicería)
●
Hechizo: Si los puntos de hechicería base del capo que lo usa (en este caso solo
tenemos a Rolando) supera 3, entonces suma 2 de hechicería.
●
Ninguna: También puede estar no reforzada (total 2 de lucha)
2.2 Espejo fantástico
​
: El espejo fantástico se comporta de la misma manera que el mejor
artefacto del héroe. Se considera el mejor artefacto el que más puntos aporta tanto de lucha
como de hechicería (Se suman). En el ejemplo usado en el punto 1, el mejor artefacto de
Rolando es la espada del destino, porque suma en total 3, mientras que los otros dos artefactos
suman 2 cada uno. Para implementar este punto es importante tener en cuenta que:
●
Cuando se evalúen todos los artefactos del Capo, el espejo fantástico no debe
ser tenido en cuenta, porque entraría en un loop infinito.
●
Si Rolando no tiene ningún artefacto además del espejo fantástico, entonces el
aporte que realiza este artefacto tanto para lucha como hechicería es cero.
●
Recordar que no existe "el mejor artefacto" como algo absoluto: El mejor
artefacto para Rolando podría no serlo para otro Capo, porque los valores que
otorgan algunos artefactos varían según el Capo del que se trate.
●
Pensar bien cómo comunicar todos los objetos intervinientes distribuyendo
prolijamente las responsabilidades.
Requerimientos:
Modelar el artefacto 
​
armadura
​
 para que pueda ser utilizado por Rolando.
Modelar el artefacto 
​
espejo fantástico 
​
para que pueda ser utilizado por Rolando.
Punto 3: Elementos
Rolando pertenece al bando del Sur, el cual posee un tesoro medido en unidades de
oro y una reserva de materiales medido en unidades de recursos.
Cuando Rolando se encuentra en su recorrido con un elemento puede pasar una de
estas cosas:
1)
Si es un cofrecito de oro, suma 100 al tesoro del Sur
2)
Si es un cúmulo de carbón, suma 50 a la reserva de materiales del Sur.
3)
Si es el viejo sabio suma 1 punto a sus habilidades básicas de lucha y hechicería
Nota: el elemento solo es usado en el momento de ser encontrado, por lo tanto Rolando no
necesita recordarlo, simplemente se descarta.
Requerimientos:
●
Hacer que Rolando se pueda encontrar un elemento y se produzca el efecto deseado.
●
Saber cual es el valor del tesoro del bando del Sur
●
Saber cual es la reserva de materiales del bando del sur