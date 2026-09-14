
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Simulador de Atención | ImpulsA365</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(255, 255, 255, 0.15); border-radius: 3px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(255, 255, 255, 0.25); }
    .fade-in { animation: fadeIn 0.3s ease-in-out; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
  </style>
</head>
<body class="bg-slate-900 text-slate-100 antialiased select-none overflow-hidden font-sans">

  <div class="flex flex-col h-screen w-full">
    <!-- ================= NAVBAR ================= -->
    <header class="h-14 bg-slate-800 border-b border-slate-700 px-4 flex items-center justify-between z-10 shadow-md">
      <div class="flex items-center space-x-3">
        <!-- LOGO IMPULSA365 -->
        <div class="bg-white px-2 py-1 rounded shadow-sm flex items-center justify-center">
          <img src="46704.jpg" alt="ImpulsA365" class="h-7 md:h-8 object-contain" />
        </div>
        <span id="badgeMode" class="text-[10px] bg-slate-700 px-2 py-1 rounded text-slate-300 font-semibold uppercase tracking-wider ml-2">PRÁCTICA</span>
        <span id="badgeCaseId" class="text-[10px] bg-blue-900/50 border border-blue-500/40 text-blue-300 px-2 py-1 rounded font-mono">ID-000</span>
      </div>

      <div class="flex items-center space-x-3">
        <div class="font-mono text-xs bg-slate-900 px-3 py-1.5 rounded border border-slate-700 shadow-inner">
          <span class="text-slate-400 mr-1">TMO:</span>
          <span id="timerText" class="text-blue-400 font-bold">10:00</span>
        </div>
        <div class="flex bg-slate-700 p-1 rounded-md text-xs shadow-sm">
          <button onclick="setMode('practice')" id="btnModePractice" class="px-3 py-1 rounded-md capitalize font-medium transition bg-blue-600 text-white shadow">Práctica</button>
          <button onclick="setMode('evaluation')" id="btnModeEval" class="px-3 py-1 rounded-md capitalize font-medium transition text-slate-300 hover:text-white">Evaluación</button>
        </div>
      </div>
    </header>

    <!-- ================= MAIN WORKSPACE ================= -->
    <div class="flex flex-1 overflow-hidden relative">
      
      <!-- SIDEBAR IZQUIERDO: FICHA TÉCNICA Y GUÍA -->
      <aside class="w-80 md:w-96 bg-slate-800/95 border-r border-slate-700 flex flex-col justify-between hidden lg:flex z-10 shadow-xl">
        <div class="p-4 space-y-4 overflow-y-auto max-h-full">
          <!-- Pestañas -->
          <div class="flex rounded-md bg-slate-900 p-1 border border-slate-700 text-xs font-semibold">
            <button onclick="switchTab('chat')" id="tabBtnChat" class="flex-1 py-1.5 rounded transition bg-slate-700 text-blue-400 shadow-sm">Datos del Caso</button>
            <button onclick="switchTab('guide')" id="tabBtnGuide" class="flex-1 py-1.5 rounded transition text-slate-400 hover:text-slate-200">Base de Conocimiento</button>
          </div>

          <!-- Contenido Pestaña 1: Ficha -->
          <div id="tabContentChat" class="space-y-4 fade-in">
            <div class="bg-slate-900 p-4 rounded-xl border border-slate-700 space-y-2 text-xs shadow-inner">
              <h4 class="text-slate-500 font-bold uppercase tracking-widest text-[10px] mb-2">Perfil del Cliente</h4>
              <p><span class="text-slate-400">Nombre:</span> <strong id="custName" class="text-white ml-1"></strong></p>
              <p><span class="text-slate-400">DNI:</span> <span id="custDoc" class="text-slate-200 font-mono ml-1"></span></p>
              <p><span class="text-slate-400">Celular:</span> <span id="custPhone" class="text-slate-200 font-mono ml-1"></span></p>
              <p><span class="text-slate-400">Actitud:</span> <span id="custMood" class="text-amber-400 font-semibold ml-1"></span></p>
            </div>

            <div id="techBox" class="bg-gradient-to-br from-slate-900 to-slate-800 p-4 rounded-xl border border-slate-700 space-y-2 text-xs shadow-lg">
              <h4 class="text-slate-500 font-bold uppercase tracking-widest text-[10px] mb-2">Detalle Técnico</h4>
              <p><span class="text-slate-400">Servicio:</span> <span id="caseTech" class="text-blue-400 font-black tracking-wide ml-1"></span></p>
              <p><span class="text-slate-400">Síntoma:</span> <span id="caseType" class="text-sky-300 font-semibold ml-1"></span></p>
              <p><span class="text-slate-400">Categoría:</span> <span id="caseCategory" class="text-slate-200 ml-1"></span></p>
            </div>

            <div class="bg-blue-950/30 border border-blue-500/20 p-4 rounded-xl text-[11px] text-blue-200/80 space-y-2">
              <p class="font-bold text-blue-400 flex items-center">
                <svg class="w-4 h-4 mr-1.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                Métricas a Evaluar:
              </p>
              <ul class="list-disc list-inside space-y-1 ml-1 text-[10px]">
                <li>Validación de DNI y Saludo</li>
                <li>Conexión Empática Inicial</li>
                <li>Descarte Lógico (Preguntas clave)</li>
                <li>Resolución o Tipificación correcta</li>
                <li>Recomendación (Migración/Mejora)</li>
                <li>Uso estricto del Tuteo</li>
              </ul>
            </div>
          </div>

          <!-- Contenido Pestaña 2: Base de Conocimiento -->
          <div id="tabContentGuide" class="space-y-3 hidden fade-in">
            <p class="text-[11px] text-slate-400 italic mb-2">Redacta con tus propias palabras manteniendo la estructura:</p>
            
            <div class="space-y-3">
              <div class="bg-slate-900/80 p-3 rounded-lg border border-slate-700 text-xs">
                <strong class="text-blue-400 block text-[10px] uppercase mb-1">1. Apertura</strong>
                <p class="text-[11px] text-slate-300 italic">"¡Hola! Te apoyo con tu consulta hoy mismo. ¿Me indicas tu nombre y DNI por favor?"</p>
              </div>
              <div class="bg-slate-900/80 p-3 rounded-lg border border-slate-700 text-xs">
                <strong class="text-blue-400 block text-[10px] uppercase mb-1">2. Empatía</strong>
                <p class="text-[11px] text-slate-300 italic">"Entiendo tu malestar, descuida que estoy aquí para ayudarte y lo resolveremos juntos."</p>
              </div>
              <div class="bg-slate-900/80 p-3 rounded-lg border border-slate-700 text-xs">
                <strong class="text-blue-400 block text-[10px] uppercase mb-1">3. Recomendación de Valor</strong>
                <p class="text-[11px] text-slate-300 italic">"Te recomiendo migrar a Fibra Óptica (FTTH) para contar con velocidad simétrica y mayor estabilidad."</p>
              </div>
            </div>
          </div>
        </div>

        <div class="p-4 border-t border-slate-700/50 space-y-3 bg-slate-800">
          <button onclick="loadRandomCase()" class="w-full py-2.5 bg-slate-700 hover:bg-slate-600 text-xs rounded-lg font-medium transition flex items-center justify-center space-x-2">
            <span>🎲 Generar Caso Aleatorio</span>
          </button>
          <button onclick="finishSession()" id="btnFinish" class="w-full py-2.5 bg-red-600 hover:bg-red-500 text-xs font-bold rounded-lg shadow-lg transition">
            Finalizar y Evaluar Atención
          </button>
        </div>
      </aside>

      <!-- CHAT INTERFACE -->
      <main class="flex-1 flex flex-col bg-[#0b141a] relative shadow-2xl">
        <div class="h-14 bg-[#202c33] px-4 flex items-center justify-between border-b border-slate-800 shadow-sm z-10">
          <div class="flex items-center space-x-3">
            <div id="chatAvatar" class="w-9 h-9 rounded-full bg-blue-600 text-white font-bold flex items-center justify-center text-sm shadow">C</div>
            <div>
              <p id="chatHeaderName" class="text-sm font-semibold text-white tracking-wide"></p>
              <p class="text-[10px] text-blue-400 flex items-center">
                <span class="w-1.5 h-1.5 bg-blue-400 rounded-full mr-1.5 animate-pulse"></span> Cliente en línea
              </p>
            </div>
          </div>
          <button onclick="finishSession()" class="lg:hidden text-xs bg-red-600 px-3 py-1.5 rounded-md font-bold shadow-md">Evaluar</button>
        </div>

        <div id="chatMessages" class="flex-1 overflow-y-auto p-4 md:p-6 space-y-4"></div>

        <div id="typingIndicator" class="px-6 pb-2 hidden">
          <div class="bg-[#202c33] text-slate-400 text-xs px-4 py-2.5 rounded-xl inline-flex items-center space-x-2 shadow-sm">
            <span class="w-1.5 h-1.5 bg-slate-400 rounded-full animate-bounce"></span>
            <span class="w-1.5 h-1.5 bg-slate-400 rounded-full animate-bounce" style="animation-delay: 0.1s"></span>
            <span class="w-1.5 h-1.5 bg-slate-400 rounded-full animate-bounce" style="animation-delay: 0.2s"></span>
            <span id="typingName" class="ml-2 text-[11px] font-medium">Escribiendo...</span>
          </div>
        </div>

        <div class="p-3 md:p-4 bg-[#202c33] flex items-center space-x-2 border-t border-slate-800 z-10">
          <input id="chatInput" type="text" placeholder="Escribe tu mensaje aplicando tuteo..." class="flex-1 bg-[#2a3942] text-sm text-white placeholder-slate-400 px-4 py-3 rounded-xl focus:outline-none focus:ring-1 focus:ring-blue-500 shadow-inner transition" onkeydown="if(event.key==='Enter') sendMessage()" />
          <button onclick="sendMessage()" id="btnSend" class="bg-blue-600 hover:bg-blue-500 text-white p-3 rounded-xl font-semibold transition shadow-md flex items-center justify-center">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"></path></svg>
          </button>
        </div>
      </main>

      <!-- PANEL DERECHO: PISTAS -->
      <aside id="practiceAside" class="w-72 bg-slate-800/90 border-l border-slate-700 p-4 flex flex-col justify-between hidden xl:flex z-10 shadow-xl">
        <div class="space-y-4">
          <h3 class="text-[11px] font-bold text-slate-400 uppercase tracking-widest mb-4">Herramientas de Apoyo</h3>
          
          <div class="bg-amber-950/40 border border-amber-500/30 p-4 rounded-xl text-xs text-amber-200 leading-relaxed shadow-inner">
            <strong class="block mb-2 text-amber-400 font-bold flex items-center">
              <svg class="w-4 h-4 mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"></path></svg>
              Regla de Oro
            </strong>
            Mantén la cercanía con <strong>"tú"</strong>, <strong>"te indico"</strong>. Evita estrictamente el uso de "usted" o "señor/a".
          </div>

          <div id="hintBox" class="bg-blue-950/40 border border-blue-500/30 p-4 rounded-xl text-xs text-blue-200 hidden shadow-inner fade-in">
            <strong class="block mb-1 text-blue-400 font-bold">💡 Pista Activa:</strong>
            <span id="hintText" class="text-[11px]"></span>
          </div>
        </div>

        <button id="btnHint" onclick="requestHint()" class="w-full py-3 bg-slate-700 hover:bg-slate-600 border border-slate-600 text-white text-xs font-bold rounded-xl shadow-lg transition flex items-center justify-center">
          <span>Solicitar Pista (-5 pts)</span>
          <span class="ml-2 bg-slate-900 px-2 py-0.5 rounded-full text-[10px]" id="hintCount">0/4</span>
        </button>
      </aside>
    </div>

    <!-- ================= MODAL DE EVALUACIÓN ================= -->
    <div id="evalModal" class="fixed inset-0 bg-slate-900/90 backdrop-blur-sm z-50 flex items-center justify-center p-4 hidden">
      <div class="bg-slate-800 border border-slate-700 w-full max-w-3xl rounded-2xl p-6 md:p-8 shadow-2xl flex flex-col max-h-[95vh] overflow-y-auto fade-in">
        
        <!-- Cabecera del Reporte -->
        <div class="flex flex-col md:flex-row justify-between items-start md:items-center border-b border-slate-700 pb-5 mb-5">
          <div>
            <h2 class="text-2xl font-black text-white tracking-tight">Reporte de Desempeño</h2>
            <p id="evalCaseTitle" class="text-sm text-slate-400 mt-1 font-mono"></p>
          </div>
          <div class="mt-4 md:mt-0 flex items-center space-x-4 bg-slate-900 p-3 rounded-xl border border-slate-700 shadow-inner">
            <div class="text-right">
              <p class="text-[10px] text-slate-500 font-bold uppercase tracking-widest">Puntaje Final</p>
              <div class="flex items-baseline justify-end">
                <span id="evalScoreTotal" class="text-4xl font-black text-blue-400">0</span>
                <span class="text-slate-400 text-sm ml-1">/100</span>
              </div>
            </div>
            <div id="evalGradeBadge" class="px-3 py-1.5 rounded-lg text-xs font-black uppercase tracking-wider text-blue-900 bg-blue-400">APROBADO</div>
          </div>
        </div>

        <!-- Desglose de Métricas -->
        <div class="grid grid-cols-2 md:grid-cols-3 gap-3 md:gap-4 text-center mb-6">
          <div class="bg-slate-900/50 p-3 rounded-xl border border-slate-700/50">
            <span class="text-slate-400 block text-[10px] uppercase font-bold tracking-wider mb-1">1. Saludo & DNI</span>
            <strong id="evalScore1" class="text-white text-sm">0 / 15</strong>
          </div>
          <div class="bg-slate-900/50 p-3 rounded-xl border border-slate-700/50">
            <span class="text-slate-400 block text-[10px] uppercase font-bold tracking-wider mb-1">2. Empatía</span>
            <strong id="evalScore2" class="text-white text-sm">0 / 15</strong>
          </div>
          <div class="bg-slate-900/50 p-3 rounded-xl border border-slate-700/50">
            <span class="text-slate-400 block text-[10px] uppercase font-bold tracking-wider mb-1">3. Diagnóstico</span>
            <strong id="evalScore3" class="text-white text-sm">0 / 30</strong>
          </div>
          <div class="bg-slate-900/50 p-3 rounded-xl border border-slate-700/50">
            <span class="text-slate-400 block text-[10px] uppercase font-bold tracking-wider mb-1">4. Solución</span>
            <strong id="evalScore4" class="text-white text-sm">0 / 15</strong>
          </div>
          <div class="bg-slate-900/50 p-3 rounded-xl border border-slate-700/50">
            <span class="text-slate-400 block text-[10px] uppercase font-bold tracking-wider mb-1">5. Valor Agregado</span>
            <strong id="evalScore5" class="text-white text-sm">0 / 15</strong>
          </div>
          <div class="bg-slate-900/50 p-3 rounded-xl border border-slate-700/50">
            <span class="text-slate-400 block text-[10px] uppercase font-bold tracking-wider mb-1">6. Cierre</span>
            <strong id="evalScore6" class="text-white text-sm">0 / 10</strong>
          </div>
        </div>

        <!-- Feedback Qualitativo -->
        <div class="grid md:grid-cols-2 gap-4 mb-6">
          <div class="bg-blue-900/20 border border-blue-500/20 p-4 rounded-xl">
            <h4 class="text-xs font-bold text-blue-400 uppercase tracking-wider mb-3 flex items-center">
              <svg class="w-4 h-4 mr-1.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg> Fortalezas
            </h4>
            <ul id="evalStrengthsList" class="text-xs space-y-2 text-blue-100/70 list-disc list-inside"></ul>
          </div>
          <div class="bg-red-900/20 border border-red-500/20 p-4 rounded-xl">
            <h4 class="text-xs font-bold text-red-400 uppercase tracking-wider mb-3 flex items-center">
              <svg class="w-4 h-4 mr-1.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"></path></svg> Oportunidades de Mejora
            </h4>
            <ul id="evalImprovementsList" class="text-xs space-y-2 text-red-100/70 list-disc list-inside"></ul>
          </div>
        </div>

        <!-- Acciones -->
        <div class="pt-5 border-t border-slate-700 flex flex-wrap justify-end gap-3">
          <button onclick="closeModal()" class="px-5 py-2.5 bg-slate-700 hover:bg-slate-600 text-sm font-semibold rounded-xl text-slate-200 transition">
            Revisar Chat
          </button>
          <button onclick="downloadReport()" class="px-5 py-2.5 bg-red-600 hover:bg-red-500 text-sm font-bold rounded-xl text-white shadow-lg transition flex items-center">
            <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path></svg> Exportar Reporte
          </button>
          <button onclick="loadRandomCase(); closeModal();" class="px-5 py-2.5 bg-blue-600 hover:bg-blue-500 text-sm font-bold rounded-xl text-white shadow-lg transition">
            Continuar Entrenamiento
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ================= LÓGICA DE NEGOCIO (VANILLA JS) ================= -->
  <script>
    // --- 1. BASE DE DATOS DE CASUÍSTICAS (Módulo HFC, FTTH, Móvil) ---
    const CASES = [
      { id: "HFC-L01", service: "HFC", type: "Lentitud", category: "Saturación", customer: { name: "Carlos Mendoza", doc: "47891234", phone: "987654321", personality: "Impaciente" }, initialMessage: "Hola, mi internet está lento desde ayer, pago puntual y no puedo trabajar.", expectedKeywords: ["dispositivo", "luz", "reinici", "tiempo", "cable", "online", "us", "ds"], solutionKeywords: ["visita", "parámetro", "coaxial", "splitter", "técnico", "niveles"], recommendationKeywords: ["fibra", "repetidor", "mesh", "plan"], hints: ["Solicita el DNI del titular.", "Indaga si la lentitud es en todos los dispositivos.", "Verifica el estado de las luces US/DS.", "Ofrece migración a FTTH."], responses: [{ match: ["dni", "documento", "cédula", "identificación"], reply: "Mi DNI es 47891234, titular Carlos Mendoza." }, { match: ["dispositivo", "laptop", "celular", "todos", "wifi", "cable"], reply: "En todos: en mi laptop y dos teléfonos la velocidad apenas llega a 2 Mbps." }, { match: ["luz", "luces", "foco", "parpadea", "router", "modem", "us", "ds", "online"], reply: "La luz de US/DS parpadea continuamente." }, { match: ["desde cuándo", "cuándo", "tiempo", "empezó"], reply: "Empezó ayer por la noche." }, { match: ["fibra", "repetidor", "mesh", "plan"], reply: "Me interesa la Fibra Óptica para tener velocidad simétrica." }, { match: ["visita", "técnico", "soporte", "coaxial", "agendar"], reply: "De acuerdo, agenda la visita técnica. ¿Qué día vienen?" }] },
      { id: "HFC-I02", service: "HFC", type: "Intermitencia", category: "Microcortes", customer: { name: "Valeria Ríos", doc: "45129876", phone: "981234567", personality: "Confundida" }, initialMessage: "Buenos días, el internet dura 5 minutos bien y luego se cae.", expectedKeywords: ["cae", "luces", "tiempo", "dispositivos", "cable", "splitter", "reinicio"], solutionKeywords: ["visita", "parámetros", "acometida", "reemplazo", "soporte"], recommendationKeywords: ["repetidor", "mesh", "fibra", "plan", "estabilidad"], hints: ["Pide su DNI.", "Pregunta si las luces del módem se apagan.", "Verifica si el cable coaxial está bien enroscado.", "Recomienda el pase a FTTH."], responses: [{ match: ["dni", "documento", "cédula"], reply: "Hola, mi DNI es 45129876, Valeria Ríos." }, { match: ["luz", "luces", "apaga", "led", "router", "modem"], reply: "La luz Online se apaga y vuelve a parpadear todo como reiniciándose." }, { match: ["cable", "enroscado", "ajustado", "coaxial"], reply: "El conector metálico se siente suelto en la rosca trasera." }, { match: ["fibra", "repetidor", "mesh"], reply: "Si la fibra no sufre de estos cortes, sí me gustaría el cambio." }, { match: ["visita", "técnico", "revisión", "reemplazo"], reply: "Excelente, coordina el técnico para que ajuste el cable." }] },
      { id: "HFC-F03", service: "HFC", type: "Facturación", category: "Cobro Adicional", customer: { name: "Eduardo Castro", doc: "10982345", phone: "976543210", personality: "Molesto" }, initialMessage: "Hola, llegó mi recibo con 35 soles de más y quiero una explicación.", expectedKeywords: ["recibo", "monto", "factura", "cobro", "ciclo", "emisión", "detalle"], solutionKeywords: ["ajuste", "reclamo", "devolución", "nota de crédito", "explicación"], recommendationKeywords: ["débito automático", "plan", "digital", "correo"], hints: ["Solicita DNI.", "Indaga el concepto del cobro (ej. reconexión).", "Genera el ajuste o reclamo.", "Recomienda débito automático."], responses: [{ match: ["dni", "documento", "titular"], reply: "Mi DNI es 10982345, titular Eduardo Castro." }, { match: ["concepto", "detalle", "adicional", "cargo"], reply: "El desglose dice cargo por reconexión." }, { match: ["reconexión", "corte", "pago tarde"], reply: "Pagué un día después del vencimiento, pero no me parece justo." }, { match: ["ajuste", "nota de crédito", "solución"], reply: "Me parece correcto el ajuste para este mes." }, { match: ["débito", "automático", "plan"], reply: "Lo del débito automático me evitaría olvidar las fechas, lo afiliaré." }] },
      { id: "FTTH-S01", service: "FTTH", type: "Sin Servicio", category: "Alarma Óptica LOS", customer: { name: "Lucía Vargas", doc: "72341908", phone: "912345678", personality: "Confundida" }, initialMessage: "No tengo internet, la cajita blanca tiene un foco rojo parpadeando.", expectedKeywords: ["los", "pon", "cable", "fibra", "amarillo", "rojo", "foco"], solutionKeywords: ["visita", "técnico", "revisión física", "fibra", "jumper"], recommendationKeywords: ["repetidor", "mesh", "plan", "cobertura"], hints: ["Valida DNI.", "Pregunta si la luz dice 'LOS'.", "Consulta si el jumper amarillo sufrió tirones.", "Ofrece repetidores Mesh."], responses: [{ match: ["dni", "documento", "número"], reply: "Mi DNI es 72341908, Lucía Vargas." }, { match: ["los", "rojo", "letra", "dice", "foco", "luz"], reply: "Dice L-O-S al lado de la lucecita roja que parpadea." }, { match: ["cable", "amarillo", "blanco", "doblado", "pisado"], reply: "Hay un hilito amarillo... parece que la aspiradora lo jaló." }, { match: ["repetidor", "mesh", "cobertura"], reply: "Anotado lo del repetidor Mesh, me vendría excelente." }, { match: ["visita", "técnico", "reemplazo", "agendar"], reply: "Perfecto, quedo a la espera del técnico." }] },
      { id: "MOV-S01", service: "MÓVIL", type: "Sin Servicio", category: "Sin Datos", customer: { name: "Mateo Quispe", doc: "40982314", phone: "954321890", personality: "Tranquilo" }, initialMessage: "Salí de casa y no me cargan páginas, solo funciona el WiFi.", expectedKeywords: ["llamada", "icono", "datos", "4g", "5g", "arriba", "itinerancia"], solutionKeywords: ["activar", "configuración", "apn", "reiniciar equipo", "red móvil"], recommendationKeywords: ["plan", "gigas", "ilimitado", "paquete", "bolsa"], hints: ["Valida DNI.", "Verifica si puede llamar.", "Valida icono 4G en barra superior.", "Recomienda cambiar de plan."], responses: [{ match: ["dni", "documento", "cédula"], reply: "Mi DNI es 40982314, titular Mateo Quispe." }, { match: ["llamada", "llamar", "minutos"], reply: "Las llamadas entran y salen perfectamente." }, { match: ["icono", "símbolo", "barra", "arriba", "4g", "5g", "lte"], reply: "No veo el símbolo 4G arriba, solo las barritas." }, { match: ["ajustes", "configuración", "activar datos"], reply: "¡Listo! Los datos estaban apagados por error. Ya carga." }, { match: ["plan", "gigas", "ilimitado", "mejora"], reply: "Buen dato sobre el cambio de plan, lo tendré presente." }] }
    ];

    // --- 2. GESTIÓN DE ESTADO ---
    let mode = 'practice';
    let currentCase = null;
    let messages = [];
    let hintsUsed = 0;
    let timeLeft = 600;
    let isFinished = false;
    let timerInterval = null;
    let evaluationReportData = null;

    function init() { loadRandomCase(); startTimer(); }

    function startTimer() {
      clearInterval(timerInterval);
      timerInterval = setInterval(() => {
        if (!isFinished && timeLeft > 0) {
          timeLeft--;
          const m = Math.floor(timeLeft / 60).toString().padStart(2, '0');
          const s = (timeLeft % 60).toString().padStart(2, '0');
          const timerEl = document.getElementById('timerText');
          timerEl.textContent = `${m}:${s}`;
          if (timeLeft < 120) {
            timerEl.classList.remove('text-blue-400');
            timerEl.classList.add('text-red-400');
          }
        } else if (timeLeft <= 0 && !isFinished) {
          finishSession();
        }
      }, 1000);
    }

    function loadRandomCase() {
      const randomIdx = Math.floor(Math.random() * CASES.length);
      currentCase = CASES[randomIdx];
      hintsUsed = 0; isFinished = false; timeLeft = 600; evaluationReportData = null;

      // Update UI
      document.getElementById('badgeCaseId').textContent = currentCase.id;
      document.getElementById('custName').textContent = currentCase.customer.name;
      document.getElementById('custDoc').textContent = currentCase.customer.doc;
      document.getElementById('custPhone').textContent = currentCase.customer.phone;
      document.getElementById('custMood').textContent = currentCase.customer.personality;
      document.getElementById('caseTech').textContent = currentCase.service;
      document.getElementById('caseType').textContent = currentCase.type;
      document.getElementById('caseCategory').textContent = currentCase.category;
      document.getElementById('chatAvatar').textContent = currentCase.customer.name[0];
      document.getElementById('chatHeaderName').textContent = currentCase.customer.name;

      document.getElementById('hintBox').classList.add('hidden');
      document.getElementById('hintCount').textContent = `0/${currentCase.hints.length}`;
      document.getElementById('btnHint').disabled = false;

      messages = [{ id: 1, sender: 'customer', text: currentCase.initialMessage, time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) }];
      renderMessages();

      const input = document.getElementById('chatInput');
      input.disabled = false; input.value = '';
      document.getElementById('btnSend').disabled = false;
      document.getElementById('btnFinish').disabled = false;
    }

    function renderMessages() {
      const container = document.getElementById('chatMessages');
      container.innerHTML = '';
      messages.forEach(m => {
        const isAgent = m.sender === 'agent';
        // Globos del agente ajustados al nuevo azul corporativo (bg-blue-700)
        container.innerHTML += `
          <div class="flex ${isAgent ? 'justify-end' : 'justify-start'} fade-in">
            <div class="max-w-[85%] md:max-w-[75%] p-3.5 rounded-2xl text-sm leading-relaxed shadow-sm ${isAgent ? 'bg-blue-700 text-white rounded-tr-none' : 'bg-[#202c33] text-slate-100 rounded-tl-none'}">
              <p class="whitespace-pre-wrap">${m.text}</p>
              <span class="block text-[10px] text-right mt-1.5 opacity-60">${m.time}</span>
            </div>
          </div>`;
      });
      container.scrollTop = container.scrollHeight;
    }

    function sendMessage() {
      const input = document.getElementById('chatInput');
      const text = input.value.trim();
      if (!text || isFinished) return;

      messages.push({ id: Date.now(), sender: 'agent', text, time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) });
      input.value = ''; renderMessages();

      document.getElementById('typingName').textContent = `${currentCase.customer.name} escribiendo...`;
      document.getElementById('typingIndicator').classList.remove('hidden');

      setTimeout(() => {
        const lower = text.toLowerCase();
        let botReply = "¿Podrías darme indicaciones más claras para revisarlo?";
        for (const item of currentCase.responses) {
          if (item.match.some(keyword => lower.includes(keyword))) { botReply = item.reply; break; }
        }
        messages.push({ id: Date.now() + 1, sender: 'customer', text: botReply, time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) });
        document.getElementById('typingIndicator').classList.add('hidden');
        renderMessages();
      }, 900);
    }

    function requestHint() {
      if (hintsUsed < currentCase.hints.length) {
        document.getElementById('hintBox').classList.remove('hidden');
        document.getElementById('hintText').textContent = currentCase.hints[hintsUsed];
        hintsUsed++;
        document.getElementById('hintCount').textContent = `${hintsUsed}/${currentCase.hints.length}`;
        if (hintsUsed >= currentCase.hints.length) document.getElementById('btnHint').disabled = true;
      }
    }

    // --- 3. MOTOR DE EVALUACIÓN ---
    function finishSession() {
      isFinished = true;
      document.getElementById('chatInput').disabled = true;
      document.getElementById('btnSend').disabled = true;
      document.getElementById('btnFinish').disabled = true;

      const agentMsgs = messages.filter(m => m.sender === 'agent');
      const allText = agentMsgs.map(m => m.text).join(' ').toLowerCase();

      let s1 = 15, s2 = 15, s3 = 30, s4 = 15, s5 = 15, s6 = 10;
      const strengths = [], improvements = [];

      // Evaluación automatizada
      if (/(dni|documento|cédula|identificación)/i.test(allText) && /(hola|buenos días|buenas tardes|un gusto)/i.test(allText)) {
        strengths.push("Excelente presentación solicitando DNI para validar la cuenta.");
      } else { s1 -= 8; improvements.push("Faltó solicitar el DNI explícitamente o saludar al inicio."); }

      const formalViolations = (allText.match(/\b(usted|ustedes|señor|señora|sr|sra)\b/gi) || []).length;
      if (formalViolations > 0) {
        s1 = Math.max(0, s1 - (formalViolations * 3));
        improvements.push(`Uso de trato formal detectado (${formalViolations} veces). Recuerda tutear.`);
      } else { strengths.push("Apego riguroso a la política de tuteo."); }

      if (/(entiendo|comprendo|lamento|descuida|despreocúpate|te apoyo|vamos a resolver)/i.test(allText)) {
        strengths.push("Empatía demostrada conectando con el malestar del cliente.");
      } else { s2 -= 8; improvements.push("Faltó incorporar una frase de conexión empática clara."); }

      let matchDiag = 0; currentCase.expectedKeywords.forEach(kw => { if (allText.includes(kw)) matchDiag++; });
      if (matchDiag >= 2) strengths.push("Preguntas de descarte lógicas y ordenadas.");
      else { s3 -= 15; improvements.push("El descarte técnico fue superficial; indaga más síntomas."); }

      if (currentCase.solutionKeywords.some(kw => allText.includes(kw))) strengths.push("Solución/Procedimiento brindado correctamente.");
      else { s4 -= 10; improvements.push("No se indicó el procedimiento exacto para resolver o derivar la avería."); }

      if (currentCase.recommendationKeywords.some(kw => allText.includes(kw))) strengths.push("Generaste valor con una recomendación oportuna.");
      else { s5 -= 10; improvements.push("Omitiste brindar recomendaciones (ej. migración a Fibra, repetidor, plan)."); }

      if (/(algo más|otra duda|otra consulta|excelente día|un gusto ayudarte|hasta luego)/i.test(agentMsgs[agentMsgs.length - 1]?.text || '')) {
        strengths.push("Cierre contextualizado confirmando dudas adicionales.");
      } else { s6 -= 5; improvements.push("Cierre incompleto; asegúrate de validar si el cliente necesita algo más."); }

      if (hintsUsed > 0) { s4 = Math.max(0, s4 - (hintsUsed * 5)); improvements.push(`Descuento de ${hintsUsed * 5} pts por uso de pistas de ayuda.`); }

      const total = Math.max(0, Math.min(100, s1 + s2 + s3 + s4 + s5 + s6));
      let grade = 'NO APROBADO', gradeColor = 'text-red-900 bg-red-400';
      if (total >= 80) { grade = 'EXCELENTE'; gradeColor = 'text-blue-900 bg-blue-400'; }
      else if (total >= 70) { grade = 'APROBADO'; gradeColor = 'text-blue-900 bg-blue-400'; }
      else if (total >= 60) { grade = 'REQUIERE MEJORA'; gradeColor = 'text-amber-900 bg-amber-400'; }

      // Llenar Modal UI
      document.getElementById('evalCaseTitle').textContent = `${currentCase.id} | ${currentCase.category}`;
      document.getElementById('evalScoreTotal').textContent = total;
      const badge = document.getElementById('evalGradeBadge');
      badge.textContent = grade; badge.className = `px-3 py-1.5 rounded-lg text-xs font-black uppercase tracking-wider ${gradeColor}`;

      document.getElementById('evalScore1').textContent = `${Math.max(0, s1)} / 15`;
      document.getElementById('evalScore2').textContent = `${Math.max(0, s2)} / 15`;
      document.getElementById('evalScore3').textContent = `${Math.max(0, s3)} / 30`;
      document.getElementById('evalScore4').textContent = `${Math.max(0, s4)} / 15`;
      document.getElementById('evalScore5').textContent = `${Math.max(0, s5)} / 15`;
      document.getElementById('evalScore6').textContent = `${Math.max(0, s6)} / 10`;

      document.getElementById('evalStrengthsList').innerHTML = strengths.map(s => `<li>${s}</li>`).join('');
      document.getElementById('evalImprovementsList').innerHTML = improvements.map(i => `<li>${i}</li>`).join('');

      // Guardar datos para reporte
      evaluationReportData = { total, grade, scores: [s1, s2, s3, s4, s5, s6], strengths, improvements, caseId: currentCase.id };
      
      document.getElementById('evalModal').classList.remove('hidden');
    }

    // --- 4. EXPORTAR REPORTE ---
    function downloadReport() {
      if (!evaluationReportData) return;
      const d = new Date();
      let reportText = `====================================================\n`;
      reportText += `   REPORTE DE EVALUACIÓN - ImpulsA365               \n`;
      reportText += `====================================================\n\n`;
      reportText += `Fecha: ${d.toLocaleDateString()} ${d.toLocaleTimeString()}\n`;
      reportText += `Caso Evaluado: ${evaluationReportData.caseId}\n`;
      reportText += `Calificación Final: ${evaluationReportData.total}/100 (${evaluationReportData.grade})\n\n`;
      reportText += `[ DESGLOSE DE MÉTRICAS ]\n`;
      reportText += `- Saludo & Identificación: ${evaluationReportData.scores[0]}/15\n`;
      reportText += `- Conexión & Empatía:      ${evaluationReportData.scores[1]}/15\n`;
      reportText += `- Diagnóstico Lógico:      ${evaluationReportData.scores[2]}/30\n`;
      reportText += `- Solución / Resolución:   ${evaluationReportData.scores[3]}/15\n`;
      reportText += `- Recomendación de Valor:  ${evaluationReportData.scores[4]}/15\n`;
      reportText += `- Despedida & Cierre:      ${evaluationReportData.scores[5]}/10\n\n`;
      reportText += `[ FORTALEZAS ]\n`;
      evaluationReportData.strengths.forEach(s => reportText += `+ ${s}\n`);
      reportText += `\n[ OPORTUNIDADES DE MEJORA ]\n`;
      evaluationReportData.improvements.forEach(i => reportText += `- ${i}\n`);
      reportText += `\n====================================================\n`;
      reportText += `  Simulador de Atención - Generado Automáticamente\n`;
      reportText += `====================================================\n`;

      const blob = new Blob([reportText], { type: 'text/plain' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `Reporte_ImpulsA365_${evaluationReportData.caseId}_${d.getTime()}.txt`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }

    function closeModal() { document.getElementById('evalModal').classList.add('hidden'); }
    function setMode(m) { mode = m; document.getElementById('badgeMode').textContent = m; document.getElementById('practiceAside').style.display = (m === 'practice') ? 'flex' : 'none'; }
    function switchTab(t) { document.getElementById('tabContentChat').style.display = (t === 'chat') ? 'block' : 'none'; document.getElementById('tabContentGuide').style.display = (t === 'guide') ? 'block' : 'none'; }

    window.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
