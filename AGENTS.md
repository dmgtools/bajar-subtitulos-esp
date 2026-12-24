# bajar-subtitulos-esp: instrucciones para desarrollar la skill

Este archivo es solo para quien cambie el código de este repositorio. **Para usar la skill, sigue `SKILL.md`.**

## Pruebas

```bash
~/.subtitulos-esp/venv/bin/python -I -m unittest discover -s tests
```

`SKILL.md` explica cómo crear ese entorno.

## Reglas

- **El núcleo no se cambia aquí:** `subtitulos/`, `tests/esperado/`, `test_nucleo.py`, `test_seguridad.py` y
  `test_traducir.py` son una copia exacta de los de la app (`bajar-subtitulos-esp-app`). Se cambian allí y se copian tal
  cual. Lo propio de este repositorio es `bajar_subs.py`, `SKILL.md`, `README.md` y `tests/test_skill.py`.
- **`SKILL.md` describe cómo funciona el script ahora,** sin hablar de versiones anteriores.
- **La copia instalada** (`~/.agents/skills/bajar-subtitulos-esp`) no se edita: los cambios se perderían al actualizarla.
- **Repositorio público:** sin datos personales, rutas del equipo ni títulos de vídeos reales. `privado/` no se sube.
- **Commits y push,** solo si el usuario los pide.
