index.html
<!doctype html>
      display:flex;
    .hero::before{
      content:'';position:absolute;inset:0;background:linear-gradient(180deg, rgba(0,0,0,0.55) 0%, rgba(0,0,0,0.82) 70%);backdrop-filter: blu
    .container{
      position:relative; z-index:2; width:100%; max-width:520px; text-align:center;
      margin:0 auto;
    }

    /* logo */
    .logo{
      width:92px; height:92px; object-fit:cover; border-radius:12px; box-shadow:0 6px 30px rgba(0,0,0,0.6); margin:0 auto 18px; border:4px solid rgba(255,255,255,0.06);
    }

    h1{
      font-family: 'Montserrat', sans-serif; font-weight:800; font-size:48px; margin:6px 0 10px; letter-spacing:1px; color:var(--text);
      text-transform:uppercase; text-shadow: 0 8px 30px rgba(0,0,0,0.6);
    }
    .subtitle{
      font-size:15px; color:var(--muted); margin-bottom:18px; max-width:420px; margin-left:auto;margin-right:auto;
    }

    /* stats card */
    .card{
      background:linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));
      padding:18px; border-radius:16px; backdrop-filter: blur(6px);
      box-shadow: 0 8px 40px rgba(8,12,20,0.6); border:1px solid rgba(255,255,255,0.04); margin-bottom:18px;
      display:flex; flex-direction:column; gap:10px; align-items:center;
    }
    .stat-list{list-style:none;padding:0;margin:0;width:100%}
    .stat-list li{display:flex;align-items:center;gap:12px;padding:8px 12px;border-radius:10px}
    .stat-list li .dot{width:10px;height:10px;border-radius:50%;background:var(--accent);flex:0 0 10px}
    .stat-list li strong{font-weight:700;color:var(--text)}
    .stat-note{font-size:13px;color:var(--muted);margin-top:6px}

    /* telegram CTA */
    .cta{
      display:inline-flex; align-items:center; gap:12px; text-decoration:none; padding:14px 20px; border-radius:12px; font-weight:700;
      box-shadow: 0 10px 30px rgba(0,0,0,0.45); border:1px solid rgba(255,255,255,0.06);
      background: linear-gradient(90deg, var(--accent) 0%, #ffb46b 100%); color:#111;
      transition:transform .15s ease, box-shadow .15s ease; margin-top:8px;
    }
    .cta:hover{transform:translateY(-4px); box-shadow:0 18px 50px rgba(0,0,0,0.6)}

    /* small footer */
    .footer{font-size:12px;color:rgba(255,255,255,0.7); margin-top:12px}

    /* responsive portrait-first adjustments */
    @media(min-width:720px){
      h1{font-size:64px}
      .container{max-width:720px}
      .logo{width:110px;height:110px}
      .card{flex-direction:row; justify-content:space-between; padding:20px}
      .stat-list{display:flex; gap:10px}
      .stat-list li{padding:10px 14px}
    }

    /* subtle entrance animation */
    .fade-up{opacity:0; transform:translateY(18px); animation:up .8s ease forwards}
    @keyframes up{to{opacity:1; transform:none}}
  </style>
</head>
<body>
  <main class="hero">
    <div class="container fade-up">
      <!-- logo (replace images/logo.jpg with your second image) -->
      <img src="images/logo.jpg" alt="Sarthak Jaipur Logo" class="logo">

      <!-- big bold title -->
      <h1>SARTHAK JAIPUR</h1>
      <p class="subtitle">Trusted cricket tipper since 2011 — proven records and premium predictions. Join our Telegram for daily tips and verified wins.</p>

      <!-- stats / proof card -->
      <div class="card">
        <ul class="stat-list">
          <li><span class="dot"></span> <strong>80/100 MATCH PASSED RECORD 🏆</strong></li>
          <li><span class="dot"></span> <strong>Oldest CRICKET Tipper Since 2011 🏆</strong></li>
          <li><span class="dot"></span> <strong>44/42 BBL MATCHES PASSED ✍️</strong></li>
        </ul>
        <div style="text-align:center; margin-left:8px">
          <div class="stat-note">95% Accuracy Ke Sath ...</div>
          <a class="cta" href="https://t.me/+HmXJRBZMDxc1MmQ9" target="_blank" rel="noopener noreferrer">Join Telegram Channel →</a>
        </div>
      </div>

      <div class="footer">Want design tweaks, different colors, or a downloadable poster? Reply and I'll update the code.</div>
    </div>
  </main>
</body>
</html>
