<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#102a43">
<title>SmartCity AI India</title>
<style>
:root{--navy:#102a43;--navy2:#173f5f;--green:#16865b;--saffron:#ff9933;--bg:#f4f7fa;--ink:#1d3040;--muted:#687d8d;--line:#e3ebf0;--white:#fff}
*{box-sizing:border-box}
body{margin:0;font-family:Inter,"Segoe UI",Arial,sans-serif;background:var(--bg);color:var(--ink)}
header{height:auto;min-height:76px;background:linear-gradient(110deg,#102a43,#174d68);color:#fff;padding:12px max(4%,calc((100% - 1250px)/2));display:flex;align-items:center;justify-content:space-between;gap:18px;flex-wrap:wrap;position:sticky;top:0;z-index:5;box-shadow:0 4px 18px #102a4322}
.brand{display:flex;align-items:center;gap:11px}
.flag{width:43px;height:29px;display:block;border:1px solid #ffffff80;border-radius:3px;box-shadow:0 2px 7px #0003}
.brand strong{font-size:18px;letter-spacing:.2px}
.brand small{display:block;color:#d3e4ec;font-size:11px;margin-top:3px}
.language-switch{display:flex;gap:4px;background:#ffffff18;padding:4px;border-radius:9px}
.language-switch button{border:1px solid #ffffff55;background:transparent;color:#fff;border-radius:6px;padding:6px 9px;font-weight:750;cursor:pointer}
.language-switch button.lang-active{background:#fff;color:#12334e}
nav{display:flex;gap:6px;flex-wrap:wrap}
nav button{border:0;background:transparent;color:#dce9ef;padding:10px 12px;border-radius:9px;cursor:pointer;font-weight:650;font-size:13px}
nav button.active,nav button:hover{background:#ffffff20;color:#fff}
.nav-profile{border:1px solid #ffffff70!important}
main{max-width:1250px;margin:0 auto;padding:28px 22px 55px}
.page{display:none;animation:fade .22s ease}
.page.active{display:block}
@keyframes fade{from{opacity:.4;transform:translateY(5px)}to{opacity:1;transform:none}}
.hero{background:linear-gradient(120deg,#e7f1f6,#fff4e8);border:1px solid #e2eaf0;border-radius:22px;padding:35px;display:grid;grid-template-columns:1.45fr .8fr;gap:24px;align-items:center;overflow:hidden}
.eyebrow{color:var(--green);font-size:11px;font-weight:850;letter-spacing:1.4px;text-transform:uppercase}
.hero h1{font-size:clamp(30px,4vw,48px);line-height:1.08;color:var(--navy);margin:12px 0}
.hero p{color:var(--muted);line-height:1.7;max-width:700px}
.hero-art{background:linear-gradient(145deg,#12334e,#17634f);border-radius:18px;color:white;padding:25px;min-height:185px;display:flex;flex-direction:column;justify-content:space-between}
.hero-art .big{font-size:42px}
.hero-art b{font-size:19px}
.hero-art small{color:#d5e6e9;line-height:1.5}
.actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:20px}
.btn{border:0;border-radius:10px;padding:12px 17px;background:var(--green);color:white;font-weight:750;cursor:pointer}
.btn:hover{filter:brightness(.94)}
.btn.dark{background:var(--navy2)}
.btn.soft{background:#e9f2f6;color:var(--navy)}
.btn.danger{background:#a53b37}
.section-head{display:flex;justify-content:space-between;align-items:end;gap:15px;flex-wrap:wrap;margin:27px 0 14px}
.section-head h2{margin:0;color:var(--navy);font-size:22px}
.section-head p{margin:5px 0 0;color:var(--muted);font-size:13px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}
.card{background:#fff;border:1px solid var(--line);border-radius:16px;padding:19px;box-shadow:0 5px 20px #102a4308}
.stat{display:flex;gap:13px;align-items:center}
.stat-icon{width:42px;height:42px;border-radius:12px;background:#eaf3f7;display:grid;place-items:center;font-size:20px}
.stat span{font-size:12px;color:var(--muted)}
.stat b{display:block;font-size:26px;color:var(--navy);margin-top:3px}
.tiles{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}
.tile{cursor:pointer;transition:.18s}
.tile:hover{transform:translateY(-3px);box-shadow:0 10px 25px #102a4314}
.tile .tile-icon{font-size:25px}
.tile h3{color:var(--navy);margin:10px 0 5px}
.tile p{color:var(--muted);font-size:13px;line-height:1.5;margin:0}
.content{display:grid;grid-template-columns:1fr 1fr;gap:17px}
.card h3{color:var(--navy);margin:0 0 7px}
.hint,.note{font-size:12px;color:var(--muted);line-height:1.55}
label{display:block;font-size:13px;font-weight:700;color:#304b5d;margin:13px 0 6px}
input,select,textarea{width:100%;padding:12px 13px;border:1px solid #d6e1e8;border-radius:9px;font:inherit;background:#fff;color:var(--ink)}
textarea{min-height:105px;resize:vertical}
.row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
table{width:100%;border-collapse:collapse;font-size:13px;margin-top:12px}
th,td{text-align:left;padding:12px 9px;border-bottom:1px solid var(--line)}
th{color:var(--muted);font-weight:700}
.pill{font-size:11px;font-weight:750;border-radius:20px;padding:5px 8px;background:#fff0db;color:#89500b}
.pill.high{background:#fde8e7;color:#a62c25}
.pill.low{background:#e4f5ec;color:#176a48}
.empty{text-align:center;color:var(--muted);padding:25px}
.profile-strip{display:flex;align-items:center;justify-content:space-between;gap:14px;flex-wrap:wrap;background:#fff;border:1px solid var(--line);padding:15px 18px;border-radius:15px;margin-bottom:20px}
.who{display:flex;align-items:center;gap:11px}
.avatar{width:42px;height:42px;border-radius:50%;background:#e1f2e9;color:#176a48;display:grid;place-items:center;font-weight:850}
.who strong{color:var(--navy)}
.who small{display:block;color:var(--muted);margin-top:3px}
.callout{background:linear-gradient(115deg,#12334e,#17634f);color:#fff}
.callout h3{color:#fff}
.callout p{color:#d5e6e9;font-size:13px;line-height:1.6}
.callout strong{font-size:28px;color:#ffd19a}
.modal-bg{display:none;position:fixed;inset:0;background:#071a2bcc;z-index:20;align-items:center;justify-content:center;padding:18px}
.modal-bg.show{display:flex}
.modal{width:min(440px,100%);background:white;border-radius:18px;padding:24px;box-shadow:0 20px 70px #0004}
.modal h2{margin:0;color:var(--navy)}
.modal-top{display:flex;justify-content:space-between;align-items:center}
.x{border:0;background:#edf2f5;border-radius:50%;width:31px;height:31px;cursor:pointer;font-size:18px}
.toast{position:fixed;bottom:20px;left:50%;transform:translate(-50%,20px);background:#102a43;color:white;padding:12px 18px;border-radius:10px;opacity:0;pointer-events:none;transition:.2s;z-index:30;font-size:13px;box-shadow:0 6px 25px #0003}
.toast.show{opacity:1;transform:translate(-50%,0)}
footer{text-align:center;color:var(--muted);font-size:12px;padding:20px}
@media(max-width:850px){.hero{grid-template-columns:1fr}.stats{grid-template-columns:1fr 1fr}.tiles{grid-template-columns:1fr 1fr}.content{grid-template-columns:1fr}}
@media(max-width:520px){header{position:static;padding:13px 16px}.language-switch{margin-left:auto}nav{width:100%;overflow-x:auto;flex-wrap:nowrap}nav button{white-space:nowrap}.hero{padding:24px}.stats,.tiles,.row{grid-template-columns:1fr}main{padding:20px 14px 40px}.stat b{font-size:23px}}
</style>
</head>
<body>
<header>
 <div class="brand">
  <svg class="flag" viewBox="0 0 90 60" role="img" aria-label="Indian national flag">
   <rect width="90" height="20" fill="#FF9933"/>
   <rect y="20" width="90" height="20" fill="#fff"/>
   <rect y="40" width="90" height="20" fill="#138808"/>
   <circle cx="45" cy="30" r="7.2" fill="none" stroke="#000080" stroke-width="1.4"/>
   <circle cx="45" cy="30" r="1.2" fill="#000080"/>
   <g stroke="#000080" stroke-width=".7">
    <line x1="45" y1="30" x2="51.50" y2="30.00"/>
    <line x1="45" y1="30" x2="51.28" y2="31.68"/>
    <line x1="45" y1="30" x2="50.63" y2="33.25"/>
    <line x1="45" y1="30" x2="49.60" y2="34.60"/>
    <line x1="45" y1="30" x2="48.25" y2="35.63"/>
    <line x1="45" y1="30" x2="46.68" y2="36.28"/>
    <line x1="45" y1="30" x2="45.00" y2="36.50"/>
    <line x1="45" y1="30" x2="43.32" y2="36.28"/>
    <line x1="45" y1="30" x2="41.75" y2="35.63"/>
    <line x1="45" y1="30" x2="40.40" y2="34.60"/>
    <line x1="45" y1="30" x2="39.37" y2="33.25"/>
    <line x1="45" y1="30" x2="38.72" y2="31.68"/>
    <line x1="45" y1="30" x2="38.50" y2="30.00"/>
    <line x1="45" y1="30" x2="38.72" y2="28.32"/>
    <line x1="45" y1="30" x2="39.37" y2="26.75"/>
    <line x1="45" y1="30" x2="40.40" y2="25.40"/>
    <line x1="45" y1="30" x2="41.75" y2="24.37"/>
    <line x1="45" y1="30" x2="43.32" y2="23.72"/>
    <line x1="45" y1="30" x2="45.00" y2="23.50"/>
    <line x1="45" y1="30" x2="46.68" y2="23.72"/>
    <line x1="45" y1="30" x2="48.25" y2="24.37"/>
    <line x1="45" y1="30" x2="49.60" y2="25.40"/>
    <line x1="45" y1="30" x2="50.63" y2="26.75"/>
    <line x1="45" y1="30" x2="51.28" y2="28.32"/>
   </g>
  </svg>
  <div><strong>SmartCity AI India</strong><small>Citizen-powered • India-focused</small></div>
 </div>
 <div class="language-switch" aria-label="Language selector">
  <button type="button" id="langEn" class="lang-active">EN</button>
  <button type="button" id="langHi">हिंदी</button>
 </div>
 <nav aria-label="Main navigation">
  <button class="active" data-page="home">Home</button>
  <button data-page="dashboard">Dashboard</button>
  <button data-page="report">Report Issue</button>
  <button data-page="tracking">My Reports</button>
  <button data-page="about">About</button>
  <button class="nav-profile" id="navProfile">Citizen Sign In</button>
 </nav>
</header>

<main>
 <section class="page active" id="page-home">
  <div class="hero">
   <div>
    <div class="eyebrow">A smarter India starts locally</div>
    <h1>Small reports.<br>Big city improvements.</h1>
    <p>One simple place to highlight everyday civic problems in your neighbourhood. Report road damage, waste, waterlogging and more — then keep track of the reports saved in your citizen portal.</p>
    <div class="actions">
     <button class="btn" data-go="report">Report a problem</button>
     <button class="btn dark" data-go="dashboard">Explore dashboard</button>
    </div>
   </div>
   <div class="hero-art">
    <div class="big">🇮🇳</div>
    <div><b>Better neighbourhoods, together.</b><br><small>Designed as a student prototype for citizen participation and smarter urban management.</small></div>
   </div>
  </div>
  <div class="section-head"><div><h2>What would you like to do?</h2><p>Choose a section to get started.</p></div></div>
  <div class="tiles">
   <div class="card tile" data-go="report"><div class="tile-icon">📝</div><h3>Report an issue</h3><p>Tell us about a civic problem in your city or town.</p></div>
   <div class="card tile" data-go="tracking"><div class="tile-icon">📍</div><h3>Track my reports</h3><p>Review the reports saved in this browser.</p></div>
   <div class="card tile" data-go="dashboard"><div class="tile-icon">📊</div><h3>View dashboard</h3><p>See your report totals and issue categories.</p></div>
  </div>
  <div class="section-head"><div><h2>How it works</h2><p>Three simple steps in this prototype.</p></div></div>
  <div class="tiles">
   <div class="card"><div class="tile-icon">01</div><h3>Choose your location</h3><p>Select your State or Union Territory and enter your city.</p></div>
   <div class="card"><div class="tile-icon">02</div><h3>Describe the problem</h3><p>Pick an issue category and explain what needs attention.</p></div>
   <div class="card"><div class="tile-icon">03</div><h3>See your report</h3><p>Find your report in My Reports with a demo priority label.</p></div>
  </div>
 </section>

 <section class="page" id="page-dashboard">
  <div class="section-head">
   <div><div class="eyebrow">Your citizen activity</div><h2>Dashboard</h2><p>A quick summary of reports saved on this device.</p></div>
   <button class="btn" data-go="report">＋ New report</button>
  </div>
  <div class="profile-strip">
   <div class="who"><div class="avatar" id="avatar">?</div><div><strong id="welcome">Welcome, citizen</strong><small id="profileCaption">Create a local demo profile to personalise your portal.</small></div></div>
   <button class="btn soft" id="profileAction">Create profile</button>
  </div>
  <div class="stats">
   <div class="card stat"><div class="stat-icon">📋</div><div><span>Total reports</span><b id="total">0</b></div></div>
   <div class="card stat"><div class="stat-icon">🚨</div><div><span>High priority</span><b id="high">0</b></div></div>
   <div class="card stat"><div class="stat-icon">🔄</div><div><span>In progress</span><b id="progress">0</b></div></div>
   <div class="card stat"><div class="stat-icon">🏅</div><div><span>Impact points</span><b id="points">0</b></div></div>
  </div>
  <div class="content" style="margin-top:17px">
   <div class="card"><h3>India Civic Pulse</h3><p class="hint">Issue categories in your saved reports.</p><div id="pulse" class="hint">No reports yet. Submit your first report to begin.</div></div>
   <div class="card callout"><h3>Your voice matters</h3><strong id="impactNumber">0</strong><p>Citizen impact points earned in this demo. You receive 10 points for each report submitted.</p><button class="btn soft" data-go="report">Make a report</button></div>
  </div>
 </section>

 <section class="page" id="page-report">
  <div class="section-head"><div><div class="eyebrow">Help improve your neighbourhood</div><h2>Report a civic issue</h2><p>Give a clear description and a general public location.</p></div></div>
  <div class="content">
   <div class="card">
    <form id="reportForm">
     <div class="row">
      <div>
       <label for="state">State / Union Territory</label>
       <select id="state" required>
        <option value="">Select state / UT</option>
        <option>Andhra Pradesh</option><option>Arunachal Pradesh</option><option>Assam</option><option>Bihar</option><option>Chhattisgarh</option><option>Goa</option><option>Gujarat</option><option>Haryana</option><option>Himachal Pradesh</option><option>Jharkhand</option><option>Karnataka</option><option>Kerala</option><option>Madhya Pradesh</option><option>Maharashtra</option><option>Manipur</option><option>Meghalaya</option><option>Mizoram</option><option>Nagaland</option><option>Odisha</option><option>Punjab</option><option>Rajasthan</option><option>Sikkim</option><option>Tamil Nadu</option><option>Telangana</option><option>Tripura</option><option>Uttar Pradesh</option><option>Uttarakhand</option><option>West Bengal</option><option>Andaman and Nicobar Islands</option><option>Chandigarh</option><option>Dadra and Nagar Haveli and Daman and Diu</option><option>Delhi</option><option>Jammu and Kashmir</option><option>Ladakh</option><option>Lakshadweep</option><option>Puducherry</option>
       </select>
      </div>
      <div><label for="city">City / Town</label><input id="city" maxlength="50" placeholder="e.g. Bhopal, Gwalior, Indore" required></div>
     </div>
     <label for="category">Issue category</label>
     <select id="category" required>
      <option value="">Select an issue</option>
      <option>Garbage and waste</option><option>Road damage / pothole</option><option>Waterlogging / drainage</option><option>Streetlight problem</option><option>Water supply</option><option>Air or noise pollution</option><option>Public transport / traffic</option><option>Other civic issue</option>
     </select>
     <label for="description">Describe the issue</label>
     <textarea id="description" maxlength="500" placeholder="What is happening? Mention a nearby public landmark, not your home address." required></textarea>
     <button class="btn" type="submit">Submit report</button>
    </form>
    <p class="note">Demo notice: this prototype saves reports in this browser only. It does not contact a municipal corporation or government department. Do not enter personal information.</p>
   </div>
   <div class="card">
    <h3>Reporting tips</h3><p class="hint">A useful report is short, clear and specific.</p>
    <div class="tiles" style="grid-template-columns:1fr">
     <div><b>📌 General location</b><p class="hint">Use a public landmark or road name. Never share your home address.</p></div>
     <div><b>🧾 Clear description</b><p class="hint">Explain what the problem is and how it affects the area.</p></div>
     <div><b>⚠️ Priority labels</b><p class="hint">The demo uses simple keyword rules. It is not an official assessment.</p></div>
    </div>
   </div>
  </div>
 </section>

 <section class="page" id="page-tracking">
  <div class="section-head"><div><div class="eyebrow">Your submissions</div><h2>My Reports</h2><p>Review the civic reports stored in this browser.</p></div><button class="btn" data-go="report">＋ New report</button></div>
  <div class="card">
   <div style="display:flex;justify-content:space-between;gap:12px;align-items:center;flex-wrap:wrap">
    <div><h3>Report history</h3><p class="hint">Newest reports appear first.</p></div>
    <button class="btn soft" id="clearReports">Clear demo reports</button>
   </div>
   <div style="overflow-x:auto">
    <table><thead><tr><th>Report ID</th><th>Location</th><th>Issue</th><th>Priority</th><th>Status</th><th>Date</th></tr></thead><tbody id="reportRows"><tr><td colspan="6" class="empty">No reports yet.</td></tr></tbody></table>
   </div>
  </div>
 </section>

 <section class="page" id="page-about">
  <div class="section-head"><div><div class="eyebrow">About the project</div><h2>Smarter urban management for India</h2><p>A student-built concept exploring how technology can support citizen participation.</p></div></div>
  <div class="content">
   <div class="card">
    <h3>The challenge</h3><p class="hint">Cities face many everyday civic challenges: waste collection, damaged roads, waterlogging, streetlight faults, pollution and traffic congestion. It can be difficult to organise observations and understand which issues need attention first.</p>
    <h3 style="margin-top:22px">The idea</h3><p class="hint">SmartCity AI India presents a simple citizen portal to record local issues, organise them by category and display a basic priority label in a dashboard.</p>
   </div>
   <div class="card">
    <h3>Current prototype features</h3><p class="hint">• Citizen profile stored locally<br>• State and city based reporting<br>• Basic rule-based priority labels<br>• Personal report history<br>• Simple dashboard and impact points<br>• Responsive desktop and mobile layout</p>
    <h3 style="margin-top:22px">Future development</h3><p class="hint">A production version would need secure accounts, a shared database, verified location services, privacy protections and an official workflow with participating civic authorities.</p>
   </div>
  </div>
  <div class="card" style="margin-top:17px"><h3>Important transparency note</h3><p class="hint">This is an independent educational prototype. It is not an official Government of India, Smart Cities Mission or municipal corporation website. The sign-in is a local demo profile, not a secure account. Reports are not submitted to public authorities.</p></div>
 </section>
 <footer>SmartCity AI India · A student project prototype · 🇮🇳</footer>
</main>

<div class="modal-bg" id="profileModal">
 <div class="modal">
  <div class="modal-top"><h2 id="modalTitle">Citizen profile</h2><button class="x" id="closeModal" aria-label="Close">×</button></div>
  <p class="hint">Use a display name and city to personalise this browser. No password or email is collected.</p>
  <form id="profileForm">
   <label for="displayName">Display name</label><input id="displayName" maxlength="30" placeholder="e.g. City Champion" required>
   <label for="profileCity">City</label><input id="profileCity" maxlength="50" placeholder="e.g. Bhopal" required>
   <div class="actions"><button class="btn" type="submit">Save profile</button><button class="btn soft" type="button" id="cancelModal">Cancel</button></div>
  </form>
  <p class="note">This is not a secure online login. The profile is saved only in this browser on this device.</p>
 </div>
</div>
<div class="toast" id="toast"></div>

<script>
const hindi={
"Citizen-powered • India-focused":"नागरिकों की भागीदारी • भारत-केंद्रित",
"Home":"होम","Dashboard":"डैशबोर्ड","Report Issue":"समस्या दर्ज करें","My Reports":"मेरी रिपोर्ट","About":"परिचय","Citizen Sign In":"नागरिक प्रोफ़ाइल",
"A smarter India starts locally":"एक स्मार्ट भारत की शुरुआत अपने मोहल्ले से",
"Small reports.":"छोटी शिकायतें।","Big city improvements.":"शहर में बड़े सुधार।",
"One simple place to highlight everyday civic problems in your neighbourhood. Report road damage, waste, waterlogging and more — then keep track of the reports saved in your citizen portal.":"अपने इलाके की रोज़मर्रा की नागरिक समस्याएँ यहाँ दर्ज करें। सड़क की खराबी, कचरा, जलभराव और अन्य समस्याएँ बताएँ और अपनी रिपोर्ट का रिकॉर्ड देखें।",
"Report a problem":"समस्या दर्ज करें","Explore dashboard":"डैशबोर्ड देखें","Better neighbourhoods, together.":"मिलकर बेहतर मोहल्ले बनाएँ।",
"Designed as a student prototype for citizen participation and smarter urban management.":"नागरिक भागीदारी और बेहतर शहरी प्रबंधन के लिए बनाया गया छात्र प्रोटोटाइप।",
"What would you like to do?":"आप क्या करना चाहेंगे?","Choose a section to get started.":"शुरू करने के लिए एक विकल्प चुनें।",
"Report an issue":"समस्या की रिपोर्ट करें","Tell us about a civic problem in your city or town.":"अपने शहर या कस्बे की नागरिक समस्या बताएँ।",
"Track my reports":"मेरी रिपोर्ट देखें","Review the reports saved in this browser.":"इस ब्राउज़र में सेव की गई रिपोर्ट देखें।",
"View dashboard":"डैशबोर्ड देखें","See your report totals and issue categories.":"रिपोर्ट की कुल संख्या और समस्या की श्रेणियाँ देखें।",
"How it works":"यह कैसे काम करता है","Three simple steps in this prototype.":"इस प्रोटोटाइप में तीन आसान चरण।",
"Choose your location":"अपना स्थान चुनें","Select your State or Union Territory and enter your city.":"अपना राज्य या केंद्र शासित प्रदेश चुनें और शहर लिखें।",
"Describe the problem":"समस्या का विवरण दें","Pick an issue category and explain what needs attention.":"समस्या की श्रेणी चुनें और बताएँ कि किस पर ध्यान देना ज़रूरी है।",
"See your report":"अपनी रिपोर्ट देखें","Find your report in My Reports with a demo priority label.":"अपनी रिपोर्ट 'मेरी रिपोर्ट' में प्राथमिकता के साथ देखें।",
"Your citizen activity":"आपकी नागरिक गतिविधि","A quick summary of reports saved on this device.":"इस डिवाइस में सेव रिपोर्ट का संक्षिप्त विवरण।","＋ New report":"＋ नई रिपोर्ट",
"Welcome, citizen":"स्वागत है, नागरिक","Create a local demo profile to personalise your portal.":"अपने पोर्टल को व्यक्तिगत बनाने के लिए प्रोफ़ाइल बनाएँ।","Create profile":"प्रोफ़ाइल बनाएँ",
"Total reports":"कुल रिपोर्ट","High priority":"उच्च प्राथमिकता","In progress":"प्रगति पर","Impact points":"योगदान अंक",
"India Civic Pulse":"भारत नागरिक स्थिति","Issue categories in your saved reports.":"आपकी सेव रिपोर्ट में समस्या की श्रेणियाँ।","No reports yet. Submit your first report to begin.":"अभी कोई रिपोर्ट नहीं है। शुरू करने के लिए पहली रिपोर्ट दर्ज करें।",
"Your voice matters":"आपकी आवाज़ महत्वपूर्ण है","Citizen impact points earned in this demo. You receive 10 points for each report submitted.":"इस डेमो में मिले नागरिक योगदान अंक। हर रिपोर्ट पर आपको 10 अंक मिलते हैं।","Make a report":"रिपोर्ट दर्ज करें",
"Help improve your neighbourhood":"अपने मोहल्ले को बेहतर बनाने में मदद करें","Report a civic issue":"नागरिक समस्या दर्ज करें","Give a clear description and a general public location.":"समस्या का स्पष्ट विवरण और सार्वजनिक स्थान बताएँ।",
"State / Union Territory":"राज्य / केंद्र शासित प्रदेश","Select state / UT":"राज्य / केंद्र शासित प्रदेश चुनें","City / Town":"शहर / कस्बा","e.g. Bhopal, Gwalior, Indore":"जैसे भोपाल, ग्वालियर, इंदौर",
"Issue category":"समस्या की श्रेणी","Select an issue":"समस्या चुनें","Garbage and waste":"कचरा और अपशिष्ट","Road damage / pothole":"सड़क की खराबी / गड्ढा","Waterlogging / drainage":"जलभराव / जल निकासी","Streetlight problem":"स्ट्रीट लाइट की समस्या","Water supply":"जल आपूर्ति","Air or noise pollution":"वायु या ध्वनि प्रदूषण","Public transport / traffic":"सार्वजनिक परिवहन / यातायात","Other civic issue":"अन्य नागरिक समस्या",
"Describe the issue":"समस्या का विवरण लिखें","What is happening? Mention a nearby public landmark, not your home address.":"क्या समस्या है? पास के किसी सार्वजनिक स्थान का नाम बताएँ, घर का पता नहीं।","Submit report":"रिपोर्ट जमा करें",
"Demo notice: this prototype saves reports in this browser only. It does not contact a municipal corporation or government department. Do not enter personal information.":"डेमो सूचना: यह प्रोटोटाइप रिपोर्ट केवल इसी ब्राउज़र में सेव करता है। यह नगर निगम या सरकारी विभाग को रिपोर्ट नहीं भेजता। निजी जानकारी न भरें।",
"Reporting tips":"रिपोर्ट दर्ज करने के सुझाव","A useful report is short, clear and specific.":"अच्छी रिपोर्ट छोटी, स्पष्ट और सटीक होती है।",
"📌 General location":"📌 सामान्य स्थान","Use a public landmark or road name. Never share your home address.":"किसी सार्वजनिक स्थान या सड़क का नाम लिखें। घर का पता साझा न करें।",
"🧾 Clear description":"🧾 स्पष्ट विवरण","Explain what the problem is and how it affects the area.":"समस्या क्या है और इससे इलाके पर क्या असर पड़ता है, बताएँ।",
"⚠️ Priority labels":"⚠️ प्राथमिकता","The demo uses simple keyword rules. It is not an official assessment.":"डेमो सरल शब्द-आधारित नियमों का उपयोग करता है। यह आधिकारिक मूल्यांकन नहीं है।",
"Your submissions":"आपकी रिपोर्टें","Review the civic reports stored in this browser.":"इस ब्राउज़र में सेव नागरिक रिपोर्ट देखें।",
"Report history":"रिपोर्ट का इतिहास","Newest reports appear first.":"नई रिपोर्ट सबसे ऊपर दिखाई देती हैं।","Clear demo reports":"डेमो रिपोर्ट हटाएँ",
"Report ID":"रिपोर्ट आईडी","Location":"स्थान","Issue":"समस्या","Priority":"प्राथमिकता","Status":"स्थिति","Date":"तारीख",
"About the project":"प्रोजेक्ट के बारे में","Smarter urban management for India":"भारत के लिए बेहतर शहरी प्रबंधन","A student-built concept exploring how technology can support citizen participation.":"नागरिक भागीदारी में तकनीक की भूमिका समझने के लिए बनाया गया छात्र प्रोजेक्ट।",
"The challenge":"चुनौती","Cities face many everyday civic challenges: waste collection, damaged roads, waterlogging, streetlight faults, pollution and traffic congestion. It can be difficult to organise observations and understand which issues need attention first.":"शहरों में कचरा प्रबंधन, खराब सड़कें, जलभराव, स्ट्रीट लाइट की खराबी, प्रदूषण और ट्रैफिक जैसी समस्याएँ होती हैं। इन समस्याओं को व्यवस्थित करना और प्राथमिकता तय करना कठिन हो सकता है।",
"The idea":"विचार","SmartCity AI India presents a simple citizen portal to record local issues, organise them by category and display a basic priority label in a dashboard.":"SmartCity AI India एक नागरिक पोर्टल है जहाँ स्थानीय समस्याएँ दर्ज की जा सकती हैं, श्रेणी के अनुसार व्यवस्थित की जा सकती हैं और डैशबोर्ड पर प्राथमिकता देखी जा सकती है।",
"Current prototype features":"वर्तमान प्रोटोटाइप की सुविधाएँ","• Citizen profile stored locally<br>• State and city based reporting<br>• Basic rule-based priority labels<br>• Personal report history<br>• Simple dashboard and impact points<br>• Responsive desktop and mobile layout":"• नागरिक प्रोफ़ाइल इसी डिवाइस में सेव<br>• राज्य और शहर के आधार पर रिपोर्ट<br>• नियम-आधारित प्राथमिकता<br>• व्यक्तिगत रिपोर्ट इतिहास<br>• डैशबोर्ड और योगदान अंक<br>• मोबाइल और कंप्यूटर के अनुकूल डिज़ाइन",
"Future development":"भविष्य में विकास","A production version would need secure accounts, a shared database, verified location services, privacy protections and an official workflow with participating civic authorities.":"वास्तविक संस्करण के लिए सुरक्षित खाते, साझा डेटाबेस, सत्यापित स्थान सेवाएँ, गोपनीयता सुरक्षा और संबंधित नागरिक विभागों की आधिकारिक प्रक्रिया आवश्यक होगी।",
"Important transparency note":"महत्वपूर्ण सूचना","This is an independent educational prototype. It is not an official Government of India, Smart Cities Mission or municipal corporation website. The sign-in is a local demo profile, not a secure account. Reports are not submitted to public authorities.":"यह एक स्वतंत्र शैक्षणिक प्रोटोटाइप है। यह भारत सरकार, स्मार्ट सिटीज़ मिशन या किसी नगर निगम की आधिकारिक वेबसाइट नहीं है। साइन-इन केवल स्थानीय डेमो प्रोफ़ाइल है, सुरक्षित खाता नहीं। रिपोर्ट सरकारी विभागों को नहीं भेजी जाती।",
"A student project prototype":"छात्र प्रोजेक्ट प्रोटोटाइप","Citizen profile":"नागरिक प्रोफ़ाइल","Use a display name and city to personalise this browser. No password or email is collected.":"इस ब्राउज़र को व्यक्तिगत बनाने के लिए नाम और शहर लिखें। पासवर्ड या ईमेल नहीं लिया जाता।",
"Display name":"दिखाने वाला नाम","e.g. City Champion":"जैसे सिटी चैंपियन","City":"शहर","e.g. Bhopal":"जैसे भोपाल","Save profile":"प्रोफ़ाइल सेव करें","Cancel":"रद्द करें",
"This is not a secure online login. The profile is saved only in this browser on this device.":"यह सुरक्षित ऑनलाइन लॉगिन नहीं है। प्रोफ़ाइल केवल इसी डिवाइस के इस ब्राउज़र में सेव होती है।",
"Edit profile":"प्रोफ़ाइल बदलें","Create citizen profile":"नागरिक प्रोफ़ाइल बनाएँ","Edit citizen profile":"नागरिक प्रोफ़ाइल संपादित करें"
};

let currentLanguage='en';

function setLanguage(lang){
 currentLanguage=lang;
 document.documentElement.lang=lang==='hi'?'hi':'en';
 document.querySelectorAll('#langEn,#langHi').forEach(b=>b.classList.toggle('lang-active',(lang==='en'&&b.id==='langEn')||(lang==='hi'&&b.id==='langHi')));
 document.querySelectorAll('option').forEach(opt=>{
  if(!opt.dataset.englishValue)opt.dataset.englishValue=opt.value;
  opt.value=opt.dataset.englishValue;
 });
 const walker=document.createTreeWalker(document.body,NodeFilter.SHOW_TEXT);
 let node;
 while(node=walker.nextNode()){
  if(!node.parentElement.closest('script,style')){
   if(!node.__englishText)node.__englishText=node.nodeValue;
   const original=node.__englishText;
   const trimmed=original.trim();
   if(lang==='hi'&&hindi[trimmed])node.nodeValue=original.replace(trimmed,hindi[trimmed]);
   else node.nodeValue=original;
  }
 }
 document.querySelectorAll('[placeholder]').forEach(el=>{
  if(!el.dataset.englishPlaceholder)el.dataset.englishPlaceholder=el.getAttribute('placeholder');
  el.setAttribute('placeholder',lang==='hi'?(hindi[el.dataset.englishPlaceholder]||el.dataset.englishPlaceholder):el.dataset.englishPlaceholder);
 });
 document.querySelectorAll('button[data-page]').forEach(b=>{});
 $('toast').textContent='';
}

document.addEventListener('DOMContentLoaded',()=>{
 document.getElementById('langEn').addEventListener('click',()=>setLanguage('en'));
 document.getElementById('langHi').addEventListener('click',()=>setLanguage('hi'));
});

const REPORT_KEY='sciIndiaReportsV3',PROFILE_KEY='sciIndiaProfileV3';
const $=id=>document.getElementById(id);
let toastTimer;

function toast(msg){
 $('toast').textContent=(currentLanguage==='hi'?({
  'Please complete both fields.':'कृपया दोनों फ़ील्ड भरें।',
  'Your demo profile has been saved.':'आपकी डेमो प्रोफ़ाइल सेव हो गई है।',
  'Please complete the required fields.':'कृपया आवश्यक फ़ील्ड भरें।',
  'Report saved in this browser.':'रिपोर्ट इस ब्राउज़र में सेव हो गई।',
  'Demo reports cleared.':'डेमो रिपोर्ट हटा दी गईं।'
 }[msg]||msg):msg);
 $('toast').classList.add('show');
 clearTimeout(toastTimer);
 toastTimer=setTimeout(()=>$('toast').classList.remove('show'),2400);
}

function reports(){
 try{return JSON.parse(localStorage.getItem(REPORT_KEY)||'[]')}
 catch(e){return []}
}

function profile(){
 try{return JSON.parse(localStorage.getItem(PROFILE_KEY)||'null')}
 catch(e){return null}
}

function safe(s){
 return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}

function go(page){
 document.querySelectorAll('.page').forEach(p=>p.classList.toggle('active',p.id==='page-'+page));
 document.querySelectorAll('nav [data-page]').forEach(b=>b.classList.toggle('active',b.dataset.page===page));
 history.replaceState(null,'','#'+page);
 window.scrollTo({top:0,behavior:'smooth'});
 if(page==='dashboard'||page==='tracking')render();
}

document.querySelectorAll('[data-page]').forEach(b=>b.addEventListener('click',()=>go(b.dataset.page)));
document.querySelectorAll('[data-go]').forEach(b=>b.addEventListener('click',()=>go(b.dataset.go)));

function priority(cat,desc){
 const t=(cat+' '+desc).toLowerCase();
 if(/waterlogging|drain|open manhole|accident|severe|overflow/.test(t))return'High';
 if(/garbage|waste|road|streetlight|water|pollution|traffic/.test(t))return'Medium';
 return'Low';
}

function updateProfile(){
 const p=profile();
 if(p){
  $('welcome').textContent='Namaste, '+p.name+'!';
  $('profileCaption').textContent='Citizen profile · '+p.city;
  $('avatar').textContent=p.name.charAt(0).toUpperCase();
  $('profileAction').textContent='Edit profile';
  $('navProfile').textContent=p.name;
 }else{
  $('welcome').textContent='Welcome, citizen';
  $('profileCaption').textContent='Create a local demo profile to personalise your portal.';
  $('avatar').textContent='?';
  $('profileAction').textContent='Create profile';
  $('navProfile').textContent='Citizen Sign In';
 }
}

function render(){
 const a=reports();
 $('total').textContent=a.length;
 $('high').textContent=a.filter(x=>x.priority==='High').length;
 $('progress').textContent=a.filter(x=>x.status==='In progress').length;
 $('points').textContent=a.length*10;
 $('impactNumber').textContent=a.length*10+' points';
 let counts={};
 a.forEach(x=>counts[x.category]=(counts[x.category]||0)+1);
 $('pulse').innerHTML=Object.keys(counts).length
  ?Object.entries(counts).sort((x,y)=>y[1]-x[1]).map(([k,v])=>`<div style="display:flex;justify-content:space-between;border-bottom:1px solid #e3ebf0;padding:9px 0"><span>${safe(k)}</span><b>${v}</b></div>`).join('')
  :'No reports yet. Submit your first report to begin.';
 $('reportRows').innerHTML=a.length
  ?a.slice().reverse().map(x=>`<tr><td>${safe(x.id)}</td><td>${safe(x.city)}, ${safe(x.state)}</td><td>${safe(x.category)}</td><td><span class="pill ${x.priority.toLowerCase()}">${x.priority}</span></td><td>${safe(x.status)}</td><td>${safe(x.date)}</td></tr>`).join('')
  :'<tr><td colspan="6" class="empty">No reports yet. Use Report Issue to add one.</td></tr>';
}

function openModal(){
 const p=profile();
 $('displayName').value=p?.name||'';
 $('profileCity').value=p?.city||'';
 $('modalTitle').textContent=p?'Edit citizen profile':'Create citizen profile';
 $('profileModal').classList.add('show');
}

function closeModal(){
 $('profileModal').classList.remove('show');
}

$('navProfile').addEventListener('click',openModal);
$('profileAction').addEventListener('click',openModal);
$('closeModal').addEventListener('click',closeModal);
$('cancelModal').addEventListener('click',closeModal);
$('profileModal').addEventListener('click',e=>{
 if(e.target===$('profileModal'))closeModal();
});

$('profileForm').addEventListener('submit',e=>{
 e.preventDefault();
 const name=$('displayName').value.trim();
 const city=$('profileCity').value.trim();
 if(!name||!city){toast('Please complete both fields.');return}
 localStorage.setItem(PROFILE_KEY,JSON.stringify({name,city}));
 closeModal();
 updateProfile();
 toast('Your demo profile has been saved.');
});

$('reportForm').addEventListener('submit',e=>{
 e.preventDefault();
 const city=$('city').value.trim();
 const description=$('description').value.trim();
 if(!city||!description){toast('Please complete the required fields.');return}
 const a=reports();
 const id='SCI-'+String(Date.now()).slice(-7);
 a.push({
  id,
  state:$('state').value,
  city,
  category:$('category').value,
  description,
  priority:priority($('category').value,description),
  status:'In progress',
  date:new Date().toLocaleDateString('en-IN')
 });
 localStorage.setItem(REPORT_KEY,JSON.stringify(a));
 e.target.reset();
 render();
 go('tracking');
 toast('Report saved in this browser.');
});

$('clearReports').addEventListener('click',()=>{
 if(confirm('Delete all demo reports stored in this browser?')){
  localStorage.removeItem(REPORT_KEY);
  render();
  toast('Demo reports cleared.');
 }
});

function initialPage(){
 const p=location.hash.replace('#','');
 if(['home','dashboard','report','tracking','about'].includes(p))go(p);
 else go('home');
}

updateProfile();
render();
initialPage();

document.getElementById('langEn').addEventListener('click',()=>setLanguage('en'));
document.getElementById('langHi').addEventListener('click',()=>setLanguage('hi'));
</script>
</body>
</html>
