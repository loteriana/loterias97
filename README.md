# feriados-loteria-nacional.json — Días sin sorteo de la Lotería Nacional en JS ON
Si administras una página de resultados, un feriado puede dejarte con una duda sencilla: ¿todavía falta publicar el resultado o cambió el programa del sorteo? Este archivo reúne fechas que conviene revisar antes de mostrar un sorteo como pendiente.
## Qué encontrarás en el archivo
Campo	Qué contiene	Cómo usarlo
fechas_fijas	Ocho fechas del borrador en formato MM-DD, con mes y día por separado.	Identifica fechas recurrentes que conviene comprobar en el programa oficial.
fechas_moviles	Jueves Santo, Viernes Santo y Sábado Santo, con ejemplos de 2026 y 2027.	Usa las fechas del año que vas a mostrar.
zona_horaria	America/Santo_Domingo	Compara las fechas con el calendario dominicano.
aviso	Una nota sobre el alcance informativo del archivo.	Consulta el aviso del operador si hay cambios.
## Por qué Semana Santa va aparte
El 25 de diciembre siempre cae el mismo día del calendario, así que se puede guardar como 12-25. El Viernes Santo cambia de fecha cada año. Por eso el JSON separa las fechas fijas de las móviles y da ejemplos para años concretos.
## Cómo comprobar el archivo JSON
1. Guarda el archivo con el nombre feriados-loteria-nacional.json.
2. Abre la terminal en esa carpeta y ejecuta el comando de abajo.
3. Si Python imprime el archivo con sangría, la sintaxis es válida. Para comprobar si una fecha afecta un sorteo, revisa el aviso del operador.
## Qué fecha debe usar tu página de resultados
Usa la fecha de Santo Domingo al comparar el calendario. Si el servidor trabaja en UTC, a las 02:00 UTC ya empezó un nuevo día para el servidor, pero en Santo Domingo todavía son las 10:00 p. m. del día anterior. Elegir la fecha local evita que el aviso aparezca antes de tiempo.
## Dónde confirmar los cambios por feriado
Antes de publicar un aviso de suspensión, busca el comunicado de la Lotería Nacional para el sorteo y la fecha exactos. Si tu página también muestra resultados de otras bancas, puedes consultar los horarios festivos como referencia y confirmar cada horario con su operador.
