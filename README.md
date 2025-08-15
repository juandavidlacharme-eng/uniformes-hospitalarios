<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Uniformes & Dotación Hospitalaria | Catálogo y Personalización</title>
  <meta name="description" content="Catálogo de uniformes y dotación hospitalaria con configurador interactivo de color, tallas y acabados. Cotiza por WhatsApp o correo sin backend." />
  <meta property="og:title" content="Uniformes & Dotación Hospitalaria" />
  <meta property="og:description" content="Explora el catálogo y personaliza colores, tallas y acabados. Arma tu cotización en minutos." />
  <meta property="og:type" content="website" />
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ctext y='0.9em' font-size='90'%3E%E2%9A%95%EF%B8%8F%3C/text%3E%3C/svg%3E" />

  <!-- 
  =====================================================
  UNIFORMES & DOTACIÓN HOSPITALARIA — index.html (archivo único)
  =====================================================
  Cómo usar este archivo (plataformas gratuitas):
  1) Local: guarda como "index.html" y ábrelo con doble clic en tu navegador.
  2) CodePen: crea un Pen y pega todo el contenido en la pestaña HTML.
  3) Netlify Drop: arrastra y suelta este archivo en https://app.netlify.com/drop para publicarlo.
  4) GitHub Pages: crea un repo con este index.html y habilita Pages.

  Dónde editar (marcas en el código):
  - // === CONTACTO & DATOS ===          (WhatsApp, correo, dirección)
  - // === AÑADIR / EDITAR PRODUCTOS === (catálogo JSON)
  - // === COLORES DISPONIBLES ===       (mapa de colores)
  - Busca también:  // TIP: ...          (consejos de edición)

  Imágenes de referencia (web):
  - Se usan URLs de Unsplash (placeholders). Reemplázalas por tus fotos propias cuando las tengas.
  - Todas las imágenes usan alt y loading="lazy" para accesibilidad y rendimiento.

  Accesibilidad y SEO:
  - Contraste AA, navegación por teclado, aria-* donde aplica, estructura semántica.
  - <title>, meta description y Open Graph incluidos.
  =====================================================
  -->

  <style>
    :root{
      --brand: #1067d0;          /* Azul profesional */
      --brand-2: #0aa2c0;        /* Cian de apoyo */
      --accent: #16a34a;         /* Verde éxito */
      --ink: #111827;            /* Texto principal */
      --muted: #6b7280;          /* Texto secundario */
      --bg: #f7fafc;             /* Fondo suave */
      --card: #ffffff;           /* Tarjetas */
      --ring: rgba(16,103,208,.15);
    }
    *{box-sizing:border-box}
    html,body{margin:0;padding:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Cantarell,Noto Sans,sans-serif;color:var(--ink);background:var(--bg);}    
    a{color:var(--brand)}
    img{max-width:100%;display:block}
    button{cursor:pointer}
    .container{width:min(1160px, 92%);margin-inline:auto}
    .btn{background:var(--brand);color:#fff;border:0;border-radius:14px;padding:.8rem 1.1rem;font-weight:600;box-shadow:0 6px 16px var(--ring);transition:.2s transform,.2s opacity}
    .btn:hover{transform:translateY(-1px);opacity:.95}
    .btn.secondary{background:#fff;color:var(--brand);border:2px solid var(--brand)}
    .btn.ghost{background:transparent;color:var(--brand);border:1px solid var(--brand)}

    /* Header */
    header{position:sticky;top:0;background:#fff;z-index:50;border-bottom:1px solid #eef2f7}
    .nav{display:flex;align-items:center;justify-content:space-between;padding:.8rem 0}
    .logo{display:flex;gap:.6rem;align-items:center;font-weight:800;color:var(--brand)}
    .logo-badge{width:36px;height:36px;border-radius:10px;background:linear-gradient(135deg,var(--brand),var(--brand-2));color:#fff;display:grid;place-items:center;font-weight:900}
    nav a{margin-left:1rem;color:#374151;text-decoration:none;font-weight:600}
    nav a:hover{color:var(--brand)}

    /* Hero */
    .hero{display:grid;grid-template-columns:1.1fr .9fr;gap:2rem;align-items:center;padding:2.5rem 0}
    .hero h1{font-size:clamp(1.8rem,3.5vw,2.8rem);margin:.2rem 0}
    .hero p{color:var(--muted);max-width:56ch}
    .hero .card{background:var(--card);border-radius:18px;padding:1.2rem;box-shadow:0 8px 28px rgba(0,0,0,.06)}

    /* Features */
    .features{display:grid;grid-template-columns:repeat(4,1fr);gap:1rem;margin:1rem 0}
    .feature{background:var(--card);border-radius:16px;padding:1rem;box-shadow:0 6px 16px rgba(0,0,0,.05)}
    .feature h3{margin:.4rem 0;font-size:1rem}
    .feature p{margin:0;color:var(--muted);font-size:.95rem}

    /* Filters & catalog */
    .filters{position:sticky;top:64px;background:#fff;border:1px solid #eef2f7;border-radius:14px;padding:1rem;margin:1.2rem 0;display:grid;grid-template-columns:1.2fr 1fr 1fr .8fr;gap:.8rem;box-shadow:0 6px 16px rgba(0,0,0,.04)}
    .filters label{display:block;font-weight:700;font-size:.85rem;margin-bottom:.2rem;color:#374151}
    .filters input,.filters select{width:100%;padding:.65rem .7rem;border:1px solid #e5e7eb;border-radius:10px;background:#fff}

    .grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1rem}
    .card{background:#fff;border:1px solid #eef2f7;border-radius:16px;overflow:hidden;display:flex;flex-direction:column}
    .card .media{position:relative;aspect-ratio:1/1;overflow:hidden;background:linear-gradient(180deg,#f0f7ff,#fff)}
    .card .media img{width:100%;height:100%;object-fit:cover}
    .tint{position:absolute;inset:0;mix-blend-mode:multiply;opacity:var(--tint-opacity,0);background:var(--tint-color,transparent);pointer-events:none;transition:.2s opacity,.2s background}
    .card .content{padding:1rem}
    .price{font-weight:800;color:#0b4f9c}
    .muted{color:var(--muted)}
    .swatches{display:flex;gap:.4rem;margin:.5rem 0}
    .swatch{width:18px;height:18px;border-radius:50%;border:1px solid #e5e7eb;box-shadow:0 1px 3px rgba(0,0,0,.05)}

    .card .actions{display:flex;gap:.5rem;margin-top:auto;padding:1rem;border-top:1px solid #f1f5f9}

    /* Quote drawer */
    .drawer{position:fixed;right:0;top:0;height:100dvh;width:min(380px,90%);background:#fff;border-left:1px solid #e5e7eb;transform:translateX(100%);transition:transform .25s ease;z-index:60;display:flex;flex-direction:column}
    .drawer.open{transform:none}
    .drawer header{display:flex;align-items:center;justify-content:space-between;padding:1rem;border-bottom:1px solid #eef2f7}
    .quote-items{flex:1;overflow:auto;padding:1rem;display:grid;gap:.8rem}
    .q-item{display:grid;grid-template-columns:56px 1fr auto;gap:.7rem;align-items:center;border:1px solid #eef2f7;border-radius:12px;padding:.6rem}
    .q-thumb{width:56px;height:56px;border-radius:10px;overflow:hidden;position:relative}
    .q-thumb img{width:100%;height:100%;object-fit:cover}
    .total{padding:1rem;border-top:1px solid #eef2f7}

    /* Modal */
    .overlay{position:fixed;inset:0;background:rgba(17,24,39,.35);backdrop-filter:blur(2px);opacity:0;pointer-events:none;transition:.2s opacity;z-index:70}
    .overlay.show{opacity:1;pointer-events:auto}
    .modal{position:fixed;inset:0;display:grid;place-items:center;z-index:71;pointer-events:none}
    .modal .panel{width:min(980px,94%);background:#fff;border-radius:18px;box-shadow:0 18px 60px rgba(0,0,0,.18);display:grid;grid-template-columns:1fr 1fr;gap:1rem;overflow:hidden;transform:translateY(10px);transition:.2s transform;pointer-events:auto}
    .modal.show .panel{transform:none}
    .panel .preview{position:relative;padding:1rem}
    .panel .preview .frame{position:relative;aspect-ratio:1/1;border-radius:14px;overflow:hidden;background:linear-gradient(180deg,#f0f7ff,#fff)}
    .panel .preview img{width:100%;height:100%;object-fit:cover}
    .panel .controls{padding:1rem 1.2rem}
    .panel h3{margin:.2rem 0}
    .row{display:flex;gap:.6rem;flex-wrap:wrap;margin:.6rem 0}
    .segmented{display:flex;border:1px solid #e5e7eb;border-radius:12px;overflow:hidden}
    .segmented button{padding:.5rem .8rem;border:0;background:#fff}
    .segmented button[aria-pressed="true"]{background:var(--brand);color:#fff}
    .qty{display:flex;align-items:center;border:1px solid #e5e7eb;border-radius:12px;overflow:hidden}
    .qty button{background:#fff;border:0;width:36px;height:36px}
    .qty input{width:54px;text-align:center;border:0}

    /* Sections */
    section{padding:2rem 0}
    section h2{font-size:1.4rem;margin-bottom:.6rem}

    /* Sizes table */
    table{width:100%;border-collapse:collapse;background:#fff;border:1px solid #eef2f7;border-radius:14px;overflow:hidden}
    th,td{padding:.7rem;border-bottom:1px solid #f3f4f6;text-align:left}
    th{background:#f8fafc;font-size:.9rem}

    /* Footer */
    footer{background:#0f172a;color:#e5e7eb;padding:2.2rem 0;margin-top:2rem}
    footer a{color:#93c5fd}

    /* Responsive */
    @media (max-width: 980px){
      .hero{grid-template-columns:1fr}
      .features{grid-template-columns:repeat(2,1fr)}
      .grid{grid-template-columns:repeat(2,1fr)}
      .filters{grid-template-columns:1fr 1fr}
      .modal .panel{grid-template-columns:1fr}
    }
    @media (max-width: 560px){
      .features{grid-template-columns:1fr}
      .grid{grid-template-columns:1fr}
    }
  </style>
</head>
<body>
  <a class="skip-link" href="#catalogo" style="position:absolute;left:-999px;top:auto;width:1px;height:1px;overflow:hidden;">Saltar al catálogo</a>

  <header>
    <div class="container nav" role="navigation" aria-label="Principal">
      <div class="logo" aria-label="SaludPro Uniformes">
        <div class="logo-badge" aria-hidden="true">U</div>
        <span>SaludPro Uniformes</span>
      </div>
      <nav>
        <a href="#catalogo">Catálogo</a>
        <a href="#personalizacion">Personalización</a>
        <a href="#tallas">Tallas</a>
        <a href="#contacto">Contacto</a>
        <button id="openDrawer" class="btn" aria-haspopup="dialog" aria-controls="drawer">Cotización</button>
      </nav>
    </div>
  </header>

  <main>
    <!-- HERO -->
    <section class="hero container">
      <div>
        <h1>Uniformes y dotación hospitalaria listos para <span style="color:var(--brand)">trabajar</span></h1>
        <p>Calidad antifluido, costuras reforzadas y bordado personalizado. Explora nuestro catálogo, cambia colores y tallas en vivo, y arma tu cotización en minutos.</p>
        <div class="row" style="margin-top:1rem">
          <a href="#catalogo" class="btn" aria-label="Ver catálogo">Ver catálogo</a>
          <button class="btn secondary" id="ctaConfig">Probar personalizador</button>
        </div>
        <div class="features" aria-label="Beneficios">
          <div class="feature"><strong>Antifluido</strong><p>Tejidos técnicos con acabado repelente.</p></div>
          <div class="feature"><strong>Confort</strong><p>Patrones unisex y tallas XS–XXL.</p></div>
          <div class="feature"><strong>Personalizado</strong><p>Bordado de nombres y logos.</p></div>
          <div class="feature"><strong>Entregas</strong><p>Producción ágil y entregas nacionales.</p></div>
        </div>
      </div>
      <div class="card" aria-hidden="true">
        <img src="https://source.unsplash.com/800x600/?medical,team&sig=101" alt="Equipo médico usando uniformes"/>
      </div>
    </section>

    <!-- FILTROS -->
    <section class="container" id="catalogo" aria-labelledby="ttl-catalogo">
      <h2 id="ttl-catalogo">Catálogo fotográfico</h2>
      <div class="filters" role="region" aria-label="Filtros del catálogo">
        <div>
          <label for="q">Búsqueda</label>
          <input id="q" type="search" placeholder="Buscar por nombre o etiqueta…" aria-label="Buscar productos"/>
        </div>
        <div>
          <label for="cat">Categoría</label>
          <select id="cat" aria-label="Filtrar por categoría"></select>
        </div>
        <div>
          <label for="size">Talla</label>
          <select id="size" aria-label="Filtrar por talla"></select>
        </div>
        <div style="align-self:end">
          <button id="clearFilters" class="btn ghost" aria-label="Limpiar filtros">Limpiar</button>
        </div>
      </div>

      <div class="grid" id="grid" aria-live="polite"></div>
    </section>

    <!-- PERSONALIZACIÓN (ancla) -->
    <section class="container" id="personalizacion" aria-labelledby="ttl-personalizacion">
      <h2 id="ttl-personalizacion">Personalización rápida</h2>
      <p class="muted">Haz clic en <strong>Personalizar</strong> dentro de cualquier producto del catálogo para abrir el configurador: cambia color, talla, vista frontal/trasera y añade a tu cotización.</p>
    </section>

    <!-- TALLAS -->
    <section class="container" id="tallas" aria-labelledby="ttl-tallas">
      <h2 id="ttl-tallas">Guía de tallas y cuidados</h2>
      <div class="card" style="padding:1rem">
        <table aria-describedby="ttl-tallas">
          <thead><tr><th>Talla</th><th>Hombros (cm)</th><th>Pecho (cm)</th><th>Cadera (cm)</th></tr></thead>
          <tbody>
            <tr><td>XS</td><td>38–40</td><td>82–86</td><td>84–88</td></tr>
            <tr><td>S</td><td>41–43</td><td>87–93</td><td>89–95</td></tr>
            <tr><td>M</td><td>44–46</td><td>94–100</td><td>96–102</td></tr>
            <tr><td>L</td><td>47–49</td><td>101–107</td><td>103–109</td></tr>
            <tr><td>XL</td><td>50–52</td><td>108–114</td><td>110–116</td></tr>
            <tr><td>XXL</td><td>53–55</td><td>115–121</td><td>117–123</td></tr>
          </tbody>
        </table>
        <p class="muted" style="margin-top:.8rem">TIP: Para un ajuste cómodo, compara tus medidas con una prenda similar. Lávalas con agua fría, ciclo suave; no usar blanqueador; secado a la sombra.</p>
      </div>
    </section>

    <!-- CONTACTO -->
    <section class="container" id="contacto" aria-labelledby="ttl-contacto">
      <h2 id="ttl-contacto">Contacto</h2>
      <div class="card" style="padding:1rem;display:grid;gap:.5rem">
        <p>¿Dudas o pedidos al por mayor? Escríbenos por WhatsApp o correo y te asesoramos.</p>
        <div class="row">
          <a id="whatsLink" class="btn" href="#">WhatsApp</a>
          <a id="mailLink" class="btn secondary" href="#">Correo</a>
        </div>
        <small class="muted">Atendemos clínicas, hospitales, laboratorios, empresas de aseo y servicios generales.</small>
      </div>
    </section>
  </main>

  <!-- DRAWER COTIZACIÓN -->
  <aside class="drawer" id="drawer" role="dialog" aria-label="Resumen de cotización">
    <header>
      <strong>Tu cotización</strong>
      <button id="closeDrawer" class="btn ghost">Cerrar</button>
    </header>
    <div class="quote-items" id="quoteItems"></div>
    <div class="total">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <div>
          <div class="muted">Total estimado</div>
          <div id="quoteTotal" class="price">$0</div>
        </div>
        <div class="row">
          <button class="btn" id="sendWA">Enviar WhatsApp</button>
          <button class="btn secondary" id="sendMail">Enviar correo</button>
        </div>
      </div>
    </div>
  </aside>

  <!-- MODAL CONFIGURADOR -->
  <div class="overlay" id="overlay"></div>
  <div class="modal" id="modal" role="dialog" aria-modal="true" aria-labelledby="cfgTitle">
    <div class="panel" role="document">
      <div class="preview">
        <div class="frame">
          <img id="cfgImg" alt="Previsualización de prenda" loading="lazy" />
          <div class="tint" id="cfgTint" style="--tint-opacity:.35"></div>
        </div>
      </div>
      <div class="controls">
        <h3 id="cfgTitle">Personalizar: <span id="cfgName"></span></h3>
        <div class="muted" id="cfgMeta"></div>
        <div class="row">
          <div>
            <label style="font-weight:700">Color</label>
            <div class="swatches" id="cfgSwatches" role="group" aria-label="Colores disponibles"></div>
          </div>
        </div>
        <div class="row">
          <div>
            <label style="font-weight:700">Talla</label>
            <div class="segmented" id="cfgSizes" role="group" aria-label="Tallas disponibles"></div>
          </div>
        </div>
        <div class="row">
          <div>
            <label style="font-weight:700">Vista</label>
            <div class="segmented" role="group" aria-label="Cambiar vista">
              <button id="btnFront" aria-pressed="true">Frontal</button>
              <button id="btnBack" aria-pressed="false">Trasera</button>
            </div>
          </div>
          <div>
            <label style="font-weight:700">Cantidad</label>
            <div class="qty" aria-label="Cantidad">
              <button id="qtyMinus" aria-label="Disminuir">−</button>
              <input id="qty" type="number" min="1" value="1" aria-label="Cantidad" />
              <button id="qtyPlus" aria-label="Aumentar">+</button>
            </div>
          </div>
        </div>
        <div class="row">
          <button class="btn" id="addQuote">Agregar a cotización</button>
          <button class="btn secondary" id="closeModal">Cancelar</button>
        </div>
        <p class="muted">Precio de referencia: <strong id="cfgPrice"></strong> (sin impuestos). *El precio final puede variar según bordado y cantidad.*</p>
      </div>
    </div>
  </div>

  <footer>
    <div class="container" style="display:grid;gap:.6rem">
      <strong>SaludPro Uniformes</strong>
      <div id="footerAddress">Cra. 00 #00-00, Ciudad. Horario: Lun–Vie 8:00–17:00</div>
      <div>WhatsApp: <a id="footerWA" href="#"></a> · Correo: <a id="footerMail" href="#"></a></div>
      <small>© <span id="year"></span> SaludPro Uniformes. Todos los derechos reservados. · <a href="#">Políticas</a></small>
    </div>
  </footer>

  <script>
    // =============================
    // === CONTACTO & DATOS ========
    // =============================
    const BUSINESS = {
      NAME: "SaludPro Uniformes",
      // TIP: Coloca tu número con código de país sin '+'. Ej: Colombia 57 + teléfono 3001234567 → "573001234567".
      WHATSAPP_NUMBER: "", // Ej: "573001234567". Si lo dejas vacío, se abrirá WhatsApp para elegir contacto.
      EMAIL_TO: "ventas@tudominio.com",
      ADDRESS: "Cra. 00 #00-00, Ciudad",
    };

    // Enlaces de contacto visibles en la sección Contacto y en el footer.
    function refreshContactLinks(){
      const whatsBase = BUSINESS.WHATSAPP_NUMBER ? `https://wa.me/${BUSINESS.WHATSAPP_NUMBER}` : `https://wa.me/`;
      document.getElementById('whatsLink').href = whatsBase;
      document.getElementById('mailLink').href = `mailto:${BUSINESS.EMAIL_TO}`;
      document.getElementById('footerWA').href = whatsBase;
      document.getElementById('footerMail').href = `mailto:${BUSINESS.EMAIL_TO}`;
      document.getElementById('footerWA').textContent = BUSINESS.WHATSAPP_NUMBER || "Abrir WhatsApp";
      document.getElementById('footerMail').textContent = BUSINESS.EMAIL_TO;
      document.getElementById('footerAddress').textContent = `${BUSINESS.ADDRESS}. Horario: Lun–Vie 8:00–17:00`;
      document.getElementById('year').textContent = new Date().getFullYear();
    }

    // =============================
    // === COLORES DISPONIBLES =====
    // =============================
    const COLOR_MAP = {
      blanco: "#ffffff",
      azul: "#2c7be5",
      verde: "#22c55e",
      gris: "#9ca3af",
      celeste: "#06b6d4",
      azul_marino: "#1e3a8a",
      vino: "#7c2d12",
      negro: "#111827",
    };

    // =============================
    // === AÑADIR / EDITAR PRODUCTOS ===
    // =============================
    // Estructura de producto:
    // { id, nombre, categoria, precio, colores:[...], tallas:[...], imagenes:{frontal, trasera}, etiquetas:[...] }
    const PRODUCTS = [
      { id: "P01", nombre: "Pijama Quirúrgica Clásica", categoria: "Pijamas quirúrgicas", precio: 95000,
        colores: ["blanco","azul","verde","gris"], tallas: ["XS","S","M","L","XL","XXL"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?scrubs,medical&sig=1", trasera: "https://source.unsplash.com/600x600/?scrubs,hospital&sig=101" },
        etiquetas: ["antifluido","unisex","quirófano"] },
      { id: "P02", nombre: "Bata de Laboratorio Premium", categoria: "Batas", precio: 129000,
        colores: ["blanco","gris","azul"], tallas: ["S","M","L","XL","XXL"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?lab,coat&sig=2", trasera: "https://source.unsplash.com/600x600/?doctor,labcoat&sig=102" },
        etiquetas: ["algodón","laboratorio"] },
      { id: "P03", nombre: "Chaqueta Clínica Ligera", categoria: "Chaquetas", precio: 115000,
        colores: ["gris","azul","celeste"], tallas: ["S","M","L","XL"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?medical,jacket&sig=3", trasera: "https://source.unsplash.com/600x600/?medical,uniform&sig=103" },
        etiquetas: ["ligera","bolsillos"] },
      { id: "P04", nombre: "Gorro Quirúrgico Antifluidos", categoria: "Gorros", precio: 28000,
        colores: ["azul","verde","vino","negro"], tallas: ["Única"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?surgical,cap&sig=4", trasera: "https://source.unsplash.com/600x600/?surgery,cap&sig=104" },
        etiquetas: ["quirófano","ajustable"] },
      { id: "P05", nombre: "Zuecos Sanitarios Comfort", categoria: "Calzado", precio: 89000,
        colores: ["blanco","azul_marino","negro"], tallas: ["36","37","38","39","40","41","42"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?medical,clogs&sig=5", trasera: "https://source.unsplash.com/600x600/?hospital,shoes&sig=105" },
        etiquetas: ["ergonómico","antideslizante"] },
      { id: "P06", nombre: "Pijama Quirúrgica Slim", categoria: "Pijamas quirúrgicas", precio: 102000,
        colores: ["azul_marino","celeste","gris"], tallas: ["XS","S","M","L","XL"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?nurse,uniform&sig=6", trasera: "https://source.unsplash.com/600x600/?nurse,scrubs&sig=106" },
        etiquetas: ["unisex","bolsillo","stretch"] },
      { id: "P07", nombre: "Bata Antifluido Pro", categoria: "Batas", precio: 138000,
        colores: ["blanco","azul","verde"], tallas: ["S","M","L","XL","XXL"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?doctor,coat&sig=7", trasera: "https://source.unsplash.com/600x600/?healthcare,uniform&sig=107" },
        etiquetas: ["antifluido","refuerzo"] },
      { id: "P08", nombre: "Chaqueta Impermeable Ligera", categoria: "Chaquetas", precio: 119000,
        colores: ["gris","negro","azul"], tallas: ["S","M","L","XL"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?medical,outerwear&sig=8", trasera: "https://source.unsplash.com/600x600/?clinic,uniform&sig=108" },
        etiquetas: ["impermeable","liviana"] },
      { id: "P09", nombre: "Pantalón Clínico Unisex", categoria: "Pantalones", precio: 69000,
        colores: ["azul","verde","gris"], tallas: ["XS","S","M","L","XL","XXL"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?medical,pants&sig=9", trasera: "https://source.unsplash.com/600x600/?scrubs,pants&sig=109" },
        etiquetas: ["corte recto","bolsillos"] },
      { id: "P10", nombre: "Camisa Clínica Antimicrobiana", categoria: "Camisas", precio: 78000,
        colores: ["blanco","azul","celeste","gris"], tallas: ["S","M","L","XL"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?medical,top&sig=10", trasera: "https://source.unsplash.com/600x600/?medical,scrubtop&sig=110" },
        etiquetas: ["antimicrobiano","respirable"] },
      { id: "P11", nombre: "Gorro Tipo Bandana", categoria: "Gorros", precio: 26000,
        colores: ["azul","verde","negro","gris"], tallas: ["Única"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?surgical,bandana&sig=11", trasera: "https://source.unsplash.com/600x600/?nurse,cap&sig=111" },
        etiquetas: ["ajuste","lavable"] },
      { id: "P12", nombre: "Pijama Quirúrgica Confort+", categoria: "Pijamas quirúrgicas", precio: 110000,
        colores: ["celeste","azul_marino","verde"], tallas: ["S","M","L","XL","XXL"],
        imagenes: { frontal: "https://source.unsplash.com/600x600/?doctor,uniform&sig=12", trasera: "https://source.unsplash.com/600x600/?clinic,scrubs&sig=112" },
        etiquetas: ["stretch","ligera"] },
    ];

    // =============================
    // === RENDER DEL CATÁLOGO =====
    // =============================
    const grid = document.getElementById('grid');
    const qInput = document.getElementById('q');
    const catSelect = document.getElementById('cat');
    const sizeSelect = document.getElementById('size');

    function formatMoney(n){
      return n.toLocaleString('es-CO',{ style:'currency', currency:'COP', maximumFractionDigits:0 });
    }

    function initFilters(){
      // Categorías únicas
      const cats = Array.from(new Set(PRODUCTS.map(p => p.categoria))).sort();
      catSelect.innerHTML = `<option value="">Todas</option>` + cats.map(c => `<option value="${c}">${c}</option>`).join('');
      // Tallas únicas
      const sizes = Array.from(new Set(PRODUCTS.flatMap(p => p.tallas))).sort((a,b)=>{
        const order = ["Única","XS","S","M","L","XL","XXL","36","37","38","39","40","41","42"]; return order.indexOf(a)-order.indexOf(b);
      });
      sizeSelect.innerHTML = `<option value="">Todas</option>` + sizes.map(s => `<option value="${s}">${s}</option>`).join('');
    }

    function productCard(p){
      const card = document.createElement('article');
      card.className = 'card';
      card.setAttribute('tabindex','0');
      card.innerHTML = `
        <div class="media" id="media-${p.id}">
          <img src="${p.imagenes.frontal}" alt="${p.nombre} - vista frontal" loading="lazy"/>
          <div class="tint" style="--tint-opacity:.28"></div>
        </div>
        <div class="content">
          <div class="muted" style="font-size:.85rem">${p.categoria}</div>
          <h3 style="margin:.2rem 0;font-size:1.05rem">${p.nombre}</h3>
          <div class="price">${formatMoney(p.precio)} <span class="muted" style="font-weight:400">(ref.)</span></div>
          <div class="swatches" aria-label="Colores disponibles">
            ${p.colores.map(c=>`<button class="swatch" title="${c}" style="background:${COLOR_MAP[c]||'#ddd'}" data-color="${c}" aria-label="Color ${c}"></button>`).join('')}
          </div>
          <div class="muted" style="font-size:.85rem">Tallas: ${p.tallas.join(', ')}</div>
        </div>
        <div class="actions">
          <button class="btn" data-action="config" data-id="${p.id}">Personalizar</button>
          <button class="btn secondary" data-action="quick" data-id="${p.id}">Agregar rápido</button>
        </div>
      `;

      // Interacción: swatches tintan la imagen en la tarjeta.
      const media = card.querySelector('.media');
      const tint = media.querySelector('.tint');
      card.querySelectorAll('.swatch').forEach(sw => {
        sw.addEventListener('click', () => {
          const hex = COLOR_MAP[sw.dataset.color] || '#ffffff';
          tint.style.setProperty('--tint-color', hex);
          tint.style.setProperty('--tint-opacity', .28);
        })
      });

      // Botones: abrir configurador o agregar rápido.
      card.querySelector('[data-action="config"]').addEventListener('click', ()=> openConfigurator(p.id));
      card.querySelector('[data-action="quick"]').addEventListener('click', ()=> addQuick(p.id));

      return card;
    }

    function applyFilters(){
      const q = qInput.value.trim().toLowerCase();
      const cat = catSelect.value;
      const size = sizeSelect.value;
      const filtered = PRODUCTS.filter(p => {
        const inCat = !cat || p.categoria === cat;
        const inSize = !size || p.tallas.includes(size);
        const inQ = !q || (p.nombre.toLowerCase().includes(q) || p.etiquetas.some(e=>e.toLowerCase().includes(q)));
        return inCat && inSize && inQ;
      });
      grid.innerHTML = '';
      if(!filtered.length){
        const div = document.createElement('div');
        div.className = 'card';
        div.style.padding = '1rem';
        div.innerHTML = '<p>No hay productos para los filtros seleccionados.</p>';
        grid.appendChild(div);
        return;
      }
      filtered.forEach(p => grid.appendChild(productCard(p)));
    }

    // =============================
    // === CONFIGURADOR ============
    // =============================
    const overlay = document.getElementById('overlay');
    const modal = document.getElementById('modal');
    const cfgImg = document.getElementById('cfgImg');
    const cfgTint = document.getElementById('cfgTint');
    const cfgTitle = document.getElementById('cfgTitle');
    const cfgName = document.getElementById('cfgName');
    const cfgMeta = document.getElementById('cfgMeta');
    const cfgSwatches = document.getElementById('cfgSwatches');
    const cfgSizes = document.getElementById('cfgSizes');
    const cfgPrice = document.getElementById('cfgPrice');
    const btnFront = document.getElementById('btnFront');
    const btnBack = document.getElementById('btnBack');
    const qtyInput = document.getElementById('qty');

    let currentProduct = null;
    let currentColor = null;
    let currentSize = null;
    let currentView = 'frontal';

    function openConfigurator(id){
      currentProduct = PRODUCTS.find(x => x.id === id);
      if(!currentProduct) return;
      currentColor = currentProduct.colores[0] || null;
      currentSize = currentProduct.tallas[0] || null;
      currentView = 'frontal';

      cfgName.textContent = currentProduct.nombre;
      cfgMeta.textContent = `${currentProduct.categoria} · Tallas: ${currentProduct.tallas.join(', ')}`;
      cfgImg.src = currentProduct.imagenes.frontal;
      cfgImg.alt = `${currentProduct.nombre} - vista frontal`;
      cfgPrice.textContent = formatMoney(currentProduct.precio);

      // Swatches
      cfgSwatches.innerHTML = '';
      currentProduct.colores.forEach(c => {
        const b = document.createElement('button');
        b.className = 'swatch';
        b.style.background = COLOR_MAP[c] || '#ddd';
        b.title = c; b.setAttribute('aria-label',`Color ${c}`);
        b.addEventListener('click', ()=> setColor(c));
        cfgSwatches.appendChild(b);
      });

      // Sizes
      cfgSizes.innerHTML = '';
      currentProduct.tallas.forEach((t, i) => {
        const b = document.createElement('button');
        b.textContent = t; b.setAttribute('aria-pressed', i===0 ? 'true':'false');
        b.addEventListener('click', ()=> setSize(t, b));
        cfgSizes.appendChild(b);
      });

      // Default color
      setColor(currentColor);
      // Reset qty
      qtyInput.value = 1;

      // Views
      btnFront.setAttribute('aria-pressed','true');
      btnBack.setAttribute('aria-pressed','false');
      cfgShow();
    }

    function setColor(c){
      currentColor = c;
      const hex = COLOR_MAP[c] || '#ffffff';
      cfgTint.style.setProperty('--tint-color', hex);
      cfgTint.style.setProperty('--tint-opacity', .35);
    }
    function setSize(t, btn){
      currentSize = t;
      // Toggle pressed
      cfgSizes.querySelectorAll('button').forEach(b=>b.setAttribute('aria-pressed','false'));
      btn.setAttribute('aria-pressed','true');
    }
    function toggleView(v){
      currentView = v;
      if(!currentProduct) return;
      cfgImg.src = v==='frontal'? currentProduct.imagenes.frontal : currentProduct.imagenes.trasera;
      cfgImg.alt = `${currentProduct.nombre} - vista ${v}`;
      btnFront.setAttribute('aria-pressed', v==='frontal'?'true':'false');
      btnBack.setAttribute('aria-pressed', v==='trasera'?'true':'false');
    }

    document.getElementById('btnFront').addEventListener('click', ()=> toggleView('frontal'));
    document.getElementById('btnBack').addEventListener('click', ()=> toggleView('trasera'));

    document.getElementById('qtyMinus').addEventListener('click', ()=> qtyInput.value = Math.max(1, (parseInt(qtyInput.value)||1)-1));
    document.getElementById('qtyPlus').addEventListener('click', ()=> qtyInput.value = (parseInt(qtyInput.value)||1)+1);

    function cfgShow(){ overlay.classList.add('show'); modal.classList.add('show'); }
    function cfgHide(){ overlay.classList.remove('show'); modal.classList.remove('show'); }
    document.getElementById('closeModal').addEventListener('click', cfgHide);
    overlay.addEventListener('click', cfgHide);

    // =============================
    // === COTIZACIÓN ==============
    // =============================
    const drawer = document.getElementById('drawer');
    const openDrawerBtn = document.getElementById('openDrawer');
    const closeDrawerBtn = document.getElementById('closeDrawer');
    const quoteItemsEl = document.getElementById('quoteItems');
    const quoteTotalEl = document.getElementById('quoteTotal');

    let QUOTE = [];

    function addCurrentToQuote(){
      if(!currentProduct) return;
      const item = {
        id: currentProduct.id,
        nombre: currentProduct.nombre,
        categoria: currentProduct.categoria,
        color: currentColor,
        talla: currentSize,
        precio: currentProduct.precio,
        cantidad: Math.max(1, parseInt(qtyInput.value)||1),
        thumb: currentProduct.imagenes.frontal,
      };
      QUOTE.push(item);
      renderQuote();
      cfgHide();
      drawerOpen();
    }

    function addQuick(id){
      const p = PRODUCTS.find(x=>x.id===id);
      if(!p) return;
      const item = {
        id: p.id, nombre: p.nombre, categoria: p.categoria,
        color: p.colores[0] || null, talla: p.tallas[0] || null,
        precio: p.precio, cantidad: 1, thumb: p.imagenes.frontal
      };
      QUOTE.push(item);
      renderQuote();
      drawerOpen();
    }

    function renderQuote(){
      quoteItemsEl.innerHTML = '';
      if(!QUOTE.length){
        quoteItemsEl.innerHTML = '<p class="muted">Aún no has agregado productos.</p>';
        quoteTotalEl.textContent = '$0';
        return;
      }
      let total = 0;
      QUOTE.forEach((it, idx)=>{
        total += (it.precio * it.cantidad);
        const el = document.createElement('div');
        el.className = 'q-item';
        el.innerHTML = `
          <div class="q-thumb"><img src="${it.thumb}" alt="${it.nombre}"/><div class="tint" style="--tint-color:${COLOR_MAP[it.color]||'#000'};--tint-opacity:.25"></div></div>
          <div>
            <div style="font-weight:700">${it.nombre}</div>
            <div class="muted" style="font-size:.9rem">${it.categoria} · ${it.talla||'—'} · ${it.color||'—'}</div>
            <div style="display:flex;gap:.4rem;align-items:center;margin-top:.3rem">
              <button aria-label="-" class="btn ghost" onclick="updateQty(${idx},-1)">−</button>
              <span aria-live="polite">${it.cantidad}</span>
              <button aria-label="+" class="btn ghost" onclick="updateQty(${idx},1)">+</button>
              <button class="btn secondary" onclick="removeItem(${idx})">Eliminar</button>
            </div>
          </div>
          <div style="text-align:right">
            <div class="price">${formatMoney(it.precio*it.cantidad)}</div>
            <div class="muted" style="font-size:.85rem">${formatMoney(it.precio)} c/u</div>
          </div>
        `;
        quoteItemsEl.appendChild(el);
      });
      quoteTotalEl.textContent = formatMoney(total);
    }

    function updateQty(i, delta){
      QUOTE[i].cantidad = Math.max(1, QUOTE[i].cantidad + delta);
      renderQuote();
    }

    function removeItem(i){
      QUOTE.splice(i,1);
      renderQuote();
    }

    function drawerOpen(){ drawer.classList.add('open'); }
    function drawerClose(){ drawer.classList.remove('open'); }
    openDrawerBtn.addEventListener('click', drawerOpen);
    closeDrawerBtn.addEventListener('click', drawerClose);

    document.getElementById('addQuote').addEventListener('click', addCurrentToQuote);

    // Enviar cotización por WhatsApp o correo.
    function buildQuoteText(){
      if(!QUOTE.length) return 'Hola, quiero una cotización.';
      const lines = QUOTE.map((it, i)=> `${i+1}. ${it.nombre} (${it.categoria}) - Talla: ${it.talla||'N/A'}, Color: ${it.color||'N/A'}, Cant: ${it.cantidad}`);
      const total = QUOTE.reduce((s,it)=> s+(it.precio*it.cantidad), 0);
      return `Hola, quisiera cotizar los siguientes productos:%0A%0A${lines.join('%0A')}
%0A%0ATotal estimado: ${encodeURIComponent(formatMoney(total))}%0A%0AGracias.`;
    }

    document.getElementById('sendWA').addEventListener('click', ()=>{
      const txt = buildQuoteText();
      const base = BUSINESS.WHATSAPP_NUMBER ? `https://wa.me/${BUSINESS.WHATSAPP_NUMBER}?text=${txt}` : `https://wa.me/?text=${txt}`;
      window.open(base, '_blank');
    });

    document.getElementById('sendMail').addEventListener('click', ()=>{
      const subject = encodeURIComponent('Solicitud de cotización – ' + BUSINESS.NAME);
      const body = buildQuoteText().replaceAll('%0A','%0D%0A');
      window.location.href = `mailto:${BUSINESS.EMAIL_TO}?subject=${subject}&body=${body}`;
    });

    // =============================
    // === EVENTOS & BOOT ==========
    // =============================
    document.getElementById('clearFilters').addEventListener('click', ()=>{ qInput.value=''; catSelect.value=''; sizeSelect.value=''; applyFilters(); });
    qInput.addEventListener('input', applyFilters);
    catSelect.addEventListener('change', applyFilters);
    sizeSelect.addEventListener('change', applyFilters);

    document.getElementById('ctaConfig').addEventListener('click', ()=>{
      // Abrimos el primer producto para demo
      openConfigurator(PRODUCTS[0].id);
    });

    // Init
    refreshContactLinks();
    initFilters();
    applyFilters();
  </script>
</body>
</html>
