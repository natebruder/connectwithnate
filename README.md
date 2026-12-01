# connectwithnate
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Nate Bruder · Lake Tahoe & Truckee Realtor</title>
<meta name="description" content="Nate Bruder, Lake Tahoe & Truckee Realtor with The Brassie Group at Compass. Browse homes, find out what your home is worth, or get in touch.">
<meta name="color-scheme" content="dark">
<meta property="og:title" content="Nate Bruder · Lake Tahoe & Truckee Realtor">
<meta property="og:description" content="Higher ground. Wider views. A life worth the climb.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Hanken+Grotesk:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{--ink:#06080b;--snow:#f2f4f3;--slate:#98a2ab;--dusk:#141c25;--line:#2a3541;--glow:#cfd8e0}
*{box-sizing:border-box;margin:0}
html{background:var(--ink);scroll-behavior:smooth}
body{min-height:100%;color:var(--snow);font:400 1rem/1.55 "Hanken Grotesk",system-ui,sans-serif;
 padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0);
 background:
  radial-gradient(1.2px 1.2px at 12% 8%,#fff 50%,transparent 51%),
  radial-gradient(1px 1px at 78% 5%,#fff 50%,transparent 51%),
  radial-gradient(1.4px 1.4px at 90% 22%,#fff 50%,transparent 51%),
  radial-gradient(1px 1px at 34% 14%,#fff 50%,transparent 51%),
  radial-gradient(1px 1px at 55% 3%,#fff 50%,transparent 51%),
  radial-gradient(1.2px 1.2px at 22% 28%,#fff 50%,transparent 51%),
  radial-gradient(1px 1px at 66% 30%,#fff 50%,transparent 51%),
  radial-gradient(ellipse 120% 40% at 50% 100%,#1a2531 0%,transparent 70%),
  var(--ink);background-repeat:no-repeat}
main{max-width:30rem;margin:0 auto;padding:3.5rem 1.5rem 3rem}
.who{display:flex;align-items:center;gap:1rem;color:var(--slate);font-size:.95rem;margin-bottom:3.5rem}
.who img{width:4.5rem;height:4.5rem;border-radius:50%;object-fit:cover;border:1px solid var(--line);flex:none}
.who strong{display:block;color:var(--snow);font-weight:500;font-size:1.05rem}
h1{font-family:"Hanken Grotesk",system-ui,sans-serif;font-weight:400;line-height:1.2;letter-spacing:-.02em;margin-bottom:3rem}
h1 span{display:block;opacity:0;transform:translateY(8px);animation:rise .9s ease forwards}
h1 span{font-size:clamp(1.9rem,8.5vw,2.4rem)}
h1 .b{animation-delay:.2s}
h1 .c{animation-delay:.4s}
@keyframes rise{to{opacity:1;transform:none}}
.links{display:grid;gap:.75rem}
.btn{display:flex;justify-content:space-between;align-items:center;padding:1.05rem 1.25rem;border:1px solid var(--line);
 border-radius:3px;color:var(--snow);text-decoration:none;font-weight:500;background:rgba(20,28,37,.55);transition:background .2s,border-color .2s}
.btn:hover{background:var(--dusk);border-color:var(--slate)}
.btn.primary{background:var(--snow);color:var(--ink);border-color:var(--snow)}
.btn.primary:hover{background:var(--glow)}
.btn small{font-weight:400;color:var(--slate);font-size:.85rem}
.btn.primary small{color:#3b4650}
a:focus-visible,button:focus-visible,input:focus-visible{outline:2px solid var(--glow);outline-offset:3px}
#valuation[hidden]{display:none}
#valuation{margin-top:3.5rem;padding-top:2rem;border-top:1px solid var(--line)}
h2{font-family:"Hanken Grotesk",system-ui,sans-serif;font-weight:400;font-size:1.5rem;letter-spacing:-.01em;margin-bottom:.5rem}
#valuation p{color:var(--slate);margin-bottom:1.25rem;max-width:34ch}
label{display:block;font-size:.9rem;margin:.9rem 0 .3rem}
input{width:100%;padding:.85rem 1rem;font:inherit;color:var(--snow);background:var(--dusk);border:1px solid var(--line);border-radius:3px}
input::placeholder{color:#6d7882}
button{width:100%;margin-top:1.25rem;padding:1rem;font:600 1rem "Hanken Grotesk",sans-serif;color:var(--ink);background:var(--snow);border:0;border-radius:3px;cursor:pointer}
button:hover{background:var(--glow)}
.done{display:none;margin-top:1rem;color:var(--glow)}
footer{margin-top:3.5rem;color:var(--slate);font-size:.85rem;line-height:1.7}
footer b{color:var(--snow);font-weight:500}
@media (prefers-reduced-motion:reduce){h1 span{animation:none;opacity:1;transform:none}html{scroll-behavior:auto}}
</style>
</head>
<body>
<main>
 <div class="who"><img src="nate.jpg" alt="Nate Bruder" width="72" height="72"><p><strong>Nate Bruder</strong>Lake Tahoe &amp; Truckee Realtor</p></div>

 <h1>
  <span class="a">Higher Ground.</span>
  <span class="b">Wider Views.</span>
  <span class="c">A Life Worth the Climb.</span>
 </h1>

 <nav class="links" aria-label="Main links">
  <a class="btn primary" href="https://thebrassiegroup.com/agent/nate-bruder" target="_blank" rel="noopener">Browse Lake Tahoe &amp; Truckee homes</a>
  <!-- Replace the href below with your Google Calendar appointment page link -->
  <a class="btn" href="https://calendar.google.com/calendar/u/0/r
" target="_blank" rel="noopener">Book a call with Nate <small>Google Calendar</small></a>
  <a class="btn" id="wv" href="#valuation" role="button" aria-expanded="false" aria-controls="valuation">What’s my home worth?</a>
  <a class="btn" href="sms:+15305627360">Text Nate <small>530.562.7360</small></a>
  <a class="btn" href="mailto:nate@thebrassiegroup.com">Email Nate</a>
 </nav>

 <section id="valuation" hidden>
  <h2>What’s your home worth?</h2>
  <p>Share your address and I’ll send you a value estimate based on recent local sales.</p>
  <!-- Replace YOUR_FORM_ID with your Formspree form ID (formspree.io) -->
  <form id="vform" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   <label for="n">Name</label>
   <input id="n" name="name" autocomplete="name" required>
   <label for="e">Email</label>
   <input id="e" name="email" type="email" autocomplete="email" required>
   <label for="a">Home address</label>
   <input id="a" name="address" autocomplete="street-address" required>
   <button type="submit">Get my home value</button>
   <p class="done" id="done" role="status">Thanks. I’ll be in touch soon.</p>
  </form>
 </section>

 <footer>
  <b>Nate Bruder</b> · The Brassie Group at Compass<br>
  530.562.7360 · nate@thebrassiegroup.com
 </footer>
</main>
<script>
var wv=document.getElementById('wv'),vs=document.getElementById('valuation');
wv.addEventListener('click',function(ev){
 ev.preventDefault();
 if(!vs.hidden){vs.hidden=true;wv.setAttribute('aria-expanded','false');return}
 vs.hidden=false;wv.setAttribute('aria-expanded','true');
 vs.scrollIntoView({behavior:window.matchMedia('(prefers-reduced-motion: reduce)').matches?'auto':'smooth',block:'start'});
 document.getElementById('n').focus({preventScroll:true});
});
if(location.hash==='#valuation'){wv.click()}
var f=document.getElementById('vform');
f.addEventListener('submit',function(ev){
 ev.preventDefault();
 fetch(f.action,{method:'POST',body:new FormData(f),headers:{Accept:'application/json'}})
  .then(function(r){if(r.ok){f.reset();document.getElementById('done').style.display='block'}else{alert('Something went wrong. Please text me at 530.562.7360.')}})
  .catch(function(){alert('Something went wrong. Please text me at 530.562.7360.')});
});
</script>
</body>
</html>
