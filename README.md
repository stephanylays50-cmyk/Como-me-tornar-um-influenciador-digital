<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Como Crescer como Influenciador Digital — Guia Prático</title>
  <meta name="description" content="Guia passo a passo para crescer como influenciador digital: conteúdo, estratégia, ferramentas, calendário e checklist prático." />
  <meta name="author" content="Seu Nome / Sua Marca" />
  <!-- Open Graph (substitua as URLs quando publicar) -->
  <meta property="og:title" content="Como Crescer como Influenciador Digital" />
  <meta property="og:description" content="Guia prático com estratégia, calendário de conteúdo e checklist para acelerar seu crescimento nas redes." />
  <meta property="og:image" content="https://via.placeholder.com/1200x630.png?text=Influencer+Growth" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />

  <link rel="icon" href="data:;base64,iVBORw0KGgo=">

  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --accent:#ff6b6b;
      --muted:#9aa4b2;
      --glass: rgba(255,255,255,0.04);
      --maxw:1100px;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      background:linear-gradient(180deg,#071025 0%, #081329 60%);
      color:#e6eef8;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.5;
    }
    .container{max-width:var(--maxw);margin:32px auto;padding:24px}
    header{display:flex;align-items:center;justify-content:space-between;gap:16px}
    .brand{display:flex;align-items:center;gap:14px}
    .logo{
      width:52px;height:52px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#ff9a6b);
      display:flex;align-items:center;justify-content:center;font-weight:700;color:#071022;
      box-shadow:0 6px 18px rgba(0,0,0,.35);
    }
    nav{display:flex;gap:12px;align-items:center}
    nav a{color:var(--muted);text-decoration:none;padding:8px;border-radius:8px}
    nav a.cta{background:var(--accent);color:#071022;font-weight:600}
    .hero{
      display:grid;grid-template-columns:1fr 420px;gap:28px;align-items:center;margin-top:28px;
    }
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
          border-radius:14px;padding:22px;box-shadow:0 6px 24px rgba(4,8,20,.6)}
    h1{margin:0 0 10px;font-size:28px}
    p.lead{color:var(--muted);margin:0 0 16px}
    .kpis{display:flex;gap:12px;margin-top:12px}
    .kpi{background:var(--glass);padding:12px;border-radius:10px;text-align:center;min-width:86px}
    .kpi b{display:block;font-size:20px}
    .hero-cta{display:flex;gap:10px;margin-top:16px}
    .btn{padding:12px 16px;border-radius:10px;border:0;cursor:pointer}
    .btn.primary{background:var(--accent);color:#071022;font-weight:700}
    .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}

    /* Right column */
    .preview-img{width:100%;height:100%;border-radius:12px;overflow:hidden;background:url('https://images.unsplash.com/photo-1520975910956-8d5b1b6d3b12?q=80&w=1200&auto=format&fit=crop') center/cover no-repeat}

    /* Sections */
    section{margin-top:28px}
    .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
    .step{padding:16px;border-radius:10px;background:rgba(255,255,255,0.02)}
    .step h3{margin:0 0 8px}
    .tools{display:flex;flex-wrap:wrap;gap:10px;margin-top:8px}
    .chip{padding:8px 10px;border-radius:999px;background:rgba(255,255,255,0.03);color:var(--muted);font-size:14px}

    /* Calendar table */
    table{width:100%;border-collapse:collapse;margin-top:12px}
    th,td{padding:10px;border-bottom:1px solid rgba(255,255,255,0.03);text-align:left;font-size:14px}
    th{color:var(--muted);font-weight:600}
    tr:hover td{background:rgba(255,255,255,0.01)}

    footer{margin-top:36px;padding:18px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.005));display:flex;justify-content:space-between;align-items:center}

    /* responsive */
    @media (max-width:960px){
      .hero{grid-template-columns:1fr}
      .grid-3{grid-template-columns:1fr}
    }

    /* small helpers */
    .muted{color:var(--muted)}
    .center{text-align:center}
    .input{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}
    .small{font-size:13px;color:var(--muted)}
    .bio-list{display:flex;flex-direction:column;gap:8px;margin-top:8px}
    .bio-item{background:rgba(255,255,255,0.02);padding:10px;border-radius:8px;font-size:14px}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">IG</div>
        <div>
          <strong>Influencer Growth</strong>
          <div class="small muted">Estratégia • Conteúdo • Crescimento</div>
        </div>
      </div>

      <nav>
        <a href="#como">Como crescer</a>
        <a href="#calendario">Calendário</a>
        <a href="#recursos">Recursos</a>
        <a class="cta" href="#newsletter">Newsletter</a>
      </nav>
    </header>

    <main class="hero">
      <div>
        <div class="card">
          <h1>Como crescer sendo influenciador digital — Guia prático</h1>
          <p class="lead">Tudo que você precisa: estratégia de conteúdo, calendário pronto, templates de bio, hacks de crescimento e checklist para começar a ganhar relevância nas redes.</p>

          <div class="kpis">
            <div class="kpi"><b>1–3</b><div class="small muted">meses (forma consistente)</div></div>
            <div class="kpi"><b>5</b><div class="small muted">táticas acionáveis</div></div>
            <div class="kpi"><b>10+</b><div class="small muted">ideias semanais</div></div>
          </div>

          <div class="hero-cta">
            <button class="btn primary" onclick="document.getElementById('newsletter').scrollIntoView({behavior:'smooth'})">Baixar checklist</button>
            <button class="btn ghost" onclick="document.getElementById('calendario').scrollIntoView({behavior:'smooth'})">Ver calendário</button>
          </div>
        </div>

        <!-- COMO CRESCER -->
        <section id="como" class="card" style="margin-top:18px">
          <h2>Passos práticos para crescer</h2>
          <div class="grid-3" style="margin-top:12px">
            <div class="step">
              <h3>1. Defina nicho e avatar</h3>
              <p class="small muted">Escolha um tema específico e descreva seu público ideal (idade, interesses, dor/necessidade).</p>
              <div class="tools">
                <span class="chip">Saúde</span><span class="chip">Educação</span><span class="chip">Finanças</span>
              </div>
            </div>

            <div class="step">
              <h3>2. Conteúdo de valor + formato</h3>
              <p class="small muted">Misture conteúdo educativo, pessoal e de entretenimento. Priorize Reels/Shorts + carrossel + Stories.</p>
              <div class="tools">
                <span class="chip">Reels</span><span class="chip">Carrossel</span><span class="chip">Lives</span>
              </div>
            </div>

            <div class="step">
              <h3>3. Consistência e calendário</h3>
              <p class="small muted">Publique com frequência previsível. Use um calendário semanal e planeje 1 tema por dia.</p>
            </div>
          </div>

          <div class="grid-3" style="margin-top:12px">
            <div class="step">
              <h3>4. Engajamento estratégico</h3>
              <p class="small muted">Comente em contas relevantes, responda DMs e use CTAs que convidem interação (ex.: "Comenta A ou B").</p>
            </div>
            <div class="step">
              <h3>5. Otimize perfil</h3>
              <p class="small muted">Bio clara, CTA (link), destaques e avatar profissional. Deixe sua proposta de valor em 1 frase.</p>
            </div>
            <div class="step">
              <h3>6. Experimente e analise</h3>
              <p class="small muted">Teste horários, formatos e títulos. Meça alcance, retenção e conversões — repita o que funciona.</p>
            </div>
          </div>
        </section>

        <!-- RESOURCES -->
        <section id="recursos" class="card">
          <h2>Recursos e ferramentas recomendadas</h2>
          <div class="tools" style="margin-top:12px">
            <span class="chip">Canva</span>
            <span class="chip">CapCut</span>
            <span class="chip">Later</span>
            <span class="chip">Google Drive</span>
            <span class="chip">Notion</span>
          </div>

          <h3 style="margin-top:14px">Templates rápidos</h3>
          <div class="bio-list">
            <div class="bio-item"><strong>Bio curta (para Instagram):</strong> "Ajudo [público] a [resultado] em 3 passos • 📩 DM / Link abaixo"</div>
            <div class="bio-item"><strong>Bio profissional (LinkedIn):</strong> "Criador de conteúdo sobre [nicho] • Cursos • Consultoria • Link: [site]"</div>
            <div class="bio-item"><strong>Assinatura de e-mail:</strong> "Seu Nome — Criador | Conteúdo sobre [nicho] • [link]"</div>
          </div>
        </section>

      </div>

      <!-- RIGHT COLUMN PREVIEW -->
      <aside>
        <div class="preview-img card" title="Exemplo visual — substitua por sua foto">
          <!-- imagem decorativa -->
        </div>

        <div class="card" style="margin-top:12px">
          <h3 class="center">Checklist rápido</h3>
          <ul class="small muted">
            <li>Definir nicho e avatar</li>
            <li>Otimizar bio e CTA</li>
            <li>Plano de conteúdo semanal</li>
            <li>Editar 3 vídeos por semana</li>
            <li>Interagir diariamente</li>
          </ul>
          <div style="margin-top:12px" class="center">
            <button class="btn primary" onclick="downloadChecklist()">Baixar checklist (.txt)</button>
          </div>
        </div>

        <div class="card" style="margin-top:12px">
          <h4 class="center">Dica curta</h4>
          <p class="small muted center">Reaproveite: um vídeo de 60s vira 3 shorts + 4 stories + 1 carrossel com os pontos principais.</p>
        </div>
      </aside>
    </main>

    <!-- CALENDÁRIO -->
    <section id="calendario" class="card">
      <h2>Calendário semanal (modelo)</h2>
      <p class="small muted">Use este modelo simples: cada dia tem um objetivo de conteúdo.</p>

      <table aria-label="Calendário semanal">
        <thead>
          <tr><th>Dia</th><th>Formato</th><th>Objetivo</th></tr>
        </thead>
        <tbody>
          <tr><td>Segunda</td><td>Reel</td><td>Educar (tutorial)</td></tr>
          <tr><td>Terça</td><td>Carrossel</td><td>Valor + SEO</td></tr>
          <tr><td>Quarta</td><td>Stories</td><td>Bastidores</td></tr>
          <tr><td>Quinta</td><td>Reel</td><td>Entretenimento</td></tr>
          <tr><td>Sexta</td><td>Live/AMA</td><td>Conectar</td></tr>
          <tr><td>Sábado</td><td>Short</td><td>Trend + alcance</td></tr>
          <tr><td>Domingo</td><td>Resumo</td><td>Recap + CTA</td></tr>
        </tbody>
      </table>

      <p class="small muted" style="margin-top:10px">Copie este calendário no Notion ou Google Sheets e ajuste para sua frequência.</p>
    </section>

    <!-- NEWSLETTER / FORM -->
    <section id="newsletter" class="card">
      <h2>Assine nossa newsletter — materiais gratuitos</h2>
      <p class="small muted">Checklist, modelo de calendário e 10 ideias de conteúdo por semana.</p>

      <form id="newsletterForm" onsubmit="submitForm(event)" style="margin-top:12px;display:flex;gap:8px;flex-wrap:wrap">
        <input class="input" type="text" id="nome" placeholder="Seu nome" required style="flex:1;min-width:160px" />
        <input class="input" type="email" id="email" placeholder="Seu e-mail" required style="flex:1;min-width:180px" />
        <button type="submit" class="btn primary">Quero receber</button>
      </form>
      <div id="formMsg" class="small muted" style="margin-top:8px"></div>
    </section>

    <!-- MAIS CONTEÚDO: BIO TEMPLATES -->
    <section class="card">
      <h2>Modelos de Bio e CTAs prontos</h2>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:12px">
        <div>
          <h4>Bio curta</h4>
          <p class="small muted">Ajudo [Público] a [Resultado] • Dicas semanais • Link abaixo</p>
        </div>
        <div>
          <h4>CTA para posts</h4>
          <p class="small muted">Quer saber mais? Comente "Quero" e eu mando o passo a passo.</p>
        </div>
      </div>
    </section>

    <footer>
      <div class="small muted">© <span id="year"></span> Influencer Growth • Feito com 💡</div>
      <div class="small muted">Siga: <a href="#" class="muted">Instagram</a> • <a href="#" class="muted">YouTube</a> • <a href="#" class="muted">LinkedIn</a></div>
    </footer>
  </div>

  <script>
    // Year
    document.getElementById('year').textContent = new Date().getFullYear();

    // Fake newsletter submit (substituir por integração real)
    function submitForm(e){
      e.preventDefault();
      const name = document.getElementById('nome').value.trim();
      const email = document.getElementById('email').value.trim();
      const msg = document.getElementById('formMsg');

      if(!name || !email){ msg.textContent = 'Preencha nome e e-mail.'; return; }
      msg.textContent = 'Valeu! Enviamos o material para ' + email + ' (simulação).';
      // Aqui você pode integrar com sua API ou serviço (Mailchimp, ConvertKit, etc.)
      e.target.reset();
    }

    // Download checklist as .txt
    function downloadChecklist(){
      const content = [
        'Checklist: Como crescer como influenciador digital',
        '',
        '1. Definir nicho e público (avatar)',
        '2. Otimizar bio + CTA',
        '3. Planejar calendário semanal',
        '4. Produzir 3 vídeos por semana',
        '5. Postar 4 stories por dia',
        '6. Engajar (comentar, responder DMs)',
        '7. Analisar métricas (alcance, retenção, conversões)',
        '8. Ajustar formatos com base nos resultados'
      ].join('\\n');

      const blob = new Blob([content], {type:'text/plain;charset=utf-8'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'checklist-influencer-growth.txt';
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(url);
    }

    // Placeholder for analytics: substitua 'GA_MEASUREMENT_ID' pelo seu ID.
    (function initAnalytics(){
      // Exemplo: Google Analytics / GA4 gtag
      // Substitua e descomente quando publicar:
      /*
      window.dataLayer = window.dataLayer || [];
      function gtag(){dataLayer.push(arguments)}
      gtag('js', new Date());
      gtag('config', 'GA_MEASUREMENT_ID');
      */
    })();
  </script>
</body>
</html>
