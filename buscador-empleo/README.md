# buscador-empleo

Skill para Claude Code que busca ofertas de empleo, las compara con tu CV y lleva la cuenta de las que ya has visto y a cuáles has aplicado.

## Qué hace

- La primera vez lee tu CV y te pregunta tus preferencias con botones.
- Separa las ofertas en "Encajan", "Podría interesarte" y "Ya te las enseñé".
- No envía candidaturas: aplicas tú y se lo dices.
- Deja de mostrar las ofertas descartadas: las que te rechazan o no quieres volver a ver.
- Opcional: búsqueda diaria, revisión de Gmail para detectar solicitudes y rechazos, e informe en tu correo.

## Requisitos

- Claude Code con acceso a búsqueda web.
- Para la tarea diaria, la app de escritorio de Claude, abierta y con el ordenador encendido.
- Para las funciones de correo, el conector de Gmail.

## Instalación

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/spinning-tree/claude-skills.git
cd claude-skills
git sparse-checkout set buscador-empleo
mkdir -p ~/.claude/skills && cp -R buscador-empleo ~/.claude/skills/
```

> Abre una sesión nueva de Claude Code y escribe `/buscador-empleo`.

## Tus datos

Tu CV, tus preferencias y el registro se guardan en `~/.claude/skills/buscador-empleo/data/`, que se crea en tu equipo y está excluida del repositorio. Si borras la carpeta de la skill, los pierdes.

## Límites

La revisión del correo solo detecta las solicitudes que generan un correo de confirmación. El resto tienes que contárselas.
