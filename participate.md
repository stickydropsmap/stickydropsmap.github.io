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
  .sd-field input[type="text"], .sd-field input[type="password"], .sd-field input[type="file"] { width: 100%; padding: 0.65rem; border: 1px solid #cbd5e1; border-radius: 8px; box-sizing: border-box; font-size: 1rem; }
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
      <label for="photo">2. Fotografía de la hoja con gotas</label>
      <input type="file" id="photo" accept="image/jpeg,image/png,image/webp" capture="environment" required>
      <img id="preview" alt="Vista previa de la muestra">
    </div>

    <div class="sd-field">
      <label>3. Ubicación GPS</label>
      <button type="button" class="sd-btn sd-btn-gps" id="btnGps">📍 Obtener mi ubicación actual</button>
      <div id="gps-status">Ubicación aún no capturada.</div>
      <input type="hidden" id="lat" required>
      <input type="hidden" id="lon" required>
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

  btnGps.addEventListener("click", () => {
    if (!navigator.geolocation) {
      gpsStatus.textContent = "Tu navegador no soporta geolocalización.";
      return;
    }
    gpsStatus.textContent = "Obteniendo coordenadas de alta precisión...";
    navigator.geolocation.getCurrentPosition(
      (pos) => {
        const lat = pos.coords.latitude.toFixed(6);
        const lon = pos.coords.longitude.toFixed(6);
        latInput.value = lat;
        lonInput.value = lon;
        gpsStatus.textContent = `✅ Coordenadas fijadas: ${lat}, ${lon} (±${Math.round(pos.coords.accuracy)} m)`;
      },
      () => {
        gpsStatus.textContent = "⚠️ No se pudo obtener el GPS. Activa los permisos de ubicación en tu navegador.";
      },
      { enableHighAccuracy: true, timeout: 15000 }
    );
  });

  form.addEventListener("submit", async (e) => {
    e.preventDefault();
    if (!latInput.value || !lonInput.value) {
      mostrarMensaje("Por favor, pulsa primero el botón para capturar tu ubicación GPS.", false);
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
        latInput.value = "";
        lonInput.value = "";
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
