<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MichiJrOffical</title>
  <style>
    @font-face {
      font-family: 'Pusab';
      src: url('Pusab.otf') format('opentype'),
           url('Pusab.ttf') format('truetype');
      font-weight: normal;
      font-style: normal;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, sans-serif;
      background-color: #3b7ddd;
      color: #ffffff;
    }

    /* Pusab text with thick black Geometry Dash outline + drop shadow */
    .pusab {
      font-family: 'Pusab', 'Trebuchet MS', Impact, sans-serif;
      color: #ffffff;
      text-transform: uppercase;
      letter-spacing: 0.03em;
      -webkit-text-stroke: 4px #000000;
      paint-order: stroke fill;
      text-shadow: 0 4px 0 rgba(0, 0, 0, 0.45);
    }

    /* 1. HERO BANNER */
    .hero {
      background:
        linear-gradient(180deg, rgba(12, 54, 128, 0.78) 0%, rgba(28, 92, 194, 0.85) 100%),
        url('gd-bg.png') center/cover no-repeat;
      padding: 56px 20px 48px;
      text-align: center;
      border-bottom: 4px solid rgba(0, 0, 0, 0.25);
    }

    .hero-top {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
      max-width: 960px;
      margin: 0 auto 14px;
    }

    .gd-icon {
      width: 96px;
      height: 96px;
      border-radius: 14px;
      border: 3px solid #ffffff;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.45);
      object-fit: cover;
      background: #1e293b;
    }

    .site-logo {
      max-width: 560px;
      width: 100%;
      height: auto;
    }

    .subtitle {
      font-size: clamp(1.3rem, 3vw, 2rem);
      margin: 6px 0 22px;
      -webkit-text-stroke: 3px #000000;
    }

    .social-icons {
      display: flex;
      justify-content: center;
      gap: 12px;
    }

    .social-btn {
      width: 44px;
      height: 44px;
      border-radius: 8px;
      border: 2px solid #ffffff;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
      color: #ffffff;
      box-shadow: 0 3px 6px rgba(0, 0, 0, 0.35);
      transition: transform 0.12s ease;
    }

    .social-btn:hover { transform: translateY(-2px); }
    .social-btn svg { width: 22px; height: 22px; fill: currentColor; }
    .reddit { background: #ff4500; }
    .discord { background: #5865f2; }
    .youtube { background: #ff0000; }

    /* MAIN CONTENT CONTAINER */
    .container {
      max-width: 960px;
      margin: 0 auto;
      padding: 36px 20px 60px;
    }

    section {
      margin-bottom: 48px;
      text-align: center;
    }

    h2.section-heading {
      font-size: clamp(1.7rem, 3.5vw, 2.4rem);
      margin: 0 0 22px;
      line-height: 1.25;
    }

    /* 2. MY VIDEOS TO WATCH */
    .video-row {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 22px;
    }

    .video-box {
      position: relative;
      width: 100%;
      padding-bottom: 56.25%;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.35);
      background: #000000;
    }

    .video-box iframe {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: 0;
    }

    /* 3. COLLAB FORM CARD */
    .form-card {
      max-width: 600px;
      margin: 0 auto;
      background: #ffffff;
      color: #202124;
      border-radius: 10px;
      border-top: 10px solid #d93025;
      padding: 24px 28px;
      text-align: left;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.3);
    }

    .form-card h3 {
      margin: 0 0 10px;
      font-size: 1.75rem;
      font-weight: 400;
      color: #202124;
    }

    .form-card p {
      margin: 0 0 18px;
      font-size: 0.95rem;
      color: #3c4043;
    }

    .form-btn {
      display: inline-block;
      background: #d93025;
      color: #ffffff;
      padding: 10px 22px;
      border-radius: 6px;
      text-decoration: none;
      font-weight: 600;
      font-size: 0.95rem;
      transition: background 0.12s ease;
    }

    .form-btn:hover { background: #b31412; }

    /* 4. LINKS GRID */
    .links-heading {
      font-size: clamp(2.2rem, 4.5vw, 3.2rem);
      margin: 0 0 24px;
    }

    .links-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 16px;
    }

    .link-btn {
      display: block;
      background: #ffffff;
      color: #d97706;
      border: 2px solid #f59e0b;
      border-radius: 6px;
      padding: 12px 16px;
      text-decoration: none;
      font-weight: 600;
      font-size: 0.95rem;
      box-shadow: 0 3px 8px rgba(0, 0, 0, 0.2);
      transition: transform 0.12s ease, background 0.12s ease;
    }

    .link-btn:hover {
      transform: translateY(-2px);
      background: #fffbeb;
    }
  </style>
</head>
<body>

  <!-- HERO SECTION -->
  <header class="hero">
    <div class="hero-top">
      <img class="gd-icon" src="icon.png" alt="MichiJrOffical Icon">
      <img class="site-logo" src="logo.png" alt="MICHIJROFFICAL">
    </div>

    <div class="pusab subtitle">Under Construction</div>

    <div class="social-icons">
      <!-- Reddit -->
      <a class="social-btn reddit" href="https://reddit.com" target="_blank" rel="noopener" aria-label="Reddit">
        <svg viewBox="0 0 24 24"><path d="M12 2a10 10 0 1 0 10 10A10 10 0 0 0 12 2zm5.9 11.4a1.6 1.6 0 0 1-.6 1.2c0 2.2-2.4 4-5.3 4s-5.3-1.8-5.3-4a1.6 1.6 0 0 1-.6-1.2 1.6 1.6 0 0 1 2.7-1.1 6.5 6.5 0 0 1 3-.8l.6-2.8a.4.4 0 0 1 .5-.3l2 .4a1.1 1.1 0 1 1-.1.8l-1.6-.3-.5 2.2a6.5 6.5 0 0 1 3 .8 1.6 1.6 0 0 1 2.1 1.1zM9.8 13a1.1 1.1 0 1 0 1.1 1.1A1.1 1.1 0 0 0 9.8 13zm4.4 0a1.1 1.1 0 1 0 1.1 1.1A1.1 1.1 0 0 0 14.2 13zm-4.5 2.9a3.4 3.4 0 0 0 4.6 0 .4.4 0 0 0-.5-.6 2.6 2.6 0 0 1-3.6 0 .4.4 0 0 0-.5.6z"/></svg>
      </a>
      <!-- Discord -->
      <a class="social-btn discord" href="https://discord.gg" target="_blank" rel="noopener" aria-label="Discord">
        <svg viewBox="0 0 24 24"><path d="M19.3 5.3A16.5 16.5 0 0 0 15.2 4a11.3 11.3 0 0 0-.5 1.1 15.2 15.2 0 0 0-5.4 0A11.3 11.3 0 0 0 8.8 4a16.5 16.5 0 0 0-4.1 1.3C2.1 9.2 1.4 13 1.7 16.7a16.7 16.7 0 0 0 5 2.5 12.2 12.2 0 0 0 1.1-1.7 10.6 10.6 0 0 1-1.7-.8l.4-.3a11.8 11.8 0 0 0 11 0l.4.3a10.6 10.6 0 0 1-1.7.8 12.2 12.2 0 0 0 1.1 1.7 16.7 16.7 0 0 0 5-2.5c.4-4.3-.7-8.1-3-11.4zM8.7 14.4c-1 0-1.8-.9-1.8-2s.8-2 1.8-2 1.8.9 1.8 2-.8 2-1.8 2zm6.6 0c-1 0-1.8-.9-1.8-2s.8-2 1.8-2 1.8.9 1.8 2-.8 2-1.8 2z"/></svg>
      </a>
      <!-- YouTube -->
      <a class="social-btn youtube" href="https://youtube.com" target="_blank" rel="noopener" aria-label="YouTube">
        <svg viewBox="0 0 24 24"><path d="M21.6 7.2a2.5 2.5 0 0 0-1.8-1.8C18.2 5 12 5 12 5s-6.2 0-7.8.4a2.5 2.5 0 0 0-1.8 1.8A26.3 26.3 0 0 0 2 12a26.3 26.3 0 0 0 .4 4.8 2.5 2.5 0 0 0 1.8 1.8c1.6.4 7.8.4 7.8.4s6.2 0 7.8-.4a2.5 2.5 0 0 0 1.8-1.8A26.3 26.3 0 0 0 22 12a26.3 26.3 0 0 0-.4-4.8zM10 15V9l5.2 3z"/></svg>
      </a>
    </div>
  </header>

  <main class="container">

    <!-- VIDEOS SECTION -->
    <section>
      <h2 class="pusab section-heading">My Videos To Watch:</h2>
      <div class="video-row">
        <div class="video-box">
          <iframe src="https://youtube.com" title="POTBOR NEEDS A NEW JOB! (Pt.1)" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
        </div>
        <div class="video-box">
          <iframe src="https://youtube.com" title="POTBOR NEEDS A NEW JOB! (Pt. 2)" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
        </div>
      </div>
    </section>

    <!-- COLLAB FORM SECTION -->
    <section>
      <h2 class="pusab section-heading">Wanna Collab With Me?<br>Fill Out This Form:</h2>
      <div class="form-card">
        <h3>Collab Form</h3>
        <p>Fill out this form if you want to collab with michijroffical.</p>
        <a class="form-btn" href="https://forms.gle" target="_blank" rel="noopener">Fill out form</a>
      </div>
    </section>

    <!-- LINKS SECTION -->
    <section>
      <h2 class="pusab links-heading">LINKS:</h2>
      <div class="links-grid">
        <a class="link-btn" href="https://geometrydash.com" target="_blank" rel="noopener">Geometry Dash | Official Website</a>
        <a class="link-btn" href="https://gdbrowser.com" target="_blank" rel="noopener">Geometry Dash Browser</a>
        <a class="link-btn" href="https://pointercrate.com" target="_blank" rel="noopener">Pointercrate Demon List</a>
      </div>
    </section>

  </main>

</body>
</html>
