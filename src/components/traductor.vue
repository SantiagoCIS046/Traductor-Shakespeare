<script setup>
import { ref } from "vue";
import TextInput from "./TextInput.vue";
import AIResponse from "./AIResponse.vue";

const messages = ref([]);

async function handleSubmitText(text) {
  // Add user message
  messages.value.push({ type: "user", text });

  try {
    const response = await fetch(
      "https://2ngrw7kq-3004.use2.devtunnels.ms/api/shakespeare/translate",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({ text }),
      }
    );
    const data = await response.json();
    console.log(data);
    // Assuming the API returns { translated: "..." }
    messages.value.push({ type: "ai", text: data.translated });
    console.log(messages.value);
  } catch (error) {
    console.error("Error translating:", error);
    messages.value.push({
      type: "ai",
      text: "Alas, an error hath occurred in translation!",
    });
  }
}
</script>

<template>
  <div class="translator">
    <h1>Traductor de Quejas a Idioma Shakespeariano</h1>
    <p>Convierte quejas modernas a lenguaje dramático clásico</p>

    <div class="chat-container">
      <div class="messages">
        <div
          v-for="(message, index) in messages"
          :key="index"
          :class="message.type === 'user' ? 'user-message' : 'ai-message'"
        >
          <template v-if="message.type === 'user'">
            <div class="user-bubble">{{ message.text }}</div>
          </template>
          <template v-else>
            <AIResponse :response="message.text" />
          </template>
        </div>
      </div>
    </div>

    <div class="input-section">
      <TextInput @submitText="handleSubmitText" />
      <button @click="resetChat" class="reset-button">Reiniciar Chat</button>
    </div>
  </div>
</template>

<style scoped>
.translator {
  max-width: 700px;
  margin: 20px auto;
  padding: 30px;
  font-family: "Georgia", "Times New Roman", serif;
  background: linear-gradient(
    135deg,
    var(--primary-gradient) 0%,
    var(--secondary-gradient) 50%,
    var(--primary-gradient) 100%
  );
  color: var(--text-primary);
  text-shadow: 0 0 15px var(--accent-gold);
  border-radius: 15px;
  box-shadow: 0 10px 30px var(--shadow-soft);
  border: 3px solid var(--bubble-outline);
}

h1 {
  text-align: center;
  color: var(--text-primary);
  text-shadow: 0 0 15px var(--accent-gold);
  font-size: 2.5em;
  margin-bottom: 10px;
  font-family: "Cinzel", serif;
  animation: fadeInUp 1s ease-out 0.2s both;
  position: relative;
}

h1::after {
  content: "";
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 2px;
  background: linear-gradient(
    90deg,
    transparent,
    var(--accent-gold),
    transparent
  );
  animation: glow 2s ease-in-out infinite;
}

.translator > p {
  text-align: center;
  font-style: italic;
  color: var(--text-secondary);
  text-shadow: 0 0 15px var(--accent-burgundy);
  margin-bottom: 30px;
}

.input-section {
  margin-bottom: 25px;
  display: flex;
  flex-direction: column;
  padding: 10px;
}

.chat-container {
  margin-bottom: 20px;
  max-height: 400px;
  overflow-y: auto;
  padding: 10px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  border: 1px solid var(--border-color1);
  animation: fadeInUp 1s ease-out 0.7s both;
  box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.3), var(--glow-gold);
}

.messages {
  display: flex;
  flex-direction: column;
}

.user-message {
  display: flex;
  justify-content: flex-end;
  margin: 5px 0;
  animation: slideInRight 0.5s ease-out both;
}

.ai-message {
  display: flex;
  justify-content: flex-start;
  margin: 5px 0;
  animation: slideInLeft 0.5s ease-out both;
}

.user-bubble {
  max-width: 70%;
  padding: 10px 15px;
  background: linear-gradient(
    135deg,
    var(--bubble-user) 0%,
    var(--bubble-user-light) 100%
  );
  color: var(--text-primary);
  border-radius: 20px 20px 5px 20px;
  border: 2px solid var(--bubble-outline);
  box-shadow: 0 2px 4px var(--shadow-soft), 0 0 10px rgba(45, 58, 115, 0.3);
  font-family: "Georgia", serif;
  font-size: 16px;
  line-height: 1.5;
  position: relative;
}

.user-bubble::after {
  content: "";
  position: absolute;
  bottom: -10px;
  right: 20px;
  width: 0;
  height: 0;
  border-left: 10px solid transparent;
  border-right: 10px solid transparent;
  border-top: 10px solid var(--bubble-outline);
}

.reset-button {
  margin-top: 10px;
  padding: 10px 20px;
  background: linear-gradient(
    135deg,
    var(--accent-burgundy) 0%,
    var(--accent-purple) 100%
  );
  color: var(--text-primary);
  border: 2px solid var(--bubble-outline);
  border-radius: 10px;
  font-family: "Georgia", serif;
  font-size: 16px;
  font-weight: bold;
  text-shadow: 0 0 10px var(--accent-gold);
  box-shadow: 0 4px 8px var(--shadow-soft);
  cursor: pointer;
  transition: all 0.3s ease;
  align-self: center;
}

.reset-button:hover {
  background: linear-gradient(
    135deg,
    var(--accent-purple) 0%,
    var(--accent-burgundy) 100%
  );
  transform: translateY(-2px);
  box-shadow: 0 6px 12px var(--shadow-soft), 0 0 15px rgba(226, 197, 114, 0.5);
}

.reset-button:active {
  transform: translateY(0);
  box-shadow: 0 2px 4px var(--shadow-soft);
}

@media (max-width: 768px) {
  .translator {
    margin: 10px;
    padding: 20px;
  }

  h1 {
    font-size: 2em;
  }

  .translated {
    font-size: 18px;
  }

  .chat-container {
    max-height: 300px;
  }

  .reset-button {
    font-size: 14px;
    padding: 8px 16px;
  }
}
</style>
