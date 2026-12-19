# Ex08 Event Registration Web Application
## Date:19/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TechNova 2026 — Event Registration</title>
<style>
  * { box-sizing: border-box; }
  :root {
    --bg:#05050d; --panel:#111329; --panel2:#171a35; --purple:#8b20ff;
    --blue:#087dff; --cyan:#00c9ff; --text:#f8f8ff; --muted:#b8bbd2;
  }
  body {
    margin:0; min-height:100vh; color:var(--text);
    font-family:Inter,Arial,Helvetica,sans-serif;
    background:#000;
  }
  .page-title { text-align:center; padding:28px 16px 8px; }
  .page-title h1 { margin:0; font-size:clamp(22px,4vw,34px); }
  .page-title p { color:#a9a9c0; margin:8px 0 0; font-size:13px; }
  .screens {
    max-width:1250px; margin:20px auto 50px; padding:0 22px;
    display:grid; grid-template-columns:repeat(3,minmax(230px,240px));
    justify-content:center; gap:22px 24px;
  }
  .phone {
    width:100%; aspect-ratio: 9 / 19.2; min-height:480px; max-height:650px;
    position:relative; overflow:hidden; border-radius:30px;
    border:1.5px solid #5c4dff; padding:14px 13px 15px;
    background:
      radial-gradient(ellipse at 100% 45%,rgba(0,104,255,.22),transparent 35%),
      radial-gradient(ellipse at 0% 65%,rgba(142,0,255,.23),transparent 35%),
      linear-gradient(160deg,#070713 0%,#08091b 55%,#050512 100%);
    box-shadow:0 0 18px rgba(91,43,255,.13), inset 0 0 18px rgba(92,70,255,.08);
    display:flex; flex-direction:column;
  }
  .phone:before,.phone:after {
    content:""; position:absolute; width:125px;height:65px; pointer-events:none;
    background:linear-gradient(120deg,rgba(126,0,255,.7),rgba(0,180,255,.45));
    filter:blur(24px); opacity:.6; border-radius:50%;
  }
  .phone:before { left:-65px; bottom:5px; }
  .phone:after { right:-70px; top:110px; }
  .status { display:flex; justify-content:space-between; align-items:center; font-size:10px; font-weight:700; padding:0 4px 12px; z-index:1; }
  .status .signals { letter-spacing:2px; }
  .topbar { display:flex; align-items:center; justify-content:space-between; z-index:1; min-height:32px; }
  .brand { width:34px;height:34px;display:grid;place-items:center;background:linear-gradient(135deg,#f000ff,#721cff);clip-path:polygon(50% 0,94% 22%,94% 78%,50% 100%,6% 78%,6% 22%);font-size:20px;font-weight:900; }
  .topbar strong { font-size:13px; }
  .back,.menu { border:0;background:none;color:white;font-size:24px;cursor:pointer;padding:0 3px; }
  .hero { text-align:center; z-index:1; margin-top:28px; }
  .hero h2 { font-size:27px; line-height:1.08; margin:0; }
  .hero h2 span { display:block;color:#d15cff;font-size:36px; }
  .tagline { font-size:11px;color:#eee;margin:10px 0 14px; }
  .hero-art {
    height:125px; margin:0 -13px 13px; position:relative; overflow:hidden;
    background:
      linear-gradient(180deg,transparent 0%,rgba(5,5,18,.05) 35%,#08091b 100%),
      repeating-linear-gradient(110deg,transparent 0 17px,rgba(0,180,255,.55) 18px 20px,transparent 22px 42px),
      radial-gradient(ellipse at 50% 35%,#243bff 0%,#29106a 38%,#08091b 75%);
  }
  .hero-art:before { content:""; position:absolute; inset:30px 0 0; background:linear-gradient(90deg,transparent,#00aaff,transparent);opacity:.35;transform:skewY(-12deg); }
  .crowd { position:absolute;bottom:-4px;left:0;right:0;height:45px;background:radial-gradient(ellipse at 8% 100%,#02030a 0 12px,transparent 13px),radial-gradient(ellipse at 20% 100%,#02030a 0 17px,transparent 18px),radial-gradient(ellipse at 34% 100%,#02030a 0 14px,transparent 15px),radial-gradient(ellipse at 48% 100%,#02030a 0 20px,transparent 21px),radial-gradient(ellipse at 65% 100%,#02030a 0 15px,transparent 16px),radial-gradient(ellipse at 82% 100%,#02030a 0 19px,transparent 20px),linear-gradient(transparent 45%,#02030a 46%); }
  .details { z-index:1; font-size:11px; line-height:1.45; padding:0 10px; }
  .detail { display:flex;gap:9px;align-items:center;margin:7px 0; }
  .detail b { color:#d44cff;font-size:16px;width:17px;text-align:center; }
  .intro { color:#ddd;text-align:center;font-size:11px;line-height:1.45;margin:8px 12px 10px;z-index:1; }
  .primary,.secondary {
    border:0;border-radius:25px;padding:12px 14px;color:white;font-weight:700;font-size:12px;
    cursor:pointer; z-index:2; width:100%;
  }
  .primary { background:linear-gradient(100deg,#a000ff,#642cff,#008dff);box-shadow:0 5px 18px rgba(104,0,255,.2); }
  .secondary { background:transparent;border:1px solid #782aff; }
  .home-btn { margin-top:auto; }
  .bottom-nav { display:flex;justify-content:space-around;margin-top:auto;padding-top:12px;z-index:1;color:#d4d4e8;font-size:9px;text-align:center; }
  .bottom-nav span { display:block;font-size:17px;margin-bottom:3px; }
  .screen-heading { z-index:1;margin:12px 0 13px; }
  .screen-heading h3 { font-size:14px;margin:0 0 5px; }
  .screen-heading p { font-size:10px;color:var(--muted);margin:0; }
  .event-list { display:grid;gap:8px;z-index:1; }
  .event {
    display:flex;align-items:center;gap:10px;background:rgba(25,27,55,.92);
    border-radius:12px;padding:9px 8px;min-height:58px;cursor:pointer;border:1px solid transparent;
  }
  .event:hover,.event.selected { border-color:#8c32ff;background:#202044; }
  .event-icon { width:49px;height:45px;border-radius:9px;display:grid;place-items:center;font-size:24px;flex:none;background:linear-gradient(135deg,#a100ff,#007eff); }
  .event:nth-child(2) .event-icon { background:linear-gradient(135deg,#00d7ff,#1725d9); }
  .event:nth-child(3) .event-icon { background:linear-gradient(135deg,#ffb000,#ff00b8); }
  .event:nth-child(4) .event-icon { background:linear-gradient(135deg,#ff5c00,#ffcf00); }
  .event:nth-child(5) .event-icon { background:linear-gradient(135deg,#00d8ff,#5c18d8); }
  .event-copy { flex:1;min-width:0; }
  .event-copy b { display:block;font-size:10px;margin-bottom:3px; }
  .event-copy small { display:block;color:#d0d1e2;font-size:9px; }
  .event-copy em { display:block;font-style:normal;color:#bfc2d8;font-size:8px;margin-top:3px; }
  .arrow {font-size:22px;color:#ddd;}
  .form-title { text-align:center;z-index:1;margin:20px 0 14px; }
  .form-title .people { width:50px;height:50px;border-radius:50%;display:grid;place-items:center;margin:0 auto 10px;background:linear-gradient(135deg,#9b00ff,#007dff);font-size:24px; }
  .form-title h3 {font-size:15px;margin:0 0 5px;}
  .form-title p {font-size:10px;color:#d0d1df;margin:0;}
  .fields {display:grid;gap:8px;z-index:1;}
  .field {height:39px;border-radius:12px;background:#171932;border:1px solid #222546;display:flex;align-items:center;padding:0 11px;gap:9px;}
  .field .ico {font-size:15px;width:15px;}
  .field input,.field select {width:100%;background:transparent;border:0;outline:0;color:white;font-size:10px;min-width:0;}
  .field input::placeholder {color:#e1e1ed;}
  .field select option {background:#15162d;color:white;}
  .terms {font-size:9px;display:flex;gap:6px;align-items:center;margin:9px 0 10px;z-index:1;}
  .terms input {accent-color:#8e21ff;}
  .terms a {color:#d65cff;}
  .review-card {background:rgba(24,26,54,.95);border-radius:13px;padding:13px 11px;z-index:1;margin-top:12px;}
  .review-card h4 {font-size:12px;margin:0 0 12px;}
  .profile {display:flex;align-items:center;gap:10px;padding-bottom:12px;border-bottom:1px solid #353653;}
  .avatar {width:43px;height:43px;border-radius:50%;display:grid;place-items:center;background:linear-gradient(135deg,#a300ff,#5332ff);font-size:22px;}
  .profile b {font-size:11px;display:block;}
  .profile small {font-size:9px;color:#d3d3e4;line-height:1.5;}
  .review-line {display:flex;align-items:center;gap:10px;margin-top:10px;font-size:10px;}
  .review-line .mini {width:26px;height:26px;border-radius:7px;background:linear-gradient(135deg,#a100ff,#006cff);display:grid;place-items:center;font-size:14px;}
  .confirm-text {font-size:10px;line-height:1.5;text-align:center;margin:10px 8px;z-index:1;}
  .review-actions {display:grid;gap:7px;margin-top:auto;z-index:1;}
  .success {text-align:center;z-index:1;margin:auto 0; }
  .check {width:58px;height:58px;border-radius:50%;margin:0 auto 13px;display:grid;place-items:center;background:radial-gradient(circle,#36ffc1,#00b77f);box-shadow:0 0 25px rgba(0,255,177,.45);font-size:35px;font-weight:900;}
  .success h2 {font-size:21px;line-height:1.2;margin:0 0 4px;}
  .success h2 span {color:#00f0a6;}
  .success p {font-size:11px;color:#e0e0ed;line-height:1.5;margin:10px 15px 18px;}
  .success-actions {display:grid;gap:7px;margin:0 6px;}
  .cityline {font-size:27px;letter-spacing:3px;opacity:.35;margin-top:28px;}
  .confetti {position:absolute;inset:0;pointer-events:none;opacity:.8;background-image:radial-gradient(circle,#9c20ff 2px,transparent 3px),radial-gradient(circle,#008dff 2px,transparent 3px);background-size:73px 61px,91px 79px;background-position:10px 30px,45px 10px;}
  .hidden {display:none!important;}
  .hint {color:#a6a6bc;font-size:10px;text-align:center;margin:0 0 12px;}
  @media(max-width:850px) { .screens{grid-template-columns:repeat(2,minmax(230px,260px));} }
  @media(max-width:560px) { .screens{grid-template-columns:minmax(250px,320px);gap:18px;} .phone{min-height:590px;} }
</style>
</head>
<body>
<header class="page-title">
  <h1>TechNova 2026 — Event Registration</h1>
  <p>Five-screen mobile app concept · Interactive HTML/CSS prototype</p>
</header>

<main class="screens">
  <!-- 1. HOME -->
  <section class="phone" id="home">
    <div class="status"><span>9:41</span><span class="signals">▮▮▮ ◉ ▰</span></div>
    <div class="topbar"><div class="brand">E</div><button class="menu" aria-label="Menu">☰</button></div>
    <div class="hero">
      <h2>TechNova <span>2026</span></h2>
      <p class="tagline">Innovate&nbsp; · &nbsp;Connect&nbsp; · &nbsp;Grow</p>
    </div>
    <div class="hero-art"><div class="crowd"></div></div>
    <div class="details">
      <div class="detail"><b>▦</b><strong>Dec 20–21, 2026</strong></div>
      <div class="detail"><b>♦</b><strong>Chennai Trade Centre</strong></div>
    </div>
    <p class="intro">Join the biggest tech event<br>and be a part of innovation!</p>
    <button class="primary home-btn" onclick="showScreen('events')">Register Now&nbsp; →</button>
    <div style="text-align:center;padding-top:10px;font-size:22px;z-index:1;">⌄</div>
  </section>

  <!-- 2. EVENTS -->
  <section class="phone" id="events">
    <div class="status"><span>9:41</span><span class="signals">▮▮▮ ◉ ▰</span></div>
    <div class="topbar"><button class="back" onclick="showScreen('home')">‹</button><strong>Events</strong><button class="back">⌕</button></div>
    <div class="screen-heading"><h3>Choose Your Event</h3><p>Explore and select the event you want to join.</p></div>
    <div class="event-list">
      <div class="event selected" data-event="Tech Talk 2026" data-date="Dec 20, 2026" onclick="chooseEvent(this)"><div class="event-icon">🎤</div><div class="event-copy"><b>Tech Talk 2026</b><small>AI &amp; Future Tech</small><em>▦ Dec 20, 2026</em></div><span class="arrow">›</span></div>
      <div class="event" data-event="Hackathon" data-date="Dec 20, 2026" onclick="chooseEvent(this)"><div class="event-icon">⌨️</div><div class="event-copy"><b>Hackathon</b><small>Code. Build. Innovate.</small><em>▦ Dec 20, 2026</em></div><span class="arrow">›</span></div>
      <div class="event" data-event="Design Arena" data-date="Dec 21, 2026" onclick="chooseEvent(this)"><div class="event-icon">🎨</div><div class="event-copy"><b>Design Arena</b><small>Create. Inspire.</small><em>▦ Dec 21, 2026</em></div><span class="arrow">›</span></div>
      <div class="event" data-event="Game Zone" data-date="Dec 21, 2026" onclick="chooseEvent(this)"><div class="event-icon">🎮</div><div class="event-copy"><b>Game Zone</b><small>Play. Win.</small><em>▦ Dec 21, 2026</em></div><span class="arrow">›</span></div>
      <div class="event" data-event="Networking Meet" data-date="Dec 21, 2026" onclick="chooseEvent(this)"><div class="event-icon">👥</div><div class="event-copy"><b>Networking Meet</b><small>Connect. Collaborate.</small><em>▦ Dec 21, 2026</em></div><span class="arrow">›</span></div>
    </div>
    <div class="bottom-nav"><div><span>⌂</span>Home</div><div><span>▣</span>Events</div><div><span>♟</span>Profile</div><div><span>•••</span>More</div></div>
    <button class="primary" style="margin-top:10px" onclick="showScreen('registration')">Continue&nbsp; →</button>
  </section>

  <!-- 3. REGISTRATION -->
  <section class="phone" id="registration">
    <div class="status"><span>9:41</span><span class="signals">▮▮▮ ◉ ▰</span></div>
    <div class="topbar"><button class="back" onclick="showScreen('events')">‹</button><strong>Registration</strong><span style="width:22px"></span></div>
    <div class="form-title"><div class="people">♟</div><h3>Event Registration</h3><p>Fill in your details to register</p></div>
    <form id="registrationForm">
      <div class="fields">
        <label class="field"><span class="ico">👤</span><input id="fullName" type="text" placeholder="Full Name *" required></label>
        <label class="field"><span class="ico">✉</span><input id="email" type="email" placeholder="Email Address *" required></label>
        <label class="field"><span class="ico">☎</span><input id="phoneNumber" type="tel" placeholder="Phone Number *" required></label>
        <label class="field"><span class="ico">▦</span><select id="eventSelect" required><option value="">Select Event *</option><option>Tech Talk 2026</option><option>Hackathon</option><option>Design Arena</option><option>Game Zone</option><option>Networking Meet</option></select></label>
        <label class="field"><span class="ico">▰</span><select id="category" required><option value="">Select Category *</option><option>Student</option><option>Developer</option><option>Designer</option><option>Guest</option></select></label>
      </div>
      <label class="terms"><input type="checkbox" id="agree" required> I agree to the <a href="#terms" onclick="alert('Terms and Conditions: Please provide accurate registration details and follow event guidelines.')">Terms &amp; Conditions</a></label>
      <button class="primary" type="submit">Next&nbsp; →</button>
    </form>
  </section>

  <!-- 4. REVIEW -->
  <section class="phone" id="review">
    <div class="status"><span>9:41</span><span class="signals">▮▮▮ ◉ ▰</span></div>
    <div class="topbar"><button class="back" onclick="showScreen('registration')">‹</button><strong>Review Details</strong><span style="width:22px"></span></div>
    <div class="review-card">
      <h4>Your Details</h4>
      <div class="profile"><div class="avatar">♟</div><div><b id="reviewName">Your Name</b><small id="reviewEmail">your@email.com</small><br><small id="reviewPhone">+91 00000 00000</small></div></div>
      <div class="review-line"><div class="mini">▦</div><div><b id="reviewEvent">Tech Talk 2026</b><br><small id="reviewDate">Dec 20, 2026</small></div></div>
      <div class="review-line"><div class="mini">⌘</div><b id="reviewCategory">Student</b></div>
    </div>
    <p class="confirm-text">Are you sure you want to<br>confirm your registration?</p>
    <div class="review-actions">
      <button class="primary" onclick="showScreen('success')">Confirm Registration</button>
      <button class="secondary" onclick="showScreen('registration')">Edit Details</button>
    </div>
  </section>

  <!-- 5. SUCCESS -->
  <section class="phone" id="success">
    <div class="confetti"></div>
    <div class="status"><span>9:41</span><span class="signals">▮▮▮ ◉ ▰</span></div>
    <div class="success">
      <div class="check">✓</div>
      <h2>Registration<br><span>Successful!</span></h2>
      <p>You are now registered for<br><b id="successEvent">Tech Talk 2026</b>.</p>
      <div class="success-actions">
        <button class="primary" onclick="alert('Registration details for '+selectedEvent+'\\nName: '+(document.getElementById('fullName').value || 'Guest'))">View My Registration</button>
        <button class="secondary" onclick="showScreen('home')">Back to Home</button>
      </div>
      <div class="cityline">⌂ ♜ ⌂ ♜ ⌂</div>
    </div>
  </section>
</main>

<script>
  let selectedEvent = "Tech Talk 2026";
  let selectedDate = "Dec 20, 2026";

  function showScreen(id) {
    document.querySelectorAll('.phone').forEach(phone => phone.classList.add('hidden'));
    document.getElementById(id).classList.remove('hidden');
    // Keep the five-screen presentation visible on desktop; on mobile show the chosen screen.
    if (window.matchMedia('(max-width: 560px)').matches) {
      document.querySelectorAll('.phone').forEach(phone => {
        if (phone.id !== id) phone.classList.add('hidden');
      });
    } else {
      document.querySelectorAll('.phone').forEach(phone => phone.classList.remove('hidden'));
    }
  }

  function chooseEvent(card) {
    document.querySelectorAll('.event').forEach(item => item.classList.remove('selected'));
    card.classList.add('selected');
    selectedEvent = card.dataset.event;
    selectedDate = card.dataset.date;
    document.getElementById('eventSelect').value = selectedEvent;
  }

  document.getElementById('registrationForm').addEventListener('submit', function(e) {
    e.preventDefault();
    if (!this.reportValidity()) return;
    if (!document.getElementById('agree').checked) return;
    const name = document.getElementById('fullName').value.trim();
    const email = document.getElementById('email').value.trim();
    const phone = document.getElementById('phoneNumber').value.trim();
    const event = document.getElementById('eventSelect').value;
    const category = document.getElementById('category').value;
    selectedEvent = event;
    const chosen = document.querySelector('.event[data-event="'+event+'"]');
    if (chosen) selectedDate = chosen.dataset.date;
    document.getElementById('reviewName').textContent = name;
    document.getElementById('reviewEmail').textContent = email;
    document.getElementById('reviewPhone').textContent = phone;
    document.getElementById('reviewEvent').textContent = event;
    document.getElementById('reviewDate').textContent = selectedDate;
    document.getElementById('reviewCategory').textContent = category;
    document.getElementById('successEvent').textContent = event;
    showScreen('review');
  });

  // Initial desktop layout shows all five artboards; mobile starts at the home screen.
  if (window.matchMedia('(max-width: 560px)').matches) {
    document.querySelectorAll('.phone').forEach(phone => phone.classList.add('hidden'));
    document.getElementById('home').classList.remove('hidden');
  }
</script>
</body>
</html>

```


## OUTPUT:
![alt text](image.png)


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
