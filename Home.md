<!DOCTYPE html>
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
            color: var(--text-secondary);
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