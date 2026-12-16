---
layout: page
title: ¿Cómo participar?
subtitle: Únete al proyecto de ciencia ciudadana
show-avatar: false
---

¡Gracias por tu interés en **StickyDropsMap**! Con unos pocos pasos puedes contribuir datos
valiosos a la investigación sobre captación de agua atmosférica.

---

## Pasos para participar

### Opción A: Envío directo sin crear cuenta (Web UGR o Telegram)

Si no quieres abrirte una cuenta en iNaturalist, puedes enviar tu fotografía y coordenadas GPS directamente al servidor de investigación de la Universidad de Granada desde este formulario (o a través de nuestro <a href="https://t.me/stickyDROPSmap_UGR" target="_blank" rel="noopener noreferrer">bot de Telegram</a>):

<style>
  .sd-card { max-width: 540px; margin: 1.5rem auto; background: #ffffff; padding: 1.75rem; border-radius: 12px; border: 1px solid #e2e8f0; box-shadow: 0 4px 16px rgba(0,0,0,0.05); }
  .sd-field { margin-bottom: 1.2rem; }
  .sd-field label { display: block; font-weight: 600; margin-bottom: 0.4rem; }
  .sd-field input[type="text"], .sd-field input[type="password"], .sd-field input[type="file"], .sd-field input[type="number"] { width: 100%; padding: 0.65rem; border: 1px solid #cbd5e1; border-radius: 8px; box-sizing: border-box; font-size: 1rem; }
  .sd-btn { width: 100%; padding: 0.8rem; border: none; border-radius: 8px; font-size: 1rem; font-weight: 600; cursor: pointer; }
  .sd-btn-gps { background: #e2e8f0; color: #1e293b; margin-bottom: 0.4rem; }
  .sd-btn-submit { background: #1b6b4a; color: #ffffff; margin-top: 0.5rem; }
  .sd-btn-submit:disabled { opacity: 0.6; cursor: not-allowed; }
  #gps-status { font-size: 0.9rem; color: #475569; }
  #preview { max-width: 100%; border-radius: 8px; margin-top: 0.75rem; display: none; }
  #feedback { margin-top: 1rem; padding: 0.9rem; border-radius: 8px; display: none; font-weight: 500; }
  .sd-ok { background: #dcfce7; color: #166534; }
  .sd-err { background: #fee2e2; color: #991b1b; }
  .sd-telegram { margin-top: 1.5rem; padding-top: 1rem; border-top: 1px solid #e2e8f0; font-size: 0.9rem; text-align: center; }
</style>

<div class="sd-card">
  <form id="dropForm">
    <div class="sd-field">
      <label for="secret">1. Palabra secreta del proyecto</label>
      <input type="password" id="secret" required placeholder="Introduce la clave de acceso">
    </div>

    <div class="sd-field">
      <label for="photo">2. Fotografía de la hoja con gotas (Cámara o Galería)</label>
      <input type="file" id="photo" accept="image/jpeg,image/png,image/webp" required>
      <img id="preview" alt="Vista previa de la muestra">
    </div>

    <div class="sd-field">
      <label>3. Ubicación GPS</label>
      <button type="button" class="sd-btn sd-btn-gps" id="btnGps">📍 Obtener mi ubicación actual</button>
      <div id="gps-status">Ubicación aún no capturada.</div>

      <details style="margin-top: 0.6rem; font-size: 0.9rem;">
        <summary style="cursor: pointer; color: #1b6b4a; font-weight: 600;">O introducir coordenadas manualmente (PC / foto previa)</summary>
        <div style="display: flex; gap: 0.5rem; margin-top: 0.5rem;">
          <input type="number" step="any" id="lat" placeholder="Latitud (ej. 37.1773)" required>
          <input type="number" step="any" id="lon" placeholder="Longitud (ej. -3.5986)" required>
        </div>
      </details>
    </div>

    <div class="sd-field">
      <label for="note">4. Especie, ángulo de deslizamiento o nota (opcional)</label>
      <input type="text" id="note" maxlength="80" placeholder="Ej. Rosa blanca, ángulo 75°, campus Fuentenueva">
    </div>

    <button type="submit" class="sd-btn sd-btn-submit" id="btnSubmit">Enviar observación a la UGR</button>
  </form>

  <div id="feedback"></div>

  <div class="sd-telegram">
    ¿Prefieres enviarlo desde Telegram? Usa nuestro bot oficial:
    <a href="https://t.me/stickyDROPSmap_UGR" target="_blank" rel="noopener noreferrer">@stickyDROPSmap_UGR</a>
  </div>
</div>

<script>
  const API_URL = "https://eppursimuove.ugr.es/stickydrops-api/api/submit";

  const photoInput = document.getElementById("photo");
  const preview = document.getElementById("preview");
  const btnGps = document.getElementById("btnGps");
  const gpsStatus = document.getElementById("gps-status");
  const latInput = document.getElementById("lat");
  const lonInput = document.getElementById("lon");
  const form = document.getElementById("dropForm");
  const feedback = document.getElementById("feedback");
  const btnSubmit = document.getElementById("btnSubmit");

  photoInput.addEventListener("change", () => {
    const file = photoInput.files[0];
    if (file) {
      preview.src = URL.createObjectURL(file);
      preview.style.display = "block";
    }
  });

  function fijarCoordenadas(pos) {
    const lat = pos.coords.latitude.toFixed(6);
    const lon = pos.coords.longitude.toFixed(6);
    latInput.value = lat;
    lonInput.value = lon;
    gpsStatus.textContent = `✅ Coordenadas fijadas: ${lat}, ${lon} (±${Math.round(pos.coords.accuracy)} m)`;
  }

  function manejarErrorGps(err) {
    if (err.code === 1) {
      gpsStatus.textContent = "⛔ Permiso denegado: activa Localización en tu navegador o escríbelas abajo.";
    } else {
      gpsStatus.textContent = "⚠️ No se detectó GPS automático. Puedes escribir las coordenadas manualmente abajo.";
    }
  }

  btnGps.addEventListener("click", () => {
    if (!navigator.geolocation) {
      gpsStatus.textContent = "Tu navegador no soporta geolocalización. Usa la entrada manual abajo.";
      return;
    }
    gpsStatus.textContent = "Obteniendo coordenadas...";
    navigator.geolocation.getCurrentPosition(
      fijarCoordenadas,
      (err) => {
        if (err.code === 1) {
          manejarErrorGps(err);
        } else {
          navigator.geolocation.getCurrentPosition(
            fijarCoordenadas,
            manejarErrorGps,
            { enableHighAccuracy: false, timeout: 10000, maximumAge: 60000 }
          );
        }
      },
      { enableHighAccuracy: true, timeout: 8000 }
    );
  });

  form.addEventListener("submit", async (e) => {
    e.preventDefault();
    if (!latInput.value || !lonInput.value) {
      mostrarMensaje("Por favor, captura tu ubicación GPS o introduce latitud y longitud manualmente.", false);
      return;
    }

    btnSubmit.disabled = true;
    btnSubmit.textContent = "Subiendo imagen y coordenadas...";

    const formData = new FormData();
    formData.append("secret", document.getElementById("secret").value);
    formData.append("latitude", latInput.value);
    formData.append("longitude", lonInput.value);
    formData.append("species_note", document.getElementById("note").value);
    formData.append("photo", photoInput.files[0]);

    try {
      const res = await fetch(API_URL, { method: "POST", body: formData });
      const data = await res.json();

      if (res.ok) {
        mostrarMensaje(`✅ ¡Observación registrada en la UGR! Archivo: ${data.file}`, true);
        form.reset();
        preview.style.display = "none";
        gpsStatus.textContent = "Ubicación aún no capturada.";
      } else {
        mostrarMensaje(`⛔ Error: ${data.detail || "No se pudo completar el envío."}`, false);
      }
    } catch (err) {
      mostrarMensaje("❌ Error de conexión con el servidor eppursimuove.ugr.es.", false);
    } finally {
      btnSubmit.disabled = false;
      btnSubmit.textContent = "Enviar observación a la UGR";
    }
  });

  function mostrarMensaje(texto, exito) {
    feedback.textContent = texto;
    feedback.className = exito ? "sd-ok" : "sd-err";
    feedback.style.display = "block";
  }
</script>

---

### Opción B: Participar a través de iNaturalist

#### 1. Crea una cuenta en iNaturalist

[iNaturalist](https://www.inaturalist.org) es la plataforma que usamos para recopilar observaciones.
Es gratuita y está disponible como:

- 🌐 Aplicación web en [inaturalist.org](https://www.inaturalist.org)
- 📱 App móvil para [Android](https://play.google.com/store/apps/details?id=org.inaturalist.android)
  y [iOS](https://apps.apple.com/app/inaturalist/id421397028)

#### 2. Únete al proyecto

Rellena el siguiente <a href="https://forms.gle/DYWBEEigANxDyejW9" target="_blank" rel="noopener noreferrer">formulario</a>. 

Busca el proyecto **"StickyDropsMap"** en iNaturalist o accede directamente a través del <a href="https://www.inaturalist.org/projects/mapa-de-superficies-vegetales-con-alta-captacion-de-agua-atmosferica" target="_blank" rel="noopener noreferrer">enlace</a>.

---

### 3. Encuentra una planta o superficie captadora

Busca plantas, musgos, líquenes u otras superficies que acumulen gotas de agua visibles
(niebla, rocío, lluvia). Algunos ejemplos:

| Tipo de superficie | Ejemplos |
|--------------------|----------|
| Hojas que repelen el agua | Eucalipto azul |
| Pétalos que retienen el agua | Rosa blanca |
| Hojas que retienen el agua | Lirio |

Si no sabes por dónde empezar, visita los lugares indicados en nuestro [mapa](https://www.google.com/maps/d/embed?mid=1Ctys8roNKIREFzWwKuwVfj9vsDHdW3A&ehbc=2E312F) de Granada.

---

### 4. Registra tu observación

Cuando encuentres una superficie vegetal captadora de agua, registra:

1. **Foto** — Toma al menos una foto clara que muestre las gotas.
2. **Ubicación** — Permite que la app utilice tu GPS, o marca el punto en el mapa.
3. **Fecha y hora** — Se registran automáticamente.
4. **Notas opcionales** — Puedes añadir datos como temperatura, humedad o condiciones meteorológicas.

---

### 5. Envía tu observación

Una vez completados los datos, pulsa **Enviar**. Tu observación quedará disponible para el
equipo de investigación, que la incluirá en el mapa del proyecto.

---

# 🔬 Práctica de Ciencia Ciudadana: El Laboratorio en tu Bolsillo

Para que el proyecto **StickyDropsMap** sea un éxito, necesitamos encontrar plantas que retengan el agua significativamente (efecto pétalo). Pero, ¿cómo medimos esa fuerza de adhesión sin usar el costoso equipo de un laboratorio de la Universidad de Granada?

¡Con tu móvil! Vamos a medir el **Ángulo de deslizamiento**.

## 🎒 Materiales necesarios:
- **Tu Smartphone** (será nuestro inclinómetro de precisión).
- **App de medición:** Recomendamos **Phyphox** (usa la herramienta "Inclinación").
- **Almohadilla de Nano-Gel** (Cinta antideslizante lavable, de las que se usan en el coche).
- **Muestra vegetal:** Un trozo de hoja o pétalo **frescos**.
- **Agua y cuentagotas StickyDropsMap**.
- **1 bolsa tipo zip para alimentación (1L)**.

---

## 🛠️ Instrucciones Paso a Paso:

**Paso 0: Recolección y manipulación de muestras vegetales frescas**
Confirmar que no se trata de una especie protegida y extraer 2-3 muestras. Almacenarlas con cuidado en una bolsa hermética (zip) con un pañuelo kleenex humedecido o en un recipiente rígido si la hoja/flor es delicada o grande. Mantenerla siempre a la sombra. Ya en casa, guardar la bolsa cerrada en el cajón de las verduras del frigorífico. Antes de las 24h de la recolección, deben hacerse todas las medidas.

**Paso 1: Preparación de la base**
Abre la app de Inclinómetro en tu móvil, lista para medir. Bloquea la pantalla. Pega la almohadilla de nano-gel sobre la pantalla bloqueada, pero en la parte inferior. Coloca tu muestra de hoja plana sobre el gel y presiona suavemente. ¡El gel la mantendrá fija sin dañarla! ¡No toques la superficie de la hoja!

**Paso 2: Depositado de la gota**
Coloca el móvil sobre una mesa (totalmente horizontal, a 0º). Con el cuentagotas, deposita con cuidado una gota de agua sobre la muestra. Para aumentar el volumen, deposita varias gotas. Anota siempre el número de gotas utilizadas en cada medida.

**Paso 3: Inclinación**
Empieza a levantar lentamente el móvil por un extremo, inclinándolo poco a poco. Observa la gota de agua con atención y mira los grados en la pantalla.

**Paso 4: Deslizamiento de la gota**
Detén la inclinación justo en el instante en que la gota **empiece a deslizar**. Si el ángulo de inclinación supera los 90º, repite los pasos 2 y 3 pero aumentando el volumen de gota hasta observar el deslizamiento. Recuerda anotar el número de gotas que has utilizado para formar la gota posada sobre la muestra. Anota el ángulo de inclinación.

**Paso 5: Repetición**
Usando otra zona de la misma hoja o pétalo, repetir los pasos 2-4 al menos dos veces.

---

## 📊 ¿Cómo interpretar tus resultados?

- 💧 **Ángulo bajo (Menos de 20º): ¡Efecto Loto!** El agua resbala casi inmediatamente. La superficie es *Superhidrofóbica* y se autolimpia. Aunque es fascinante, no retiene el agua.
- 🧲 **Ángulo alto (Entre 60º y 90º o más): ¡Efecto Pétalo!**
  Puedes inclinar el móvil casi en vertical y la gota sigue ahí, pegada. La superficie es *Parahidrofóbica* (Sticky). **¡Has encontrado exactamente lo que buscamos para StickyDropsMap!**

<div style="display: flex; justify-content: center; margin-bottom: 20px;">
  <img src="/assets/img/ensenanza/erab479f0001.jpeg" alt="Ilustración de tricomas y adaptaciones" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); width: 100%; max-width: 600px;">
</div>

## 📢 Sube tu descubrimiento
¿Has encontrado una planta "sticky"? Abre **iNaturalist**, sube la foto de la planta, añade la ubicación y, en los comentarios o notas de tu observación, **escribe el ángulo máximo de inclinación que has medido y el volumen de gota necesario para deslizar** (o envíalo directamente desde el formulario de arriba indicando el ángulo en el campo de notas).

¡Tus datos ayudarán a diseñar los materiales captadores de agua del futuro!

## Preguntas frecuentes

Consulta la sección [Acerca del proyecto](/about/).
