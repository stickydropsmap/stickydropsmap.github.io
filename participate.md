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

<style>
  .sd-sim-box {
    max-width: 680px;
    margin: 1.75rem auto;
    background: #ffffff;
    border: 1px solid #cbd5e1;
    border-radius: 14px;
    padding: 1.25rem;
    box-shadow: 0 6px 20px rgba(15, 23, 42, 0.06);
    font-family: inherit;
  }
  .sd-sim-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 0.9rem;
  }
  .sd-sim-title {
    font-weight: 700;
    font-size: 1.05rem;
    color: #0f172a;
    margin: 0;
  }
  .sd-sim-tabs {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.45rem;
    margin-bottom: 0.9rem;
  }
  @media (min-width: 600px) {
    .sd-sim-tabs { grid-template-columns: repeat(4, 1fr); }
  }
  .sd-tab {
    padding: 0.55rem 0.5rem;
    border: 1px solid #cbd5e1;
    background: #f8fafc;
    border-radius: 8px;
    font-size: 0.82rem;
    font-weight: 600;
    color: #334155;
    cursor: pointer;
    text-align: center;
    transition: all 0.15s ease;
  }
  .sd-tab.active {
    background: #1b6b4a;
    color: #ffffff;
    border-color: #1b6b4a;
  }
  .sd-sim-controls {
    display: grid;
    grid-template-columns: 1fr;
    gap: 0.8rem;
    background: #f1f5f9;
    padding: 0.85rem 1rem;
    border-radius: 10px;
    margin-bottom: 0.9rem;
  }
  @media (min-width: 560px) {
    .sd-sim-controls { grid-template-columns: 1.3fr 1fr; align-items: center; }
  }
  .sd-ctrl-group label {
    display: flex;
    justify-content: space-between;
    font-size: 0.88rem;
    font-weight: 600;
    color: #1e293b;
    margin-bottom: 0.35rem;
  }
  .sd-ctrl-group input[type="range"] {
    width: 100%;
    accent-color: #1b6b4a;
    cursor: pointer;
  }
  .sd-vol-btns {
    display: flex;
    gap: 0.4rem;
  }
  .sd-vol-btn {
    flex: 1;
    padding: 0.45rem 0.4rem;
    border: 1px solid #94a3b8;
    background: #ffffff;
    border-radius: 6px;
    font-size: 0.8rem;
    font-weight: 600;
    color: #334155;
    cursor: pointer;
  }
  .sd-vol-btn.active {
    background: #0f172a;
    color: #ffffff;
    border-color: #0f172a;
  }
  .sd-canvas-wrap {
    position: relative;
    width: 100%;
    border-radius: 10px;
    overflow: hidden;
    border: 1px solid #e2e8f0;
    background: linear-gradient(180deg, #f8fafc 0%, #eef2f6 100%);
  }
  #sdSimCanvas {
    display: block;
    width: 100%;
    height: 270px;
  }
  .sd-sim-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.6rem;
    margin-top: 0.8rem;
    font-size: 0.88rem;
    color: #334155;
  }
  .sd-sim-desc {
    flex: 1 1 320px;
    line-height: 1.4;
  }
  .sd-reset-btn {
    padding: 0.45rem 0.85rem;
    background: #e2e8f0;
    color: #0f172a;
    border: none;
    border-radius: 7px;
    font-weight: 600;
    font-size: 0.82rem;
    cursor: pointer;
  }
  .sd-reset-btn:hover { background: #cbd5e1; }
</style>

<div class="sd-sim-box" id="sdSimulator">
  <div class="sd-sim-header">
    <h4 class="sd-sim-title">🧪 Simulador Interactivo: Ensayo de Inclinación</h4>
    <span id="sdCritBadge" style="font-size:0.8rem; font-weight:700; padding:0.25rem 0.6rem; border-radius:999px; background:#dcfce7; color:#166534;">
      Ángulo crítico: &gt; 90°
    </span>
  </div>

  <div class="sd-sim-tabs" role="tablist">
    <button type="button" class="sd-tab active" data-surface="petal">⚪ Pétalo (Perlada adherida)</button>
    <button type="button" class="sd-tab" data-surface="lotus">💧 Efecto Loto (Rueda/rebota)</button>
    <button type="button" class="sd-tab" data-surface="flat">🫧 Adherida achatada</button>
    <button type="button" class="sd-tab" data-surface="film">🌊 Film de agua</button>
  </div>

  <div class="sd-sim-controls">
    <div class="sd-ctrl-group">
      <label for="sdAngleSlider">
        <span>📐 Inclinación del móvil (Phyphox)</span>
        <span id="sdAngleVal" style="color:#1b6b4a; font-size:0.95rem;">0°</span>
      </label>
      <input type="range" id="sdAngleSlider" min="0" max="90" value="0" step="1">
    </div>

    <div class="sd-ctrl-group">
      <label><span>💧 Volumen de gota</span></label>
      <div class="sd-vol-btns">
        <button type="button" class="sd-vol-btn active" data-vol="spray">Spray (~5 µL)</button>
        <button type="button" class="sd-vol-btn" data-vol="pipette">Cuentagotas (~35 µL)</button>
      </div>
    </div>
  </div>

  <div class="sd-canvas-wrap">
    <canvas id="sdSimCanvas"></canvas>
  </div>

  <div class="sd-sim-footer">
    <div class="sd-sim-desc" id="sdSimDesc">
      <strong>Efecto Pétalo (Parahidrofóbica):</strong> Gota esférica perlada anclada en micropapilas. Con gota de spray no desliza ni a 90°; prueba a aumentar el volumen con el cuentagotas.
    </div>
    <button type="button" class="sd-reset-btn" id="sdResetBtn">↺ Depositar gota nueva</button>
  </div>
</div>

<script>
(function() {
  const canvas = document.getElementById("sdSimCanvas");
  if (!canvas) return;
  const ctx = canvas.getContext("2d");

  const SURFACES = {
    petal: {
      name: "Pétalo (Rosa blanca)",
      leafColor: "#be185d",
      leafDark: "#831843",
      microType: "papillae",
      contactAngle: 132,
      critSpray: 95,     // No cae a 90° con spray
      critPipette: 72,   // Desliza ~72° con cuentagotas
      slideSpeed: 1.4,
      behavior: "pearl",
      desc: "<strong>Efecto Pétalo (Parahidrofóbica):</strong> Gota perlada casi esférica, pero fuertemente anclada. Con gota de spray resiste hasta 90° sin caer; cambia a <em>Cuentagotas</em> para vencer la adhesión."
    },
    lotus: {
      name: "Efecto Loto (Eucalipto)",
      leafColor: "#15803d",
      leafDark: "#14532d",
      microType: "pillars",
      contactAngle: 156,
      critSpray: 14,
      critPipette: 7,
      slideSpeed: 4.8,
      behavior: "roll",
      desc: "<strong>Efecto Loto (Superhidrofóbica):</strong> Gota muy esférica apoyada sobre micro-ceras. En cuanto inclinas ligeramente el móvil (7°–14°), rueda y rebota fuera de la hoja."
    },
    flat: {
      name: "Adherida achatada (Lirio)",
      leafColor: "#2e7d32",
      leafDark: "#1b5e20",
      microType: "smooth",
      contactAngle: 64,
      critSpray: 86,
      critPipette: 54,
      slideSpeed: 0.9,
      behavior: "flat",
      desc: "<strong>Adherida pero achatada (Hidrofílica con histéresis):</strong> Ángulo de contacto bajo (~65°), mayor huella sobre la hoja. Se deforma en lágrima y desliza lentamente a ángulos altos."
    },
    film: {
      name: "Film de agua (Musgo / humectable)",
      leafColor: "#4d7c0f",
      leafDark: "#365314",
      microType: "wet",
      contactAngle: 10,
      critSpray: 999,
      critPipette: 999,
      slideSpeed: 0.25,
      behavior: "film",
      desc: "<strong>Superhidrofílica (Film continuo):</strong> El agua moja por completo la superficie y se extiende en una lámina fina en lugar de formar gotas perladas."
    }
  };

  let state = {
    surface: "petal",
    volume: "spray",
    angle: 0,
    dropPos: 0,       // desplazamiento a lo largo de la hoja (-120 a +150 px)
    velocity: 0,
    bouncePhase: 0,
    sliding: false
  };

  const angleSlider = document.getElementById("sdAngleSlider");
  const angleVal = document.getElementById("sdAngleVal");
  const critBadge = document.getElementById("sdCritBadge");
  const simDesc = document.getElementById("sdSimDesc");
  const resetBtn = document.getElementById("sdResetBtn");

  function resizeCanvas() {
    const dpr = window.devicePixelRatio || 1;
    const rect = canvas.getBoundingClientRect();
    canvas.width = rect.width * dpr;
    canvas.height = rect.height * dpr;
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }
  window.addEventListener("resize", resizeCanvas);
  resizeCanvas();

  function getCritAngle() {
    const s = SURFACES[state.surface];
    return state.volume === "spray" ? s.critSpray : s.critPipette;
  }

  function updateUI() {
    const s = SURFACES[state.surface];
    const crit = getCritAngle();
    angleVal.textContent = state.angle + "°";
    simDesc.innerHTML = s.desc;

    if (s.behavior === "film") {
      critBadge.textContent = "Sin gota discreta (Film)";
      critBadge.style.background = "#e0f2fe";
      critBadge.style.color = "#0369a1";
    } else if (crit > 90) {
      critBadge.textContent = "Ángulo crítico: > 90° (No desliza)";
      critBadge.style.background = "#fce7f3";
      critBadge.style.color = "#9d174d";
    } else {
      critBadge.textContent = `Desliza a partir de ~${crit}°`;
      critBadge.style.background = crit < 20 ? "#fef3c7" : "#dcfce7";
      critBadge.style.color = crit < 20 ? "#92400e" : "#166534";
    }
  }

  function resetDrop() {
    state.dropPos = -20;
    state.velocity = 0;
    state.bouncePhase = 0;
    state.sliding = false;
  }

  document.querySelectorAll(".sd-tab").forEach(btn => {
    btn.addEventListener("click", () => {
      document.querySelectorAll(".sd-tab").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
      state.surface = btn.dataset.surface;
      resetDrop();
      updateUI();
    });
  });

  document.querySelectorAll(".sd-vol-btn").forEach(btn => {
    btn.addEventListener("click", () => {
      document.querySelectorAll(".sd-vol-btn").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
      state.volume = btn.dataset.vol;
      resetDrop();
      updateUI();
    });
  });

  angleSlider.addEventListener("input", () => {
    state.angle = parseInt(angleSlider.value, 10);
    if (state.angle === 0 && state.dropPos > 110) {
      resetDrop();
    }
    updateUI();
  });

  resetBtn.addEventListener("click", () => {
    state.angle = 0;
    angleSlider.value = 0;
    resetDrop();
    updateUI();
  });

  function drawDroplet(s, radAngle, crit) {
    const isPipette = state.volume === "pipette";
    const scale = isPipette ? 1.48 : 0.92;
    const x = state.dropPos;

    // Gradiente de agua realista
    const grad = ctx.createRadialGradient(x - 5 * scale, -18 * scale, 2, x, -10 * scale, 26 * scale);
    grad.addColorStop(0, "rgba(255, 255, 255, 0.92)");
    grad.addColorStop(0.35, "rgba(56, 189, 248, 0.78)");
    grad.addColorStop(1, "rgba(2, 132, 199, 0.92)");

    ctx.save();

    if (s.behavior === "film") {
      // Lámina extendida (film)
      const spread = isPipette ? 95 : 58;
      const thick = isPipette ? 4.5 : 2.8;
      const flowShift = Math.sin(radAngle) * 18;
      ctx.fillStyle = "rgba(14, 165, 233, 0.55)";
      ctx.beginPath();
      ctx.moveTo(-spread + flowShift, 0);
      ctx.quadraticCurveTo(flowShift, -thick * 1.8, spread + flowShift, 0);
      ctx.closePath();
      ctx.fill();
      ctx.restore();
      return;
    }

    // Deformación por gravedad antes de deslizar (histéresis)
    const tiltFactor = Math.min(state.angle / 90, 1);
    const lean = tiltFactor * (s.behavior === "flat" ? 11 : 6) * scale;
    const bounceY = (s.behavior === "roll" && state.sliding)
      ? -Math.abs(Math.sin(state.bouncePhase)) * 5
      : 0;

    ctx.translate(x, bounceY);
    ctx.fillStyle = grad;
    ctx.strokeStyle = "rgba(3, 105, 161, 0.5)";
    ctx.lineWidth = 1.2;

    ctx.beginPath();
    if (s.behavior === "flat") {
      // Gota achatada con gran huella de contacto
      const rx = 24 * scale;
      const ry = 11 * scale;
      ctx.moveTo(-rx, 0);
      ctx.bezierCurveTo(-rx + lean * 0.4, -ry * 1.4, rx * 0.6 + lean, -ry * 1.6, rx, 0);
      ctx.closePath();
    } else if (s.behavior === "pearl") {
      // Gota perlada (efecto pétalo): muy esférica pero anclada
      const r = 16 * scale;
      const baseHalf = 10 * scale;
      ctx.moveTo(-baseHalf, 0);
      ctx.bezierCurveTo(-r * 1.25 + lean * 0.3, -r * 0.9, -r * 0.8 + lean, -r * 2.05, lean * 0.8, -r * 2.05);
      ctx.bezierCurveTo(r * 0.9 + lean, -r * 2.05, r * 1.25 + lean * 0.6, -r * 0.9, baseHalf, 0);
      ctx.closePath();
    } else {
      // Efecto Loto: casi una esfera perfecta tangente a la superficie
      const r = 15 * scale;
      ctx.arc(lean * 0.4, -r + 1.2, r, 0, Math.PI * 2);
    }
    ctx.fill();
    ctx.stroke();

    // Brillo especular
    ctx.fillStyle = "rgba(255,255,255,0.75)";
    ctx.beginPath();
    ctx.ellipse(-4 * scale + lean * 0.4, (s.behavior === "flat" ? -6 : -16) * scale, 3.5 * scale, 1.8 * scale, -0.4, 0, Math.PI * 2);
    ctx.fill();

    ctx.restore();
  }

  function render() {
    const w = canvas.getBoundingClientRect().width;
    const h = canvas.getBoundingClientRect().height;
    ctx.clearRect(0, 0, w, h);

    const s = SURFACES[state.surface];
    const crit = getCritAngle();
    const rad = (state.angle * Math.PI) / 180;

    // Física simplificada del deslizamiento
    if (s.behavior !== "film" && state.angle >= crit) {
      state.sliding = true;
      const excess = Math.max(0.15, Math.sin(rad) - Math.sin((crit * Math.PI) / 180) + 0.15);
      state.velocity += excess * 0.18 * s.slideSpeed;
      state.velocity *= 0.94;
      state.dropPos += state.velocity;
      state.bouncePhase += 0.35;
      if (state.dropPos > 145) {
        // Reaparece arriba si sigue inclinada para ver el ciclo continuo
        state.dropPos = -110;
        state.velocity = 0.5;
      }
    } else {
      state.sliding = false;
      state.velocity = 0;
    }

    // Dibujar arco de referencia del ángulo en el fondo
    const pivotX = w * 0.24;
    const pivotY = h * 0.76;

    // Línea horizontal base (0°)
    ctx.save();
    ctx.strokeStyle = "#cbd5e1";
    ctx.setLineDash([5, 5]);
    ctx.lineWidth = 1.5;
    ctx.beginPath();
    ctx.moveTo(pivotX - 40, pivotY);
    ctx.lineTo(w - 30, pivotY);
    ctx.stroke();
    ctx.setLineDash([]);

    // Sector del ángulo actual
    if (state.angle > 0) {
      ctx.fillStyle = "rgba(27, 107, 74, 0.10)";
      ctx.beginPath();
      ctx.moveTo(pivotX, pivotY);
      ctx.arc(pivotX, pivotY, 68, -rad, 0);
      ctx.closePath();
      ctx.fill();

      ctx.strokeStyle = "#1b6b4a";
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.arc(pivotX, pivotY, 68, -rad, 0);
      ctx.stroke();

      ctx.fillStyle = "#1b6b4a";
      ctx.font = "bold 13px sans-serif";
      ctx.fillText(`${state.angle}°`, pivotX + 74, pivotY - 10);
    }
    ctx.restore();

    // Grupo rotado: Móvil + Nano-gel + Muestra vegetal + Gota
    ctx.save();
    ctx.translate(pivotX, pivotY);
    ctx.rotate(-rad);

    // 1. Cuerpo del smartphone
    const phoneLen = Math.min(w * 0.64, 340);
    ctx.fillStyle = "#1e293b";
    ctx.beginPath();
    ctx.roundRect(-20, 14, phoneLen, 16, 6);
    ctx.fill();

    // 2. Almohadilla de Nano-Gel
    ctx.fillStyle = "rgba(148, 163, 184, 0.55)";
    ctx.fillRect(30, 8, phoneLen - 80, 6);

    // 3. Muestra vegetal (hoja/pétalo)
    const leafStart = 35;
    const leafLen = phoneLen - 90;
    ctx.fillStyle = s.leafColor;
    ctx.fillRect(leafStart, 0, leafLen, 8);

    // Microestructura superficial ilustrativa (papilas / pilares / lisa)
    ctx.fillStyle = s.leafDark;
    if (s.microType === "papillae") {
      for (let mx = leafStart + 6; mx < leafStart + leafLen - 4; mx += 9) {
        ctx.beginPath();
        ctx.arc(mx, 0, 2.3, Math.PI, 0);
        ctx.fill();
      }
    } else if (s.microType === "pillars") {
      for (let mx = leafStart + 5; mx < leafStart + leafLen - 4; mx += 6) {
        ctx.fillRect(mx, -2.5, 1.8, 2.5);
      }
    }

    // 4. Posicionar origen de la gota en el centro de la hoja
    ctx.translate(leafStart + leafLen * 0.48, 0);
    drawDroplet(s, rad, crit);

    ctx.restore();

    // Etiqueta de estado superior derecha
    ctx.save();
    ctx.font = "bold 12px sans-serif";
    let statusText = "Estado: Gota en reposo (0°)";
    let statusColor = "#475569";
    if (s.behavior === "film") {
      statusText = "Estado: Mojado completo (Film continuo)";
      statusColor = "#0284c7";
    } else if (state.sliding) {
      statusText = s.behavior === "roll" ? "Estado: ¡Rodando / rebotando!" : "Estado: ¡Deslizando!";
      statusColor = "#b45309";
    } else if (state.angle > 0) {
      statusText = `Estado: Adherida a ${state.angle}° (sin deslizar)`;
      statusColor = "#166534";
    }
    ctx.fillStyle = statusColor;
    ctx.textAlign = "right";
    ctx.fillText(statusText, w - 16, 24);
    ctx.restore();

    requestAnimationFrame(render);
  }

  updateUI();
  render();
})();
</script>
<div style="display: flex; justify-content: center; margin-bottom: 20px;">
  <img src="/assets/img/ensenanza/erab479f0001.jpeg" alt="Ilustración de tricomas y adaptaciones" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); width: 100%; max-width: 600px;">
</div>

## 📢 Sube tu descubrimiento
¿Has encontrado una planta "sticky"? Abre **iNaturalist**, sube la foto de la planta, añade la ubicación y, en los comentarios o notas de tu observación, **escribe el ángulo máximo de inclinación que has medido y el volumen de gota necesario para deslizar** (o envíalo directamente desde el formulario de arriba indicando el ángulo en el campo de notas).

¡Tus datos ayudarán a diseñar los materiales captadores de agua del futuro!

## Preguntas frecuentes

Consulta la sección [Acerca del proyecto](/about/).
