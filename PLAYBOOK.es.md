# Construir desde cero · ¿Cuánto vale esperar?

Compara el aumento de la tasa de aciertos con el tiempo indicado. Prueba con un plazo que encaje en tu rutina.

```text
Haz una predicción → kit/index.html → Mira el resultado en el kit → Comprueba el límite
```

## Construcción

Crea una carpeta vacía. Guarda en ella el bloque completo de abajo como index.html. Abre el archivo en el navegador. Si prefieres reconstruir la página en lugar de copiarla, dale a tu agente la solicitud de abajo y el bloque de código como referencia. Los datos de la página ya están incluidos en el código. Para que funcionen los enlaces a las hojas de cálculo, guarda los archivos de la lista de descargas en la misma carpeta.

1. Crea kit/index.html con un selector de escenarios y un campo para las horas. Copia los cuatro pares de puntuación y tiempo de la solicitud de abajo. Convierte el plazo a minutos multiplicándolo por 60. Comprueba que ocho horas equivalgan a 480 minutos.
2. Resta las puntuaciones y divide el tiempo mayor entre el menor. Compara cada duración con el plazo. En Matemáticas, el resultado esperado es de 11,2 puntos porcentuales y aproximadamente 17,7 veces el tiempo. En KernelGen, comprueba el límite de 19,4 horas.

## 1 · 🧠 Abre el ejemplo en el navegador

Copia el ejemplo de abajo para crear la página. Para obtener la versión lista para usar, ve al repositorio. Ejecuta el comando localmente desde la raíz del proyecto. Abre la dirección que aparece abajo.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-persistencia.git
cd astra63-persistencia
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Construcción

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. La diferencia es de 11,2 puntos porcentuales. El promedio de 13 horas indicado en el ejemplo equivale a casi 18 veces los 44 minutos iniciales. Prueba con un plazo de 8 horas y luego con uno de 14. El segundo plazo cubre el tiempo promedio del ejemplo matemático. No garantiza el resultado en tu tarea.
- [guia/es/index.html](guia/es/index.html) · Paso a paso
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Solicitud para el agente

> Compara los modos máximo y persistente. En Matemáticas, 67,3% en 44 minutos y 78,5% en 780 minutos. En KernelGen, 60,8% en 39 minutos y 76,5% en 1164 minutos. Calcula la mejora en puntos porcentuales y cuántas veces aumenta el tiempo. ¿Qué promedio se puede alcanzar en 8 horas?

## 4 · ⚙️ Prueba de aceptación

En matemáticas, introduce 8 horas. Solo el escenario de esfuerzo máximo cabe en ese plazo. Cambia a 14 horas y compara.

| Escenario | Resultado | Interpretación |
|---|---|---|
| Matemáticas|67,3% → 78,5%|+11,2 puntos |
| KernelGen 1P|60,8% → 76,5%|+15,7 puntos |

## 5 · 🧠 Límites

Las evaluaciones usan problemas difíciles seleccionados. Compara el resultado con varios intentos breves que quepan en el mismo plazo y registra la primera respuesta aceptable. 
<!-- local-kit -->
## Código completo

> Crea una página HTML independiente con los datos y las interacciones de la referencia. Usa únicamente HTML, CSS y JavaScript locales. Antes de terminar, ejecuta la prueba de aceptación de abajo en pantallas pequeñas y grandes.

Archivos para descargar · [index.html](kit/index.html)

```html
<!doctype html><html lang="pt-BR"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Quanto vale esperar?</title><style>
*{box-sizing:border-box}body{background:#0c0c10;color:#f7f6f1;font:18px/1.5 system-ui;margin:0}main{max-width:1020px;margin:auto;padding:4vw 5vw}header{display:flex;justify-content:space-between;border-bottom:1px solid #3a3a40;padding-bottom:14px;font:700 14px monospace;letter-spacing:1px}a,strong,output,b{color:#facc15}h1{font:800 clamp(36px,6vw,70px)/1.05 Sora,system-ui;letter-spacing:-.045em;margin:48px 0 15px}p{max-width:720px;color:#c6c8cf}section{margin:24px 0;background:#18191f;border-radius:18px;padding:clamp(14px,3vw,32px)}label{display:inline-grid;grid-template-columns:minmax(0,1fr);gap:6px;margin:5px 12px 10px 0;max-width:calc(100% - 12px)}button,select,input{font:inherit;min-width:0;max-width:100%;border:1px solid #696970;background:#272932;color:white;padding:10px;border-radius:8px}input{width:110px}button{cursor:pointer;background:#facc15;color:#111;font-weight:700}article{border-bottom:1px solid #424249;padding:16px 0}i{display:block;border-radius:6px;height:9px;margin-top:10px;background:linear-gradient(90deg,#51c9c2,#facc15)}output{display:block;font-size:clamp(21px,3vw,30px);font-weight:bold;margin:18px 0}small,footer{color:#acb0b9;font-size:15px}canvas{display:block;width:100%}summary{cursor:pointer}footer{padding:14px 0}a{overflow-wrap:anywhere}button:focus-visible{outline:3px solid white}
</style><main><header><span>ARCKHÉ AI / ASTRA</span><span>03 — 04</span></header><h1>Quanto vale esperar?</h1><p>Compare o ganho de acerto com o tempo relatado. Experimente um prazo que faça sentido na sua rotina.</p><section><label>Experimento<select id="tipo"><option>Pesquisa matemática</option><option>KernelGen 1P</option></select></label><label>Prazo em horas<input type="number" id="h" min="0" step=".1" value="8"></label><div id="rows"></div><output id="out"></output></section>
<p>A OpenAI publicou as taxas de acerto. Os tempos foram relatados na <a href="https://www.youtube.com/watch?v=k55Ol4E_hFY&amp;t=342s">terceira análise da série, aos 5min42s</a>. KernelGen 1P mede programação de rotinas de alto desempenho. Os tempos são médias usadas como cenário, sem garantia de prazo. Compare também com repetir o esforço máximo dentro da mesma janela.</p>
<script>function draw(){let [a,b,c,d]=[[67.3,78.5,44,780],[60.8,76.5,39,1164]][tipo.selectedIndex];rows.innerHTML=['Máximo','Persistente'].map((m,i)=>'<article>'+m+' · '+[a,b][i]+'% · '+[c,d][i]+' min<i style="width:'+[a,b][i]+'%"></i></article>').join('');out.textContent=!h.validity.valid||!h.value?'Informe um prazo válido.':'+'+(b-a).toFixed(1)+' pontos percentuais · '+(d/c).toFixed(1)+'× o tempo. '+(h.value*60>=d?'Ambos cabem na janela média.':h.value*60>=c?'Só o máximo cabe na janela média.':'Nenhum cabe na janela média.')}document.oninput=draw;draw()</script><footer>ARCKHÉ AI · Estudo de 12/12/2026 · <a href="https://openai.com/index/introducing-gpt-6-3-astra/">Dados e anúncio da OpenAI</a></footer></main></html>
```
