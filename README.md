<!DOCTYPE html>
<html lang="az">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Səsli Zəng — Google ilə Giriş</title>
  <script src="https://unpkg.com/peerjs@1.5.5/dist/peerjs.min.js"></script>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(135deg, #0f172a, #1e293b);
      color: #f8fafc;
      padding: 16px;
    }

    .card {
      width: 100%;
      max-width: 420px;
      background: rgba(30, 41, 59, 0.9);
      border: 1px solid rgba(148, 163, 184, 0.2);
      border-radius: 20px;
      padding: 28px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.4);
    }

    h1 {
      font-size: 22px;
      text-align: center;
      margin-bottom: 8px;
    }

    .subtitle {
      font-size: 13px;
      color: #94a3b8;
      text-align: center;
      margin-bottom: 24px;
    }

    .hidden {
      display: none !important;
    }

    .btn {
      width: 100%;
      padding: 12px 16px;
      border: none;
      border-radius: 12px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      transition: transform 0.1s, opacity 0.2s;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }

    .btn-google {
      background: #ffffff;
      color: #1f2937;
    }

    .btn-primary {
      background: #3b82f6;
      color: white;
    }

    .btn-success {
      background: #10b981;
      color: white;
    }

    .btn-danger {
      background: #ef4444;
      color: white;
    }

    .btn-secondary {
      background: #334155;
      color: #f8fafc;
    }

    .btn-secondary.muted {
      background: #f59e0b;
      color: #0f172a;
    }

    .user-box {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: rgba(15, 23, 42, 0.6);
      padding: 12px;
      border-radius: 14px;
      margin-bottom: 20px;
      gap: 10px;
    }

    .user-info {
      display: flex;
      align-items: center;
      gap: 10px;
      overflow: hidden;
    }

    .user-info img {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      object-fit: cover;
      border: 2px solid #3b82f6;
    }

    .user-text {
      overflow: hidden;
    }

    .user-name {
      font-size: 14px;
      font-weight: 600;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .user-email {
      font-size: 12px;
      color: #94a3b8;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .logout-btn {
      background: rgba(239, 68, 68, 0.15);
      color: #fca5a5;
      border: 1px solid rgba(239, 68, 68, 0.3);
      padding: 6px 10px;
      border-radius: 8px;
      font-size: 12px;
      cursor: pointer;
      flex-shrink: 0;
    }

    .badge {
      display: inline-block;
      font-size: 12px;
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 16px;
      background: rgba(16, 185, 129, 0.15);
      color: #34d399;
    }

    .badge.offline {
      background: rgba(245, 158, 11, 0.15);
      color: #fbbf24;
    }

    label {
      display: block;
      font-size: 13px;
      color: #cbd5e1;
      margin-bottom: 6px;
    }

    input[type="email"] {
      width: 100%;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1px solid #334155;
      background: #0f172a;
      color: #ffffff;
      font-size: 15px;
      margin-bottom: 14px;
      outline: none;
    }

    input[type="email"]:focus {
      border-color: #3b82f6;
    }

    .call-panel {
      background: rgba(15, 23, 42, 0.7);
      border: 1px solid rgba(59, 130, 246, 0.3);
      border-radius: 16px;
      padding: 20px;
      text-align: center;
      margin-top: 10px;
    }

    .caller-avatar {
      width: 68px;
      height: 68px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid #10b981;
      margin-bottom: 10px;
    }

    .timer {
      font-size: 24px;
      font-weight: 700;
      margin: 10px 0 16px;
      color: #34d399;
      letter-spacing: 1px;
    }

    .btn-row {
      display: flex;
      gap: 10px;
    }

    .status-msg {
      margin-top: 14px;
      font-size: 13px;
      text-align: center;
      min-height: 20px;
      color: #fbbf24;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>📞 Canlı Səsli Zəng</h1>
    <p class="subtitle">Orijinal Gmail hesabı seçərək anında səsli danışın</p>

    <!-- 1. GİRİŞ EKRANI -->
    <div id="loginView">
      <button id="googleLoginBtn" class="btn btn-google">
        <svg width="20" height="20" viewBox="0 0 48 48">
          <path fill="#EA4335" d="M24 9.5c3.54 0 6.71 1.22 9.21 3.6l6.85-6.85C35.9 2.38 30.47 0 24 0 14.62 0 6.51 5.38 2.56 13.22l7.98 6.19C12.43 13.72 17.74 9.5 24 9.5z"/>
          <path fill="#4285F4" d="M46.98 24.55c0-1.57-.15-3.09-.38-4.55H24v9.02h12.94c-.58 2.96-2.26 5.48-4.78 7.18l7.73 6c4.51-4.18 7.09-10.36 7.09-17.65z"/>
          <path fill="#FBBC05" d="M10.53 28.59c-.48-1.45-.76-2.99-.76-4.59s.27-3.14.76-4.59l-7.98-6.19C.92 16.46 0 20.12 0 24c0 3.88.92 7.54 2.56 10.78l7.97-6.19z"/>
          <path fill="#34A853" d="M24 48c6.48 0 11.93-2.13 15.89-5.81l-7.73-6c-2.15 1.45-4.92 2.3-8.16 2.3-6.26 0-11.57-4.22-13.47-9.91l-7.98 6.19C6.51 42.62 14.62 48 24 48z"/>
        </svg>
        Google Hesabı ilə Daxil Ol
      </button>
      <div id="loginStatus" class="status-msg"></div>
    </div>

    <!-- 2. ƏSAS PROQRAM EKRANI -->
    <div id="appView" class="hidden">
      <div class="user-box">
        <div class="user-info">
          <img id="userPhoto" src="" alt="Profil" referrerpolicy="no-referrer" />
          <div class="user-text">
            <div id="userName" class="user-name">Ad Soyad</div>
            <div id="userEmail" class="user-email">email@gmail.com</div>
          </div>
        </div>
        <button id="logoutBtn" class="logout-btn">Hesabı dəyiş</button>
      </div>

      <div style="text-align: center;">
        <span id="connectionBadge" class="badge offline">Serverə qoşulur...</span>
      </div>

      <!-- Zəng etmə bölməsi -->
      <div id="dialerBox">
        <label for="targetEmailInput">Zəng ediləcək şəxsin Gmail ünvanı:</label>
        <input type="email" id="targetEmailInput" placeholder="məsələn: dostun@gmail.com" />
        <button id="callBtn" class="btn btn-primary" disabled>📞 Səsli Zəng Et</button>
      </div>

      <!-- Gələn zəng pəncərəsi -->
      <div id="incomingCallBox" class="call-panel hidden">
        <img id="incomingPhoto" class="caller-avatar" src="https://www.gravatar.com/avatar/?d=mp" alt="Zəng edən" referrerpolicy="no-referrer" />
        <h3 id="incomingName" style="margin-bottom: 4px;">Gələn Zəng</h3>
        <p id="incomingEmail" style="font-size: 13px; color: #94a3b8; margin-bottom: 16px;"></p>
        <div class="btn-row">
          <button id="acceptCallBtn" class="btn btn-success">✔ Cavab ver</button>
          <button id="rejectCallBtn" class="btn btn-danger">✖ Rədd et</button>
        </div>
      </div>

      <!-- Aktiv danışıq pəncərəsi -->
      <div id="activeCallBox" class="call-panel hidden">
        <div id="activeCallStatus" style="font-size: 14px; color: #94a3b8;">Zəng gedir...</div>
        <div id="activeCallTarget" style="font-size: 16px; font-weight: 600; margin-top: 6px;"></div>
        <div id="callTimer" class="timer">00:00</div>
        <div class="btn-row">
          <button id="muteBtn" class="btn btn-secondary">🎤 Səsi bağla</button>
          <button id="hangupBtn" class="btn btn-danger">📵 Bitir</button>
        </div>
      </div>

      <div id="appStatus" class="status-msg"></div>
    </div>

    <audio id="remoteAudio" autoplay playsinline></audio>
  </div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/13.5.1/firebase-app.js";
    import {
      getAuth,
      GoogleAuthProvider,
      signInWithPopup,
      signOut,
      onAuthStateChanged
    } from "https://www.gstatic.com/firebasejs/13.5.1/firebase-auth.js";

    const firebaseConfig = {
      apiKey: "AIzaSyC9_GFaBSIcjdZjvNDTbGzY0oO7WzYAYbk",
      authDomain: "kloz-3eb9e.firebaseapp.com",
      databaseURL: "https://kloz-3eb9e-default-rtdb.firebaseio.com",
      projectId: "kloz-3eb9e",
      storageBucket: "kloz-3eb9e.firebasestorage.app",
      messagingSenderId: "451478077376",
      appId: "1:451478077376:web:13c1986e51c233d4ddd225",
      measurementId: "G-WWY82DEEBK"
    };

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const provider = new GoogleAuthProvider();
    provider.setCustomParameters({ prompt: "select_account" });

    const loginView = document.getElementById("loginView");
    const appView = document.getElementById("appView");
    const googleLoginBtn = document.getElementById("googleLoginBtn");
    const loginStatus = document.getElementById("loginStatus");
    const logoutBtn = document.getElementById("logoutBtn");
    const userPhoto = document.getElementById("userPhoto");
    const userName = document.getElementById("userName");
    const userEmail = document.getElementById("userEmail");
    const connectionBadge = document.getElementById("connectionBadge");
    const dialerBox = document.getElementById("dialerBox");
    const targetEmailInput = document.getElementById("targetEmailInput");
    const callBtn = document.getElementById("callBtn");
    const incomingCallBox = document.getElementById("incomingCallBox");
    const incomingPhoto = document.getElementById("incomingPhoto");
    const incomingName = document.getElementById("incomingName");
    const incomingEmail = document.getElementById("incomingEmail");
    const acceptCallBtn = document.getElementById("acceptCallBtn");
    const rejectCallBtn = document.getElementById("rejectCallBtn");
    const activeCallBox = document.getElementById("activeCallBox");
    const activeCallStatus = document.getElementById("activeCallStatus");
    const activeCallTarget = document.getElementById("activeCallTarget");
    const callTimer = document.getElementById("callTimer");
    const muteBtn = document.getElementById("muteBtn");
    const hangupBtn = document.getElementById("hangupBtn");
    const appStatus = document.getElementById("appStatus");
    const remoteAudio = document.getElementById("remoteAudio");

    let currentUser = null;
    let peer = null;
    let localStream = null;
    let currentCall = null;
    let pendingIncomingCall = null;
    let activeRemotePeerId = null;
    let isMuted = false;
    let timerInterval = null;
    let ringtoneInterval = null;

    function emailToPeerId(email) {
      const bytes = new TextEncoder().encode(email.trim().toLowerCase());
      let hex = "";
      for (const b of bytes) {
        hex += b.toString(16).padStart(2, "0");
      }
      return "gcall_" + hex;
    }

    function startRingtone() {
      stopRingtone();
      const playBeep = () => {
        try {
          const ctx = new (window.AudioContext || window.webkitAudioContext)();
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = "sine";
          osc.frequency.setValueAtTime(520, ctx.currentTime);
          gain.gain.setValueAtTime(0.08, ctx.currentTime);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start();
          osc.stop(ctx.currentTime + 0.35);
        } catch (_) {}
      };
      playBeep();
      ringtoneInterval = setInterval(playBeep, 1800);
    }

    function stopRingtone() {
      if (ringtoneInterval) {
        clearInterval(ringtoneInterval);
        ringtoneInterval = null;
      }
    }

    function startTimer() {
      stopTimer();
      let seconds = 0;
      callTimer.textContent = "00:00";
      timerInterval = setInterval(() => {
        seconds++;
        const mins = String(Math.floor(seconds / 60)).padStart(2, "0");
        const secs = String(seconds % 60).padStart(2, "0");
        callTimer.textContent = `${mins}:${secs}`;
      }, 1000);
    }

    function stopTimer() {
      if (timerInterval) {
        clearInterval(timerInterval);
        timerInterval = null;
      }
      callTimer.textContent = "00:00";
    }

    async function getMicrophone() {
      if (localStream && localStream.getAudioTracks().some(t => t.readyState === "live")) {
        return localStream;
      }
      localStream = await navigator.mediaDevices.getUserMedia({
        audio: {
          echoCancellation: true,
          noiseSuppression: true,
          autoGainControl: true
        },
        video: false
      });
      return localStream;
    }

    function sendSignal(peerId, payload) {
      if (!peer || !peerId) return;
      try {
        const conn = peer.connect(peerId, { reliable: true });
        conn.on("open", () => {
          conn.send(payload);
          setTimeout(() => conn.close(), 400);
        });
      } catch (err) {
        console.error("Siqnal xətası:", err);
      }
    }

    function cleanupCall(message = "") {
      stopRingtone();
      stopTimer();

      if (currentCall) {
        const c = currentCall;
        currentCall = null;
        try { c.close(); } catch (_) {}
      }

      if (pendingIncomingCall) {
        const p = pendingIncomingCall;
        pendingIncomingCall = null;
        try { p.close(); } catch (_) {}
      }

      if (localStream) {
        localStream.getTracks().forEach(track => track.stop());
        localStream = null;
      }

      remoteAudio.srcObject = null;
      activeRemotePeerId = null;
      isMuted = false;
      muteBtn.textContent = "🎤 Səsi bağla";
      muteBtn.classList.remove("muted");

      incomingCallBox.classList.add("hidden");
      activeCallBox.classList.add("hidden");
      dialerBox.classList.remove("hidden");

      if (message) {
        appStatus.textContent = message;
      }
    }

    function attachCallEvents(call, remoteLabel) {
      let timerStarted = false;

      call.on("stream", (remoteStream) => {
        remoteAudio.srcObject = remoteStream;
        remoteAudio.play().catch(() => {});
        activeCallStatus.textContent = "🟢 Canlı səsli danışıq";
        activeCallTarget.textContent = remoteLabel;
        if (!timerStarted) {
          timerStarted = true;
          startTimer();
        }
      });

      call.on("close", () => {
        if (currentCall === call) {
          cleanupCall("Zəng başa çatdı.");
        }
      });

      call.on("error", (err) => {
        if (currentCall === call) {
          cleanupCall("Bağlantı xətası: " + err.message);
        }
      });
    }

    function initPeer(email) {
      if (peer) {
        peer.destroy();
      }

      const myPeerId = emailToPeerId(email);
      connectionBadge.textContent = "Serverə qoşulur...";
      connectionBadge.classList.add("offline");
      callBtn.disabled = true;

      peer = new Peer(myPeerId, {
        debug: 1,
        config: {
          iceServers: [
            { urls: "stun:stun.l.google.com:19302" },
            { urls: "stun:stun1.l.google.com:19302" }
          ]
        }
      });

      peer.on("open", () => {
        connectionBadge.textContent = "● Onlayn (Zəngə hazırdır)";
        connectionBadge.classList.remove("offline");
        callBtn.disabled = false;
        appStatus.textContent = "";
      });

      peer.on("call", (call) => {
        if (currentCall || pendingIncomingCall) {
          sendSignal(call.peer, { type: "busy" });
          call.close();
          return;
        }

        pendingIncomingCall = call;
        activeRemotePeerId = call.peer;

        call.on("close", () => {
          if (pendingIncomingCall === call) {
            cleanupCall("Zəng ləğv edildi.");
          }
        });

        const meta = call.metadata || {};
        incomingName.textContent = meta.name || "Naməlum İstifadəçi";
        incomingEmail.textContent = meta.email || "Gmail gizlidir";
        incomingPhoto.src = meta.photo || "https://www.gravatar.com/avatar/?d=mp";

        dialerBox.classList.add("hidden");
        incomingCallBox.classList.remove("hidden");
        appStatus.textContent = "";
        startRingtone();
      });

      peer.on("connection", (conn) => {
        conn.on("data", (data) => {
          if (!data || !data.type) return;
          if (data.type === "reject") {
            cleanupCall("Qarşı tərəf zəngi rədd etdi.");
          } else if (data.type === "busy") {
            cleanupCall("Qarşı tərəf hazırda başqa zəngdədir.");
          } else if (data.type === "hangup") {
            cleanupCall("Qarşı tərəf zəngi bitirdi.");
          }
        });
      });

      peer.on("error", (err) => {
        if (err.type === "peer-unavailable") {
          cleanupCall("Bu Gmail hesabı hazırda onlayn deyil (proqramı açmayıb).");
        } else if (err.type === "unavailable-id") {
          connectionBadge.textContent = "Bu hesab başqa pəncərədə açıqdır!";
          connectionBadge.classList.add("offline");
          callBtn.disabled = true;
        } else {
          appStatus.textContent = "Xəta: " + err.message;
        }
      });
    }

    googleLoginBtn.addEventListener("click", async () => {
      loginStatus.textContent = "Google pəncərəsi açılır...";
      try {
        await signInWithPopup(auth, provider);
        loginStatus.textContent = "";
      } catch (error) {
        loginStatus.textContent = "Giriş xətası: " + error.message;
      }
    });

    logoutBtn.addEventListener("click", async () => {
      cleanupCall();
      if (peer) {
        peer.destroy();
        peer = null;
      }
      await signOut(auth);
    });

    callBtn.addEventListener("click", async () => {
      const targetEmail = targetEmailInput.value.trim().toLowerCase();
      if (!targetEmail || !targetEmail.includes("@")) {
        appStatus.textContent = "Düzgün Gmail ünvanı daxil edin.";
        return;
      }
      if (targetEmail === currentUser.email.toLowerCase()) {
        appStatus.textContent = "Öz Gmail hesabınıza zəng edə bilməzsiniz.";
        return;
      }
      if (currentCall || pendingIncomingCall) return;

      appStatus.textContent = "";
      try {
        const stream = await getMicrophone();
        const targetPeerId = emailToPeerId(targetEmail);
        activeRemotePeerId = targetPeerId;

        currentCall = peer.call(targetPeerId, stream, {
          metadata: {
            email: currentUser.email,
            name: currentUser.displayName,
            photo: currentUser.photoURL
          }
        });

        dialerBox.classList.add("hidden");
        activeCallBox.classList.remove("hidden");
        activeCallStatus.textContent = "Zəng gedir... (Cavab gözlənilir)";
        activeCallTarget.textContent = targetEmail;

        attachCallEvents(currentCall, targetEmail);
      } catch (err) {
        cleanupCall("Mikrofon icazəsi verilmədi və ya xəta baş verdi.");
      }
    });

    acceptCallBtn.addEventListener("click", async () => {
      if (!pendingIncomingCall) return;
      stopRingtone();

      try {
        const stream = await getMicrophone();
        const call = pendingIncomingCall;
        pendingIncomingCall = null;
        currentCall = call;

        const callerEmail = (call.metadata && call.metadata.email) || "Zəng edən";
        call.answer(stream);

        incomingCallBox.classList.add("hidden");
        activeCallBox.classList.remove("hidden");
        activeCallStatus.textContent = "Qoşulur...";
        activeCallTarget.textContent = callerEmail;

        attachCallEvents(call, callerEmail);
      } catch (err) {
        if (pendingIncomingCall) {
          sendSignal(pendingIncomingCall.peer, { type: "reject" });
        }
        cleanupCall("Mikrofon açılmadığı üçün zəng ləğv edildi.");
      }
    });

    rejectCallBtn.addEventListener("click", () => {
      if (pendingIncomingCall) {
        sendSignal(pendingIncomingCall.peer, { type: "reject" });
      }
      cleanupCall("Zəng rədd edildi.");
    });

    hangupBtn.addEventListener("click", () => {
      if (activeRemotePeerId) {
        sendSignal(activeRemotePeerId, { type: "hangup" });
      }
      cleanupCall("Zəng bitirildi.");
    });

    muteBtn.addEventListener("click", () => {
      if (!localStream) return;
      isMuted = !isMuted;
      localStream.getAudioTracks().forEach(track => {
        track.enabled = !isMuted;
      });
      muteBtn.textContent = isMuted ? "🔇 Səsi aç" : "🎤 Səsi bağla";
      muteBtn.classList.toggle("muted", isMuted);
    });

    onAuthStateChanged(auth, (user) => {
      if (user) {
        currentUser = user;
        userName.textContent = user.displayName || "İstifadəçi";
        userEmail.textContent = user.email;
        userPhoto.src = user.photoURL || "https://www.gravatar.com/avatar/?d=mp";

        loginView.classList.add("hidden");
        appView.classList.remove("hidden");
        initPeer(user.email);
      } else {
        currentUser = null;
        cleanupCall();
        appView.classList.add("hidden");
        loginView.classList.remove("hidden");
      }
    });

    window.addEventListener("beforeunload", () => {
      if (peer) peer.destroy();
    });
  </script>
</body>
</html>
