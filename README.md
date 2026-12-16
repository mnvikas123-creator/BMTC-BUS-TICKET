<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BMTC Smart Bus</title>
<style>
:root{--blue:#123c78;--blue2:#1769aa;--red:#e63946;--bg:#f3f6fb;--card:#fff;--text:#172235;--muted:#66758a;--line:#e3e9f1;--green:#159568;--shadow:0 8px 25px #16365b12}
body.dark{--bg:#101827;--card:#192538;--text:#edf3fb;--muted:#a8b5c8;--line:#2b3b52;--shadow:0 8px 25px #0003}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font-family:Arial,Helvetica,sans-serif;transition:.2s}button,input,select,textarea{font:inherit}button{cursor:pointer;border:0;border-radius:9px;padding:11px 15px;background:var(--blue2);color:white;font-weight:600}button:hover{filter:brightness(1.08)}.outline{background:transparent;color:var(--blue2);border:1px solid var(--blue2)}.danger{background:var(--red)}.success{background:var(--green)}
header{background:var(--card);border-bottom:1px solid var(--line);position:sticky;top:0;z-index:10}.top{max-width:1200px;margin:auto;padding:13px 20px;display:flex;align-items:center;justify-content:space-between;gap:15px}.brand{display:flex;align-items:center;gap:10px;font-weight:800;color:var(--blue);font-size:20px}.logo{background:var(--red);color:white;border-radius:10px;padding:9px;font-size:21px}.nav{display:flex;gap:5px;flex-wrap:wrap}.nav button{background:transparent;color:var(--muted);padding:9px 10px}.nav button.active,.nav button:hover{background:#eaf2fc;color:var(--blue)}body.dark .nav button.active,body.dark .nav button:hover{background:#263b58;color:#fff}.wrap{max-width:1200px;margin:24px auto;padding:0 20px}.hero{background:linear-gradient(120deg,#102f61,#1976b9);color:#fff;padding:34px;border-radius:18px;display:grid;grid-template-columns:1.5fr 1fr;gap:20px;align-items:center;box-shadow:var(--shadow)}.hero h1{font-size:clamp(27px,4vw,42px);margin:8px 0}.hero p{color:#dceaff;line-height:1.6}.hero-art{font-size:100px;text-align:center}.eyebrow{font-size:12px;letter-spacing:1.6px;text-transform:uppercase;color:#a9d4ff;font-weight:bold}.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin:18px 0}.stat,.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:18px;box-shadow:var(--shadow)}.stat small,.muted{color:var(--muted)}.stat strong{display:block;font-size:25px;margin:8px 0}.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px}.card h2,.card h3{margin:0 0 14px}.section-title{display:flex;justify-content:space-between;align-items:center;margin:24px 0 12px}.section-title h2{margin:0}.page{display:none}.page.active{display:block}.field{display:flex;flex-direction:column;gap:6px;margin:10px 0}.field label{font-size:13px;font-weight:700;color:var(--muted)}input,select,textarea{width:100%;padding:12px;border:1px solid var(--line);border-radius:9px;background:var(--bg);color:var(--text);outline:none}input:focus,select:focus,textarea:focus{border-color:var(--blue2)}.row{display:grid;grid-template-columns:1fr 1fr;gap:12px}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.pill{display:inline-block;background:#e8f7f0;color:#08764e;padding:5px 9px;border-radius:20px;font-size:12px;font-weight:bold}.pill.blue{background:#e9f2ff;color:#175a9a}.pill.orange{background:#fff2df;color:#9b5b00}body.dark .pill{background:#173f36;color:#8be0bd}body.dark .pill.blue{background:#203e60;color:#b9d8ff}body.dark .pill.orange{background:#4c3820;color:#ffd28d}
table{width:100%;border-collapse:collapse;font-size:14px}th,td{text-align:left;padding:12px 9px;border-bottom:1px solid var(--line)}th{color:var(--muted);font-size:12px;text-transform:uppercase}.table-wrap{overflow-x:auto}.map{height:300px;border-radius:12px;background:linear-gradient(135deg,#dbe9dd,#c8dfec);position:relative;overflow:hidden;color:#234}.map:before,.map:after{content:"";position:absolute;background:#fff9;height:16px;width:130%;top:45%;left:-10%;transform:rotate(-18deg);border:2px solid #c2cbd0}.map:after{top:20%;transform:rotate(35deg);height:12px}.road{position:absolute;background:#fff9;height:10px;width:120%;top:75%;left:-5%;transform:rotate(-5deg);border:1px solid #c2cbd0}.pin{position:absolute;z-index:2;background:#e63946;color:#fff;border-radius:20px;padding:7px 10px;font-size:12px;box-shadow:0 3px 8px #0003}.map-label{position:absolute;z-index:2;color:#365;font-size:12px;font-weight:bold}.notice{padding:12px;border-radius:10px;background:#fff6df;color:#815300;font-size:13px;line-height:1.5;margin-top:12px}body.dark .notice{background:#44371e;color:#ffdfa1}.empty{padding:20px;text-align:center;color:var(--muted)}.quick{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}.quick button{background:var(--card);border:1px solid var(--line);color:var(--text);padding:18px 8px}.quick span{display:block;font-size:24px;margin-bottom:8px}.result{border:1px solid var(--line);padding:13px;border-radius:10px;margin-top:10px}.result strong{font-size:16px}.result p{margin:6px 0;color:var(--muted);font-size:13px}.toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#152b45;color:#fff;padding:12px 18px;border-radius:10px;display:none;z-index:30;box-shadow:var(--shadow)}footer{text-align:center;color:var(--muted);padding:30px 10px;font-size:13px}
@media(max-width:800px){.top{align-items:flex-start;flex-direction:column}.nav{width:100%;overflow-x:auto;flex-wrap:nowrap}.nav button{white-space:nowrap}.hero{grid-template-columns:1fr}.hero-art{display:none}.stats{grid-template-columns:repeat(2,1fr)}.quick{grid-template-columns:repeat(2,1fr)}}@media(max-width:600px){.wrap{padding:0 12px;margin:15px auto}.grid,.row{grid-template-columns:1fr}.hero{padding:23px}.stat,.card{padding:14px}.stats{gap:9px}.stat strong{font-size:21px}.section-title{align-items:flex-start;gap:8px}.section-title h2{font-size:19px}}

.ticket-layout{display:grid;grid-template-columns:1.1fr .9fr;gap:16px}
.ticket-paper{background:#fff;color:#172235;border:1px dashed #9aa9ba;border-radius:15px;padding:20px;max-width:440px;margin:10px auto;box-shadow:0 8px 25px #16365b18}
.ticket-head{display:flex;justify-content:space-between;align-items:center;border-bottom:1px dashed #aab4c1;padding-bottom:12px}
.ticket-qr{display:block;width:190px;height:190px;object-fit:contain;margin:16px auto}
.ticket-id{font-family:monospace;font-size:18px;font-weight:800;letter-spacing:1px}
.role-tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px}
.role-tabs button{flex:1}
.camera-box{background:#101827;border-radius:12px;min-height:220px;display:grid;place-items:center;overflow:hidden;color:white}
.camera-box video{width:100%;max-height:320px;object-fit:cover}
.status-valid{color:#08764e;background:#e5f7ef;padding:10px;border-radius:9px}
.status-used{color:#8a5200;background:#fff2d9;padding:10px;border-radius:9px}
@media(max-width:750px){.ticket-layout{grid-template-columns:1fr}}

</style></head>
<body>
<header><div class="top"><div class="brand"><span class="logo">🚌</span><span>BMTC <span style="color:var(--red)">SMART</span></span></div><nav class="nav" id="nav"><button class="active" data-page="home">Home</button><button data-page="tracking">Track Bus</button><button data-page="routes">Routes</button><button data-page="timings">Timings</button><button data-page="fare">Fare</button><button data-page="passes">Bus Pass</button><button data-page="services">Services</button><button data-page="tickets">Book Ticket</button><button data-page="login">Login</button><button data-page="conductor">Conductor</button><button data-page="account">Account</button><button data-page="admin">Admin</button><button id="themeBtn">🌙</button></nav></div></header>
<main class="wrap">
<section class="page active" id="home"><div class="hero"><div><div class="eyebrow">Bengaluru Metropolitan Transport Corporation</div><h1>Your city. Your bus. Your journey.</h1><p>Plan journeys, explore routes and check bus information in one simple place. This is a student project demonstration with sample BMTC data.</p><div class="actions"><button onclick="showPage('routes')">Find a Bus →</button><button class="outline" onclick="showPage('tracking')">Track Bus</button></div></div><div class="hero-art">🚌</div></div>
<div class="stats"><div class="stat"><small>Sample routes</small><strong>06</strong><span class="pill blue">Demo data</span></div><div class="stat"><small>Sample buses</small><strong id="busCount">12</strong><span class="pill">Simulated</span></div><div class="stat"><small>Service area</small><strong>BLR</strong><small>Bengaluru</small></div><div class="stat"><small>Support</small><strong>24/7*</strong><small>*Demo information</small></div></div>
<div class="section-title"><h2>Quick services</h2></div><div class="quick"><button onclick="showPage('routes')"><span>🗺️</span>Find Routes</button><button onclick="showPage('tracking')"><span>📍</span>Track Bus</button><button onclick="showPage('fare')"><span>🎟️</span>Fare Calculator</button><button onclick="showPage('passes')"><span>🪪</span>Bus Pass</button></div>
<div class="section-title"><h2>Popular sample routes</h2><button class="outline" onclick="showPage('routes')">View all</button></div><div class="grid" id="popularRoutes"></div><div class="notice">Project disclaimer: Bus positions, routes, timings, fares and pass details shown here are illustrative sample data. This website is not connected to BMTC's official systems and does not provide real-time tracking or actual ticket booking.</div></section>
<section class="page" id="tracking"><div class="section-title"><h2>Live bus tracking</h2><span class="pill orange">Simulation</span></div><div class="grid"><div class="card"><h3>Find your bus</h3><div class="field"><label>Bus number</label><select id="trackBus"><option value="KIA-8">KIA-8</option><option value="500D">500D</option><option value="335E">335E</option><option value="201R">201R</option><option value="V-500">V-500</option></select></div><button onclick="trackSelected()">Track Bus</button><div id="trackInfo" class="result"><strong>KIA-8</strong><p>Airport service · Sample location: Hebbal</p><span class="pill">Estimated arrival: 8 min</span></div></div><div class="card"><h3>Map view</h3><div class="map"><span class="map-label" style="top:12%;left:12%">Hebbal</span><span class="map-label" style="top:65%;left:65%">Majestic</span><span class="map-label" style="top:34%;left:55%">City Centre</span><span class="pin" id="busPin" style="top:43%;left:35%">🚌 KIA-8</span><div class="road"></div></div><p class="muted" style="font-size:12px">Illustrative map only; not a GPS map.</p></div></div><div class="notice">Real GPS tracking requires an authorized BMTC data/API connection. The moving bus and ETA in this project are simulated.</div></section>
<section class="page" id="routes"><div class="section-title"><h2>Search bus routes</h2></div><div class="card"><div class="row"><div class="field"><label>From</label><input id="from" list="places" placeholder="e.g. Majestic"></div><div class="field"><label>To</label><input id="to" list="places" placeholder="e.g. Whitefield"></div></div><datalist id="places"><option>Majestic</option><option>Hebbal</option><option>Electronic City</option><option>Whitefield</option><option>Silk Board</option><option>Banashankari</option><option>Airport</option><option>Shivajinagar</option><option>KR Market</option></datalist><div class="actions"><button onclick="searchRoutes()">Search Routes</button><button class="outline" onclick="document.getElementById('from').value='';document.getElementById('to').value='';renderRoutes(routes)">Clear</button></div></div><div id="routeResults" class="grid" style="margin-top:16px"></div></section>
<section class="page" id="timings"><div class="section-title"><h2>Bus timings</h2></div><div class="card"><div class="row"><div class="field"><label>Choose route</label><select id="timeRoute"><option value="KIA-8">KIA-8</option><option value="500D">500D</option><option value="335E">335E</option><option value="201R">201R</option><option value="V-500">V-500</option><option value="G-4">G-4</option></select></div><div class="field"><label>Travel date</label><input type="date" id="travelDate"></div></div><button onclick="showTimings()">Check timings</button></div><div id="timingResults" class="card" style="margin-top:15px"><p class="muted">Choose a route to view sample timings.</p></div></section>
<section class="page" id="fare"><div class="section-title"><h2>Fare calculator</h2></div><div class="card"><p class="muted">Estimate a sample fare based on journey distance.</p><div class="row"><div class="field"><label>From</label><input id="fareFrom" placeholder="Starting stop"></div><div class="field"><label>To</label><input id="fareTo" placeholder="Destination"></div></div><div class="field"><label>Approximate distance (km)</label><input id="distance" type="number" min="1" max="100" placeholder="Enter distance"></div><div class="field"><label>Passenger type</label><select id="passenger"><option value="1">Adult</option><option value="0.5">Student (illustrative only)</option><option value="0.75">Senior citizen (illustrative only)</option></select></div><button onclick="calculateFare()">Calculate fare</button><div id="fareResult" class="result" style="display:none"></div><div class="notice">This is an illustrative fare formula for the project, not an official BMTC fare quotation.</div></div></section>
<section class="page" id="passes"><div class="section-title"><h2>Bus pass information</h2></div><div class="grid"><div class="card"><h3>🎓 Student pass</h3><p class="muted">For eligible students. Actual eligibility, documents, fees and application process must be checked with BMTC/authorized channels.</p><span class="pill blue">Student category</span></div><div class="card"><h3>👤 Regular pass</h3><p class="muted">General commuter pass information and renewal guidance.</p><span class="pill blue">General category</span></div><div class="card"><h3>📄 Documents checklist</h3><ul class="muted"><li>Valid identity proof</li><li>Recent photograph</li><li>Institution ID / bonafide certificate for student category</li><li>Any documents required by the official process</li></ul></div><div class="card"><h3>ℹ️ Application guidance</h3><p class="muted">Use official BMTC channels or authorized pass counters for applications, renewals and current charges.</p><button class="outline" onclick="toast('Please verify current pass details through official BMTC channels.')">Got it</button></div></div></section>
<section class="page" id="services"><div class="section-title"><h2>Passenger services</h2></div><div class="grid"><div class="card"><h3>🎟️ Demo ticket booking</h3><div class="field"><label>Route</label><select id="bookRoute"><option>KIA-8</option><option>500D</option><option>335E</option><option>201R</option><option>V-500</option></select></div><div class="field"><label>Passenger name</label><input id="bookName" placeholder="Your name"></div><div class="field"><label>Number of passengers</label><input id="bookQty" type="number" min="1" max="6" value="1"></div><button onclick="bookTicket()">Create demo booking</button><div id="bookingResult"></div><p class="muted">No real ticket is issued and no payment is collected.</p></div><div class="card"><h3>📝 Feedback / complaint</h3><div class="field"><label>Category</label><select id="complaintType"><option>Bus delay</option><option>Staff behaviour</option><option>Cleanliness</option><option>Route information</option><option>Other</option></select></div><div class="field"><label>Your message</label><textarea id="complaintText" rows="3" placeholder="Describe your feedback"></textarea></div><button onclick="submitComplaint()">Submit feedback</button><div id="complaintResult"></div></div><div class="card"><h3>🔎 Lost and found</h3><div class="field"><label>Item lost</label><input id="lostItem" placeholder="e.g. Wallet, bag"></div><div class="field"><label>Bus / route and details</label><textarea id="lostDetails" rows="3" placeholder="Route, approximate journey and contact details"></textarea></div><button onclick="submitLost()">Save report</button><div id="lostResult"></div><p class="muted">Demo report only; it is not sent to BMTC.</p></div><div class="card"><h3>📍 Nearby bus stops</h3><div class="field"><label>Search area / landmark</label><input id="stopSearch" placeholder="e.g. Majestic"></div><button onclick="searchStops()">Find sample stops</button><div id="stopResults"></div></div></div></section>

<section class="page" id="tickets">
 <div class="section-title"><h2>🎟️ Book your BMTC demo ticket</h2><span class="pill blue">Demo booking</span></div>
 <div class="ticket-layout">
  <div class="card">
   <h3>Journey details</h3>
   <div class="field"><label>Passenger name</label><input id="ticketName" placeholder="Enter passenger name"></div>
   <div class="row">
    <div class="field"><label>From</label><input id="ticketFrom" placeholder="e.g. Majestic"></div>
    <div class="field"><label>To</label><input id="ticketTo" placeholder="e.g. Hebbal"></div>
   </div>
   <div class="row">
    <div class="field"><label>Bus route</label><select id="ticketBus"><option>500D</option><option>335E</option><option>201R</option><option>KIA-8</option><option>V-500</option></select></div>
    <div class="field"><label>Travel date</label><input id="ticketDate" type="date"></div>
   </div>
   <div class="row">
    <div class="field"><label>Passengers</label><select id="ticketQty"><option value="1">1</option><option value="2">2</option><option value="3">3</option><option value="4">4</option><option value="5">5</option></select></div>
    <div class="field"><label>Passenger type</label><select id="ticketType"><option value="adult">Adult</option><option value="child">Child</option><option value="student">Student (demo)</option></select></div>
   </div>
   <div class="notice">This creates a sample ticket only. No payment is collected and it is not valid for travel on an actual BMTC bus.</div>
   <div class="actions"><button onclick="createQRBooking()">Generate QR Ticket</button></div>
   <div id="ticketMessage"></div>
  </div>
  <div class="card"><h3>My tickets</h3><p class="muted">Tickets created in this browser appear here.</p><div id="myTickets"><div class="empty">No tickets yet.</div></div></div>
 </div>
 <div id="ticketDisplay"></div>
</section>

<section class="page" id="login">
 <div class="section-title"><h2>🔐 Role-based login</h2><span class="pill blue">Passenger / Conductor</span></div>
 <div class="grid">
  <div class="card">
   <h3>Choose your account</h3>
   <div class="role-tabs"><button id="passengerTab" onclick="setLoginRole('passenger')">Passenger</button><button class="outline" id="conductorTab" onclick="setLoginRole('conductor')">Conductor</button></div>
   <div class="field"><label id="loginNameLabel">Passenger name</label><input id="loginName" placeholder="Enter your name"></div>
   <div class="field"><label>Mobile number / Staff ID</label><input id="loginId" placeholder="Enter mobile number or staff ID"></div>
   <div class="field"><label>Demo PIN</label><input id="loginPin" type="password" maxlength="6" placeholder="Enter any 4-digit demo PIN"></div>
   <button onclick="demoLogin()">Login</button>
   <div id="loginMessage"></div>
   <p class="muted" style="font-size:12px">Demo only: any non-empty name, ID and PIN will sign in. This is not secure authentication.</p>
  </div>
  <div class="card"><h3>Current session</h3><div id="sessionInfo">No one is logged in.</div><div class="actions"><button class="outline" onclick="demoLogout()">Logout</button></div>
   <div class="notice">Passenger accounts can create and view demo tickets. Conductor accounts can open the QR verification page and validate tickets.</div>
  </div>
 </div>
</section>

<section class="page" id="conductor">
 <div class="section-title"><h2>📷 Conductor ticket verification</h2><span class="pill orange">Demo scanner</span></div>
 <div class="grid">
  <div class="card">
   <h3>Scan passenger QR</h3>
   <p class="muted">Login using the Conductor role first. Allow camera access, or enter the ticket ID manually.</p>
   <div class="camera-box" id="cameraBox"><span>Camera preview will appear here</span></div>
   <div class="actions"><button onclick="startQRScanner()">Start camera scanner</button><button class="outline" onclick="stopQRScanner()">Stop camera</button></div>
   <div class="field"><label>Manual ticket ID</label><input id="manualTicketId" placeholder="Example: BMTC-123456"></div>
   <button onclick="verifyManualTicket()">Verify ticket</button>
   <div id="scanStatus"></div>
  </div>
  <div class="card">
   <h3>Verification result</h3><div id="verifyResult" class="empty">Scan a QR code or enter a ticket ID to check its status.</div>
   <h3 style="margin-top:20px">Verification history</h3><div id="verifyHistory">No tickets checked yet.</div>
  </div>
 </div>
</section>

<section class="page" id="account"><div class="section-title"><h2>User account</h2></div><div class="grid"><div class="card"><h3>Sign in / create demo profile</h3><div class="field"><label>Name</label><input id="profileName" placeholder="Enter your name"></div><div class="field"><label>Email</label><input id="profileEmail" type="email" placeholder="name@example.com"></div><div class="field"><label>Mobile number</label><input id="profilePhone" type="tel" placeholder="10-digit number"></div><button onclick="saveProfile()">Save profile</button><div id="profileResult"></div></div><div class="card"><h3>My profile</h3><div id="profileView" class="empty">No profile saved in this browser yet.</div><button class="outline" onclick="clearProfile()">Clear profile</button></div></div><div class="card" style="margin-top:16px"><h3>My demo activity</h3><div id="activity" class="empty">No activity yet.</div></div></section>
<section class="page" id="admin"><div class="section-title"><h2>Admin dashboard</h2><span class="pill orange">Demo mode</span></div><div class="stats"><div class="stat"><small>Sample buses</small><strong>12</strong></div><div class="stat"><small>Sample routes</small><strong>06</strong></div><div class="stat"><small>Feedback reports</small><strong id="complaintCount">0</strong></div><div class="stat"><small>Lost item reports</small><strong id="lostCount">0</strong></div></div><div class="grid"><div class="card"><h3>Add sample bus</h3><div class="field"><label>Bus number</label><input id="newBus" placeholder="e.g. 401K"></div><div class="field"><label>Route</label><input id="newBusRoute" placeholder="e.g. Majestic - Yelahanka"></div><button onclick="addBus()">Add bus</button><div id="adminBusList"></div></div><div class="card"><h3>Passenger reports</h3><div id="adminReports" class="empty">No reports submitted.</div></div></div><div class="notice">This admin area is only a front-end demonstration. It has no authentication, server, database or official BMTC access. Do not enter sensitive personal information.</div></section>
</main><footer>BMTC Smart Bus · Student project prototype · Sample data only · Not an official BMTC website</footer><div class="toast" id="toast"></div>
<script>
const routes=[
{bus:'KIA-8',from:'Majestic',to:'Airport',via:'Hebbal · Yelahanka',time:'Every 30 min',fare:90,distance:35},
{bus:'500D',from:'Hebbal',to:'Electronic City',via:'KR Puram · Marathahalli · Silk Board',time:'Every 15 min',fare:45,distance:28},
{bus:'335E',from:'Majestic',to:'Whitefield',via:'Shivajinagar · Marathahalli',time:'Every 20 min',fare:35,distance:24},
{bus:'201R',from:'Banashankari',to:'Hebbal',via:'KR Market · Majestic',time:'Every 25 min',fare:30,distance:21},
{bus:'V-500',from:'Banashankari',to:'Whitefield',via:'Silk Board · Marathahalli',time:'Every 18 min',fare:40,distance:26},
{bus:'G-4',from:'KR Market',to:'Airport',via:'Hebbal · Yelahanka',time:'Every 40 min',fare:95,distance:38}
];
let reports=[],lostReports=[],activity=[];
function showPage(id){document.querySelectorAll('.page').forEach(p=>p.classList.toggle('active',p.id===id));document.querySelectorAll('.nav button[data-page]').forEach(b=>b.classList.toggle('active',b.dataset.page===id));window.scrollTo({top:0,behavior:'smooth'});if(id==='admin')renderAdmin()}
document.getElementById('nav').addEventListener('click',e=>{let b=e.target.closest('[data-page]');if(b)showPage(b.dataset.page)});
document.getElementById('themeBtn').onclick=()=>{document.body.classList.toggle('dark');document.getElementById('themeBtn').textContent=document.body.classList.contains('dark')?'☀️':'🌙'};
function toast(msg){let t=document.getElementById('toast');t.textContent=msg;t.style.display='block';clearTimeout(window.toastTimer);window.toastTimer=setTimeout(()=>t.style.display='none',2600)}
function routeCard(r){return `<div class="card"><div style="display:flex;justify-content:space-between;gap:8px"><h3>${r.bus}</h3><span class="pill blue">${r.time}</span></div><p><b>${r.from}</b> → <b>${r.to}</b></p><p class="muted">Via: ${r.via}</p><div class="actions"><span class="pill">Sample fare ₹${r.fare}</span><button class="outline" onclick="prefillTrack('${r.bus}')">Track</button></div></div>`}
function renderRoutes(list){document.getElementById('routeResults').innerHTML=list.length?list.map(routeCard).join(''):'<div class="card empty">No matching sample route found. Try another stop.</div>'}
document.getElementById('popularRoutes').innerHTML=routes.slice(0,2).map(routeCard).join('');renderRoutes(routes);
function searchRoutes(){let f=document.getElementById('from').value.trim().toLowerCase(),t=document.getElementById('to').value.trim().toLowerCase();let list=routes.filter(r=>(!f||[r.from,r.to,r.via].join(' ').toLowerCase().includes(f))&&(!t||[r.from,r.to,r.via].join(' ').toLowerCase().includes(t)));renderRoutes(list)}
function prefillTrack(bus){document.getElementById('trackBus').value=bus;showPage('tracking');trackSelected()}
function trackSelected(){let bus=document.getElementById('trackBus').value;let r=routes.find(x=>x.bus===bus)||routes[0];let mins=5+Math.floor(Math.random()*14);document.getElementById('trackInfo').innerHTML=`<strong>${r.bus}</strong><p>${r.from} → ${r.to}</p><p>Sample current location: ${r.via.split(' · ')[0]}</p><span class="pill">Estimated arrival: ${mins} min</span>`;document.getElementById('busPin').textContent='🚌 '+bus;document.getElementById('busPin').style.left=(20+Math.random()*55)+'%';document.getElementById('busPin').style.top=(25+Math.random()*45)+'%'}
function showTimings(){let bus=document.getElementById('timeRoute').value,r=routes.find(x=>x.bus===bus);let times=['06:00 AM','06:30 AM','07:00 AM','07:30 AM','08:00 AM','08:30 AM','09:00 AM','09:30 AM','10:00 AM'];document.getElementById('timingResults').innerHTML=`<h3>${bus}: ${r.from} to ${r.to}</h3><p class="muted">Sample departure schedule · ${document.getElementById('travelDate').value||'Date not selected'}</p><div class="table-wrap"><table><tr><th>Departure</th><th>Service</th><th>Status</th></tr>${times.map((x,i)=>`<tr><td>${x}</td><td>${r.time}</td><td><span class="pill">Scheduled (demo)</span></td></tr>`).join('')}</table></div>`}
function calculateFare(){let d=Number(document.getElementById('distance').value),type=Number(document.getElementById('passenger').value);if(!d||d<1||d>100){toast('Enter a distance between 1 and 100 km');return}let fare=Math.max(5,Math.ceil((10+d*1.6)*type/5)*5);let el=document.getElementById('fareResult');el.style.display='block';el.innerHTML=`<strong>Estimated sample fare: ₹${fare}</strong><p>${document.getElementById('fareFrom').value||'Starting stop'} → ${document.getElementById('fareTo').value||'Destination'} · ${d} km</p>`;activity.unshift('Fare estimate calculated: ₹'+fare);renderActivity()}
function bookTicket(){let name=document.getElementById('bookName').value.trim(),qty=Number(document.getElementById('bookQty').value),bus=document.getElementById('bookRoute').value;if(!name||qty<1||qty>6){toast('Enter a name and passenger count from 1 to 6');return}let code='DEMO'+Math.floor(10000+Math.random()*89999);document.getElementById('bookingResult').innerHTML=`<div class="result"><span class="pill">Demo booking created</span><p><b>Reference:</b> ${code}</p><p>${name} · ${bus} · ${qty} passenger(s)</p></div>`;activity.unshift('Demo booking '+code+' for '+bus);renderActivity();toast('Demo booking created')}
function submitComplaint(){let msg=document.getElementById('complaintText').value.trim(),type=document.getElementById('complaintType').value;if(!msg){toast('Please enter your feedback');return}reports.unshift({type,msg});document.getElementById('complaintText').value='';document.getElementById('complaintResult').innerHTML='<p class="pill">Feedback saved in this demo</p>';activity.unshift('Feedback submitted: '+type);renderActivity();renderAdmin()}
function submitLost(){let item=document.getElementById('lostItem').value.trim(),details=document.getElementById('lostDetails').value.trim();if(!item||!details){toast('Enter item and journey details');return}lostReports.unshift({item,details});document.getElementById('lostItem').value='';document.getElementById('lostDetails').value='';document.getElementById('lostResult').innerHTML='<p class="pill">Report saved in this demo</p>';renderAdmin();toast('Demo lost-item report saved')}
function searchStops(){let q=document.getElementById('stopSearch').value.trim().toLowerCase();if(!q){toast('Enter an area or landmark');return}let stops=['Majestic Bus Station','Hebbal Bus Stop','Silk Board Junction','Banashankari Bus Station','KR Market Bus Stop','Whitefield Bus Stop','Electronic City Bus Stop','Shivajinagar Bus Station'];let found=stops.filter(s=>s.toLowerCase().includes(q)||q.includes(s.split(' ')[0].toLowerCase()));document.getElementById('stopResults').innerHTML=found.length?found.map(s=>`<div class="result">📍 ${s}<p class="muted">Sample stop listing · Bengaluru</p></div>`).join(''):'<p class="muted">No matching sample stops.</p>'}
function saveProfile(){let n=document.getElementById('profileName').value.trim(),e=document.getElementById('profileEmail').value.trim(),p=document.getElementById('profilePhone').value.trim();if(!n||!e){toast('Enter your name and email');return}let profile={n,e,p};localStorage.setItem('bmtcDemoProfile',JSON.stringify(profile));renderProfile();document.getElementById('profileResult').innerHTML='<p class="pill">Profile saved on this device</p>';toast('Demo profile saved')}
function renderProfile(){let p=JSON.parse(localStorage.getItem('bmtcDemoProfile')||'null');document.getElementById('profileView').innerHTML=p?`<p><b>${escapeHTML(p.n)}</b></p><p>${escapeHTML(p.e)}</p><p>${escapeHTML(p.p||'No phone added')}</p>`:'No profile saved in this browser yet.'}
function clearProfile(){localStorage.removeItem('bmtcDemoProfile');renderProfile();toast('Profile cleared')}
function escapeHTML(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function renderActivity(){document.getElementById('activity').innerHTML=activity.length?'<ul>'+activity.slice(0,8).map(x=>'<li>'+escapeHTML(x)+'</li>').join('')+'</ul>':'No activity yet.'}
function addBus(){let n=document.getElementById('newBus').value.trim(),r=document.getElementById('newBusRoute').value.trim();if(!n||!r){toast('Enter bus number and route');return}let list=JSON.parse(sessionStorage.getItem('bmtcAddedBuses')||'[]');list.push({n,r});sessionStorage.setItem('bmtcAddedBuses',JSON.stringify(list));document.getElementById('newBus').value='';document.getElementById('newBusRoute').value='';renderAdmin();toast('Sample bus added')}
function renderAdmin(){document.getElementById('complaintCount').textContent=reports.length;document.getElementById('lostCount').textContent=lostReports.length;let buses=JSON.parse(sessionStorage.getItem('bmtcAddedBuses')||'[]');document.getElementById('adminBusList').innerHTML=buses.map(b=>`<div class="result"><b>${escapeHTML(b.n)}</b><p>${escapeHTML(b.r)}</p></div>`).join('');let all=[...reports.map(x=>({title:'Feedback · '+x.type,body:x.msg})),...lostReports.map(x=>({title:'Lost item · '+x.item,body:x.details}))];document.getElementById('adminReports').innerHTML=all.length?all.map(x=>`<div class="result"><b>${escapeHTML(x.title)}</b><p>${escapeHTML(x.body)}</p></div>`).join(''):'No reports submitted.'}
renderProfile();document.getElementById('travelDate').value=new Date().toISOString().slice(0,10);

// ---------------- BMTC QR ticketing and role demo ----------------
let activeLoginRole = 'passenger';
let qrStream = null;
let qrDetector = null;
let qrScanTimer = null;

function readTickets(){ return JSON.parse(localStorage.getItem('bmtcDemoTickets') || '[]'); }
function saveTickets(items){ localStorage.setItem('bmtcDemoTickets', JSON.stringify(items)); }
function readChecks(){ return JSON.parse(localStorage.getItem('bmtcDemoChecks') || '[]'); }
function saveChecks(items){ localStorage.setItem('bmtcDemoChecks', JSON.stringify(items)); }
function safeText(s){ return escapeHTML(String(s || '')); }

function setLoginRole(role){
 activeLoginRole = role;
 document.getElementById('passengerTab').className = role==='passenger' ? '' : 'outline';
 document.getElementById('conductorTab').className = role==='conductor' ? '' : 'outline';
 document.getElementById('loginNameLabel').textContent = role==='passenger' ? 'Passenger name' : 'Conductor name';
 document.getElementById('loginName').placeholder = role==='passenger' ? 'Enter passenger name' : 'Enter conductor name';
 document.getElementById('loginMessage').innerHTML = '';
}
function demoLogin(){
 const name=document.getElementById('loginName').value.trim(), id=document.getElementById('loginId').value.trim(), pin=document.getElementById('loginPin').value.trim();
 if(!name||!id||!pin){toast('Enter name, ID and demo PIN');return;}
 const session={name,id,role:activeLoginRole};
 localStorage.setItem('bmtcDemoSession',JSON.stringify(session));
 renderSession();
 document.getElementById('loginMessage').innerHTML='<p class="pill">Demo login successful</p>';
 toast('Logged in as '+activeLoginRole);
}
function demoLogout(){localStorage.removeItem('bmtcDemoSession');renderSession();toast('Logged out');}
function currentSession(){return JSON.parse(localStorage.getItem('bmtcDemoSession')||'null');}
function renderSession(){
 const s=currentSession();
 document.getElementById('sessionInfo').innerHTML=s?`<p><b>${safeText(s.name)}</b></p><p>${safeText(s.id)}</p><span class="pill">${safeText(s.role).toUpperCase()}</span>`:'No one is logged in.';
}
function createQRBooking(){
 const s=currentSession();
 if(!s || s.role!=='passenger'){toast('Please login as a passenger first');showPage('login');setLoginRole('passenger');return;}
 const name=document.getElementById('ticketName').value.trim()||s.name;
 const from=document.getElementById('ticketFrom').value.trim(), to=document.getElementById('ticketTo').value.trim();
 const bus=document.getElementById('ticketBus').value, date=document.getElementById('ticketDate').value;
 const qty=Number(document.getElementById('ticketQty').value), type=document.getElementById('ticketType').value;
 if(!from||!to||!date){toast('Enter origin, destination and travel date');return;}
 if(from.toLowerCase()===to.toLowerCase()){toast('Origin and destination must be different');return;}
 const farePerPassenger=type==='child'?10:type==='student'?15:20;
 const ticket={id:'BMTC-'+Date.now().toString().slice(-8)+'-'+Math.floor(100+Math.random()*899),name,from,to,bus,date,qty,type,fare:farePerPassenger*qty,status:'VALID',createdAt:new Date().toISOString()};
 const all=readTickets();all.unshift(ticket);saveTickets(all);
 renderMyTickets();showTicket(ticket.id);
 document.getElementById('ticketMessage').innerHTML='<p class="pill">QR ticket generated successfully</p>';
 toast('Demo QR ticket generated');
}
function qrImageUrl(ticket){
 const payload=encodeURIComponent(JSON.stringify({ticketId:ticket.id,issuer:'BMTC SMART DEMO'}));
 return 'https://api.qrserver.com/v1/create-qr-code/?size=220x220&data='+payload;
}
function ticketMarkup(t){
 return `<div class="ticket-paper" id="printTicket"><div class="ticket-head"><div><b>🚌 BMTC SMART</b><div style="font-size:11px;color:#66758a">E-TICKET · DEMO ONLY</div></div><span class="pill">${safeText(t.status)}</span></div>
 <p style="font-size:12px;color:#66758a">TICKET ID</p><div class="ticket-id">${safeText(t.id)}</div>
 <img class="ticket-qr" alt="QR code for demo ticket ${safeText(t.id)}" src="${qrImageUrl(t)}">
 <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;font-size:13px"><div><small>PASSENGER</small><br><b>${safeText(t.name)}</b></div><div><small>BUS</small><br><b>${safeText(t.bus)}</b></div><div><small>FROM</small><br><b>${safeText(t.from)}</b></div><div><small>TO</small><br><b>${safeText(t.to)}</b></div><div><small>DATE</small><br><b>${safeText(t.date)}</b></div><div><small>PASSENGERS</small><br><b>${t.qty}</b></div></div>
 <div style="border-top:1px dashed #aab4c1;margin-top:14px;padding-top:12px;display:flex;justify-content:space-between"><b>Total demo fare</b><b>₹${t.fare}</b></div><p style="font-size:11px;color:#a33;text-align:center">SAMPLE PROJECT TICKET — NOT VALID FOR REAL BMTC TRAVEL</p></div>`;
}
function showTicket(id){
 const t=readTickets().find(x=>x.id===id);if(!t)return;
 document.getElementById('ticketDisplay').innerHTML=`<div class="section-title"><h2>Your QR ticket</h2></div>${ticketMarkup(t)}<div class="actions" style="justify-content:center"><button onclick="window.print()">Print ticket</button><button class="outline" onclick="showPage('conductor')">Open conductor verification</button></div>`;
}
function renderMyTickets(){
 const all=readTickets(), el=document.getElementById('myTickets');
 el.innerHTML=all.length?all.map(t=>`<div class="result"><b>${safeText(t.id)}</b><p>${safeText(t.from)} → ${safeText(t.to)} · ${safeText(t.date)}</p><span class="pill ${t.status==='USED'?'orange':''}">${safeText(t.status)}</span><div class="actions"><button class="outline" onclick="showTicket('${t.id}')">View QR</button></div></div>`).join(''):'<div class="empty">No tickets yet.</div>';
}
function requireConductor(){
 const s=currentSession();
 if(!s||s.role!=='conductor'){toast('Conductor login required');showPage('login');setLoginRole('conductor');return false;}
 return true;
}
function verifyTicket(id){
 if(!requireConductor())return;
 const all=readTickets(), t=all.find(x=>x.id.toLowerCase()===String(id).trim().toLowerCase());
 const result=document.getElementById('verifyResult');
 if(!t){result.innerHTML='<div class="status-used"><b>❌ INVALID TICKET</b><br>No matching ticket was found in this demo.</div>';return;}
 if(t.status==='USED'){result.innerHTML=`<div class="status-used"><b>⚠️ ALREADY USED</b><br>${safeText(t.id)} was already verified.</div>`;return;}
 if(t.date!==new Date().toISOString().slice(0,10)){result.innerHTML=`<div class="status-used"><b>⚠️ DATE CHECK</b><br>Ticket date: ${safeText(t.date)}. This demo only marks tickets valid for today's date.</div>`;return;}
 t.status='USED';t.verifiedAt=new Date().toISOString();saveTickets(all);
 result.innerHTML=`<div class="status-valid"><b>✅ TICKET CONFIRMED</b><br>Passenger: ${safeText(t.name)}<br>Route: ${safeText(t.from)} → ${safeText(t.to)}<br>Bus: ${safeText(t.bus)}<br>Passengers: ${t.qty}<br>Ticket: ${safeText(t.id)}<br><b>Marked as USED.</b></div>`;
 const checks=readChecks();checks.unshift({id:t.id,when:new Date().toLocaleString(),status:'Confirmed'});saveChecks(checks);renderVerifyHistory();renderMyTickets();
}
function verifyManualTicket(){verifyTicket(document.getElementById('manualTicketId').value);}
function renderVerifyHistory(){
 const checks=readChecks();document.getElementById('verifyHistory').innerHTML=checks.length?checks.slice(0,8).map(c=>`<div class="result"><b>${safeText(c.id)}</b><p>${safeText(c.when)} · ${safeText(c.status)}</p></div>`).join(''):'No tickets checked yet.';
}
async function startQRScanner(){
 if(!requireConductor())return;
 const box=document.getElementById('cameraBox');
 if(!('BarcodeDetector' in window)){box.innerHTML='<span>QR camera scanning is not supported by this browser. Use manual ticket ID below.</span>';toast('Use manual ticket ID on this browser');return;}
 try{
  qrDetector=new BarcodeDetector({formats:['qr_code']});
  qrStream=await navigator.mediaDevices.getUserMedia({video:{facingMode:'environment'}});
  box.innerHTML='<video id="qrVideo" autoplay playsinline></video>';
  const video=document.getElementById('qrVideo');video.srcObject=qrStream;await video.play();
  const scan=async()=>{
   if(!qrStream)return;
   try{
    const codes=await qrDetector.detect(video);
    if(codes.length){
     let raw=codes[0].rawValue, parsed;
     try{parsed=JSON.parse(raw);}catch(e){}
     const id=parsed?.ticketId||raw.match(/BMTC-[A-Za-z0-9-]+/)?.[0];
     if(id){document.getElementById('manualTicketId').value=id;stopQRScanner();verifyTicket(id);return;}
    }
   }catch(e){}
   qrScanTimer=setTimeout(scan,700);
  };scan();
 }catch(e){box.innerHTML='<span>Camera unavailable or permission denied. Enter ticket ID manually.</span>';toast('Could not access camera');}
}
function stopQRScanner(){
 if(qrScanTimer)clearTimeout(qrScanTimer);qrScanTimer=null;
 if(qrStream){qrStream.getTracks().forEach(t=>t.stop());qrStream=null;}
 const box=document.getElementById('cameraBox');if(box)box.innerHTML='<span>Camera stopped</span>';
}
document.getElementById('ticketDate').value=new Date().toISOString().slice(0,10);
renderSession();renderMyTickets();renderVerifyHistory();

</script></body></html>
