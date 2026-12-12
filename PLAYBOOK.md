# Construir do zero · Quanto vale esperar?

Compare o ganho de acerto com o tempo relatado. Experimente um prazo que faça sentido na sua rotina.

```text
Faça uma previsão → kit/index.html → Veja o resultado no kit → Confira o limite
```

## Construção

Crie uma pasta vazia. Dentro dela, salve o bloco completo abaixo como index.html. Abra esse arquivo no navegador. Se quiser reconstruir em vez de copiar, entregue o pedido abaixo e o bloco como referência ao seu agente. Os dados usados pela página já estão dentro do código.

1. Crie kit/index.html com um seletor de cenários e um campo de horas. Copie os quatro pares de nota e tempo do pedido abaixo. Converta o prazo para minutos multiplicando por 60. Confira que oito horas viram 480 minutos.
2. Subtraia as notas e divida o tempo maior pelo menor. Compare cada duração com o prazo. Em matemática, espere 11,2 pontos e aproximadamente 17,7 vezes o tempo. Em KernelGen, confira o limite de 19,4 horas.

## 1 · 🧠 Abra o exemplo no navegador

Copie o exemplo abaixo para construir a página. Para obter a versão pronta, use o repositório. Execute localmente a partir da raiz do projeto. Abra o endereço abaixo.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-persistencia.git
cd astra63-persistencia
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Construção

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. A diferença é de 11,2 pontos percentuais. A média de 13 horas relatada no exemplo equivale a quase 18 vezes os 44 minutos iniciais. Teste uma janela de 8 horas e depois 14. O segundo prazo comporta a média do exemplo matemático. Não é garantia para sua tarefa.
- [guia/index.html](guia/index.html) · Passo a passo
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Pedido para o agente

> Compare máxima e persistente. Matemática, 67,3% em 44 minutos e 78,5% em 780 minutos. KernelGen, 60,8% em 39 minutos e 76,5% em 1164 minutos. Calcule ganho em pontos e fator de tempo. Qual média cabe em 8 horas?

## 4 · ⚙️ Teste de aceitação

Em matemática, informe 8 horas. Só o cenário de esforço máximo cabe. Mude para 14 horas e compare.

| Cenário | Resultado | Leitura |
|---|---|---|
| Matemática|67,3% → 78,5%|+11,2 pontos |
| KernelGen 1P|60,8% → 76,5%|+15,7 pontos |

## 5 · 🧠 Limites

As avaliações usam problemas difíceis selecionados. Compare com várias tentativas curtas que caibam no mesmo prazo e registre a primeira resposta aceitável. 
<!-- local-kit -->
## Código completo

> Construa uma página HTML independente com os dados e a interação da referência. Use apenas HTML, CSS e JavaScript local. Antes de concluir, reproduza o teste de aceitação abaixo em tela pequena e grande.

Arquivos para baixar · [index.html](kit/index.html)

```html
<!doctype html><html lang="pt-BR"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Quanto vale esperar?</title><style>
*{box-sizing:border-box}body{background:#0c0c10;color:#f7f6f1;font:18px/1.5 system-ui;margin:0}main{max-width:1020px;margin:auto;padding:4vw 5vw}header{display:flex;justify-content:space-between;border-bottom:1px solid #3a3a40;padding-bottom:14px;font:700 14px monospace;letter-spacing:1px}a,strong,output,b{color:#facc15}h1{font:800 clamp(36px,6vw,70px)/1.05 Sora,system-ui;letter-spacing:-.045em;margin:48px 0 15px}p{max-width:720px;color:#c6c8cf}section{margin:24px 0;background:#18191f;border-radius:18px;padding:clamp(14px,3vw,32px)}label{display:inline-grid;grid-template-columns:minmax(0,1fr);gap:6px;margin:5px 12px 10px 0;max-width:calc(100% - 12px)}button,select,input{font:inherit;min-width:0;max-width:100%;border:1px solid #696970;background:#272932;color:white;padding:10px;border-radius:8px}input{width:110px}button{cursor:pointer;background:#facc15;color:#111;font-weight:700}article{border-bottom:1px solid #424249;padding:16px 0}i{display:block;border-radius:6px;height:9px;margin-top:10px;background:linear-gradient(90deg,#51c9c2,#facc15)}output{display:block;font-size:clamp(21px,3vw,30px);font-weight:bold;margin:18px 0}small,footer{color:#acb0b9;font-size:15px}canvas{display:block;width:100%}summary{cursor:pointer}footer{padding:14px 0}a{overflow-wrap:anywhere}button:focus-visible{outline:3px solid white}
</style><main><header><span>ARCKHÉ AI / ASTRA</span><span>03 — 04</span></header><h1>Quanto vale esperar?</h1><p>Compare o ganho de acerto com o tempo relatado. Experimente um prazo que faça sentido na sua rotina.</p><section><label>Experimento<select id="tipo"><option>Pesquisa matemática</option><option>KernelGen 1P</option></select></label><label>Prazo em horas<input type="number" id="h" min="0" step=".1" value="8"></label><div id="rows"></div><output id="out"></output></section>
<p>A OpenAI publicou as taxas de acerto. Os tempos foram relatados na <a href="https://www.youtube.com/watch?v=k55Ol4E_hFY&amp;t=342s">terceira análise da série, aos 5min42s</a>. KernelGen 1P mede programação de rotinas de alto desempenho. Os tempos são médias usadas como cenário, sem garantia de prazo. Compare também com repetir o esforço máximo dentro da mesma janela.</p>
<script>function draw(){let [a,b,c,d]=[[67.3,78.5,44,780],[60.8,76.5,39,1164]][tipo.selectedIndex];rows.innerHTML=['Máximo','Persistente'].map((m,i)=>'<article>'+m+' · '+[a,b][i]+'% · '+[c,d][i]+' min<i style="width:'+[a,b][i]+'%"></i></article>').join('');out.textContent=!h.validity.valid||!h.value?'Informe um prazo válido.':'+'+(b-a).toFixed(1)+' pontos percentuais · '+(d/c).toFixed(1)+'× o tempo. '+(h.value*60>=d?'Ambos cabem na janela média.':h.value*60>=c?'Só o máximo cabe na janela média.':'Nenhum cabe na janela média.')}document.oninput=draw;draw()</script><footer>ARCKHÉ AI · Estudo de 12/12/2026 · <a href="https://openai.com/index/introducing-gpt-6-3-astra/">Dados e anúncio da OpenAI</a></footer></main></html>
```
