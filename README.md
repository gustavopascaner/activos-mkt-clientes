# /activos

Skill de Claude Code que escribe el kit de comunicación de un profesional de la salud: propuesta de valor, 3 anuncios, 12 reels, 12 historias, guion de chat, bio de Instagram, landing y guion de llamada de venta.

## Instalación

Hace falta tener Claude Code y acceso a este repo, que es privado (aceptar la invitación de GitHub).

```bash
git clone https://github.com/gustavopascaner/activos-mkt-clientes.git ~/.claude/skills/activos
```

La carpeta de destino tiene que llamarse `activos`. Después, abrir una sesión nueva de Claude Code.

## Uso

- `/activos <cliente>`: los 8 activos.
- `/activos <cliente> anuncios bio`: solo esos.

También se puede pegar la propuesta de valor del cliente después de `/activos`. Si faltan datos, los pide en un solo mensaje.

## Actualizar

```bash
git -C ~/.claude/skills/activos pull
```
