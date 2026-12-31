# HappyNewYearDam
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>For Madam, this New Year</title>
<meta name="claude:search" content="A New Year greeting page with a night sky and a glowing lantern. Tapping releases the lantern and reveals wishes of support for Madam.">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,wght@0,400;1,400&display=swap" rel="stylesheet">
<style>
:root{--sky:#1b1c46;--low:#4a2f5e;--text:#fff4e6;--gold:#ffc46b;color-scheme:dark;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
html,body{margin:0;min-height:100%}
body{background:linear-gradient(var(--sky),var(--low)) fixed;color:var(--text);font:1.1rem/1.7 Fraunces,Georgia,serif;text-align:center}
main{max-width:32rem;margin:auto;padding:3rem 1.5rem}
h1{font-weight:400;font-size:clamp(2.2rem,9vw,3.2rem);line-height:1.15;margin:0 0 1rem}
#lantern{width:90px;height:120px;margin:2.5rem auto;border-radius:45% 45% 25% 25%;background:radial-gradient(circle at 50% 75%,#fff1c2,var(--gold) 45%,#e0685a);box-shadow:0 0 60px var(--gold);transition:transform 4s ease,opacity 4s}
.go #lantern{transform:translateY(-45px) scale(.6);opacity:.85}
button{font:inherit;background:var(--gold);color:var(--sky);border:0;border-radius:99px;padding:.8rem 1.8rem;cursor:pointer}
button:focus-visible{outline:3px solid var(--text);outline-offset:3px}
#letter{display:none}
.go #letter{display:block;animation:in 2s}
.go button{display:none}
.star{position:fixed;width:3px;height:3px;border-radius:50%;background:var(--text);opacity:.6;pointer-events:none}
@keyframes in{from{opacity:0}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<main id="m">
<h1>Happy New Year, Madam</h1>
<p id="hint" aria-live="polite">Warning: this page contains a very serious surprise.</p>
<div id="lantern" aria-hidden="true"></div>
<button onclick="tap(this)">Open carefully</button>
<div id="letter" aria-live="polite">
<p><strong>Plot twist: this isn’t another confession.</strong> You can relax, Madam. There’s no quiz and no reply required.</p>
<p>It’s your official coupon for one great year. No expiry until December 31, 2027.</p>
<p>May this year be gentle with you.</p>
<p>May your tiring days be few, your rest be deep, and your reasons to smile come often.</p>
<p>I hope the things you’ve been working for find their way to you.</p>
<p>You don’t need to answer this or give anything back. I only wanted you to know that someone is quietly cheering for you, from afar.</p>
<p><em>Happy New Year, Madam.</em></p>
</div>
</main>
<script>
let n=0;function tap(b){const s=[['Are you sure? It is extremely serious.','Yes, I am brave'],['Last chance. Side effects may include smiling.','Fine, show me']][n++];if(s){document.getElementById('hint').textContent=s[0];b.textContent=s[1]}else{document.getElementById('hint').textContent='You asked for it.';document.getElementById('m').className='go'}}
for(let i=0;i<50;i++){const s=document.createElement('i');s.className='star';s.style.left=Math.random()*100+'%';s.style.top=Math.random()*100+'%';document.body.appendChild(s)}
</script>
</body>
</html>
