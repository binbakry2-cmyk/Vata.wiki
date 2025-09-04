<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <title>Vata Chat</title>
  <!-- Tailwind + DaisyUI via CDN -->
  <link href="https://cdn.jsdelivr.net/npm/daisyui@4.12.10/dist/full.min.css" rel="stylesheet" type="text/css"/>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      daisyui: {
        themes: [
          {
            mytheme: {
             "primary": "#a78bfa", // A nice purple color
             "secondary": "#f0abfc",
             "accent": "#5eead4",
             "neutral": "#2a323c",
             "base-100": "#1d232a",
             "info": "#3abff8",
             "success": "#36d399",
             "warning": "#fbbd23",
             "error": "#f87272",
            },
          },
        ],
      },
    }
  </script>
  
  <!-- Marked.js for Markdown rendering -->
  <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>

  <!-- Google Fonts (Tajawal for Arabic, Inter for English) -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet"/>

  <!-- Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"/>

  <style>
    body { font-family: 'Inter', sans-serif; }
    body[dir="rtl"] { font-family: 'Tajawal', sans-serif; }
	textarea { font-family: inherit; } /* Ensures textarea respects font choice */
    /* Styles for code blocks */
    .chat-bubble pre {
        background-color: #1f2937; /* A darker background for code */
        color: #d1d5db;
        padding: 1rem;
        border-radius: 0.5rem;
        overflow-x: auto;
        position: relative;
        white-space: pre-wrap; /* Wrap long lines of code */
        word-wrap: break-word; /* Break long words/tokens */
    }
    .chat-bubble code {
        font-family: 'Courier New', Courier, monospace;
        background-color: transparent; /* Code tag inside pre should be transparent */
        padding: 0;
    }
    .copy-btn {
        position: absolute;
        top: 0.5rem;
        right: 0.5rem;
        background-color: #4b5563;
        color: white;
        border: none;
        padding: 0.25rem 0.5rem;
        border-radius: 0.25rem;
        cursor: pointer;
        font-size: 0.8rem;
        opacity: 0.7;
        transition: opacity 0.2s;
    }
    .copy-btn:hover {
        opacity: 1;
    }
  </style>
</head>

<body class="bg-base-200" data-theme="mytheme">
  <!-- API-Key Modal -->
  <dialog id="keyModal" class="modal">
    <div class="modal-box">
      <h3 class="font-bold text-lg mb-2" data-lang="key_title">Enter your Vata API Key</h3>
      <p class="text-sm opacity-70 mb-4" data-lang="key_desc">This key is stored only in your browser. <a href="https://dashscope.console.aliyun.com/" target="_blank" class="link">Get your key here</a>.</p>
      <input id="apiKeyInput" type="password" placeholder="sk-xxxxxxxx" class="input input-bordered w-full"/>
      <div class="modal-action">
        <button id="saveKeyBtn" class="btn btn-primary" data-lang="save">Save</button>
      </div>
    </div>
  </dialog>

  <!-- Header -->
  <header class="navbar bg-base-100 shadow">
    <div class="flex-1 px-2">
      <h1 class="text-lg md:text-xl font-bold" data-lang="title">Vata Chat</h1>
    </div>
    <div class="flex-none">
      <button id="clearChatBtn" class="btn btn-sm btn-ghost" data-lang-title="clear_chat_title">
        <i class="fa-solid fa-eraser"></i>
      </button>
      <button id="toggleLangBtn" class="btn btn-sm btn-ghost">
        <span id="langIcon">عربي</span>
      </button>
    </div>
  </header>

  <!-- Chat Area -->
  <main class="max-w-3xl mx-auto mt-6 px-2 pb-24">
    <div id="chatBox" class="space-y-3"></div>
  </main>

  <!-- Input Bar -->
  <footer class="fixed bottom-0 w-full bg-base-100 border-t">
    <div class="max-w-3xl mx-auto flex items-center gap-2 p-2">
      <textarea id="messageInput" rows="1" class="textarea textarea-bordered flex-1 resize-none" data-lang="placeholder" placeholder="Type your message..."></textarea>
      <button id="sendBtn" class="btn btn-primary" data-lang="send">Send</button>
    </div>
  </footer>

  <script>
    /* ---------- i18n ---------- */
    const i18n = {
      en: {
        title: "Vata Chat",
        key_title: "Enter your Vata API Key",
        key_desc: "This key is stored only in your browser. Get yours from the Vata console.",
        save: "Save",
        placeholder: "Type your message...",
        send: "Send",
        system: "System",
        api_error: "Failed to reach the service. Check your key or network.",
        waiting: "Vata is typing...",
        clear_chat_title: "Clear Chat",
        copy: "Copy",
        copied: "Copied!"
      },
      ar: {
        title: "محادثة Vata",
        key_title: "أدخل مفتاح واجهة برمجة تطبيقات Vata",
        key_desc: "يتم تخزين هذا المفتاح في المتصفح فقط. احصل عليه من لوحة تحكم Vata.",
        save: "حفظ",
        placeholder: "اكتب رسالتك...",
        send: "إرسال",
        system: "النظام",
        api_error: "فشل الاتصال بالخدمة. افحص المفتاح أو الشبكة.",
        waiting: "Vata يكتب...",
        clear_chat_title: "مسح المحادثة",
        copy: "نسخ",
        copied: "تم النسخ!"
      }
    };

    let lang = localStorage.getItem("lang") || "en";
    function setLang(l) {
      lang = l;
      localStorage.setItem("lang", l);
      document.documentElement.lang = l;
      document.body.dir = l === "en" ? "ltr" : "rtl";
      document.querySelectorAll("[data-lang]").forEach(el => {
        const key = el.dataset.lang;
        if (i18n[lang][key]) el.textContent = i18n[lang][key];
      });
       document.querySelectorAll("[data-lang-title]").forEach(el => {
        const key = el.dataset.langTitle;
        if (i18n[lang][key]) el.title = i18n[lang][key];
      });
      document.querySelector("#messageInput").placeholder = i18n[lang].placeholder;
      document.querySelector("#langIcon").textContent = l === "en" ? "عربي" : "English";
    }
    
    document.getElementById("toggleLangBtn").onclick = () => setLang(lang === "en" ? "ar" : "en");

    /* ---------- API Key ---------- */
    let apiKey = localStorage.getItem("dashscopeKey");
    const keyModal = document.getElementById("keyModal");
    if (!apiKey) keyModal.showModal();

    document.getElementById("saveKeyBtn").onclick = () => {
      apiKey = document.getElementById("apiKeyInput").value.trim();
      if (apiKey) {
        localStorage.setItem("dashscopeKey", apiKey);
        keyModal.close();
      }
    };

    /* ---------- Chat Logic ---------- */
    const chatBox = document.getElementById("chatBox");
    const messageInput = document.getElementById("messageInput");
    const sendBtn = document.getElementById("sendBtn");
    const clearChatBtn = document.getElementById("clearChatBtn");

    let chatHistory = [];

    function addCopyButtons() {
        const pres = chatBox.querySelectorAll("pre");
        pres.forEach(pre => {
            if (pre.querySelector('.copy-btn')) return; // Already has a button
            const btn = document.createElement("button");
            btn.className = "copy-btn";
            btn.textContent = i18n[lang].copy;
            btn.onclick = () => {
                const code = pre.querySelector("code").innerText;
                navigator.clipboard.writeText(code).then(() => {
                    btn.textContent = i18n[lang].copied;
                    setTimeout(() => { btn.textContent = i18n[lang].copy; }, 2000);
                });
            };
            pre.appendChild(btn);
        });
    }

    function addMessage(content, role, id = null) {
      let messageDiv;
      if (id) {
          messageDiv = document.getElementById(id);
          if (!messageDiv) return; // If the placeholder was cleared, do nothing
      } else {
          messageDiv = document.createElement("div");
          messageDiv.className = "chat " + (role === "user" ? "chat-end" : "chat-start");
          chatBox.appendChild(messageDiv);
      }
      
      const bubbleContent = role === "assistant" ? marked.parse(content) : content;
      
      messageDiv.innerHTML = `
        <div class="chat-header">${role === "user" ? (lang === "en" ? "You" : "أنت") : "Vata"}</div>
        <div class="chat-bubble ${role === "user" ? "chat-bubble-primary" : "chat-bubble-secondary"}">${bubbleContent}</div>
      `;
      
      if (role === "assistant") {
          addCopyButtons();
      }
      chatBox.scrollTop = chatBox.scrollHeight;
      return messageDiv;
    }
    
    function addWaitingBubble() {
        const bubbleId = `msg-${Date.now()}`;
        const div = document.createElement("div");
        div.id = bubbleId;
        div.className = "chat chat-start";
        div.innerHTML = `
            <div class="chat-header">Vata</div>
            <div class="chat-bubble chat-bubble-secondary">
                <span class="loading loading-dots loading-sm"></span>
            </div>
        `;
        chatBox.appendChild(div);
        chatBox.scrollTop = chatBox.scrollHeight;
        return bubbleId;
    }

    function systemMessage(text) {
      const div = document.createElement("div");
      div.className = "text-center text-xs opacity-60 py-1";
      div.textContent = text;
      chatBox.appendChild(div);
      chatBox.scrollTop = chatBox.scrollHeight;
    }
    
    function clearChat() {
        chatBox.innerHTML = "";
        chatHistory = [];
    }
    clearChatBtn.onclick = clearChat;

    async function sendMessage() {
      const text = messageInput.value.trim();
      if (!text || !apiKey) return;

      addMessage(text, "user");
      chatHistory.push({ role: "user", content: text });
      messageInput.value = "";
      messageInput.style.height = 'auto'; // Reset height
      
      const waitingBubbleId = addWaitingBubble();

      const messagesToSend = [
        { role: "system", content: "You are a helpful bilingual assistant. Reply in the same language the user is using. Format your response in Markdown." },
        ...chatHistory
      ];

      try {
        const res = await fetch("https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation", {
          method: "POST",
          headers: {
            "Authorization": `Bearer ${apiKey}`,
            "Content-Type": "application/json"
          },
          body: JSON.stringify({
            model: "qwen-plus", // Using a more capable model
            input: { messages: messagesToSend },
            parameters: {
                result_format: "message" // Ensure response format is consistent
            }
          })
        });

        if (!res.ok) {
             const errorData = await res.json();
             console.error("API Error Response:", errorData);
             addMessage(i18n[lang].api_error + ` (${res.status} - ${errorData.code})`, "assistant", waitingBubbleId);
             return;
        }

        const data = await res.json();
        console.log("API Response:", data);
        const responseContent = data?.output?.choices?.[0]?.message?.content;
        if (responseContent) {
          addMessage(responseContent, "assistant", waitingBubbleId);
          chatHistory.push({ role: "assistant", content: responseContent });
        } else {
          console.warn("Unexpected API response structure:", data);
          addMessage(i18n[lang].api_error + " (Format)", "assistant", waitingBubbleId);
        }
      } catch (err) {
        console.error("Fetch Error:", err);
        const waitingBubble = document.getElementById(waitingBubbleId);
        if (waitingBubble) {
            addMessage(i18n[lang].api_error + " (Network)", "assistant", waitingBubbleId);
        }
      }
    }

    sendBtn.onclick = sendMessage;
    messageInput.addEventListener("keydown", e => {
      if (e.key === "Enter" && !e.shiftKey) {
        e.preventDefault();
        sendMessage();
      }
    });
	// Auto-resize textarea
	messageInput.addEventListener('input', function () {
		this.style.height = 'auto';
		this.style.height = (this.scrollHeight) + 'px';
	});
    
    // Initial setup
    setLang(lang);
  </script>
</body>
</html>  