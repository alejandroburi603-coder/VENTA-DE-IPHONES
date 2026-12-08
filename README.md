[irenew_apple_de_segunda_mano.html](https://github.com/user-attachments/files/36064215/irenew_apple_de_segunda_mano.html)
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>iRenew - Apple de Segunda Mano | iPhones Seminuevos con Garantía</title>

  <!-- Fuente Inter de Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              cyan: '#00A8C6',
              cyanHover: '#008FA8',
              cyanLight: '#67D5E8',
              cyanSoft: '#E6F8FB',
              slate: '#64748B',
              charcoal: '#18181B',
              green: '#16A34A',
              bg: '#F8FAFC',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Utilidades suaves para ocultar barras de desplazamiento en carruseles móviles */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    /* Animaciones suaves para modales y notificaciones */
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in {
      animation: fadeIn 0.25s ease-out forwards;
    }
  </style>
</head>
<body class="bg-brand-bg text-brand-charcoal font-sans antialiased pb-20 md:pb-0">

  <!-- ==================== 1. BARRA SUPERIOR INFORMATIVA (SOLO ESCRITORIO) ==================== -->
  <div class="hidden md:block bg-slate-100 border-b border-slate-200 text-xs text-slate-600 py-2">
    <div class="max-w-7xl mx-auto px-6 flex items-center justify-center gap-3 font-medium">
      <span>Envío gratis a todo el país</span>
      <span class="text-slate-300">·</span>
      <span>Garantía de 12 meses en todos los equipos</span>
      <span class="text-slate-300">·</span>
      <a href="https://wa.me/593999999999?text=Hola%20iRenew%2C%20necesito%20soporte%20con%20un%20iPhone" target="_blank" class="hover:text-brand-cyan transition-colors">
        Soporte WhatsApp: +593 99 999 9999
      </a>
    </div>
  </div>

  <!-- ==================== 2. HEADER ESCRITORIO (FIJO) ==================== -->
  <header class="hidden md:block sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
    <!-- Fila Principal -->
    <div class="max-w-7xl mx-auto px-6 h-16 flex items-center justify-between gap-6">
      <!-- Logo SVG iRenew + Píldora -->
      <a href="#inicio" onclick="resetFilters()" class="flex items-center gap-2.5 shrink-0 group">
        <div id="desktop-logo-icon" class="w-9 h-9"></div>
        <div class="flex items-center gap-2.5">
          <span class="text-2xl font-extrabold tracking-tight leading-none">
            <span class="text-brand-cyan">i</span><span class="text-brand-charcoal">Renew</span>
          </span>
          <span class="text-[11px] font-medium text-slate-500 bg-slate-100 border border-slate-200 px-2.5 py-0.5 rounded-full">
            Apple de Segunda Mano
          </span>
        </div>
      </a>

      <!-- Buscador en vivo -->
      <div class="flex-1 max-w-xl relative">
        <svg class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/>
        </svg>
        <input
          id="desktop-search"
          type="text"
          placeholder="Buscar modelo, capacidad, color o estado (ej. iPhone 14 Pro)..."
          class="w-full bg-slate-50 border border-slate-200 rounded-xl pl-10 pr-4 py-2 text-sm text-slate-800 placeholder-slate-400 focus:outline-none focus:bg-white focus:border-brand-cyan focus:ring-2 focus:ring-brand-cyan/20 transition-all"
        >
      </div>

      <!-- Acciones de Usuario -->
      <div class="flex items-center gap-4 shrink-0 text-sm font-medium text-slate-700">
        <button onclick="toggleFavoritesFilter()" id="desktop-fav-btn" class="flex items-center gap-1.5 hover:text-brand-cyan transition-colors px-2 py-1.5 rounded-lg">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"/>
          </svg>
          <span>Favoritos (<span class="fav-count">0</span>)</span>
        </button>

        <button onclick="openCartDrawer()" class="flex items-center gap-1.5 hover:text-brand-cyan transition-colors px-2 py-1.5 rounded-lg">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <circle cx="8" cy="21" r="1"/><circle cx="19" cy="21" r="1"/><path d="M2.05 2.05h2l2.66 12.42a2 2 0 0 0 2 1.58h9.78a2 2 0 0 0 1.95-1.57l1.65-7.43H5.12"/>
          </svg>
          <span>Carrito (<span class="cart-count">0</span>)</span>
        </button>

        <button onclick="openLoginModal()" class="flex items-center gap-1.5 hover:text-brand-cyan transition-colors px-2 py-1.5 rounded-lg">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/>
          </svg>
          <span id="desktop-user-label">Iniciar sesión</span>
        </button>
      </div>
    </div>

    <!-- Barra de Navegación Secundaria -->
    <div class="border-t border-slate-100 bg-white">
      <div class="max-w-7xl mx-auto px-6 h-12 flex items-center justify-between text-sm">
        <nav class="flex items-center gap-7 font-medium text-slate-600">
          <a href="#catalogo" class="hover:text-brand-cyan transition-colors">Comprar iPhone</a>
          <button onclick="openTradeInModal()" class="hover:text-brand-cyan transition-colors">Vender mi iPhone</button>
          <a href="#garantia" class="hover:text-brand-cyan transition-colors">Garantía &amp; Calidad</a>
          <a href="#garantia" class="hover:text-brand-cyan transition-colors">¿Cómo funciona?</a>
          <a href="#footer" class="hover:text-brand-cyan transition-colors">Sobre nosotros</a>
        </nav>
        <button onclick="openTradeInModal()" class="bg-brand-cyan hover:bg-brand-cyanHover text-white font-semibold px-4 py-1.5 rounded-lg text-xs shadow-sm transition-colors">
          Vender mi iPhone
        </button>
      </div>
    </div>
  </header>

  <!-- ==================== 3. HEADER MÓVIL (< 768px) FIEL AL MOCKUP ==================== -->
  <header class="md:hidden sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100 px-4 pt-3 pb-3">
    <div class="flex items-center justify-between mb-3">
      <!-- Logo Móvil -->
      <a href="#inicio" onclick="resetFilters()" class="flex items-center gap-2">
        <div id="mobile-logo-icon" class="w-8 h-8"></div>
        <div>
          <div class="text-xl font-extrabold tracking-tight leading-none">
            <span class="text-brand-cyan">i</span><span class="text-brand-charcoal">Renew</span>
          </div>
          <p class="text-[11px] text-slate-500 font-medium leading-tight">iRenew - Apple de Segunda Mano</p>
        </div>
      </a>

      <!-- Notificaciones y Perfil -->
      <div class="flex items-center gap-2">
        <button onclick="showToast('Tienes 12 meses de garantía y envío gratis activo hoy 🎉')" aria-label="Notificaciones" class="relative w-10 h-10 rounded-xl border border-slate-200 bg-white flex items-center justify-center text-slate-700 active:scale-95 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"/><path d="M10.3 21a1.94 1.94 0 0 0 3.4 0"/>
          </svg>
          <span class="w-2 h-2 bg-brand-cyan rounded-full absolute top-2.5 right-2.5"></span>
        </button>
        <button onclick="openLoginModal()" aria-label="Mi cuenta" class="w-10 h-10 rounded-xl border border-slate-200 bg-white flex items-center justify-center text-slate-700 active:scale-95 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <circle cx="12" cy="8" r="4"/><path d="M20 21a8 8 0 0 0-16 0"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- Barra de búsqueda móvil redondeada -->
    <div class="relative">
      <svg class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/>
      </svg>
      <input
        id="mobile-search"
        type="text"
        placeholder="Buscar iPhone (modelo, capacidad...)"
        class="w-full bg-slate-50 border border-slate-200 rounded-xl pl-10 pr-4 py-2.5 text-sm text-slate-800 placeholder-slate-400 focus:outline-none focus:bg-white focus:border-brand-cyan focus:ring-2 focus:ring-brand-cyan/20 transition"
      >
    </div>
  </header>

  <!-- ==================== CONTENIDO PRINCIPAL ==================== -->
  <main id="inicio" class="max-w-7xl mx-auto px-4 md:px-6">

    <!-- ===== BANNER PROMOCIONAL MÓVIL DESCARTABLE (< 768px) ===== -->
    <section id="mobile-promo-banner" class="md:hidden mt-4">
      <div class="relative overflow-hidden rounded-2xl bg-gradient-to-r from-brand-cyanSoft to-sky-50 border border-cyan-100 p-4 flex items-center justify-between gap-3">
        <button onclick="document.getElementById('mobile-promo-banner').remove()" aria-label="Cerrar banner" class="absolute top-2.5 right-2.5 text-slate-400 hover:text-slate-600 p-1">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M18 6 6 18M6 6l12 12"/></svg>
        </button>
        <div class="z-10 max-w-[62%]">
          <h2 class="text-base font-bold text-brand-charcoal leading-snug">iPhones Seminuevos con Garantía</h2>
          <p class="text-xs text-slate-600 mt-1">Hasta 40% más económicos</p>
          <span class="inline-block mt-2.5 text-[11px] font-semibold text-brand-cyanHover bg-white/90 border border-cyan-200 px-2.5 py-1 rounded-full">
            Revisión en 40 puntos
          </span>
        </div>
        <div id="mobile-banner-phone" class="w-24 h-24 shrink-0 flex items-center justify-center"></div>
      </div>
    </section>

    <!-- ===== CARRUSEL DE CATEGORÍAS MÓVIL (< 768px) ===== -->
    <section class="md:hidden mt-4">
      <div id="mobile-categories" class="flex items-start gap-3 overflow-x-auto no-scrollbar pb-2">
        <!-- Generado dinámicamente por JS -->
      </div>
    </section>

    <!-- ===== HERO ESCRITORIO (>= 768px) ===== -->
    <section class="hidden md:grid md:grid-cols-12 items-center gap-8 py-12 lg:py-16">
      <!-- Columna Izquierda -->
      <div class="md:col-span-6 space-y-5">
        <h1 class="text-4xl lg:text-5xl font-extrabold text-brand-charcoal tracking-tight leading-[1.12]">
          Tu próximo iPhone, como nuevo y con garantía.
        </h1>
        <p class="text-base lg:text-lg text-slate-600 leading-relaxed max-w-xl">
          Hasta 40% más económico. 100% verificado por técnicos certificados, 12 meses de garantía y batería asegurada.
        </p>

        <!-- Botones CTA -->
        <div class="flex flex-wrap items-center gap-3 pt-1">
          <a href="#catalogo" class="bg-brand-cyan hover:bg-brand-cyanHover text-white font-semibold px-6 py-3 rounded-xl shadow-sm transition-all">
            Ver iPhones disponibles
          </a>
          <button onclick="openTradeInModal()" class="bg-white hover:bg-slate-50 text-brand-charcoal font-semibold px-6 py-3 rounded-xl border border-slate-300 shadow-sm transition-all">
            Cotizar mi iPhone para vender
          </button>
        </div>

        <!-- Valoración Trustpilot -->
        <div class="flex items-center gap-2.5 pt-2">
          <div class="flex items-center gap-1 font-bold text-slate-800 text-sm">
            <svg class="w-5 h-5 text-brand-green fill-current" viewBox="0 0 24 24"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
            <span>Trustpilot</span>
          </div>
          <div class="flex items-center gap-0.5">
            <span class="w-5 h-5 bg-brand-green text-white text-xs flex items-center justify-center rounded-sm">★</span>
            <span class="w-5 h-5 bg-brand-green text-white text-xs flex items-center justify-center rounded-sm">★</span>
            <span class="w-5 h-5 bg-brand-green text-white text-xs flex items-center justify-center rounded-sm">★</span>
            <span class="w-5 h-5 bg-brand-green text-white text-xs flex items-center justify-center rounded-sm">★</span>
            <span class="w-5 h-5 bg-brand-green text-white text-xs flex items-center justify-center rounded-sm">★</span>
          </div>
          <span class="text-sm font-bold text-slate-800">4.9/5</span>
        </div>
      </div>

      <!-- Columna Derecha: Composición SVG de 3 iPhones -->
      <div class="md:col-span-6 relative flex items-center justify-center">
        <!-- Etiqueta flotante superior -->
        <div class="absolute -top-3 right-4 z-20 bg-white border border-slate-200 shadow-md px-3.5 py-1.5 rounded-full text-xs font-semibold text-slate-700 flex items-center gap-1.5">
          <span class="w-2 h-2 rounded-full bg-brand-green"></span>
          Grado A+ Como Nuevo
        </div>

        <!-- Contenedor de los 3 iPhones SVG -->
        <div id="hero-phones-showcase" class="flex items-end justify-center gap-4 lg:gap-6 py-4">
          <!-- Renderizado vía JS con SVG detallados -->
        </div>

        <!-- Etiqueta flotante inferior -->
        <div class="absolute -bottom-2 left-8 z-20 bg-white border border-slate-200 shadow-md px-3.5 py-1.5 rounded-full text-xs font-bold text-brand-charcoal">
          Desde <span class="text-brand-cyan">$249</span>
        </div>
      </div>
    </section>

    <!-- ===== FILTROS POR CATEGORÍA ESCRITORIO (>= 768px) ===== -->
    <section id="catalogo" class="hidden md:flex items-center justify-center flex-wrap gap-2.5 py-5 border-y border-slate-200/80 mb-8">
      <div id="desktop-categories" class="flex items-center justify-center flex-wrap gap-2.5">
        <!-- Generado dinámicamente por JS -->
      </div>
    </section>

    <!-- ===== SECCIÓN OFERTAS DESTACADAS ===== -->
    <section class="mt-5 md:mt-0">
      <div class="flex items-center justify-between mb-4 md:mb-6">
        <div class="flex items-center gap-3">
          <h2 class="text-lg md:text-2xl font-bold text-brand-charcoal">Ofertas Destacadas</h2>
          <span id="active-filter-badge" class="hidden text-xs font-semibold bg-brand-cyanSoft text-brand-cyanHover px-2.5 py-1 rounded-full"></span>
        </div>
        <button onclick="resetFilters()" class="text-xs md:text-sm font-semibold text-brand-cyan hover:text-brand-cyanHover transition-colors">
          Ver todos
        </button>
      </div>

      <!-- Cuadrícula adaptable: 2 cols en móvil/tablet, 4 cols en escritorio -->
      <div id="products-grid" class="grid grid-cols-2 lg:grid-cols-4 gap-3.5 md:gap-5">
        <!-- Tarjetas generadas por JS -->
      </div>

      <!-- Estado vacío de búsqueda -->
      <div id="empty-state" class="hidden text-center py-14 bg-white rounded-2xl border border-slate-200 mt-4">
        <p class="text-slate-500 font-medium mb-3">No encontramos iPhones que coincidan con tu búsqueda.</p>
        <button onclick="resetFilters()" class="bg-brand-cyan text-white text-sm font-semibold px-5 py-2.5 rounded-xl hover:bg-brand-cyanHover transition">
          Mostrar todos los iPhones
        </button>
      </div>
    </section>

    <!-- ===== FRANJA DE CONFIANZA (4 ÍCONOS EN CIAN) ===== -->
    <section id="garantia" class="mt-10 md:mt-14 py-8 border-t border-slate-200">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-5 md:gap-6">
        <div class="flex items-start gap-3 bg-white md:bg-transparent p-4 md:p-0 rounded-2xl border border-slate-200 md:border-none">
          <div class="w-10 h-10 rounded-xl bg-brand-cyanSoft text-brand-cyan flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></svg>
          </div>
          <div>
            <h3 class="text-sm font-bold text-brand-charcoal">Revisión en 40 Puntos</h3>
            <p class="text-xs text-slate-500 mt-0.5">Técnicos expertos certificados</p>
          </div>
        </div>

        <div class="flex items-start gap-3 bg-white md:bg-transparent p-4 md:p-0 rounded-2xl border border-slate-200 md:border-none">
          <div class="w-10 h-10 rounded-xl bg-brand-cyanSoft text-brand-cyan flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/><path d="m9 12 2 2 4-4"/></svg>
          </div>
          <div>
            <h3 class="text-sm font-bold text-brand-charcoal">12 Meses de Garantía</h3>
            <p class="text-xs text-slate-500 mt-0.5">Compra sin preocupaciones</p>
          </div>
        </div>

        <div class="flex items-start gap-3 bg-white md:bg-transparent p-4 md:p-0 rounded-2xl border border-slate-200 md:border-none">
          <div class="w-10 h-10 rounded-xl bg-brand-cyanSoft text-brand-cyan flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M5 18H3c-.6 0-1-.4-1-1V7c0-.6.4-1 1-1h10c.6 0 1 .4 1 1v11"/><path d="M14 9h4l4 4v4c0 .6-.4 1-1 1h-2"/><circle cx="7" cy="18" r="2"/><circle cx="17" cy="18" r="2"/></svg>
          </div>
          <div>
            <h3 class="text-sm font-bold text-brand-charcoal">Envío Gratis 24/48h</h3>
            <p class="text-xs text-slate-500 mt-0.5">Rápido y 100% asegurado</p>
          </div>
        </div>

        <div class="flex items-start gap-3 bg-white md:bg-transparent p-4 md:p-0 rounded-2xl border border-slate-200 md:border-none">
          <div class="w-10 h-10 rounded-xl bg-brand-cyanSoft text-brand-cyan flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/></svg>
          </div>
          <div>
            <h3 class="text-sm font-bold text-brand-charcoal">14 Días de Devolución</h3>
            <p class="text-xs text-slate-500 mt-0.5">Si no te convence, te devolvemos tu dinero</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ===== BANNER INFERIOR TRADE-IN ===== -->
    <section class="mt-6 mb-12">
      <div class="bg-white border border-slate-200 rounded-2xl p-5 md:p-7 shadow-sm flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
        <div class="text-sm md:text-base text-slate-700">
          <strong class="text-brand-charcoal font-bold">¿Quieres vender tu iPhone actual?</strong>
          <span> Cotízalo en línea en 2 minutos y recibe tu pago inmediato.</span>
        </div>
        <button onclick="openTradeInModal()" class="w-full md:w-auto bg-brand-cyan hover:bg-brand-cyanHover text-white font-semibold px-6 py-3 rounded-xl text-sm shadow-sm transition-colors shrink-0">
          Vender mi iPhone hoy
        </button>
      </div>
    </section>
  </main>

  <!-- ==================== FOOTER ==================== -->
  <footer id="footer" class="bg-white border-t border-slate-200 pt-10 pb-8">
    <div class="max-w-7xl mx-auto px-4 md:px-6">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-8 border-b border-slate-100">
        <div class="md:col-span-2 space-y-3">
          <div class="flex items-center gap-2.5">
            <div id="footer-logo-icon" class="w-9 h-9"></div>
            <div>
              <div class="text-xl font-extrabold tracking-tight leading-none">
                <span class="text-brand-cyan">i</span><span class="text-brand-charcoal">Renew</span>
              </div>
              <p class="text-[10px] tracking-[0.14em] uppercase font-semibold text-slate-500 mt-0.5">APPLE DE SEGUNDA MANO</p>
            </div>
          </div>
          <p class="text-sm text-slate-500 max-w-md">
            Especialistas en iPhones seminuevos certificados. Cada equipo pasa por 40 pruebas técnicas rigurosas para ofrecerte tecnología Apple con garantía real.
          </p>
        </div>

        <div>
          <h4 class="text-sm font-bold text-brand-charcoal mb-3">Enlaces rápidos</h4>
          <ul class="space-y-2 text-sm text-slate-500">
            <li><a href="#catalogo" class="hover:text-brand-cyan transition">Catálogo de iPhones</a></li>
            <li><button onclick="openTradeInModal()" class="hover:text-brand-cyan transition">Cotizar mi iPhone</button></li>
            <li><a href="#garantia" class="hover:text-brand-cyan transition">Garantía de 12 meses</a></li>
            <li><button onclick="openCartDrawer()" class="hover:text-brand-cyan transition">Mi Carrito</button></li>
          </ul>
        </div>

        <div>
          <h4 class="text-sm font-bold text-brand-charcoal mb-3">Atención directa</h4>
          <p class="text-sm text-slate-500 mb-3">¿Dudas sobre un modelo o batería? Escríbenos ahora.</p>
          <a href="https://wa.me/593999999999?text=Hola%20iRenew%2C%20quisiera%20informaci%C3%B3n%20sobre%20sus%20iPhones%20disponibles." target="_blank" class="inline-flex items-center gap-2 bg-brand-green hover:bg-green-700 text-white text-sm font-semibold px-4 py-2.5 rounded-xl transition shadow-sm">
            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M12.03 2C6.5 2 2 6.48 2 12c0 1.96.56 3.78 1.54 5.33L2 22l4.82-1.5A9.96 9.96 0 0 0 12.03 22C17.55 22 22 17.52 22 12S17.55 2 12.03 2zm5.82 14.12c-.24.68-1.42 1.3-1.97 1.38-.52.08-1.18.11-1.9-.12-.44-.14-1-.33-1.72-.64-3.03-1.31-5-4.38-5.15-4.58-.15-.2-1.23-1.64-1.23-3.13 0-1.49.78-2.22 1.06-2.52.28-.3.61-.38.81-.38.2 0 .41 0 .59.01.19.01.44-.07.69.53.25.61.86 2.1.93 2.25.08.15.13.33.03.53-.1.2-.15.33-.3.51-.15.18-.32.4-.45.53-.15.15-.31.32-.13.62.18.3.79 1.3 1.7 2.11 1.17 1.04 2.16 1.37 2.46 1.52.3.15.48.13.66-.08.18-.2.76-.88.96-1.19.2-.3.41-.25.69-.15.28.1 1.77.84 2.07.99.3.15.5.23.58.35.07.13.07.73-.17 1.41z"/></svg>
            Hablar por WhatsApp
          </a>
        </div>
      </div>
      <div class="pt-6 text-center text-xs text-slate-400">
        © 2026 iRenew - Apple de Segunda Mano. Todos los derechos reservados.
      </div>
    </div>
  </footer>

  <!-- ==================== 4. BARRA DE NAVEGACIÓN INFERIOR MÓVIL (< 768px) ==================== -->
  <nav class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 px-2 py-1.5 shadow-[0_-4px_12px_rgba(0,0,0,0.04)]">
    <div class="grid grid-cols-5 items-center text-[11px] font-medium text-slate-500">
      <button onclick="resetFilters(); window.scrollTo({top:0, behavior:'smooth'})" class="flex flex-col items-center gap-0.5 py-1 text-brand-charcoal">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="m3 9 9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>
        <span>Inicio</span>
      </button>

      <button onclick="document.getElementById('mobile-search').focus(); window.scrollTo({top:0, behavior:'smooth'})" class="flex flex-col items-center gap-0.5 py-1 hover:text-brand-cyan">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>
        <span>Buscar</span>
      </button>

      <!-- Botón Central Vender destacado -->
      <button onclick="openTradeInModal()" class="flex flex-col items-center gap-0.5 -mt-3">
        <span class="w-11 h-11 rounded-full bg-brand-cyan text-white flex items-center justify-center shadow-md shadow-cyan-500/30 active:scale-95 transition">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path d="M12 5v14M5 12h14"/></svg>
        </span>
        <span class="text-brand-cyan font-semibold">Vender</span>
      </button>

      <button onclick="toggleFavoritesFilter()" class="relative flex flex-col items-center gap-0.5 py-1 hover:text-brand-cyan">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"/></svg>
        <span>Favoritos</span>
        <span class="fav-count absolute top-0.5 right-4 bg-brand-cyan text-white text-[9px] font-bold px-1.5 rounded-full">0</span>
      </button>

      <button onclick="openCartDrawer()" class="relative flex flex-col items-center gap-0.5 py-1 hover:text-brand-cyan">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="8" cy="21" r="1"/><circle cx="19" cy="21" r="1"/><path d="M2.05 2.05h2l2.66 12.42a2 2 0 0 0 2 1.58h9.78a2 2 0 0 0 1.95-1.57l1.65-7.43H5.12"/></svg>
        <span>Carrito</span>
        <span class="cart-count absolute top-0.5 right-4 bg-brand-charcoal text-white text-[9px] font-bold px-1.5 rounded-full">0</span>
      </button>
    </div>
  </nav>

  <!-- ==================== 5. MODAL DE DETALLE DEL PRODUCTO ==================== -->
  <div id="product-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-end md:items-center justify-center p-0 md:p-4">
    <div class="bg-white w-full md:max-w-lg max-h-[95vh] rounded-t-3xl md:rounded-3xl shadow-2xl flex flex-col overflow-hidden animate-fade-in">
      <!-- Barra superior del modal -->
      <div class="flex items-center justify-between px-4 py-3.5 border-b border-slate-100 shrink-0">
        <button onclick="closeProductModal()" aria-label="Volver" class="w-10 h-10 rounded-xl border border-slate-200 flex items-center justify-center text-slate-700 hover:bg-slate-50">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="m15 18-6-6 6-6"/></svg>
        </button>
        <div class="flex items-center gap-2">
          <button onclick="shareCurrentProduct()" aria-label="Compartir" class="w-10 h-10 rounded-xl border border-slate-200 flex items-center justify-center text-slate-700 hover:bg-slate-50">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>
          </button>
          <button id="modal-fav-btn" onclick="toggleCurrentProductFav()" aria-label="Favorito" class="w-10 h-10 rounded-xl border border-slate-200 flex items-center justify-center text-slate-700 hover:bg-slate-50">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"/></svg>
          </button>
        </div>
      </div>

      <!-- Cuerpo desplazable -->
      <div id="product-modal-body" class="overflow-y-auto p-5 space-y-4">
        <!-- Contenido dinámico -->
      </div>

      <!-- Botones fijos inferiores -->
      <div class="p-4 border-t border-slate-100 bg-white grid grid-cols-2 gap-3 shrink-0">
        <button id="modal-buy-now" class="bg-brand-cyan hover:bg-brand-cyanHover text-white font-semibold py-3 rounded-xl text-sm shadow-sm transition">
          Comprar ahora
        </button>
        <button id="modal-add-cart" class="bg-white hover:bg-slate-50 text-brand-charcoal font-semibold py-3 rounded-xl text-sm border border-slate-300 transition">
          Añadir al carrito
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== 6. PANEL LATERAL DEL CARRITO ==================== -->
  <div id="cart-drawer" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex justify-end">
    <div class="bg-white w-full max-w-md h-full shadow-2xl flex flex-col animate-fade-in">
      <div class="p-5 border-b border-slate-200 flex items-center justify-between">
        <h3 class="text-lg font-bold text-brand-charcoal">Tu Carrito (<span class="cart-count">0</span>)</h3>
        <button onclick="closeCartDrawer()" class="p-2 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M18 6 6 18M6 6l12 12"/></svg>
        </button>
      </div>

      <div id="cart-items-list" class="flex-1 overflow-y-auto p-5 space-y-3">
        <!-- Items del carrito -->
      </div>

      <div class="p-5 border-t border-slate-200 bg-slate-50 space-y-3">
        <div class="flex items-center justify-between text-base font-bold text-brand-charcoal">
          <span>Total estimado</span>
          <span id="cart-total">$0</span>
        </div>
        <p class="text-xs text-slate-500">Envío gratis asegurado y 12 meses de garantía incluidos.</p>
        <button onclick="checkoutWhatsApp()" class="w-full bg-brand-green hover:bg-green-700 text-white font-semibold py-3 rounded-xl text-sm shadow-sm transition flex items-center justify-center gap-2">
          Finalizar pedido por WhatsApp
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== 7. MODAL COTIZADOR "VENDER MI IPHONE" ==================== -->
  <div id="tradein-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-md rounded-3xl shadow-2xl overflow-hidden animate-fade-in">
      <div class="p-5 border-b border-slate-100 flex items-center justify-between">
        <div>
          <h3 class="text-lg font-bold text-brand-charcoal">Cotizar mi iPhone</h3>
          <p class="text-xs text-slate-500">Recibe una oferta instantánea en segundos</p>
        </div>
        <button onclick="closeTradeInModal()" class="p-2 rounded-lg text-slate-400 hover:text-slate-700">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M18 6 6 18M6 6l12 12"/></svg>
        </button>
      </div>

      <div class="p-5 space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1.5">Modelo de tu iPhone</label>
          <select id="ti-model" onchange="calculateTradeIn()" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-brand-cyan">
            <option value="580">iPhone 15 Pro Max</option>
            <option value="510">iPhone 15 Pro</option>
            <option value="410">iPhone 15</option>
            <option value="440">iPhone 14 Pro Max</option>
            <option value="380" selected>iPhone 14 Pro</option>
            <option value="300">iPhone 14</option>
            <option value="250">iPhone 13</option>
            <option value="180">iPhone 12</option>
            <option value="130">iPhone 11 / SE (3ª Gen)</option>
          </select>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1.5">Almacenamiento</label>
            <select id="ti-storage" onchange="calculateTradeIn()" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:outline-none focus:border-brand-cyan">
              <option value="0">64 GB</option>
              <option value="35" selected>128 GB</option>
              <option value="75">256 GB</option>
              <option value="120">512 GB</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1.5">Salud de Batería</label>
            <select id="ti-battery" onchange="calculateTradeIn()" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:outline-none focus:border-brand-cyan">
              <option value="20">90% o más</option>
              <option value="0" selected>80% - 89%</option>
              <option value="-45">Menos de 80%</option>
            </select>
          </div>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1.5">Estado estético</label>
          <select id="ti-condition" onchange="calculateTradeIn()" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-brand-cyan">
            <option value="1">Como Nuevo (Sin rayones ni golpes)</option>
            <option value="0.88">Muy Bueno (Señales leves de uso)</option>
            <option value="0.72">Bueno (Rayones visibles, funciona 100%)</option>
          </select>
        </div>

        <div class="bg-brand-cyanSoft border border-cyan-200 rounded-2xl p-4 text-center">
          <p class="text-xs font-semibold text-brand-cyanHover uppercase tracking-wide">Oferta estimada de compra</p>
          <p id="ti-result" class="text-3xl font-extrabold text-brand-charcoal mt-1">$415</p>
          <p class="text-[11px] text-slate-600 mt-1">Pago inmediato tras verificación técnica rápida</p>
        </div>

        <button onclick="sendTradeInWhatsApp()" class="w-full bg-brand-cyan hover:bg-brand-cyanHover text-white font-semibold py-3 rounded-xl text-sm shadow-sm transition">
          Aceptar oferta por WhatsApp
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== 8. MODAL INICIAR SESIÓN ==================== -->
  <div id="login-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-sm rounded-3xl shadow-2xl p-6 animate-fade-in">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-lg font-bold text-brand-charcoal">Mi Cuenta iRenew</h3>
        <button onclick="closeLoginModal()" class="p-1.5 text-slate-400 hover:text-slate-700">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M18 6 6 18M6 6l12 12"/></svg>
        </button>
      </div>
      <form onsubmit="handleLogin(event)" class="space-y-3.5">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Nombre</label>
          <input id="login-name" type="text" required placeholder="Ej. Carlos Mendoza" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-brand-cyan">
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Correo electrónico</label>
          <input type="email" required placeholder="tu@correo.com" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-brand-cyan">
        </div>
        <button type="submit" class="w-full bg-brand-cyan hover:bg-brand-cyanHover text-white font-semibold py-2.5 rounded-xl text-sm transition">
          Ingresar
        </button>
      </form>
    </div>
  </div>

  <!-- ==================== TOAST DE NOTIFICACIONES ==================== -->
  <div id="toast" class="hidden fixed bottom-20 md:bottom-6 right-4 md:right-6 z-50 bg-brand-charcoal text-white text-xs md:text-sm font-medium px-4 py-3 rounded-xl shadow-lg animate-fade-in"></div>

  <!-- ==================== LÓGICA JAVASCRIPT ==================== -->
  <script>
    // Número de WhatsApp de contacto (editable)
    const WHATSAPP_NUMBER = "593999999999";

    // 1. LOGOTIPO VECTORIAL EXACTO DE iRenew (iPhone + hoja Apple + infinito reciclaje)
    function getLogoSVG() {
      return `
        <svg viewBox="0 0 100 110" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-full h-full">
          <defs>
            <linearGradient id="irenewGrad" x1="15" y1="15" x2="85" y2="95" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#64748B"/>
              <stop offset="100%" stop-color="#334155"/>
            </linearGradient>
          </defs>
          <!-- Hoja superior estilo Apple -->
          <path d="M51 21C51 13 57 7 64 7C64 14 58 21 51 21Z" fill="#64748B"/>
          <!-- Contorno superior del iPhone con notch -->
          <path d="M32 45V30C32 25.58 35.58 22 40 22H60C64.42 22 68 25.58 68 30V45" stroke="url(#irenewGrad)" stroke-width="5.5" stroke-linecap="round"/>
          <path d="M43 22H57L55 26H45L43 22Z" fill="#64748B"/>
          <!-- Contorno inferior del iPhone -->
          <path d="M32 69V86C32 90.42 35.58 94 40 94H60C64.42 94 68 90.42 68 86V69" stroke="url(#irenewGrad)" stroke-width="5.5" stroke-linecap="round"/>
          <!-- Símbolo de Infinito / Reciclaje con flechas -->
          <path d="M42 50C35 43 20 44 20 57C20 70 35 71 44 61L56 49C65 39 80 40 80 53C80 66 65 67 58 60" stroke="url(#irenewGrad)" stroke-width="6" stroke-linecap="round" stroke-linejoin="round"/>
          <!-- Flecha izquierda superior -->
          <path d="M44 43L46 53L36 52" fill="#475569"/>
          <!-- Flecha derecha inferior -->
          <path d="M56 67L54 57L64 58" fill="#334155"/>
        </svg>
      `;
    }

    // 2. GENERADOR DE ILUSTRACIONES SVG REALISTAS DE IPHONES (Reverso + Frente)
    function createIPhoneSVG(product, sizeClass = "w-28 h-28") {
      const { bodyColor, frameColor, screenGrad, cameras } = product;
      const uid = `g_${product.id}_${Math.floor(Math.random() * 10000)}`;

      // Módulo de cámaras según modelo
      let cameraModule = '';
      if (cameras === 3) {
        cameraModule = `
          <rect x="14" y="14" width="24" height="24" rx="6" fill="rgba(0,0,0,0.18)" stroke="rgba(255,255,255,0.22)" stroke-width="0.8"/>
          <circle cx="21" cy="21" r="4.3" fill="#0F172A" stroke="#475569" stroke-width="1"/>
          <circle cx="21" cy="31" r="4.3" fill="#0F172A" stroke="#475569" stroke-width="1"/>
          <circle cx="31" cy="26" r="4.3" fill="#0F172A" stroke="#475569" stroke-width="1"/>
          <circle cx="31" cy="18.5" r="1.5" fill="#FEF3C7"/>
        `;
      } else if (cameras === 2) {
        cameraModule = `
          <rect x="14" y="14" width="22" height="22" rx="6" fill="rgba(0,0,0,0.14)" stroke="rgba(255,255,255,0.2)" stroke-width="0.8"/>
          <circle cx="20.5" cy="20.5" r="4.2" fill="#0F172A" stroke="#475569" stroke-width="1"/>
          <circle cx="29.5" cy="29.5" r="4.2" fill="#0F172A" stroke="#475569" stroke-width="1"/>
          <circle cx="29.5" cy="19.5" r="1.5" fill="#FEF3C7"/>
        `;
      } else {
        cameraModule = `
          <circle cx="20" cy="20" r="4.2" fill="#0F172A" stroke="#475569" stroke-width="1"/>
          <circle cx="29" cy="20" r="1.6" fill="#FEF3C7"/>
        `;
      }

      return `
        <svg viewBox="0 0 110 110" class="${sizeClass} drop-shadow-sm" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="${uid}" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="${screenGrad[0]}"/>
              <stop offset="50%" stop-color="${screenGrad[1]}"/>
              <stop offset="100%" stop-color="${screenGrad[2]}"/>
            </linearGradient>
          </defs>
          <!-- Reverso del iPhone (izquierda) -->
          <rect x="9" y="9" width="50" height="92" rx="11" fill="${bodyColor}" stroke="${frameColor}" stroke-width="2.2"/>
          ${cameraModule}
          <!-- Logo Apple minimalista trasero -->
          <circle cx="34" cy="57" r="5" fill="rgba(255,255,255,0.22)"/>

          <!-- Frente del iPhone (derecha) -->
          <rect x="49" y="13" width="50" height="90" rx="11" fill="#09090B" stroke="${frameColor}" stroke-width="2.2"/>
          <rect x="52.5" y="16.5" width="43" height="83" rx="8.5" fill="url(#${uid})"/>
          <!-- Dynamic Island / Notch -->
          <rect x="66" y="20" width="16" height="4" rx="2" fill="#09090B"/>
          <!-- Indicador inferior -->
          <rect x="66" y="95" width="16" height="2" rx="1" fill="rgba(255,255,255,0.75)"/>
        </svg>
      `;
    }

    // 3. CATÁLOGO DE 8 PRODUCTOS
    const products = [
      {
        id: 1,
        name: "iPhone 14 Pro Max 256GB",
        series: "iPhone 14 Series",
        color: "Negro Espacial",
        storage: "256 GB",
        grade: "Como Nuevo (A+)",
        battery: 91,
        rating: 4.9,
        reviews: 124,
        price: 749,
        oldPrice: 1199,
        cameras: 3,
        bodyColor: "#2C2C2E",
        frameColor: "#52525B",
        screenGrad: ["#1E1B4B", "#4F46E5", "#0EA5E9"]
      },
      {
        id: 2,
        name: "iPhone 13 128GB",
        series: "iPhone 13 Series",
        color: "Azul",
        storage: "128 GB",
        grade: "Excelente (A)",
        battery: 88,
        rating: 4.8,
        reviews: 98,
        price: 420,
        oldPrice: 699,
        cameras: 2,
        bodyColor: "#27638E",
        frameColor: "#3B82F6",
        screenGrad: ["#0284C7", "#38BDF8", "#F43F5E"]
      },
      {
        id: 3,
        name: "iPhone 15 Pro 128GB",
        series: "iPhone 15 Series",
        color: "Titanio Natural",
        storage: "128 GB",
        grade: "Como Nuevo (A+)",
        battery: 96,
        rating: 5.0,
        reviews: 86,
        price: 899,
        oldPrice: 1099,
        cameras: 3,
        bodyColor: "#A6A29A",
        frameColor: "#78716C",
        screenGrad: ["#1C1917", "#78716C", "#D6D3D1"]
      },
      {
        id: 4,
        name: "iPhone 12 128GB",
        series: "iPhone 12 Series",
        color: "Blanco",
        storage: "128 GB",
        grade: "Muy Bueno (B)",
        battery: 85,
        rating: 4.7,
        reviews: 142,
        price: 299,
        oldPrice: 599,
        cameras: 2,
        bodyColor: "#F1F5F9",
        frameColor: "#CBD5E1",
        screenGrad: ["#0EA5E9", "#6366F1", "#EC4899"]
      },
      {
        id: 5,
        name: "iPhone 14 Pro 128GB",
        series: "iPhone 14 Series",
        color: "Morado Oscuro",
        storage: "128 GB",
        grade: "Excelente (A)",
        battery: 89,
        rating: 4.9,
        reviews: 112,
        price: 629,
        oldPrice: 999,
        cameras: 3,
        bodyColor: "#4B3B5A",
        frameColor: "#6B5282",
        screenGrad: ["#3B0764", "#9333EA", "#E879F9"]
      },
      {
        id: 6,
        name: "iPhone 15 128GB",
        series: "iPhone 15 Series",
        color: "Negro",
        storage: "128 GB",
        grade: "Como Nuevo (A+)",
        battery: 95,
        rating: 4.9,
        reviews: 64,
        price: 679,
        oldPrice: 899,
        cameras: 2,
        bodyColor: "#1F2937",
        frameColor: "#374151",
        screenGrad: ["#0F172A", "#0284C7", "#38BDF8"]
      },
      {
        id: 7,
        name: "iPhone SE (3ª Gen) 64GB",
        series: "iPhone SE / 11",
        color: "Medianoche",
        storage: "64 GB",
        grade: "Excelente (A)",
        battery: 92,
        rating: 4.8,
        reviews: 75,
        price: 249,
        oldPrice: 429,
        cameras: 1,
        bodyColor: "#1E293B",
        frameColor: "#475569",
        screenGrad: ["#DC2626", "#F97316", "#FACC15"]
      },
      {
        id: 8,
        name: "iPhone 11 128GB",
        series: "iPhone SE / 11",
        color: "Verde Menta",
        storage: "128 GB",
        grade: "Muy Bueno (B)",
        battery: 86,
        rating: 4.6,
        reviews: 168,
        price: 269,
        oldPrice: 499,
        cameras: 2,
        bodyColor: "#A7F3D0",
        frameColor: "#6EE7B7",
        screenGrad: ["#059669", "#10B981", "#34D399"]
      }
    ];

    const categories = [
      "Todos los iPhones",
      "iPhone 15 Series",
      "iPhone 14 Series",
      "iPhone 13 Series",
      "iPhone 12 Series",
      "iPhone SE / 11"
    ];

    // Estado de la aplicación
    let state = {
      selectedCategory: "Todos los iPhones",
      searchQuery: "",
      onlyFavorites: false,
      favorites: [1, 5], // 2 favoritos iniciales como en el mockup
      cart: [{ id: 1, qty: 1 }], // 1 item inicial como en el mockup
      activeProductId: null
    };

    // ==================== RENDERIZADO INICIAL ====================
    function init() {
      // Insertar logos SVG
      document.getElementById('desktop-logo-icon').innerHTML = getLogoSVG();
      document.getElementById('mobile-logo-icon').innerHTML = getLogoSVG();
      document.getElementById('footer-logo-icon').innerHTML = getLogoSVG();

      // Insertar iPhone en banner móvil
      document.getElementById('mobile-banner-phone').innerHTML = createIPhoneSVG(products[2], "w-24 h-24");

      // Insertar composición de 3 iPhones en Hero escritorio
      const heroShowcase = document.getElementById('hero-phones-showcase');
      heroShowcase.innerHTML = `
        <div class="transform -rotate-3 hover:rotate-0 transition duration-300">${createIPhoneSVG(products[2], "w-44 h-44")}</div>
        <div class="transform scale-110 z-10 hover:scale-115 transition duration-300">${createIPhoneSVG(products[4], "w-44 h-44")}</div>
        <div class="transform rotate-3 hover:rotate-0 transition duration-300">${createIPhoneSVG(products[1], "w-40 h-40")}</div>
      `;

      // Eventos de búsqueda en vivo
      document.getElementById('desktop-search').addEventListener('input', (e) => {
        state.searchQuery = e.target.value;
        document.getElementById('mobile-search').value = e.target.value;
        renderProducts();
      });
      document.getElementById('mobile-search').addEventListener('input', (e) => {
        state.searchQuery = e.target.value;
        document.getElementById('desktop-search').value = e.target.value;
        renderProducts();
      });

      renderCategories();
      renderProducts();
      updateCounters();
      calculateTradeIn();
    }

    // ==================== CATEGORÍAS (DESKTOP + MÓVIL) ====================
    function renderCategories() {
      // Desktop pills
      const deskContainer = document.getElementById('desktop-categories');
      deskContainer.innerHTML = categories.map(cat => {
        const active = state.selectedCategory === cat && !state.onlyFavorites;
        return `
          <button onclick="selectCategory('${cat}')" class="flex items-center gap-2 px-4 py-2 rounded-xl text-xs font-semibold border transition-all ${
            active
              ? 'bg-brand-cyan text-white border-brand-cyan shadow-sm'
              : 'bg-white text-slate-600 border-slate-200 hover:border-brand-cyan hover:text-brand-cyan'
          }">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect width="12" height="20" x="6" y="2" rx="2"/><path d="M12 18h.01"/></svg>
            ${cat}
          </button>
        `;
      }).join('');

      // Mobile carousel thumbnails
      const mobContainer = document.getElementById('mobile-categories');
      const shortNames = ["Todos", "iPhone 15", "iPhone 14", "iPhone 13", "iPhone 12", "SE / 11"];
      const sampleProds = [null, products[2], products[4], products[1], products[3], products[6]];

      mobContainer.innerHTML = categories.map((cat, idx) => {
        const active = state.selectedCategory === cat && !state.onlyFavorites;
        const thumb = idx === 0
          ? `<svg class="w-6 h-6 ${active ? 'text-brand-cyan' : 'text-slate-500'}" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7" rx="1.5"/><rect x="14" y="3" width="7" height="7" rx="1.5"/><rect x="3" y="14" width="7" height="7" rx="1.5"/><rect x="14" y="14" width="7" height="7" rx="1.5"/></svg>`
          : createIPhoneSVG(sampleProds[idx], "w-11 h-11");

        return `
          <button onclick="selectCategory('${cat}')" class="flex flex-col items-center gap-1.5 shrink-0 w-16">
            <div class="w-14 h-14 rounded-2xl flex items-center justify-center border transition-all ${
              active ? 'bg-brand-cyanSoft border-brand-cyan ring-2 ring-brand-cyan/20' : 'bg-white border-slate-200'
            }">
              ${thumb}
            </div>
            <span class="text-[11px] font-medium leading-tight text-center ${active ? 'text-brand-cyan font-bold' : 'text-slate-600'}">${shortNames[idx]}</span>
          </button>
        `;
      }).join('');
    }

    function selectCategory(cat) {
      state.selectedCategory = cat;
      state.onlyFavorites = false;
      renderCategories();
      renderProducts();
    }

    function toggleFavoritesFilter() {
      state.onlyFavorites = !state.onlyFavorites;
      renderCategories();
      renderProducts();
      if (state.onlyFavorites) {
        showToast('Mostrando tus iPhones favoritos ❤️');
      }
    }

    function resetFilters() {
      state.selectedCategory = "Todos los iPhones";
      state.searchQuery = "";
      state.onlyFavorites = false;
      document.getElementById('desktop-search').value = "";
      document.getElementById('mobile-search').value = "";
      renderCategories();
      renderProducts();
    }

    // ==================== CUADRÍCULA DE PRODUCTOS ====================
    function renderProducts() {
      const grid = document.getElementById('products-grid');
      const empty = document.getElementById('empty-state');
      const badge = document.getElementById('active-filter-badge');

      const q = state.searchQuery.trim().toLowerCase();
      const filtered = products.filter(p => {
        const matchCat = state.selectedCategory === "Todos los iPhones" || p.series === state.selectedCategory;
        const matchFav = !state.onlyFavorites || state.favorites.includes(p.id);
        const matchQuery = !q ||
          p.name.toLowerCase().includes(q) ||
          p.color.toLowerCase().includes(q) ||
          p.grade.toLowerCase().includes(q) ||
          p.storage.toLowerCase().includes(q);
        return matchCat && matchFav && matchQuery;
      });

      if (state.onlyFavorites) {
        badge.textContent = "Solo Favoritos";
        badge.classList.remove('hidden');
      } else if (state.selectedCategory !== "Todos los iPhones") {
        badge.textContent = state.selectedCategory;
        badge.classList.remove('hidden');
      } else {
        badge.classList.add('hidden');
      }

      if (filtered.length === 0) {
        grid.innerHTML = "";
        empty.classList.remove('hidden');
        return;
      }

      empty.classList.add('hidden');
      grid.innerHTML = filtered.map(p => {
        const isFav = state.favorites.includes(p.id);
        return `
          <article onclick="openProductModal(${p.id})" class="group bg-white rounded-2xl border border-slate-200 hover:border-brand-cyan/60 hover:shadow-md transition-all p-3.5 md:p-4 flex flex-col justify-between cursor-pointer relative">
            <!-- Botón favorito rápido -->
            <button onclick="event.stopPropagation(); toggleFavorite(${p.id})" aria-label="Guardar en favoritos" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-50 hover:bg-slate-100 flex items-center justify-center transition">
              <svg class="w-4 h-4 ${isFav ? 'text-rose-500 fill-current' : 'text-slate-400'}" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"/>
              </svg>
            </button>

            <!-- Imagen SVG -->
            <div class="bg-slate-50 rounded-xl py-4 flex items-center justify-center mb-3 group-hover:bg-brand-cyanSoft/40 transition-colors">
              ${createIPhoneSVG(p, "w-24 h-24 md:w-28 md:h-28 group-hover:scale-105 transition-transform duration-300")}
            </div>

            <!-- Información -->
            <div class="space-y-1.5 flex-1">
              <h3 class="text-xs md:text-sm font-bold text-brand-charcoal leading-snug line-clamp-1">${p.name}</h3>
              <p class="text-[11px] md:text-xs text-slate-500">${p.color}</p>
              <div class="text-[11px] text-slate-600 space-y-0.5 pt-0.5">
                <p>• Grado: <span class="font-medium">${p.grade}</span></p>
                <p>• Batería: <span class="font-medium">${p.battery}%</span></p>
              </div>
            </div>

            <!-- Precio y valoración -->
            <div class="mt-3 pt-2.5 border-t border-slate-100">
              <div class="flex items-baseline gap-2">
                <span class="text-base md:text-lg font-extrabold text-brand-green">$${p.price}</span>
                <span class="text-xs text-slate-400 line-through">$${p.oldPrice}</span>
              </div>
              <div class="flex items-center justify-between mt-1">
                <div class="flex items-center gap-1 text-[11px] font-semibold text-slate-700">
                  <span class="text-amber-400">★</span>
                  <span>${p.rating.toFixed(1)}</span>
                  <span class="text-slate-400 font-normal">(${p.reviews})</span>
                </div>
                <span class="hidden md:inline text-[10px] font-medium text-slate-500">12 meses garantía</span>
              </div>
              <button class="hidden md:block w-full mt-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold text-brand-charcoal group-hover:bg-brand-cyan group-hover:text-white group-hover:border-brand-cyan transition-colors">
                Ver detalles
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    // ==================== MODAL DE DETALLE DEL PRODUCTO ====================
    function openProductModal(id) {
      const p = products.find(item => item.id === id);
      if (!p) return;
      state.activeProductId = id;

      const isFav = state.favorites.includes(p.id);
      const favBtn = document.getElementById('modal-fav-btn');
      favBtn.innerHTML = `<svg class="w-5 h-5 ${isFav ? 'text-rose-500 fill-current' : 'text-slate-700'}" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"/></svg>`;

      const monthly = (p.price / 12).toFixed(2);

      document.getElementById('product-modal-body').innerHTML = `
        <h2 class="text-lg md:text-xl font-bold text-brand-charcoal">${p.name} - ${p.color}</h2>

        <!-- Tarjeta visual con píldora verde y batería -->
        <div class="bg-slate-50 rounded-2xl p-4 border border-slate-100">
          <div class="flex items-center justify-between mb-3">
            <span class="bg-brand-green text-white text-xs font-semibold px-3 py-1 rounded-full">
              Grado: ${p.grade}
            </span>
            <span class="text-xs font-semibold text-slate-600">Batería: ${p.battery}%</span>
          </div>
          <div class="flex items-center justify-center py-2">
            ${createIPhoneSVG(p, "w-48 h-48")}
          </div>
        </div>

        <!-- Chips de especificaciones -->
        <div class="flex flex-wrap gap-2 text-xs font-medium text-slate-700">
          <span class="px-3 py-1.5 rounded-lg bg-slate-100 border border-slate-200">${p.storage}</span>
          <span class="px-3 py-1.5 rounded-lg bg-slate-100 border border-slate-200">Garantía: 12 meses</span>
          <span class="px-3 py-1.5 rounded-lg bg-slate-100 border border-slate-200">Batería: ${p.battery}%</span>
          <span class="px-3 py-1.5 rounded-lg bg-slate-100 border border-slate-200">Liberado</span>
        </div>

        <!-- Tarjeta de Precio y Cuotas -->
        <div class="bg-white rounded-2xl border border-slate-200 p-4 space-y-2.5">
          <div>
            <div class="text-3xl font-extrabold text-brand-charcoal">$${p.price}</div>
            <p class="text-xs text-slate-500">Precio original de referencia: <span class="line-through">$${p.oldPrice}</span></p>
          </div>
          <div class="pt-2.5 border-t border-slate-100 flex items-center justify-between text-xs font-medium text-slate-700">
            <div class="flex items-center gap-2">
              <svg class="w-4 h-4 text-brand-cyan" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect width="20" height="14" x="2" y="5" rx="2"/><line x1="2" x2="22" y1="10" y2="10"/></svg>
              <span>Hasta 12 cuotas sin interés de <strong>$${monthly}/mes</strong></span>
            </div>
          </div>
        </div>

        <!-- Tarjeta de Beneficios -->
        <div class="bg-slate-50 rounded-2xl border border-slate-200 p-4 space-y-2 text-xs font-medium text-slate-700">
          <div class="flex items-center gap-2"><span class="text-brand-green font-bold">✓</span> 40 puntos de control revisados</div>
          <div class="flex items-center gap-2"><span class="text-brand-green font-bold">✓</span> Cargador y cable incluidos</div>
          <div class="flex items-center gap-2"><span class="text-brand-green font-bold">✓</span> Envío gratis en 24h</div>
          <div class="flex items-center gap-2"><span class="text-brand-green font-bold">✓</span> 14 días de devolución</div>
        </div>
      `;

      document.getElementById('modal-add-cart').onclick = () => {
        addToCart(p.id);
        closeProductModal();
      };

      document.getElementById('modal-buy-now').onclick = () => {
        const msg = encodeURIComponent(`Hola iRenew! Quiero comprar ahora el ${p.name} (${p.color}, ${p.grade}, Batería ${p.battery}%) por $${p.price}.`);
        window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${msg}`, '_blank');
      };

      document.getElementById('product-modal').classList.remove('hidden');
    }

    function closeProductModal() {
      document.getElementById('product-modal').classList.add('hidden');
    }

    function toggleCurrentProductFav() {
      if (state.activeProductId) {
        toggleFavorite(state.activeProductId);
        openProductModal(state.activeProductId);
      }
    }

    function shareCurrentProduct() {
      const p = products.find(item => item.id === state.activeProductId);
      if (!p) return;
      const text = `Mira este ${p.name} (${p.color}) en iRenew por solo $${p.price} con 12 meses de garantía.`;
      const textarea = document.createElement('textarea');
      textarea.value = text;
      document.body.appendChild(textarea);
      textarea.select();
      document.execCommand('copy');
      document.body.removeChild(textarea);
      showToast('Enlace y detalles copiados al portapapeles 📋');
    }

    // ==================== FAVORITOS Y CARRITO ====================
    function toggleFavorite(id) {
      if (state.favorites.includes(id)) {
        state.favorites = state.favorites.filter(f => f !== id);
        showToast('Eliminado de favoritos');
      } else {
        state.favorites.push(id);
        showToast('Guardado en favoritos ❤️');
      }
      updateCounters();
      renderProducts();
    }

    function addToCart(id) {
      const existing = state.cart.find(item => item.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        state.cart.push({ id, qty: 1 });
      }
      updateCounters();
      showToast('Añadido al carrito 🛒');
    }

    function updateCartQty(id, delta) {
      const item = state.cart.find(i => i.id === id);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        state.cart = state.cart.filter(i => i.id !== id);
      }
      updateCounters();
      renderCartDrawer();
    }

    function updateCounters() {
      const totalItems = state.cart.reduce((sum, i) => sum + i.qty, 0);
      document.querySelectorAll('.cart-count').forEach(el => el.textContent = totalItems);
      document.querySelectorAll('.fav-count').forEach(el => el.textContent = state.favorites.length);
    }

    function openCartDrawer() {
      renderCartDrawer();
      document.getElementById('cart-drawer').classList.remove('hidden');
    }

    function closeCartDrawer() {
      document.getElementById('cart-drawer').classList.add('hidden');
    }

    function renderCartDrawer() {
      const list = document.getElementById('cart-items-list');
      const totalEl = document.getElementById('cart-total');

      if (state.cart.length === 0) {
        list.innerHTML = `<div class="text-center py-12 text-slate-400 text-sm">Tu carrito está vacío.</div>`;
        totalEl.textContent = "$0";
        return;
      }

      let total = 0;
      list.innerHTML = state.cart.map(item => {
        const p = products.find(prod => prod.id === item.id);
        total += p.price * item.qty;
        return `
          <div class="flex items-center gap-3 p-3 rounded-2xl border border-slate-200 bg-white">
            <div class="w-16 h-16 bg-slate-50 rounded-xl flex items-center justify-center shrink-0">
              ${createIPhoneSVG(p, "w-14 h-14")}
            </div>
            <div class="flex-1 min-w-0">
              <h4 class="text-xs font-bold text-brand-charcoal truncate">${p.name}</h4>
              <p class="text-[11px] text-slate-500">${p.color} · Bat. ${p.battery}%</p>
              <p class="text-sm font-extrabold text-brand-green mt-0.5">$${p.price * item.qty}</p>
            </div>
            <div class="flex items-center gap-1.5">
              <button onclick="updateCartQty(${p.id}, -1)" class="w-7 h-7 rounded-lg bg-slate-100 hover:bg-slate-200 font-bold text-sm">-</button>
              <span class="text-xs font-bold w-4 text-center">${item.qty}</span>
              <button onclick="updateCartQty(${p.id}, 1)" class="w-7 h-7 rounded-lg bg-slate-100 hover:bg-slate-200 font-bold text-sm">+</button>
            </div>
          </div>
        `;
      }).join('');

      totalEl.textContent = `$${total}`;
    }

    function checkoutWhatsApp() {
      if (state.cart.length === 0) {
        showToast('Agrega al menos un iPhone a tu carrito');
        return;
      }
      let lines = ["Hola iRenew! Quisiera finalizar el siguiente pedido:"];
      let total = 0;
      state.cart.forEach(item => {
        const p = products.find(prod => prod.id === item.id);
        const sub = p.price * item.qty;
        total += sub;
        lines.push(`• ${item.qty}x ${p.name} (${p.color}) - $${sub}`);
      });
      lines.push(`\nTotal: $${total}`);
      window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(lines.join('\n'))}`, '_blank');
    }

    // ==================== COTIZADOR TRADE-IN ====================
    function openTradeInModal() {
      calculateTradeIn();
      document.getElementById('tradein-modal').classList.remove('hidden');
    }
    function closeTradeInModal() {
      document.getElementById('tradein-modal').classList.add('hidden');
    }
    function calculateTradeIn() {
      const base = Number(document.getElementById('ti-model').value);
      const storage = Number(document.getElementById('ti-storage').value);
      const battery = Number(document.getElementById('ti-battery').value);
      const condition = Number(document.getElementById('ti-condition').value);
      const offer = Math.max(60, Math.round((base + storage + battery) * condition));
      document.getElementById('ti-result').textContent = `$${offer}`;
      return offer;
    }
    function sendTradeInWhatsApp() {
      const modelSelect = document.getElementById('ti-model');
      const modelName = modelSelect.options[modelSelect.selectedIndex].text;
      const storageSelect = document.getElementById('ti-storage');
      const storageName = storageSelect.options[storageSelect.selectedIndex].text;
      const offer = calculateTradeIn();
      const msg = encodeURIComponent(`Hola iRenew! Cotizé mi ${modelName} de ${storageName} en su web por $${offer}. Quisiera coordinar la venta.`);
      window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${msg}`, '_blank');
    }

    // ==================== INICIAR SESIÓN Y TOAST ====================
    function openLoginModal() {
      document.getElementById('login-modal').classList.remove('hidden');
    }
    function closeLoginModal() {
      document.getElementById('login-modal').classList.add('hidden');
    }
    function handleLogin(e) {
      e.preventDefault();
      const name = document.getElementById('login-name').value.trim();
      if (name) {
        document.getElementById('desktop-user-label').textContent = name.split(' ')[0];
        showToast(`¡Bienvenido a iRenew, ${name}!`);
        closeLoginModal();
      }
    }

    let toastTimeout;
    function showToast(message) {
      const toast = document.getElementById('toast');
      toast.textContent = message;
      toast.classList.remove('hidden');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => toast.classList.add('hidden'), 2800);
    }

    // Inicializar al cargar el DOM
    window.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
