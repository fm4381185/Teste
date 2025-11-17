<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Calculadora Avançada</title>
  <style>
    :root{
      --bg:#0f1724; --card:#0b1220; --accent:#8b5cf6; --muted:#94a3b8; --glass: rgba(255,255,255,0.03);
      --radius:16px; --pad:18px; font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;min-height:100vh;background:linear-gradient(180deg,#071029 0%, #071722 60%);color:#e6eef8;display:flex;align-items:center;justify-content:center;padding:28px}
    .wrap{width:100%;max-width:980px}
    header{display:flex;align-items:center;gap:16px;margin-bottom:18px}
    .logo{width:64px;height:64px;border-radius:14px;background:linear-gradient(135deg,var(--accent),#06b6d4);display:grid;place-items:center;font-weight:700;color:#021024;font-size:20px;box-shadow:0 6px 20px rgba(139,92,246,0.18)}
    h1{font-size:20px;margin:0}
    p.lead{margin:0;color:var(--muted);font-size:13px}

    .grid{display:grid;grid-template-columns:1fr 360px;gap:18px}
    @media (max-width:880px){.grid{grid-template-columns:1fr;}}

    .card{background:linear-gradient(180deg,var(--card), rgba(11,18,32,0.9));border-radius:var(--radius);padding:var(--pad);box-shadow:0 10px 40px rgba(2,6,23,0.6)}
    .controls{display:flex;gap:12px;flex-wrap:wrap}
    .btn{background:var(--glass);border:1px solid rgba(255,255,255,0.04);padding:10px 14px;border-radius:10px;color:var(--muted);cursor:pointer}
    .btn.primary{background:linear-gradient(90deg,var(--accent),#06b6d4);color:#021024;border:none;font-weight:600}

    label{display:block;font-size:13px;color:var(--muted);margin-bottom:6px}
    input[type="number"], input[type="text"], select{width:100%;padding:10px 12px;border-radius:10px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit;outline:none}

    .ops{display:flex;gap:8px;margin-top:8px}
    .op-card{flex:1;padding:12px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border:1px solid rgba(255,255,255,0.03)}
    .op-title{font-weight:600;margin:0 0 6px 0}
    .result{margin-top:12px;padding:12px;border-radius:10px;background:rgba(255,255,255,0.02);font-weight:600}

    .aside{display:flex;flex-direction:column;gap:12px}
    .history{max-height:300px;overflow:auto;padding:8px;border-radius:10px;background:rgba(255,255,255,0.02)}
    .history-item{padding:8px;border-radius:8px;background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);font-size:13px}
    .small{font-size:13px;color:var(--muted)}

    footer{margin-top:14px;color:var(--muted);font-size:13px}

    .hint{font-size:12px;color:var(--muted);margin-top:6px}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo">Calc</div>
      <div>
        <h1>Calculadora Avançada</h1>
        <p class="lead">Soma, Subtração, Divisão, Multiplicação, Equações do 1º e 2º grau — interface simples e responsiva.</p>
      </div>
    </header>

    <main class="grid">
      <section class="card">
        <div style="display:flex;gap:12px;align-items:center;justify-content:space-between;">
          <div>
            <strong>Operações básicas</strong>
            <div class="hint">Insira dois números e escolha a operação.</div>
          </div>
          <div style="display:flex;gap:8px;align-items:center">
            <button class="btn" id="clearAll">Limpar</button>
            <button class="btn primary" id="swap">Trocar</button>
          </div>
        </div>

        <div style="margin-top:12px;display:grid;grid-template-columns:1fr 1fr;gap:10px">
          <div>
            <label for="a">Valor A</label>
            <input id="a" type="number" step="any" placeholder="ex: 5" />
          </div>
          <div>
            <label for="b">Valor B</label>
            <input id="b" type="number" step="any" placeholder="ex: 3" />
          </div>
        </div>

        <div class="ops" style="margin-top:12px">
          <div class="op-card">
            <p class="op-title">Soma</p>
            <div><button class="btn" data-op="add">Calcular A + B</button></div>
            <div class="result" id="resAdd">—</div>
          </div>

          <div class="op-card">
            <p class="op-title">Subtração</p>
            <div><button class="btn" data-op="sub">Calcular A - B</button></div>
            <div class="result" id="resSub">—</div>
          </div>
        </div>

        <div class="ops" style="margin-top:12px">
          <div class="op-card">
            <p class="op-title">Multiplicação</p>
            <div><button class="btn" data-op="mul">Calcular A × B</button></div>
            <div class="result" id="resMul">—</div>
          </div>

          <div class="op-card">
            <p class="op-title">Divisão</p>
            <div><button class="btn" data-op="div">Calcular A ÷ B</button></div>
            <div class="result" id="resDiv">—</div>
          </div>
        </div>

        <hr style="opacity:0.06;margin:18px 0"/>

        <div>
          <strong>Equação do 1º grau (ax + b = 0)</strong>
          <div class="hint">Forneça a e b. A equação é: a·x + b = 0</div>
          <div style="margin-top:8px;display:grid;grid-template-columns:1fr 1fr;gap:10px">
            <div>
              <label for="linA">a</label>
              <input id="linA" type="number" step="any" placeholder="ex: 2" />
            </div>
            <div>
              <label for="linB">b</label>
              <input id="linB" type="number" step="any" placeholder="ex: -6" />
            </div>
          </div>
          <div style="margin-top:8px;display:flex;gap:8px"><button class="btn primary" id="solveLinear">Resolver</button></div>
          <div class="result" id="resLin">—</div>
        </div>

        <hr style="opacity:0.06;margin:18px 0"/>

        <div>
          <strong>Equação do 2º grau (ax² + bx + c = 0)</strong>
          <div class="hint">Forneça a, b e c. A equação é: a·x² + b·x + c = 0</div>
          <div style="margin-top:8px;display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px">
            <div>
              <label for="quaA">a</label>
              <input id="quaA" type="number" step="any" placeholder="ex: 1" />
            </div>
            <div>
              <label for="quaB">b</label>
              <input id="quaB" type="number" step="any" placeholder="ex: -3" />
            </div>
            <div>
              <label for="quaC">c</label>
              <input id="quaC" type="number" step="any" placeholder="ex: 2" />
            </div>
          </div>
          <div style="margin-top:8px;display:flex;gap:8px"><button class="btn primary" id="solveQuad">Resolver</button></div>
          <div class="result" id="resQuad">—</div>
        </div>

      </section>

      <aside class="aside">
        <div class="card">
          <strong>Histórico</strong>
          <div class="hint">As últimas operações realizadas aparecem aqui.</div>
          <div class="history" id="history">Nenhuma operação ainda.</div>
        </div>

        <div class="card">
          <strong>Informações</strong>
          <p class="small">- As entradas aceitam decimais.\n- Divisão por zero é detectada e reportada.\n- Para a equação do 1º grau, se a = 0, a solução é tratada separadamente.</p>
          <div style="margin-top:10px;display:flex;gap:8px"><button class="btn" id="copyAll">Copiar resultados</button><button class="btn" id="exportTxt">Exportar .txt</button></div>
        </div>

      </aside>

    </main>

    <footer>
      FJ - System
      <p>By: Engenheiro Fábio</p>
    </footer>
  </div>

  <script>
    // Helpers
    const $ = id => document.getElementById(id);
    const toNum = v => (v===''||v===null||v===undefined)?NaN:Number(v);
    const fmt = v => {
      if (Number.isNaN(v)) return 'Erro';
      if (!isFinite(v)) return v>0? 'Infinito' : '−Infinito';
      // trim trailing zeros
      return Number.isInteger(v) ? v.toString() : parseFloat(v.toFixed(10)).toString();
    }

    // Basic ops
    function operate(op){
      const a = toNum($('a').value);
      const b = toNum($('b').value);
      if (Number.isNaN(a) || Number.isNaN(b)) return alert('Por favor insira ambos os valores (A e B).');
      let r;
      switch(op){
        case 'add': r = a + b; $('resAdd').textContent = fmt(r); break;
        case 'sub': r = a - b; $('resSub').textContent = fmt(r); break;
        case 'mul': r = a * b; $('resMul').textContent = fmt(r); break;
        case 'div': 
          if (b === 0) { $('resDiv').textContent = 'Erro: divisão por zero'; r = 'div/0'; }
          else { r = a / b; $('resDiv').textContent = fmt(r); }
          break;
      }
      pushHistory({type:op,a,b,result:r});
    }

    // Linear ax + b = 0
    function solveLinear(){
      const a = toNum($('linA').value);
      const b = toNum($('linB').value);
      if (Number.isNaN(a) || Number.isNaN(b)) return alert('Insira a e b para a equação do 1º grau.');
      let out = '';
      if (a === 0){
        if (b === 0) out = 'Infinitas soluções (0·x + 0 = 0).';
        else out = 'Sem solução (0·x + b = 0 com b ≠ 0).';
      } else {
        const x = -b / a;
        out = 'x = ' + fmt(x);
      }
      $('resLin').textContent = out;
      pushHistory({type:'lin',a,b,result:out});
    }

    // Quadratic ax^2 + bx + c = 0
    function solveQuad(){
      const a = toNum($('quaA').value);
      const b = toNum($('quaB').value);
      const c = toNum($('quaC').value);
      if (Number.isNaN(a) || Number.isNaN(b) || Number.isNaN(c)) return alert('Insira a, b e c para a equação do 2º grau.');
      if (a === 0) {
        // fallback to linear
        $('resQuad').textContent = 'a = 0 → reduz para 1º grau. ';
        pushHistory({type:'quad',a,b,c,result:'reduzido a 1º grau'});
        return;
      }
      const D = b*b - 4*a*c;
      let txt = 'Δ = ' + fmt(D) + ' → ';
      if (D > 0){
        const r1 = (-b + Math.sqrt(D)) / (2*a);
        const r2 = (-b - Math.sqrt(D)) / (2*a);
        txt += 'duas raízes reais: x₁ = ' + fmt(r1) + ', x₂ = ' + fmt(r2);
      } else if (D === 0){
        const r = -b/(2*a);
        txt += 'raiz real dupla: x = ' + fmt(r);
      } else {
        const real = -b/(2*a);
        const imag = Math.sqrt(Math.abs(D)) / (2*a);
        txt += 'raízes complexas: ' + fmt(real) + ' ± ' + fmt(imag) + 'i';
      }
      $('resQuad').textContent = txt;
      pushHistory({type:'quad',a,b,c,result:txt});
    }

    // History
    const historyEl = $('history');
    let history = [];
    function pushHistory(item){
      const now = new Date();
      const label = (item.type==='add'?'Soma':item.type==='sub'?'Subtração':item.type==='mul'?'Multiplicação':item.type==='div'?'Divisão':item.type==='lin'?'1º grau':'2º grau');
      const desc = (item.type==='lin' || item.type==='quad') ? JSON.stringify(item.result) : `${item.a} ${symbol(item.type)} ${item.b} = ${String(item.result)}`;
      history.unshift({t:now.toLocaleString(),label,desc});
      renderHistory();
    }
    function symbol(type){ if(type==='add')return '+'; if(type==='sub')return '-'; if(type==='mul')return '×'; if(type==='div')return '÷'; return ''; }
    function renderHistory(){
      if(history.length===0) return historyEl.textContent='Nenhuma operação ainda.';
      historyEl.innerHTML='';
      history.slice(0,30).forEach(h=>{
        const div = document.createElement('div'); div.className='history-item'; div.innerHTML = `<div style="font-weight:600">${h.label}</div><div style="font-size:13px;color:var(--muted)">${h.t}</div><div style="margin-top:6px">${h.desc}</div>`;
        historyEl.appendChild(div);
      });
    }

    // Utilities
    $('clearAll').addEventListener('click', ()=>{
      ['a','b','linA','linB','quaA','quaB','quaC'].forEach(id=>$(id).value='');
      ['resAdd','resSub','resMul','resDiv','resLin','resQuad'].forEach(id=>$(id).textContent='—');
    });
    $('swap').addEventListener('click', ()=>{
      const A = $('a'), B = $('b'); const t = A.value; A.value = B.value; B.value = t;
    });

    document.querySelectorAll('[data-op]').forEach(btn=>{
      btn.addEventListener('click', ()=>operate(btn.dataset.op));
    });
    $('solveLinear').addEventListener('click', solveLinear);
    $('solveQuad').addEventListener('click', solveQuad);

    // Copy / export
    $('copyAll').addEventListener('click', ()=>{
      const lines = [];
      ['resAdd','resSub','resMul','resDiv','resLin','resQuad'].forEach(id=>{
        lines.push(`${id}: ${$(id).textContent}`);
      });
      navigator.clipboard.writeText(lines.join('\n')).then(()=>alert('Resultados copiados para a área de transferência.'));
    });
    $('exportTxt').addEventListener('click', ()=>{
      const lines = [];
      lines.push('Calculadora - Exportação de resultados');
      lines.push('Gerado em: ' + new Date().toLocaleString());
      ['resAdd','resSub','resMul','resDiv','resLin','resQuad'].forEach(id=>{
        lines.push(`${id}: ${$(id).textContent}`);
      });
      const blob = new Blob([lines.join('\n')], {type:'text/plain'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = 'calculadora_resultados.txt'; document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
    });

    // Keyboard support: Enter to calculate add
    document.addEventListener('keydown', (e)=>{
      if (e.key === 'Enter') operate('add');
    });

    // initial
    renderHistory();
  </script>
</body>
</html>
