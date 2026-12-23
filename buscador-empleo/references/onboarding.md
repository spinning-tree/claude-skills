# Onboarding

Sigue los pasos en orden.

## 1. CV

Pide al usuario la ruta de su CV, o que lo adjunte. Crea `data/` si no existe, lee el CV y guárdalo como `data/cv.md`. Un PDF se lee directamente. Para un `.docx` en macOS, conviértelo antes con `textutil -convert txt -output <carpeta-data-de-la-skill>/cv.txt <ruta>`. Si no puedes convertirlo, pide al usuario que lo exporte a PDF.

## 2. Resumen

Resume en tres o cuatro líneas quién es: formación, experiencia y puesto actual o último. Pregunta si es correcto y corrige antes de seguir, porque un CV mal leído estropea todo lo demás.

## 3. Preferencias

Usa la herramienta `AskUserQuestion` para que el usuario responda con botones. Admite hasta 4 preguntas por llamada y de 2 a 4 opciones por pregunta, y añade sola la opción de escribir otra respuesta. Si no está disponible, pregunta en el chat.

Primera tanda:

| header | Pregunta | Opciones | multiSelect |
|---|---|---|---|
| Modalidad | ¿Qué modalidad aceptas? | Remoto, Híbrido, Presencial | sí |
| Salario | ¿Salario bruto anual mínimo? | 3 tramos realistas según su CV, y "Sin mínimo" | no |
| Contrato | ¿Qué contrato quieres? | Indefinido, Temporal, Freelance, Prácticas | sí |
| Horario | ¿Qué horarios aceptas además de la jornada diurna de lunes a viernes? | Fines de semana, Turnos o noches, Ninguno más | sí |

Segunda tanda:

| header | Pregunta | Opciones | multiSelect |
|---|---|---|---|
| Puesto | ¿Qué puestos buscas? | de 2 a 4 deducidos del CV | sí |
| Ubicación | ¿Dónde vives? | la ciudad del CV y "Otra ciudad" (si el CV no la trae, pregúntala en el chat) | no |
| Trayecto | ¿Cuánto trayecto máximo aceptas? (solo si marcó híbrido o presencial) | 20 min, 40 min, 60 min | no |
| Descartes | ¿Qué es imprescindible? Lo que no lo cumpla se descarta | Modalidad, Contrato, Horario, Ninguno | sí |

El trayecto también puede darse en kilómetros. Si solo quiere remoto, pregunta desde qué país.

Última pregunta, en una llamada aparte:

| header | Pregunta | Opciones | multiSelect |
|---|---|---|---|
| Criterios | ¿Aplico tus límites de salario y trayecto al pie de la letra? | "Estrictos" (lo que no cumpla se descarta), "Flexibles" (muéstrame también lo que se quede cerca) | no |

## 4. Confirmación

Muestra en el chat un resumen de todo lo definido y pregunta si procede. Si hay algo mal, repite solo esa pregunta.

## 5. Guardar

Con el visto bueno:

1. Guarda en `data/perfil.md` las respuestas, separando lo imprescindible de lo deseable, y los parámetros de búsqueda que salgan de ellas.
2. Crea `data/registro.csv` con la cabecera que indica `SKILL.md` y ninguna fila.
3. Avisa al usuario de que has creado el registro de ofertas, y de que sus datos están en `data/` (que la copie antes de actualizar la skill).

## 6. Tarea diaria

Una vez guardado todo, sigue `references/tarea-diaria.md`.
