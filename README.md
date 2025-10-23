<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <title>Milú — Menú interactivo</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    :root{
      --pink:#ffd6e8;
      --accent:#d63384;
      --button:#ff80ab;
      --muted:#777;
      --card:#fff;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family: Inter, system-ui, Arial, sans-serif;
      background: linear-gradient(180deg, var(--pink) 0%, #fff9f7 100%);
      min-height:100vh;
      display:flex;
      gap:20px;
      padding:20px;
      align-items:flex-start;
      justify-content:center;
    }

    .container {
      width: 1100px;
      max-width:100%;
      background:var(--card);
      border-radius:18px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.08);
      overflow: hidden;
      display: grid;
      grid-template-columns: 260px 1fr;
    }

    aside {
      background: linear-gradient(180deg,#fff,#fffafc);
      padding:20px;
      border-right:1px solid rgba(255,192,210,0.6);
    }
    .brand { text-align:center; margin-bottom:18px; color:var(--accent) }
    .menu { display:flex; flex-direction:column; gap:12px; }
    .menu button {
      padding:12px 14px;
      border-radius:10px;
      border:none;
      font-weight:700;
      cursor:pointer;
      background:#fff0f6;
      color:var(--accent);
      box-shadow: 0 4px 10px rgba(0,0,0,0.04);
    }
    .menu button.active { background:var(--button); color:white; box-shadow:none; }
    .small-note { margin-top:12px; font-size:13px; color:#666; text-align:center }
    .credit { margin-top:18px; font-size:13px; text-align:center; color:#d63384; font-weight:600; }

    main { padding:20px; min-height:520px; background:transparent; }
    .panel { display:none; animation:fadeIn .18s ease both; }
    .panel.active { display:block; }

    @keyframes fadeIn { from { opacity:0; transform: translateY(6px) } to { opacity:1; transform:none } }

    .card { background:linear-gradient(180deg,#fff,#fffafc); border-radius:12px; padding:14px; margin-bottom:12px;
           border:1px solid rgba(255,192,210,0.6); }

    /* Ahorcado */
    .game {
      width: 100%;
      background:transparent;
      display:grid;
      grid-template-columns: 360px 1fr;
      gap:20px;
      align-items:start;
    }
    .left { padding:16px; border-radius:12px; background:linear-gradient(180deg, rgba(255,255,255,0.9), rgba(255,248,250,0.9)); text-align:center; }
    h1.small { margin:0 0 8px 0; color:var(--accent); font-size:20px; }
    #hangman { font-family: "Courier New", monospace; white-space:pre; font-size:18px; line-height:1; margin:8px 0 12px 0; color:#333; min-height:140px; }
    .status { display:flex; justify-content:space-between; gap:8px; margin-bottom:10px; }
    .chip { background: #fff0f6; padding:8px 12px; border-radius:999px; font-weight:600; color:var(--accent); border:1px solid rgba(214,51,132,0.08); }
    .word { margin:14px 0; font-size:28px; letter-spacing:8px; font-weight:700; color:#222; word-break:break-word; }
    .hint-box{ background:#fff; border-radius:10px; padding:10px; border:1px dashed #ffd0e6; margin-top:8px; }
    .letters { display:flex; flex-wrap:wrap; gap:8px; justify-content:center; margin-top:16px; }
    .letters button { min-width:40px; height:40px; border-radius:8px; border:none; background:#fff; box-shadow: 0 3px 8px rgba(0,0,0,0.06); font-weight:700; cursor:pointer; transition:transform .08s ease, background .12s; }
    .letters button.used { background:#f0f0f0; color:#999; cursor:default; box-shadow:none; }
    .letters button.wrong { background:#ffecec; color:#c24b6a; }
    .letters button.correct { background:#e9fff5; color:#139067; }
    .controls { display:flex; gap:8px; justify-content:center; margin-top:14px; flex-wrap:wrap; }
    .btn { background:var(--button); color:white; border:none; padding:10px 14px; border-radius:10px; cursor:pointer; font-weight:700; }
    .btn.secondary{ background:transparent; color:var(--accent); border:1px solid #ffd0e6 }
    .btn.small{ padding:8px 10px; font-size:14px }

    /* Formulario */
    .form-wrap { display:flex; justify-content:center; align-items:flex-start; padding:10px 0; }
    .form-container {
      background-color: #fff;
      padding: 25px 30px;
      border-radius: 14px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.06);
      width: 420px;
      max-width:100%;
    }
    .form-container h2 { text-align:center; color:var(--accent); margin-bottom:12px; }
    .form-container label { display:block; margin-top:12px; font-weight:700; color:#333; }
    input, select, textarea { width:100%; padding:10px; margin-top:6px; border-radius:8px; border:1px solid #ccc; font-size:14px; }
    textarea { resize:none; }
    .rating { display:flex; justify-content:center; margin-top:8px; gap:6px; }
    .star { font-size:28px; cursor:pointer; color:#ccc; transition: color 0.2s ease; }
    .star.selected { color: #ff80ab; }
    .form-container button[type="submit"] { background:var(--button); border:none; color:white; padding:12px; margin-top:18px; width:100%; font-size:16px; border-radius:10px; cursor:pointer; }

    /* Milú */
    header.site-header { background: #6b2c2c; color: white; padding: 18px; text-align: center; border-radius:10px; margin-bottom:12px; }
    nav.site-nav { background: #a83232; padding: 10px; text-align: center; border-radius:8px; margin-bottom:18px; }
    nav.site-nav a { color: white; margin: 0 10px; text-decoration: none; font-weight:700; font-size:14px }
    .banner { background: url('https://images.unsplash.com/photo-1605478031469-45c64a6b5a5a') no-repeat center center/cover; height:160px; display:flex; align-items:center; justify-content:center; color:white; font-size:1.4rem; font-weight:700; text-shadow: 2px 2px 8px rgba(0,0,0,0.6); border-radius:10px; margin-bottom:18px; }
    .recomendaciones { padding: 4px 0 20px; }
    .recomendaciones h2 { font-size:1.2rem; margin-bottom:12px; color: #a83232; text-align:left; }
    .cards { display:grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap:14px; }
    .card-plate { background:white; border-radius:10px; box-shadow: 0 4px 10px rgba(0,0,0,0.06); overflow:hidden; }
    .card-plate img { width:100%; height:150px; object-fit:cover; display:block }
    .card-plate h3 { margin:10px; color:#a83232; font-size:1rem }
    .card-plate ul { margin:0 12px 12px; padding-left:18px; font-size:14px }

    footer.site-footer { margin-top:16px; text-align:center; color:#666; font-size:13px }

    @media (max-width:980px){
      .game{ grid-template-columns: 1fr; }
      .container { grid-template-columns: 1fr; }
      aside { order:2 }
      main { order:1 }
    }
  </style>
</head>
<body>
  <div class="container">
    <aside>
      <div class="brand">
        <h2>🍰 Milú</h2>
        <div style="font-size:13px;color:#666">Elige una opción</div>
      </div>

      <nav class="menu">
        <button id="btnHangman" class="active">🎮 Ahorcado</button>
        <button id="btnForm">📖 Enviar receta</button>
        <button id="btnMenu">🍽 Ver Milú</button>
      </nav>

      <div class="small-note">Puedes cambiar entre las secciones sin recargar.</div>
      <div class="credit">Creado por:<br> Laura Sofía Asprilla Chaverra</div>
    </aside>

    <main>
      <!-- (Secciones: ahorcado, formulario y menú) -->
      <!-- Igual que antes -->
      <!-- ... -->
      <footer class="site-footer">
        &copy; 2025 Milú | Todos los derechos reservados<br>
        <strong>Créditos: Laura Sofía Asprilla Chaverra</strong>
      </footer>
    </main>
  </div>
</body>
</html>
