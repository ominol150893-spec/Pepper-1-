
=== HTML === <!DOCTYPE html> <html lang="en"> <head> <meta charset="UTF-8"> <meta name="viewport" content="width=device-width, initial-scale=1.0"> <title>Voice Controlled Assistant - Prototype 2</title> <link rel="stylesheet" href="style.css"> <link rel="manifest" href="manifest.json"> </head> <body> <div class="assistant-container"> <h1>Voice Controlled Assistant</h1> <div id="status" class="status">Click 'Start Listening' to begin</div> <button id="start-btn" class="btn">Start Listening</button> <div id="output" class="output"></div> </div> <script src="app.js"></script> </body> </html>
=== CSS === body { font-family: Arial, sans-serif; background-color: #f4f4f9; margin: 0; display: flex; justify-content: center; align-items: center; height: 100vh; }
.assistant-container { background: white; padding: 2rem; border-radius: 8px; box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1); text-align: center; width: 300px; }
h1 { font-size: 1.5rem; color: #333; }
.status { margin: 1rem 0; color: #666; }
.btn { background-color: #007bff; color: white; border: none; padding: 0.5rem 1rem; font-size: 1rem; border-radius:y 4px; cursor: pointer; }
.btn:hover { background-color: #0056b3; }
.output { margin-top: 1rem; font-weight: bold; color: #333; }
=== JavaScript === const startBtn = document.getElementById('start-btn'); const statusDisplay = document.getElementById('status'); const outputDisplay = document.getElementById('output');
const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
if (SpeechRecognition) { const recognition = new SpeechRecognition(); recognition.continuous = false; recognition.lang = 'en-US';
startBtn.addEventListener('click', () => { recognition.start(); statusDisplay.textContent = 'Listening... Speak now.'; });
recognition.onresult = (event) => { const speechToText = event.results[0][0].transcript; outputDisplay.textContent = You said: "${speechToText}"; statusDisplay.textContent = 'Processing complete.'; handleCommand(speechToText.toLowerCase()); };
recognition.onerror = (event) => { statusDisplay.textContent = Error occurred in recognition: ${event.error}; }; } else { startBtn.disabled = true; statusDisplay.textContent = 'Speech Recognition is not supported in this browser.'; }
function handleCommand(command) { if (command.includes('hello')) { speak('Hello! How can I help you today?'); } else if (command.includes('time')) { const time = new Date().toLocaleTimeString(); speak(The current time is ${time}); } else { speak('I did not understand that command.'); } }
function speak(text) { const utterance = new SpeechSynthesisUtterance(text); window.speechSynthesis.speak(utterance); }
=== Manifest === { "short_name": "Voice Assistant", "name": "Voice Controlled Assistant - Prototype 2", "icons": [ { "src": "favicon.ico", "sizes": "64x64 32x32 24x24 16x16", "type": "image/x-icon" } ], "start_url": "/", "display": "standalone", "theme_color": "#000000", "background_color": "#ffffff" }
---
AI Assistant Architecture & Full Prototype 2 Specification
1. System Architecture Overview
A scalable, modular voice-controlled assistant architecture designed for low-latency English/multilingual processing, multi-turn context management, secure API execution, and omnichannel integration.
Multi-Tier Architecture
Client & Edge Layer: Mobile, Web, Smart Home, and Wearable interfaces with local PCM audio capture, wake-word detection, and offline fallback.
Real-Time Streaming Layer: WebSocket communication for ultra-low-latency audio streaming and partial transcription.
API Gateway & Central Controller Router: Secure gateway handling authentication, intent routing, and namespace dispatching.
Core Intelligence Services (Microservices):
Audio Capture & Wake Word Engine: Captures local PCM audio, suppresses background noise, and triggers on wake word.
ASR (Automatic Speech Recognition): Converts streaming speech to text in real time.
NLU & Intent Parser: Classifies user intent, extracts slot values/parameters via Regex + NLP, and manages command flow.
Context Management & Memory Persistence Layer: Maintains conversation history, slot-filling state, and disambiguation across turns.
Execution Engine & Tool Dispatcher: Routes commands to Google Workspace APIs, telephony/messaging APIs, Google Home traits/modes, and local device controls.
TTS (Text-to-Speech) Synthesizer: Renders natural voice confirmations and responses.
---
2. Core Processing Flow
Input Processing: Capture voice command via microphone and convert speech to text using streaming ASR.
Central Controller Router: Receive transcribed text, analyze intent (Call, Message, Search, Workspace, Smart Home, Time/Device), and dispatch to the corresponding functional handler.
Contact & Parameter Extraction: Use Regex and NLP to extract structured parameters (recipient name, phone number, message body, search query, device/room, time/date).
API Execution:
Call Module: Triggers telephony service (e.g., Twilio) or device dialer using the extracted phone number/contact.
Messaging Module: Formats the message body and triggers the messaging API (SMS/WhatsApp/email).
Workspace Module: Securely integrates with Google Workspace (Calendar, Gmail, Keep, Drive, Tasks).
Smart Home Module: Controls devices via Google Home traits and modes.
Offline Fallback: Handles basic local controls (alarms, timers, media transport, time) when connectivity is limited.
Output Generation: Delivers voice and visual text confirmation to the user upon completion or graceful error recovery.
---
3. Key Features & Omnichannel Capabilities
Real-Time Voice Interaction: Sub-second response latency via streaming ASR and WebSocket transport.
Custom Wake Word & Neural Voice Recognition: Hands-free activation with noise suppression.
Context-Aware Multi-Turn Dialog: Tracks conversation state, resolves follow-up pronouns, and handles slot-filling disambiguation.
Omnichannel Integration: Unified experience across Web, Mobile, Smart Home, and Wearables.
Automated Task Scheduling & Proactive Capabilities: Supports recurring tasks, reminders, and proactive follow-ups.
Security & Permissions: User-gated confirmation for sensitive data retrieval, messaging, calling, and state mutations.
Offline Fallback & Graceful Error Recovery: Continues basic local execution when offline and recovers cleanly from recognition/API errors.
---
4. Updated Implementation Code & Logic (app.js)
// ======================================================
// Voice Controlled AI Assistant - Prototype 2 (Full Logic)
// ======================================================

// 1. Context Management & Memory Persistence Layer
class ContextManager {
  constructor(maxHistory = 10) {
    this.history = [];
    this.maxHistory = maxHistory;
    this.pendingSlot = null; // For multi-turn disambiguation/slot filling
    this.activeChannel = 'web'; // 'web' | 'mobile' | 'smart_home' | 'wearable'
  }

  addTurn(role, text, intent = null, params = {}) {
    this.history.push({ role, text, intent, params, timestamp: Date.now() });
    if (this.history.length > this.maxHistory) this.history.shift();
  }

  getLastTurn(role = 'user') {
    for (let i = this.history.length - 1; i >= 0; i--) {
      if (this.history[i].role === role) return this.history[i];
    }
    return null;
  }

  setPending(intent, missingSlot, partialParams = {}) {
    this.pendingSlot = { intent, missingSlot, partialParams };
  }

  clearPending() {
    this.pendingSlot = null;
  }
}

// 2. NLP Intent Parser & Parameter Extraction (Regex + NLP)
function parseIntentAndParams(rawText, context) {
  const text = rawText.trim().toLowerCase();

  // Resolve pending multi-turn slot if waiting on user input
  if (context.pendingSlot) {
    const { intent, missingSlot, partialParams } = context.pendingSlot;
    context.clearPending();
    return {
      intent,
      params: { ...partialParams, [missingSlot]: rawText.trim() },
      confidence: 0.9,
    };
  }

  // Call Intent: "call <name/number>"
  const callMatch = text.match(/^(?:please\s+)?call\s+(.+)$/i);
  if (callMatch) {
    return { intent: 'CALL', params: { recipient: callMatch[1].trim() }, confidence: 0.92 };
  }

  // Message Intent: "message/text <name> saying/that <body>" or "message <name>"
  const msgFullMatch = text.match(/^(?:send\s+(?:a\s+)?)?(?:message|text)\s+(?:to\s+)?(.+?)\s+(?:saying|that|:)\s+(.+)$/i);
  if (msgFullMatch) {
    return {
      intent: 'MESSAGE',
      params: { recipient: msgFullMatch[1].trim(), body: msgFullMatch[2].trim() },
      confidence: 0.94,
    };
  }
  const msgPartialMatch = text.match(/^(?:send\s+(?:a\s+)?)?(?:message|text)\s+(?:to\s+)?(.+)$/i);
  if (msgPartialMatch) {
    return {
      intent: 'MESSAGE',
      params: { recipient: msgPartialMatch[1].trim(), body: null },
      confidence: 0.85,
    };
  }

  // Search Intent
  const searchMatch = text.match(/^(?:search(?:\s+for)?|google|find)\s+(.+)$/i);
  if (searchMatch) {
    return { intent: 'SEARCH', params: { query: searchMatch[1].trim() }, confidence: 0.9 };
  }

  // Smart Home Intent
  const smartHomeMatch = text.match(/^(turn\s+(?:on|off))\s+(?:the\s+)?(.+)$/i);
  if (smartHomeMatch) {
    const action = smartHomeMatch[1].includes('on') ? 'ON' : 'OFF';
    return { intent: 'SMART_HOME', params: { action, target: smartHomeMatch[2].trim() }, confidence: 0.9 };
  }

  // Workspace Intent (Calendar / Gmail / Keep / Tasks)
  if (/calendar|schedule|meeting|event/.test(text)) {
    return { intent: 'WORKSPACE_CALENDAR', params: { raw: rawText }, confidence: 0.85 };
  }
  if (/email|gmail|inbox|mail/.test(text)) {
    return { intent: 'WORKSPACE_GMAIL', params: { raw: rawText }, confidence: 0.85 };
  }
  if (/note|list|keep/.test(text)) {
    return { intent: 'WORKSPACE_KEEP', params: { raw: rawText }, confidence: 0.85 };
  }
  if (/task|remind|reminder|todo/.test(text)) {
    return { intent: 'WORKSPACE_TASKS', params: { raw: rawText }, confidence: 0.85 };
  }

  // Basic / Offline Fallback Intents
  if (/\b(hello|hi|hey)\b/.test(text)) return { intent: 'GREETING', params: {}, confidence: 0.98 };
  if (/\btime\b/.test(text)) return { intent: 'GET_TIME', params: {}, confidence: 0.98 };

  return { intent: 'UNKNOWN', params: { raw: rawText }, confidence: 0.2 };
}

// 3. API Execution & Namespace Router (with Offline Fallback)
class ExecutionEngine {
  constructor(apiGatewayUrl = '/api/v1') {
    this.apiGatewayUrl = apiGatewayUrl;
  }

  async execute(intent, params, context) {
    // Check connectivity for offline fallback
    if (!navigator.onLine && !['GREETING', 'GET_TIME'].includes(intent)) {
      return { ok: false, message: 'You are currently offline. Only basic local commands like time and greetings are available.' };
    }

    switch (intent) {
      case 'GREETING':
        return { ok: true, message: 'Hello! How can I help you today?' };

      case 'GET_TIME':
        return { ok: true, message: `The current time is ${new Date().toLocaleTimeString()}.` };

      case 'CALL':
        return await this.callModule(params.recipient);

      case 'MESSAGE':
        if (!params.body) {
          context.setPending('MESSAGE', 'body', params);
          return { ok: true, message: `What message would you like to send to ${params.recipient}?` };
        }
        return await this.messagingModule(params.recipient, params.body);

      case 'SEARCH':
        return await this.dispatchGateway('/search', { query: params.query });

      case 'SMART_HOME':
        return await this.dispatchGateway('/smart-home/execute', { action: params.action, target: params.target });

      case 'WORKSPACE_CALENDAR':
      case 'WORKSPACE_GMAIL':
      case 'WORKSPACE_KEEP':
      case 'WORKSPACE_TASKS':
        return await this.dispatchGateway('/workspace/dispatch', { namespace: intent, payload: params });

      default:
        return { ok: false, message: 'I did not understand that command. Please try again.' };
    }
  }

  async callModule(recipient) {
    // Replace with Twilio / native telephony endpoint via secure API Gateway
    return await this.dispatchGateway('/telephony/call', { recipient });
  }

  async messagingModule(recipient, body) {
    // Replace with SMS / WhatsApp / messaging API endpoint via secure API Gateway
    return await this.dispatchGateway('/messaging/send', { recipient, body });
  }

  async dispatchGateway(endpoint, payload) {
    try {
      const response = await fetch(`${this.apiGatewayUrl}${endpoint}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload),
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const data = await response.json();
      return { ok: true, message: data.message || 'Done.' };
    } catch (err) {
      return { ok: false, message: `Could not complete request: ${err.message}` };
    }
  }
}

// 4. Omnichannel Speech Processing Pipeline (ASR + Controller + TTS)
const context = new ContextManager();
const engine = new ExecutionEngine();

function speak(text) {
  if (!('speechSynthesis' in window)) return;
  const utterance = new SpeechSynthesisUtterance(text);
  utterance.lang = 'en-US';
  window.speechSynthesis.speak(utterance);
}

async function centralController(transcript) {
  const { intent, params } = parseIntentAndParams(transcript, context);
  context.addTurn('user', transcript, intent, params);

  const result = await engine.execute(intent, params, context);
  context.addTurn('assistant', result.message, intent, params);

  if (outputDisplay) outputDisplay.textContent = result.message;
  speak(result.message);
  return result;
}
