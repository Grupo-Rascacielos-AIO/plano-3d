# Plano 3D · skill para Claude

**Convierte el plano de una vivienda en una maqueta 3D que se gira y se amuebla con un toque.**
Le pasas a Claude la foto o la captura del plano y te devuelve un solo archivo HTML con la casa en 3D: paredes,
suelos, m² de cada estancia y botones para amueblarla en estilo nórdico o moderno. Se ve en el ordenador y en el
móvil, y la puedes enseñar al comprador o pegar en tu web.

| Le das esto… | …y te devuelve esto |
|---|---|
| ![Plano 2D de ejemplo](docs/plano.png) | ![Maqueta 3D amueblada](docs/maqueta.png) |

No hace falta saber programar ni instalar nada.

---

## Descárgala

**[⬇️ Descargar plano-3d.zip](https://github.com/Grupo-Rascacielos-AIO/plano-3d/releases/latest/download/plano-3d.zip)**

No lo descomprimas: el ZIP se sube tal cual.

## Instálala en la app de Claude (web, escritorio o móvil)

1. En **Ajustes → Capacidades**, activa **«Ejecución de código y creación de archivos»**.
2. En **Ajustes → Capacidades → Skills** (o **Personalizar → Skills**), pulsa **«+» → Subir una skill** y elige
   `plano-3d.zip`. Comprueba que queda activada.
3. Abre un chat nuevo, adjunta la foto del plano y escribe:
   > Pasa este plano a 3D. El salón mide 5,20 × 4,00 m.

   Con una medida de cualquier estancia basta. En unos minutos tendrás la maqueta girando en el chat y el
   archivo `maqueta.html` para descargar.

Los nombres de los menús pueden cambiar con las actualizaciones de Claude. Si no los ves, busca «Skills» o
«Capacidades» en los ajustes. Las skills están disponibles en los planes de pago de Claude.

## Instálala en Claude Code

```
/plugin marketplace add Grupo-Rascacielos-AIO/plano-3d
/plugin install plano-3d@plano-3d
```

O a mano: descarga el ZIP, descomprímelo y copia la carpeta `plano-3d` en `~/.claude/skills/`.

## Consejos para que salga bien

- **El plano, cuanto más nítido mejor.** Una captura del portal sirve; una foto torcida, peor.
- **Dale una medida real** (viene escrita en muchos planos). Si no hay ninguna, la superficie total del anuncio.
- **Revísala antes de enseñarla**: que los m² y los dormitorios cuadren con el anuncio.
- **¿Tu web tiene colores propios?** Díselo: «usa estos colores: #1f2a2e, #f4efe8 y #c8643b».
- **Para tener un enlace propio, gratis:** entra en [app.netlify.com/drop](https://app.netlify.com/drop) y arrastra
  una carpeta con el archivo renombrado a `index.html`.

La maqueta es orientativa: las medidas salen del plano y los muebles son de ejemplo.

---

## Qué hay dentro

- `plano-3d/SKILL.md`: las instrucciones que sigue Claude.
- `plano-3d/herramientas/`: monta la maqueta en un solo HTML y comprueba el trazado contra el plano (Python 3, sin
  instalar nada).
- `plano-3d/motor/`: el motor 3D, hecho con [three.js](https://threejs.org) r128.
- `plano-3d/ejemplo/`: un piso ficticio de 65 m² con su plano y su maqueta.

Licencia MIT. Puedes usarla, cambiarla y compartirla.
