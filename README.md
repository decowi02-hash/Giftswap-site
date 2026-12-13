# Giftswap-site
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GiftSwap — обмен NFT-подарками в Telegram</title>
<meta name="description" content="Безопасный обмен NFT-подарками в Telegram через менеджера. Комиссия от 25 Stars. 5 сделок подряд — следующая бесплатно.">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
    color: #e2e8f0;
    line-height: 1.6;
    min-height: 100vh;
  }
  .container { max-width: 900px; margin: 0 auto; padding: 40px 20px; }
  header { text-align: center; margin-bottom: 50px; }
  .logo {
    font-size: 64px;
    margin-bottom: 10px;
  }
  h1 {
    font-size: 42px;
    font-weight: 800;
    background: linear-gradient(90deg, #60a5fa, #a78bfa);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    margin-bottom: 10px;
  }
  .subtitle {
    font-size: 18px;
    color: #94a3b8;
    margin-bottom: 30px;
  }
  .cta {
    display: inline-block;
    background: linear-gradient(90deg, #3b82f6, #8b5cf6);
    color: #fff;
    padding: 16px 40px;
    border-radius: 12px;
    text-decoration: none;
    font-weight: 700;
    font-size: 18px;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 4px 20px rgba(59, 130, 246, 0.4);
  }
  .cta:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 30px rgba(59, 130, 246, 0.6);
  }
  section {
    background: rgba(30, 41, 59, 0.6);
    border: 1px solid rgba(148, 163, 184, 0.2);
    border-radius: 16px;
    padding: 30px;
    margin-bottom: 24px;
  }
  h2 {
    font-size: 24px;
    margin-bottom: 20px;
    color: #f1f5f9;
  }
  .steps { display: grid; gap: 16px; }
  .step {
    display: flex;
    gap: 16px;
    align-items: flex-start;
  }
  .step-num {
    flex-shrink: 0;
    width: 36px;
    height: 36px;
    background: linear-gradient(90deg, #3b82f6, #8b5cf6);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
  }
  .features {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 16px;
  }
  .feature {
    padding: 16px;
    background: rgba(15, 23, 42, 0.5);
    border-radius: 10px;
  }
  .feature-title {
    font-weight: 700;
    color: #60a5fa;
    margin-bottom: 6px;
  }
  .promo {
    text-align: center;
    background: linear-gradient(135deg, rgba(59, 130, 246, 0.15), rgba(139, 92, 246, 0.15));
    border: 2px dashed #8b5cf6;
  }
  .promo-code {
    font-family: monospace;
    font-size: 28px;
    font-weight: 800;
    color: #fbbf24;
    letter-spacing: 2px;
    margin: 16px 0;
  }
  .warning {
    background: rgba(239, 68, 68, 0.1);
    border: 1px solid rgba(239, 68, 68, 0.4);
    padding: 16px;
    border-radius: 10px;
    font-size: 14px;
    color: #fca5a5;
  }
  footer {
    text-align: center;
    color: #64748b;
    font-size: 14px;
    margin-top: 40px;
    padding-top: 20px;
    border-top: 1px solid rgba(148, 163, 184, 0.2);
  }
  footer a { color: #60a5fa; text-decoration: none; }
  @media (max-width: 600px) {
    h1 { font-size: 28px; }
    .logo { font-size: 48px; }
    section { padding: 20px; }
  }
</style>
</head>
<body>
<div class="container">

  <header>
    <div class="logo">🎁</div>
    <h1>GiftSwap</h1>
    <p class="subtitle">Безопасный обмен NFT-подарками в Telegram</p>
    <a href="https://t.me/your_bot" class="cta">Открыть бота →</a>
  </header>

  <section>
    <h2>Как это работает</h2>
    <div class="steps">
      <div class="step">
        <div class="step-num">1</div>
        <div><strong>Добавьте свой NFT</strong><br>Укажите название, описание и ссылку на подарок.</div>
      </div>
      <div class="step">
        <div class="step-num">2</div>
        <div><strong>Найдите нужный</strong><br>Просматривайте доступные подарки с фильтрами.</div>
      </div>
      <div class="step">
        <div class="step-num">3</div>
        <div><strong>Предложите обмен</strong><br>Выберите свой NFT, который готовы отдать взамен.</div>
      </div>
      <div class="step">
        <div class="step-num">4</div>
        <div><strong>Менеджер сопровождает сделку</strong><br>@manager_giftswap принимает оба NFT, проверяет и передаёт каждому участнику.</div>
      </div>
    </div>
  </section>

  <section>
    <h2>Возможности</h2>
    <div class="features">
      <div class="feature">
        <div class="feature-title">🔒 Безопасно</div>
        Подарки передаются только менеджеру в рамках подтверждённой сделки.
      </div>
      <div class="feature">
        <div class="feature-title">🏅 Статус «Проверенный»</div>
        После первой завершённой сделки — бейдж в профиле.
      </div>
      <div class="feature">
        <div class="feature-title">⭐ Отзывы и рейтинг</div>
        Оценивайте партнёров и оставляйте текстовые отзывы.
      </div>
      <div class="feature">
        <div class="feature-title">🔍 Фильтры и избранное</div>
        Ищите только проверенных, следите за подарками.
      </div>
      <div class="feature">
        <div class="feature-title">💸 Рефералы</div>
        За каждого друга — скидка на комиссию до 25 Stars.
      </div>
      <div class="feature">
        <div class="feature-title">🔥 Бонус за серию</div>
        5 сделок подряд → следующая бесплатно.
      </div>
    </div>
  </section>

  <section class="promo">
    <h2>🎟 Промокод для первых</h2>
    <div class="promo-code">GIFTSWAP25</div>
    <p>Скидка 25 Stars на комиссию. Лимит 10 активаций.</p>
    <p style="margin-top: 12px; color: #94a3b8;">Активация в боте: <code>/promo GIFTSWAP25</code></p>
  </section>

  <section>
    <h2>Комиссия</h2>
    <p>⭐ <strong>50 Stars</strong> с каждого участника — подарком менеджеру.</p>
    <p>💸 Снижается до <strong>25 Stars</strong> за друзей и промокоды.</p>
    <p>🔥 5 сделок подряд → следующая <strong>бесплатно</strong>.</p>
  </section>

  <section>
    <h2>⚠️ Важно</h2>
    <div class="warning">
      Подарки передаются только официальному менеджеру
      <a href="https://t.me/manager_giftswap" style="color: #fca5a5;">@manager_giftswap</a>
      в рамках подтверждённой сделки.<br><br>
      Если подарок передан, но не забран владельцем в течение <strong>3 дней</strong> —
      он остаётся у менеджера.
    </div>
  </section>

  <footer>
    <p>GiftSwap © 2026 · Менеджер: <a href="https://t.me/manager_giftswap">@manager_giftswap</a></p>
    <p style="margin-top: 8px;"><a href="https://t.me/your_bot">Открыть бота в Telegram</a></p>
  </footer>

</div>
</body>
</html>
