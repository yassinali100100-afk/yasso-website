# yasso-website<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>YASSO // CYBERPUNK DATA HUB</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap');
    :root{
      --neon-1: #ff00ff;
      --neon-2: #00e6ff;
      --neon-3: #ffdd57;
      --glass: rgba(255,255,255,0.06);
    }
    *{box-sizing:border-box}
    body{
      margin:0;min-height:100vh; font-family:Poppins,system-ui,Segoe UI,Arial; color:#e8e8ee;
      background: radial-gradient(ellipse at center, #0a0010 0%, #000 60%);
      overflow-x:hidden;
    }

    /* Matrix rain (canvas) */
    #matrix{
      position:fixed; inset:0; z-index:0; pointer-events:none; opacity:0.18;
    }

    .container{
      position:relative; z-index:2; max-width:1100px; margin:60px auto; padding:36px; border-radius:18px;
      background: linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));
      border:1px solid rgba(255,255,255,0.04); box-shadow:0 30px 80px rgba(0,0,0,0.7);
      backdrop-filter: blur(8px);
    }

    header{display:flex;gap:18px;align-items:center; justify-content:space-between}
    .logo{
      display:flex;align-items:center;gap:14px;
    }
    .badge{
      width:64px;height:64px;border-radius:12px; background:linear-gradient(135deg,var(--neon-1),var(--neon-2));
      display:flex;align-items:center;justify-content:center;box-shadow:0 8px 40px rgba(0,0,0,0.6), 0 0 24px rgba(255,0,255,0.12) inset;
      transform:rotate(-6deg);
    }
    .badge svg{filter:drop-shadow(0 6px 18px rgba(64,186,213,0.24));}
    h1{font-size:26px;margin:0; letter-spacing:1px; color:transparent; background:linear-gradient(90deg,var(--neon-3),var(--neon-1)); -webkit-background-clip:text}

    /* neon subtitle typing */
    .subtitle{font-size:14px;opacity:0.9}
    .typing{display:inline-block; border-right:2px solid rgba(255,255,255,0.25); padding-right:6px; margin-left:8px}

    /* equalizer */
    .equalizer{display:flex;gap:6px;align-items:flex-end}
    .bar{width:6px;height:20px;background:linear-gradient(180deg,var(--neon-2),#012); border-radius:4px; animation:beat 1s infinite}
    .bar:nth-child(2){animation-delay:0.12s}
    .bar:nth-child(3){animation-delay:0.24s}
    .bar:nth-child(4){animation-delay:0.36s}
    @keyframes beat{50%{transform:scaleY(1.9)} 0%{transform:scaleY(0.6)} 100%{transform:scaleY(0.8)}}

    main{display:grid;grid-template-columns:1fr 360px;gap:26px;margin-top:26px}

    /* left card */
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); padding:20px; border-radius:14px; border:1px solid rgba(255,255,255,0.03)}
    .photo{width:100%; max-width:360px; border-radius:14px; overflow:hidden; box-shadow:0 12px 40px rgba(0,0,0,0.6)}
    .photo img{display:block;width:100%;height:auto;filter:contrast(1.05) saturate(1.05)}

    .info-list{display:flex;flex-direction:column;gap:10px}
    .info-item{display:flex;gap:12px;align-items:center;padding:10px;border-radius:10px;background:linear-gradient(90deg, rgba(255,255,255,0.012), rgba(255,255,255,0.008));border:1px solid rgba(255,255,255,0.02)}
    .icon{width:46px;height:46px;border-radius:10px;background:linear-gradient(135deg,var(--neon-1),var(--neon-2));display:flex;align-items:center;justify-content:center;font-weight:700;color:#030006}

    .muted{opacity:0.85;font-size:14px}
    .big{font-size:18px;font-weight:600}

    /* right column */
    .quick-actions{display:flex;flex-direction:column;gap:14px}
    .neon-btn{padding:12px 16px;border-radius:12px;border:none;cursor:pointer;font-weight:700;letter-spacing:0.6px;background:linear-gradient(90deg,var(--neon-1),var(--neon-2));box-shadow:0 10px 30px rgba(255,0,255,0.08), 0 0 28px rgba(0,230,255,0.08); color:#030018}
    .ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:#e8e8ee}

    /* animated glow around photo */
    .glow{position:relative}
    .glow::after{content:""; position:absolute; inset:-6px; border-radius:16px; background:linear-gradient(90deg, rgba(255,0,255,0.12), rgba(0,230,255,0.08)); filter:blur(20px); opacity:0.9; z-index:-1}

    /* footer */
    footer{margin-top:22px;text-align:center; font-size:13px; opacity:0.9}

    /* responsive */
    @media (max-width:880px){main{grid-template-columns:1fr;}}

    /* cool floating badges */
    .badge-float{position:absolute; right:-30px; top:-30px; transform:rotate(-12deg); opacity:0.9}

    /* typing glow */
    @keyframes glow{to{filter:drop-shadow(0 0 20px rgba(255,0,255,0.6))}}

    /* small helpers */
    .pill{display:inline-block;padding:6px 10px;border-radius:999px;background:linear-gradient(90deg,var(--neon-2),var(--neon-3));color:#021}
  </style>
</head>
<body>
  <canvas id="matrix"></canvas>
  <div class="container">
    <header>
      <div class="logo">
        <div class="badge" aria-hidden>
          <!-- simple neon Y icon -->
          <svg width="34" height="34" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 3v8l5 7" stroke="#030018" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </div>
        <div>
          <h1>YASSO // CYBERPUNK DATA HUB</h1>
          <div class="subtitle">Student Profile <span class="typing" id="typed">Robotics • Coding • Winning</span></div>
        </div>
      </div>

      <div style="display:flex;align-items:center;gap:16px">
        <div class="equalizer" aria-hidden>
          <div class="bar"></div><div class="bar"></div><div class="bar"></div><div class="bar"></div>
        </div>
        <button class="neon-btn" onclick="downloadCard()">Download Card</button>
      </div>
    </header>

    <main>
      <div>
        <div class="card">
          <div style="display:flex;gap:18px;align-items:flex-start;flex-wrap:wrap">
            <div class="glow photo" style="flex:0 0 360px">
              <img src="st.jpg" alt="Yassin Photo" />
            </div>

            <div style="flex:1;min-width:220px">
              <div class="info-list">
                <div class="info-item">
                  <div class="icon">N</div>
                  <div>
                    <div class="big">Yassin Ali Abdelgaffar</div>
                    <div class="muted">Student - Second Preparatory (2D)</div>
                  </div>
                </div>

                <div class="info-item">
                  <div class="icon">📅</div>
                  <div>
                    <div class="big">5 November 2011</div>
                    <div class="muted">Date of Birth</div>
                  </div>
                </div>

                <div class="info-item">
                  <div class="icon">🏫</div>
                  <div>
                    <div class="big">Misr Language School</div>
                    <div class="muted">School</div>
                  </div>
                </div>

                <div class="info-item">
                  <div class="icon">📞</div>
                  <div>
                    <div class="big">01125480207</div>
                    <div class="muted">Guardian Phone</div>
                  </div>
                </div>

                <div class="info-item">
                  <div class="icon">✉️</div>
                  <div>
                    <div class="big">yassinali100100@gmail.com</div>
                    <div class="muted">Email</div>
                  </div>
                </div>

              </div>
            </div>
          </div>

          <hr style="margin:18px 0;border:none;border-top:1px solid rgba(255,255,255,0.04)"/>

          <div style="display:flex;gap:14px;flex-wrap:wrap;align-items:center">
            <span class="pill">Hobbies: Robotics • Coding • Gaming</span>
            <span class="pill">Goals: Robotics Engineer</span>
            <span class="pill">Projects: Bluetooth Car • Snake Game</span>
          </div>
        </div>

        <!-- floating badge -->
        <div class="badge-float" style="pointer-events:none">
          <div class="badge" style="width:54px;height:54px"></div>
        </div>
      </div>

      <aside>
        <div class="quick-actions">
          <button class="neon-btn">Show Projects</button>
          <button class="neon-btn ghost">Contact Guardian</button>
          <button class="neon-btn" onclick="revealSecret()">Activate YASSO.EXE</button>
          <div class="card" style="padding:14px;text-align:center">
            <div style="font-weight:700;margin-bottom:6px">Fun Fact</div>
            <div class="muted">Yassin can build a robot faster than most people can make a sandwich 😎🤖</div>
          </div>
        </div>
      </aside>
    </main>

    <footer>
      Student Data 2025 &copy; — Built with ❤️ for presentation mode
    </footer>
  </div>

  <script>
    // Matrix rain
    const canvas = document.getElementById('matrix');
    const ctx = canvas.getContext('2d');
    function initMatrix(){
      canvas.width = innerWidth; canvas.height = innerHeight;
      const fontSize = 14; const columns = Math.floor(canvas.width / fontSize);
      const drops = Array(columns).fill(1);
      function draw(){
        ctx.fillStyle='rgba(0,0,0,0.05)'; ctx.fillRect(0,0,canvas.width,canvas.height);
        ctx.fillStyle='#00ffb3'; ctx.font = fontSize + 'px monospace';
        for(let i=0;i<drops.length;i++){
          const text = String.fromCharCode(0x30A0 + Math.random()*96);
          ctx.fillText(text, i*fontSize, drops[i]*fontSize);
          if(drops[i]*fontSize > canvas.height && Math.random()>0.975) drops[i]=0;
          drops[i]++;
        }
      }
      setInterval(draw, 45);
    }
    initMatrix();
    addEventListener('resize', ()=>{ canvas.width=innerWidth; canvas.height=innerHeight; });

    // typing effect
    const words = ['Robotics • Coding • Winning','Arduino • Snake Game • Robots','Always Learning • Always Creating'];
    let wIdx=0, cIdx=0; const typed = document.getElementById('typed');
    function type(){
      const word = words[wIdx];
      typed.textContent = word.slice(0,cIdx+1);
      cIdx++;
      if(cIdx===word.length){ setTimeout(()=>{ cIdx=0; wIdx=(wIdx+1)%words.length; type();},1200); }
      else setTimeout(type,80);
    }
    type();

    // reveal secret
    function revealSecret(){
      alert('YASSO.EXE Activated — Good luck showing this to your teacher 😈');
    }

    // download card (create image from card)
    function downloadCard(){
      alert('To download: take a screenshot in presentation mode or use the browser "Print -> Save as PDF" option.');
    }
  </script>
</body>
</html>
