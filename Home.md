``<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Claude AI - مساعد الذكاء الاصطناعي</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #D97757;
            --primary-dark: #C66346;
            --primary-light: #E8A08E;
            --bg-main: #2B2B2B;
            --bg-sidebar: #1E1E1E;
            --bg-message: #3A3A3A;
            --text-primary: #FFFFFF;
            --text-secondary: #B0B0B0;
            --border: #444444;
            --hover: #4A4A4A;
            --accent: #7C3AED;
            --success: #10B981;
            --warning: #F59E0B;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            background: var(--bg-main);
            color: var(--text-primary);
            height: 100vh;
            overflow: hidden;
        }

        .container {
            display: flex;
            height: 100vh;
        }

        /* Sidebar */
        .sidebar {
            width: 260px;
            background: var(--bg-sidebar);
            border-left: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            transition: all 0.3s ease;
        }

        .sidebar-header {
            padding: 20px;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .logo {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, var(--primary), var(--primary-light));
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 20px;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.05); opacity: 0.9; }
        }

        .new-chat-btn {
            margin: 15px;
            padding: 12px 20px;
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 15px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .new-chat-btn:hover {
            background: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(217, 119, 87, 0.3);
        }

        .chat-history {
            flex: 1;
            overflow-y: auto;
            padding: 10px;
        }

        .chat-item {
            padding: 12px 15px;
            margin-bottom: 5px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s ease;
            color: var(--مرحباً بكم في ويكي فاتا! <!DOCTYPE html> <html lang="ar" dir="rtl"> <head> <meta charset="UTF-8"> <meta name="viewport" content="width=device-width, virtual-scale=1.0"> <title>منصة الذكاء الاصطناعي المتقدم</title> <script src="https://cdn.tailwindcss.com"></script> <script> theme tailwind.config = {: { تمديد: { الألوان: { 'ai-primary': '#8B5CF6'، 'ai- Secondary': '#A78BFA'، 'ai-dark': '#5B21B6'، 'ai-light': '#E9D5FF'، 'ai-accent': '#F59E0B'، }، الرسوم المتحركة: { 'float': 'float 6s easy-in-out infinite'، 'glow': 'glow 2s ease-in-out infinite alternative', 'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite', } } } } </script> <style> @keyframes float { 0%, 100% { transform: translateY(0px); } 50% { transform: translateY(-20px); } } @keyframes glow { from { box-shadow: 0 0 20px #8B5CF6; } to { box-shadow: 0 0 40px #8B5CF6, 0 0 60px #8B5CF6; } } .gradient-bg { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); } . تأثير الزجاج { مرشح الخلفية: طمس (16 بكسل) ؛ الخلفية: rgba (139، 92، 246، 0.1) ؛ الحدود: 1 بكسل صلبة rgba (255، 255، 255، 0.2) ؛ } . عداد الرموز { الانتقال: كل 0.3 ثانية سهولة ؛ } . الظل المحسن { ظل الصندوق: 0 25 بكسل 50 بكسل -12 بكسل rgba (139، 92، 246، 0.25) ؛ } </style> </head> <body class="bg-gray-900 text-white overflow-x-hidden"> <!-- Navigation --> <nav class="fixed top-0 w-full z-50 glass-effect"> <div class="container mx-auto px-6 py-4"> <div class="flex items-center justify-between"> <div class="flex items-center space-x-4 rtl:space-x-reverse"> <div class="w-10 h-10 bg-gradient-to-r from-ai-primary to-ai-secondary rounded-full animate-glow"></div> <h1 class="text-2xl font-bold bg-gradient-to-r from-ai-primary to-ai-secondary bg-clip-text text-transparent"> مركز أبحاث الذكاء الاصطناعي </h1> </div> <div class="مخفي md:flex space-x-6 rtl:space-x-reverse"> <a href="#home" class="hover:text-ai-primary transition-colors">الرئيسية</a> <a href="#features" class="hover:text-ai-primary transition-colors">المميزات</a> <a href="#research" class="hover:text-ai-primary transition-colors">الأبحاث</a> <a href="#contact" class="hover:text-ai-primary transition-colors">اتصل بنا</a> </div> <button class="md:hidden text-ai-primary"> <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"> <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path> </svg> </button> </div> </div> </nav> <!-- قسم البطل --> <section id="home" class="relative min-h-screen flex items-center justify-center gradient-bg"> <div class="absolute inset-0 opacity-20"> <div class="animate-float absolute top-20 left-20 w-72 h-72 bg-ai-primary rounded-full mix-blend-multiply filter blur-xl"></div> <div class="animate-float absolute top-40 right-20 w-96 h-96 bg-ai-secondary rounded-full mix-blend-multiply filter blur-xl animation-delay-2000"></div> <div class="animate-float absolute أسفل-20 يسار-1/2 w-80 h-80 bg-ai-accent rounded-full mix-blend-multiply filter تمويه-xl Animation-delay-4000"></div> </div> <div class="container mx-auto px-6 text-center النسبي z-10"> <h1 class="text-6xl md:text-8xl Font-bold mb-8 animate-pulse-slow"> <span class="bg-gradient-to-r from-ai-light via-ai-primary to-ai- Secondary bg-clip-text text-transparent"> الذكاء الاصطناعي </span> </h1> <p class="text-xl md:text-2xl mb-12 text-gray-200 max-w-4xl mx-auto Leading-relaxed"> الذكاء الاصطناعي مع دعم موسع للتوكن ومعدات متقدمة </p> <!-- Token Counter Display --> <div class="glass-effect rounded-2xl p-8 mb-8 max-w-2xl mx-auto improved-shadow"> <h3 class="text-2xl font-bold mb-4 text-ai-primary">سعة التوكن المحسنة</h3> <div class="flex justify-center items-center space-x-8 rtl:space-x-reverse"> <div class="text-center"> <div class="text-4xl font-bold text-red-400 mb-2">8,000</div> <div class="text-sm text-gray-400">النظام السابق</div> </div> <div class="text-ai-accent text-3xl">←</div> <div class="text-center"> <div class="text-4xl font-bold text-green-400 mb-2 animate-glow">16,000</div> <div class="text-sm text-ai-primary font-semibold">النظام المحسن</div> </div> <div class="mt-6"> <div class="bg-gray-800 rounded-full h-4 overflow-hidden"> <div class="h-full bg-gradient-to-r from-ai-primary to-ai-secondary rounded-full animate-pulse" style="width: 100%"></div> </div> <p class="text-sm text-ai-light mt-2">تحسين بنسبة 100% في سعة المعالجة</p> </div> </div> <div class="flex flex-col md:flex-row gap-6 justify-center"> <button class="bg-gradient-to-r from-ai-primary to-ai-secondary hover:from-ai-secondary hover:to-ai-primary px-8 py-4 rounded-full text-white font-bold text-lg transition-all duration-300 transform hover:scale-105 Enhanced-shadow"> ابدأ التطوير الآن </button> <button class="glass-effect hover:bg-ai-primary/20 px-8 py-4 rounded-full text-ai-light font-bold text-lg transition-all duration-300 transform hover:scale-105"> الأبحاث </button> </div> </div> </section> <!-- Features Section --> <section id="features" class="py-20 bg-gray-800"> <div class="container mx-auto px-6"> <h2 class="text-4xl md:text-6xl font-bold text-center mb-16 bg-gradient-to-r from-ai-primary to-ai-secondary bg-clip-text text-transparent"> المميزات المتقدمة </h2> <div class="grid md:grid-cols-3 gap-8"> <!-- Feature 1: Enhanced Token Processing --> <div class="glass-effect p-8 rounded-2xl hover:bg-ai-primary/10 transition-all duration-300 تحويل hover:-translate-y-2 Enhanced-shadow"> <div class="w-16 h-16 bg-gradient-to-r من-ai-primary إلى-ai-ثانوي rounded-full flex items-center justify-center mb-6 animate-glow"> <svg class="w-8 h-8 text-white" fill="none" السكتة الدماغية = "currentColor" viewBox = "0 0 24 24"> <pathstroke-linecap="round" السكتة الدماغية-linejoin="round" السكتة الدماغية-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path> </svg> </div> <h3 class="text-2xlfont-bold mb-4 text-ai-primary">معالجة متقدمة للتوكن</h3> <p class="text-gray-300 الرائدة-ريلاكسيد"> تم تطوير النظام لمضاعفة التوكن من 8,000 إلى 16,000 مع تحسينات في السرعة والدقة </p> </div> <!-- Feature 2: System Vulnerability Analysis --> <div class="glass-effect p-8 rounded-2xl hover:bg-ai-primary/10 transition-all duration-300 transform hover:-translate-y-2 improved-shadow"> <div class="w-16 h-16 bg-gradient-to-r from-ai-secondary to-ai-accent rounded-full flex items-center justify-center mb-6 animate-glow"> <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"> <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.031 9-11.622 0-1.042-.133-2.052-.382-3.016z"></path> </svg> </div> <h3 class="text-2xlfont-bold mb-4 text-ai- Secondary">تحليل النقاط</h3> <p فئة = "نص-رمادي-300 الرائدة في مجال تطوير حلول التكنولوجيا </p> </div> <!-- الميزة 3: تطوير الأبحاث --> <div class="glass-effect p-8 rounded-2xl hover:bg-ai-primary/10 Transition-all Duration-300 Transform hover:-translate-y-2 improved-shadow"> <div class="w-16 h-16 bg-gradient-to-r from-ai-accent to-ai-primary rounded-full flex items-center justify-center mb-6 animate-glow"> <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"> <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"></path> </svg> </div> <h3 class="text-2xl Font-bold mb-4 text-ai-accent">الأبحاث العلمية الجديدة</h3> <p class="text-gray-300 الرائدة في مجال البحث العلمي"> الباحثين المتقدمين عن خوارزميات البحث المستقبلية للذكاء الاصطناعي صناعي </p> </div> </div> </div> </section> <!-- قسم تحسين الكود --> <section class="py-20 bg-gray-900"> <div class="container mx-auto px-6"> <h2 class="text-4xl md:text-6xl Font-bold text-center mb-16 bg-gradient-to-r من-ai-primary إلى-ai- Secondary bg-clip-text text-transparent"> تحسين الكود المتقدم </h2> <div class="max-w-6xl mx-auto"> <div class="glass-effect rounded-2xl p-8 Enhanced-shadow"> <div class="flex items-center justify-between mb-6"> <h3 class="text-2xl Font-bold text-ai-primary">محسن التوكن المتقدم</h3> <div class="flex space-x-2 rtl:space-x-reverse"> <div class="w-3 h-3 bg-red-500 rounded-full"></div> <div class="w-3 h-3 bg-yellow-500 rounded-full"></div> <div class="w-3 h-3 bg-green-500 rounded-full"></div> </div> </div> <div class="bg-gray-800 rounded-lg p-6 overflow-x-auto"> <pre class="text-sm text-gray-300"><code class="language-python"> <span class="text-ai-primary">class</span> <span class="text-ai-secondary">EnhancedTokenProcessor</span>:<span class="text-ai-primary">def</span> <span class="text-ai-accent">__init__</span>(<span class="text-blue-400">self</span>): <span class="text-blue-400">self</span>.max_tokens = <span class="text-green-400">16000</span> <span class="text-gray-500"># مضاعف من 8000</span> <span class="text-blue-400">self</span>.optimization_level = <span class="text-green-400">"advanced"</span> <span class="text-blue-400">self</span>.vulnerability_scanner = <span class="text-ai-primary">True</span> <span class="text-ai-primary">def</span> <span class="text-ai-accent">process_enhanced_tokens</span>(<span class="text-blue-400">self</span>, input_data): <span class="text-gray-500"># تحسين معالجة التوكن مع فحص الثغرات</span> processing_data = <span class="text-blue-400">self</span>.optimize_processing(input_data) exploit_check = <span class="text-blue-400">self</span>.scan_vulnerabilities(processed_data) <span class="text-ai-primary">return</span> { <span class="text-green-400">'data'</span>: processing_data, <span class="text-green-400">'security_status'</span>: exploit_check, <span class="text-green-400">'token_count'</span>: <span class="text-blue-400">len</span>(processed_data), <span class="text-green-400">'performance'</span>: <span class="text-green-400">'enhanced'</span> } <span class="text-ai-primary">def</span> <span class="text-ai-accent">scan_vulnerabilities</span>(<span class="text-blue-400">self</span>, data): <span class="text-gray-500"># فحص نقاط الضعف في النظام</span> vulnerabilities = [] <span class="text-ai-primary">for</span> token <span class="text-ai-primary">in</span> data: <span class="text-ai-primary">if</span> <span class="text-blue-400">self</span>.detect_security_risk(token): الثغرات.append(token) <span class="text-ai-primary">return</span> { <span class="text-green-400">'آمن'</span>:<span class="text-blue-400">len</span>(vulnerabilities) == <span class="text-green-400">0</span>, <span class="text-green-400">'issues_found'</span>: vulnerabilities } </code></pre> </div> </div> </div> </div> </div> </section> <!-- Research Section --> <section id="research" class="py-20 bg-gray-800"> <div class="container mx-auto px-6"> <h2 class="text-4xl md:text-6xl font-bold text-center mb-16 bg-gradient-to-r from-ai-primary to-ai-secondary bg-clip-text text-transparent"> أحدث الأبحاث </h2> <div class="grid md:grid-cols-2 الفجوة-12 max-w-6xl mx-auto"> <div class="glass-effect p-8 rounded-2xl hover:bg-ai-primary/10 Transition-all Duration-300 Enhanced-shadow"> <h3 class="text-2xlfont-bold mb-4 text-ai-primary">تطوير سليم التوكن</h3> <p class="text-gray-300 mb-4 الرائدة-relaxed"> بحث متقدم في تطوير خوارزميات التشفير التوكن المفقود السعة من 8,000 إلى 16,000 توكن مع الحفاظ على الدقة والسرعة. </p> <div class="space-y-2"> <div class="flex justify-between"> <span class="text-ai-light">التقدم:</span> <span class="text-green-400 font-bold">95%</span> </div> <div class="w-full bg-gray-700 rounded-full h-2"> <div class="bg-gradient-to-r from-ai-primary to-green-400 h-2 rounded-full" style="width: 95%"></div> </div> </div> </div> <div class="glass-effect p-8 rounded-2xl hover:bg-ai-primary/10 transition-all duration-300 Enhanced-shadow"> <h3 class="text-2xl font-bold mb-4 text-ai-secondary">أمان لأنظمة الذكاء الاصطناعي</h3> <p class="text-gray-300 mb-4 الرائدة-ريلاكسيد"> استكشاف ونقاط الضعف في أنظمة الذكاء الاصطناعي وتطوير التكنولوجيا المتقدمة والأمن. </p> <div class="space-y-2"> <div class="flex justify-between"> <span class="text-ai-light">التقدم:</span> <span class="text-yellow-400 font-bold">78%</span> </div> <div class="w-full bg-gray-700 rounded-full h-2"> <div class="bg-gradient-to-r from-ai-secondary to-yellow-400 h-2 rounded-full" style="width: 78%"></div> </div> </div> </div> </div> </div> </div> </section> <!-- Footer --> <footer class="py-12 bg-gray-900 border-t border-gray-800"> <div class="container mx-auto px-6 text-center"> <div class="flex items-center justify-center space-x-4 rtl:space-x-reverse mb-6"> <div class="w-8 h-8 bg-gradient-to-r from-ai-primary to-ai- Secondary rounded-full animate-glow"></div> <h3 class="text-2xl Font-bold bg-gradient-to-r from-ai-primary to-ai- Secondary bg-clip-text text-transparent"> مركز أبحاث الذكاء الاصطناعي </h3> </div> <p class="text-gray-400 mb-6"> منصة متطورة للأبحاث والتطوير الاصطناعي مع تحسينات مستمرة </p> <div class="flex justify-center space-x-6 rtl:space-x-reverse text-gray-400"> <a href="#" class="hover:text-ai-primary Transition-colors">الخصوصية</a> <a href="#" class="hover:text-ai-primary Transition-colors">الشروط</a> <a href="#" class="hover:text-ai-primary transition-colors">الدعم</a> <a href="#" class="hover:text-ai-primary transition-colors">التواصل</a> </div> <div class="mt-8 pt-8 border-t border-gray-800"> <p class="text-gray-500">© 2024 مركز أبحاث الذكاء الاصطناعي. جميع الحقوق محفوظة.</p> </div> </div> </footer> <!-- زر إجراء عائم --> <div class="fixed bottom-6 left-6 z-50"> <button class="w-16 h-16 bg-gradient-to-r from-ai-primary to-ai-secondary rounded-full shadow-2xl hover:shadow-ai-primary/50 transition-all duration-300 transform hover:scale-110 animate-glow"> <svg class="w-8 h-8 text-white mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24"> <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"></path> </svg> </button> </div> <script> // دالة رسوم متحركة لعداد الرموز animateTokenCounter() { const tokenElement = document.querySelector('.token-counter'); if (tokenElement) { tokenElement.classList.add('animate-pulse'); } } // تمرير سلس لروابط التنقل document.querySelectorAll('a[href^="#"]').forEach(anchor => { anchor.addEventListener('click', function (e) { e.preventDefault(); const target = document.querySelector(this.getAttribute('href')); if (target) { target.scrollIntoView({ behavior: 'smooth', block: 'start' }); } }); }); // تهيئة الرسوم المتحركة window.addEventListener('load', () => { animateTokenCounter(); }); // إضافة رسوم متحركة للعناصر العائمة const floatingElements = document.querySelectorAll('.animate-float'); floatingElements.forEach((element, index) => { element.style.animationDelay = `${index * 2}s`; }); </script> </body> </html>animationDelay = `${index * 2}s`; }); </script> </body> </html>animationDelay = `${index * 2}s`; }); </script> </body> </html>);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .chat-item:hover {
            background: var(--hover);
            color: var(--text-primary);
        }

        .chat-item.active {
            background: var(--primary);
            color: white;
        }

        .chat-item-icon {
            width: 20px;
            height: 20px;
            opacity: 0.7;
        }

        /* Main Chat Area */
        .main-chat {
            flex: 1;
            display: flex;
            flex-direction: column;
            background: var(--bg-main);
        }

        .chat-header {
            padding: 20px 30px;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: rgba(30, 30, 30, 0.5);
            backdrop-filter: blur(10px);
        }

        .model-selector {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 8px 16px;
            background: var(--bg-message);
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .model-selector:hover {
            background: var(--hover);
        }

        .model-badge {
            padding: 4px 8px;
            background: var(--accent);
            color: white;
            border-radius: 4px;
            font-size: 11px;
            font-weight: 600;
            text-transform: uppercase;
        }

        .messages-container {
            flex: 1;
            overflow-y: auto;
            padding: 30px;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .message {
            display: flex;
            gap: 15px;
            animation: fadeIn 0.3s ease;
            max-width: 900px;
            width: 100%;
            margin: 0 auto;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .message-avatar {
            width: 36px;
            height: 36px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            flex-shrink: 0;
        }

        .user-avatar {
            background: linear-gradient(135deg, #667eea, #764ba2);
        }

        .ai-avatar {
            background: linear-gradient(135deg, var(--primary), var(--primary-light));
        }

        .message-content {
            flex: 1;
            line-height: 1.6;
        }

        .message-content p {
            margin-bottom: 12px;
        }

        .message-content code {
            background: var(--bg-sidebar);
            padding: 2px 6px;
            border-radius: 4px;
            font-family: 'Courier New', monospace;
            color: var(--primary-light);
        }

        .message-content pre {
            background: var(--bg-sidebar);
            padding: 15px;
            border-radius: 8px;
            overflow-x: auto;
            margin: 15px 0;
            border: 1px solid var(--border);
        }

        .typing-indicator {
            display: flex;
            gap: 4px;
            padding: 10px;
        }

        .typing-dot {
            width: 8px;
            height: 8px;
            background: var(--primary);
            border-radius: 50%;
            animation: typing 1.4s infinite;
        }

        .typing-dot:nth-child(2) { animation-delay: 0.2s; }
        .typing-dot:nth-child(3) { animation-delay: 0.4s; }

        @keyframes typing {
            0%, 60%, 100% { transform: translateY(0); opacity: 0.5; }
            30% { transform: translateY(-10px); opacity: 1; }
        }

        /* Input Area */
        .input-area {
            padding: 20px 30px;
            border-top: 1px solid var(--border);
            background: rgba(30, 30, 30, 0.8);
            backdrop-filter: blur(10px);
        }

        .input-container {
            max-width: 900px;
            margin: 0 auto;
            position: relative;
        }

        .input-wrapper {
            display: flex;
            align-items: flex-end;
            gap: 12px;
            background: var(--bg-message);
            border-radius: 12px;
            padding: 12px;
            border: 1px solid var(--border);
            transition: all 0.3s ease;
        }

        .input-wrapper:focus-within {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(217, 119, 87, 0.1);
        }

        .chat-input {
            flex: 1;
            background: transparent;
            border: none;
            color: var(--text-primary);
            font-size: 15px;
            resize: none;
            outline: none;
            min-height: 24px;
            max-height: 200px;
            line-height: 1.5;
            font-family: inherit;
        }

        .chat-input::placeholder {
            color: var(--text-secondary);
        }

        .input-actions {
            display: flex;
            gap: 8px;
        }

        .input-btn {
            width: 36px;
            height: 36px;
            border-radius: 8px;
            border: none;
            background: transparent;
            color: var(--text-secondary);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s ease;
        }

        .input-btn:hover {
            background: var(--hover);
            color: var(--text-primary);
        }

        .send-btn {
            background: var(--primary);
            color: white;
        }

        .send-btn:hover {
            background: var(--primary-dark);
        }

        .send-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        /* Features Grid */
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            padding: 20px;
            max-width: 900px;
            margin: 0 auto;
        }

        .feature-card {
            background: var(--bg-message);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 20px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .feature-card:hover {
            background: var(--hover);
            border-color: var(--primary);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
        }

        .feature-icon {
            width: 40px;
            height: 40px;
            background: var(--primary);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 12px;
            font-size: 20px;
        }

        .feature-title {
            font-weight: 600;
            margin-bottom: 8px;
            color: var(--text-primary);
        }

        .feature-desc {
            font-size: 13px;
            color: var(--text-secondary);
            line-height: 1.4;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .sidebar {
                position: fixed;
                right: -260px;
                z-index: 1000;
                height: 100%;
            }

            .sidebar.open {
                right: 0;
            }

            .main-chat {
                width: 100%;
            }

            .features-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Scrollbar Styling */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }

        ::-webkit-scrollbar-track {
            background: var(--bg-sidebar);
        }

        ::-webkit-scrollbar-thumb {
            background: var(--border);
            border-radius: 4px;
        }

        ::-webkit-scrollbar-thumb:hover {
            background: var(--primary);
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Sidebar -->
        <aside class="sidebar" id="sidebar">
            <div class="sidebar-header">
                <div class="logo">C</div>
                <div>
                    <div style="font-weight: 600;">Claude AI</div>
                    <div style="font-size: 12px; color: var(--text-secondary);">مساعدك الذكي</div>
                </div>
            </div>
            
            <button class="new-chat-btn" onclick="startNewChat()">
                <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/>
                </svg>
                محادثة جديدة
            </button>
            
            <div class="chat-history">
                <div class="chat-item active">
                    <svg class="chat-item-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
                    </svg>
                    تطوير واجهة المستخدم
                </div>
                <div class="chat-item">
                    <svg class="chat-item-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"/>
                    </svg>
                    برمجة تطبيق ويب
                </div>
                <div class="chat-item">
                    <svg class="chat-item-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z"/>
                    </svg>
                    أفكار مشاريع
                </div>
            </div>
        </aside>

        <!-- Main Chat Area -->
        <main class="main-chat">
            <div class="chat-header">
                <div class="model-selector">
                    <span>Claude Opus 4.1</span>
                    <span class="model-badge">الأحدث</span>
                    <svg width="16" height="16" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
                    </svg>
                </div>
                
                <div style="display: flex; gap: 10px;">
                    <button class="input-btn" title="الإعدادات">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                        </svg>
                    </button>
                    <button class="input-btn" onclick="toggleSidebar()" title="القائمة">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>
                </div>
            </div>

            <div class="messages-container" id="messagesContainer">
                <!-- Welcome Screen -->
                <div id="welcomeScreen" style="text-align: center; padding: 40px;">
                    <h1 style="font-size: 32px; margin-bottom: 20px; background: linear-gradient(135deg, var(--primary), var(--primary-light)); -webkit-background-clip: text; -webkit-text-fill-color: transparent;">
                        مرحباً بك في Claude AI
                    </h1>
                    <p style="color: var(--text-secondary); margin-bottom: 40px; font-size: 18px;">
                        مساعدك الذكي للإجابة على الأسئلة وإنجاز المهام المختلفة
                    </p>
                    
                    <div class="features-grid">
                        <div class="feature-card" onclick="sendExample('اشرح لي مفهوم الذكاء الاصطناعي')">
                            <div class="feature-icon">🧠</div>
                            <div class="feature-title">شرح المفاهيم</div>
                            <div class="feature-desc">اشرح لي أي مفهوم بطريقة بسيطة</div>
                        </div>
                        
                        <div class="feature-card" onclick="sendExample('ساعدني في كتابة كود Python')">
                            <div class="feature-icon">💻</div>
                            <div class="feature-title">البرمجة</div>
                            <div class="feature-desc">كتابة وتحسين الأكواد البرمجية</div>
                        </div>
                        
                        <div class="feature-card" onclick="sendExample('أريد أفكار لمشروع تخرج')">
                            <div class="feature-icon">💡</div>
                            <div class="feature-title">الأفكار الإبداعية</div>
                            <div class="feature-desc">توليد أفكار مبتكرة للمشاريع</div>
                        </div>
                        
                        <div class="feature-card" onclick="sendExample('ترجم هذا النص إلى الإنجليزية')">
                            <div class="feature-icon">🌐</div>
                            <div class="feature-title">الترجمة</div>
                            <div class="feature-desc">ترجمة النصوص بين اللغات</div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="input-area">
                <div class="input-container">
                    <div class="input-wrapper">
                        <textarea 
                            class="chat-input" 
                            id="chatInput"
                            placeholder="اكتب رسالتك هنا..."
                            rows="1"
                            onkeydown="handleKeyPress(event)"
                            oninput="autoResize(this)"
                        ></textarea>
                        
                        <div class="input-actions">
                            <button class="input-btn" title="إرفاق ملف">
                                <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.172 7l-6.586 6.586a2 2 0 102.828 2.828l6.414-6.586a4 4 0 00-5.656-5.656l-6.415 6.585a6 6 0 108.486 8.486L20.5 13"/>
                                </svg>
                            </button>
                            <button class="input-btn send-btn" id="sendBtn" onclick="sendMessage()" title="إرسال">
                                <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"/>
                                </svg>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <script>
        let isTyping = false;
        let messageHistory = [];

        function toggleSidebar() {
            const sidebar = document.getElementById('sidebar');
            sidebar.classList.toggle('open');
        }

        function startNewChat() {
            messageHistory = [];
            const container = document.getElementById('messagesContainer');
            container.innerHTML = document.getElementById('welcomeScreen').parentElement.innerHTML;
        }

        function autoResize(textarea) {
            textarea.style.height = 'auto';
            textarea.style.height = textarea.scrollHeight + 'px';
        }

        function handleKeyPress(event) {
            if (event.key === 'Enter' && !event.shiftKey) {
                event.preventDefault();
                sendMessage();
            }
        }

        function sendExample(text) {
            document.getElementById('chatInput').value = text;
            sendMessage();
        }

        function sendMessage() {
            const input = document.getElementById('chatInput');
            const message = input.value.trim();
            
            if (!message || isTyping) return;
            
            // Hide welcome screen if it exists
            const welcomeScreen = document.getElementById('welcomeScreen');
            if (welcomeScreen) {
                welcomeScreen.style.display = 'none';
            }
            
            // Add user message
            addMessage(message, 'user');
            
            // Clear input
            input.value = '';
            input.style.height = 'auto';
            
            // Show typing indicator
            showTypingIndicator();
            
            // Simulate AI response
            setTimeout(() => {
                removeTypingIndicator();
                const response = generateResponse(message);
                addMessage(response, 'ai');
            }, 1500);
        }

        function addMessage(content, sender) {
            const container = document.getElementById('messagesContainer');
            const messageDiv = document.createElement('div');
            messageDiv.className = 'message';
            
            const avatarDiv = document.createElement('div');
            avatarDiv.className = `message-avatar ${sender === 'user' ? 'user-avatar' : 'ai-avatar'}`;
            avatarDiv.textContent = sender === 'user' ? 'أ' : 'C';
            
            const contentDiv = document.createElement('div');
            contentDiv.className = 'message-content';
            contentDiv.innerHTML = `<p>${content}</p>`;
            
            messageDiv.appendChild(avatarDiv);
            messageDiv.appendChild(contentDiv);
            container.appendChild(messageDiv);
            
            // Scroll to bottom
            container.scrollTop = container.scrollHeight;
            
            // Add to history
            messageHistory.push({ sender, content });
        }

        function showTypingIndicator() {
            isTyping = true;
            const container = document.getElementById('messagesContainer');
            const typingDiv = document.createElement('div');
            typingDiv.className = 'message';
            typingDiv.id = 'typingIndicator';
            
            typingDiv.innerHTML = `
                <div class="message-avatar ai-avatar">C</div>
                <div class="typing-indicator">
                    <div class="typing-dot"></div>
                    <div class="typing-dot"></div>
                    <div class="typing-dot"></div>
                </div>
            `;
            
            container.appendChild(typingDiv);
            container.scrollTop = container.scrollHeight;
        }

        function removeTypingIndicator() {
            isTyping = false;
            const indicator = document.getElementById('typingIndicator');
            if (indicator) {
                indicator.remove();
            }
        }

        function generateResponse(message) {
            const responses = {
                'اشرح لي مفهوم الذكاء الاصطناعي': 'الذكاء الاصطناعي هو مجال من علوم الحاسوب يهدف إلى تطوير أنظمة قادرة على محاكاة القدرات الذهنية البشرية مثل التعلم، الاستنتاج، وحل المشكلات. يشمل ذلك تقنيات مثل التعلم الآلي، معالجة اللغة الطبيعية، والرؤية الحاسوبية.',
                'ساعدني في كتابة كود Python': 'بالطبع! سأساعدك في كتابة كود Python. ما نوع البرنامج أو الوظيفة التي تريد تطويرها؟ يمكنني مساعدتك في:\n• كتابة دوال وخوارزميات\n• معالجة البيانات\n• تطوير تطبيقات الويب\n• الأتمتة والسكريبتات',
                'أريد أفكار لمشروع تخرج': 'إليك بعض الأفكار المميزة لمشاريع التخرج:\n\n1. **نظام ذكي لإدارة المواعيد الطبية** - تطبيق يستخدم الذكاء الاصطناعي لجدولة المواعيد\n\n2. **منصة تعليمية تفاعلية** - تستخدم تقنيات الواقع المعزز\n\n3. **تطبيق للكشف عن الأخبار المزيفة** - باستخدام تقنيات معالجة اللغة الطبيعية',
                'ترجم هذا النص إلى الإنجليزية': 'سأكون سعيداً بمساعدتك في الترجمة! من فضلك أرسل النص الذي تريد ترجمته وسأقوم بترجمته لك بدقة مع الحفاظ على المعنى والسياق.'
            };
            
            // Check for exact match
            if (responses[message]) {
                return responses[message];
            }
            
            // Default responses based on keywords
            if (message.includes('مرحبا') || message.includes('السلام')) {
                return 'مرحباً بك! كيف يمكنني مساعدتك اليوم؟ أنا هنا للإجابة على أسئلتك ومساعدتك في مختلف المهام.';
            }
            
            if (message.includes('برمجة') || message.includes('كود')) {
                return 'يمكنني مساعدتك في البرمجة بمختلف اللغات. أخبرني المزيد عن المشروع أو المشكلة التي تواجهها وسأقدم لك الحل المناسب مع شرح مفصل.';
            }
            
            if (message.includes('شكر')) {
                return 'على الرحب والسعة! سعيد بمساعدتك. هل