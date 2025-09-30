<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Portal da Ascensão - Login</title>
  <script src="https://www.gstatic.com/firebasejs/9.6.10/firebase-app.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.6.10/firebase-auth.js"></script>
  <style>
    body {
      background: radial-gradient(circle at center, #0a0a0a, #1a1a1a);
      font-family: 'Orbitron', sans-serif;
      color: #00ffe7;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .login-container {
      background: rgba(20, 20, 20, 0.9);
      border: 2px solid #00ffe7;
      border-radius: 12px;
      padding: 20px;
      width: 350px;
      box-shadow: 0 0 25px #00ffe7;
      text-align: center;
    }
    h2 {
      margin-bottom: 20px;
    }
    input {
      width: 100%;
      padding: 10px;
      margin: 8px 0;
      border: none;
      border-radius: 6px;
      outline: none;
      background: #0a0a0a;
      color: #fff;
      border: 1px solid #00ffe7;
    }
    button {
      background: #00ffe7;
      border: none;
      padding: 10px;
      width: 100%;
      margin-top: 10px;
      border-radius: 6px;
      cursor: pointer;
      font-weight: bold;
    }
    button:hover {
      background: #00bba3;
    }
    .msg {
      margin-top: 10px;
      color: #ff7070;
    }
  </style>
</head>
<body>
  <div class="login-container">
    <h2>Portal da Ascensão</h2>
    <input type="email" id="email" placeholder="Email">
    <input type="password" id="password" placeholder="Senha">
    <button onclick="login()">Entrar</button>
    <button onclick="signup()">Criar Conta</button>
    <div class="msg" id="msg"></div>
  </div>

  <script type="module">
    // 🔥 Configuração Firebase
    import { initializeApp } from "https://www.gstatic.com/firebasejs/9.6.10/firebase-app.js";
    import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword } from "https://www.gstatic.com/firebasejs/9.6.10/firebase-auth.js";

    const firebaseConfig = {
      apiKey: "SUA_API_KEY",
      authDomain: "SEU_PROJETO.firebaseapp.com",
      projectId: "SEU_PROJETO",
      storageBucket: "SEU_PROJETO.appspot.com",
      messagingSenderId: "000000000000",
      appId: "1:000000000000:web:000000000000"
    };

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);

    const adminEmail = "victorelarrisa@gmail.com";
    const adminPass = "06012024vlvl";

    async function login() {
      const email = document.getElementById("email").value;
      const password = document.getElementById("password").value;
      const msg = document.getElementById("msg");

      if (email === adminEmail && password === adminPass) {
        msg.innerHTML = "✅ Logado como Administrador!";
        setTimeout(() => {
          window.location.href = "admin.html";
        }, 1500);
        return;
      }

      try {
        await signInWithEmailAndPassword(auth, email, password);
        msg.style.color = "#00ffae";
        msg.innerHTML = "✅ Login bem-sucedido! Redirecionando...";
        setTimeout(() => {
          window.location.href = "jogador.html";
        }, 1500);
      } catch (error) {
        msg.innerHTML = "❌ Erro: " + error.message;
      }
    }

    async function signup() {
      const email = document.getElementById("email").value;
      const password = document.getElementById("password").value;
      const msg = document.getElementById("msg");

      try {
        await createUserWithEmailAndPassword(auth, email, password);
        msg.style.color = "#00ffae";
        msg.innerHTML = "✅ Conta criada com sucesso!";
      } catch (error) {
        msg.innerHTML = "❌ Erro: " + error.message;
      }
    }
  </script>
</body>
</html>
