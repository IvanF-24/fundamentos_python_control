# Fundamentos de Python: Control y Funciones

Documentación completa de ejercicios fundamentales en Python organizados por categoría.

## Condicionales

### acceso_admin.py
Valida el acceso de un usuario verificando el nombre de usuario y contraseña usando el operador lógico `and`. Solo concede acceso si ambas credenciales son correctas.

![acceso_admin](images/acceso_admin.png)

### condicional_anidado_estado_civil.py
Clasifica a una persona verificando primero si es mayor de edad y luego su estado civil. Usa condicionales anidados para evaluar dos condiciones dependientes entre sí.

![estado_civil](images/estado_civil.png)

### condicional_anidado_licencia.py
Determina si una persona puede obtener una licencia de conducir aplicando reglas anidadas: si tiene 18 años puede obtenerla directamente, si tiene 16 años necesita permiso de padres, y si es menor no puede obtenerla.

![licencia](images/licencia.png)

### condicional_anidado_usuario.py
Valida un usuario y contraseña usando condicionales anidados. Primero verifica si el usuario es válido; si lo es, procede a verificar la contraseña.

![licencia](images/usuario.png)

### cortocircuito_all.py
Utiliza la función `all()` para verificar si todas las condiciones en una lista son verdaderas. Si alguna es falsa, retorna `False` sin evaluar las demás.

![cortocircuito_all](images/cortocircuito_all.png)

### cortocircuito_any.py
Utiliza la función `any()` para verificar si al menos una condición en una lista es verdadera. Detiene la evaluación cuando encuentra el primer valor verdadero.

![cortocircuito_any](images/cortocircuito_any.png)

### cortocircuito_division.py
Evita una división por cero usando cortocircuito con el operador `and`. Verifica que el divisor no sea cero antes de intentar la división.

![cortocircuito_division](images/cortocircuito_division.png)

### cortocircuito_lista.py
Evita errores de indexación usando cortocircuito. Verifica primero que la lista no esté vacía antes de acceder a su primer elemento.

![cortocircuito_lista](images/cortocircuito_lista.png)

### cortocircuito_operacion.py
Optimiza una operación lógica con cortocircuito. Si la primera condición es falsa, la segunda no se evalúa.

![cortocircuito_operacion](images/cortocircuito_operacion.png)

### if_edad.py
Determina si una persona es mayor de edad comparando su edad con el valor 18 usando una condición simple.

![if_edad](images/if_edad.png)

### if_elif_color.py
Identifica un color específico usando múltiples ramas con `if-elif`. Compara el valor de entrada con varios colores posibles.

![elif_color](images/elif_color.png)

### if_elif_edad.py
Clasifica personas por rango de edad usando `if-elif-else`. Divide las edades en tres categorías: menor de edad, adulto y mayor de 65 años.

![elif_edad](images/elif_edad.png)

### if_elif_nota.py
Clasifica notas académicas en calificaciones (Sobresaliente, Notable, Aprobado, Suspenso) usando múltiples ramas condicionales basadas en rangos.

![elif_nota](images/elif_nota.png)

### if_elif_numero.py
Clasifica un número como positivo, negativo o cero usando una estructura `if-elif-else`.

![elif_nota](images/elif_numero.png)

### if_else_contrasena.py
Valida una contraseña solicitada por entrada del usuario. Compara la entrada con el valor esperado y muestra si el acceso es concedido o denegado.

![else_contrasena](images/else_contrasena.png)

### if_else_par_impar.py
Determina si un número es par o impar usando el operador módulo (%) dentro de una condicional `if-else`.

![else_par_impar](images/else_par_impar.png)

### if_else_saldo.py
Simula un retiro bancario verificando si el saldo es suficiente. Deduce el monto solo si hay fondos disponibles.

![else_saldo](images/else_saldo.png)

### if_else_votacion.py
Verifica si una persona puede votar comprobando si es mayor de edad usando una condición simple con `if-else`.

![else_votacion](images/else_votacion.png)

### if_hora.py
Saluda según la hora del día verificando si la hora está dentro del rango de la mañana (6-12) usando el operador `and`.

![if_hora](images/if_hora.png)

### if_temperatura.py
Determina si hace calor verificando si la temperatura es mayor a 25 grados usando una condición simple.

![if_temperatura](images/if_temperatura.png)

### match_edad.py
Clasifica personas por edad usando la sentencia `match-case` con guardas. Permite patrones complejos con condiciones adicionales.

![match_edad](images/match_edad.png)

### match_frutas.py
Identifica una fruta ingresada por el usuario usando `match-case`. Incluye un patrón de comodín para manejar casos desconocidos.

![match_frutas](images/match_frutas.png)

### match_listas.py
Analiza listas de diferentes estructuras usando `match-case`. Maneja listas vacías, con uno, dos o más elementos de formas diferentes.

![match_listas](images/match_listas.png)

### match_puntos.py
Identifica la posición de un punto en el plano cartesiano (origen, eje X, eje Y, o punto general) usando pattern matching con tuplas.

![match_listas](images/match_puntos.png)

### match_roles.py
Clasifica usuarios según su rol (admin, moderador, usuario) usando `match-case` dentro de un bucle for. Demuestra pattern matching sobre diccionarios.

![match_roles](images/match_roles.png)

### numero_mayor.py
Encuentra el número mayor entre tres valores asignando un valor inicial y actualizándolo con comparaciones sucesivas.

![numero_mayor](images/numero_mayor.png)

### operadores_and.py
Verifica múltiples condiciones usando el operador `and`. Solo concede acceso si ambas condiciones se cumplen (edad mayor a 18 E ingresos mayores a 20000).

![operadores_and](images/operadores_and.png)

### operadores_combinados.py
Combina operadores `and` y `or` para validar la elegibilidad para una licencia de conducir con reglas complejas.

![operadores_combinados](images/operadores_combinados.png)

### operadores_not.py
Verifica el opuesto de una condición usando el operador `not`. Si no llueve, se puede salir al parque.

![operadores_not](images/operadores_not.png)

### operadores_or.py
Verifica si se cumple al menos una de dos condiciones usando el operador `or`. Determina si es fin de semana.

![operadores_or](images/operadores_or.png)

### precedencia_logica.py
Demuestra el orden de precedencia de los operadores lógicos (`not`, `and`, `or`). Muestra cómo Python evalúa expresiones combinadas.

![precedencia_logica](images/precedencia_logica.png)

### ternario_categoria.py
Clasifica edades usando operadores ternarios anidados. Asigna categorías (Menor, Joven Adulto, Adulto) en una sola línea.

![ternario_categoria](images/ternario_categoria.png)

### ternario_division.py
Evita división por cero usando el operador ternario. Retorna un mensaje de error en lugar de causar una excepción.

![ternario_division](images/ternario_division.png)

### ternario_maximo.py
Encuentra el número máximo entre dos valores usando el operador ternario de forma compacta.

![ternario_maximo](images/ternario_maximo.png)

### ternario_mayor_edad.py
Determina si alguien es mayor de edad usando una expresión ternaria. Asigna un mensaje diferente según el resultado.

![ternario_mayor_edad](images/ternario_mayor_edad.png)

### ternario_paridad.py
Clasifica números como pares o impares usando el operador ternario dentro de una comprensión de lista.

![ternario_paridad](images/ternario_paridad.png)

## Funciones

### args_variables.py
Demuestra el uso de `*args` para aceptar un número variable de argumentos posicionales. La función `sumar()` acepta cualquier cantidad de números y los suma.

### argumentos_nombre.py
Muestra la diferencia entre argumentos posicionales y argumentos nombrados (keyword arguments). Ambos formas producen el mismo resultado pero el orden es diferente.

### calcular_area.py
Función que recibe dos parámetros (base y altura), calcula el área de un rectángulo y retorna el resultado.

### combinando_parametros.py
Demuestra cómo combinar parámetros posicionales, con valores por defecto y argumentos nombrados en una misma función.

### convertir_temperatura.py
Convierte temperaturas entre Celsius, Fahrenheit y Kelvin. Incluye validación de parámetros y retorno anticipado cuando son inválidos.

### crear_usuario.py
Crea un diccionario de usuario usando argumentos nombrados para mejorar la legibilidad. Muestra cómo los argumentos nombrados hacen el código más claro.

### docstring_acceso.py
Demuestra cómo acceder al docstring de una función en tiempo de ejecución usando el atributo `__doc__` y la función `help()`.

### docstring_basico.py
Ejemplo de un docstring de una sola línea para funciones simples. Va entre triples comillas justo después de la definición de la función.

### docstring_buenas_practicas.py
Muestra cuatro buenas prácticas al escribir docstrings: usar verbos en presente, especificar tipos de datos, incluir ejemplos prácticos y documentar excepciones.

### docstring_completo.py
Ejemplo de un docstring completo con descripción, argumentos, retorno y ejemplo de uso.

### docstring_doctest.py
Demuestra cómo escribir ejemplos ejecutables en docstrings usando el formato doctest. Pueden validarse automáticamente con el módulo `doctest`.

### docstring_especial.py
Documenta comportamientos especiales y casos límite en el docstring, como valores de retorno especiales (None).

### docstring_google.py
Muestra el estilo de docstring Google, el más común en proyectos modernos. Incluye secciones claras para Args, Returns y Raises.

### docstring_numpy.py
Ejemplo del estilo NumPy/SciPy para docstrings, usado en proyectos científicos. Utiliza secciones separadas por líneas de guiones.

### docstring_precio_final.py
Ejemplo práctico completo que sigue todas las buenas prácticas: tipos explícitos, documentación de excepciones y ejemplos de uso.

### docstring_rest.py
Muestra el estilo reStructuredText (reST) para docstrings, usado por herramientas como Sphinx. Utiliza etiquetas `:param:` y `:return:`.

### docstring_simple.py
Compara un docstring mínimo versus uno completo para la misma función, mostrando cuándo es apropiado cada uno.

### formatear_texto.py
Función que combina todos los tipos de parámetros (posicionales, con default, nombrados) para formatear texto con opciones múltiples.

### funcion_basica.py
Definición y llamada de una función básica. Muestra la sintaxis fundamental con `def`, indentación y cómo ejecutar la función.

### funcion_como_variable.py
Demuestra que las funciones en Python son "ciudadanos de primera clase". Pueden asignarse a variables y llamarse a través de esas variables.

### funciones_simples.py
Muestra funciones que realizan una única tarea específica (buena práctica). Cada función tiene un propósito claro.

### kwargs_variables.py
Demuestra el uso de `**kwargs` para aceptar un número variable de argumentos nombrados como un diccionario.

### parametros_default.py
Muestra parámetros con valores predeterminados. Si no se proporciona un argumento, se usa el valor por defecto.

### parametros_orden.py
Explica que los parámetros sin valores por defecto deben ir antes de los que tienen valores por defecto en la definición de la función.

### parametros_posicionales.py
Demuestra parámetros posicionales donde el orden de los argumentos importa. Se asignan según su posición.

### return_anticipado.py
Muestra cómo usar `return` de forma temprana para manejar casos especiales sin anidar múltiples `if/else`.

### return_basico.py
Ejemplo básico de `return`: la función devuelve un valor que puede asignarse a una variable para usarlo después.

### return_booleano.py
Funciones predicado que retornan `True` o `False`. Útiles para expresar condiciones de forma natural en condicionales.

### return_calculo.py
Función que calcula el precio con IVA y retorna el resultado. Demuestra cómo un `return` con parámetro por defecto facilita la reutilización.

### return_calificacion.py
Usa múltiples `return` tempranos para asignar calificaciones según puntuaciones. Evita `if/elif/else` anidados.

### return_coherencia.py
Buena práctica: una función siempre debe devolver el mismo tipo de dato para evitar confusiones en el código que la llama.

### return_como_tupla.py
Retorna múltiples valores como una tupla que puede capturarse en una sola variable o desempaquetarse en variables individuales.

### return_estructuras.py
Funciones que retornan estructuras de datos complejas como listas y diccionarios usando comprensiones.

### return_multiples.py
Demuestra retornar múltiples valores desde una función desempaquetándolos en variables individuales.

### return_none.py
Funciones sin `return` explícito devuelven `None` automáticamente. Apropiado para funciones que realizan acciones sin producir resultados.

### return_transformacion.py
Función que transforma datos de un formato a otro (por ejemplo, formatea nombres).

### scope_variables.py
Explica el ámbito de las variables dentro de funciones. Las variables locales solo existen dentro de la función y deben retornarse para usarlas fuera.

### validacion_argumentos.py
Valida los argumentos recibidos por una función y lanza excepciones descriptivas si los valores son inválidos.

## Iterativas

### break_continue_combinado.py
Usa `break` y `continue` en el mismo bucle. `continue` salta iteraciones específicas y `break` termina el bucle.

### break_ejemplo.py
Demuestra la sentencia `break` que detiene el bucle de inmediato cuando se cumple una condición.

### bucles_anidados_break.py
Muestra cómo `break` solo afecta al bucle más interno. Para salir de múltiples bucles se usa una variable bandera.

### buscar_elemento.py
Función de búsqueda eficiente que retorna la posición del elemento o -1 si no existe. Detiene la búsqueda al encontrarlo.

### buscar_usuario.py
Demuestra `for/else`: el `else` se ejecuta si el bucle termina sin `break`. Útil para crear usuarios si no existen.

### comprension_listas.py
Crea listas de forma compacta usando comprensiones. Puede incluir condiciones para filtrar elementos.

### continue_ejemplo.py
Demuestra la sentencia `continue` que salta la iteración actual sin ejecutar el resto del código del bucle.

### control_saldo.py
Simula un sistema de retiros bancarios con `while`, `break` y `continue` para controlar el flujo del programa.

### diccionarios_for.py
Muestra diferentes formas de iterar sobre diccionarios: por claves, pares clave-valor con `items()`, y solo valores con `values()`.

### division_segura.py
Usa `continue` para saltarse divisiones por cero sin interrumpir el bucle.

### else_en_bucles.py
La cláusula `else` en bucles se ejecuta solo si el bucle termina naturalmente sin `break`.

### enumerate_ejemplo.py
Demuestra `enumerate()` como alternativa elegante a `range(len())` para obtener índice y valor simultáneamente.

### factorial_while.py
Calcula el factorial de un número multiplicando progresivamente mientras se decrementa el contador.

### for_anidados.py
Bucles anidados para generar una tabla de multiplicación 3x3. El bucle externo controla filas y el interno columnas.

### for_basico.py
Ejemplo básico de `for` recorriendo cada elemento de una lista sin necesidad de índices.

### iterando_cadenas.py
Demuestra que `for` puede iterar carácter por carácter sobre strings.

### iterando_indices.py
Usa `range(len())` para obtener índices y acceder a elementos por posición.

### juego_adivinanza.py
Implementa un juego de adivinanza con `while` controlado por eventos (intentos y condición de acierto).

### numeros_primos.py
Encuentra números primos en un rango usando una función que verifica divisibilidad y retorna anticipadamente con `break`.

### pass_ejemplo.py
Demuestra la sentencia `pass` como marcador de "no hacer nada". Útil para funciones aún no implementadas.

### procesamiento_temperaturas.py
Procesa una lista de temperaturas para encontrar la más calurosa, calcular el promedio y filtrar por condiciones.

### procesamiento_transacciones.py
Procesa transacciones filtrando con `continue` y acumulando valores válidos.

### raiz_cuadrada.py
Aproxima la raíz cuadrada usando el método de Newton con un bucle `while` controlado por precisión.

### range_basico.py
Demuestra `range()` básico que genera números desde 0 hasta stop-1.

### range_variaciones.py
Muestra variaciones de `range()`: con start y stop, con step, e incluso con step negativo para conteos regresivos.

### suma_datos_validos.py
Procesa una lista mixta saltando valores no numéricos con `continue` y acumulando solo los válidos.

### suma_numeros.py
Calcula la suma de los primeros n números acumulando cada valor en un bucle `for`.

### temperaturas_continue.py
Filtra temperaturas negativas usando `continue` para ignorarlas.

### triangulo_while.py
Genera un triángulo de asteriscos aumentando la cantidad de caracteres en cada fila con `while`.

### validar_contrasena.py
Valida contraseñas verificando longitud mínima, mayúsculas, minúsculas y dígitos usando un bucle `for` con `continue`.

### validar_edades.py
Valida una lista de edades usando `for/else` para ejecutar código solo si todas las edades son válidas.

### validar_formulario.py
Sistema de validación de formularios que integra `pass`, `else` en bucles y manejo de excepciones.

### validar_numero.py
Solicita entrada del usuario en un bucle `while` hasta que ingrese un número válido.

### validar_rango.py
Valida que la entrada del usuario esté dentro de un rango específico usando `while True` y `return` para salir.

### while_basico.py
Ejemplo básico de `while` con contador. Muestra la importancia de actualizar la variable de control.

### while_true.py
Demuestra `while True` para crear un bucle infinito controlado explícitamente con `break`.
