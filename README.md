# DirectorioTelefonico
Primer repositorio para DirectorioTelefonico

Para corregir los errores tuve que consultar con la IA para resolver los indices -1 de los meses que el usuario ingresa por consola, dado que en el código habían quedado repetidos, entonces la selección no era correcta.

Pongo un ejemplo de las correcciones:
El cuarto requerimiento (determinar el cliente con mayor y menor consumo en un mes definido) también tenía el mismo error de doble resta en el índice: mes = sc.nextInt()-1 hace que sea 0-based, pero luego arr[mes-1] resta otro 1, causando índices incorrectos.

Cambios realizados:

En el cuarto req.: Cambié arr[mes-1] a arr[mes] en ambas condiciones (menor y mayor consumo).
Los cambios previos en quinto y séptimo req. se mantienen.
