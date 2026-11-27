[calculator.html](https://github.com/user-attachments/files/35515300/calculator.html)
# calculator
123
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Калькулятор: A × B⁻³ × C</title>
<style>
:root{
  --bg:#f3f5f7; --surface:#ffffff; --text:#16202a; --muted:#5d6b78;
  --line:#cfd8e0; --accent:#1f5f8b; --accent-text:#ffffff; --err:#b3261e;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#12181e; --surface:#1b242c; --text:#e8eef3; --muted:#9aa9b6;
    --line:#32414d; --accent:#6fb3e0; --accent-text:#0d1a24; --err:#ff8a80;
  }
}
:root[data-theme="dark"]{
  --bg:#12181e; --surface:#1b242c; --text:#e8eef3; --muted:#9aa9b6;
  --line:#32414d; --accent:#6fb3e0; --accent-text:#0d1a24; --err:#ff8a80;
}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
  min-height:100vh;display:flex;align-items:center;justify-content:center;padding:16px}
.card{width:100%;max-width:520px;background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:24px}
h1{font-size:1.25rem;margin:0 0 20px;font-weight:600}
.row{display:flex;align-items:flex-end;gap:10px;flex-wrap:wrap}
.field{flex:1 1 90px;min-width:90px}
label{display:block;font-size:.85rem;color:var(--muted);margin-bottom:6px}
input{width:100%;font-size:1.1rem;padding:10px 12px;border:1px solid var(--line);border-radius:8px;
  background:var(--bg);color:var(--text);font-family:inherit}
input:focus-visible{outline:2px solid var(--accent);outline-offset:1px}
.op{font-size:1.3rem;color:var(--muted);padding-bottom:9px}
.exp{display:flex;align-items:flex-start;gap:4px}
.exp .field{flex:1}
.exp sup{font-size:.9rem;color:var(--muted);padding-top:34px;white-space:nowrap}
.result{margin-top:22px;padding:16px;border:1px solid var(--line);border-radius:10px;background:var(--bg)}
.result small{display:block;color:var(--muted);margin-bottom:6px}
#out{font-size:1.6rem;font-weight:600;word-break:break-all;font-variant-numeric:tabular-nums}
#sci{color:var(--muted);margin-top:4px;font-size:.95rem}
#out.err{color:var(--err);font-size:1.05rem;font-weight:500}
</style>
</head>
<body>
<main class="card">
  <h1>A × B⁻³ × C</h1>
  <div class="row">
    <div class="field"><label for="a">A</label><input id="a" type="number" step="any" inputmode="decimal" value="1"></div>
    <span class="op" aria-hidden="true">×</span>
    <div class="exp">
      <div class="field"><label for="b">B</label><input id="b" type="number" step="any" inputmode="decimal" value="10"></div>
      <sup>⁻³</sup>
    </div>
    <span class="op" aria-hidden="true">×</span>
    <div class="field"><label for="c">C</label><input id="c" type="number" step="any" inputmode="decimal" value="1"></div>
  </div>
  <div class="result" aria-live="polite">
    <small>Результат</small>
    <div id="out">—</div>
    <div id="sci"></div>
  </div>
</main>
<script>
const a=document.getElementById('a'),b=document.getElementById('b'),c=document.getElementById('c');
const out=document.getElementById('out'),sci=document.getElementById('sci');
function calc(){
  out.classList.remove('err'); sci.textContent='';
  if(a.value===''||b.value===''||c.value===''){out.textContent='—';return;}
  const A=parseFloat(a.value),B=parseFloat(b.value),C=parseFloat(c.value);
  if(B===0){out.textContent='B не может быть 0: деление на ноль (B⁻³ = 1/B³)';out.classList.add('err');return;}
  const r=A*Math.pow(B,-3)*C;
  if(!isFinite(r)){out.textContent='Результат слишком большой';out.classList.add('err');return;}
  out.textContent=r.toLocaleString('ru-RU',{maximumSignificantDigits:12});
  sci.textContent=r.toExponential(6).replace('.',',');
}
[a,b,c].forEach(i=>i.addEventListener('input',calc));
calc();
</script>
</body>
</html>
