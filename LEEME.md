# Sus palabras: versión con GitHub (sin Firebase)

La app se aloja en GitHub Pages. Las palabras se guardan en el móvil y, cuando sincronizas, en un archivo `palabras.json` de un repositorio **privado** tuyo.

## Cómo funciona

- Todo se guarda al momento en el móvil, aunque no haya conexión.
- El botón **↻ Sincronizar** (o tocar el indicador de debajo del título):
  1. baja `palabras.json` de GitHub,
  2. lo junta con lo que hay en el móvil (palabras nuevas, cambios y borrados de los dos lados),
  3. sube el resultado.
- La app también sincroniza sola al abrirse.
- Si dos móviles sincronizan a la vez, la app lo detecta y vuelve a intentarlo.
- GitHub guarda el historial de cambios del archivo, así que nunca se pierde nada.

## 1. Dos repositorios

| Repositorio | Visibilidad | Qué contiene |
|---|---|---|
| `sus-palabras` | **Público** (necesario para GitHub Pages gratis) | La app: los archivos de esta carpeta |
| `palabras-datos` | **Privado** | Las palabras (`palabras.json`, se crea solo) |

1. Crea `palabras-datos` como **privado**. Marca *Add a README file* para que no quede vacío.
2. Crea `sus-palabras` como **público** y sube `index.html`, `manifest.webmanifest`, `sw.js` y los 3 `.png`.
3. En `sus-palabras` ve a *Settings* → *Pages* → *Deploy from a branch* → `main` / `(root)` → **Save**.
   En uno o dos minutos la app estará en `https://TUUSUARIO.github.io/sus-palabras/`.

## 2. Token (una vez, desde el PC)

1. GitHub → foto de perfil → *Settings* → *Developer settings* → *Personal access tokens* → **Fine-grained tokens** → *Generate new token*.
2. Rellena así:
   - **Name**: `sus-palabras`
   - **Expiration**: la más larga que te deje (por ejemplo, 1 año). Cuando caduque, crea otro y pégalo en los móviles.
   - **Repository access**: *Only select repositories* → `palabras-datos`
   - **Permissions** → *Repository permissions* → **Contents: Read and write** (deja todo lo demás como está)
3. Pulsa *Generate* y copia el token (empieza por `github_pat_`). Mándatelo por WhatsApp o guárdalo en una nota para pegarlo en los móviles.

El token solo puede tocar `palabras-datos`. Si alguien lo consiguiera, lo único a lo que tendría acceso es a las palabras.

## 3. En cada móvil

**iPhone**
1. Abre la dirección en **Safari** → Compartir → **Añadir a pantalla de inicio**.
2. Abre la app **desde el icono**, no desde Safari. En iPhone, la app del icono guarda sus datos aparte de Safari.
3. Baja hasta **Ajustes de GitHub**, rellena tu usuario, `palabras-datos`, `palabras.json` y el token, y pulsa **Probar y guardar**.

**Android**: igual, desde Chrome → ⋮ → *Añadir a pantalla de inicio* (o *Instalar app*).

Si en un móvil ya tenías palabras apuntadas, se suben en la primera sincronización.

## El indicador

- 🟢 **Sincronizado 14:50**: todo subido a esa hora.
- 🟡 **Cambios sin subir**: tócalo para subirlos.
- 🔴 **Error**: sin conexión, o un problema con el token. Las palabras siguen en el móvil.
- ⚪ **Solo en este móvil**: GitHub aún no está configurado.

## Actualizar la app

1. Sube los archivos cambiados a `sus-palabras`.
2. En `sw.js`, cambia `sus-palabras-gh-v1` por `v2`, `v3`…
3. Cierra y abre la app un par de veces para que la cargue.

## Problemas típicos

- **"El token no es válido o ha caducado"**: crea uno nuevo (paso 2) y pégalo en Ajustes de GitHub.
- **"No encuentro el repositorio"**: revisa el usuario y el nombre del repositorio, y que el token tenga acceso a `palabras-datos`.
- **"Puede leer pero no escribir"**: el token necesita *Contents: Read and write*.
