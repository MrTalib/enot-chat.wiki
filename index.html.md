```html
<!DOCTYPE html>
<html lang="ru" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🦝 Подвал Енота — Уютный Файлообменник & Чат</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome & Google Fonts -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Comfortaa:wght@400;600;700&family=Fira+Code:wght@400;500&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        basement: {
                            900: '#0d0f12',
                            800: '#151921',
                            700: '#1e2430',
                            600: '#2a3242',
                            accent: '#ff9f1c',
                            accentHover: '#e0880e',
                            neon: '#2ec4b6',
                            purple: '#9d4edd',
                            trash: '#e71d36'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Comfortaa', 'cursive'],
                        code: ['Fira Code', 'monospace']
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #0d0f12;
            color: #e2e8f0;
            background-image: 
                radial-gradient(circle at 15% 20%, rgba(255, 159, 28, 0.05) 0%, transparent 25%),
                radial-gradient(circle at 85% 75%, rgba(46, 196, 182, 0.05) 0%, transparent 25%),
                radial-gradient(circle at 50% 50%, rgba(157, 78, 221, 0.03) 0%, transparent 50%);
            background-attachment: fixed;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #151921;
        }
        ::-webkit-scrollbar-thumb {
            background: #2a3242;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #ff9f1c;
        }

        /* Pulsing Glow for Dropzone */
        @keyframes glowPulse {
            0%, 100% { border-color: rgba(255, 159, 28, 0.4); box-shadow: 0 0 15px rgba(255, 159, 28, 0.1); }
            50% { border-color: rgba(46, 196, 182, 0.8); box-shadow: 0 0 25px rgba(46, 196, 182, 0.2); }
        }

        .dropzone-active {
            animation: glowPulse 3s infinite ease-in-out;
        }

        /* Toast Animation */
        @keyframes slideIn {
            from { transform: translateY(100%) scale(0.9); opacity: 0; }
            to { transform: translateY(0) scale(1); opacity: 1; }
        }
        .toast-animate {
            animation: slideIn 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }

        /* Wood texture effect for cards */
        .basement-card {
            background: rgba(21, 25, 33, 0.85);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.07);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col font-sans antialiased selection:bg-basement-accent selection:text-basement-900">

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- HEADER / NAVIGATION -->
    <header class="sticky top-0 z-40 basement-card border-b border-gray-800/80 shadow-lg">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                
                <!-- Logo -->
                <div class="flex items-center gap-3 cursor-pointer" onclick="switchTab('files')">
                    <div class="relative flex items-center justify-center w-11 h-11 rounded-2xl bg-gradient-to-br from-basement-accent to-amber-600 text-2xl shadow-lg shadow-amber-500/20 transform hover:scale-105 transition-transform">
                        🦝
                        <span class="absolute -bottom-1 -right-1 flex h-3 w-3">
                            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                            <span class="relative inline-flex rounded-full h-3 w-3 bg-emerald-500"></span>
                        </span>
                    </div>
                    <div>
                        <h1 class="font-heading font-bold text-lg tracking-wide text-white flex items-center gap-2">
                            Подвал Енота
                            <span class="text-xs font-sans px-2 py-0.5 rounded-full bg-basement-accent/20 text-basement-accent border border-basement-accent/30 font-semibold">v2.4</span>
                        </h1>
                        <p class="text-xs text-gray-4.00 font-mono text-emerald-400/90 flex items-center gap-1.5">
                            <i class="fa-solid fa-users text-[10px]"></i>
                            <span id="online-count">В подвале: 14 енотов</span>
                        </p>
                    </div>
                </div>

                <!-- Navigation Tabs -->
                <nav class="hidden md:flex items-center gap-1 bg-basement-900/60 p-1.5 rounded-xl border border-gray-800">
                    <button onclick="switchTab('files')" id="nav-files" class="nav-btn active flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-medium transition-all text-white bg-basement-700 shadow">
                        <i class="fa-solid fa-cloud-arrow-up text-basement-accent"></i>
                        <span>Файлообменник</span>
                    </button>
                    <button onclick="switchTab('chat')" id="nav-chat" class="nav-btn flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-medium transition-all text-gray-400 hover:text-white hover:bg-basement-800">
                        <i class="fa-solid fa-comments text-basement-neon"></i>
                        <span>Общий Чат</span>
                        <span id="chat-badge" class="hidden px-1.5 py-0.5 text-[10px] bg-basement-trash text-white font-bold rounded-full animate-bounce">NEW</span>
                    </button>
                    <button onclick="switchTab('stash')" id="nav-stash" class="nav-btn flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-medium transition-all text-gray-400 hover:text-white hover:bg-basement-800">
                        <i class="fa-solid fa-box-archive text-basement-purple"></i>
                        <span>Заначка</span>
                        <span id="stash-count" class="px-2 py-0.2 text-xs bg-basement-700 text-gray-300 rounded-full">0</span>
                    </button>
                    <button onclick="switchTab('about')" id="nav-about" class="nav-btn flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-medium transition-all text-gray-400 hover:text-white hover:bg-basement-800">
                        <i class="fa-solid fa-circle-info text-amber-400"></i>
                        <span>О подвале</span>
                    </button>
                </nav>

                <!-- Quick Action User Profile -->
                <div class="flex items-center gap-3">
                    <button onclick="switchTab('chat')" class="flex items-center gap-2 px-3 py-1.5 rounded-xl bg-basement-800 hover:bg-basement-700 border border-gray-700/60 transition text-xs">
                        <span id="header-avatar" class="text-base">🦝</span>
                        <span id="header-nickname" class="font-mono text-gray-300 font-semibold max-w-[100px] truncate">Печеньковый_Вор</span>
                    </button>
                </div>

            </div>
        </div>

        <!-- Mobile Navigation Bar (Bottom Tabs for small screens) -->
        <div class="md:hidden flex border-t border-gray-800 bg-basement-900/95 backdrop-blur px-2 py-1 justify-around text-xs">
            <button onclick="switchTab('files')" id="mob-nav-files" class="flex flex-col items-center p-2 text-basement-accent">
                <i class="fa-solid fa-cloud-arrow-up text-base"></i>
                <span class="mt-1">Файлы</span>
            </button>
            <button onclick="switchTab('chat')" id="mob-nav-chat" class="flex flex-col items-center p-2 text-gray-400 relative">
                <i class="fa-solid fa-comments text-base"></i>
                <span class="mt-1">Чат</span>
                <span id="mob-chat-dot" class="hidden absolute top-1 right-3 w-2 h-2 bg-basement-trash rounded-full"></span>
            </button>
            <button onclick="switchTab('stash')" id="mob-nav-stash" class="flex flex-col items-center p-2 text-gray-400">
                <i class="fa-solid fa-box-archive text-base"></i>
                <span class="mt-1">Заначка</span>
            </button>
            <button onclick="switchTab('about')" id="mob-nav-about" class="flex flex-col items-center p-2 text-gray-400">
                <i class="fa-solid fa-circle-info text-base"></i>
                <span class="mt-1">Инфо</span>
            </button>
        </div>
    </header>

    <!-- MAIN CONTENT AREA -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

        <!-- SECTION 1: FILE SHARING -->
        <section id="section-files" class="tab-section space-y-6">
            
            <!-- Banner / Hero Header -->
            <div class="basement-card p-6 rounded-3xl border border-gray-800 relative overflow-hidden flex flex-col md:flex-row items-center justify-between gap-6">
                <div class="z-10 space-y-2 text-center md:text-left">
                    <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-medium bg-basement-accent/10 text-basement-accent border border-basement-accent/20">
                        ⚡ Быстро • Анонимно • Без лишнего мусора
                    </span>
                    <h2 class="text-2xl sm:text-3xl font-heading font-bold text-white">Сбрось секретную добучу в подвал!</h2>
                    <p class="text-gray-400 text-sm max-w-xl">
                        Загружай любые файлы до 5 ГБ. Указывай время жизни ссылки или ставь пароль. Еноты гарантируют безопасность сохранности (если не съедят)!
                    </p>
                </div>
                <div class="text-6xl sm:text-7xl select-none animate-bounce duration-1000">
                    📦
                </div>
            </div>

            <!-- Upload Area & Settings Grid -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                
                <!-- Dropzone Area (2 Columns on Large Screens) -->
                <div class="lg:col-span-2">
                    <div id="drop-zone" onclick="document.getElementById('file-input').click()" 
                         class="dropzone-active basement-card border-2 border-dashed border-basement-accent/50 hover:border-basement-accent rounded-3xl p-8 sm:p-12 text-center cursor-pointer transition-all hover:bg-basement-800/80 group flex flex-col items-center justify-center min-h-[320px] relative overflow-hidden">
                        
                        <input type="file" id="file-input" class="hidden" multiple onchange="handleFileSelect(event)">
                        
                        <div class="w-20 h-20 mb-4 rounded-3xl bg-basement-800 border border-gray-700 flex items-center justify-center text-3xl group-hover:scale-110 group-hover:rotate-6 transition-transform shadow-xl">
                            🦝
                        </div>

                        <h3 class="text-xl font-heading font-semibold text-white mb-2">
                            Перетащи файлы сюда или <span class="text-basement-accent underline underline-offset-4 decoration-basement-accent/50">выбери на диске</span>
                        </h3>
                        <p class="text-gray-400 text-sm max-w-md mb-4">
                            Поддерживаются архивы, фото, видео, документы и даже секретные рецепты печенек.
                        </p>
                        
                        <div class="flex flex-wrap gap-2 justify-center text-xs text-gray-500 font-mono">
                            <span class="px-2.5 py-1 bg-basement-900/80 rounded-md border border-gray-800">ZIP / RAR</span>
                            <span class="px-2.5 py-1 bg-basement-900/80 rounded-md border border-gray-800">PNG / JPG</span>
                            <span class="px-2.5 py-1 bg-basement-900/80 rounded-md border border-gray-800">MP4 / MKV</span>
                            <span class="px-2.5 py-1 bg-basement-900/80 rounded-md border border-gray-800">PDF / TXT</span>
                        </div>
                    </div>
                </div>

                <!-- Upload Settings -->
                <div class="basement-card p-6 rounded-3xl border border-gray-800 space-y-5 flex flex-col justify-between">
                    <div>
                        <h3 class="font-heading font-semibold text-lg text-white mb-4 flex items-center gap-2">
                            <i class="fa-solid fa-sliders text-basement-neon"></i>
                            Настройки хабара
                        </h3>

                        <div class="space-y-4">
                            <!-- Expiration Time -->
                            <div>
                                <label class="block text-xs font-semibold text-gray-400 mb-1.5 uppercase tracking-wider">
                                    <i class="fa-regular fa-clock mr-1"></i> Время хранения
                                </label>
                                <select id="setting-expiry" class="w-full bg-basement-900 border border-gray-700 rounded-xl px-3 py-2.5 text-sm text-gray-200 focus:outline-none focus:border-basement-accent transition">
                                    <option value="1h">1 час (Секретная записка)</option>
                                    <option value="24h" selected>24 часа (Обычный хабар)</option>
                                    <option value="7d">7 дней (Надежная заначка)</option>
                                    <option value="forever">Пока енот не съест (Бессрочно)</option>
                                </select>
                            </div>

                            <!-- Secret Password -->
                            <div>
                                <label class="block text-xs font-semibold text-gray-400 mb-1.5 uppercase tracking-wider">
                                    <i class="fa-solid fa-key mr-1"></i> Пароль на файл (опционально)
                                </label>
                                <div class="relative">
                                    <input type="password" id="setting-password" placeholder="Придумай пароль..." 
                                           class="w-full bg-basement-900 border border-gray-700 rounded-xl pl-3 pr-10 py-2.5 text-sm text-gray-200 focus:outline-none focus:border-basement-accent transition">
                                    <button onclick="togglePasswordVisibility()" class="absolute right-3 top-2.5 text-gray-500 hover:text-gray-300">
                                        <i class="fa-solid fa-eye text-xs" id="pwd-icon"></i>
                                    </button>
                                </div>
                            </div>

                            <!-- One-time Download Switch -->
                            <div class="flex items-center justify-between p-3 bg-basement-900/60 rounded-xl border border-gray-800">
                                <div class="space-y-0.5">
                                    <div class="text-sm font-medium text-gray-200 flex items-center gap-1.5">
                                        <i class="fa-solid fa-bomb text-basement-trash text-xs"></i>
                                        Самоуничтожение
                                    </div>
                                    <div class="text-[11px] text-gray-400">Удалить сразу после 1-го скачивания</div>
                                </div>
                                <label class="relative inline-flex items-center cursor-pointer">
                                    <input type="checkbox" id="setting-burn" class="sr-only peer">
                                    <div class="w-11 h-6 bg-gray-700 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-basement-accent"></div>
                                </label>
                            </div>
                        </div>
                    </div>

                    <div class="p-3 bg-amber-500/10 border border-amber-500/20 rounded-xl text-xs text-amber-300 flex items-start gap-2">
                        <i class="fa-solid fa-shield-cat mt-0.5 text-sm"></i>
                        <span>Все файлы шифруются в подвале. Никто кроме обладателя ссылки не сможет до них добраться.</span>
                    </div>
                </div>
            </div>

            <!-- Uploads In Progress / Recent Files Section -->
            <div class="space-y-4">
                <div class="flex items-center justify-between">
                    <h3 class="font-heading font-bold text-xl text-white flex items-center gap-2">
                        <i class="fa-solid fa-list-check text-basement-accent"></i>
                        Текущая добыча
                    </h3>
                    <button onclick="clearCompletedUploads()" class="text-xs text-gray-400 hover:text-basement-trash transition">
                        <i class="fa-solid fa-trash-can mr-1"></i> Очистить завершенные
                    </button>
                </div>

                <div id="file-list-container" class="space-y-3">
                    <!-- Dynamic File Cards will be injected here -->
                    <div id="empty-file-state" class="basement-card p-8 rounded-2xl border border-gray-800 text-center space-y-2">
                        <div class="text-4xl text-gray-600">🕸️</div>
                        <p class="text-gray-400 text-sm">Пока никаких файлов не заброшено. Перетащи файл наверх!</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 2: LIVE CHAT -->
        <section id="section-chat" class="tab-section hidden space-y-4">
            <div class="grid grid-cols-1 lg:grid-cols-4 gap-6 h-[calc(100vh-170px)] min-h-[550px]">
                
                <!-- Chat Left Sidebar: User Profile & Online Emojis -->
                <div class="basement-card p-4 rounded-3xl border border-gray-800 flex flex-col justify-between hidden lg:flex">
                    <div class="space-y-4">
                        <h3 class="font-heading font-semibold text-white border-b border-gray-800 pb-3 flex items-center justify-between">
                            <span>Твой Профиль</span>
                            <i class="fa-solid fa-sliders text-xs text-gray-500"></i>
                        </h3>
                        
                        <!-- Profile Editor -->
                        <div class="space-y-3">
                            <div>
                                <label class="text-xs text-gray-400 block mb-1">Никнейм енота:</label>
                                <input type="text" id="chat-user-nickname" value="Печеньковый_Вор" onchange="updateUserProfile()"
                                       class="w-full bg-basement-900 border border-gray-700 rounded-xl px-3 py-2 text-sm text-gray-200 focus:outline-none focus:border-basement-accent font-mono">
                            </div>
                            
                            <div>
                                <label class="text-xs text-gray-400 block mb-1">Выбери Аватарку:</label>
                                <div class="grid grid-cols-4 gap-2" id="avatar-selector">
                                    <button onclick="setAvatar('🦝')" class="avatar-btn p-2 rounded-xl bg-basement-800 hover:bg-basement-700 text-2xl text-center transition ring-2 ring-basement-accent">🦝</button>
                                    <button onclick="setAvatar('🦡')" class="avatar-btn p-2 rounded-xl bg-basement-800 hover:bg-basement-700 text-2xl text-center transition">🦡</button>
                                    <button onclick="setAvatar('🦊')" class="avatar-btn p-2 rounded-xl bg-basement-800 hover:bg-basement-700 text-2xl text-center transition">🦊</button>
                                    <button onclick="setAvatar('🐱')" class="avatar-btn p-2 rounded-xl bg-basement-800 hover:bg-basement-700 text-2xl text-center transition">🐱</button>
                                    <button onclick="setAvatar('🐭')" class="avatar-btn p-2 rounded-xl bg-basement-800 hover:bg-basement-700 text-2xl text-center transition">🐭</button>
                                    <button onclick="setAvatar('🐼')" class="avatar-btn p-2 rounded-xl bg-basement-800 hover:bg-basement-700 text-2xl text-center transition">🐼</button>
                                    <button onclick="setAvatar('🦉')" class="avatar-btn p-2 rounded-xl bg-basement-800 hover:bg-basement-700 text-2xl text-center transition">🦉</button>
                                    <button onclick="setAvatar('🤖')" class="avatar-btn p-2 rounded-xl bg-basement-800 hover:bg-basement-700 text-2xl text-center transition">🤖</button>
                                </div>
                            </div>
                        </div>

                        <!-- Active Raccoons in Chat List -->
                        <div class="pt-4 border-t border-gray-800">
                            <h4 class="text-xs font-semibold text-gray-400 uppercase tracking-wider mb-2">Сейчас в разговоре</h4>
                            <ul class="space-y-2 text-xs font-mono text-gray-300" id="chat-online-list">
                                <li class="flex items-center gap-2 text-emerald-400">
                                    <span class="w-2 h-2 rounded-full bg-emerald-500"></span> 🦝 Паша-Мусорщик (Модер)
                                </li>
                                <li class="flex items-center gap-2">
                                    <span class="w-2 h-2 rounded-full bg-emerald-500"></span> 🦊 Ночной Енот
                                </li>
                                <li class="flex items-center gap-2">
                                    <span class="w-2 h-2 rounded-full bg-emerald-500"></span> 💻 Енот-Хакер
                                </li>
                                <li class="flex items-center gap-2">
                                    <span class="w-2 h-2 rounded-full bg-emerald-500"></span> 🍪 Пухлый Печенька
                                </li>
                            </ul>
                        </div>
                    </div>

                    <div class="text-[11px] text-gray-500 text-center font-mono border-t border-gray-800 pt-3">
                        Правило 1: Не кради чужое печенье.
                    </div>
                </div>

                <!-- Chat Main Window (3 Columns) -->
                <div class="lg:col-span-3 basement-card rounded-3xl border border-gray-800 flex flex-col h-full overflow-hidden">
                    
                    <!-- Chat Header -->
                    <div class="p-4 bg-basement-900/80 border-b border-gray-800 flex items-center justify-between">
                        <div class="flex items-center gap-3">
                            <div class="w-3 h-3 rounded-full bg-emerald-500 animate-pulse"></div>
                            <div>
                                <h3 class="font-heading font-bold text-white text-base">Подвальная Курилка #general</h3>
                                <p class="text-xs text-gray-400">Свободный обмен файлами и байками</p>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <button onclick="sendQuickSticker('🍪')" class="px-2.5 py-1 bg-basement-800 hover:bg-basement-700 rounded-lg text-xs border border-gray-700 transition">🍪 Кинуть печеньку</button>
                            <button onclick="sendQuickSticker('🦝')" class="px-2.5 py-1 bg-basement-800 hover:bg-basement-700 rounded-lg text-xs border border-gray-700 transition">🦝 Ку-ку!</button>
                        </div>
                    </div>

                    <!-- Chat Messages Stream -->
                    <div id="chat-messages" class="flex-grow p-4 space-y-4 overflow-y-auto font-sans">
                        <!-- Initial Messages loaded by JS -->
                    </div>

                    <!-- Quick Attach Bar (If user uploaded files) -->
                    <div id="chat-attach-bar" class="hidden px-4 py-2 bg-basement-900/90 border-t border-gray-800/80 flex items-center gap-2 overflow-x-auto text-xs">
                        <span class="text-gray-400 font-mono text-[11px] shrink-0">Быстрая отправка файла:</span>
                        <div id="chat-attach-files" class="flex items-center gap-2">
                            <!-- Injected active files -->
                        </div>
                    </div>

                    <!-- Chat Input Controls -->
                    <div class="p-3 bg-basement-900 border-t border-gray-800">
                        <form onsubmit="handleSendMessage(event)" class="flex items-center gap-2">
                            
                            <button type="button" onclick="triggerFileShareInChat()" title="Поделиться файлом из заначки"
                                    class="p-2.5 rounded-xl bg-basement-800 hover:bg-basement-700 text-basement-accent border border-gray-700 transition shrink-0">
                                <i class="fa-solid fa-paperclip"></i>
                            </button>

                            <input type="text" id="chat-input" placeholder="Напиши сообщение подвальным енотам..." 
                                   class="flex-grow bg-basement-800 border border-gray-700 rounded-xl px-4 py-2.5 text-sm text-gray-100 placeholder-gray-500 focus:outline-none focus:border-basement-accent transition">

                            <button type="submit" class="px-5 py-2.5 rounded-xl bg-basement-accent hover:bg-basement-accentHover text-basement-900 font-bold text-sm transition shadow-lg flex items-center gap-2 shrink-0">
                                <span>Отправить</span>
                                <i class="fa-solid fa-paper-plane text-xs"></i>
                            </button>
                        </form>
                    </div>

                </div>

            </div>
        </section>

        <!-- SECTION 3: STASH (MY UPLOADED FILES GALLERY) -->
        <section id="section-stash" class="tab-section hidden space-y-6">
            <div class="flex items-center justify-between">
                <div>
                    <h2 class="text-2xl font-heading font-bold text-white flex items-center gap-2">
                        <i class="fa-solid fa-box-archive text-basement-purple"></i>
                        Моя Заначка
                    </h2>
                    <p class="text-gray-400 text-sm">Хранилище загруженных вами файлов в этой сессии</p>
                </div>
                <div class="text-xs text-gray-400 font-mono" id="stash-size-info">
                    Занято: 0 MB
                </div>
            </div>

            <!-- Stash Grid -->
            <div id="stash-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                <!-- Injected cards or Empty State -->
                <div id="stash-empty" class="col-span-full basement-card p-12 rounded-3xl border border-gray-800 text-center space-y-3">
                    <div class="text-5xl">🦝🗝️</div>
                    <h3 class="text-lg font-heading font-semibold text-white">В заначке пусто!</h3>
                    <p class="text-gray-400 text-sm max-w-sm mx-auto">Вы еще не загружали файлы. Все загруженные файлы будут отображаться здесь для быстрого доступа.</p>
                    <button onclick="switchTab('files')" class="px-4 py-2 rounded-xl bg-basement-accent text-basement-900 font-bold text-xs">Загрузить первый файл</button>
                </div>
            </div>
        </section>

        <!-- SECTION 4: ABOUT -->
        <section id="section-about" class="tab-section hidden space-y-6">
            <div class="max-w-3xl mx-auto space-y-6">
                
                <div class="basement-card p-8 rounded-3xl border border-gray-800 space-y-4 text-center">
                    <div class="text-6xl mb-2">🦝📜</div>
                    <h2 class="text-3xl font-heading font-bold text-white">Правила Подвала Енота</h2>
                    <p class="text-gray-300 text-sm leading-relaxed">
                        Привет! Ты попал в уютный подземный файлообменник. Здесь еноты меняются полезным хабаром, шутят в чате и хранят файлы без цензуры и лишней слежки.
                    </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="basement-card p-5 rounded-2xl border border-gray-800 space-y-2">
                        <div class="text-basement-accent text-xl font-bold flex items-center gap-2">
                            <i class="fa-solid fa-user-ninja"></i> Анонимность
                        </div>
                        <p class="text-xs text-gray-400">Мы не требуем регистрации. Никаких e-mail, номеров телефонов или подтверждений. Просто зашел, скинул файл и пошел далее.</p>
                    </div>

                    <div class="basement-card p-5 rounded-2xl border border-gray-800 space-y-2">
                        <div class="text-basement-neon text-xl font-bold flex items-center gap-2">
                            <i class="fa-solid fa-lock"></i> Безопасность
                        </div>
                        <p class="text-xs text-gray-400">Защищай важный хабар паролем и включай функция автоуничтожения после скачивания.</p>
                    </div>

                    <div class="basement-card p-5 rounded-2xl border border-gray-800 space-y-2">
                        <div class="text-basement-purple text-xl font-bold flex items-center gap-2">
                            <i class="fa-solid fa-bolt"></i> Высокая Скорость
                        </div>
                        <p class="text-xs text-gray-400">Прямой доступ к скачиванию без выжидания 30 секунд или ввода сложных капч.</p>
                    </div>

                    <div class="basement-card p-5 rounded-2xl border border-gray-800 space-y-2">
                        <div class="text-amber-400 text-xl font-bold flex items-center gap-2">
                            <i class="fa-solid fa-cookie-bite"></i> Енотье Братство
                        </div>
                        <p class="text-xs text-gray-400">Общайся в общем чате, делись ссылками в один клик и уважай других енотов!</p>
                    </div>
                </div>

            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="mt-auto border-t border-gray-800/60 bg-basement-900/80 py-4 font-mono text-xs text-gray-500">
        <div class="max-w-7xl mx-auto px-4 flex flex-col sm:flex-row items-center justify-between gap-2">
            <div class="flex items-center gap-2">
                <span>🦝 Подвал Енота &copy; 2026</span>
                <span>•</span>
                <span class="text-emerald-500">Все системы работают нормально</span>
            </div>
            <div class="flex items-center gap-4">
                <a href="#" onclick="showToast('🧹 Помещение проветрено енотом-уборщиком!'); return false;" class="hover:text-gray-300">Проветрить подвал</a>
                <a href="#" onclick="switchTab('about'); return false;" class="hover:text-gray-300">Манифест</a>
            </div>
        </div>
    </footer>

    <!-- MODAL: Password Verification for Protected Download Simulation -->
    <div id="password-modal" class="fixed inset-0 bg-black/70 backdrop-blur-sm z-50 flex items-center justify-center p-4 hidden">
        <div class="basement-card max-w-md w-full p-6 rounded-3xl border border-gray-700 space-y-4 shadow-2xl">
            <div class="flex items-center justify-between">
                <h3 class="font-heading font-bold text-white text-lg flex items-center gap-2">
                    <i class="fa-solid fa-lock text-basement-accent"></i>
                    Файл защищен паролем!
                </h3>
                <button onclick="closePasswordModal()" class="text-gray-400 hover:text-white">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <p class="text-xs text-gray-300">Енот-охранник требует пароль для доступа к скачиванию этого файла:</p>
            
            <input type="password" id="modal-pass-input" placeholder="Введите пароль..." 
                   class="w-full bg-basement-900 border border-gray-700 rounded-xl px-4 py-2.5 text-sm text-white focus:outline-none focus:border-basement-accent">
            
            <div id="modal-error" class="text-xs text-basement-trash hidden">Неверный пароль! Попробуй еще раз.</div>

            <div class="flex justify-end gap-2 pt-2">
                <button onclick="closePasswordModal()" class="px-4 py-2 rounded-xl bg-basement-800 text-gray-300 text-xs font-semibold hover:bg-basement-700">Отмена</button>
                <button onclick="verifyFilePassword()" class="px-5 py-2 rounded-xl bg-basement-accent text-basement-900 text-xs font-bold hover:bg-basement-accentHover">Получить файл</button>
            </div>
        </div>
    </div>

    <!-- JAVASCRIPT APP LOGIC -->
    <script>
        // --- APP STATE & STORAGE ---
        let uploadedFiles = [];
        let currentUser = {
            nickname: 'Печеньковый_Вор',
            avatar: '🦝'
        };
        let pendingDownloadFileId = null;

        // Bot Raccoons for chat simulation
        const botRaccoons = [
            { name: "Паша-Мусорщик", avatar: "🦝", title: "Модератор" },
            { name: "Ночной Енот", avatar: "🦊", title: "Ночной странник" },
            { name: "Енот-Хакер", avatar: "💻", title: "Специалист по скриптам" },
            { name: "Пухлый Печенька", avatar: "🍪", title: "Любитель сладостей" }
        ];

        const botPhrases = [
            "Кто-то видел где лежит вчерашний ZIP архив?",
            "О, круто! Новый хабар подъехал!",
            "Не забудьте поставить пароль на важные доки 🗝️",
            "Еноты не спят, еноты качают 🚀",
            "Ребят, у кого есть рецепт крафтового печенья?",
            "Подвал робит идеально, спасибо админу 🦝🔥",
            "Только что скачал картинку — качество бомба!"
        ];

        // Init Demo Data
        window.onload = function() {
            // Seed 2 initial demo files
            createMockFile("Secret_Recipes_2026.pdf", 4587520, "24h", false, "podval-pass");
            createMockFile("Raccoon_Meme_Collection.zip", 18454937, "7d", true, null);

            // Populate Initial Chat
            initChatMessages();

            // Start simulated online count updates & random bot chat messages
            setInterval(updateOnlineCounter, 12000);
            setInterval(triggerRandomBotMessage, 15000);
        };

        // --- NAVIGATION TABS ---
        function switchTab(tabId) {
            document.querySelectorAll('.tab-section').forEach(sec => sec.classList.add('hidden'));
            document.getElementById('section-' + tabId).classList.remove('hidden');

            // Update Header Nav Active States
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('bg-basement-700', 'text-white', 'shadow');
                btn.classList.add('text-gray-400');
            });
            
            const activeNav = document.getElementById('nav-' + tabId);
            if (activeNav) {
                activeNav.classList.add('bg-basement-700', 'text-white', 'shadow');
                activeNav.classList.remove('text-gray-400');
            }

            // Hide badge if chat visited
            if (tabId === 'chat') {
                document.getElementById('chat-badge').classList.add('hidden');
                document.getElementById('mob-chat-dot').classList.add('hidden');
                setTimeout(scrollChatToBottom, 100);
            }
        }

        // --- FILE UPLOAD LOGIC ---
        function handleFileSelect(event) {
            const files = event.target.files;
            if (!files || files.length === 0) return;

            for (let i = 0; i < files.length; i++) {
                processFileUpload(files[i]);
            }
            event.target.value = ''; // Reset input
        }

        // Drag & Drop Handling
        const dropZone = document.getElementById('drop-zone');

        ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(eventName => {
            dropZone.addEventListener(eventName, preventDefaults, false);
        });

        function preventDefaults(e) {
            e.preventDefault();
            e.stopPropagation();
        }

        ['dragenter', 'dragover'].forEach(eventName => {
            dropZone.addEventListener(eventName, () => dropZone.classList.add('border-basement-neon', 'bg-basement-800/90'), false);
        });

        ['dragleave', 'drop'].forEach(eventName => {
            dropZone.addEventListener(eventName, () => dropZone.classList.remove('border-basement-neon', 'bg-basement-800/90'), false);
        });

        dropZone.addEventListener('drop', (e) => {
            const dt = e.dataTransfer;
            const files = dt.files;
            for (let i = 0; i < files.length; i++) {
                processFileUpload(files[i]);
            }
        });

        function processFileUpload(file) {
            const fileId = generateId(8);
            const expiry = document.getElementById('setting-expiry').value;
            const password = document.getElementById('setting-password').value || null;
            const burnAfterDownload = document.getElementById('setting-burn').checked;

            const fileObj = {
                id: fileId,
                name: file.name,
                size: file.size,
                type: getFileTypeCategory(file.name),
                expiry: expiry,
                password: password,
                burnAfterDownload: burnAfterDownload,
                link: `podval-enota.local/file/${fileId}`,
                uploadDate: new Date(),
                progress: 0,
                status: 'uploading'
            };

            uploadedFiles.unshift(fileObj);
            renderFileList();
            renderStash();
            updateChatAttachBar();

            showToast(`📦 Началась загрузка "${file.name}"`);

            // Simulate progress animation
            let progress = 0;
            const interval = setInterval(() => {
                progress += Math.floor(Math.random() * 25) + 15;
                if (progress >= 100) {
                    progress = 100;
                    fileObj.progress = 100;
                    fileObj.status = 'ready';
                    clearInterval(interval);
                    renderFileList();
                    renderStash();
                    updateChatAttachBar();
                    showToast(`✅ Файл "${file.name}" успешно сохранен в подвале!`);
                } else {
                    fileObj.progress = progress;
                    updateFileProgressUI(fileObj.id, progress);
                }
            }, 300);
        }

        function createMockFile(name, size, expiry, burn, password) {
            const id = generateId(8);
            uploadedFiles.push({
                id: id,
                name: name,
                size: size,
                type: getFileTypeCategory(name),
                expiry: expiry,
                password: password,
                burnAfterDownload: burn,
                link: `podval-enota.local/file/${id}`,
                uploadDate: new Date(),
                progress: 100,
                status: 'ready'
            });
            renderFileList();
            renderStash();
            updateChatAttachBar();
        }

        // --- RENDER FILES LIST ---
        function renderFileList() {
            const container = document.getElementById('file-list-container');
            const emptyState = document.getElementById('empty-file-state');

            if (uploadedFiles.length === 0) {
                container.innerHTML = '';
                container.appendChild(emptyState);
                return;
            }

            container.innerHTML = '';
            uploadedFiles.forEach(file => {
                const card = document.createElement('div');
                card.className = "basement-card p-4 rounded-2xl border border-gray-800 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 transition hover:border-gray-700";

                const icon = getFileIcon(file.type);

                card.innerHTML = `
                    <div class="flex items-center gap-3 w-full sm:w-auto">
                        <div class="w-12 h-12 rounded-xl bg-basement-800 border border-gray-700 flex items-center justify-center text-xl shrink-0">
                            ${icon}
                        </div>
                        <div class="overflow-hidden space-y-1">
                            <h4 class="font-medium text-white text-sm truncate max-w-[220px] sm:max-w-xs" title="${file.name}">${file.name}</h4>
                            <div class="flex flex-wrap items-center gap-2 text-xs font-mono text-gray-400">
                                <span>${formatBytes(file.size)}</span>
                                <span>•</span>
                                <span class="text-amber-400"><i class="fa-regular fa-clock text-[10px]"></i> ${file.expiry}</span>
                                ${file.password ? `<span class="text-emerald-400"><i class="fa-solid fa-lock text-[10px]"></i> Пароль</span>` : ''}
                                ${file.burnAfterDownload ? `<span class="text-basement-trash"><i class="fa-solid fa-bomb text-[10px]"></i> Одноразовый</span>` : ''}
                            </div>
                        </div>
                    </div>

                    ${file.status === 'uploading' ? `
                        <div class="w-full sm:w-48 space-y-1">
                            <div class="flex justify-between text-xs font-mono text-gray-400">
                                <span>Загрузка...</span>
                                <span id="prog-text-${file.id}">${file.progress}%</span>
                            </div>
                            <div class="w-full bg-basement-900 rounded-full h-2 overflow-hidden border border-gray-800">
                                <div id="prog-bar-${file.id}" class="bg-gradient-to-r from-basement-accent to-basement-neon h-full transition-all duration-300" style="width: ${file.progress}%"></div>
                            </div>
                        </div>
                    ` : `
                        <div class="flex items-center gap-2 w-full sm:w-auto justify-end border-t sm:border-t-0 pt-2 sm:pt-0 border-gray-800">
                            <button onclick="copyFileLink('${file.link}')" class="px-3 py-1.5 rounded-xl bg-basement-800 hover:bg-basement-700 text-gray-200 text-xs font-medium border border-gray-700 transition flex items-center gap-1.5">
                                <i class="fa-regular fa-copy text-basement-accent"></i>
                                <span>Ссылка</span>
                            </button>

                            <button onclick="shareFileToChat('${file.id}')" title="Поделиться в чате" class="px-3 py-1.5 rounded-xl bg-basement-800 hover:bg-basement-700 text-basement-neon text-xs font-medium border border-gray-700 transition flex items-center gap-1.5">
                                <i class="fa-solid fa-comment-dots"></i>
                            </button>

                            <button onclick="downloadFile('${file.id}')" class="px-3 py-1.5 rounded-xl bg-basement-accent hover:bg-basement-accentHover text-basement-900 text-xs font-bold transition flex items-center gap-1.5">
                                <i class="fa-solid fa-download"></i>
                                <span>Скачать</span>
                            </button>

                            <button onclick="deleteFile('${file.id}')" class="p-1.5 rounded-xl text-gray-500 hover:text-basement-trash hover:bg-basement-800 transition">
                                <i class="fa-solid fa-trash-can"></i>
                            </button>
                        </div>
                    `}
                `;

                container.appendChild(card);
            });
        }

        function updateFileProgressUI(id, progress) {
            const bar = document.getElementById(`prog-bar-${id}`);
            const text = document.getElementById(`prog-text-${id}`);
            if (bar) bar.style.width = `${progress}%`;
            if (text) text.innerText = `${progress}%`;
        }

        // --- DOWNLOAD & ACTIONS ---
        function downloadFile(id) {
            const file = uploadedFiles.find(f => f.id === id);
            if (!file) return;

            if (file.password) {
                pendingDownloadFileId = id;
                document.getElementById('modal-pass-input').value = '';
                document.getElementById('modal-error').classList.add('hidden');
                document.getElementById('password-modal').classList.remove('hidden');
                return;
            }

            executeDownload(file);
        }

        function verifyFilePassword() {
            const inputPass = document.getElementById('modal-pass-input').value;
            const file = uploadedFiles.find(f => f.id === pendingDownloadFileId);

            if (file && file.password === inputPass) {
                closePasswordModal();
                executeDownload(file);
            } else {
                document.getElementById('modal-error').classList.remove('hidden');
            }
        }

        function closePasswordModal() {
            document.getElementById('password-modal').classList.add('hidden');
            pendingDownloadFileId = null;
        }

        function executeDownload(file) {
            showToast(`📥 Загрузка "${file.name}" началась!`);

            // Check burn condition
            if (file.burnAfterDownload) {
                setTimeout(() => {
                    showToast(`🔥 Файл "${file.name}" самоуничтожился после скачивания!`, 'danger');
                    deleteFile(file.id);
                }, 1500);
            }
        }

        function copyFileLink(link) {
            // Clipboard copy fallbacks
            const tempInput = document.createElement("input");
            tempInput.value = link;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand("copy");
            document.body.removeChild(tempInput);

            showToast(`📋 Ссылка скопирована: ${link}`);
        }

        function deleteFile(id) {
            uploadedFiles = uploadedFiles.filter(f => f.id !== id);
            renderFileList();
            renderStash();
            updateChatAttachBar();
            showToast(`🗑️ Файл утилизирован из подвала`);
        }

        function clearCompletedUploads() {
            uploadedFiles = uploadedFiles.filter(f => f.status === 'uploading');
            renderFileList();
            renderStash();
            updateChatAttachBar();
            showToast(`🧹 Список файлов очищен`);
        }

        // --- STASH GALLERY LOGIC ---
        function renderStash() {
            const grid = document.getElementById('stash-grid');
            const emptyState = document.getElementById('stash-empty');
            const stashCount = document.getElementById('stash-count');
            const stashSizeInfo = document.getElementById('stash-size-info');

            stashCount.innerText = uploadedFiles.length;

            let totalSize = uploadedFiles.reduce((acc, f) => acc + f.size, 0);
            stashSizeInfo.innerText = `Занято: ${formatBytes(totalSize)}`;

            if (uploadedFiles.length === 0) {
                grid.innerHTML = '';
                grid.appendChild(emptyState);
                return;
            }

            grid.innerHTML = '';
            uploadedFiles.forEach(file => {
                const item = document.createElement('div');
                item.className = "basement-card p-4 rounded-2xl border border-gray-800 space-y-3 flex flex-col justify-between";
                
                item.innerHTML = `
                    <div class="flex items-start justify-between">
                        <div class="text-3xl p-3 bg-basement-900 rounded-xl border border-gray-800">
                            ${getFileIcon(file.type)}
                        </div>
                        <span class="text-[10px] font-mono px-2 py-0.5 bg-basement-800 text-gray-400 rounded-md border border-gray-700">
                            ${file.expiry}
                        </span>
                    </div>

                    <div>
                        <h4 class="font-medium text-white text-sm truncate" title="${file.name}">${file.name}</h4>
                        <p class="text-xs text-gray-400 font-mono">${formatBytes(file.size)}</p>
                    </div>

                    <div class="pt-2 border-t border-gray-800/80 flex items-center justify-between text-xs">
                        <button onclick="copyFileLink('${file.link}')" class="text-basement-accent hover:underline font-mono">
                            <i class="fa-regular fa-copy mr-1"></i> Ссылка
                        </button>
                        <button onclick="downloadFile('${file.id}')" class="px-3 py-1 bg-basement-800 hover:bg-basement-700 text-gray-200 rounded-lg border border-gray-700 transition">
                            <i class="fa-solid fa-download"></i>
                        </button>
                    </div>
                `;
                grid.appendChild(item);
            });
        }

        // --- LIVE CHAT SYSTEM ---
        function initChatMessages() {
            const chatBox = document.getElementById('chat-messages');
            chatBox.innerHTML = '';

            const initialMsgs = [
                { user: "Паша-Мусорщик", avatar: "🦝", title: "Модератор", text: "Добро пожаловать в Подвал Енота! Загружайте файлы, делитесь ссылками в чате.", time: "12:30" },
                { user: "Ночной Енот", avatar: "🦊", title: "Ночной странник", text: "Кто забросил архивы на 18 ГБ? Подвал стал еще уютнее 📦", time: "12:32" },
                { user: "Енот-Хакер", avatar: "💻", title: "Специалист", text: "Проверил шифрование — все четко, файлы под надежным замком 🔑", time: "12:35" }
            ];

            initialMsgs.forEach(msg => appendChatMessage(msg.user, msg.avatar, msg.title, msg.text, msg.time));
        }

        function handleSendMessage(e) {
            e.preventDefault();
            const input = document.getElementById('chat-input');
            const text = input.value.trim();

            if (!text) return;

            const now = new Date();
            const timeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;

            appendChatMessage(currentUser.nickname, currentUser.avatar, "Вы", text, timeStr, true);
            input.value = '';
            scrollChatToBottom();
        }

        function appendChatMessage(user, avatar, title, text, time, isSelf = false) {
            const chatBox = document.getElementById('chat-messages');
            const msgDiv = document.createElement('div');
            
            msgDiv.className = `flex items-start gap-3 ${isSelf ? 'flex-row-reverse' : ''}`;

            // Parse file link format if present
            let formattedText = text.replace(/(podval-enota\.local\/file\/[a-zA-Z0-9]+)/g, 
                '<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded bg-basement-accent/20 text-basement-accent border border-basement-accent/30 font-mono text-xs cursor-pointer hover:underline" onclick="copyFileLink(\'$1\')"><i class="fa-solid fa-paperclip"></i> $1</span>');

            msgDiv.innerHTML = `
                <div class="w-9 h-9 rounded-xl bg-basement-800 border border-gray-700 flex items-center justify-center text-lg shrink-0 select-none shadow">
                    ${avatar}
                </div>
                <div class="space-y-1 max-w-[80%]">
                    <div class="flex items-center gap-2 ${isSelf ? 'flex-row-reverse' : ''}">
                        <span class="text-xs font-semibold ${isSelf ? 'text-basement-accent' : 'text-gray-200'}">${user}</span>
                        <span class="text-[10px] px-1.5 py-0.2 rounded bg-basement-800 text-gray-400 font-mono">${title}</span>
                        <span class="text-[10px] text-gray-500 font-mono">${time}</span>
                    </div>
                    <div class="p-3 rounded-2xl text-sm leading-relaxed ${isSelf ? 'bg-basement-accent text-basement-900 font-medium rounded-tr-none' : 'bg-basement-800/90 text-gray-200 border border-gray-700/80 rounded-tl-none'} shadow">
                        ${formattedText}
                    </div>
                </div>
            `;

            chatBox.appendChild(msgDiv);
            scrollChatToBottom();
        }

        function shareFileToChat(fileId) {
            const file = uploadedFiles.find(f => f.id === fileId);
            if (!file) return;

            switchTab('chat');
            const now = new Date();
            const timeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
            
            const msgText = `Зацените файл: **${file.name}** (${formatBytes(file.size)}) 👉 ${file.link}`;
            appendChatMessage(currentUser.nickname, currentUser.avatar, "Вы", msgText, timeStr, true);
            showToast(`💬 Ссылка на файл отправлена в чат!`);
        }

        function triggerFileShareInChat() {
            if (uploadedFiles.length === 0) {
                showToast(`⚠️ В вашей заначке нет файлов. Сначала загрузите файл!`, 'warning');
                return;
            }
            shareFileToChat(uploadedFiles[0].id);
        }

        function updateChatAttachBar() {
            const bar = document.getElementById('chat-attach-bar');
            const container = document.getElementById('chat-attach-files');

            if (uploadedFiles.length === 0) {
                bar.classList.add('hidden');
                return;
            }

            bar.classList.remove('hidden');
            container.innerHTML = '';

            uploadedFiles.slice(0, 4).forEach(file => {
                const btn = document.createElement('button');
                btn.className = "px-2.5 py-1 bg-basement-800 hover:bg-basement-700 text-gray-300 rounded-lg border border-gray-700 text-xs flex items-center gap-1.5 shrink-0 transition";
                btn.onclick = () => shareFileToChat(file.id);
                btn.innerHTML = `
                    <i class="fa-solid fa-file-arrow-up text-basement-accent text-[10px]"></i>
                    <span class="truncate max-w-[100px]">${file.name}</span>
                `;
                container.appendChild(btn);
            });
        }

        function sendQuickSticker(sticker) {
            const now = new Date();
            const timeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
            appendChatMessage(currentUser.nickname, currentUser.avatar, "Вы", sticker, timeStr, true);
        }

        function setAvatar(emoji) {
            currentUser.avatar = emoji;
            document.getElementById('header-avatar').innerText = emoji;
            document.querySelectorAll('.avatar-btn').forEach(btn => btn.classList.remove('ring-2', 'ring-basement-accent'));
            event.currentTarget.classList.add('ring-2', 'ring-basement-accent');
        }

        function updateUserProfile() {
            const nick = document.getElementById('chat-user-nickname').value.trim();
            if (nick) {
                currentUser.nickname = nick;
                document.getElementById('header-nickname').innerText = nick;
                showToast(`🦝 Никнейм изменен на "${nick}"`);
            }
        }

        function scrollChatToBottom() {
            const chatBox = document.getElementById('chat-messages');
            chatBox.scrollTop = chatBox.scrollHeight;
        }

        // --- SIMULATED BOT CHAT ACTIVITY ---
        function triggerRandomBotMessage() {
            const randomBot = botRaccoons[Math.floor(Math.random() * botRaccoons.length)];
            const randomPhrase = botPhrases[Math.floor(Math.random() * botPhrases.length)];
            
            const now = new Date();
            const timeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;

            appendChatMessage(randomBot.name, randomBot.avatar, randomBot.title, randomPhrase, timeStr);

            // Show indicator if user not on chat tab
            const chatSec = document.getElementById('section-chat');
            if (chatSec.classList.contains('hidden')) {
                document.getElementById('chat-badge').classList.remove('hidden');
                document.getElementById('mob-chat-dot').classList.remove('hidden');
            }
        }

        function updateOnlineCounter() {
            const count = Math.floor(Math.random() * 8) + 10;
            document.getElementById('online-count').innerText = `В подвале: ${count} енотов`;
        }

        // --- HELPER UTILITIES ---
        function generateId(length) {
            const chars = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
            let result = '';
            for (let i = 0; i < length; i++) {
                result += chars.charAt(Math.floor(Math.random() * chars.length));
            }
            return result;
        }

        function formatBytes(bytes, decimals = 2) {
            if (bytes === 0) return '0 Bytes';
            const k = 1024;
            const dm = decimals < 0 ? 0 : decimals;
            const sizes = ['Bytes', 'KB', 'MB', 'GB', 'TB'];
            const i = Math.floor(Math.log(bytes) / Math.log(k));
            return parseFloat((bytes / Math.pow(k, i)).toFixed(dm)) + ' ' + sizes[i];
        }

        function getFileTypeCategory(filename) {
            const ext = filename.split('.').pop().toLowerCase();
            if (['jpg', 'jpeg', 'png', 'gif', 'svg', 'webp'].includes(ext)) return 'image';
            if (['mp4', 'mkv', 'avi', 'mov'].includes(ext)) return 'video';
            if (['zip', 'rar', '7z', 'tar', 'gz'].includes(ext)) return 'archive';
            if (['pdf', 'doc', 'docx', 'txt', 'md'].includes(ext)) return 'document';
            return 'other';
        }

        function getFileIcon(type) {
            switch (type) {
                case 'image': return '🖼️';
                case 'video': return '🎥';
                case 'archive': return '📦';
                case 'document': return '📄';
                default: return '📁';
            }
        }

        function togglePasswordVisibility() {
            const input = document.getElementById('setting-password');
            const icon = document.getElementById('pwd-icon');
            if (input.type === 'password') {
                input.type = 'text';
                icon.classList.remove('fa-eye');
                icon.classList.add('fa-eye-slash');
            } else {
                input.type = 'password';
                icon.classList.remove('fa-eye-slash');
                icon.classList.add('fa-eye');
            }
        }

        // TOAST NOTIFICATIONS
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            
            let bg = 'bg-basement-800 border-gray-700 text-white';
            if (type === 'danger') bg = 'bg-basement-trash text-white border-red-500';
            if (type === 'warning') bg = 'bg-amber-600 text-white border-amber-400';

            toast.className = `toast-animate px-4 py-3 rounded-2xl border shadow-xl text-xs font-semibold flex items-center gap-2 ${bg} pointer-events-auto`;
            toast.innerHTML = `<span>${message}</span>`;

            container.appendChild(toast);

            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateY(20px)';
                toast.style.transition = 'all 0.3s ease';
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }
    </script>
</body>
</html>
```