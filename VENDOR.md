# VENDOR — copia fijada de artex-arsenal-kit

Este repositorio es una **copia fijada (vendored)** de un proyecto de terceros.
No se actualiza automáticamente y **no debe consumirse el repo original**.

## Procedencia

| Campo | Valor |
|---|---|
| Upstream | https://github.com/JoasASantos/artex-arsenal-kit |
| Commit fijado | `4830223e44bff7b8691e43bf1e26d5065bcda917` |
| Fecha del commit upstream | 2026-12-17 22:07:44 -0300 |
| Fecha de revisión | 2026-12-18 |
| Autor original | JoasASantos |
| Licencia | MIT (ver `LICENSE`) |
| Versión declarada | 1.2.0 (`manifest.json`) |

## Alcance de la revisión

Revisión estática del árbol en el commit indicado. Sin ejecución de código del kit.

- `install.sh` / `install.ps1`: solo invocan `scripts/artex_kit.py` local. Sin descargas remotas.
- Dependencias: Python stdlib únicamente.
- Sin telemetría; fuerza `ARTEX_UPDATE_CHECK=0`.
- `custom-tools/*.json`: acceso a `os.environ` limitado a prefijo `TOOL_`; red solo al target.
- `presets/env/*.env`: mantienen `ARTEX_SANDBOX=required`, `ARTEX_LANDLOCK=enforce`,
  `ARTEX_UNTRUSTED_BOUNDARY=1`.
- `rules/arsenal-intercept-rules.json`: reglas defensivas (`deny` a claves/DSN, `ask` a
  `curl|sh`, `git clone`, instalación de paquetes).
- `redirector/` y `c2/`: componentes tipo C2 (exec remoto, adaptadores Sliver/Adaptix/CS).
  Desactivados por defecto; usar solo en red de lab aislada.

## Política de uso

1. Instalar **solo desde este mirror**, fijando el commit o el tag `pinned-2026-12-18`.
2. Actualizar solo de forma manual y revisada:

   ```bash
   git fetch upstream
   git diff <commit_actual> upstream/main --stat
   git diff <commit_actual> upstream/main
   # revisar, luego:
   git merge --no-ff upstream/main   # o cherry-pick del commit concreto
   ```

3. Cualquier cambio en `skills/`, `custom-tools/`, `rules/` o `redirector/` requiere
   revisión antes de desplegar: el contenido de `skills/` son instrucciones que ejecutan
   agentes LLM.
4. No habilitar `redirector/` ni `c2/` fuera de un entorno de laboratorio aislado.

## Instalación

```bash
git clone https://github.com/ropsxninja/artex-arsenal-kit.git
cd artex-arsenal-kit
git checkout pinned-2026-12-18
python3 scripts/artex_kit.py validate
./install.sh --artex-dir /ruta/a/ARTEX --profile lab
```
