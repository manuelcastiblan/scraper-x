# scraper-x

Descarga publicaciones públicas de X (Twitter) para investigación, con Firefox y
Selenium, sin API de pago. Funciona en **macOS, Linux y Windows**.

Sirve para dos cosas:

- **Por cuentas**: la actividad de un grupo de personas durante años (una
  bancada, un gabinete, un conjunto de medios, los competidores de un sector).
- **Por términos**: todo lo que se publique con ciertas palabras o hashtags, en
  cualquier cuenta.

Está pensado para corpus largos, donde lo que importa es que el resultado sea
**auditable y reanudable** antes que rápido. Se usó para descargar 212.962
publicaciones de 54 congresistas durante cuatro años; ese censo viene como
ejemplo.

---

## 1. Qué hace y qué no

**Qué hace**

- Divide la descarga en **lotes** (por cuenta y trimestre, o por días) y deja una
  marca al terminar cada uno: se puede interrumpir y continuar sin repetir.
- Detecta cuando X **corta la paginación** antes de llegar al inicio del lote y
  vuelve a pedir sólo el tramo que falta.
- Expande las publicaciones largas ("Mostrar más") y el texto original cuando X
  muestra una traducción.
- Guarda favoritos como se ven (`2 mil`) y como número exacto (`2647`), que X
  deja en la etiqueta de accesibilidad del botón.
- Toma la fecha del **identificador** de la publicación, que lleva dentro el
  instante en que se creó: no depende de cómo X dibuje la fecha.
- Deduplica por identificador de publicación, no por texto ni por URL.
- En las búsquedas por términos, **verifica en local** que el texto contenga
  alguno de los términos: X devuelve publicaciones de contexto que no los
  mencionan.

**Qué NO hace**

- No guarda reposts sin comentario. Desde 2026 la búsqueda `from:` sí los
  muestra, pero su autor es otra cuenta y la descarga por cuentas se queda sólo
  con lo que escribió cada una.
- De una cita guarda el texto de quien cita, no el de la publicación citada: X
  la dibuja recortada, sin forma de abrirla y sin contadores.
- No guarda publicaciones sin texto (sólo imagen o vídeo).
- No descarga publicaciones borradas, de cuentas privadas o suspendidas.
- No usa la API de X. Depende de la interfaz web, que cambia sin avisar: en 2026
  X rehízo su HTML y quitó las marcas (`data-testid`, `<time>`) en que se apoyan
  casi todos los scrapers. Si una descarga con sesión activa empieza a dar cero
  en todo, lo primero que hay que revisar son los selectores al inicio de
  `scraper_x.py`.
- No paraleliza: una sola ventana de Firefox, porque X limita por sesión.

---

## 2. Instalación

Necesitas **Python 3.11 o superior** (probado en 3.14) y **Firefox**.

```bash
git clone https://github.com/manuelcastiblan/scraper-x.git
cd scraper-x
```

> **¿Nunca has instalado Python?** Hay dos guías aparte que empiezan de cero,
> con comprobaciones paso a paso y una tabla de errores frecuentes:
>
> | | Markdown | Word (para imprimir o repartir) |
> |---|---|---|
> | Windows | [INSTALACION_WINDOWS.md](INSTALACION_WINDOWS.md) | [INSTALACION_WINDOWS.docx](INSTALACION_WINDOWS.docx) |
> | macOS | [INSTALACION_MAC.md](INSTALACION_MAC.md) | [INSTALACION_MAC.docx](INSTALACION_MAC.docx) |
>
> Los `.docx` se generan desde el Markdown con `herramientas_md2docx.js`; si hay
> que corregir algo, se edita el `.md`.

**Enlaces de descarga**

| Programa | Enlace |
|---|---|
| Python | <https://www.python.org/downloads/> |
| Firefox | <https://www.mozilla.org/firefox/new/> |
| geckodriver (sólo si Selenium no puede bajarlo) | <https://github.com/mozilla/geckodriver/releases> |
| Git para Windows (trae Git Bash) | <https://git-scm.com/download/win> |
| Visual Studio Code | <https://code.visualstudio.com/Download> |

El repositorio vive en <https://github.com/manuelcastiblan/scraper-x>.

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Windows (PowerShell)**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

`geckodriver` lo descarga Selenium solo. Si tu red lo bloquea, bájalo de
[mozilla/geckodriver](https://github.com/mozilla/geckodriver/releases) y déjalo
junto a los scripts (`geckodriver` o `geckodriver.exe`), o apunta la variable
`GECKODRIVER` al ejecutable.

---

## 3. Preparar la sesión de X en Firefox

El scraper **no inicia sesión ni maneja contraseñas**. Reutiliza las cookies de
un perfil de Firefox donde una persona ya entró a X a mano. Es el único paso
manual, se hace una vez y dura semanas.

**Usa un perfil aparte**, para poder seguir navegando mientras la descarga corre.

1. Abre el administrador de perfiles:

   ```bash
   # macOS
   /Applications/Firefox.app/Contents/MacOS/firefox --no-remote -P
   # Linux
   firefox --no-remote -P
   ```

   ```powershell
   # Windows
   & "C:\Program Files\Mozilla Firefox\firefox.exe" --no-remote -P
   ```

   Crea un perfil llamado `scraper` e inícialo.

2. En esa ventana entra a <https://x.com/login> y **escribe tú** usuario,
   contraseña y segundo factor. Marca que recuerde la sesión.

3. Comprueba que la búsqueda avanzada responde:
   `https://x.com/search?q=from%3Apetrogustavo&f=live`. Si pide iniciar sesión,
   no quedó guardada.

4. **Cierra Firefox por completo.** Bloquea el perfil mientras está abierto y el
   scraper no puede usarlo al mismo tiempo.

5. Copia la ruta del perfil desde `about:profiles` ("Directorio raíz") y pásala
   al scraper:

   ```bash
   export X_FIREFOX_PROFILE="$HOME/Library/Application Support/Firefox/Profiles/xxxxxxxx.scraper"
   ```

   ```powershell
   $env:X_FIREFOX_PROFILE = "$env:APPDATA\Mozilla\Firefox\Profiles\xxxxxxxx.scraper"
   ```

   Sin esa variable, el scraper busca entre los perfiles uno que tenga sesión
   de X; si ninguno la tiene, toma el que Firefox abre por omisión. La variable
   sólo existe en la terminal donde se escribió: en una ventana nueva hay que
   declararla otra vez, o dejarla en `~/.zshrc` (macOS), `~/.bashrc` (Linux y
   Git Bash) o con `setx` (Windows).

   Hay tres maneras de indicarlo, de mayor a menor prioridad: la opción
   `--profile RUTA` de cada script, la variable `X_FIREFOX_PROFILE`, y la
   detección automática. Para `geckodriver` el orden es el mismo: `--driver`,
   la variable `GECKODRIVER`, un ejecutable junto a los scripts, y si nada de
   eso aparece lo descarga Selenium Manager. En el cuaderno se declaran las dos
   rutas en la primera celda (§10).

   Declararlo explícitamente evita un fallo silencioso: si el scraper abre un
   perfil sin sesión, X lo manda al formulario de acceso y la descarga termina
   vacía sin ningún error.

**Cosas que conviene saber**

- Corre sin ventana visible. Con `--headed` se ve el navegador, útil para
  comprobar que la sesión entró bien.
- Si X cierra la sesión, el scraper lo detecta como estado `login` y **falla el
  lote** en vez de guardar datos vacíos. Vuelve a entrar a mano y relanza.
- **Nunca pongas credenciales en los scripts.** El código no las pide.
- Scrapear con la cuenta personal implica riesgo de límites y de suspensión.
  Evalúalo frente a los términos de servicio de X y las reglas de tu institución.
- Cada persona que replique el estudio necesita **su propia sesión**: las cookies
  son credenciales y no se comparten.

---

## 4. Descargar por términos

El caso más simple: todo lo que se publique con ciertas palabras.

```bash
python descargar_busqueda.py \
  --term "Prioridad Nacional" --term "#PrioridadNacional" \
  --start 2026-03-01 --end 2026-08-01 \
  --output prioridad_nacional.csv
```

- `--term` se repite tantas veces como haga falta. Las frases se buscan como
  frase exacta; los hashtags, tal cual.
- `--end` es **exclusivo**: `2026-08-01` incluye todo el 31 de julio.
- `--batch-days 3` agrupa días por búsqueda y reduce los bloqueos de X. Si un
  lote resulta demasiado voluminoso, el scraper baja a días sueltos solo.
- Los hashtags van **entre comillas** (`"#PrioridadNacional"`): sin ellas la
  terminal toma el `#` como inicio de comentario y descarta el resto de la línea.

Si necesitas operadores de X (`lang:es`, `-filter:replies`, `from:`,
`min_faves:`), da la expresión completa con `--query`, entre comillas simples:

```bash
python descargar_busqueda.py \
  --query '("Prioridad Nacional" OR #PrioridadNacional) lang:es -filter:replies' \
  --start 2026-03-01 --end 2026-08-01 \
  --output prioridad_nacional.csv
```

- No pongas fechas dentro de `--query`: `since:` y `until:` los añade el programa
  a cada lote, a partir de `--start` y `--end`.
- Con `--query`, `--term` es **opcional**. Si das alguno, sólo se guardan las
  publicaciones cuyo texto lo contenga literalmente (distingue tildes, no
  mayúsculas). Si no das ninguno, se guarda todo lo que X devuelva para esa
  expresión, incluidas las publicaciones de contexto que no la mencionan: revisa
  el resultado antes de analizarlo.

---

## 5. Descargar por cuentas

Para un grupo de personas necesitas un **censo**: un JSON con la lista. Parte de
`censo_plantilla.json`; `ejemplo_pacto_historico.json` es un caso real completo.

```json
{
  "scope": {
    "name": "Mi grupo, periodo 2022-2026",
    "scrape_start_local": "2022-07-20T00:00:00-05:00",
    "scrape_end_local_exclusive": "2026-07-20T00:00:00-05:00",
    "query_timezone": "UTC",
    "selection_rule": "A quién se incluye y por qué.",
    "official_chamber_directory": "URL que respalda la lista"
  },
  "accounts": [
    {
      "id": "grupo-nombre-apellido",
      "corporation": "Cámara de Representantes",
      "name": "Nombre completo",
      "district": "Circunscripción, área o cargo",
      "x_handle": "usuarioDeX",
      "account_url": "https://x.com/usuarioDeX",
      "official_source_url": "URL de la ficha oficial de esa persona",
      "service_intervals": ["2022-07-20/2026-07-20"],
      "notes": "Dónde se verificó la cuenta."
    }
  ]
}
```

`corporation` y `district` son etiquetas libres: sirven para agrupar en el
análisis y para filtrar con `--corporation`. No tienen que ser cámaras
legislativas.

Primero el plan, sin abrir el navegador:

```bash
python descargar_cuentas.py --roster mi_censo.json --plan-only
```

Luego la descarga:

```bash
python descargar_cuentas.py \
  --roster mi_censo.json \
  --output mi_corpus.csv \
  --window-months 3 \
  --retries 4 --retry-backoff 1200
```

| Opción | Para qué |
|---|---|
| `--window-months 3` | Meses por lote. Trimestres rinden mejor que meses; los lotes saturados se subdividen solos. |
| `--retries 4 --retry-backoff 1200` | Reintentos y espera en segundos cuando una búsqueda falla. Son los valores por omisión: cuatro intentos y veinte minutos. Esperas cortas sólo gastan intentos. |
| `--account ID` / `--corporation texto` | Limitar a una persona o a un subconjunto. |
| `--start` / `--end` | Acotar el periodo (final exclusivo). Con hora y huso: `2026-06-01T00:00:00-05:00`; la fecha sola no se acepta. |
| `--headed` | Ver el navegador. |
| `--search-pause-min 60 --search-pause-max 120` | Segundos de espera entre búsquedas, al azar dentro del rango. Es lo que más protege la cuenta; en descargas de varios días conviene subirlo. |
| `--scroll-pause-min 10 --scroll-pause-max 20` | Segundos de espera entre bajadas de página dentro de una búsqueda, al azar dentro del rango. |
| `--timeout 90` | Segundos que se espera a que X cargue cada página (90 por omisión). Si aparece `Navigation timed out`, súbelo: la conexión o el primer arranque de Firefox están tardando más. |
| `--force --refresh` | Volver a leer lotes ya terminados **una sola vez**, para corregir datos viejos. |

Para revisar el censo como hoja de cálculo:

```bash
python exportar_censo.py --roster mi_censo.json --output mi_censo.csv
```

### Tres reglas sobre el censo

1. **Reconstruye el periodo, no el directorio de hoy.** En cuatro años hay
   renuncias, muertes y reemplazos. `service_intervals` registra cuándo ejerció
   cada persona; la descarga cubre la cuenta completa y el análisis filtra después.
2. **Verifica cada usuario de X contra una fuente institucional.** Dos de las 54
   cuentas del ejemplo estaban mal y devolvían cero publicaciones en cuatro años.
   Un usuario equivocado no produce error: produce silencio.
3. **Anota en `notes` de dónde salió cada cuenta.** Es lo que permite defender el
   corpus después.

---

## 6. Pausar, continuar y dejarlo corriendo

Pausar: `Ctrl+C`. Continuar: el mismo comando; omite lo ya terminado.

**macOS / Linux**

```bash
nohup caffeinate -i python -u descargar_cuentas.py --roster mi_censo.json >> salida.log 2>&1 &
```

`caffeinate -i` evita la suspensión por inactividad, **pero no la de cerrar la
tapa**. Déjalo con cargador y tapa abierta. En Linux, `systemd-inhibit --what=idle`.

**Windows (PowerShell)**

```powershell
powercfg /change standby-timeout-ac 0          # no suspender con cargador
Start-Process -WindowStyle Hidden py -ArgumentList "-3","-u","descargar_cuentas.py","--roster","mi_censo.json" -RedirectStandardOutput salida.log
```

Para detenerlo: `Stop-Process -Id <pid>`. El proceso guarda sus checkpoints al
recibir la señal.

En cualquier sistema: si la máquina se suspende o se reinicia, el proceso muere
y **no se pierde nada**; basta relanzar el mismo comando.

---

## 7. Qué esperar de X (planifica con esto)

- X permite **unas 12 búsquedas nuevas** seguidas y luego bloquea entre **9 y
  15 minutos**. Con uso sostenido a ese ritmo llega a **restringir la cuenta**.
- Por eso los programas **esperan entre 60 y 120 segundos**, al azar, entre una
  búsqueda y la siguiente. Se ajusta con `--search-pause-min` y
  `--search-pause-max`; subirlos es lo prudente en descargas largas, y ponerlos
  en 0 devuelve el comportamiento anterior, que no se recomienda.
- Cuando una búsqueda **falla**, el programa espera **20 minutos** y la
  reintenta, hasta cuatro veces por lote (`--retry-backoff`, `--retries`). En
  la descarga por términos, agotados los intentos sigue con el periodo
  siguiente; en la de cuentas se detiene, salvo con `--continue-on-error`, y
  basta repetir el comando para retomar. Un lote que falla cuatro veces
  seguidas suele ser señal de que X restringió la cuenta: conviene mirar antes
  de insistir.
- Dentro de una búsqueda, el programa espera **entre 10 y 20 segundos** entre
  una bajada de página y la siguiente (`--scroll-pause-min`,
  `--scroll-pause-max`), y aguarda **hasta 30 segundos** a que aparezcan
  publicaciones nuevas antes de dar una bajada por vacía.
- Con esos tiempos la descarga es **lenta a propósito**. Cada bajada trae dos o
  tres publicaciones y cuesta unos 15 segundos: un lote de 150 publicaciones
  ronda los **20 minutos**, y cerrar cada búsqueda toma otros dos, que es lo que
  tardan tres bajadas seguidas sin nada nuevo. Hay que contar con **dos o tres
  lotes por hora**.
- 54 cuentas por 4 años (≈1.300 lotes) tomaron **unos 3 días** de reloj con los
  tiempos antiguos, sin pausas y con bloqueos constantes. Con los actuales, un
  corpus así toma **semanas**: conviene acotar cuentas y periodo a lo que la
  pregunta necesita.
- X **corta la paginación** sin avisar, a veces con 20 resultados y a veces con
  400. Por eso el scraper compara la fecha más antigua recuperada con el inicio
  del lote y reencola el tramo faltante. Sin esa verificación se pierden semanas
  enteras en silencio.

---

## 8. Verificar antes de analizar

Nunca des por buena una descarga sin estos tres chequeos.

**a) Lotes truncados que quedaron certificados**

```bash
python reparar_truncamientos.py --roster mi_censo.json --min-records 1 --min-expected 1          # simula
python reparar_truncamientos.py --roster mi_censo.json --min-records 1 --min-expected 1 --apply  # reabre
```

Reabre los tramos que X no entregó; después vuelve a correr la descarga. No borra
nada.

**b) Huecos por cuenta**

Compara el ritmo de publicación de cada cuenta con sus silencios largos. Un hueco
de 80 días en alguien que publica 5 veces al día es sospechoso; en alguien que
publica una vez al mes, no. Los huecos reales suelen explicarse por recesos,
fallecimientos o cuentas abiertas tarde. Verifica los sospechosos volviendo a
pedir ese intervalo con `--start` y `--end`.

**c) Textos cortados**

X recorta las publicaciones largas a ~280 caracteres en los resultados de
búsqueda, **sin dejar ninguna marca**. Señal de alarma: un pico de longitudes
entre 270 y 285 caracteres. Este scraper ya pulsa "Mostrar más"; si heredas datos
de una versión anterior, reléelos:

```bash
python descargar_cuentas.py --roster mi_censo.json --force --refresh
```

En el corpus del Pacto Histórico eso recuperó **44.061 publicaciones** y **12,3
millones de caracteres** que faltaban.

---

## 9. Salida

CSV con separador `;` y codificación UTF-8 con BOM (Excel lo abre directo):

| Columna | Contenido |
|---|---|
| `corporation`, `congressperson`, `district`, `roster_id` | Identidad, desde el censo (sólo en la descarga por cuentas) |
| `queried_handle`, `service_intervals` | Cuenta consultada y cuándo ejerció |
| `username`, `real_name` | Autor según X |
| `date` | Marca de tiempo ISO en UTC |
| `text` | Texto completo |
| `matched_terms` | Términos encontrados (búsquedas temáticas) |
| `favorites_raw`, `favorites` | `"2 mil"` (como se ve) y `2647` (exacto) |
| `tweet_id`, `url` | Identificadores |
| `scraped_at`, `source_query` | Trazabilidad: cuándo y con qué consulta |

```python
import pandas as pd
df = pd.read_csv("mi_corpus.csv", sep=";", encoding="utf-8-sig")
```

Los textos conservan sus saltos de línea, así que una fila ocupa varias líneas
del archivo: no uses `head`, `tail` ni `wc -l` sobre el CSV, porque parten las
filas a la mitad. Lee siempre con un lector de CSV.

También deja `*_descarga.log`, `*_progreso.json` y la carpeta de lotes, que es la
que permite reanudar y auditar.

---

## 10. Cuaderno de ejemplo

`ejemplo.ipynb` **no usa estos programas**: construye un scraper mínimo desde
cero, celda por celda, para enseñar de qué está hecho. Son 24 pasos cortos.

| Parte | Pasos | Qué se construye |
|---|---|---|
| 1 | 0–5 | Instalar, encontrar el perfil de Firefox y abrir el navegador |
| 2 | 6–14 | Leer **una** publicación: autor, fecha, texto completo, favoritos |
| 3 | 15–17 | Recorrer la página con scroll y guardar en CSV |
| 4 | 18–24 | Acotar por fechas, varias cuentas, limpiar, revisar y analizar |

Cinco pasos enseñan trampas que hacen que un corpus parezca correcto sin serlo,
y todas salieron de ejecutar el cuaderno y mirar el resultado:

- **Paso 5**: un perfil sin sesión no da error. X lo manda a su página de
  bienvenida y la descarga sale vacía; hay que comprobar la cookie de sesión.
- **Paso 7-8**: X cambia su HTML sin avisar, y anida publicaciones: un repost
  envuelve a la original y una cita va dentro de quien cita. Sin distinguirlas
  se lee el texto de una como si fuera de otra.
- **Paso 10-11**: X recorta los textos largos a unos 280 caracteres. El 10 lo
  hace ver midiendo lo que hay en pantalla; el 11 lo resuelve.
- **Paso 12**: X traduce las publicaciones. La primera versión de este cuaderno
  guardó 96 de 115 traducidas al inglés sin advertirlo.
- **Paso 20**: `from:cuenta` devuelve también lo que esa cuenta reposteó, que es
  de otros autores. En la primera prueba, 43 de 115 eran de otra cuenta.

El paso 23 cierra diciendo qué le falta a ese scraper mínimo —reanudar, detectar
paginación cortada, aguantar los bloqueos— y remite a los programas de este
repositorio, que son ese mismo código con esos cuidados añadidos.

```bash
pip install jupyter
jupyter lab ejemplo.ipynb     # o: jupyter notebook ejemplo.ipynb
```

Ábrelo desde esta carpeta. Las descargas largas se lanzan fuera del cuaderno
(§6): duran días y el kernel no debería quedarse ocupado tanto tiempo.

---

## 11. Pruebas

```bash
python -m unittest test_scraper_x test_descargar_cuentas
```

39 pruebas que no abren navegador: construcción de consultas, conversión de
medianoche local a UTC, fecha a partir del identificador, elección del perfil
de Firefox, deduplicación,
detección de truncamiento, reanudación y protección del texto recuperado.

Ninguna prueba toca la página de X, así que **no avisan si X cambia su HTML**.
Para eso, una descarga corta de una semana de una cuenta activa es la prueba
real.

---

## 12. Antes de publicar el corpus

- La descarga sólo lee contenido **público**, pero scrapear va contra los
  términos de servicio de X. Es tu decisión y tu riesgo.
- Para compartir el conjunto, la práctica aceptada en investigación es publicar
  **sólo los identificadores** (`tweet_id`) y el código que los rehidrata, no el
  texto completo. Eso respeta los borrados posteriores.
- Hay datos personales: aunque sean figuras públicas, revisa las reglas de tu
  comité de ética antes de redistribuir.
- Documenta las limitaciones: sin reposts, sin publicaciones de sólo imagen o
  vídeo, sin publicaciones borradas, y huecos donde X no entregó resultados.

---

## 13. Licencia

[MIT](LICENSE). Puedes usar, modificar y redistribuir el código, incluso en
trabajos comerciales, conservando el aviso de copyright. Se entrega sin
garantía.

La licencia cubre **el código**, no lo que descargues con él: los datos de X
tienen sus propias condiciones, y las consideraciones de la sección 12 siguen
siendo tuyas.

Si lo usas en una publicación académica, una cita al repositorio se agradece y
ayuda a que otros encuentren la herramienta.
