# ControlVentas Printer Releases

Este repositorio contiene únicamente los **instaladores compilados** de los agentes de impresión de escritorio usados por [ControlVentas](https://www.controlventas.cl) POS. El código fuente de ambos proyectos es privado; este repo existe solo para distribuir binarios públicamente.

## Descargas

| Agente | Uso | Descarga |
|---|---|---|
| **Printer Agent** (nuevo, por polling) | Modo "nube" — sin depender de un puerto local, funciona detrás de Chrome/Edge sin configurar permisos de red privada. Recomendado para instalaciones nuevas. | Ver [Releases](../../releases), tag `agent-*` |
| **WV2 Printer** (anterior) | Modo "local" — servicio HTTP en `localhost` que Chrome/Edge requiere autorizar manualmente en algunos casos. | Ver [Releases](../../releases), tag `wv2-*` |

## Instalación

1. Descarga el `.exe` de la última versión correspondiente desde [Releases](../../releases).
2. Ejecuta el instalador (requiere el runtime de Microsoft WebView2, incluido en Edge y Windows 11).
3. Sigue las instrucciones en pantalla — se genera un acceso directo y opcionalmente se configura inicio automático con Windows.
4. Para el **Printer Agent**, vincula el equipo desde `/cajas` en tu panel de ControlVentas usando el código de 6 dígitos que se genera ahí.

## Soporte

Para dudas o problemas, contacta a Softlab S.p.A.
