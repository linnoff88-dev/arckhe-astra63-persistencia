# Build from scratch · What's the wait worth?

Compare the accuracy gain with the reported runtime. Try a deadline that makes sense for your workflow.

```text
Make a prediction → kit/index.html → See the result in the kit → Check the limit
```

## Build

Create an empty folder. Save the entire block below as index.html in that folder. Open the file in your browser. If you want to rebuild the page instead of copying it, give your agent the prompt below and the code block as a reference. The page data is already embedded in the code.

1. Create kit/index.html with a scenario selector and an input for hours. Copy the four score and runtime pairs from the prompt below. Convert the time limit to minutes by multiplying by 60. Check that eight hours equals 480 minutes.
2. Subtract the scores and divide the longer runtime by the shorter one. Compare each runtime with the time limit. For math, expect a gain of 11.2 percentage points and a runtime about 17.7 times as long. For KernelGen, check the 19.4-hour threshold.

## 1 · 🧠 Open the example in your browser

Copy the example below to build the page. For the ready-to-use version, go to the repository. Run it locally from the project root. Open the address below.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-persistencia.git
cd astra63-persistencia
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Build

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. The difference is 11.2 percentage points. The reported average of 13 hours is almost 18 times the initial 44 minutes. Try an 8-hour window, then a 14-hour window. The second window accommodates the average reported for the math example. Your task may take a different amount of time.
- [guia/en/index.html](guia/en/index.html) · Step by step
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Prompt for the agent

> Compare Max and Persistent. Math scores are 67.3% in 44 minutes and 78.5% in 780 minutes. KernelGen scores are 60.8% in 39 minutes and 76.5% in 1,164 minutes. Calculate the gain in percentage points and the runtime ratio. Which average fits within eight hours?

## 4 · ⚙️ Acceptance test

For math, enter 8 hours. Only the maximum-effort scenario fits. Change it to 14 hours and compare.

| Scenario | Result | Interpretation |
|---|---|---|
| Math|67.3% → 78.5%|+11.2 points |
| KernelGen 1P|60.8% → 76.5%|+15.7 points |

## 5 · 🧠 Limits

The benchmarks use selected difficult problems. Compare the result with several short attempts that fit within the same deadline, and record the first acceptable answer. 
<!-- local-kit -->
## Full code

> Build a standalone HTML page with the data and interactions shown in the reference. Use only local HTML, CSS, and JavaScript. Before you finish, run the acceptance test below on both small and large screens.

Files to download · [index.html](kit/index.html)

```html
<!doctype html><html lang="pt-BR"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Quanto vale esperar?</title><style>
*{box-sizing:border-box}body{background:#0c0c10;color:#f7f6f1;font:18px/1.5 system-ui;margin:0}main{max-width:1020px;margin:auto;padding:4vw 5vw}header{display:flex;justify-content:space-between;border-bottom:1px solid #3a3a40;padding-bottom:14px;font:700 14px monospace;letter-spacing:1px}a,strong,output,b{color:#facc15}h1{font:800 clamp(36px,6vw,70px)/1.05 Sora,system-ui;letter-spacing:-.045em;margin:48px 0 15px}p{max-width:720px;color:#c6c8cf}section{margin:24px 0;background:#18191f;border-radius:18px;padding:clamp(14px,3vw,32px)}label{display:inline-grid;grid-template-columns:minmax(0,1fr);gap:6px;margin:5px 12px 10px 0;max-width:calc(100% - 12px)}button,select,input{font:inherit;min-width:0;max-width:100%;border:1px solid #696970;background:#272932;color:white;padding:10px;border-radius:8px}input{width:110px}button{cursor:pointer;background:#facc15;color:#111;font-weight:700}article{border-bottom:1px solid #424249;padding:16px 0}i{display:block;border-radius:6px;height:9px;margin-top:10px;background:linear-gradient(90deg,#51c9c2,#facc15)}output{display:block;font-size:clamp(21px,3vw,30px);font-weight:bold;margin:18px 0}small,footer{color:#acb0b9;font-size:15px}canvas{display:block;width:100%}summary{cursor:pointer}footer{padding:14px 0}a{overflow-wrap:anywhere}button:focus-visible{outline:3px solid white}
</style><main><header><span>ARCKHÉ AI / ASTRA</span><span>03 — 04</span></header><h1>Quanto vale esperar?</h1><p>Compare o ganho de acerto com o tempo relatado. Experimente um prazo que faça sentido na sua rotina.</p><section><label>Experimento<select id="tipo"><option>Pesquisa matemática</option><option>KernelGen 1P</option></select></label><label>Prazo em horas<input type="number" id="h" min="0" step=".1" value="8"></label><div id="rows"></div><output id="out"></output></section>
<p>A OpenAI publicou as taxas de acerto. Os tempos foram relatados na <a href="https://www.youtube.com/watch?v=k55Ol4E_hFY&amp;t=342s">terceira análise da série, aos 5min42s</a>. KernelGen 1P mede programação de rotinas de alto desempenho. Os tempos são médias usadas como cenário, sem garantia de prazo. Compare também com repetir o esforço máximo dentro da mesma janela.</p>
<script>function draw(){let [a,b,c,d]=[[67.3,78.5,44,780],[60.8,76.5,39,1164]][tipo.selectedIndex];rows.innerHTML=['Máximo','Persistente'].map((m,i)=>'<article>'+m+' · '+[a,b][i]+'% · '+[c,d][i]+' min<i style="width:'+[a,b][i]+'%"></i></article>').join('');out.textContent=!h.validity.valid||!h.value?'Informe um prazo válido.':'+'+(b-a).toFixed(1)+' pontos percentuais · '+(d/c).toFixed(1)+'× o tempo. '+(h.value*60>=d?'Ambos cabem na janela média.':h.value*60>=c?'Só o máximo cabe na janela média.':'Nenhum cabe na janela média.')}document.oninput=draw;draw()</script><footer>ARCKHÉ AI · Estudo de 12/12/2026 · <a href="https://openai.com/index/introducing-gpt-6-3-astra/">Dados e anúncio da OpenAI</a></footer></main></html>
```
