# Tarea diaria

## Preguntas

Usa `AskUserQuestion`.

Primera llamada:

| header | Pregunta | Opciones |
|---|---|---|
| Tarea | ¿Quieres que busque ofertas todos los días? | Sí, No |

Si responde que no, termina aquí: no hagas las otras preguntas.

Segunda llamada:

| header | Pregunta | Opciones |
|---|---|---|
| Hora | ¿A qué hora? | 9:00, 13:00, 18:00 |
| Revisar | ¿Reviso tu Gmail para detectar solicitudes que no me hayas contado y rechazos? | Sí, No |
| Informe | ¿Quieres recibir además las ofertas del día por correo? | Sí, No |

## Si quiere usar el correo

Solo si respondió que sí a revisar o a recibir el informe.

1. Si quiere el informe, confirma a qué dirección enviarlo. Propón la del CV. Tiene que ser la del propio usuario.
2. Comprueba que tienes herramientas de Gmail.
3. Si no las tienes y dispones de `suggest_connectors`, busca el conector de Gmail con `search_mcp_registry` y muéstralo con `suggest_connectors`, para que el usuario lo conecte con un botón. Si no dispones de ella, dile que lo conecte en Settings > Connectors.
4. Espera a que confirme. Si no quiere conectarlo, sigue sin correo.

## Crear la tarea

Guarda en `data/perfil.md` la hora, si hay que revisar el correo, si quiere el informe y la dirección.

Crea una tarea programada diaria a la hora elegida, con la herramienta de tareas programadas. Si no la tienes, dile que esta función necesita la app de escritorio de Claude. Cada ejecución empieza sin memoria, así que el prompt debe bastarse solo:

> Usa la skill buscador-empleo para la búsqueda diaria. El usuario no está delante: no esperes respuestas ni marques ninguna oferta como aplicada. Si el perfil autoriza revisar el correo, sigue references/correo.md: enumera las solicitudes para confirmar y marca los rechazos claros como descartadas. Anota las nuevas como mostradas y deja las preguntas al final del informe.

Si quiere el informe por correo, añade al prompt:

> Envía el informe por Gmail solo a DIRECCIÓN, con el asunto "buscador-empleo: ofertas de hoy". Si no puedes enviarlo, déjalo como borrador y dilo.

Al terminar, avisa al usuario:

- La tarea corre con la app abierta y el ordenador encendido.
- Conviene lanzarla una vez a mano (Run now) y elegir "always allow" en los permisos que pida. Si una ejecución se queda esperando un permiso, no avanza hasta que lo conteste.
- Puede contestar a las preguntas del informe en la sesión de la tarea.

Para cambiar la hora o el correo, actualiza la tarea existente en lugar de crear otra.
