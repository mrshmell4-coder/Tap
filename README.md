<!DOCTYPE html>
<html lang="mn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Миний Вэб Сайт</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background: linear-gradient(135deg, #0f172a, #1e293b);
      color: #f8fafc;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    .card {
      background: rgba(255, 255, 255, 0.06);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 20px;
      max-width: 460px;
      width: 100%;
      padding: 32px;
      text-align: center;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.35);
    }

    .badge {
      display: inline-block;
      background: rgba(56, 189, 248, 0.15);
      color: #38bdf8;
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 16px;
    }

    h1 {
      font-size: 28px;
      margin-bottom: 12px;
      letter-spacing: -0.5px;
    }

    p {
      color: #cbd5e1;
      font-size: 15px;
      line-height: 1.6;
      margin-bottom: 24px;
    }

    .links {
      display: flex;
      flex-direction: column;
      gap: 12px;
      margin-bottom: 24px;
    }

    .btn {
      display: block;
      text-decoration: none;
      background: #38bdf8;
      color: #0f172a;
      font-weight: 600;
      padding: 13px 20px;
      border-radius: 12px;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }

    .btn:hover {
      transform: translateY(-2px);
      opacity: 0.92;
    }

    .btn.secondary {
      background: rgba(255, 255, 255, 0.1);
      color: #f8fafc;
    }

    footer {
      font-size: 13px;
      color: #64748b;
    }
  </style>
</head>
<body>

  <div class="card">
    <span class="badge">Тавтай морил</span>
    <h1>Миний Жижиг Сайт</h1>
    <p>
      Энэ бол миний анхны онлайн хуудас юм. Доорх товчнууд дээр дарж миний сошиал хаяг болон төслүүдтэй танилцаарай.
    </p>

    <div class="links">
      <a href="https://instagram.com" target="_blank" class="btn">Instagram хаяг</a>
      <a href="https://github.com" target="_blank" class="btn secondary">GitHub төслүүд</a>
      <button onclick="sayHello()" class="btn secondary" style="border:none; cursor:pointer; font-size:15px;">
        Мэндчилгээ харах
      </button>
    </div>

    <p id="message" style="color:#38bdf8; font-weight:600; margin-bottom:16px;"></p>

    <footer>© 2026 Бүх эрх хуулиар хамгаалагдсан</footer>
  </div>

  <script>
    function sayHello() {
      const msg = document.getElementById("message");
      msg.textContent = "Сайн байна уу! Манай сайтад зочилсонд баярлалаа ✨";
    }
  </script>

</body>
</html>

