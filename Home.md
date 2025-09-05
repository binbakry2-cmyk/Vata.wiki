<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <title>Qwen Bilingual Chat</title>
  <link rel="h" href="h.css/jf">
  <!-- Tailwind + DaisyUI via CDN -->
  <link href="https://cdn.jsdelivr.net/npm/daisyui@4.12.10/dist/full.min.css" rel="stylesheet" type="text/css"/>
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts (Tajawal for Arabic, Inter for English) -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet"/>

  <!-- Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"/>

  <!-- Markdown Parser -->
  <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>

  <style>
    body { font-family: 'Inter', sans-serif; }
    body[dir="rtl"] { font-family: 'Tajawal', sans-serif; }
	textarea { font-family: inherit; } /* Ensures textarea respects font choice */
  </style>
</head>

<body class="bg-base-200">
  <!-- API-Key Modal -->
  <dialog id="keyModal" class="modal">
    <div class="modal-box">
      <h3 class="font-bold text-lg mb-2" data-lang="key_title">Enter your DashScope API Key</h3>
      <p class="text-sm opacity-70 mb-4" data-lang="key_desc">This key is stored only in your browser and used to call Qwen.</p>
      <input id="apiKeyInput" type="password" placeholder="sk-xxxxxxxx" class="input input-bordered w-full"/>
      <div class="modal-action">
        <button id="saveKeyBtn" class="btn btn-primary" data-lang="save">Save</button>
      </div>
    </div>
  </dialog>

  <!-- Header -->
  <header class="navbar bg-base-100 shadow">
    <div class="flex-1 px-2">
      <h1 class="text-lg md:text-xl font-bold" data-lang="title">Qwen Bilingual Chat</h1>
    </div>
    <div class="flex-none">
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
        title: "Qwen Bilingual Chat",
        key_title: "Enter your DashScope API Key",
        key_desc: "This key is stored only in your browser and used to call Qwen.",
        save: "Save",
        placeholder: "Type your message...",
        send: "Send",
        system: "System",
        api_error: "Failed to reach Qwen. Check your key or network.",
        waiting: "Qwen is typing..."
      },
      ar: {
        title: "محادثة ثنائية اللغة مع كيون",
        key_title: "أدخل مفتاح واجهة برمجة تطبيقات DashScope",
        key_desc: "يتم تخزين هذا المفتاح في المتصفح فقط ويُستخدم للاتصال بكيون.",
        save: "حفظ",
        placeholder: "اكتب رسالتك...",
        send: "إرسال",
        system: "النظام",
        api_error: "فشل الاتصال بكيون. افحص المفتاح أو الشبكة.",
        waiting: "كيون يكتب..."
      }
    };

    let lang = localStorage.getItem("lang") || "en";
    function setLang(l) {
      lang = l;
      localStorage.setItem("lang", l);
      document.documentElement.lang = l;
      document.body.dir = l === "en" ? "ltr" : "rtl"; // Corrected direction logic
      document.querySelectorAll("[data-lang]").forEach(el => {
        const key = el.dataset.lang;
        if (i18n[lang][key]) el.textContent = i18n[lang][key];
      });
      // Update placeholder text dynamically
      document.querySelector("#messageInput").placeholder = i18n[lang].placeholder;
      document.querySelector("#langIcon").textContent = l === "en" ? "عربي" : "English";
    }
    setLang(lang);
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

    function addMessage(content, role) {
      const div = document.createElement("div");
      div.className = "chat " + (role === "user" ? "chat-end" : "chat-start");

      let processedContent;
      // Sanitize user input to prevent XSS
      if (role === 'user') {
          const tempDiv = document.createElement('div');
          tempDiv.textContent = content;
          processedContent = tempDiv.innerHTML;
      } else {
          // For assistant, parse markdown content which will render links, bold, etc.
          processedContent = marked.parse(content, { gfm: true, breaks: true });
      }

      div.innerHTML = `
        <div class="chat-header">${role === "user" ? (lang === "en" ? "You" : "أنت") : "Qwen"}</div>
        <div class="chat-bubble ${role === "user" ? "chat-bubble-primary" : "chat-bubble-secondary"}">${processedContent}</div>
      `;
      chatBox.appendChild(div);
      // Add a class to the bubble content to style links inside it
      const bubbleContent = div.querySelector('.chat-bubble');
      if (role === 'assistant') {
        bubbleContent.classList.add('prose'); // DaisyUI/typography plugin class
      }
      chatBox.scrollTop = chatBox.scrollHeight;
    }

    function systemMessage(text) {
      const div = document.createElement("div");
      div.className = "text-center text-xs opacity-60 py-1";
      div.textContent = text;
      chatBox.appendChild(div);
      chatBox.scrollTop = chatBox.scrollHeight;
    }

    async function sendMessage() {
      const text = messageInput.value.trim();
      if (!text || !apiKey) return;

      addMessage(text, "user");
      messageInput.value = "";
      systemMessage(i18n[lang].waiting); // Show waiting message

      const messages = [
        { role: "system", content: "You are a helpful bilingual assistant. Reply in the same language the user is using." },
        { role: "user", content: text }
      ];

      try {
        const res = await fetch("https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation", { // Removed extra space
          method: "POST",
          headers: {
            "Authorization": `Bearer ${apiKey}`,
            "Content-Type": "application/json",
            "X-DashScope-SSE": "disable" // Added for standard response
          },
          body: JSON.stringify({
            model: "qwen-turbo", // Or "qwen-plus", "qwen-max"
            input: { messages },
            parameters: {
                // Optional: Add parameters like max_tokens, temperature
            }
          })
        });

        // Remove the waiting message
        if (chatBox.lastChild && chatBox.lastChild.classList.contains("text-center")) {
            chatBox.removeChild(chatBox.lastChild);
        }

        if (!res.ok) {
             const errorData = await res.json();
             console.error("API Error Response:", errorData);
             systemMessage(i18n[lang].api_error + ` (${res.status})`);
             return;
        }

        const data = await res.json();
        console.log("API Response:", data); // For debugging
        if (data?.output?.choices?.[0]?.message?.content) {
          addMessage(data.output.choices[0].message.content, "assistant");
        } else {
          console.warn("Unexpected API response structure:", data);
          systemMessage(i18n[lang].api_error + " (Format)");
        }
      } catch (err) {
        console.error("Fetch Error:", err); // Log the actual error
         // Remove the waiting message on error
        if (chatBox.lastChild && chatBox.lastChild.classList.contains("text-center")) {
            chatBox.removeChild(chatBox.lastChild);
        }
        systemMessage(i18n[lang].api_error + " (Network)");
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
  </script>
</body>
</html> 