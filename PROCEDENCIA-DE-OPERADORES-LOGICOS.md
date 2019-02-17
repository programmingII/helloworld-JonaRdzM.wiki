> **PROCEDENCIA DE OPERADORES**

**1. Agrupamientos y accesos(de izquierda a derecha)**

(<_expression_>)   expresiones

(<_list_>)         argumentos o parámetros

[<_expression_>]   indices

<_type-or-member_>.<_type-or-member_> Acceso a miembros

**2. Operaciones unarias(de derecha a izquierda):**

x++    post incremento

x--    post decremento

++x    preincremento

--x    predecremento

+x     mas

-x     menos

!x     inversión lógica

~      inversion de bit

new <_classname_>   instanciacion de un objeto

(<_type_>) x   tipo cast

**3. Multiplicacion y division (de izquierda a derecha) : **

x * y   multiplicacion

x / y   division

x % y   residuo(mod)

**4.suma y resta; concatenacion (de izquierda a derecha):**

x + y   suma

x - y   resta

s1 + s2  concatenacion de cadenas

**5. Operaciones de desplazamiento de bits (de izquierda a derecha):**

x << n   desplazamiento aritmetico a la izquierda

x >> n   desplazamiento aritmetico a la derecha

x >>> n  desplazamiento logico a la derecha

**6. Comparación de intervalos (de izquierda a derecha):**

x < y   menor que

x <= y  menor o igual a

x >= y  mayor o igual a

x > y   mayor que

<_object_> instanceof <_class_>   se ajusta a 

**7. Comparación de igualdad (de izquierda a derecha):**

x == y  igual

x != y  no es igual

**8. boolean incondicional o bit AND**

x & y   ambos

**9. boolean incondicional o bit EXCLUSIVE OR**

x ^ y    uno de los dos pero no ambos

**10.boolean condicional AND**

x && y  ambos(en caso que no este resuelto)

**11.boolean condicional OR**

x || y  uno de los dos o ambos(en caso de que no este resuelto)

**12. evaluación condicional ternaria**

x ? y : z   si x es true,y,o bien z