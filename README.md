# airflow-ui

Copia **modificada** de la librería de interfaz para Roblox "Airflow", para cargarla desde un commit fijo.

## De dónde salió

- Original: <https://github.com/Zemon101/UI-Library>, archivo `Libraries/Airflow UI - Clone/Source.luau`
  (ese repositorio lo presenta como un clon; su README enlaza a `joustingmatch/-3`, que ya no existe).
- Versión usada: commit `cb4913c84fd5d145e32d11251df58d96d727165d` (2026-11-29).
- sha256 del original: `f68192b212c29a27105a7debc0df72329d85a7cf278f13de1c1293958e8145d8`
- **El original no declara licencia.** Todo el mérito es de sus autores. Si el autor pide que se retire
  esta copia, se retira.
- Los iconos son de <https://github.com/Footagesus/Icons> (MIT), solo los que se usan, incrustados.

## Qué se cambió (y por qué)

| Parche | Cambio |
|---|---|
| P1 | Los iconos van incrustados: ya no descarga ni ejecuta código de otro repositorio |
| P2 | No consulta `ipinfo.io` (enviaba tu IP a un tercero) |
| P3 | No pide la lista de servidores |
| P4 | No escribe un PNG en la carpeta de tu executor |
| P5 | No descarga fondos desde una URL |
| P6 | No descarga fuentes |
| P7 | Marca `Library.Daytona = "af-1"` para reconocer esta copia |

No hace ninguna petición de red.

## Uso

Cárgala **fijada a un commit**, no a la rama, para que no cambie sola:

```lua
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/wasureto/airflow-ui/<SHA>/Airflow.luau"))()
```
