[portal_de_clientes_guilas_iztacalco (2).html](https://github.com/user-attachments/files/35950470/portal_de_clientes_guilas_iztacalco.2.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Águilas Iztacalco - Portal de Clientes y Tienda Oficial</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Montserrat:wght@700;800;900&family=Oswald:wght@600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        // Configuracion de identidad visual de aguilas iztacalco
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        aguila: {
                            blue: '#002B7F',
                            royal: '#0B2545',
                            dark: '#05153A',
                            yellow: '#FFD100',
                            gold: '#FACC15',
                            red: '#D90429',
                            crimson: '#B00220'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        sport: ['Montserrat', 'sans-serif'],
                        condensed: ['Oswald', 'sans-serif']
                    }
                }
            }
        };
    </script>
    <style>
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #002B7F; border-radius: 9999px; }
        .card-elevated {
            box-shadow: 0 12px 28px -6px rgba(0, 43, 127, 0.12), 0 4px 10px -4px rgba(0, 43, 127, 0.06);
        }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        .dropzone-active {
            border-color: #002B7F !important;
            background-color: rgba(255, 209, 0, 0.16) !important;
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-800 font-sans antialiased pb-24 lg:pb-12 selection:bg-aguila-yellow selection:text-aguila-blue">

    <!-- ENCABEZADO PRINCIPAL DEL PORTAL DE CLIENTES -->
    <header class="bg-gradient-to-r from-aguila-dark via-aguila-blue to-aguila-royal text-white border-b-4 border-aguila-red sticky top-0 z-40 shadow-xl">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3 flex items-center justify-between gap-3">
            <!-- Logo y Sede -->
            <div class="flex items-center gap-3 min-w-0">
                <div class="w-16 h-12 sm:w-20 sm:h-14 rounded-2xl bg-slate-950 p-1.5 shadow-lg ring-2 ring-aguila-yellow shrink-0 flex items-center justify-center overflow-hidden">
                    <img
                        src="4155.png"
                        alt="Escudo Águilas Iztacalco"
                        onerror="this.onerror=null; this.src='https://placehold.co/180x110/002B7F/FFD100?text=AGUILAS+IZTACALCO';"
                        class="w-full h-full object-contain"
                    >
                </div>
                <div class="min-w-0">
                    <div class="flex items-center gap-2 flex-wrap">
                        <h1 class="font-sport font-black text-base sm:text-2xl tracking-tight text-aguila-yellow truncate">ÁGUILAS IZTACALCO</h1>
                        <span class="hidden sm:inline-block px-2 py-0.5 rounded-md bg-aguila-red text-[10px] font-extrabold uppercase tracking-wider">Portal Familias</span>
                    </div>
                    <div class="flex items-center gap-2 mt-0.5 flex-wrap">
                        <span id="sync-indicator" class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse shrink-0"></span>
                        <span id="sync-status-label" class="text-[11px] text-blue-100 font-medium truncate">Deportivo Coyuya • Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX</span>
                        <button
                            type="button"
                            id="mode-toggle-btn"
                            onclick="toggleAppMode()"
                            title="Alternar entre Modo No Demo (Producción) y Modo Demo"
                            class="px-2.5 py-0.5 rounded-full text-[10px] font-black uppercase transition-transform active:scale-95 cursor-pointer"
                        >
                            Modo No Demo (Producción)
                        </button>
                    </div>
                </div>
            </div>

            <!-- Navegacion Desktop -->
            <nav class="hidden lg:flex items-center gap-1.5" aria-label="Secciones del portal">
                <button type="button" data-tab="credential" onclick="switchTab('credential')" class="desktop-nav-btn px-3.5 py-2.5 rounded-xl font-sport font-bold text-xs bg-aguila-yellow text-aguila-blue shadow transition-all flex items-center gap-2">
                    <i class="fa-solid fa-id-card"></i> Credencial
                </button>
                <button type="button" data-tab="payments" onclick="switchTab('payments')" class="desktop-nav-btn px-3.5 py-2.5 rounded-xl font-sport font-bold text-xs text-white hover:bg-white/15 transition-all flex items-center gap-2">
                    <i class="fa-solid fa-receipt"></i> Comprobantes
                </button>
                <button type="button" data-tab="store" onclick="switchTab('store')" class="desktop-nav-btn px-3.5 py-2.5 rounded-xl font-sport font-bold text-xs text-white hover:bg-white/15 transition-all flex items-center gap-2">
                    <i class="fa-solid fa-shirt"></i> Uniformes y Material
                </button>
                <button type="button" data-tab="orders" onclick="switchTab('orders')" class="desktop-nav-btn px-3.5 py-2.5 rounded-xl font-sport font-bold text-xs text-white hover:bg-white/15 transition-all flex items-center gap-2">
                    <i class="fa-solid fa-box-open"></i> Mis Pedidos
                </button>
                <button type="button" data-tab="schedule" onclick="switchTab('schedule')" class="desktop-nav-btn px-3.5 py-2.5 rounded-xl font-sport font-bold text-xs text-white hover:bg-white/15 transition-all flex items-center gap-2">
                    <i class="fa-solid fa-calendar-days"></i> Horarios y Avisos
                </button>
            </nav>

            <!-- Acciones Rapidas: Cambiar Alumno + Carrito -->
            <div class="flex items-center gap-2 shrink-0">
                <button type="button" onclick="openPlayerSelectorModal()" class="px-3 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 border border-white/20 text-white text-xs font-bold flex items-center gap-1.5 transition-colors">
                    <i class="fa-solid fa-users text-aguila-yellow"></i>
                    <span id="header-active-player" class="hidden md:inline max-w-[130px] truncate">Jugadores</span>
                </button>

                <button type="button" onclick="openCartDrawer()" class="relative px-3.5 py-2.5 rounded-xl bg-aguila-yellow hover:bg-amber-300 text-aguila-blue font-sport font-black shadow-lg transition-transform active:scale-95 flex items-center gap-2">
                    <i class="fa-solid fa-cart-shopping"></i>
                    <span class="hidden sm:inline text-xs uppercase">Carrito</span>
                    <span id="cart-count-badge" class="px-2 py-0.5 rounded-full bg-aguila-red text-white text-xs font-black">0</span>
                </button>
            </div>
        </div>
    </header>

    <!-- CONTENIDO PRINCIPAL -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 pt-6 space-y-6">

        <!-- Aviso contextual cuando estamos en Modo No Demo sin jugadores registrados -->
        <div id="empty-production-banner" class="hidden bg-white rounded-3xl p-6 sm:p-8 card-elevated border-l-8 border-aguila-yellow flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
            <div class="space-y-1">
                <span class="px-2.5 py-0.5 rounded-md bg-emerald-100 text-emerald-800 text-[11px] font-black uppercase">Modo No Demo (Producción) Activo</span>
                <h2 class="font-sport font-black text-xl sm:text-2xl text-aguila-blue">Registra el primer jugador para comenzar</h2>
                <p class="text-xs sm:text-sm text-slate-600">El portal inicia limpio sin datos ficticios. Crea el perfil de tu hijo(a) para generar su credencial, subir comprobantes de pago y solicitar uniformes o material deportivo.</p>
            </div>
            <div class="flex flex-wrap gap-2.5 shrink-0">
                <button type="button" onclick="openPlayerFormModal()" class="px-5 py-3.5 rounded-2xl bg-aguila-blue hover:bg-aguila-dark text-aguila-yellow font-sport font-black text-xs sm:text-sm shadow-lg flex items-center gap-2">
                    <i class="fa-solid fa-user-plus"></i> Registrar Jugador
                </button>
                <button type="button" onclick="toggleAppMode()" class="px-4 py-3.5 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs flex items-center gap-1.5">
                    <i class="fa-solid fa-flask"></i> Cargar Modo Demo
                </button>
            </div>
        </div>

        <!-- ================================================================= -->
        <!-- PESTAÑA 1: CREDENCIAL DIGITAL Y GESTIÓN DE JUGADORES              -->
        <!-- ================================================================= -->
        <section id="tab-credential" class="portal-tab space-y-6">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- Credencial Oficial del Jugador -->
                <div class="lg:col-span-7 bg-gradient-to-br from-aguila-dark via-aguila-blue to-aguila-royal text-white rounded-3xl p-6 sm:p-8 card-elevated relative overflow-hidden border-2 border-aguila-yellow/70">
                    <img
                        src="4155.png"
                        alt=""
                        onerror="this.style.display='none';"
                        class="w-72 h-48 object-contain opacity-15 absolute -right-5 -bottom-6 pointer-events-none"
                    >
                    <div class="relative z-10 space-y-6">
                        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-white/15 pb-4">
                            <div class="flex items-center gap-3">
                                <div class="w-16 h-12 rounded-xl bg-slate-950 p-1 flex items-center justify-center overflow-hidden shadow">
                                    <img
                                        src="4155.png"
                                        alt="Logo Águilas Iztacalco"
                                        onerror="this.onerror=null; this.src='https://placehold.co/140x90/002B7F/FFD100?text=AGUILAS+IZTACALCO';"
                                        class="w-full h-full object-contain"
                                    >
                                </div>
                                <div>
                                    <span class="text-[10px] font-extrabold uppercase tracking-widest text-aguila-yellow block">Credencial Oficial de Jugador</span>
                                    <h2 class="font-sport font-black text-sm sm:text-lg tracking-wide">ESCUELA DE FÚTBOL ÁGUILAS IZTACALCO</h2>
                                </div>
                            </div>
                            <div id="cred-status-box" class="px-3.5 py-2 rounded-2xl bg-white/10 border border-white/20 text-right">
                                <span class="text-[10px] uppercase font-bold text-blue-100 block">Estatus Mensualidad</span>
                                <span id="cred-status-label" class="font-sport font-black text-xs sm:text-sm text-aguila-yellow">SIN REGISTRO</span>
                            </div>
                        </div>

                        <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-6">
                            <div class="space-y-3 flex-1 min-w-0">
                                <div>
                                    <span class="text-[11px] uppercase text-blue-200 font-bold">Jugador(a)</span>
                                    <h3 id="cred-player-name" class="font-sport font-black text-2xl sm:text-3xl text-white leading-tight break-words">Sin jugador seleccionado</h3>
                                </div>

                                <div class="grid grid-cols-3 gap-2.5">
                                    <div class="bg-white/10 rounded-xl p-2.5 border border-white/10">
                                        <span class="text-[10px] text-blue-200 uppercase block">Matrícula</span>
                                        <span id="cred-player-folio" class="font-mono font-extrabold text-xs sm:text-sm text-aguila-yellow">---</span>
                                    </div>
                                    <div class="bg-white/10 rounded-xl p-2.5 border border-white/10">
                                        <span class="text-[10px] text-blue-200 uppercase block">Categoría</span>
                                        <span id="cred-player-cat" class="font-sport font-extrabold text-xs sm:text-sm text-white">---</span>
                                    </div>
                                    <div class="bg-white/10 rounded-xl p-2.5 border border-white/10">
                                        <span class="text-[10px] text-blue-200 uppercase block">Dorsal</span>
                                        <span id="cred-player-jersey" class="font-sport font-extrabold text-xs sm:text-sm text-aguila-yellow">S/N</span>
                                    </div>
                                </div>

                                <p id="cred-player-meta" class="text-xs text-blue-100">
                                    Sede: Deportivo Coyuya, Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX
                                </p>
                            </div>

                            <div class="bg-white p-3 rounded-2xl shadow-xl shrink-0 flex flex-col items-center self-center sm:self-auto">
                                <div id="cred-qr-box" class="w-24 h-24"></div>
                                <span id="cred-qr-tag" class="font-mono text-[10px] font-black text-aguila-blue mt-1">IZTACALCO</span>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                            <button type="button" onclick="switchTab('payments')" class="py-3.5 px-5 rounded-2xl bg-aguila-yellow hover:bg-amber-300 text-aguila-blue font-sport font-black text-xs sm:text-sm shadow-lg transition-transform active:scale-95 flex items-center justify-center gap-2">
                                <i class="fa-solid fa-cloud-arrow-up"></i> Subir Comprobante de Pago
                            </button>
                            <button type="button" onclick="switchTab('store')" class="py-3.5 px-5 rounded-2xl bg-aguila-red hover:bg-aguila-crimson text-white font-sport font-black text-xs sm:text-sm shadow-lg transition-transform active:scale-95 flex items-center justify-center gap-2">
                                <i class="fa-solid fa-shirt"></i> Elegir Uniformes y Material
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Panel de Perfiles de Jugadores Registrados -->
                <div class="lg:col-span-5 bg-white rounded-3xl p-6 card-elevated border-t-8 border-aguila-blue flex flex-col justify-between space-y-5">
                    <div class="space-y-4">
                        <div class="flex items-center justify-between gap-2">
                            <div>
                                <h3 class="font-sport font-black text-lg text-aguila-blue">Perfiles de Jugadores</h3>
                                <p class="text-xs text-slate-500">Gestiona o cambia entre jugadores de tu familia</p>
                            </div>
                            <button type="button" onclick="openPlayerFormModal()" class="px-3.5 py-2 rounded-xl bg-aguila-blue hover:bg-aguila-dark text-aguila-yellow font-sport font-bold text-xs shadow flex items-center gap-1.5 shrink-0">
                                <i class="fa-solid fa-plus"></i> Nuevo
                            </button>
                        </div>

                        <div id="players-profiles-list" class="space-y-2.5 max-h-72 overflow-y-auto pr-1"></div>
                    </div>

                    <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 text-xs text-slate-600 space-y-1">
                        <div class="font-extrabold text-aguila-blue flex items-center gap-1.5">
                            <i class="fa-solid fa-location-dot text-aguila-red"></i> Sede Oficial de Entrenamiento
                        </div>
                        <p>Deportivo Coyuya • Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- PESTAÑA 2: SUBIR COMPROBANTES DE PAGO CON VISTA PREVIA REAL       -->
        <!-- ================================================================= -->
        <section id="tab-payments" class="portal-tab hidden space-y-6">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- Formulario de Carga de Comprobante -->
                <div class="lg:col-span-7 bg-white rounded-3xl p-6 sm:p-7 card-elevated border-t-8 border-aguila-blue">
                    <div class="flex items-center gap-3 mb-5">
                        <div class="w-12 h-12 rounded-2xl bg-aguila-yellow text-aguila-blue flex items-center justify-center text-xl shadow">
                            <i class="fa-solid fa-file-invoice-dollar"></i>
                        </div>
                        <div>
                            <h2 class="font-sport font-black text-xl text-aguila-blue">Subir Comprobante de Pago</h2>
                            <p class="text-xs text-slate-500">Adjunta captura o fotografía de transferencia, depósito o ticket</p>
                        </div>
                    </div>

                    <!-- Datos de Transferencia y Copiado Rápido -->
                    <div class="mb-5 p-4 rounded-2xl bg-blue-50/80 border border-blue-200 space-y-2.5">
                        <div class="flex items-center justify-between gap-2">
                            <span class="text-xs font-extrabold uppercase text-aguila-blue">Datos para Transferencia / Depósito</span>
                            <span class="px-2 py-0.5 rounded bg-aguila-blue text-aguila-yellow text-[10px] font-black">ÁGUILAS IZTACALCO</span>
                        </div>
                        <p class="text-xs text-slate-700">
                            <span class="font-bold">Sede:</span> Deportivo Coyuya (Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX)
                        </p>
                        <div class="flex items-center justify-between gap-2 bg-white p-3 rounded-xl border border-blue-200">
                            <div class="min-w-0">
                                <span class="text-[10px] font-bold text-slate-400 uppercase block">CLABE / Referencia de Pago</span>
                                <span id="payment-clabe-display" class="font-mono font-extrabold text-sm text-aguila-blue break-all">012180015489203418</span>
                            </div>
                            <button type="button" onclick="copyClabeCode()" class="px-3.5 py-2 rounded-xl bg-aguila-blue hover:bg-aguila-dark text-aguila-yellow font-sport font-bold text-xs shrink-0 flex items-center gap-1.5">
                                <i class="fa-regular fa-copy"></i> Copiar
                            </button>
                        </div>
                    </div>

                    <form id="receipt-upload-form" class="space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Jugador(a) *</label>
                                <select id="rec-player-select" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm font-bold bg-white text-aguila-blue"></select>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Concepto *</label>
                                <select id="rec-concept-select" onchange="suggestConceptAmount()" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm font-semibold bg-white">
                                    <option value="Mensualidad">Mensualidad ($850)</option>
                                    <option value="Inscripción">Inscripción ($600)</option>
                                    <option value="Uniforme / Material">Uniforme / Material ($650)</option>
                                    <option value="Torneo / Arbitraje">Torneo / Arbitraje ($250)</option>
                                    <option value="Otro Pago Escolar">Otro Pago Escolar</option>
                                </select>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Monto ($ MXN) *</label>
                                <input type="number" id="rec-amount-input" value="850" min="1" step="any" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm font-extrabold text-aguila-blue">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Fecha de Pago *</label>
                                <input type="date" id="rec-date-input" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm font-semibold">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Método de Pago *</label>
                                <select id="rec-method-select" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm font-semibold bg-white">
                                    <option value="Transferencia SPEI">Transferencia SPEI</option>
                                    <option value="Depósito Bancario / Tienda">Depósito Bancario / Tienda</option>
                                    <option value="Efectivo en Cancha">Efectivo en Cancha</option>
                                </select>
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Folio o Referencia (Opcional)</label>
                            <input type="text" id="rec-ref-input" placeholder="Ej. Rastreo SPEI o número de ticket" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm">
                        </div>

                        <!-- Dropzone + Input File Real -->
                        <div>
                            <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Imagen del Comprobante (Desde Celular o Computadora) *</label>
                            <div id="rec-dropzone" onclick="document.getElementById('rec-file-input').click()" class="border-2 border-dashed border-aguila-blue/40 hover:border-aguila-blue rounded-2xl p-6 bg-slate-50 hover:bg-blue-50/40 cursor-pointer transition-all text-center">
                                <div id="rec-empty-state" class="space-y-2">
                                    <div class="w-12 h-12 rounded-full bg-aguila-blue text-aguila-yellow mx-auto flex items-center justify-center text-xl shadow">
                                        <i class="fa-solid fa-camera"></i>
                                    </div>
                                    <p class="text-sm font-bold text-aguila-blue">Toca para elegir foto o arrastra aquí tu comprobante</p>
                                    <p class="text-xs text-slate-400">JPG, PNG o WEBP • Vista previa inmediata y compresión automática</p>
                                </div>

                                <div id="rec-preview-state" class="hidden space-y-2">
                                    <img id="rec-preview-img" src="" alt="Vista previa del comprobante" class="max-h-56 mx-auto rounded-xl shadow-md object-contain border border-slate-200 bg-white">
                                    <p id="rec-preview-meta" class="text-xs font-bold text-emerald-700"></p>
                                    <span class="inline-block text-xs text-aguila-blue font-semibold underline">Cambiar imagen</span>
                                </div>

                                <input type="file" id="rec-file-input" accept="image/*" class="hidden" onchange="handleReceiptFileChange(event)">
                            </div>
                        </div>

                        <button type="submit" class="w-full py-4 rounded-2xl bg-aguila-blue hover:bg-aguila-dark text-aguila-yellow font-sport font-black text-sm shadow-xl transition-transform active:scale-95 flex items-center justify-center gap-2">
                            <i class="fa-solid fa-paper-plane"></i> Enviar Comprobante
                        </button>
                    </form>
                </div>

                <!-- Historial de Comprobantes Subidos -->
                <div class="lg:col-span-5 bg-white rounded-3xl p-6 card-elevated flex flex-col">
                    <div class="flex items-center justify-between mb-1">
                        <h3 class="font-sport font-extrabold text-lg text-aguila-blue">Comprobantes Enviados</h3>
                        <span class="px-2.5 py-0.5 rounded-full bg-blue-100 text-aguila-blue text-[10px] font-bold">Sincronizado</span>
                    </div>
                    <p class="text-xs text-slate-500 mb-4">Consulta el estado de validación y abre cualquier recibo en grande</p>
                    <div id="receipts-history-list" class="space-y-3 overflow-y-auto max-h-[660px] pr-1"></div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- PESTAÑA 3: UNIFORMES Y MATERIAL DEPORTIVO (TIENDA OFICIAL)        -->
        <!-- ================================================================= -->
        <section id="tab-store" class="portal-tab hidden space-y-6">
            <div class="bg-gradient-to-r from-aguila-dark via-aguila-blue to-aguila-red rounded-3xl p-6 sm:p-8 text-white card-elevated relative overflow-hidden">
                <div class="relative z-10 max-w-2xl">
                    <span class="px-3 py-1 rounded-full bg-aguila-yellow text-aguila-blue font-sport font-black text-xs uppercase tracking-wider">Equipamiento Oficial • Deportivo Coyuya</span>
                    <h2 class="font-sport font-black text-2xl sm:text-4xl mt-2 leading-tight">Uniformes y Material Deportivo</h2>
                    <p class="text-xs sm:text-sm text-blue-100 mt-2">Selecciona talla, agrega nombre y número en el dorsal y arma tu pedido con resumen listo para compartir o pagar.</p>
                </div>
                <img src="4155.png" alt="" onerror="this.style.display='none';" class="w-52 h-36 object-contain opacity-15 absolute right-4 -bottom-3 pointer-events-none">
            </div>

            <!-- Filtros de Categoria -->
            <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1">
                <button type="button" data-filter="ALL" onclick="setStoreFilter('ALL')" class="store-cat-btn px-4 py-2.5 rounded-xl text-xs font-sport font-bold bg-aguila-blue text-aguila-yellow shadow shrink-0">Todos</button>
                <button type="button" data-filter="Uniformes" onclick="setStoreFilter('Uniformes')" class="store-cat-btn px-4 py-2.5 rounded-xl text-xs font-sport font-bold bg-white text-slate-700 hover:bg-slate-50 shrink-0">Uniformes</button>
                <button type="button" data-filter="Entrenamiento" onclick="setStoreFilter('Entrenamiento')" class="store-cat-btn px-4 py-2.5 rounded-xl text-xs font-sport font-bold bg-white text-slate-700 hover:bg-slate-50 shrink-0">Entrenamiento</button>
                <button type="button" data-filter="Material" onclick="setStoreFilter('Material')" class="store-cat-btn px-4 py-2.5 rounded-xl text-xs font-sport font-bold bg-white text-slate-700 hover:bg-slate-50 shrink-0">Material</button>
            </div>

            <div id="store-items-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
        </section>

        <!-- ================================================================= -->
        <!-- PESTAÑA 4: MIS PEDIDOS                                            -->
        <!-- ================================================================= -->
        <section id="tab-orders" class="portal-tab hidden space-y-6">
            <div class="bg-white rounded-3xl p-6 sm:p-7 card-elevated">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-6">
                    <div>
                        <h2 class="font-sport font-black text-xl text-aguila-blue">Mis Pedidos de Uniformes y Material</h2>
                        <p class="text-xs text-slate-500">Revisa tallas, dorsales personalizados y estatus de entrega</p>
                    </div>
                    <button type="button" onclick="switchTab('store')" class="px-5 py-2.5 rounded-xl bg-aguila-yellow hover:bg-amber-300 text-aguila-blue font-sport font-black text-xs shadow">
                        + Elegir Más Artículos
                    </button>
                </div>
                <div id="client-orders-list" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- PESTAÑA 5: HORARIOS Y AVISOS OFICIALES                            -->
        <!-- ================================================================= -->
        <section id="tab-schedule" class="portal-tab hidden space-y-6">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <div class="bg-white rounded-3xl p-6 card-elevated border-t-8 border-aguila-blue space-y-4">
                    <div class="flex items-center gap-2.5">
                        <div class="w-10 h-10 rounded-xl bg-aguila-blue text-aguila-yellow flex items-center justify-center">
                            <i class="fa-solid fa-clock"></i>
                        </div>
                        <div>
                            <h3 class="font-sport font-black text-base text-aguila-blue">Horarios por Categoría</h3>
                            <p class="text-xs text-slate-500">Deportivo Coyuya • Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX</p>
                        </div>
                    </div>
                    <div id="portal-schedules-list" class="space-y-3"></div>
                </div>

                <div class="bg-white rounded-3xl p-6 card-elevated border-t-8 border-aguila-yellow space-y-4">
                    <div class="flex items-center gap-2.5">
                        <div class="w-10 h-10 rounded-xl bg-aguila-yellow text-aguila-blue flex items-center justify-center">
                            <i class="fa-solid fa-bullhorn"></i>
                        </div>
                        <div>
                            <h3 class="font-sport font-black text-base text-aguila-blue">Avisos y Comunicados</h3>
                            <p class="text-xs text-slate-500">Información oficial de la escuela</p>
                        </div>
                    </div>
                    <div id="portal-notices-list" class="space-y-3"></div>
                </div>
            </div>
        </section>
    </main>

    <!-- NAVEGACIÓN MÓVIL INFERIOR -->
    <nav class="lg:hidden fixed bottom-0 inset-x-0 bg-white border-t-2 border-slate-200 z-30 shadow-2xl px-1 py-1.5 flex justify-around items-center">
        <button type="button" data-tab="credential" onclick="switchTab('credential')" class="mobile-nav-btn flex flex-col items-center py-1 px-2 rounded-xl text-aguila-blue font-extrabold">
            <i class="fa-solid fa-id-card text-sm"></i>
            <span class="text-[10px] mt-0.5">Credencial</span>
        </button>
        <button type="button" data-tab="payments" onclick="switchTab('payments')" class="mobile-nav-btn flex flex-col items-center py-1 px-2 rounded-xl text-slate-400 font-semibold">
            <i class="fa-solid fa-receipt text-sm"></i>
            <span class="text-[10px] mt-0.5">Pagos</span>
        </button>
        <button type="button" data-tab="store" onclick="switchTab('store')" class="mobile-nav-btn flex flex-col items-center py-1 px-2 rounded-xl text-slate-400 font-semibold">
            <i class="fa-solid fa-shirt text-sm"></i>
            <span class="text-[10px] mt-0.5">Tienda</span>
        </button>
        <button type="button" data-tab="orders" onclick="switchTab('orders')" class="mobile-nav-btn flex flex-col items-center py-1 px-2 rounded-xl text-slate-400 font-semibold">
            <i class="fa-solid fa-box-open text-sm"></i>
            <span class="text-[10px] mt-0.5">Pedidos</span>
        </button>
        <button type="button" data-tab="schedule" onclick="switchTab('schedule')" class="mobile-nav-btn flex flex-col items-center py-1 px-2 rounded-xl text-slate-400 font-semibold">
            <i class="fa-solid fa-calendar-days text-sm"></i>
            <span class="text-[10px] mt-0.5">Avisos</span>
        </button>
    </nav>

    <!-- ===================================================================== -->
    <!-- MODALES Y DRAWER                                                      -->
    <!-- ===================================================================== -->

    <!-- Modal Alta / Edición de Perfil de Jugador -->
    <div id="player-form-modal" class="fixed inset-0 bg-slate-900/75 backdrop-blur-xs z-50 hidden items-center justify-center p-4 overflow-y-auto">
        <div class="bg-white rounded-3xl max-w-lg w-full overflow-hidden shadow-2xl border-t-8 border-aguila-blue my-4">
            <div class="p-5 bg-slate-50 border-b border-slate-100 flex items-center justify-between">
                <h3 id="pf-title" class="font-sport font-black text-lg text-aguila-blue">Registrar Jugador(a)</h3>
                <button type="button" onclick="closePlayerFormModal()" class="p-1.5 text-slate-400 hover:text-aguila-red"><i class="fa-solid fa-xmark text-xl"></i></button>
            </div>
            <form id="player-form" class="p-6 space-y-4">
                <input type="hidden" id="pf-edit-id">
                <div>
                    <label class="block text-xs font-bold text-slate-600 uppercase mb-1">Nombre Completo del Jugador(a) *</label>
                    <input type="text" id="pf-name" required placeholder="Ej. Mateo Hernández Cruz" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm font-bold">
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 uppercase mb-1">Categoría *</label>
                        <select id="pf-category" required class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm font-bold bg-white text-aguila-blue">
                            <option value="CAT. 2015-2016">CAT. 2015-2016</option>
                            <option value="CAT. 2017-2018">CAT. 2017-2018</option>
                            <option value="SUB-16">SUB-16</option>
                            <option value="SUB-14">SUB-14</option>
                            <option value="SUB-12">SUB-12</option>
                            <option value="SUB-10">SUB-10</option>
                            <option value="SUB-8">SUB-8</option>
                            <option value="FEMENIL">FEMENIL</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 uppercase mb-1">Número de Dorsal</label>
                        <input type="text" id="pf-jersey" maxlength="3" placeholder="Ej. 10" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm font-bold text-center">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 uppercase mb-1">Padre / Madre / Tutor *</label>
                        <input type="text" id="pf-tutor" required placeholder="Nombre del tutor" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 uppercase mb-1">Teléfono WhatsApp *</label>
                        <input type="tel" id="pf-phone" required placeholder="55 1234 5678" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-600 uppercase mb-1">Estatus de Mensualidad</label>
                    <select id="pf-status" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm font-bold bg-white">
                        <option value="Pendiente de Pago">Pendiente de Pago</option>
                        <option value="Comprobante en Revisión">Comprobante en Revisión</option>
                        <option value="Al Corriente">Al Corriente</option>
                    </select>
                </div>

                <button type="submit" class="w-full py-3.5 rounded-2xl bg-aguila-blue hover:bg-aguila-dark text-aguila-yellow font-sport font-black text-sm shadow-lg">
                    Guardar Perfil de Jugador
                </button>
            </form>
        </div>
    </div>

    <!-- Modal Selector Rápido de Jugador -->
    <div id="player-selector-modal" class="fixed inset-0 bg-slate-900/75 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full overflow-hidden shadow-2xl border-t-8 border-aguila-yellow">
            <div class="p-5 bg-slate-50 border-b border-slate-100 flex items-center justify-between">
                <h3 class="font-sport font-black text-lg text-aguila-blue">Seleccionar Jugador</h3>
                <button type="button" onclick="closePlayerSelectorModal()" class="p-1.5 text-slate-400 hover:text-aguila-red"><i class="fa-solid fa-xmark text-xl"></i></button>
            </div>
            <div class="p-5 space-y-4">
                <div id="selector-players-list" class="space-y-2 max-h-64 overflow-y-auto"></div>
                <button type="button" onclick="closePlayerSelectorModal(); openPlayerFormModal();" class="w-full py-3 rounded-xl bg-aguila-blue text-aguila-yellow font-sport font-black text-xs shadow flex items-center justify-center gap-2">
                    <i class="fa-solid fa-user-plus"></i> Registrar Nuevo Jugador
                </button>
            </div>
        </div>
    </div>

    <!-- Modal Personalizar Artículo y Agregar al Carrito -->
    <div id="item-custom-modal" class="fixed inset-0 bg-slate-900/75 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full overflow-hidden shadow-2xl border-t-8 border-aguila-yellow">
            <div class="p-5 bg-slate-50 border-b border-slate-100 flex items-center justify-between">
                <h3 id="icm-title" class="font-sport font-black text-lg text-aguila-blue">Configurar Artículo</h3>
                <button type="button" onclick="closeItemCustomModal()" class="p-1.5 text-slate-400 hover:text-aguila-red"><i class="fa-solid fa-xmark text-xl"></i></button>
            </div>
            <form id="item-custom-form" class="p-6 space-y-4">
                <input type="hidden" id="icm-product-id">
                <div class="flex items-center justify-between bg-blue-50 p-3.5 rounded-2xl">
                    <span id="icm-category" class="px-2.5 py-1 rounded-lg bg-aguila-blue text-aguila-yellow text-xs font-bold">Uniformes</span>
                    <span id="icm-price" class="font-sport font-black text-xl text-aguila-blue">$650 MXN</span>
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Talla o Presentación *</label>
                    <select id="icm-size" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm font-bold bg-white"></select>
                </div>

                <div id="icm-dorsal-row" class="grid grid-cols-3 gap-3">
                    <div class="col-span-2">
                        <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Nombre en Dorsal</label>
                        <input type="text" id="icm-dorsal-name" maxlength="16" placeholder="Ej. HERNÁNDEZ" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm uppercase font-semibold">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Número</label>
                        <input type="text" id="icm-dorsal-num" maxlength="2" placeholder="10" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:border-aguila-blue outline-none text-sm font-bold text-center">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-600 uppercase mb-1.5">Cantidad</label>
                    <input type="number" id="icm-qty" value="1" min="1" max="15" required class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm font-bold">
                </div>

                <button type="submit" class="w-full py-3.5 rounded-2xl bg-aguila-blue hover:bg-aguila-dark text-aguila-yellow font-sport font-black text-sm shadow-lg flex items-center justify-center gap-2">
                    <i class="fa-solid fa-cart-plus"></i> Agregar al Carrito
                </button>
            </form>
        </div>
    </div>

    <!-- Drawer del Carrito y Resumen de Pedido -->
    <div id="cart-drawer" class="fixed inset-0 bg-slate-900/75 backdrop-blur-xs z-50 hidden justify-end">
        <div class="bg-white w-full max-w-md h-full flex flex-col justify-between shadow-2xl">
            <div class="p-5 bg-aguila-blue text-white flex items-center justify-between border-b-4 border-aguila-yellow">
                <div class="flex items-center gap-2.5">
                    <i class="fa-solid fa-cart-shopping text-aguila-yellow text-xl"></i>
                    <h3 class="font-sport font-black text-lg">Carrito y Resumen</h3>
                </div>
                <button type="button" onclick="closeCartDrawer()" class="p-2 rounded-xl bg-white/10 hover:bg-aguila-red text-white">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <div id="cart-items-container" class="flex-1 p-5 overflow-y-auto space-y-3"></div>

            <div class="p-5 bg-slate-50 border-t border-slate-200 space-y-3">
                <div class="flex items-center justify-between font-sport font-black text-aguila-blue">
                    <span class="text-sm">Total del Pedido:</span>
                    <span id="cart-total-amount" class="text-2xl">$0 MXN</span>
                </div>

                <div>
                    <label class="block text-[11px] font-bold text-slate-500 uppercase mb-1">Resumen del Pedido</label>
                    <textarea id="cart-summary-preview" rows="3" readonly class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white text-[11px] font-mono text-slate-700"></textarea>
                </div>

                <button type="button" onclick="copyOrderSummary()" class="w-full py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold text-xs flex items-center justify-center gap-2">
                    <i class="fa-regular fa-copy"></i> Copiar Resumen del Pedido
                </button>

                <button type="button" onclick="submitClientOrder()" class="w-full py-3.5 rounded-2xl bg-aguila-red hover:bg-aguila-crimson text-white font-sport font-black text-sm shadow-lg flex items-center justify-center gap-2">
                    <i class="fa-solid fa-check-circle"></i> Registrar Pedido
                </button>
            </div>
        </div>
    </div>

    <!-- Modal Visor de Comprobante -->
    <div id="receipt-viewer-modal" class="fixed inset-0 bg-slate-900/85 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-lg w-full overflow-hidden shadow-2xl">
            <div class="p-4 bg-aguila-blue text-white flex items-center justify-between">
                <h4 id="rv-title" class="font-sport font-bold text-sm text-aguila-yellow">Comprobante de Pago</h4>
                <button type="button" onclick="closeReceiptViewer()" class="p-1.5 rounded-lg bg-white/10 hover:bg-aguila-red"><i class="fa-solid fa-xmark"></i></button>
            </div>
            <div class="p-5 bg-slate-100 flex items-center justify-center max-h-[68vh] overflow-auto">
                <img id="rv-img" src="" alt="Comprobante ampliado" class="max-w-full max-h-[58vh] rounded-xl shadow object-contain">
            </div>
            <div id="rv-meta" class="p-4 bg-white text-xs text-slate-600 border-t border-slate-200"></div>
        </div>
    </div>

    <!-- Notificaciones Toast -->
    <div id="toast-stack" class="fixed bottom-20 lg:bottom-6 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- LOGICA PRINCIPAL Y SINCRONIZACION FIREBASE / LOCALSTORAGE -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, collection, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Claves compartidas con el Panel de Administracion
        const PREFIX = 'aguila_gym_db_v1';
        const STORAGE_KEYS = {
            PLAYERS: `${PREFIX}_students`,
            PAYMENTS: `${PREFIX}_payments`,
            PRODUCTS: `${PREFIX}_products`,
            ORDERS: `${PREFIX}_orders`,
            SCHEDULE: `${PREFIX}_schedule`,
            NOTICES: `${PREFIX}_notices`,
            ACTIVE_PLAYER: `${PREFIX}_client_session_id`,
            CART: `${PREFIX}_client_cart`,
            MODE: `${PREFIX}_app_mode`,
            FIREBASE_CFG: `${PREFIX}_firebase_config`
        };

        // Inicia directamente en Modo No Demo (Produccion) desde el primer cargue
        if (!localStorage.getItem(STORAGE_KEYS.MODE)) {
            localStorage.setItem(STORAGE_KEYS.MODE, 'production');
        }

        function isNoDemoMode() {
            return localStorage.getItem(STORAGE_KEYS.MODE) !== 'demo';
        }

        function todayISO(offset = 0) {
            const d = new Date();
            d.setDate(d.getDate() + offset);
            return d.toISOString().split('T')[0];
        }

        function getEmptyStateData() {
            return {
                players: [],
                payments: [],
                products: [
                    { id: 'prod-101', name: 'Uniforme Local Oficial Águilas Iztacalco', price: 650, category: 'Uniformes', sizes: ['6', '8', '10', '12', '14', '16', 'CH', 'M', 'G', 'XL'], customizable: true, available: true, description: 'Jersey oficial amarillo y azul rey con short y calcetas.', icon: 'fa-shirt', gradient: 'from-aguila-blue to-aguila-royal' },
                    { id: 'prod-102', name: 'Uniforme Visitante Oficial', price: 650, category: 'Uniformes', sizes: ['6', '8', '10', '12', '14', '16', 'CH', 'M', 'G', 'XL'], customizable: true, available: true, description: 'Conjunto azul rey con vivos rojos para partidos y torneos.', icon: 'fa-shirt', gradient: 'from-aguila-red to-aguila-dark' },
                    { id: 'prod-103', name: 'Sudadera de Entrenamiento Águilas', price: 580, category: 'Entrenamiento', sizes: ['8', '10', '12', '14', '16', 'CH', 'M', 'G', 'XL'], customizable: true, available: true, description: 'Sudadera deportiva ligera para entrenamientos en Deportivo Coyuya.', icon: 'fa-vest', gradient: 'from-aguila-royal to-slate-800' },
                    { id: 'prod-104', name: 'Balón Oficial de Entrenamiento', price: 390, category: 'Material', sizes: ['No. 4', 'No. 5'], customizable: false, available: true, description: 'Balón resistente para práctica y trabajo técnico en cancha.', icon: 'fa-futbol', gradient: 'from-amber-500 to-aguila-red' },
                    { id: 'prod-105', name: 'Espinilleras y Calcetas Deportivas', price: 240, category: 'Material', sizes: ['CH', 'M', 'G'], customizable: false, available: true, description: 'Protección anatómica + calcetas largas para entrenamiento y partido.', icon: 'fa-shield-halved', gradient: 'from-emerald-600 to-aguila-blue' },
                    { id: 'prod-106', name: 'Mochila Deportiva Águilas Iztacalco', price: 420, category: 'Material', sizes: ['Unitalla'], customizable: false, available: true, description: 'Compartimento principal y espacio para tachones o balón.', icon: 'fa-bag-shopping', gradient: 'from-aguila-blue to-blue-900' }
                ],
                orders: [],
                schedule: {
                    'CAT. 2015-2016': { days: 'Lunes a Jueves', time: '16:30 - 18:00 hrs', field: 'Deportivo Coyuya, Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX' },
                    'CAT. 2017-2018': { days: 'Lunes a Jueves', time: '16:00 - 17:30 hrs', field: 'Deportivo Coyuya, Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX' },
                    'SUB-16': { days: 'Martes y Jueves', time: '18:00 - 19:30 hrs', field: 'Deportivo Coyuya, Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX' },
                    'SUB-14': { days: 'Martes y Jueves', time: '17:30 - 19:00 hrs', field: 'Deportivo Coyuya, Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX' },
                    'SUB-12': { days: 'Lunes y Miércoles', time: '16:30 - 18:00 hrs', field: 'Deportivo Coyuya, Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX' },
                    'SUB-10': { days: 'Lunes y Miércoles', time: '16:00 - 17:30 hrs', field: 'Deportivo Coyuya, Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX' },
                    'SUB-8': { days: 'Martes y Jueves', time: '16:00 - 17:15 hrs', field: 'Deportivo Coyuya, Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX' },
                    'FEMENIL': { days: 'Miércoles y Viernes', time: '17:00 - 18:30 hrs', field: 'Deportivo Coyuya, Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX' }
                },
                notices: []
            };
        }

        function getDemoStateData() {
            const sampleSvg = "data:image/svg+xml;utf8," + encodeURIComponent(`
                <svg xmlns="http://www.w3.org/2000/svg" width="360" height="440" viewBox="0 0 360 440">
                    <rect width="360" height="440" fill="#f8fafc" rx="16"/>
                    <rect x="20" y="20" width="320" height="72" fill="#002B7F" rx="12"/>
                    <text x="180" y="52" fill="#FFD100" font-family="Arial" font-weight="bold" font-size="18" text-anchor="middle">COMPROBANTE DEMO</text>
                    <text x="180" y="74" fill="#ffffff" font-family="Arial" font-size="11" text-anchor="middle">Águilas Iztacalco • Deportivo Coyuya</text>
                    <text x="35" y="135" fill="#0f172a" font-family="Arial" font-weight="bold" font-size="28">$850.00 MXN</text>
                    <text x="35" y="175" fill="#334155" font-family="Arial" font-size="12">Concepto: Mensualidad</text>
                    <text x="35" y="202" fill="#334155" font-family="Arial" font-size="12">Folio: DEMO-88421</text>
                </svg>
            `);
            const base = getEmptyStateData();
            return {
                ...base,
                players: [
                    { id: 'pl-demo-1', folio: 'AI-201', name: 'Mateo Hernández Cruz', category: 'CAT. 2015-2016', jersey: '10', tutor: 'Roberto Hernández', phone: '55 4821 9034', status: 'Al Corriente' },
                    { id: 'pl-demo-2', folio: 'AI-202', name: 'Sofía Valentina Ruiz', category: 'FEMENIL', jersey: '7', tutor: 'Fernando Ruiz', phone: '55 6732 8890', status: 'Comprobante en Revisión' }
                ],
                payments: [
                    { id: 'PAG-DEMO-1', playerId: 'pl-demo-1', folio: 'AI-201', playerName: 'Mateo Hernández Cruz', category: 'CAT. 2015-2016', concept: 'Mensualidad', amount: 850, date: todayISO(-2), method: 'Transferencia SPEI', reference: 'DEMO-88421', status: 'Aprobado', imageData: sampleSvg }
                ],
                orders: [
                    {
                        id: 'PED-DEMO-1',
                        playerId: 'pl-demo-1',
                        folio: 'AI-201',
                        playerName: 'Mateo Hernández Cruz',
                        category: 'CAT. 2015-2016',
                        date: todayISO(-1),
                        total: 650,
                        status: 'En preparación',
                        items: [{ productId: 'prod-101', name: 'Uniforme Local Oficial Águilas Iztacalco', size: '12', dorsalName: 'HERNÁNDEZ', dorsalNum: '10', qty: 1, price: 650 }]
                    }
                ],
                notices: [
                    { id: 'not-demo-1', title: 'Entrenamientos en Deportivo Coyuya', date: todayISO(-1), body: 'Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX. Presentarse 15 minutos antes con hidratación.' }
                ]
            };
        }

        const state = {
            data: isNoDemoMode() ? getEmptyStateData() : getDemoStateData(),
            activePlayerId: localStorage.getItem(STORAGE_KEYS.ACTIVE_PLAYER) || '',
            cart: [],
            storeCategory: 'ALL',
            receiptImageBase64: '',
            receiptFileMeta: '',
            firestore: null,
            appId: typeof __app_id !== 'undefined' ? __app_id : 'aguilas-iztacalco-portal'
        };

        try {
            const parsedCart = JSON.parse(localStorage.getItem(STORAGE_KEYS.CART) || '[]');
            if (Array.isArray(parsedCart)) state.cart = parsedCart;
        } catch (err) {
            state.cart = [];
        }

        function persistLocalState() {
            try {
                localStorage.setItem(STORAGE_KEYS.PLAYERS, JSON.stringify(state.data.players));
                localStorage.setItem(STORAGE_KEYS.PAYMENTS, JSON.stringify(state.data.payments));
                localStorage.setItem(STORAGE_KEYS.PRODUCTS, JSON.stringify(state.data.products));
                localStorage.setItem(STORAGE_KEYS.ORDERS, JSON.stringify(state.data.orders));
                localStorage.setItem(STORAGE_KEYS.SCHEDULE, JSON.stringify(state.data.schedule));
                localStorage.setItem(STORAGE_KEYS.NOTICES, JSON.stringify(state.data.notices));
                localStorage.setItem(STORAGE_KEYS.CART, JSON.stringify(state.cart));
                if (state.activePlayerId) {
                    localStorage.setItem(STORAGE_KEYS.ACTIVE_PLAYER, state.activePlayerId);
                }
            } catch (err) {
                showToast('No se pudo guardar localmente (límite de espacio en navegador)', 'error');
            }
        }

        async function syncItemToFirestore(collectionKey, docId, payload) {
            if (!state.firestore || !docId) return;
            try {
                const ref = doc(state.firestore, 'artifacts', state.appId, 'public', 'data', `${PREFIX}_${collectionKey}`, String(docId));
                await setDoc(ref, payload, { merge: true });
            } catch (err) {
                console.warn('Respaldo local activo:', err.message);
            }
        }

        function loadFromLocalStorage() {
            const noDemo = isNoDemoMode();
            const fallback = noDemo ? getEmptyStateData() : getDemoStateData();
            try {
                state.data.players = JSON.parse(localStorage.getItem(STORAGE_KEYS.PLAYERS)) ?? fallback.players;
                state.data.payments = JSON.parse(localStorage.getItem(STORAGE_KEYS.PAYMENTS)) ?? fallback.payments;
                state.data.products = JSON.parse(localStorage.getItem(STORAGE_KEYS.PRODUCTS)) ?? fallback.products;
                state.data.orders = JSON.parse(localStorage.getItem(STORAGE_KEYS.ORDERS)) ?? fallback.orders;
                state.data.schedule = JSON.parse(localStorage.getItem(STORAGE_KEYS.SCHEDULE)) ?? fallback.schedule;
                state.data.notices = JSON.parse(localStorage.getItem(STORAGE_KEYS.NOTICES)) ?? fallback.notices;
            } catch (err) {
                state.data = fallback;
            }

            if (!state.activePlayerId && state.data.players.length > 0) {
                state.activePlayerId = state.data.players[0].id;
            } else if (state.activePlayerId && !state.data.players.some(p => p.id === state.activePlayerId)) {
                state.activePlayerId = state.data.players[0]?.id || '';
            }
        }

        async function initSyncLayer() {
            loadFromLocalStorage();
            try {
                const rawFb = (typeof __firebase_config !== 'undefined' && __firebase_config)
                    ? __firebase_config
                    : (localStorage.getItem(STORAGE_KEYS.FIREBASE_CFG) || '');
                if (rawFb) {
                    const cfg = JSON.parse(rawFb);
                    const app = initializeApp(cfg);
                    const auth = getAuth(app);
                    const db = getFirestore(app);
                    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                        await signInWithCustomToken(auth, __initial_auth_token);
                    } else {
                        await signInAnonymously(auth);
                    }
                    state.firestore = db;
                    document.getElementById('sync-status-label').textContent = 'Conectado en tiempo real • Deportivo Coyuya, Iztacalco';

                    const cols = ['students', 'payments', 'products', 'orders', 'notices'];
                    const stateMap = { students: 'players', payments: 'payments', products: 'products', orders: 'orders', notices: 'notices' };
                    cols.forEach(cName => {
                        const colRef = collection(db, 'artifacts', state.appId, 'public', 'data', `${PREFIX}_${cName}`);
                        onSnapshot(colRef, (snap) => {
                            if (!snap.empty) {
                                const rows = [];
                                snap.forEach(d => rows.push(d.data()));
                                state.data[stateMap[cName]] = rows;
                                persistLocalState();
                                renderAll();
                            }
                        });
                    });
                }
            } catch (err) {
                console.warn('Operación local activa:', err.message);
            }

            window.addEventListener('storage', (e) => {
                if (e.key && e.key.startsWith(PREFIX)) {
                    loadFromLocalStorage();
                    renderAll();
                }
            });
        }

        // Alterna entre Modo No Demo (Produccion) y Modo Demo
        window.toggleAppMode = function() {
            const goingToDemo = isNoDemoMode();
            localStorage.setItem(STORAGE_KEYS.MODE, goingToDemo ? 'demo' : 'production');
            state.data = goingToDemo ? getDemoStateData() : getEmptyStateData();
            state.activePlayerId = state.data.players[0]?.id || '';
            state.cart = [];
            persistLocalState();
            renderAll();
            showToast(goingToDemo ? 'Modo Demo activado con registros de ejemplo' : 'Modo No Demo (Producción) activado');
        };

        // Navegacion entre pestanas
        window.switchTab = function(tabName) {
            document.querySelectorAll('.portal-tab').forEach(sec => sec.classList.add('hidden'));
            const target = document.getElementById(`tab-${tabName}`);
            if (target) target.classList.remove('hidden');

            document.querySelectorAll('.desktop-nav-btn').forEach(btn => {
                const active = btn.dataset.tab === tabName;
                btn.className = active
                    ? 'desktop-nav-btn px-3.5 py-2.5 rounded-xl font-sport font-bold text-xs bg-aguila-yellow text-aguila-blue shadow transition-all flex items-center gap-2'
                    : 'desktop-nav-btn px-3.5 py-2.5 rounded-xl font-sport font-bold text-xs text-white hover:bg-white/15 transition-all flex items-center gap-2';
            });

            document.querySelectorAll('.mobile-nav-btn').forEach(btn => {
                const active = btn.dataset.tab === tabName;
                btn.className = active
                    ? 'mobile-nav-btn flex flex-col items-center py-1 px-2 rounded-xl text-aguila-blue font-extrabold'
                    : 'mobile-nav-btn flex flex-col items-center py-1 px-2 rounded-xl text-slate-400 font-semibold';
            });

            window.scrollTo({ top: 0, behavior: 'smooth' });
        };

        function getActivePlayer() {
            if (!state.data.players.length) return null;
            return state.data.players.find(p => p.id === state.activePlayerId) || state.data.players[0];
        }

        function renderModePill() {
            const btn = document.getElementById('mode-toggle-btn');
            const noDemo = isNoDemoMode();
            if (!btn) return;
            btn.textContent = noDemo ? 'Modo No Demo (Producción)' : 'Modo Demo';
            btn.className = noDemo
                ? 'px-2.5 py-0.5 rounded-full bg-emerald-400 text-aguila-dark text-[10px] font-black uppercase cursor-pointer shadow-xs'
                : 'px-2.5 py-0.5 rounded-full bg-aguila-yellow text-aguila-blue text-[10px] font-black uppercase cursor-pointer shadow-xs';

            const banner = document.getElementById('empty-production-banner');
            if (banner) {
                banner.classList.toggle('hidden', !(noDemo && state.data.players.length === 0));
            }
        }

        function renderQrMatrix(containerId, seedText) {
            const box = document.getElementById(containerId);
            if (!box) return;
            const size = 9;
            let hash = 0;
            for (let i = 0; i < seedText.length; i++) {
                hash = ((hash << 5) - hash) + seedText.charCodeAt(i);
                hash |= 0;
            }
            let rects = '';
            for (let r = 0; r < size; r++) {
                for (let c = 0; c < size; c++) {
                    const isCorner = (r < 2 && c < 2) || (r < 2 && c >= size - 2) || (r >= size - 2 && c < 2);
                    const bit = isCorner || (((Math.abs(hash) + r * 7 + c * 13) % 3) === 0);
                    if (bit) {
                        rects += `<rect x="${c * 10}" y="${r * 10}" width="9" height="9" rx="1.5" fill="#002B7F"/>`;
                    }
                }
            }
            box.innerHTML = `<svg viewBox="0 0 90 90" class="w-full h-full">${rects}</svg>`;
        }

        function getStatusStyle(status) {
            if (status === 'Al Corriente' || status === 'Aprobado') {
                return { badge: 'bg-emerald-100 text-emerald-800 border-emerald-300', credText: 'text-emerald-300', credBox: 'bg-emerald-500/20 border-emerald-400/50' };
            }
            if (status === 'Comprobante en Revisión' || status === 'En Revisión') {
                return { badge: 'bg-amber-100 text-amber-800 border-amber-300', credText: 'text-aguila-yellow', credBox: 'bg-amber-400/20 border-amber-300/50' };
            }
            return { badge: 'bg-rose-100 text-rose-800 border-rose-300', credText: 'text-rose-200', credBox: 'bg-rose-500/20 border-rose-400/50' };
        }

        function renderCredentialAndPlayers() {
            const player = getActivePlayer();
            const headerBtnLabel = document.getElementById('header-active-player');
            if (headerBtnLabel) {
                headerBtnLabel.textContent = player ? player.name.split(' ')[0] : 'Registrar';
            }

            if (!player) {
                document.getElementById('cred-player-name').textContent = 'Sin jugador registrado';
                document.getElementById('cred-player-folio').textContent = '---';
                document.getElementById('cred-player-cat').textContent = '---';
                document.getElementById('cred-player-jersey').textContent = 'S/N';
                document.getElementById('cred-player-meta').textContent = 'Registra un jugador para generar su credencial • Deportivo Coyuya, Iztacalco';
                document.getElementById('cred-status-label').textContent = 'SIN REGISTRO';
                document.getElementById('cred-qr-tag').textContent = 'IZTACALCO';
                renderQrMatrix('cred-qr-box', 'AGUILAS-IZTACALCO');
            } else {
                const st = getStatusStyle(player.status);
                document.getElementById('cred-player-name').textContent = player.name;
                document.getElementById('cred-player-folio').textContent = player.folio;
                document.getElementById('cred-player-cat').textContent = player.category;
                document.getElementById('cred-player-jersey').textContent = player.jersey ? `#${player.jersey}` : 'S/N';
                document.getElementById('cred-player-meta').textContent = `Tutor: ${player.tutor} • Tel: ${player.phone} • Deportivo Coyuya, Iztacalco`;
                const statusLbl = document.getElementById('cred-status-label');
                statusLbl.textContent = player.status.toUpperCase();
                statusLbl.className = `font-sport font-black text-xs sm:text-sm ${st.credText}`;
                document.getElementById('cred-status-box').className = `px-3.5 py-2 rounded-2xl border text-right ${st.credBox}`;
                document.getElementById('cred-qr-tag').textContent = player.folio;
                renderQrMatrix('cred-qr-box', `${player.folio}-${player.name}`);
            }

            const listEl = document.getElementById('players-profiles-list');
            if (!state.data.players.length) {
                listEl.innerHTML = `
                    <div class="p-6 rounded-2xl border-2 border-dashed border-slate-200 text-center space-y-2">
                        <p class="text-xs font-bold text-slate-600">Aún no hay perfiles de jugadores registrados</p>
                        <button type="button" onclick="openPlayerFormModal()" class="px-4 py-2 rounded-xl bg-aguila-yellow text-aguila-blue font-sport font-black text-xs">+ Registrar Jugador</button>
                    </div>
                `;
            } else {
                listEl.innerHTML = state.data.players.map(p => {
                    const isSelected = player && p.id === player.id;
                    const badge = getStatusStyle(p.status).badge;
                    return `
                        <div class="p-3.5 rounded-2xl border ${isSelected ? 'border-aguila-blue bg-blue-50/70' : 'border-slate-200 bg-white'} flex items-center justify-between gap-3 transition-all">
                            <button type="button" onclick="selectActivePlayer('${p.id}')" class="text-left flex-1 min-w-0">
                                <div class="flex items-center gap-2 flex-wrap">
                                    <span class="font-sport font-extrabold text-sm text-aguila-blue truncate">${escapeHtml(p.name)}</span>
                                    ${isSelected ? '<span class="px-2 py-0.5 rounded bg-aguila-yellow text-aguila-blue text-[10px] font-black">ACTIVO</span>' : ''}
                                </div>
                                <div class="flex items-center gap-2 mt-1 flex-wrap text-[11px] text-slate-500">
                                    <span class="font-mono font-bold text-slate-700">${escapeHtml(p.folio)}</span>
                                    <span>•</span>
                                    <span class="font-bold text-aguila-blue">${escapeHtml(p.category)}</span>
                                    ${p.jersey ? `<span>• Dorsal #${escapeHtml(p.jersey)}</span>` : ''}
                                </div>
                                <span class="inline-block mt-1.5 px-2.5 py-0.5 rounded-full border text-[10px] font-extrabold ${badge}">${escapeHtml(p.status)}</span>
                            </button>
                            <button type="button" onclick="openPlayerFormModal('${p.id}')" title="Editar jugador" class="p-2.5 rounded-xl bg-slate-100 hover:bg-aguila-blue hover:text-aguila-yellow text-slate-600 transition-colors shrink-0">
                                <i class="fa-solid fa-pen"></i>
                            </button>
                        </div>
                    `;
                }).join('');
            }

            // Sincronizar selector de jugador en formulario de comprobantes
            const recSelect = document.getElementById('rec-player-select');
            if (recSelect) {
                if (!state.data.players.length) {
                    recSelect.innerHTML = '<option value="">Registra un jugador primero</option>';
                } else {
                    recSelect.innerHTML = state.data.players.map(p =>
                        `<option value="${p.id}" ${player && p.id === player.id ? 'selected' : ''}>${escapeHtml(p.name)} (${escapeHtml(p.category)} • ${escapeHtml(p.folio)})</option>`
                    ).join('');
                }
            }
        }

        window.selectActivePlayer = function(playerId) {
            state.activePlayerId = playerId;
            persistLocalState();
            renderCredentialAndPlayers();
            renderReceiptsSection();
            renderOrdersSection();
            showToast('Jugador activo actualizado');
        };

        window.openPlayerFormModal = function(editId = '') {
            const modal = document.getElementById('player-form-modal');
            const form = document.getElementById('player-form');
            form.reset();
            document.getElementById('pf-edit-id').value = '';
            document.getElementById('pf-title').textContent = 'Registrar Jugador(a)';

            if (editId) {
                const target = state.data.players.find(p => p.id === editId);
                if (target) {
                    document.getElementById('pf-title').textContent = 'Editar Perfil de Jugador(a)';
                    document.getElementById('pf-edit-id').value = target.id;
                    document.getElementById('pf-name').value = target.name;
                    document.getElementById('pf-category').value = target.category;
                    document.getElementById('pf-jersey').value = target.jersey || '';
                    document.getElementById('pf-tutor').value = target.tutor;
                    document.getElementById('pf-phone').value = target.phone;
                    document.getElementById('pf-status').value = target.status;
                }
            }
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        };

        window.closePlayerFormModal = function() {
            const modal = document.getElementById('player-form-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        };

        document.getElementById('player-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const editId = document.getElementById('pf-edit-id').value.trim();
            const name = document.getElementById('pf-name').value.trim();
            const category = document.getElementById('pf-category').value;
            const jersey = document.getElementById('pf-jersey').value.trim();
            const tutor = document.getElementById('pf-tutor').value.trim();
            const phone = document.getElementById('pf-phone').value.trim();
            const status = document.getElementById('pf-status').value;

            if (!name || !tutor || !phone) {
                showToast('Completa los campos obligatorios del jugador', 'warning');
                return;
            }

            if (editId) {
                const idx = state.data.players.findIndex(p => p.id === editId);
                if (idx !== -1) {
                    state.data.players[idx] = { ...state.data.players[idx], name, category, jersey, tutor, phone, status };
                    syncItemToFirestore('students', editId, state.data.players[idx]);
                    showToast('Perfil actualizado correctamente');
                }
            } else {
                const num = Math.floor(200 + Math.random() * 799);
                const newPlayer = {
                    id: `pl-${Date.now()}`,
                    folio: `AI-${num}`,
                    name,
                    category,
                    jersey,
                    tutor,
                    phone,
                    status
                };
                state.data.players.unshift(newPlayer);
                state.activePlayerId = newPlayer.id;
                syncItemToFirestore('students', newPlayer.id, newPlayer);
                showToast(`Jugador(a) ${name} registrado con matrícula ${newPlayer.folio}`);
            }

            persistLocalState();
            closePlayerFormModal();
            renderAll();
        });

        window.openPlayerSelectorModal = function() {
            const modal = document.getElementById('player-selector-modal');
            const list = document.getElementById('selector-players-list');
            const active = getActivePlayer();

            if (!state.data.players.length) {
                list.innerHTML = '<p class="text-xs text-slate-500 text-center py-4">No hay jugadores registrados aún.</p>';
            } else {
                list.innerHTML = state.data.players.map(p => `
                    <button type="button" onclick="selectActivePlayer('${p.id}'); closePlayerSelectorModal();" class="w-full p-3 rounded-2xl border ${active && active.id === p.id ? 'border-aguila-blue bg-blue-50' : 'border-slate-200 hover:bg-slate-50'} text-left flex items-center justify-between">
                        <div>
                            <div class="font-sport font-extrabold text-sm text-aguila-blue">${escapeHtml(p.name)}</div>
                            <div class="text-[11px] text-slate-500">${escapeHtml(p.category)} • ${escapeHtml(p.folio)}</div>
                        </div>
                        <i class="fa-solid fa-chevron-right text-slate-400 text-xs"></i>
                    </button>
                `).join('');
            }
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        };

        window.closePlayerSelectorModal = function() {
            const modal = document.getElementById('player-selector-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        };

        // Comprobantes de pago y vista previa real
        window.suggestConceptAmount = function() {
            const concept = document.getElementById('rec-concept-select').value;
            const amountInput = document.getElementById('rec-amount-input');
            const map = {
                'Mensualidad': 850,
                'Inscripción': 600,
                'Uniforme / Material': 650,
                'Torneo / Arbitraje': 250
            };
            if (map[concept]) amountInput.value = map[concept];
        };

        window.copyClabeCode = function() {
            const clabe = document.getElementById('payment-clabe-display').textContent.trim();
            const temp = document.createElement('textarea');
            temp.value = clabe;
            document.body.appendChild(temp);
            temp.select();
            document.execCommand('copy');
            document.body.removeChild(temp);
            showToast('CLABE copiada al portapapeles');
        };

        window.handleReceiptFileChange = function(event) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;
            if (!file.type.startsWith('image/')) {
                showToast('Selecciona una imagen válida (JPG, PNG o WEBP)', 'warning');
                return;
            }

            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement('canvas');
                    const maxDim = 1100;
                    let width = img.width;
                    let height = img.height;
                    if (width > maxDim || height > maxDim) {
                        if (width > height) {
                            height = Math.round((height * maxDim) / width);
                            width = maxDim;
                        } else {
                            width = Math.round((width * maxDim) / height);
                            height = maxDim;
                        }
                    }
                    canvas.width = width;
                    canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);
                    state.receiptImageBase64 = canvas.toDataURL('image/jpeg', 0.82);
                    state.receiptFileMeta = `${file.name} (${Math.round(file.size / 1024)} KB)`;

                    document.getElementById('rec-empty-state').classList.add('hidden');
                    document.getElementById('rec-preview-state').classList.remove('hidden');
                    document.getElementById('rec-preview-img').src = state.receiptImageBase64;
                    document.getElementById('rec-preview-meta').textContent = `Archivo listo: ${state.receiptFileMeta}`;
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        };

        const dropzone = document.getElementById('rec-dropzone');
        ['dragenter', 'dragover'].forEach(evt => {
            dropzone.addEventListener(evt, (e) => {
                e.preventDefault();
                dropzone.classList.add('dropzone-active');
            });
        });
        ['dragleave', 'drop'].forEach(evt => {
            dropzone.addEventListener(evt, (e) => {
                e.preventDefault();
                dropzone.classList.remove('dropzone-active');
            });
        });
        dropzone.addEventListener('drop', (e) => {
            const droppedFile = e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files[0];
            if (droppedFile) {
                handleReceiptFileChange({ target: { files: [droppedFile] } });
            }
        });

        document.getElementById('receipt-upload-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const playerId = document.getElementById('rec-player-select').value;
            const player = state.data.players.find(p => p.id === playerId);
            if (!player) {
                showToast('Primero registra o selecciona un jugador', 'warning');
                return;
            }
            if (!state.receiptImageBase64) {
                showToast('Adjunta la imagen o captura del comprobante de pago', 'warning');
                return;
            }

            const concept = document.getElementById('rec-concept-select').value;
            const amount = parseFloat(document.getElementById('rec-amount-input').value) || 0;
            const date = document.getElementById('rec-date-input').value || todayISO(0);
            const method = document.getElementById('rec-method-select').value;
            const reference = document.getElementById('rec-ref-input').value.trim();

            const paymentRecord = {
                id: `PAG-${Date.now().toString().slice(-6)}`,
                playerId: player.id,
                folio: player.folio,
                playerName: player.name,
                category: player.category,
                concept,
                amount,
                date,
                method,
                reference,
                status: 'En Revisión',
                imageData: state.receiptImageBase64
            };

            state.data.payments.unshift(paymentRecord);
            player.status = 'Comprobante en Revisión';
            state.activePlayerId = player.id;

            syncItemToFirestore('payments', paymentRecord.id, paymentRecord);
            syncItemToFirestore('students', player.id, player);
            persistLocalState();

            // Limpiar formulario y vista previa
            document.getElementById('rec-ref-input').value = '';
            document.getElementById('rec-file-input').value = '';
            state.receiptImageBase64 = '';
            state.receiptFileMeta = '';
            document.getElementById('rec-preview-state').classList.add('hidden');
            document.getElementById('rec-empty-state').classList.remove('hidden');

            renderAll();
            showToast('Comprobante enviado correctamente');
        });

        function renderReceiptsSection() {
            const listEl = document.getElementById('receipts-history-list');
            const active = getActivePlayer();
            const items = active
                ? state.data.payments.filter(p => p.playerId === active.id)
                : state.data.payments;

            if (!items.length) {
                listEl.innerHTML = `
                    <div class="p-8 rounded-2xl border-2 border-dashed border-slate-200 text-center text-xs text-slate-400">
                        No hay comprobantes registrados todavía.
                    </div>
                `;
                return;
            }

            listEl.innerHTML = items.map(rec => {
                const st = getStatusStyle(rec.status);
                return `
                    <div class="p-4 rounded-2xl border border-slate-200 bg-slate-50/60 flex items-center justify-between gap-3">
                        <div class="flex items-center gap-3 min-w-0">
                            <button type="button" onclick="openReceiptViewer('${rec.id}')" class="w-14 h-16 rounded-xl overflow-hidden border border-slate-300 bg-white shrink-0 shadow-2xs">
                                <img src="${rec.imageData}" alt="Comprobante" class="w-full h-full object-cover">
                            </button>
                            <div class="min-w-0">
                                <div class="flex items-center gap-2 flex-wrap">
                                    <span class="font-sport font-extrabold text-sm text-aguila-blue truncate">${escapeHtml(rec.concept)}</span>
                                    <span class="px-2 py-0.5 rounded-full border text-[10px] font-extrabold ${st.badge}">${escapeHtml(rec.status)}</span>
                                </div>
                                <div class="text-xs font-extrabold text-slate-800 mt-0.5">$${Number(rec.amount).toLocaleString('es-MX')} MXN • <span class="font-normal text-slate-500">${escapeHtml(rec.method)}</span></div>
                                <div class="text-[11px] text-slate-500">${escapeHtml(rec.date)} ${rec.reference ? `• Ref: ${escapeHtml(rec.reference)}` : ''}</div>
                            </div>
                        </div>
                        <button type="button" onclick="openReceiptViewer('${rec.id}')" class="px-3 py-2 rounded-xl bg-white hover:bg-aguila-blue hover:text-aguila-yellow border border-slate-200 text-xs font-bold text-aguila-blue shrink-0 transition-colors">
                            Ver
                        </button>
                    </div>
                `;
            }).join('');
        }

        window.openReceiptViewer = function(paymentId) {
            const rec = state.data.payments.find(p => p.id === paymentId);
            if (!rec) return;
            document.getElementById('rv-title').textContent = `${rec.concept} • ${rec.playerName}`;
            document.getElementById('rv-img').src = rec.imageData;
            document.getElementById('rv-meta').innerHTML = `
                <strong>Folio:</strong> ${escapeHtml(rec.id)} &nbsp;|&nbsp;
                <strong>Monto:</strong> $${Number(rec.amount).toLocaleString('es-MX')} MXN &nbsp;|&nbsp;
                <strong>Estatus:</strong> ${escapeHtml(rec.status)}
                ${rec.reference ? `<br><strong>Referencia:</strong> ${escapeHtml(rec.reference)}` : ''}
            `;
            const modal = document.getElementById('receipt-viewer-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        };

        window.closeReceiptViewer = function() {
            const modal = document.getElementById('receipt-viewer-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        };

        // Tienda de uniformes y material deportivo
        window.setStoreFilter = function(cat) {
            state.storeCategory = cat;
            document.querySelectorAll('.store-cat-btn').forEach(btn => {
                const active = btn.dataset.filter === cat;
                btn.className = active
                    ? 'store-cat-btn px-4 py-2.5 rounded-xl text-xs font-sport font-bold bg-aguila-blue text-aguila-yellow shadow shrink-0'
                    : 'store-cat-btn px-4 py-2.5 rounded-xl text-xs font-sport font-bold bg-white text-slate-700 hover:bg-slate-50 shrink-0';
            });
            renderStoreCatalog();
        };

        function renderStoreCatalog() {
            const grid = document.getElementById('store-items-grid');
            const availableItems = state.data.products.filter(p => p.available !== false);
            const filtered = state.storeCategory === 'ALL'
                ? availableItems
                : availableItems.filter(p => p.category === state.storeCategory);

            if (!filtered.length) {
                grid.innerHTML = `<div class="col-span-full bg-white rounded-3xl p-8 text-center text-xs text-slate-500">No hay artículos disponibles en esta categoría.</div>`;
                return;
            }

            grid.innerHTML = filtered.map(prod => {
                const gradient = prod.gradient || 'from-aguila-blue to-aguila-royal';
                const icon = prod.icon || 'fa-shirt';
                return `
                    <div class="bg-white rounded-3xl overflow-hidden card-elevated border border-slate-100 flex flex-col justify-between">
                        <div>
                            <div class="h-36 bg-gradient-to-r ${gradient} p-5 text-white flex flex-col justify-between relative overflow-hidden">
                                <div class="flex items-center justify-between relative z-10">
                                    <span class="px-2.5 py-0.5 rounded-lg bg-black/25 text-[10px] font-extrabold uppercase tracking-wider">${escapeHtml(prod.category)}</span>
                                    ${prod.customizable ? '<span class="px-2 py-0.5 rounded-lg bg-aguila-yellow text-aguila-blue text-[10px] font-black">Dorsal Opcional</span>' : ''}
                                </div>
                                <div class="flex items-end justify-between relative z-10">
                                    <i class="fa-solid ${icon} text-3xl text-aguila-yellow drop-shadow"></i>
                                    <span class="font-sport font-black text-2xl">$${Number(prod.price).toLocaleString('es-MX')}</span>
                                </div>
                            </div>
                            <div class="p-5 space-y-2">
                                <h3 class="font-sport font-extrabold text-base text-aguila-blue leading-snug">${escapeHtml(prod.name)}</h3>
                                <p class="text-xs text-slate-500 leading-relaxed">${escapeHtml(prod.description)}</p>
                                <p class="text-[11px] font-bold text-slate-600 pt-1">Tallas/Opciones: <span class="text-aguila-blue">${(prod.sizes || []).map(escapeHtml).join(', ')}</span></p>
                            </div>
                        </div>
                        <div class="px-5 pb-5">
                            <button type="button" onclick="openItemCustomModal('${prod.id}')" class="w-full py-3 rounded-2xl bg-aguila-blue hover:bg-aguila-dark text-aguila-yellow font-sport font-black text-xs shadow transition-transform active:scale-95 flex items-center justify-center gap-2">
                                <i class="fa-solid fa-sliders"></i> Elegir Talla y Agregar
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        window.openItemCustomModal = function(productId) {
            const prod = state.data.products.find(p => p.id === productId);
            if (!prod) return;

            document.getElementById('icm-product-id').value = prod.id;
            document.getElementById('icm-title').textContent = prod.name;
            document.getElementById('icm-category').textContent = prod.category;
            document.getElementById('icm-price').textContent = `$${Number(prod.price).toLocaleString('es-MX')} MXN`;

            const sizeSelect = document.getElementById('icm-size');
            const sizes = Array.isArray(prod.sizes) && prod.sizes.length ? prod.sizes : ['Unitalla'];
            sizeSelect.innerHTML = sizes.map(s => `<option value="${escapeHtml(s)}">${escapeHtml(s)}</option>`).join('');

            const activePlayer = getActivePlayer();
            document.getElementById('icm-dorsal-row').classList.toggle('hidden', !prod.customizable);
            document.getElementById('icm-dorsal-name').value = '';
            document.getElementById('icm-dorsal-num').value = activePlayer && activePlayer.jersey ? activePlayer.jersey : '';
            document.getElementById('icm-qty').value = 1;

            const modal = document.getElementById('item-custom-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        };

        window.closeItemCustomModal = function() {
            const modal = document.getElementById('item-custom-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        };

        document.getElementById('item-custom-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const prodId = document.getElementById('icm-product-id').value;
            const prod = state.data.products.find(p => p.id === prodId);
            if (!prod) return;

            const size = document.getElementById('icm-size').value;
            const dorsalName = document.getElementById('icm-dorsal-name').value.trim().toUpperCase();
            const dorsalNum = document.getElementById('icm-dorsal-num').value.trim();
            const qty = Math.max(1, parseInt(document.getElementById('icm-qty').value, 10) || 1);

            state.cart.push({
                cartItemId: `ci-${Date.now()}-${Math.floor(Math.random() * 1000)}`,
                productId: prod.id,
                name: prod.name,
                size,
                dorsalName,
                dorsalNum,
                qty,
                price: Number(prod.price)
            });

            persistLocalState();
            renderCartBadge();
            closeItemCustomModal();
            showToast(`${prod.name} agregado al carrito`);
        });

        function renderCartBadge() {
            const totalUnits = state.cart.reduce((sum, item) => sum + (Number(item.qty) || 1), 0);
            document.getElementById('cart-count-badge').textContent = totalUnits;
        }

        function buildOrderSummaryText(total) {
            const player = getActivePlayer();
            const lines = [
                'ÁGUILAS IZTACALCO - RESUMEN DE PEDIDO',
                'Sede: Deportivo Coyuya (Av. Coyuya No. 10, Col. La Cruz, Iztacalco, CDMX)',
                player ? `Jugador(a): ${player.name} (${player.category} • ${player.folio})` : 'Jugador(a): Por asignar',
                '----------------------------------------'
            ];
            state.cart.forEach((it, idx) => {
                const dorsalInfo = (it.dorsalName || it.dorsalNum)
                    ? ` | Dorsal: ${it.dorsalName || ''} #${it.dorsalNum || ''}`.trim()
                    : '';
                lines.push(`${idx + 1}. ${it.name} x${it.qty} — Talla: ${it.size}${dorsalInfo} ($${(it.price * it.qty).toLocaleString('es-MX')} MXN)`);
            });
            lines.push('----------------------------------------');
            lines.push(`TOTAL: $${total.toLocaleString('es-MX')} MXN`);
            return lines.join('\n');
        }

        window.openCartDrawer = function() {
            renderCartDrawer();
            const drawer = document.getElementById('cart-drawer');
            drawer.classList.remove('hidden');
            drawer.classList.add('flex');
        };

        window.closeCartDrawer = function() {
            const drawer = document.getElementById('cart-drawer');
            drawer.classList.add('hidden');
            drawer.classList.remove('flex');
        };

        function renderCartDrawer() {
            const listEl = document.getElementById('cart-items-container');
            const totalEl = document.getElementById('cart-total-amount');
            const summaryBox = document.getElementById('cart-summary-preview');

            if (!state.cart.length) {
                listEl.innerHTML = `
                    <div class="p-8 rounded-2xl border-2 border-dashed border-slate-200 text-center space-y-2">
                        <i class="fa-solid fa-cart-shopping text-3xl text-slate-300"></i>
                        <p class="text-xs font-bold text-slate-500">Tu carrito está vacío</p>
                        <button type="button" onclick="closeCartDrawer(); switchTab('store');" class="px-4 py-2 rounded-xl bg-aguila-yellow text-aguila-blue font-sport font-black text-xs">Explorar Uniformes y Material</button>
                    </div>
                `;
                totalEl.textContent = '$0 MXN';
                summaryBox.value = '';
                return;
            }

            let total = 0;
            listEl.innerHTML = state.cart.map(item => {
                const subtotal = item.price * item.qty;
                total += subtotal;
                const dorsalText = (item.dorsalName || item.dorsalNum)
                    ? `<div class="text-[11px] font-bold text-aguila-blue mt-0.5">Dorsal: ${escapeHtml(item.dorsalName || '')} ${item.dorsalNum ? `#${escapeHtml(item.dorsalNum)}` : ''}</div>`
                    : '';
                return `
                    <div class="p-3.5 rounded-2xl border border-slate-200 bg-white flex items-start justify-between gap-3">
                        <div class="min-w-0">
                            <div class="font-sport font-extrabold text-xs text-aguila-blue">${escapeHtml(item.name)}</div>
                            <div class="text-[11px] text-slate-500 mt-0.5">Talla: <strong>${escapeHtml(item.size)}</strong> • Cant: <strong>${item.qty}</strong></div>
                            ${dorsalText}
                            <div class="font-sport font-black text-sm text-slate-800 mt-1">$${subtotal.toLocaleString('es-MX')} MXN</div>
                        </div>
                        <button type="button" onclick="removeCartItem('${item.cartItemId}')" title="Quitar artículo" class="p-2 rounded-xl text-slate-400 hover:text-aguila-red hover:bg-rose-50 transition-colors">
                            <i class="fa-solid fa-trash"></i>
                        </button>
                    </div>
                `;
            }).join('');

            totalEl.textContent = `$${total.toLocaleString('es-MX')} MXN`;
            summaryBox.value = buildOrderSummaryText(total);
        }

        window.removeCartItem = function(cartItemId) {
            state.cart = state.cart.filter(i => i.cartItemId !== cartItemId);
            persistLocalState();
            renderCartBadge();
            renderCartDrawer();
        };

        window.copyOrderSummary = function() {
            const text = document.getElementById('cart-summary-preview').value;
            if (!text) {
                showToast('Agrega artículos al carrito para copiar el resumen', 'warning');
                return;
            }
            const temp = document.createElement('textarea');
            temp.value = text;
            document.body.appendChild(temp);
            temp.select();
            document.execCommand('copy');
            document.body.removeChild(temp);
            showToast('Resumen del pedido copiado');
        };

        window.submitClientOrder = function() {
            if (!state.cart.length) {
                showToast('Tu carrito está vacío', 'warning');
                return;
            }
            const player = getActivePlayer();
            if (!player) {
                showToast('Registra o selecciona un jugador antes de confirmar el pedido', 'warning');
                closeCartDrawer();
                openPlayerFormModal();
                return;
            }

            const total = state.cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
            const newOrder = {
                id: `PED-${Date.now().toString().slice(-6)}`,
                playerId: player.id,
                folio: player.folio,
                playerName: player.name,
                category: player.category,
                date: todayISO(0),
                total,
                status: 'Registrado',
                items: state.cart.map(i => ({ ...i }))
            };

            state.data.orders.unshift(newOrder);
            state.cart = [];
            syncItemToFirestore('orders', newOrder.id, newOrder);
            persistLocalState();

            renderCartBadge();
            renderCartDrawer();
            renderOrdersSection();
            closeCartDrawer();
            switchTab('orders');
            showToast(`Pedido ${newOrder.id} registrado`);
        };

        function renderOrdersSection() {
            const listEl = document.getElementById('client-orders-list');
            const active = getActivePlayer();
            const orders = active
                ? state.data.orders.filter(o => o.playerId === active.id)
                : state.data.orders;

            if (!orders.length) {
                listEl.innerHTML = `
                    <div class="col-span-full p-8 rounded-2xl border-2 border-dashed border-slate-200 text-center space-y-2">
                        <p class="text-xs font-bold text-slate-500">No hay pedidos registrados aún.</p>
                        <button type="button" onclick="switchTab('store')" class="px-4 py-2 rounded-xl bg-aguila-blue text-aguila-yellow font-sport font-black text-xs">Ir a Uniformes y Material</button>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = orders.map(ord => {
                const itemsHtml = (ord.items || []).map(it => {
                    const dorsal = (it.dorsalName || it.dorsalNum)
                        ? ` • Dorsal: <strong>${escapeHtml(it.dorsalName || '')} ${it.dorsalNum ? `#${escapeHtml(it.dorsalNum)}` : ''}</strong>`
                        : '';
                    return `<li class="text-xs text-slate-700">• <strong>${escapeHtml(it.name)}</strong> (Talla: <strong>${escapeHtml(it.size)}</strong>, Cant: ${it.qty})${dorsal}</li>`;
                }).join('');

                return `
                    <div class="p-5 rounded-2xl border border-slate-200 bg-slate-50/70 space-y-3">
                        <div class="flex items-start justify-between gap-2">
                            <div>
                                <span class="font-mono font-black text-xs text-aguila-blue">${escapeHtml(ord.id)}</span>
                                <h4 class="font-sport font-extrabold text-sm text-slate-900">${escapeHtml(ord.playerName)} (${escapeHtml(ord.category)})</h4>
                                <p class="text-[11px] text-slate-500">Fecha: ${escapeHtml(ord.date)}</p>
                            </div>
                            <span class="px-3 py-1 rounded-full bg-aguila-yellow text-aguila-blue font-extrabold text-[10px] uppercase">${escapeHtml(ord.status || 'Registrado')}</span>
                        </div>
                        <ul class="space-y-1 bg-white p-3 rounded-xl border border-slate-200">${itemsHtml}</ul>
                        <div class="flex items-center justify-between pt-1">
                            <span class="text-xs font-bold text-slate-500">Total del pedido:</span>
                            <span class="font-sport font-black text-base text-aguila-blue">$${Number(ord.total).toLocaleString('es-MX')} MXN</span>
                        </div>
                    </div>
                `;
            }).join('');
        }

        // Horarios y avisos
        function renderScheduleAndNotices() {
            const schedEl = document.getElementById('portal-schedules-list');
            const entries = Object.entries(state.data.schedule || {});
            schedEl.innerHTML = entries.map(([cat, info]) => `
                <div class="p-3.5 rounded-2xl border border-slate-200 bg-slate-50 space-y-1">
                    <div class="flex items-center justify-between">
                        <span class="font-sport font-extrabold text-xs text-aguila-blue">${escapeHtml(cat)}</span>
                        <span class="text-xs font-bold text-aguila-red">${escapeHtml(info.time || '')}</span>
                    </div>
                    <p class="text-xs text-slate-700 font-semibold">${escapeHtml(info.days || '')}</p>
                    <p class="text-[11px] text-slate-500">${escapeHtml(info.field || 'Deportivo Coyuya, Iztacalco')}</p>
                </div>
            `).join('');

            const noticesEl = document.getElementById('portal-notices-list');
            const notices = state.data.notices || [];
            if (!notices.length) {
                noticesEl.innerHTML = `
                    <div class="p-6 rounded-2xl border-2 border-dashed border-slate-200 text-center text-xs text-slate-400">
                        Sin avisos publicados por el momento.
                    </div>
                `;
                return;
            }
            noticesEl.innerHTML = notices.map(n => `
                <div class="p-4 rounded-2xl border border-slate-200 bg-amber-50/40 space-y-1">
                    <div class="flex items-center justify-between gap-2">
                        <h4 class="font-sport font-extrabold text-sm text-aguila-blue">${escapeHtml(n.title)}</h4>
                        <span class="text-[11px] font-bold text-slate-400">${escapeHtml(n.date || '')}</span>
                    </div>
                    <p class="text-xs text-slate-700 leading-relaxed">${escapeHtml(n.body)}</p>
                </div>
            `).join('');
        }

        function escapeHtml(str) {
            return String(str ?? '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        function showToast(message, type = 'success') {
            const stack = document.getElementById('toast-stack');
            const color = type === 'error'
                ? 'bg-aguila-red text-white'
                : (type === 'warning' ? 'bg-aguila-yellow text-aguila-blue' : 'bg-aguila-blue text-white border-l-4 border-aguila-yellow');
            const node = document.createElement('div');
            node.className = `px-4 py-3 rounded-2xl shadow-xl text-xs font-extrabold flex items-center gap-2 ${color}`;
            node.innerHTML = `<i class="fa-solid fa-circle-info"></i><span>${escapeHtml(message)}</span>`;
            stack.appendChild(node);
            setTimeout(() => {
                node.style.opacity = '0';
                node.style.transition = 'opacity 250ms ease';
                setTimeout(() => node.remove(), 260);
            }, 2800);
        }

        function renderAll() {
            renderModePill();
            renderCredentialAndPlayers();
            renderReceiptsSection();
            renderStoreCatalog();
            renderCartBadge();
            renderOrdersSection();
            renderScheduleAndNotices();
        }

        document.addEventListener('DOMContentLoaded', async () => {
            document.getElementById('rec-date-input').value = todayISO(0);
            await initSyncLayer();
            renderAll();
            switchTab('credential');
        });
    </script>
</body>
</html>
