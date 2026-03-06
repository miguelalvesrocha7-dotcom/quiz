<!doctype html>
<html lang="pt-BR" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Quiz de Desenvolvimento Pessoal</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet">
  <style>
    * { font-family: 'Plus Jakarta Sans', sans-serif; }
    
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    
    @keyframes fadeOutUp {
      from { opacity: 1; transform: translateY(0); }
      to { opacity: 0; transform: translateY(-30px); }
    }
    
    @keyframes scaleIn {
      from { opacity: 0; transform: scale(0.9); }
      to { opacity: 1; transform: scale(1); }
    }
    
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.05); }
    }
    
    @keyframes slideInRight {
      from { opacity: 0; transform: translateX(50px); }
      to { opacity: 1; transform: translateX(0); }
    }
    
    @keyframes progressFill {
      from { width: 0; }
    }
    
    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-10px); }
    }
    
    @keyframes shimmer {
      0% { background-position: -200% 0; }
      100% { background-position: 200% 0; }
    }
    
    .animate-fade-in-up { animation: fadeInUp 0.6s ease-out forwards; }
    .animate-fade-out-up { animation: fadeOutUp 0.4s ease-in forwards; }
    .animate-scale-in { animation: scaleIn 0.5s ease-out forwards; }
    .animate-pulse-soft { animation: pulse 2s ease-in-out infinite; }
    .animate-slide-in-right { animation: slideInRight 0.5s ease-out forwards; }
    .animate-float { animation: float 3s ease-in-out infinite; }
    
    .shimmer-bg {
      background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
      background-size: 200% 100%;
      animation: shimmer 2s infinite;
    }
    
    .glass-card {
      background: rgba(255, 255, 255, 0.95);
      backdrop-filter: blur(20px);
      border: 1px solid rgba(255, 255, 255, 0.5);
    }
    
    .option-card {
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    }
    
    .option-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 20px 40px -12px rgba(59, 130, 246, 0.3);
    }
    
    .option-card.selected {
      background: linear-gradient(135deg, #3B82F6, #1D4ED8);
      color: white;
      transform: scale(1.02);
    }
    
    .progress-bar {
      transition: width 0.8s cubic-bezier(0.4, 0, 0.2, 1);
    }
    
    .btn-primary {
      background: linear-gradient(135deg, #3B82F6, #1D4ED8);
      transition: all 0.3s ease;
    }
    
    .btn-primary:hover:not(:disabled) {
      transform: translateY(-2px);
      box-shadow: 0 15px 30px -8px rgba(59, 130, 246, 0.5);
    }
    
    .btn-primary:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }
    
    .chart-bar {
      transition: height 1s cubic-bezier(0.4, 0, 0.2, 1);
    }
    
    .stagger-1 { animation-delay: 0.1s; }
    .stagger-2 { animation-delay: 0.2s; }
    .stagger-3 { animation-delay: 0.3s; }
    .stagger-4 { animation-delay: 0.4s; }
    
    .bg-gradient-main {
      background: linear-gradient(135deg, #0F172A 0%, #1E3A5F 50%, #1E40AF 100%);
    }
    
    .text-gradient {
      background: linear-gradient(135deg, #60A5FA, #3B82F6);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    
    .blob {
      position: absolute;
      border-radius: 50%;
      filter: blur(60px);
      opacity: 0.4;
      pointer-events: none;
    }
  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full bg-gradient-main overflow-auto"><!-- Decorative blobs -->
  <div class="blob w-96 h-96 bg-blue-500 -top-48 -left-48 fixed"></div>
  <div class="blob w-80 h-80 bg-cyan-400 top-1/2 -right-40 fixed animate-float"></div>
  <div class="blob w-64 h-64 bg-indigo-500 bottom-20 left-1/4 fixed" style="animation: float 4s ease-in-out infinite;"></div>
  <div id="app" class="min-h-full w-full relative z-10 p-4 md:p-8"><!-- Start Screen -->
   <div id="start-screen" class="flex flex-col items-center justify-center min-h-full py-8">
    <div class="glass-card rounded-3xl p-8 md:p-12 max-w-2xl w-full text-center animate-scale-in shadow-2xl">
     <div class="w-20 h-20 mx-auto mb-6 bg-gradient-to-br from-blue-400 to-blue-600 rounded-2xl flex items-center justify-center animate-float"><i data-lucide="brain" class="w-10 h-10 text-white"></i>
     </div>
     <h1 id="main-title" class="text-3xl md:text-4xl font-extrabold text-slate-800 mb-4">Quiz de Desenvolvimento Pessoal</h1>
     <p class="text-slate-600 text-lg mb-8 leading-relaxed">Descubra mais sobre você através de situações do dia a dia. Responda com sinceridade e receba insights valiosos para seu crescimento pessoal.</p>
     <div class="flex flex-wrap justify-center gap-4 mb-8">
      <div class="flex items-center gap-2 bg-blue-50 px-4 py-2 rounded-full"><i data-lucide="layers" class="w-5 h-5 text-blue-500"></i> <span class="text-slate-700 font-medium">3 Blocos</span>
      </div>
      <div class="flex items-center gap-2 bg-blue-50 px-4 py-2 rounded-full"><i data-lucide="help-circle" class="w-5 h-5 text-blue-500"></i> <span class="text-slate-700 font-medium">13 Perguntas</span>
      </div>
      <div class="flex items-center gap-2 bg-blue-50 px-4 py-2 rounded-full"><i data-lucide="clock" class="w-5 h-5 text-blue-500"></i> <span class="text-slate-700 font-medium">~5 minutos</span>
      </div>
     </div><button onclick="startQuiz()" class="btn-primary text-white font-bold py-4 px-10 rounded-2xl text-lg inline-flex items-center gap-3 shadow-lg"> Começar Agora <i data-lucide="arrow-right" class="w-5 h-5"></i> </button>
    </div>
   </div><!-- Quiz Screen -->
   <div id="quiz-screen" class="hidden min-h-full py-4">
    <div class="max-w-3xl mx-auto"><!-- Progress Section -->
     <div class="glass-card rounded-2xl p-4 md:p-6 mb-6 shadow-xl">
      <div class="flex items-center justify-between mb-3"><span id="block-indicator" class="text-sm font-semibold text-blue-600 bg-blue-100 px-3 py-1 rounded-full"></span> <span id="question-counter" class="text-sm font-medium text-slate-500"></span>
      </div>
      <div class="w-full h-3 bg-slate-200 rounded-full overflow-hidden">
       <div id="progress-bar" class="progress-bar h-full bg-gradient-to-r from-blue-400 to-blue-600 rounded-full" style="width: 0%"></div>
      </div>
     </div><!-- Block Title & Situation -->
     <div id="block-header" class="glass-card rounded-2xl p-6 md:p-8 mb-6 shadow-xl animate-fade-in-up">
      <div class="flex items-center gap-3 mb-4">
       <div id="block-icon" class="w-12 h-12 bg-gradient-to-br from-blue-400 to-blue-600 rounded-xl flex items-center justify-center"><i data-lucide="user" class="w-6 h-6 text-white"></i>
       </div>
       <h2 id="block-title" class="text-xl md:text-2xl font-bold text-slate-800"></h2>
      </div>
      <div id="situation-box" class="bg-gradient-to-r from-blue-50 to-indigo-50 rounded-xl p-5 border-l-4 border-blue-500">
       <p class="text-sm font-semibold text-blue-600 mb-2 flex items-center gap-2"><i data-lucide="lightbulb" class="w-4 h-4"></i> Situação</p>
       <p id="situation-text" class="text-slate-700 leading-relaxed"></p>
      </div>
     </div><!-- Question Card -->
     <div id="question-card" class="glass-card rounded-2xl p-6 md:p-8 mb-6 shadow-xl">
      <h3 id="question-text" class="text-lg md:text-xl font-semibold text-slate-800 mb-6"></h3>
      <div id="options-container" class="space-y-3"></div>
     </div><!-- Navigation -->
     <div class="flex justify-end"><button id="next-btn" onclick="nextQuestion()" disabled class="btn-primary text-white font-bold py-4 px-8 rounded-2xl text-base inline-flex items-center gap-2 shadow-lg"> Próxima <i data-lucide="arrow-right" class="w-5 h-5"></i> </button>
     </div><!-- Block Reflection -->
     <div id="reflection-card" class="hidden glass-card rounded-2xl p-6 md:p-8 mb-6 shadow-xl text-center animate-scale-in">
      <div class="w-16 h-16 mx-auto mb-4 bg-gradient-to-br from-emerald-400 to-emerald-600 rounded-2xl flex items-center justify-center"><i data-lucide="sparkles" class="w-8 h-8 text-white"></i>
      </div>
      <h3 class="text-xl font-bold text-slate-800 mb-3">Reflexão do Bloco</h3>
      <p id="reflection-text" class="text-slate-600 text-lg italic leading-relaxed"></p><button onclick="continueToNextBlock()" class="btn-primary text-white font-bold py-3 px-8 rounded-xl text-base inline-flex items-center gap-2 mt-6 shadow-lg"> Continuar <i data-lucide="arrow-right" class="w-5 h-5"></i> </button>
     </div>
    </div>
   </div><!-- Results Screen -->
   <div id="results-screen" class="hidden min-h-full py-8">
    <div class="max-w-4xl mx-auto">
     <div class="glass-card rounded-3xl p-6 md:p-10 shadow-2xl animate-scale-in"><!-- Header -->
      <div class="text-center mb-8">
       <div class="w-24 h-24 mx-auto mb-6 bg-gradient-to-br from-blue-400 to-indigo-600 rounded-3xl flex items-center justify-center animate-pulse-soft"><i data-lucide="trophy" class="w-12 h-12 text-white"></i>
       </div>
       <h2 class="text-3xl md:text-4xl font-extrabold text-slate-800 mb-2">Parabéns!</h2>
       <p class="text-slate-500 text-lg">Você completou o quiz de desenvolvimento pessoal</p>
      </div><!-- Score Display -->
      <div class="bg-gradient-to-r from-blue-500 to-indigo-600 rounded-2xl p-6 md:p-8 text-white text-center mb-8">
       <p class="text-blue-100 text-sm font-semibold mb-2">SUA PONTUAÇÃO</p>
       <div class="flex items-center justify-center gap-2"><span id="final-score" class="text-5xl md:text-6xl font-extrabold"></span> <span class="text-2xl md:text-3xl font-bold text-blue-200">/ 100</span>
       </div>
      </div><!-- Chart Section -->
      <div class="mb-8">
       <h3 class="text-xl font-bold text-slate-800 mb-4 flex items-center gap-2"><i data-lucide="bar-chart-3" class="w-5 h-5 text-blue-500"></i> Desempenho por Bloco</h3>
       <div id="chart-container" class="bg-slate-50 rounded-2xl p-6">
        <div class="flex items-end justify-around h-48 gap-4">
         <div class="flex flex-col items-center flex-1">
          <div class="w-full max-w-20 bg-gradient-to-t from-blue-500 to-blue-400 rounded-t-lg chart-bar" id="bar-1" style="height: 0%"></div>
          <div class="mt-3 text-center">
           <p class="text-xs font-semibold text-slate-500">Bloco 1</p>
           <p class="text-sm font-bold text-slate-700" id="score-1">0%</p>
          </div>
         </div>
         <div class="flex flex-col items-center flex-1">
          <div class="w-full max-w-20 bg-gradient-to-t from-indigo-500 to-indigo-400 rounded-t-lg chart-bar" id="bar-2" style="height: 0%"></div>
          <div class="mt-3 text-center">
           <p class="text-xs font-semibold text-slate-500">Bloco 2</p>
           <p class="text-sm font-bold text-slate-700" id="score-2">0%</p>
          </div>
         </div>
         <div class="flex flex-col items-center flex-1">
          <div class="w-full max-w-20 bg-gradient-to-t from-violet-500 to-violet-400 rounded-t-lg chart-bar" id="bar-3" style="height: 0%"></div>
          <div class="mt-3 text-center">
           <p class="text-xs font-semibold text-slate-500">Bloco 3</p>
           <p class="text-sm font-bold text-slate-700" id="score-3">0%</p>
          </div>
         </div>
        </div>
       </div>
      </div><!-- Analysis -->
      <div class="mb-8">
       <h3 class="text-xl font-bold text-slate-800 mb-4 flex items-center gap-2"><i data-lucide="clipboard-list" class="w-5 h-5 text-blue-500"></i> Análise Personalizada</h3>
       <div id="analysis-container" class="space-y-4"></div>
      </div><!-- Motivational Message -->
      <div class="bg-gradient-to-r from-emerald-50 to-teal-50 rounded-2xl p-6 border-l-4 border-emerald-500 mb-8">
       <div class="flex items-start gap-4">
        <div class="w-12 h-12 bg-gradient-to-br from-emerald-400 to-emerald-600 rounded-xl flex items-center justify-center flex-shrink-0"><i data-lucide="heart" class="w-6 h-6 text-white"></i>
        </div>
        <div>
         <h4 class="font-bold text-emerald-800 mb-2">Mensagem para Você</h4>
         <p id="motivational-message" class="text-emerald-700 leading-relaxed"></p>
        </div>
       </div>
      </div><!-- Restart Button -->
      <div class="text-center"><button onclick="restartQuiz()" class="btn-primary text-white font-bold py-4 px-10 rounded-2xl text-lg inline-flex items-center gap-3 shadow-lg"> <i data-lucide="refresh-cw" class="w-5 h-5"></i> Refazer Quiz </button>
      </div>
     </div>
    </div>
   </div>
  </div>
  <script>
    // ==========================================
    // QUIZ DATA - Fácil de editar e adicionar novos blocos
    // ==========================================
    const quizData = {
      blocks: [
        {
          id: 1,
          title: "Autorreconhecimento",
          icon: "user",
          situation: "Você recebe uma crítica inesperada sobre algo que se esforçou muito para fazer.",
          reflection: "Reconhecer padrões é o primeiro passo para mudar.",
          questions: [
            {
              text: "Qual é sua primeira reação: defesa, silêncio ou reflexão?",
              options: [
                { text: "Defesa imediata - me justifico rapidamente", score: 1 },
                { text: "Silêncio - fico calado(a) processando", score: 2 },
                { text: "Reflexão - penso antes de responder", score: 3 },
                { text: "Depende da situação e de quem critica", score: 2 }
              ]
            },
            {
              text: "Você costuma levar críticas para o lado pessoal?",
              options: [
                { text: "Sempre - me afeta profundamente", score: 1 },
                { text: "Às vezes - depende do assunto", score: 2 },
                { text: "Raramente - consigo separar bem", score: 3 },
                { text: "Nunca - não me deixo afetar", score: 2 }
              ]
            },
            {
              text: "O que essa reação diz sobre você?",
              options: [
                { text: "Que preciso trabalhar minha autoestima", score: 2 },
                { text: "Que sou sensível e me importo muito", score: 2 },
                { text: "Que tenho maturidade emocional", score: 3 },
                { text: "Ainda não sei responder isso", score: 1 }
              ]
            },
            {
              text: "Como poderia reagir de forma mais equilibrada?",
              options: [
                { text: "Respirando fundo antes de responder", score: 3 },
                { text: "Pedindo um tempo para pensar", score: 3 },
                { text: "Tentando entender a intenção da crítica", score: 3 },
                { text: "Não sei, preciso aprender isso", score: 1 }
              ]
            }
          ]
        },
        {
          id: 2,
          title: "Saúde Mental e Bem-estar",
          icon: "heart",
          situation: "Sua rotina está cheia e você começa a se sentir cansado(a) e estressado(a).",
          reflection: "Cuidar de si não é egoísmo, é necessidade.",
          questions: [
            {
              text: "Você costuma ignorar o cansaço ou respeitar seus limites?",
              options: [
                { text: "Ignoro - sigo em frente mesmo cansado(a)", score: 1 },
                { text: "Às vezes ignoro, às vezes paro", score: 2 },
                { text: "Respeito - paro quando preciso", score: 3 },
                { text: "Estou aprendendo a respeitar", score: 2 }
              ]
            },
            {
              text: "O que mais te estressa no dia a dia?",
              options: [
                { text: "Trabalho e responsabilidades", score: 2 },
                { text: "Relacionamentos e conflitos", score: 2 },
                { text: "Falta de tempo para mim", score: 2 },
                { text: "Tudo junto - está difícil lidar", score: 1 }
              ]
            },
            {
              text: "O que te ajuda a relaxar de verdade?",
              options: [
                { text: "Atividades físicas ou hobbies", score: 3 },
                { text: "Ficar sozinho(a) em silêncio", score: 3 },
                { text: "Estar com pessoas queridas", score: 3 },
                { text: "Não sei - nada parece funcionar", score: 1 }
              ]
            },
            {
              text: "Dormir e descansar é prioridade para você?",
              options: [
                { text: "Sim, cuido bem do meu sono", score: 3 },
                { text: "Tento, mas nem sempre consigo", score: 2 },
                { text: "Não muito - sempre tem algo mais urgente", score: 1 },
                { text: "Estou começando a priorizar", score: 2 }
              ]
            },
            {
              text: "O que você faria HOJE para cuidar melhor da sua saúde mental?",
              options: [
                { text: "Tirar um tempo só para mim", score: 3 },
                { text: "Conversar com alguém de confiança", score: 3 },
                { text: "Fazer algo que me dá prazer", score: 3 },
                { text: "Preciso pensar sobre isso", score: 1 }
              ]
            }
          ]
        },
        {
          id: 3,
          title: "Desenvolvimento Socioemocional",
          icon: "users",
          situation: "Você discorda muito da opinião de alguém.",
          reflection: "Empatia é a ponte que conecta diferentes perspectivas.",
          questions: [
            {
              text: "Você consegue ouvir sem interromper?",
              options: [
                { text: "Sim, sempre ouço até o fim", score: 3 },
                { text: "Na maioria das vezes", score: 2 },
                { text: "Tenho dificuldade com isso", score: 1 },
                { text: "Depende do assunto e da pessoa", score: 2 }
              ]
            },
            {
              text: "Você tenta entender ou só convencer?",
              options: [
                { text: "Tento entender primeiro", score: 3 },
                { text: "Confesso que tento mais convencer", score: 1 },
                { text: "Depende da situação", score: 2 },
                { text: "Estou trabalhando para entender mais", score: 2 }
              ]
            },
            {
              text: "Como dá para discordar sem desrespeitar?",
              options: [
                { text: "Usando um tom calmo e respeitoso", score: 3 },
                { text: "Focando nas ideias, não na pessoa", score: 3 },
                { text: "Aceitando que podemos pensar diferente", score: 3 },
                { text: "Ainda estou aprendendo isso", score: 1 }
              ]
            },
            {
              text: "O que é empatia, na prática?",
              options: [
                { text: "Se colocar no lugar do outro", score: 3 },
                { text: "Ouvir sem julgamentos", score: 3 },
                { text: "Respeitar sentimentos diferentes", score: 3 },
                { text: "Todas as anteriores", score: 3 }
              ]
            }
          ]
        }
      ]
    };

    // ==========================================
    // STATE MANAGEMENT
    // ==========================================
    let state = {
      currentBlock: 0,
      currentQuestion: 0,
      answers: [],
      blockScores: [],
      totalQuestions: 0,
      answeredQuestions: 0
    };

    // ==========================================
    // CONFIG FOR ELEMENT SDK
    // ==========================================
    const defaultConfig = {
      quiz_title: "Quiz de Desenvolvimento Pessoal",
      final_message: "Cada passo de autoconhecimento é uma vitória. Continue crescendo!",
      primary_color: "#3B82F6",
      secondary_color: "#1E40AF",
      background_color: "#0F172A",
      text_color: "#1E293B",
      accent_color: "#60A5FA"
    };

    let config = { ...defaultConfig };

    // Initialize Element SDK
    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange: async (newConfig) => {
          config = { ...defaultConfig, ...newConfig };
          applyConfig();
        },
        mapToCapabilities: (cfg) => ({
          recolorables: [
            {
              get: () => cfg.background_color || defaultConfig.background_color,
              set: (v) => { cfg.background_color = v; window.elementSdk.setConfig({ background_color: v }); }
            },
            {
              get: () => cfg.primary_color || defaultConfig.primary_color,
              set: (v) => { cfg.primary_color = v; window.elementSdk.setConfig({ primary_color: v }); }
            },
            {
              get: () => cfg.text_color || defaultConfig.text_color,
              set: (v) => { cfg.text_color = v; window.elementSdk.setConfig({ text_color: v }); }
            },
            {
              get: () => cfg.secondary_color || defaultConfig.secondary_color,
              set: (v) => { cfg.secondary_color = v; window.elementSdk.setConfig({ secondary_color: v }); }
            },
            {
              get: () => cfg.accent_color || defaultConfig.accent_color,
              set: (v) => { cfg.accent_color = v; window.elementSdk.setConfig({ accent_color: v }); }
            }
          ],
          borderables: [],
          fontEditable: undefined,
          fontSizeable: undefined
        }),
        mapToEditPanelValues: (cfg) => new Map([
          ["quiz_title", cfg.quiz_title || defaultConfig.quiz_title],
          ["final_message", cfg.final_message || defaultConfig.final_message]
        ])
      });
    }

    function applyConfig() {
      const title = config.quiz_title || defaultConfig.quiz_title;
      const titleEl = document.getElementById('main-title');
      if (titleEl) titleEl.textContent = title;
      document.title = title;
    }

    // ==========================================
    // QUIZ FUNCTIONS
    // ==========================================
    function calculateTotalQuestions() {
      return quizData.blocks.reduce((sum, block) => sum + block.questions.length, 0);
    }

    function startQuiz() {
      state = {
        currentBlock: 0,
        currentQuestion: 0,
        answers: [],
        blockScores: [],
        totalQuestions: calculateTotalQuestions(),
        answeredQuestions: 0
      };

      document.getElementById('start-screen').classList.add('hidden');
      document.getElementById('quiz-screen').classList.remove('hidden');
      document.getElementById('results-screen').classList.add('hidden');

      renderQuestion();
      lucide.createIcons();
    }

    function renderQuestion() {
      const block = quizData.blocks[state.currentBlock];
      const question = block.questions[state.currentQuestion];

      // Update block header
      document.getElementById('block-title').textContent = `Bloco ${block.id} – ${block.title}`;
      document.getElementById('situation-text').textContent = block.situation;
      
      // Update block icon
      const iconContainer = document.getElementById('block-icon');
      iconContainer.innerHTML = `<i data-lucide="${block.icon}" class="w-6 h-6 text-white"></i>`;

      // Update progress
      const progress = (state.answeredQuestions / state.totalQuestions) * 100;
      document.getElementById('progress-bar').style.width = `${progress}%`;
      document.getElementById('block-indicator').textContent = `Bloco ${state.currentBlock + 1} de ${quizData.blocks.length}`;
      
      const questionNum = state.answeredQuestions + 1;
      document.getElementById('question-counter').textContent = `Pergunta ${questionNum} de ${state.totalQuestions}`;

      // Render question with animation
      const questionCard = document.getElementById('question-card');
      questionCard.classList.remove('animate-fade-in-up');
      void questionCard.offsetWidth;
      questionCard.classList.add('animate-fade-in-up');

      document.getElementById('question-text').textContent = question.text;

      // Render options
      const optionsContainer = document.getElementById('options-container');
      optionsContainer.innerHTML = '';

      question.options.forEach((option, index) => {
        const optionEl = document.createElement('button');
        optionEl.className = `option-card w-full text-left p-4 rounded-xl border-2 border-slate-200 bg-white hover:border-blue-400 stagger-${index + 1} animate-slide-in-right`;
        optionEl.style.opacity = '0';
        optionEl.innerHTML = `
          <div class="flex items-center gap-3">
            <div class="w-8 h-8 rounded-full border-2 border-slate-300 flex items-center justify-center font-bold text-slate-500 flex-shrink-0">
              ${String.fromCharCode(65 + index)}
            </div>
            <span class="font-medium text-slate-700">${option.text}</span>
          </div>
        `;
        optionEl.onclick = () => selectOption(index);
        optionsContainer.appendChild(optionEl);

        setTimeout(() => {
          optionEl.style.opacity = '1';
        }, 50);
      });

      // Reset next button
      document.getElementById('next-btn').disabled = true;

      // Show question card, hide reflection
      document.getElementById('question-card').classList.remove('hidden');
      document.getElementById('reflection-card').classList.add('hidden');
      document.getElementById('next-btn').parentElement.classList.remove('hidden');
      document.getElementById('block-header').classList.remove('hidden');

      lucide.createIcons();
    }

    function selectOption(index) {
      const options = document.querySelectorAll('.option-card');
      options.forEach((opt, i) => {
        opt.classList.remove('selected');
        if (i === index) {
          opt.classList.add('selected');
        }
      });

      // Save answer
      const block = quizData.blocks[state.currentBlock];
      const question = block.questions[state.currentQuestion];
      
      state.answers.push({
        blockId: block.id,
        questionIndex: state.currentQuestion,
        selectedOption: index,
        score: question.options[index].score
      });

      document.getElementById('next-btn').disabled = false;
    }

    function nextQuestion() {
      state.answeredQuestions++;
      const block = quizData.blocks[state.currentBlock];

      if (state.currentQuestion < block.questions.length - 1) {
        state.currentQuestion++;
        renderQuestion();
      } else {
        showBlockReflection();
      }
    }

    function showBlockReflection() {
      const block = quizData.blocks[state.currentBlock];
      
      // Calculate block score
      const blockAnswers = state.answers.filter(a => a.blockId === block.id);
      const blockScore = blockAnswers.reduce((sum, a) => sum + a.score, 0);
      const maxBlockScore = block.questions.length * 3;
      const blockPercentage = Math.round((blockScore / maxBlockScore) * 100);
      state.blockScores.push({ blockId: block.id, score: blockPercentage, title: block.title });

      // Update progress to 100% for this point
      const progress = (state.answeredQuestions / state.totalQuestions) * 100;
      document.getElementById('progress-bar').style.width = `${progress}%`;

      // Show reflection
      document.getElementById('question-card').classList.add('hidden');
      document.getElementById('next-btn').parentElement.classList.add('hidden');
      document.getElementById('block-header').classList.add('hidden');
      
      const reflectionCard = document.getElementById('reflection-card');
      reflectionCard.classList.remove('hidden');
      document.getElementById('reflection-text').textContent = `"${block.reflection}"`;
    }

    function continueToNextBlock() {
      if (state.currentBlock < quizData.blocks.length - 1) {
        state.currentBlock++;
        state.currentQuestion = 0;
        renderQuestion();
      } else {
        showResults();
      }
    }

    function showResults() {
      document.getElementById('quiz-screen').classList.add('hidden');
      document.getElementById('results-screen').classList.remove('hidden');

      // Calculate final score
      const totalScore = state.answers.reduce((sum, a) => sum + a.score, 0);
      const maxScore = state.totalQuestions * 3;
      const finalPercentage = Math.round((totalScore / maxScore) * 100);

      document.getElementById('final-score').textContent = finalPercentage;

      // Animate chart bars
      setTimeout(() => {
        state.blockScores.forEach((block, index) => {
          const bar = document.getElementById(`bar-${index + 1}`);
          const scoreEl = document.getElementById(`score-${index + 1}`);
          if (bar && scoreEl) {
            bar.style.height = `${block.score}%`;
            scoreEl.textContent = `${block.score}%`;
          }
        });
      }, 500);

      // Generate analysis
      generateAnalysis();

      // Set motivational message
      const message = config.final_message || defaultConfig.final_message;
      document.getElementById('motivational-message').textContent = message;

      lucide.createIcons();
    }

    function generateAnalysis() {
      const container = document.getElementById('analysis-container');
      container.innerHTML = '';

      const analyses = [
        {
          title: "Autorreconhecimento",
          icon: "user",
          getAnalysis: (score) => {
            if (score >= 75) return "Você demonstra excelente capacidade de autoconhecimento e reflexão. Continue cultivando essa habilidade!";
            if (score >= 50) return "Você está no caminho certo para se conhecer melhor. Pratique mais a auto-observação.";
            return "Há espaço para desenvolver seu autoconhecimento. Comece prestando mais atenção às suas reações.";
          }
        },
        {
          title: "Saúde Mental",
          icon: "heart",
          getAnalysis: (score) => {
            if (score >= 75) return "Você cuida bem da sua saúde mental e respeita seus limites. Isso é fundamental!";
            if (score >= 50) return "Você reconhece a importância do bem-estar, mas pode priorizar mais o autocuidado.";
            return "É importante começar a priorizar sua saúde mental. Pequenos passos fazem grande diferença.";
          }
        },
        {
          title: "Habilidades Socioemocionais",
          icon: "users",
          getAnalysis: (score) => {
            if (score >= 75) return "Suas habilidades de comunicação e empatia são admiráveis. Continue praticando!";
            if (score >= 50) return "Você tem boas bases emocionais. Foque em ouvir mais e julgar menos.";
            return "Desenvolver empatia e comunicação é um processo. Comece ouvindo mais ativamente.";
          }
        }
      ];

      state.blockScores.forEach((block, index) => {
        const analysis = analyses[index];
        if (!analysis) return;

        const analysisEl = document.createElement('div');
        analysisEl.className = `bg-slate-50 rounded-xl p-5 animate-fade-in-up stagger-${index + 1}`;
        analysisEl.style.animationDelay = `${index * 0.2}s`;
        analysisEl.innerHTML = `
          <div class="flex items-start gap-4">
            <div class="w-10 h-10 bg-gradient-to-br from-blue-400 to-blue-600 rounded-lg flex items-center justify-center flex-shrink-0">
              <i data-lucide="${analysis.icon}" class="w-5 h-5 text-white"></i>
            </div>
            <div>
              <h4 class="font-bold text-slate-800 mb-1">${analysis.title}</h4>
              <p class="text-slate-600 text-sm leading-relaxed">${analysis.getAnalysis(block.score)}</p>
            </div>
          </div>
        `;
        container.appendChild(analysisEl);
      });

      lucide.createIcons();
    }

    function restartQuiz() {
      // Reset chart bars immediately
      for (let i = 1; i <= 3; i++) {
        const bar = document.getElementById(`bar-${i}`);
        if (bar) bar.style.height = '0%';
      }

      document.getElementById('results-screen').classList.add('hidden');
      document.getElementById('start-screen').classList.remove('hidden');
      
      lucide.createIcons();
    }

    // Initialize
    document.addEventListener('DOMContentLoaded', () => {
      applyConfig();
      lucide.createIcons();
    });
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9d834825513fc6c1',t:'MTc3MjgyMDI1NS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
