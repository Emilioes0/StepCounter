# Step Counter

App de Android en Kotlin que cuenta los pasos del día usando el sensor de pasos del celular (`TYPE_STEP_COUNTER`). Guarda el punto de partida de cada día, muestra los pasos en pantalla y permite reiniciar el conteo.

## Cómo ejecutarlo

1. Abre la carpeta del proyecto con Android Studio (File → Open) y espera a que Gradle sincronice.
2. Conecta un celular real con depuración USB activada. El emulador normalmente no trae sensor de pasos.
3. Presiona Run y acepta el permiso de actividad física.
4. Camina con el teléfono en la mano o en el bolsillo y observa cómo sube el contador.

Los primeros pasos pueden tardar unos segundos en aparecer, porque el sensor agrupa los eventos para ahorrar batería.

## Preguntas de reflexión

**1. Sensor dedicado vs. acelerómetro.**
`TYPE_STEP_COUNTER` cuenta los pasos en un chip de bajo consumo, así que funciona aunque la app esté cerrada o la pantalla apagada, gasta muy poca batería y ya viene calibrado por el fabricante para filtrar movimientos que no son pasos. Detectarlos uno mismo con el acelerómetro exige leer datos muy seguido (más batería), programar y ajustar un algoritmo de detección de picos y solo cuenta mientras la app está activa. Si el celular no tiene el sensor, la app muestra un mensaje claro y como alternativa usaría `TYPE_STEP_DETECTOR` o el acelerómetro con un algoritmo propio, o bien una API externa como Health Connect.

**2. Permiso en tiempo de ejecución.**
`ACTIVITY_RECOGNITION` es sensible porque revela hábitos y rutinas de la persona (cuándo camina, cuánto se mueve, patrones de salud). Diseñaría una pantalla previa que explique en una frase por qué se necesita ("para contar tus pasos del día"), que los datos se quedan en el teléfono, y un botón para continuar. Si lo rechaza, la app no se cierra: muestra "Se necesita el permiso de actividad física" con un botón para volver a pedirlo o abrir los ajustes.

**3. Un contador acumulado.**
`StepStore` guarda en `SharedPreferences` un *baseline* (el total del sensor al empezar el día) junto con la fecha; los pasos de hoy son `total actual − baseline`. Si cambia la fecha, toma un nuevo baseline, y si el total es menor que el baseline asume que el celular se reinició y lo pone en 0. No cubre bien: un reinicio a mitad del día pierde los pasos dados antes del reinicio; si la app estuvo cerrada desde ayer, el primer evento de hoy toma como baseline el total actual y los pasos dados antes de abrirla se pierden (o se mezclan con el día anterior); y el cambio de huso horario puede cambiar la fecha y reiniciar el día antes o después de tiempo. Para un historial confiable usaría una base de datos Room con un registro por día, guardando lecturas periódicas con WorkManager y al recibir `BOOT_COMPLETED`, o directamente Health Connect.

**4. Privacidad y batería.**
Guardarlos solo en el dispositivo evita fugas en servidores, no requiere cuentas ni internet, da control total a la persona y no gasta batería ni datos en enviarlos. Si quisiera sincronizarlos pediría consentimiento explícito, enviaría solo lo necesario (totales diarios, no datos crudos), usaría HTTPS y cifrado, permitiría borrar los datos y sincronizaría por lotes (por ejemplo, una vez al día con Wi-Fi y cargando) para ahorrar batería.

**5. Mejoras y a quién ayuda.**
Agregaría una meta diaria con barra de progreso y un historial semanal con gráfica. Ayudaría a personas mayores, a personas en rehabilitación o con indicación médica de caminar, y a quien quiere ser menos sedentario. Para personas mayores el diseño usaría números grandes, alto contraste, pocos botones y recordatorios suaves; para rehabilitación, metas ajustables y la opción de compartir el historial con su médico.
