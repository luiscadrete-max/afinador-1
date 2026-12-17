[27_Afinador_voces_colores.html](https://github.com/user-attachments/files/36495123/27_Afinador_voces_colores.html)
# afinador-1
afinador musical voces
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Mi afinador de voces · Versión 27</title>
<style>
:root{--blue:#168eae;--dark:#123f50;--gold:#fff2a0;--paper:#f1f7f8;--line:#c8dce1}
*{box-sizing:border-box}body{margin:0;background:var(--paper);font-family:Arial,Helvetica,sans-serif;color:#173b47}
header{background:#087f9d;color:white;padding:16px 22px;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
h1{font-size:clamp(22px,3vw,31px);margin:0}header small{opacity:.9}
main{max-width:1250px;margin:18px auto;padding:0 15px;display:grid;grid-template-columns:minmax(0,1.55fr) minmax(290px,.85fr);gap:16px}
.panel{background:white;border-radius:15px;padding:17px;box-shadow:0 3px 14px #143a4a12}
.stage{height:590px;position:relative;overflow:hidden;border-radius:13px;background:linear-gradient(145deg,#27a4c0,#087b9b)}
.stage:before{content:"";position:absolute;inset:0;background:repeating-linear-gradient(130deg,transparent 0 42px,#ffffff0b 43px 45px,transparent 46px 90px);pointer-events:none}
#board{position:absolute;inset:0;touch-action:none}
.note{position:absolute;width:62px;height:62px;border-radius:50%;display:flex;align-items:center;justify-content:center;background:#fff2a0;color:#154657;font-weight:bold;font-size:17px;border:3px solid #fff9d1;box-shadow:0 3px 9px #06485a55;cursor:grab;user-select:none;touch-action:none;transform:translate(-50%,-50%);z-index:2}
.note:active{cursor:grabbing}.note.selected{outline:4px solid white;box-shadow:0 0 0 8px #ffffff55,0 5px 16px #06485a77;z-index:4}.note.active{background:#fff;color:#087f9d;box-shadow:0 0 0 9px #fff5,0 0 28px white}
.controls{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
button{border:0;border-radius:9px;padding:10px 14px;background:#087f9d;color:white;font-size:14px;font-weight:bold;cursor:pointer}
button.secondary{background:#e5f1f4;color:#174e5d}button.stop{background:#a43d3d}button:disabled{opacity:.45;cursor:not-allowed}
label{display:block;font-weight:bold;margin:12px 0 5px;font-size:14px}
input,select{width:100%;padding:9px;border:1px solid #b8cbd1;border-radius:8px;font:inherit;background:white;color:#163844}
input[type=range]{padding:0;accent-color:#087f9d}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.help{font-size:12px;color:#52717a;line-height:1.45}.status{font-weight:bold;color:#087f9d;margin-top:10px;min-height:20px}
.saved{display:flex;gap:8px}.saved select{flex:1}
.selected-info{background:#edf6f8;border-radius:10px;padding:10px;margin-top:12px}
footer{max-width:1250px;margin:0 auto 20px;padding:0 15px;color:#58717a;font-size:12px}
@media(max-width:850px){main{grid-template-columns:1fr}.stage{height:490px}}
.stage{height:auto!important;aspect-ratio:16/9;container-type:inline-size;background:linear-gradient(140deg,#11304a,#105765)}
.note{width:var(--d);height:var(--d);font-size:calc(var(--d)*.245);border:1px solid #fff9;padding:0}
.note.right{background:#96e8e2}.note.active{background:#ff763d;color:#181e30;outline:3px solid white;box-shadow:0 0 22px #ffae58}
.note.selected{outline-width:2px;box-shadow:0 0 0 4px #ffffff55}
#mode{width:auto}main{grid-template-columns:minmax(0,1.8fr) minmax(330px,1fr)}
@media(max-width:900px){main{grid-template-columns:1fr}}

.note,.note.right,.note.active{background:none;border:0;box-shadow:none;border-radius:0;color:#fff2a0;font-size:clamp(10px,1.15cqw,20px);width:auto;height:auto;outline:none;padding:2px}.note.right{color:#96e8e2}.note.selected{outline:none;text-decoration:underline;box-shadow:none}.note.active{color:white;text-decoration:none}
body.perform main{display:block;max-width:none;margin:0;padding:0}body.perform main>section:nth-child(2),body.perform header,body.perform footer,body.perform main h2,body.perform .help,body.perform #one,body.perform #auto,body.perform #status{display:none}body.perform main>section:first-child{padding:0;background:#11304a;border-radius:0;min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center}body.perform .stage{width:min(100vw,calc((100vh - 65px)*16/9));border-radius:0}body.perform .note{visibility:visible;font-size:clamp(12px,1.65cqw,30px);opacity:.65;cursor:default}body.perform .note.active{visibility:visible;opacity:1;color:white;text-shadow:0 0 12px #fff;font-size:clamp(12px,1.65cqw,30px);z-index:5}body.perform .note.selected{text-decoration:none}body.perform .controls{justify-content:center;margin:8px}#back,#full{display:none}body.perform #back,body.perform #full{display:inline-block}body.perform #show{display:none}
body.perform #voiceTools{display:none}body:not(.perform) .note.locked{opacity:.45;cursor:default;pointer-events:none}.selection-box{position:absolute;border:1px solid white;background:#ffffff25;pointer-events:none;z-index:10}body:not(.perform) .note.selected{background:#ffffff30;outline:1px solid white} 
/* V14: círculo únicamente durante el sonido, sin alterar la posición. */
.note.active::after{content:"";position:absolute;left:50%;top:50%;width:2.1em;height:2.1em;transform:translate(-50%,-50%);border:2px solid white;border-radius:50%;pointer-events:none;box-sizing:border-box;box-shadow:0 0 7px #ffffff80}

/* Cuadrícula de referencia, únicamente durante la edición. */
body:not(.perform) .stage:before {
  background-image: linear-gradient(to right, rgba(255,255,255,.13) 1px, transparent 1px), linear-gradient(to bottom, rgba(255,255,255,.13) 1px, transparent 1px);
  background-size: 20px 20px;
  background-position: center center;
  pointer-events: none;
}
body.perform .stage:before { background: none; }
body.perform #pageTools{color:white;flex-wrap:wrap} body.perform .stage{width:min(100vw,calc((100vh - 135px)*16/9))} #pageTools[hidden]{display:none!important}
/* Tamaño adaptable al número de compases y a la densidad de la página. */
#board.paged .note {font-size:clamp(7px,var(--pitch-font),36px)}
body.perform #board.paged .note,body.perform #board.paged .note.active {font-size:clamp(8px,calc(var(--pitch-font)*1.25),52px)}
body.perform main>section:first-child{min-height:100dvh;justify-content:center;overflow:auto}
body.perform .stage{flex-shrink:0;width:min(100vw,calc((100dvh - 155px)*16/9));max-width:100vw}
body.perform .controls{flex-shrink:0}
/* V24: la reproducción ocupa todo el área visible, sin márgenes ni proporción fija. */
body.perform{overflow:hidden;background:#11304a}
body.perform main{position:fixed;inset:0;width:100%;height:100%;max-width:none}
body.perform main>section:first-child{width:100%;height:100%;min-height:0;overflow:hidden;justify-content:flex-start;gap:0;box-shadow:none}
body.perform .stage{flex:1 1 0;min-height:0;width:100%;max-width:none;height:auto!important;aspect-ratio:auto!important;border-radius:0}
body.perform .controls{flex:0 0 auto;margin:3px 4px;gap:5px;max-width:100%;align-items:center}
body.perform .controls button{padding:6px 9px;font-size:12px}
body.perform .controls label{font-size:11px}
body.perform .controls select{padding:4px;font-size:12px}
body.perform #pageTools{order:1}
body.perform .stage{order:0}
body.perform .stage + .controls{order:2}

body.perform main>section:first-child{position:fixed;inset:0;display:block;width:100vw;height:100dvh;padding:0;margin:0}
body.perform .stage{position:absolute;inset:0;width:100%!important;height:100%!important;max-width:none;aspect-ratio:auto!important}
body.perform #pageTools,body.perform .stage + .controls{position:absolute;z-index:20;left:0;right:0;margin:0;padding:4px;background:#11304ae8;justify-content:center}
body.perform #pageTools{top:0}body.perform .stage + .controls{bottom:0}
body.perform.clean #pageTools,body.perform.clean .stage + .controls{display:none!important}
#restoreControls{display:none}body.perform.clean #restoreControls{display:block;position:fixed;right:8px;bottom:8px;z-index:30;opacity:.65}
#hideControls{display:none}body.perform #hideControls{display:inline-block}

/* V26: colores inspirados en el vídeo original. */
.stage, body.perform .stage {background:#269bb9;}
body.perform, body.perform main>section:first-child {background:#269bb9;}
body.perform #pageTools, body.perform .stage + .controls {background:#167e99ed;}
body:not(.perform) .stage:before {background-image:linear-gradient(to right,#ffffff16 1px,transparent 1px),linear-gradient(to bottom,#ffffff16 1px,transparent 1px);}
.note, body.perform .note {color:#fff1b0;}
.note.right, body.perform .note.right {color:#ffda79;}
body.perform .note {opacity:1;}
.note.active, body.perform .note.active {color:#fffbd5;text-shadow:0 0 9px #fff3a0;}
.note.active::after {border-color:#fffbd5;box-shadow:0 0 12px #fff3a0;}
/* V27: colores independientes para cada voz, también durante la reproducción. */
.note, body.perform .note, .note.active, body.perform .note.active {color:#fff19a;}
.note.right, body.perform .note.right, .note.right.active, body.perform .note.right.active {color:#a5ffd5;}
.note.active, body.perform .note.active {text-shadow:0 0 9px currentColor;}
.note.active::after, .note.right.active::after {border-color:currentColor;box-shadow:0 0 12px currentColor;}
</style>
</head>
<body>
<header><div><h1>Mi afinador de voces</h1><small>Diseña, escucha y guarda tus ejercicios de afinación</small></div><small>Aplicación local · No necesita Internet</small></header>
<main>
<section class="panel">
  <h2 style="margin:0 0 10px">Pirámide a dos voces</h2>
  <div id="voiceTools" class="controls" style="margin:0 0 10px"><label style="margin:0">Seleccionar notas de <select id="editVoice"><option value="0">Ambas voces</option><option value="1">Primera voz</option><option value="2">Segunda voz</option></select></label><button id="allVoice" class="secondary">Seleccionar toda la voz</button><button id="clearVoice" class="secondary">Quitar selección</button><button id="copyNotes" class="secondary">Copiar notas</button><button id="pasteNotes" class="secondary">Pegar notas</button><button id="undoEdit" class="secondary" disabled>↶ Atrás</button><button id="redoEdit" class="secondary" disabled>↷ Rehacer</button></div><div class="controls" id="pageTools"><label style="margin:0;color:inherit">Compases por página <select id="pageSize"><option>2</option><option>4</option><option selected>8</option><option>12</option><option>16</option></select></label><button id="prevPage" class="secondary">◀ Anterior</button><span id="pageLabel" style="align-self:center"></span><button id="nextPage" class="secondary">Siguiente ▶</button></div><div class="stage"><div id="board" aria-label="Notas independientes: arrástralas con el ratón"></div></div>
  <div class="controls">
    <select aria-label="Voces" id="mode"><option value="0">Las dos voces</option><option value="1">Voz 1 · Superior</option><option value="2">Voz 2 · Inferior</option></select><label style="margin:0">Volumen voz 1 <input id="vol1" type="range" min="0" max="100" value="80"></label><label style="margin:0">Volumen voz 2 <input id="vol2" type="range" min="0" max="100" value="80"></label><button id="play">▶ Reproducir</button><button id="stop" class="stop">■ Detener</button>
    <button id="show">Pantalla de reproducción</button><button id="back" class="secondary">Volver a editar</button><button id="hideControls" class="secondary">Ocultar controles</button><button id="full" class="secondary">Pantalla completa</button><button id="one" class="secondary">♪ Escuchar nota seleccionada</button>
    <button id="auto" class="secondary">↗ Ordenar por tono / pirámide</button>
  </div>
  <p class="help">Selecciona varias notas arrastrando un rectángulo desde un espacio vacío, o con Ctrl + clic. Después arrastra una de ellas para mover el grupo.</p><div class="status" id="status">Selecciona una nota para editarla o arrástrala a otra posición.</div>
  <p class="help">La voz 1 está arriba y la voz 2 debajo. Ambas suben y bajan de izquierda a derecha. Haz clic para editar o arrastra para mover. La posición visual no cambia el orden de los niveles.</p>
</section>
<section class="panel">
  <h2 style="margin:0 0 4px">Editar ejercicio</h2>
  <div class="row">
    <div><label for="rows">Niveles</label><input id="rows" type="number" min="1" max="9999" value="27"></div>
    <div><label for="tempo">Velocidad (pulsos/min)</label><input id="tempo" type="number" min="20" max="240" value="60"></div>
  </div>
  <div class="row">
    <div><label for="vertical">Separación vertical</label><input id="vertical" type="range" min="65" max="145" value="145"></div>
    <div><label for="horizontal">Separación horizontal</label><input id="horizontal" type="range" min="65" max="150" value="150"></div>
  </div>
  <div class="row">
    <div><label for="octave">Octava inicial</label><select id="octave"><option value="2">DO2</option><option value="3" selected>DO3</option><option value="4">DO4</option><option value="5">DO5</option><option value="6">DO6</option></select></div>
    <div><label for="duration">Duración inicial</label><select id="duration"><option value="0.5">Media duración</option><option value="0.75" selected>75 %</option><option value="1">Completa</option></select></div>
  </div>
  <div class="controls"><label for="harmony">Armonía de la nueva pirámide</label><select id="harmony"><option value="third" selected>Terceras (MI + DO)</option><option value="unison">Unísono (DO + DO)</option></select><button id="make" class="secondary">Nueva pirámide</button><button id="add">+ Añadir nota</button><button id="remove" class="secondary">Borrar notas seleccionadas</button></div>
  <div class="controls"><button id="importXML">Importar partitura MusicXML</button><input id="xmlFile" type="file" accept=".xml,.musicxml,.mxl"></div><p class="help">Importa hasta dos voces de un archivo XML, MusicXML o MXL. Elige voces y compases. Las notas importadas se colocan según su altura musical, en franjas separadas por voz. Puedes moverlas libremente.</p><div id="importOptions" hidden class="selected-info"><strong>Seleccionar compases y voces</strong><label>Compases (ejemplo: 1-8)</label><input id="importRange"><label>Primera voz</label><select id="importFirst"></select><label>Segunda voz</label><select id="importSecond"></select><button id="applyImport" style="margin-top:10px">Cargar notas seleccionadas</button><p id="importMessage" class="help"></p></div><div class="selected-info">
    <strong>Nota seleccionada</strong>
    <div class="row">
      <div><label for="pitch">Nota musical</label><select id="pitch">
        <option>DO</option><option>DO#</option><option>REb</option><option>RE</option><option>RE#</option><option>MIb</option><option>MI</option><option>FA</option><option>FA#</option><option>SOLb</option><option>SOL</option><option>SOL#</option><option>LAb</option><option>LA</option><option>LA#</option><option>SIb</option><option>SI</option>
      </select></div>
      <div><label for="noteOctave">Octava</label><select id="noteOctave"><option>2</option><option>3</option><option selected>4</option><option>5</option><option>6</option><option>7</option><option>8</option></select></div>
    </div>
    <label for="noteDuration">Duración de esta nota</label><select id="noteDuration"><option value="0.5">½ pulso</option><option value="0.75">¾ de pulso</option><option value="1">1 pulso</option><option value="1.5">1½ pulsos</option><option value="2">2 pulsos</option><option value="4">4 pulsos</option></select>
    <p class="help" id="selectionHelp">Haz clic en una nota para seleccionarlo.</p>
  </div>
  <label for="savedName">Nombre del ejercicio</label><input id="savedName" value="Mi ejercicio">
  <div class="controls"><button id="save">Guardar ejercicio</button></div>
  <label for="saved">Ejercicios guardados</label>
  <div class="saved"><select id="saved"><option value="">Selecciona un ejercicio</option></select><button id="load" class="secondary">Cargar</button></div>
  <p class="help">Los ejercicios se guardan en este ordenador, en este navegador.</p>
</section>
</main><button id="restoreControls">Mostrar controles</button>
<footer>Conecta los altavoces del ordenador para que el grupo escuche los ejercicios. La primera vez, pulsa Reproducir para activar el sonido.</footer>
<script>
const semis={DO:0,'DO#':1,RE:2,'RE#':3,MI:4,FA:5,'FA#':6,SOL:7,'SOL#':8,LA:9,'LA#':10,SI:11,'REb':1,'MIb':3,'SOLb':6,'LAb':8,'SIb':10};
const board=document.getElementById('board'),statusEl=document.getElementById('status');
let group=new Set();
let notes=[],selectedId=null,playing=false,stopFlag=false,audio=null,osc=null,gain=null,playToken=0;let voiceGains={};
const uid=()=>Math.random().toString(36).slice(2,10);
function makeNote(pitch='DO',octave=4,x=50,y=20,duration=.75){return{id:uid(),pitch,octave,x,y,duration}}
const $=id=>document.getElementById(id);
function fresh(v,i){
 const scale=['DO','RE','MI','FA','SOL','LA','SI'];
 const base=Math.min(i,Math.max(0,+$('rows').value-1-i),13);
 const k=base+(v===1&&$('harmony').value==='third'?2:0);
 return {...makeNote(scale[k%7],+$('octave').value+Math.floor(k/7),50,50,+$('duration').value),v,i}
}
function layoutPyramid(){
 stop();let count=Math.min(9999,Math.max(1,Math.round(+$('rows').value)||27));$('rows').value=count;
 group.clear();notes=[];for(let i=0;i<count;i++)for(let v of [1,2])notes.push(fresh(v,i));
 selectedId=notes[0].id;arrange()
}
let page=0;
function pageInfo(){const ns=notes.filter(n=>Number.isFinite(n.measure));if(!ns.length)return null;const first=Math.min(...ns.map(n=>n.rangeFirst??n.measure)),last=Math.max(...ns.map(n=>n.rangeEnd??n.measure)),size=+$('pageSize').value;return {first,last,size,count:Math.ceil((last-first+1)/size)}}
function pageOf(n,p=pageInfo()){return p?Math.max(0,Math.floor((n.measure-p.first)/p.size)):0}
function visibleNotes(){const p=pageInfo();return p?notes.filter(n=>pageOf(n,p)===page):notes}
function pageStart(k,p=pageInfo()){return Math.min(...notes.filter(n=>pageOf(n,p)>=k&&Number.isFinite(n.onset)).map(n=>n.onset),Infinity)}
function changePage(k){if(playing)return;page=k;group.clear();selectedId=null;render()}
function levels(){return Math.max(1,...notes.map(n=>n.i+1))}
function arrange(){
 const p=pageInfo();if(p){
  const midi=n=>(Number(n.octave)+1)*12+semis[n.pitch];
  const ranges={};for(const v of [1,2]){const ns=notes.filter(n=>n.v===v);if(ns.length){const lo=Math.min(...ns.map(midi)),hi=Math.max(...ns.map(midi));ranges[v]={mid:(lo+hi)/2,span:Math.max(12,hi-lo)};}}
  const two=!!(ranges[1]&&ranges[2]);
  for(let k=0;k<p.count;k++){
   const ns=notes.filter(n=>pageOf(n,p)===k),ts=[...new Set(ns.map(n=>n.onset))].sort((a,b)=>a-b),cols=Math.min(16,Math.max(1,ts.length)),bands=Math.max(1,Math.ceil(ts.length/cols));
   for(const n of ns){const i=ts.indexOf(n.onset),r=ranges[n.v],h=90/bands,center=two?(n.v===1?.26:.74):.5,depth=two?.40:.82;n.x=6+(i%cols)*88/Math.max(1,cols-1);n.y=5+Math.floor(i/cols)*h+h*(center-(midi(n)-r.mid)/r.span*depth*Number($('vertical').value)/145);}
  }render();return;
 }
 let l=levels();$('rows').value=l;
 for(let n of notes){
 let t=l===1?0:n.i/(l-1);
 if(l>29){const cols=24, bands=Math.ceil(l/cols);n.x=5+(n.i%cols)*90/(cols-1);n.y=5+(Math.floor(n.i/cols)+(n.v===2?.55:0))*90/bands;continue;}
 n.x=50+(t-.5)*88*$('horizontal').value/150; n.x=Math.max(4,Math.min(96,n.x));
 n.y=77+(n.v===2?9:0)-(1-Math.abs(2*t-1))*65*$('vertical').value/145
 }
 board.parentElement.style.aspectRatio=l>29?'16 / '+Math.max(9,Math.ceil(l/24)*1.5):'16 / 9';render();statusEl.textContent='Las notas alineadas verticalmente suenan juntas, de izquierda a derecha.'
}
function eligible(n){return n && (!$('editVoice').value || +$('editVoice').value===0 || n.v===+$('editVoice').value)}
function render(){
 const p=pageInfo();page=Math.max(0,Math.min(page,(p?.count||1)-1));$('pageTools').hidden=!p;$('pageLabel').textContent=p?`Página ${page+1}/${p.count} · Compases ${p.first+page*p.size}–${Math.min(p.last,p.first+(page+1)*p.size-1)}`:'';$('prevPage').disabled=playing||page===0;$('nextPage').disabled=playing||!p||page>=p.count-1;
 board.parentElement.style.aspectRatio=p?'16 / 9':levels()>29?'16 / '+Math.max(9,Math.ceil(levels()/24)*1.5):'16 / 9';
 group=new Set([...group].filter(id=>visibleNotes().some(n=>n.id===id&&eligible(n)))); if(selectedId&&!eligible(visibleNotes().find(n=>n.id===selectedId)))selectedId=null; if(selectedId&&!group.has(selectedId))group=new Set([selectedId]); if(!selectedId)selectedId=[...group][0]||null;
 board.classList.toggle('paged',!!p);
 if(p){
  const count=new Set(visibleNotes().map(n=>n.onset)).size;
  const preferred=1.65*Math.sqrt(8/p.size);
  const densityLimit=Math.min(88/Math.max(1,Math.min(16,count)-1)/2.65, 8/Math.max(1,Math.ceil(count/16)));
  board.style.setProperty('--pitch-font',Math.min(preferred,densityLimit,3.8)+'cqw');
 }
 board.innerHTML='';
board.style.setProperty('--d',Math.min(12,44*$('vertical').value/145/Math.max(1,levels()-1)*Math.sqrt(1+(.75*$('horizontal').value/150/($('vertical').value/145))**2)*.84)+'cqw');
 visibleNotes().forEach(n=>{const el=document.createElement('div');el.className='note'+(group.has(n.id)?' selected':'');if(n.v===2)el.classList.add('right');if(!eligible(n))el.classList.add('locked');el.dataset.id=n.id;el.textContent=n.pitch;el.style.left=n.x+'%';el.style.top=n.y+'%';el.title='Arrastra para mover · Ctrl + clic para seleccionar varias';el.addEventListener('pointerdown',e=>dragStart(e,n.id));board.appendChild(el)});
 updateEditor();
}
function selectNote(id){if(playing)return;selectedId=id;render()}
function updateEditor(){const n=notes.find(x=>x.id===selectedId);const disabled=!n;['pitch','noteOctave','noteDuration','remove','one'].forEach(id=>document.getElementById(id).disabled=disabled);if(!n){document.getElementById('selectionHelp').textContent='No hay ninguna nota seleccionada.';return}document.getElementById('pitch').value=n.pitch;document.getElementById('noteOctave').value=n.octave;const ds=$('noteDuration');if(![...ds.options].some(o=>+o.value===n.duration)){const o=new Option(n.duration+' pulsos',n.duration);ds.add(o)}ds.value=n.duration;document.getElementById('selectionHelp').textContent=`Voz ${n.v} · Nivel ${n.i+1} · ${n.pitch}${n.octave}. Puedes cambiarla sin modificar las demás.`}
function paintSelection(){board.querySelectorAll('.note').forEach(el=>el.classList.toggle('selected',group.has(el.dataset.id)));updateEditor();if(group.size>1)$('selectionHelp').textContent=group.size+' notas seleccionadas. Arrastra una para mover todas o pulsa Supr para borrarlas.'}
function dragStart(e,id){if(!eligible(notes.find(n=>n.id===id)))return;if(playing||document.body.classList.contains('perform')||e.button!==0)return;e.preventDefault();e.stopPropagation();if(e.ctrlKey||e.shiftKey){if(group.has(id))group.delete(id);else group.add(id);selectedId=group.has(id)?id:[...group][0]||null;paintSelection();return}if(!group.has(id))group=new Set([id]);selectedId=id;paintSelection();const el=e.currentTarget,rect=board.getBoundingClientRect(),x=e.clientX,y=e.clientY;const items=notes.filter(n=>group.has(n.id)).map(n=>({n,x:n.x,y:n.y,el:board.querySelector('[data-id="'+n.id+'"]')}));el.setPointerCapture(e.pointerId);const move=ev=>{let dx=(ev.clientX-x)/rect.width*100,dy=(ev.clientY-y)/rect.height*100;dx=Math.max(4-Math.min(...items.map(p=>p.x)),Math.min(96-Math.max(...items.map(p=>p.x)),dx));dy=Math.max(3-Math.min(...items.map(p=>p.y)),Math.min(97-Math.max(...items.map(p=>p.y)),dy));for(const p of items){p.n.x=p.x+dx;p.n.y=p.y+dy;p.el.style.left=p.n.x+'%';p.el.style.top=p.n.y+'%'}};const end=()=>{el.removeEventListener('pointermove',move);el.removeEventListener('pointerup',end);el.removeEventListener('pointercancel',end)};el.addEventListener('pointermove',move);el.addEventListener('pointerup',end);el.addEventListener('pointercancel',end)}
board.addEventListener('pointerdown',e=>{if(e.target!==board||playing||document.body.classList.contains('perform')||e.button!==0)return;e.preventDefault();const r=board.getBoundingClientRect(),x=e.clientX-r.left,y=e.clientY-r.top,base=e.ctrlKey||e.shiftKey?new Set(group):new Set();const box=document.createElement('div');box.className='selection-box';board.append(box);board.setPointerCapture(e.pointerId);const move=ev=>{const xx=ev.clientX-r.left,yy=ev.clientY-r.top,l=Math.min(x,xx),t=Math.min(y,yy),w=Math.abs(xx-x),h=Math.abs(yy-y);Object.assign(box.style,{left:l+'px',top:t+'px',width:w+'px',height:h+'px'});group=new Set(base);for(const n of visibleNotes()){const nx=n.x*r.width/100,ny=n.y*r.height/100;if(eligible(n)&&nx>=l&&nx<=l+w&&ny>=t&&ny<=t+h)group.add(n.id)}selectedId=[...group][0]||null;paintSelection()};const end=()=>{box.remove();board.removeEventListener('pointermove',move);board.removeEventListener('pointerup',end);board.removeEventListener('pointercancel',end)};move(e);board.addEventListener('pointermove',move);board.addEventListener('pointerup',end);board.addEventListener('pointercancel',end)});
function addNote(){
 let v=+$('editVoice').value||notes.find(n=>n.id===selectedId)?.v||1,i=0;
 while(notes.some(n=>n.v===v&&n.i===i))i++;
 if(i>=9999){statusEl.textContent='Esta voz ya tiene 9999 niveles.';return}
 let n=fresh(v,i);const p=pageInfo();if(p){n.measure=p.first+page*p.size;n.rangeFirst=p.first;n.rangeEnd=p.last;n.onset=Math.max(0,...visibleNotes().map(n=>n.onset+n.duration));}notes.push(n);selectedId=n.id;arrange()
}
function freq(n){let midi=(Number(n.octave)+1)*12+semis[n.pitch];return 440*Math.pow(2,(midi-69)/12)}
function stop(){
 playToken++;playing=false;if(gain)gain.disconnect();
 document.querySelectorAll('main input,main select,main button').forEach(b=>b.disabled=false);
 render();if(window.editHistoryReady) historyButtons();statusEl.textContent='Reproducción detenida.'
}
async function play(single=false){
 stop();const token=playToken;
 const p=pageInfo(),startPage=page,offset=p&&!single?pageStart(page,p):0;
 const list=notes.filter(n=>(!p||single||pageOf(n,p)>=startPage)&&(single?n.id===selectedId:!+$('mode').value||n.v===+$('mode').value));
 if(!list.length){statusEl.textContent='No hay notas en esta voz.';return}
 playing=true;
 document.querySelectorAll('main input,main select,main button').forEach(b=>b.disabled=!['stop','back','full','hideControls','vol1','vol2'].includes(b.id));
 try{
 audio??=new AudioContext();await audio.resume();if(token!==playToken)return;
 gain=audio.createGain();gain.connect(audio.destination);
 voiceGains={};for(const v of [1,2]){const channel=audio.createGain();channel.gain.value=+$('vol'+v).value/100;channel.connect(gain);voiceGains[v]=channel}
 let beat=60/Math.min(240,Math.max(20,+$('tempo').value||60)),origin=audio.currentTime+.04,events=[];
 // La posición horizontal determina el instante común de ambas voces.
 const ordered=[...list].sort((a,b)=>a.x-b.x), columns=[];
 for(const n of ordered){let c=columns[columns.length-1];if(!c||Math.abs(n.x-c.x)>0.8){c={x:n.x,notes:[]};columns.push(c)}c.notes.push(n)}
 let start=origin;
  const timed=!single&&list.every(n=>Number.isFinite(n.onset));
  if(timed){columns.length=0;for(const n of list){let c=columns.find(c=>c.onset===n.onset);if(!c){c={onset:n.onset,notes:[]};columns.push(c)}c.notes.push(n)}}
 for(const c of columns){
 if(timed)start=origin+beat*(c.onset-offset);
 for(const n of c.notes){
 let end=start+beat*n.duration,o=audio.createOscillator(),g=audio.createGain();
 o.type='triangle';o.frequency.value=freq(n);o.connect(g);g.connect(voiceGains[n.v]);
 let attack=Math.min(.015,(end-start)/4),release=Math.min(.04,(end-start)/4);
 g.gain.setValueAtTime(0,start);g.gain.linearRampToValueAtTime(.17,start+attack);g.gain.setValueAtTime(.17,end-release);g.gain.linearRampToValueAtTime(0,end);
 o.start(start);o.stop(end);events.push({n,start,end,el:board.querySelector('[data-id="'+n.id+'"]')});
 }
 if(!timed)start+=beat*Math.max(1,...c.notes.map(n=>n.duration));
 }
 function tick(){
 if(token!==playToken)return;
 let t=audio.currentTime,labels=[];
 if(p&&!single){let k=startPage;for(let j=startPage+1;j<p.count;j++){if(t>=origin+beat*(pageStart(j,p)-offset))k=j;}if(k!==page){page=k;render();for(const id of ['pitch','noteOctave','noteDuration','remove','one'])$(id).disabled=true;}}
 for(let e of events){let on=t>=e.start&&t<e.end;board.querySelector('[data-id="'+e.n.id+'"]')?.classList.toggle('active',on);if(on)labels.push('Voz '+e.n.v+' · '+e.n.pitch)}
 statusEl.textContent=labels.join('   +   ')||'…';
 if(t<Math.max(...events.map(e=>e.end)))requestAnimationFrame(tick);
 else{stop();statusEl.textContent='Reproducción terminada.'}
 }
 tick()
 }catch(err){stop();statusEl.textContent='No se pudo iniciar el sonido. Prueba a abrir el archivo en Edge.'}
}
document.getElementById('pitch').onchange=e=>{let n=notes.find(x=>x.id===selectedId);if(n){n.pitch=e.target.value;render()}};
document.getElementById('noteOctave').onchange=e=>{let n=notes.find(x=>x.id===selectedId);if(n){n.octave=Number(e.target.value);render()}};
document.getElementById('noteDuration').onchange=e=>{let n=notes.find(x=>x.id===selectedId);if(n){n.duration=Number(e.target.value);render()}};
document.getElementById('make').onclick=()=>{if(confirm('¿Crear un ejercicio nuevo? Guarda antes los cambios que quieras conservar.'))layoutPyramid()};document.getElementById('auto').onclick=arrange;document.getElementById('add').onclick=addNote;
function removeSelected(){
 if(playing||document.body.classList.contains('perform')||!group.size)return;
 const count=notes.filter(n=>group.has(n.id)).length;
 notes=notes.filter(n=>!group.has(n.id));group.clear();selectedId=null;render();
 statusEl.textContent=count===1?'Nota eliminada.':count+' notas eliminadas.';
}
document.getElementById('remove').onclick=removeSelected;
let noteClipboard=[];
function canEdit(){return !playing&&!document.body.classList.contains('perform')}
function copyNotes(){if(!canEdit()||!group.size)return;noteClipboard=notes.filter(n=>group.has(n.id)).map(n=>({...n}));statusEl.textContent=noteClipboard.length+' notas copiadas.'}
function pasteNotes(){if(!canEdit()||!noteClipboard.length)return;
 const source=noteClipboard.filter(eligible);if(!source.length){statusEl.textContent='Selecciona la voz de las notas copiadas o ambas voces.';return}
 const minX=Math.min(...source.map(n=>n.x)),maxX=Math.max(...source.map(n=>n.x)),minY=Math.min(...source.map(n=>n.y)),maxY=Math.max(...source.map(n=>n.y));
 const dx=maxX+3<=96?3:minX-3>=4?-3:0,dy=maxY+5<=97?5:minY-5>=3?-5:0;
 const base=levels(),first=Math.min(...source.map(n=>n.i));
 const copies=source.map(n=>({...n,id:uid(),i:base+n.i-first,x:n.x+dx,y:n.y+dy}));
 notes.push(...copies);group=new Set(copies.map(n=>n.id));selectedId=copies[0].id;render();statusEl.textContent=copies.length+' notas pegadas. Arrastra el grupo a su destino.';
}
$('copyNotes').onclick=copyNotes;$('pasteNotes').onclick=pasteNotes;
document.addEventListener('keydown',e=>{if(!canEdit()||e.repeat||e.target.closest('input,textarea,select,[contenteditable]')||!(e.ctrlKey||e.metaKey)||e.altKey)return;const k=e.key.toLowerCase();if(k==='c'&&group.size){e.preventDefault();copyNotes()}else if(k==='v'&&noteClipboard.length){e.preventDefault();pasteNotes()}});
document.addEventListener('keydown',e=>{if(e.key!=='Delete'||e.repeat||e.target.closest('input,textarea,select,[contenteditable]')||playing||document.body.classList.contains('perform')||!group.size)return;e.preventDefault();removeSelected()});
document.getElementById('play').onclick=()=>play();document.getElementById('stop').onclick=stop;
$('one').onclick=()=>play(true);
for(const v of [1,2])$('vol'+v).oninput=()=>{if(playing&&voiceGains[v])voiceGains[v].gain.setTargetAtTime(+$('vol'+v).value/100,audio.currentTime,.015)};
$('show').onclick=()=>{stop();document.body.classList.add('perform')};
$('back').onclick=()=>{stop();document.body.classList.remove('perform');if(fullElement()){const exit=document.exitFullscreen||document.webkitExitFullscreen;try{Promise.resolve(exit.call(document)).catch(()=>{})}catch{}}};
function fullElement(){return document.fullscreenElement||document.webkitFullscreenElement;}
function fullLabel(){ $('full').textContent=fullElement()?'Salir de pantalla completa':'Pantalla completa'; }
async function toggleFull(){
 try{
 if(fullElement()){const exit=document.exitFullscreen||document.webkitExitFullscreen;await exit.call(document);}
 else {const root=document.documentElement;const request=root.requestFullscreen||root.webkitRequestFullscreen;if(!request)throw Error('No disponible');await request.call(root);}
 }catch(err){alert('El navegador no permite activar la pantalla completa desde el botón. Pulsa F11 en el teclado para entrar o salir de pantalla completa.');}
 fullLabel();
}
$('full').onclick=toggleFull;
$('hideControls').onclick=()=>document.body.classList.add('clean');
$('restoreControls').onclick=()=>document.body.classList.remove('clean');
document.addEventListener('keydown',e=>{if(e.key==='Escape')document.body.classList.remove('clean')});
$('show').addEventListener('click',()=>{document.body.classList.remove('clean');if(!fullElement())toggleFull()});

document.addEventListener('fullscreenchange',fullLabel);
document.addEventListener('webkitfullscreenchange',fullLabel);

$('horizontal').oninput=$('vertical').oninput=arrange;
document.getElementById('save').onclick=()=>{const name=document.getElementById('savedName').value.trim()||'Ejercicio';const data=JSON.parse(localStorage.getItem('afinacionDuo3')||'{}');if(Object.hasOwn(data,name)&&!confirm("¿Actualizar el ejercicio guardado?"))return;data[name]={h:$("horizontal").value,v:$("vertical").value,notes,rows:document.getElementById('rows').value,tempo:document.getElementById('tempo').value,pageSize:$('pageSize').value};localStorage.setItem('afinacionDuo3',JSON.stringify(data));refreshSaved();document.getElementById('saved').value=name;statusEl.textContent='Ejercicio guardado en este ordenador.'};
function refreshSaved(){const sel=document.getElementById('saved'),data=JSON.parse(localStorage.getItem('afinacionDuo3')||'{}');sel.innerHTML='<option value="">Selecciona un ejercicio</option>';Object.keys(data).forEach(k=>{const o=document.createElement('option');o.value=k;o.textContent=k;sel.appendChild(o)})}
document.getElementById('load').onclick=()=>{const key=document.getElementById('saved').value;if(!key)return;const d=JSON.parse(localStorage.getItem('afinacionDuo3')||'{}')[key];$('savedName').value=key;$('horizontal').value=d.h;$('vertical').value=d.v;page=0;$('pageSize').value=d.pageSize||8;notes=d.notes;document.getElementById('rows').value=d.rows;document.getElementById('tempo').value=d.tempo;selectedId=notes[0]?.id||null;render();statusEl.textContent='Ejercicio cargado.'};
$('editVoice').onchange=()=>{group.clear();selectedId=null;render()};
$('allVoice').onclick=()=>{if(playing)return;group=new Set(visibleNotes().filter(eligible).map(n=>n.id));selectedId=[...group][0]||null;paintSelection()};
$('clearVoice').onclick=()=>{if(playing)return;group.clear();selectedId=null;paintSelection()};
$('prevPage').onclick=()=>changePage(page-1);$('nextPage').onclick=()=>changePage(page+1);$('pageSize').onchange=()=>{page=0;arrange();if(window.editHistoryReady)recordEdit()};
layoutPyramid();try{refreshSaved()}catch{statusEl.textContent='El navegador bloquea el guardado local.'}

// Historial de edición: una entrada por operación o arrastre.
const undoStack=[],redoStack=[];
const historyFields=['rows','tempo','horizontal','vertical','octave','duration','harmony','savedName','pageSize'];
function snapshot(){return JSON.stringify({notes,fields:historyFields.map(id=>$(id).value),selectedId,group:[...group]})}
function content(s){const a=JSON.parse(s);return JSON.stringify([a.notes,a.fields])}
let lastState=snapshot();
function historyButtons(){ $('undoEdit').disabled=playing||!undoStack.length; $('redoEdit').disabled=playing||!redoStack.length; }
function recordEdit(){const next=snapshot();if(content(next)!==content(lastState)){undoStack.push(lastState);if(undoStack.length>100)undoStack.shift();redoStack.length=0;}lastState=next;historyButtons()}
function restoreEdit(state){const a=JSON.parse(state);notes=a.notes;historyFields.forEach((id,i)=>$(id).value=a.fields[i]);selectedId=a.selectedId;group=new Set(a.group);render();lastState=snapshot();historyButtons()}
function historyStep(from,to,message){if(!canEdit())return;recordEdit();if(!from.length)return;to.push(snapshot());restoreEdit(from.pop());statusEl.textContent=message}
$('undoEdit').onclick=()=>historyStep(undoStack,redoStack,'Cambio deshecho.');
$('redoEdit').onclick=()=>historyStep(redoStack,undoStack,'Cambio rehecho.');
for(const id of ['make','auto','add','remove','pasteNotes','load'])$(id).addEventListener('click',recordEdit);
for(const id of [...historyFields,'pitch','noteOctave','noteDuration'])$(id).addEventListener('change',recordEdit);
board.addEventListener('pointerdown',()=>{lastState=snapshot()},true);
board.addEventListener('pointerup',recordEdit);board.addEventListener('pointercancel',recordEdit);
document.addEventListener('keydown',e=>{if(!canEdit()||e.target.closest('input,textarea,select,[contenteditable]'))return;const k=e.key.toLowerCase();if((e.ctrlKey||e.metaKey)&&!e.altKey&&(k==='z'||k==='y')){e.preventDefault();if(k==='y'||e.shiftKey)$('redoEdit').click();else $('undoEdit').click()}else if(k==='delete'||((e.ctrlKey||e.metaKey)&&k==='v'))recordEdit()});
$('stop').addEventListener('click',historyButtons);$('back').addEventListener('click',historyButtons);
window.editHistoryReady=true;historyButtons();
async function musicText(file){
 const bytes=new Uint8Array(await file.arrayBuffer());if(bytes[0]!==80||bytes[1]!==75)return new TextDecoder().decode(bytes);
 const view=new DataView(bytes.buffer),u16=p=>view.getUint16(p,true),u32=p=>view.getUint32(p,true),decoder=new TextDecoder();
 let e=bytes.length-22;while(e>=Math.max(0,bytes.length-65557)&&u32(e)!==0x06054b50)e--;if(e<0||u32(e)!==0x06054b50)throw Error('MXL no válido.');
 const entries=new Map();let p=u32(e+16);for(let i=0;i<u16(e+10);i++){if(u32(p)!==0x02014b50)throw Error('Directorio MXL no válido.');const name=decoder.decode(bytes.slice(p+46,p+46+u16(p+28)));entries.set(name,{method:u16(p+10),size:u32(p+20),offset:u32(p+42)});p+=46+u16(p+28)+u16(p+30)+u16(p+32);}
 async function extract(name){const a=entries.get(name);if(!a)throw Error('No se encuentra '+name+' en el MXL.');const start=a.offset+30+u16(a.offset+26)+u16(a.offset+28);const data=bytes.slice(start,start+a.size);if(a.method===0)return decoder.decode(data);if(a.method!==8)throw Error('Compresión MXL no compatible.');return decoder.decode(await new Response(new Blob([data]).stream().pipeThrough(new DecompressionStream('deflate-raw'))).arrayBuffer());}
 const manifest=new DOMParser().parseFromString(await extract('META-INF/container.xml'),'application/xml');const path=manifest.querySelector('rootfile')?.getAttribute('full-path');if(!path)throw Error('El MXL no indica la partitura.');return extract(path);
}
$('importXML').onclick=()=>$('xmlFile').click();
let pendingDoc=null;
$('xmlFile').onchange=async e=>{
 const file=e.target.files[0];e.target.value='';if(!file||!canEdit())return;
 try{
 const doc=new DOMParser().parseFromString(await musicText(file),'application/xml');
 if(doc.querySelector('parsererror')||doc.documentElement.localName!=='score-partwise')throw Error('Selecciona un MusicXML sin comprimir (score-partwise).');
 pendingDoc=doc;const total=Array.from(doc.documentElement.children).filter(p=>p.localName==='part').reduce((n,p)=>Math.max(n,p.getElementsByTagName('measure').length),0);
 const keys=new Map();for(const part of doc.querySelectorAll('score-partwise > part')){const id=part.getAttribute('id');const name=Array.from(doc.querySelectorAll('score-part')).find(p=>p.getAttribute('id')===id)?.querySelector('part-name')?.textContent||id;for(const n of part.querySelectorAll('note')){if(!n.querySelector('pitch'))continue;const key=name+' ('+id+') / pentagrama '+(n.querySelector('staff')?.textContent||'1')+' / voz '+(n.querySelector('voice')?.textContent||'1');keys.set(key,key);}}
 $('importFirst').replaceChildren();$('importSecond').replaceChildren(new Option('Ninguna',''));for(const key of keys.keys()){ $('importFirst').add(new Option(key,key));$('importSecond').add(new Option(key,key)); }if(keys.size>1)$('importSecond').selectedIndex=2;
 $('importRange').value='1-'+total;$('importOptions').hidden=false;$('importMessage').textContent='Archivo leído: '+file.name+' · '+total+' compases. Pulsa Cargar notas seleccionadas.';statusEl.textContent=$('importMessage').textContent;
 }catch(err){statusEl.textContent=err.message;$('importOptions').hidden=false;$('importMessage').textContent=err.message;pendingDoc=null;}
};
$('applyImport').onclick=()=>{try{if(!pendingDoc||!canEdit())return;const doc=pendingDoc;
 const streams=new Map(), names={C:'DO',D:'RE',E:'MI',F:'FA',G:'SOL',A:'LA',B:'SI'};
 const pitches=['DO','DO#','RE','RE#','MI','FA','FA#','SOL','SOL#','LA','LA#','SI'];
 const total=Math.max(...Array.from(doc.querySelectorAll('score-partwise > part'),p=>p.getElementsByTagName('measure').length));
 const match=$('importRange').value.trim().match(/^(\d+)(?:\s*-\s*(\d+))?$/);if(!match)throw Error('Intervalo no válido.');const first=+match[1],end=+(match[2]||match[1]);if(first<1||end<first||end>total)throw Error('Intervalo fuera de la partitura.');
 for(const part of doc.querySelectorAll('score-partwise > part')){
 let div=1,base=0,measureIndex=0;const partId=part.getAttribute('id');
 for(const m of part.querySelectorAll(':scope > measure')){
 measureIndex++;if(measureIndex>end)break;let t=0,max=0,last=0;
 for(const el of m.children){const tag=el.localName;const val=k=>el.querySelector(k)?.textContent;
 if(tag==='attributes'){div=Number(val('divisions'))||div;continue}
 const d=Number(val('duration')||0)/div;
 if(tag==='backup'){t-=d;continue}if(tag==='forward'){t+=d;max=Math.max(max,t);continue}if(tag!=='note'||el.querySelector('grace'))continue;
 const chord=!!el.querySelector('chord'),onset=base+(chord?last:t);if(!chord){last=t;t+=d}max=Math.max(max,t);
 if(measureIndex<first||!el.querySelector('pitch')||d<=0)continue;
 const step=val('pitch > step'),alt=Number(val('pitch > alter')||0),oct=Number(val('pitch > octave'));
 if(!names[step]||!Number.isInteger(alt)||!Number.isFinite(oct))throw Error('Hay alturas no compatibles.');
 const midi=(oct+1)*12+semis[names[step]]+alt;let pitch=names[step]+(alt===1?'#':alt===-1?'b':'');if(!Object.hasOwn(semis,pitch)||Math.abs(alt)>1)pitch=pitches[((midi%12)+12)%12];
 const octave=Math.floor(midi/12)-1;if(octave<2||octave>8)throw Error('Hay notas fuera de las octavas 2 a 8.');
 const partName=Array.from(doc.querySelectorAll('score-part')).find(p=>p.getAttribute('id')===partId)?.querySelector('part-name')?.textContent||partId;const key=partName+' ('+partId+') / pentagrama '+(val('staff')||'1')+' / voz '+(val('voice')||'1');if(!streams.has(key))streams.set(key,[]);
 streams.get(key).push({pitch,octave,duration:d,measure:measureIndex,rangeFirst:first,rangeEnd:end,onset:Math.round(onset*1e8)/1e8});
 }if(measureIndex>=first)base+=max;
 }}
 const a=$('importFirst').value,b=$('importSecond').value;if(a===b)throw Error('Selecciona dos voces distintas.');
 const imported=[...(streams.get(a)||[]).map(n=>({...n,v:1})),...(streams.get(b)||[]).map(n=>({...n,v:2}))];if(!imported.length)throw Error('No hay notas en los compases seleccionados.');
 const times=[...new Set(imported.map(n=>n.onset))].sort((a,b)=>a-b);
 recordEdit();page=0;notes=imported.map(n=>({...n,id:uid(),i:times.indexOf(n.onset)}));group.clear();selectedId=null;$('editVoice').value='0';
 const tempo=Number(doc.querySelector('sound[tempo]')?.getAttribute('tempo'));if(tempo>=20&&tempo<=240)$('tempo').value=tempo;
 arrange();recordEdit();statusEl.textContent=notes.length+' notas importadas. Se conserva el ritmo original aunque las muevas.';
 $('importMessage').textContent=statusEl.textContent; }catch(err){statusEl.textContent=err.message;$('importMessage').textContent=err.message}
};

</script>
</body></html>
