# Comparador CARFAX por VIN (App estática)

Este paquete contiene una app web de una sola página que:
- Decodifica un VIN con el API público de NHTSA (vPIC).
- Abre listados en CARFAX por Año/Marca/Modelo y, si existe, por Trim/Serie.
- Sugiere un rango de millaje (±10% y ±5,000) para que lo filtres en CARFAX.

## 1) Uso local (rápido)
1. Abre el archivo **carfax-similares-por-vin.html** con tu navegador (Chrome o Edge recomendado).
2. Pega un **VIN** (17 caracteres) y opcionalmente **millaje** y **ZIP**.
3. Pulsa **“Buscar similares en CARFAX”**. Se abrirán nuevas pestañas con los listados.
4. Si aparece un aviso de **pop‑ups bloqueados**, permite las ventanas emergentes para esta página.
   - **Chrome (desktop):** Icono de pop-up en la barra de direcciones → *Always allow pop-ups from…* → *Done* → pulsa el botón de nuevo.
   - **Safari (iPhone/iPad):** Ajustes > Safari > desactiva *Bloquear ventanas* o, en la barra, permite pop-ups para este sitio.

> Nota: El filtro de **millaje** dentro de CARFAX se ajusta manualmente con el rango sugerido por la app.

## 2) Publicar en GitHub Pages (gratis)
1. Crea un repositorio nuevo en GitHub (por ejemplo, `carfax-vin-app`).
2. Sube **carfax-similares-por-vin.html** y renómbralo a **index.html** (o sube una copia con ese nombre).
3. Ve a **Settings → Pages → Build and deployment** y elige *Deploy from a branch*.
4. Selecciona la rama `main` y la carpeta `/ (root)` y guarda.
5. En 1–2 minutos tendrás una URL como: `https://TU-USUARIO.github.io/carfax-vin-app/`.

## 3) Publicar en Vercel (muy simple)
**Opción A – Dashboard web:**
1. Entra a [vercel.com](https://vercel.com) con tu cuenta.
2. **Add New → Project → Import** y selecciona el repo con el `index.html`.
3. Framework: *Other* o *Static*; Root Directory: `/`.
4. Deploy. Obtendrás una URL del tipo `https://carfax-vin-app.vercel.app`.

**Opción B – Sin Git (arrastrar y soltar):**
1. En el Dashboard, **Add New → Project → …** y usa la opción *Drag & Drop* para subir una carpeta que contenga **index.html**.
2. Deploy.

## 4) Preguntas frecuentes
- **¿Necesita servidor?** No. Es una app estática que corre 100% en el navegador.
- **¿CORS?** El endpoint de vPIC permite CORS público; funciona local y alojado.
- **¿Millaje en la URL de CARFAX?** CARFAX no expone un parámetro estable; por eso abrimos el listado correcto y te sugerimos el rango para aplicarlo en el filtro.
- **¿No detecta el Trim?** Algunos VIN no incluyen Trim claro. Usa igualmente el listado Año/Marca/Modelo y filtra por acabado dentro de CARFAX.
- **Privacidad:** No se guarda ninguna data; todas las llamadas son directas desde tu navegador al API público de NHTSA y a CARFAX.

---

© 2025 Roberto | Uso personal/ventas. No afiliado a CARFAX.