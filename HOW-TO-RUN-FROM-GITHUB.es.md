# 🚀 Cómo ejecutar OpenClaudia desde GitHub (Guía para principiantes)

Esta guía está escrita para personas que nunca han usado GitHub, herramientas de programación ni la terminal. En pocos minutos podrás ejecutar **OpenClaudia Web Studio (Cool Power Core)** directamente en tu navegador.

---

## Opción 1: Ejecutar en línea sin descargar nada
1. Abre el portal web del proyecto (enlace de GitHub Pages) en tu navegador:  
   `https://zettabyte8.github.io/Cool-power-core-Claudia-web-interface-/`
2. Haz clic en cualquiera de las ediciones (recomendamos **OpenClaudia Power Core v3** para empezar).
3. Pega tu clave API gratuita, elige una habilidad de marketing y haz clic en **Run Skill**.

---

## Opción 2: Descargar y ejecutar en tu computadora (Windows y Mac)

### Paso 1: Descargar el archivo ZIP desde GitHub
1. Visita la página del repositorio en GitHub:  
   `https://github.com/zettabyte8/Cool-power-core-Claudia-web-interface-`
2. Haz clic en el botón verde **`<> Code`** en la parte superior derecha de la lista de archivos.
3. En el menú desplegable, haz clic en **`Download ZIP`**.

### Paso 2: Descomprimir la carpeta
* **En Windows:** Haz clic derecho sobre el archivo `.zip` descargado -> selecciona **Extraer todo...** -> haz clic en **Extraer**.
* **En Mac:** Haz doble clic sobre el archivo `.zip` descargado y se creará automáticamente una carpeta normal.

### Paso 3: Abrir la interfaz en tu navegador
1. Abre la carpeta descomprimida.
2. Haz doble clic en **`index.html`** (portal principal) o en **`openclaudia-power-core-v3.html`** (versión completa todo en uno).
3. Se abrirá al instante en Chrome, Edge, Safari o Firefox, **sin instalar ningún programa**.

---

## Paso 4: Obtener una clave API gratuita (sin tarjeta de crédito)
Como esta aplicación funciona directamente en tu navegador, necesitas pegar una clave gratuita para generar respuestas:
1. **Google Gemini (Nivel gratuito):** Entra en [Google AI Studio](https://aistudio.google.com/), inicia sesión y haz clic en **Create API Key**.
2. **OpenRouter (Modelos gratuitos):** Entra en [OpenRouter](https://openrouter.ai/), crea una clave gratuita y selecciona el modelo `openrouter/free`.
3. **Ollama (100 % sin conexión):** Si tienes [Ollama](https://ollama.com/) instalado en tu equipo, abre `openclaudia-ollama.html` sin necesidad de clave API.

---

## Solución rápida de problemas
* **El archivo no carga bien:** Asegúrate de haber extraído la carpeta `.zip` antes de hacer doble clic en el archivo `.html`.
* **¿Es seguro para mis datos?** Sí. Tu clave API y tu historial se guardan únicamente en el almacenamiento local (`localStorage`) de tu propio navegador.
