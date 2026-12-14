[Mente Leve.html](https://github.com/user-attachments/files/36344707/Mente.Leve.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>Mente Leve</title>
<meta name="claude:search" content="Mente Leve é um espaço de bem-estar emocional em português, para celular e computador. Tem diário emocional, conversa de apoio com IA, exercícios de respiração e atenção plena, desabafo privado, gráficos de acompanhamento, informações de ajuda profissional e botão de ajuda urgente. Visual calmo em azul e lilás, parecido com apps de meditação e diário.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#f5f4ff;--card:#fff;--ink:#26284a;--dim:#686b90;--blue:#4f80e8;--lilac:#8e78f0;--soft:#ebe8ff;--line:#e0ddf4;--grad:linear-gradient(135deg,#6ea0ff,#a78bfa);--red:#d6455d;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14152b;--card:#1d1f3d;--ink:#ecebff;--dim:#a4a7cf;--soft:#2a2c55;--line:#34376a;--blue:#7aa5ff;--lilac:#b6a4ff;--red:#ff7b90;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#14152b;--card:#1d1f3d;--ink:#ecebff;--dim:#a4a7cf;--soft:#2a2c55;--line:#34376a;--blue:#7aa5ff;--lilac:#b6a4ff;--red:#ff7b90;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:'Nunito',system-ui,-apple-system,'Segoe UI',sans-serif;line-height:1.55;min-height:100vh}
body::before,body::after{content:"";position:fixed;z-index:-1;border-radius:50%;filter:blur(70px);opacity:.35;animation:drift 18s ease-in-out infinite alternate}
body::before{width:340px;height:340px;background:#8fb4ff;top:-80px;left:-80px}
body::after{width:380px;height:380px;background:#b9a5ff;bottom:-100px;right:-80px;animation-delay:-9s}
@keyframes drift{to{transform:translate(60px,40px)}}
button{font:inherit;cursor:pointer}
button:focus-visible,a:focus-visible,textarea:focus-visible,input:focus-visible{outline:3px solid var(--lilac);outline-offset:2px}
.top{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;display:flex;align-items:center;justify-content:space-between;padding:12px 18px;background:color-mix(in srgb,var(--bg) 85%,transparent);backdrop-filter:blur(10px)}
.logo{font-weight:800;font-size:22px;letter-spacing:-.02em;display:flex;gap:8px;align-items:center}
.logo i{width:26px;height:26px;border-radius:50%;background:var(--grad);display:inline-block}
.sosb{border:0;border-radius:999px;padding:10px 18px;font-weight:800;background:var(--red);color:#fff}
nav{position:fixed;bottom:0;left:0;right:0;z-index:20;display:flex;gap:4px;overflow-x:auto;padding:8px 8px calc(8px + env(safe-area-inset-bottom,0px));background:var(--card);border-top:1px solid var(--line)}
nav button{flex:0 0 auto;min-width:68px;border:0;background:none;color:var(--dim);padding:6px 8px;border-radius:12px;font-size:12px;font-weight:700;display:flex;flex-direction:column;align-items:center;gap:2px}
nav button span{font-size:20px}
nav button[aria-current="page"]{background:var(--soft);color:var(--blue)}
main{max-width:780px;margin:0 auto;padding:8px 18px 130px}
@media (min-width:900px){nav{top:68px;bottom:0;right:auto;width:200px;flex-direction:column;border-top:0;border-right:1px solid var(--line);padding:14px;overflow:visible}
nav button{flex-direction:row;gap:10px;font-size:15px;padding:10px 12px;width:100%}
main{margin-left:calc(50% - 390px + 100px);padding-bottom:60px}}
.view{display:none;animation:rise .5s ease both}.view.on{display:block}
@keyframes rise{from{opacity:0;transform:translateY(12px)}}
h1{font-size:clamp(28px,6vw,38px);margin:8px 0 4px;letter-spacing:-.02em;line-height:1.2}
h2{font-size:22px;margin:0 0 6px}
.sub{color:var(--dim);margin:0 0 18px}
.card{background:var(--card);border:1px solid var(--line);border-radius:22px;padding:20px;margin-bottom:16px;box-shadow:0 8px 24px -16px rgba(80,70,160,.35)}
.quote{background:var(--grad);color:#fff;border:0;font-size:20px;font-weight:700;line-height:1.45}
.moods{display:flex;gap:8px;flex-wrap:wrap}
.mood{flex:1 1 90px;border:2px solid var(--line);background:var(--card);color:var(--ink);border-radius:16px;padding:10px 6px;font-size:13px;font-weight:700;transition:transform .2s}
.mood span{display:block;font-size:30px}.mood:hover{transform:translateY(-3px)}
.mood[aria-pressed="true"]{border-color:var(--lilac);background:var(--soft)}
textarea{width:100%;min-height:130px;resize:vertical;font:inherit;font-size:17px;padding:14px;border-radius:16px;border:2px solid var(--line);background:var(--bg);color:var(--ink);margin-top:12px}
.btn{border:0;border-radius:14px;padding:12px 22px;font-weight:800;background:var(--grad);color:#fff;margin:12px 8px 0 0}
.btn.alt{background:var(--soft);color:var(--ink)}
.btn.sm{padding:6px 12px;font-size:13px;margin:0}
.grid{display:grid;gap:12px;grid-template-columns:repeat(auto-fit,minmax(210px,1fr))}
.tile{text-align:left;border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:18px;padding:16px;transition:transform .25s}
.tile:hover{transform:translateY(-3px)}.tile b{display:block;font-size:17px}.tile small{color:var(--dim)}
.ent{border-top:1px solid var(--line);padding:12px 0;display:flex;gap:12px}
.ent .em{font-size:28px}.ent .tx{flex:1;white-space:pre-wrap;word-break:break-word}.ent small{color:var(--dim);display:block}
.ent button{align-self:flex-start;border:0;background:none;color:var(--dim);font-size:13px}
.blur .tx{filter:blur(7px);cursor:pointer;user-select:none}
.chat{height:min(52vh,460px);overflow-y:auto;display:flex;flex-direction:column;gap:10px;padding:4px}
.b{max-width:85%;padding:11px 15px;border-radius:18px;white-space:pre-wrap;animation:rise .3s ease both}
.b.u{align-self:flex-end;background:var(--grad);color:#fff;border-bottom-right-radius:6px}
.b.a{align-self:flex-start;background:var(--soft);border-bottom-left-radius:6px}
.row{display:flex;gap:10px;margin-top:12px}.row textarea{min-height:48px;height:48px;margin:0}.row .btn{margin:0}
.note{font-size:14px;color:var(--dim);background:var(--soft);padding:10px 14px;border-radius:14px;margin-bottom:12px}
.stage{text-align:center;padding:10px 0}
.orb{width:190px;height:190px;border-radius:50%;margin:20px auto;background:var(--grad);display:grid;place-items:center;color:#fff;font-size:44px;font-weight:800;transform:scale(.55);transition:transform 4s ease-in-out;box-shadow:0 0 60px rgba(140,120,255,.5)}
.ph{font-size:26px;font-weight:800}
.stp{font-size:20px;min-height:90px;display:grid;place-items:center;padding:10px}
.chart{width:100%;height:auto}
.stats{display:flex;gap:12px;flex-wrap:wrap}.stat{flex:1 1 120px;background:var(--soft);border-radius:16px;padding:12px;text-align:center}.stat b{display:block;font-size:26px}
a{color:var(--blue);font-weight:700}
.tel{display:inline-block;background:var(--soft);padding:6px 14px;border-radius:999px;text-decoration:none;margin:4px 6px 4px 0}
#sos{position:fixed;inset:0;z-index:50;background:rgba(20,20,50,.6);display:none;align-items:center;justify-content:center;padding:18px}
#sos.on{display:flex}
#sos .box{background:var(--card);border-radius:24px;padding:24px;max-width:520px;max-height:90vh;overflow:auto;animation:rise .3s ease}
.call{display:block;text-decoration:none;color:#fff;background:var(--red);padding:14px 18px;border-radius:16px;margin:10px 0;font-weight:800;font-size:18px}
.call small{display:block;font-weight:600;opacity:.9;font-size:14px}
#toast{position:fixed;left:50%;bottom:100px;transform:translateX(-50%) translateY(20px);background:var(--ink);color:var(--bg);padding:10px 20px;border-radius:999px;opacity:0;transition:.3s;z-index:60;pointer-events:none}
#toast.on{opacity:1;transform:translateX(-50%)}
.gone{opacity:0;transform:translateY(-30px) scale(.97);transition:.9s}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<header class="top"><div class="logo"><i></i>Mente Leve</div><button class="sosb" id="sosOpen">Preciso de ajuda</button></header>
<nav id="nav" aria-label="Seções"></nav>
<main>
<section class="view" id="v-home"><h1 id="hi">Olá</h1><p class="sub">Este é um espaço calmo, só seu. Vá no seu ritmo.</p>
<div class="card quote" id="quote"></div>
<div class="card"><h2>Como você está agora?</h2><p class="sub">Toque para registrar em um segundo.</p><div class="moods" id="qm"></div></div>
<div class="grid" id="tiles"></div></section>

<section class="view" id="v-diary"><h1>Diário emocional</h1><p class="sub">Registre como se sente e o que está pensando.</p>
<div class="card"><h2>Como foi seu dia até agora?</h2><div class="moods" id="dm"></div>
<textarea id="dt" placeholder="Escreva seus pensamentos, se quiser. Não existe jeito certo ou errado." aria-label="Texto do diário"></textarea>
<button class="btn" id="ds">Salvar registro</button></div>
<div class="card"><h2>Seu histórico</h2><div id="dl"></div></div></section>

<section class="view" id="v-chat"><h1>Conversa de apoio</h1><p class="sub">Um assistente virtual para escutar você, sem julgamentos.</p>
<div class="note">Este assistente é uma inteligência artificial. Ele não é psicólogo nem médico, não faz diagnósticos e não substitui acompanhamento profissional. Em caso de risco, use o botão “Preciso de ajuda”.</div>
<div class="card"><div class="chat" id="cl" aria-live="polite"></div>
<div class="row"><textarea id="ci" placeholder="Escreva como você está se sentindo..." aria-label="Mensagem"></textarea><button class="btn" id="cs">Enviar</button></div></div>
<p class="sub" style="font-size:14px">As mensagens são enviadas ao Claude, da Anthropic, só para gerar a resposta. Este app não as guarda.</p></section>

<section class="view" id="v-relax"><h1>Relaxar</h1><p class="sub">Exercícios guiados para desacelerar. Escolha um e siga no seu tempo.</p>
<div class="grid" id="ex"></div><div class="card" id="runner" style="display:none;margin-top:16px"></div></section>

<section class="view" id="v-vent"><h1>Desabafo</h1><p class="sub">Escreva tudo o que está sentindo. Fica só neste aparelho e ninguém lê.</p>
<div class="card"><textarea id="vt" placeholder="Pode escrever tudo, do jeito que vier." aria-label="Desabafo"></textarea>
<button class="btn" id="vs">Guardar aqui</button><button class="btn alt" id="vr">Soltar e apagar</button>
<p class="sub" style="margin:12px 0 0;font-size:14px">“Soltar” apaga o texto sem guardar nada.</p></div>
<div class="card"><h2>Desabafos guardados</h2><p class="sub">Ficam borrados. Toque em um texto para ler.</p><div id="vl"></div></div></section>

<section class="view" id="v-track"><h1>Evolução</h1><p class="sub">Veja como seus registros caminham ao longo do tempo.</p>
<div class="card"><h2>Últimos 14 dias</h2><div id="ch"></div></div>
<div class="card"><div class="stats" id="st"></div><p class="sub" style="margin:14px 0 0;font-size:14px">Este gráfico mostra só o que você registrou. Não é avaliação clínica. Se a tristeza ou a ansiedade durarem semanas, vale conversar com um profissional.</p></div></section>

<section class="view" id="v-help"><h1>Ajuda profissional</h1><p class="sub">Cuidar da mente também é procurar apoio de quem estuda isso.</p>
<div class="card"><h2>Apoio emocional agora</h2><p><b>CVV, 188:</b> conversa gratuita e sigilosa, 24 horas, todos os dias. Também por chat no site.</p><a class="tel" href="tel:188">Ligar 188</a><a class="tel" href="https://cvv.org.br" target="_blank" rel="noopener">cvv.org.br</a></div>
<div class="card"><h2>Atendimento pelo SUS</h2><p>Procure a <b>UBS</b> (posto de saúde) do seu bairro ou um <b>CAPS</b> (Centro de Atenção Psicossocial) da sua cidade. O atendimento é gratuito. Pergunte na prefeitura ou na secretaria de saúde onde fica o mais próximo.</p></div>
<div class="card"><h2>Como encontrar um psicólogo</h2><p>Confira se o profissional tem registro no Conselho Regional de Psicologia (CRP). Veja mais no site do <a href="https://cfp.org.br" target="_blank" rel="noopener">Conselho Federal de Psicologia</a>. Para custo menor, procure clínicas-escola de faculdades de Psicologia e o atendimento do seu plano de saúde.</p></div>
<div class="card"><h2>Quando procurar um profissional</h2><p>Quando o sofrimento dura semanas, atrapalha o sono, o trabalho, os estudos ou os relacionamentos, ou quando você sente que não está dando conta sozinho. Quem faz diagnóstico e indica tratamento é um profissional de saúde, nunca um aplicativo.</p></div>
<div class="card"><h2>Outros contatos</h2><a class="tel" href="tel:192">SAMU 192</a><a class="tel" href="tel:190">Polícia 190</a><a class="tel" href="tel:193">Bombeiros 193</a><a class="tel" href="tel:180">Ligue 180 (violência contra a mulher)</a></div></section>

<section class="view" id="v-priv"><h1>Privacidade</h1><p class="sub">Seus dados são seus.</p>
<div class="card"><p><b>Onde ficam seus dados:</b> diário, desabafos e registros ficam apenas no navegador deste aparelho. Não existe cadastro, e eu não tenho acesso ao que você escreve.</p>
<p><b>Conversa com a IA:</b> o texto enviado ali vai ao Claude, da Anthropic, para gerar a resposta. O app não salva essa conversa.</p>
<p><b>Atenção:</b> se outras pessoas usam este aparelho ou navegador, elas podem ver seus registros. Evite usar em computadores compartilhados.</p></div>
<div class="card"><h2>Excluir meus dados</h2><p class="sub">Apaga diário, desabafos e histórico deste aparelho. Não dá para desfazer.</p><button class="btn" id="del" style="background:var(--red)">Excluir tudo</button></div></section>
</main>

<div id="sos" role="dialog" aria-modal="true" aria-labelledby="sost"><div class="box">
<h2 id="sost">Você não está sozinho</h2>
<p>Se você está em perigo agora, ou pensando em se machucar ou em acabar com a própria vida, peça ajuda neste momento.</p>
<a class="call" href="tel:188">Ligar 188, CVV<small>Gratuito, sigiloso, 24 horas</small></a>
<a class="call" href="tel:192">Ligar 192, SAMU<small>Emergência médica</small></a>
<a class="call" href="tel:190" style="background:#8e78f0">Ligar 190, Polícia<small>Perigo imediato</small></a>
<a class="call" href="tel:193" style="background:#8e78f0">Ligar 193, Bombeiros<small>Resgate e emergências</small></a>
<p><b>Enquanto a ajuda chega:</b> afaste-se de qualquer coisa com que possa se machucar, procure uma pessoa de confiança e peça que fique com você. Respire devagar. Você não precisa passar por isso sozinho.</p>
<p style="font-size:14px;color:var(--dim)">Se ligar não for possível, o CVV também atende por chat em cvv.org.br.</p>
<button class="btn alt" id="sosClose">Fechar</button></div></div>
<div id="toast"></div>
<script>
const $=id=>document.getElementById(id);
const M=[['😔','Muito mal'],['😕','Mal'],['😐','Mais ou menos'],['🙂','Bem'],['😊','Muito bem']];
const V=[['home','Início','🏠'],['diary','Diário','📓'],['chat','Conversa','💬'],['relax','Relaxar','🌿'],['vent','Desabafo','🕊️'],['track','Evolução','📈'],['help','Ajuda','🤝'],['priv','Privacidade','🔒']];
const Q=['Está tudo bem não estar bem hoje. Um passo pequeno já conta.','Seus sentimentos são reais e merecem espaço, sem pressa para passar.','Você não precisa dar conta de tudo hoje.','Descansar também é cuidar de você.','Pedir ajuda é um ato de coragem, não de fraqueza.','Dias difíceis acontecem e não definem quem você é.','Você já atravessou dias difíceis antes e continua aqui. Respire.','Você merece o mesmo carinho que oferece aos outros.','Não é preciso ter todas as respostas agora.','O cansaço emocional é humano. Vá no seu ritmo.','Conversar com alguém de confiança pode aliviar o peso.','Hoje, escolha uma coisa pequena que te faça bem.'];
function load(k){try{return JSON.parse(localStorage.getItem(k)||'[]')}catch(e){return[]}}
function save(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){toast('Não foi possível salvar neste navegador')}}
let diary=load('ml_diary'),vents=load('ml_vent');
function toast(t){const e=$('toast');e.textContent=t;e.classList.add('on');setTimeout(()=>e.classList.remove('on'),2200)}
const dk=d=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
const fmt=iso=>new Date(iso).toLocaleDateString('pt-BR',{weekday:'short',day:'numeric',month:'short',hour:'2-digit',minute:'2-digit'});
const mk=(t,c,x)=>{const e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e};
/* navegação */
V.forEach(([id,n,i])=>{const b=mk('button');b.dataset.v=id;b.append(mk('span','',i),n);b.onclick=()=>{location.hash=id};$('nav').appendChild(b)});
function route(){const id=V.some(v=>v[0]===location.hash.slice(1))?location.hash.slice(1):'home';
document.querySelectorAll('.view').forEach(s=>s.classList.toggle('on',s.id==='v-'+id));
document.querySelectorAll('nav button').forEach(b=>b.toggleAttribute('aria-current',b.dataset.v===id)||(b.removeAttribute('aria-current')));
document.querySelectorAll('nav button').forEach(b=>{if(b.dataset.v===id)b.setAttribute('aria-current','page')});
if(id!=='relax')stopEx();if(id==='track')chart();scrollTo(0,0)}
addEventListener('hashchange',route);
/* início */
const h=new Date().getHours();$('hi').textContent=(h<12?'Bom dia':h<18?'Boa tarde':'Boa noite')+'. Como você está?';
$('quote').textContent='“'+Q[Math.floor(Date.now()/864e5)%Q.length]+'”';
function moodBtns(box,pick){M.forEach(([e,n],i)=>{const b=mk('button','mood');b.setAttribute('aria-pressed','false');b.append(mk('span','',e),n);b.onclick=()=>{[...box.children].forEach(x=>x.setAttribute('aria-pressed','false'));b.setAttribute('aria-pressed','true');pick(i+1)};box.appendChild(b)})}
moodBtns($('qm'),m=>{addEntry(m,'');toast('Registrado. Obrigado por cuidar de você.')});
[['diary','📓','Escrever no diário','Registre seu dia'],['relax','🌿','Respirar um pouco','Exercícios guiados'],['chat','💬','Conversar','Apoio com IA'],['vent','🕊️','Desabafar','Espaço privado']].forEach(([v,e,t,s])=>{const b=mk('button','tile');b.append(mk('b','',e+' '+t),mk('small','',s));b.onclick=()=>{location.hash=v};$('tiles').appendChild(b)});
/* diário */
let dm=0;moodBtns($('dm'),m=>dm=m);
function addEntry(m,t){diary.unshift({id:Date.now(),d:new Date().toISOString(),m,t});save('ml_diary',diary);renderDiary()}
$('ds').onclick=()=>{if(!dm){toast('Escolha como você se sente');return}addEntry(dm,$('dt').value.trim());$('dt').value='';toast('Registro salvo');};
function renderDiary(){const l=$('dl');l.innerHTML='';if(!diary.length){l.appendChild(mk('p','sub','Nenhum registro ainda. O primeiro pode ser pequeno.'));return}
diary.forEach(e=>{const r=mk('div','ent');r.append(mk('div','em',M[e.m-1][0]));const b=mk('div','tx');b.append(mk('b','',M[e.m-1][1]),mk('small','',fmt(e.d)));if(e.t)b.append(document.createTextNode(e.t));r.append(b);
const x=mk('button','','Apagar');x.onclick=()=>{diary=diary.filter(k=>k.id!==e.id);save('ml_diary',diary);renderDiary()};r.append(x);l.appendChild(r)})}
renderDiary();
/* conversa */
const CR=/suicid|me matar|quero morrer|vou morrer|acabar com (tudo|a minha vida|minha vida)|tirar (a )?minha vida|me machucar|me cortar|automutil|nao quero (mais )?viver|nao aguento mais viver/;
const norm=s=>s.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'');
const SYS='Você é o assistente do app Mente Leve, um espaço de apoio emocional. Responda sempre em português do Brasil, com tom caloroso, calmo e sem julgamentos. Escute, valide o que a pessoa sente e, no máximo, faça uma pergunta aberta. Escreva de 2 a 5 frases curtas, em texto simples, sem listas e sem markdown. Pode sugerir hábitos gerais de bem-estar, como respirar devagar, caminhar, beber água, descansar ou falar com alguém de confiança. Regras: nunca diagnostique, nunca cite remédios ou doses, nunca prometa cura, nunca diga que substitui psicólogo ou médico, e incentive ajuda profissional quando o sofrimento for intenso ou longo. Se a pessoa falar em se machucar ou em suicídio, responda com cuidado e indique o CVV (188, gratuito, 24 horas) e o SAMU (192).';
const hist=[];let sampleFn=null,aiOff=false;
try{claude.use('sample').then(s=>{sampleFn=s}).catch(()=>{})}catch(e){}
function bub(t,c){const b=mk('div','b '+c,t);$('cl').appendChild(b);$('cl').scrollTop=1e5;return b}
bub('Oi, eu sou o assistente do Mente Leve. Estou aqui para escutar você, sem julgamentos. O que está pesando hoje?','a');
const FB=[[/ansios|ansiedade|panico|nervos/,'Parece que sua mente está bem acelerada agora, e isso cansa. Que tal tentar respirar devagar por um minuto? Você pode usar a aba Relaxar. O que mais tem preocupado você?'],[/triste|tristeza|deprim|vazio|desanim/,'Sinto muito que esteja assim. Esse peso é real, e você não precisa carregá-lo em silêncio. Você tem alguém de confiança com quem conversar? Se isso vem durando, um profissional pode ajudar bastante.'],[/sozinh|solidao|ninguem/,'Sentir-se sozinho dói, e fico feliz que tenha escrito aqui. Quer me contar como têm sido seus dias? Pequenos contatos, como mandar uma mensagem a alguém, também podem ajudar.'],[/estress|sobrecarreg|cansad|exaust/,'Parece que você está carregando muita coisa. Fazer uma pausa curta, beber água e respirar fundo pode dar um respiro. O que está pesando mais agora?']];
async function reply(){const typing=bub('Escrevendo...','a');let out=null;
if(sampleFn&&!aiOff){try{const p=SYS+'\n\nConversa até agora:\n'+hist.slice(-12).map(m=>(m.r==='u'?'Pessoa: ':'Assistente: ')+m.t).join('\n')+'\nAssistente:';const r=await sampleFn(p,{cache:false,modelTier:'quick'});out=(r.text||'').trim()}catch(e){if(e&&e.code==='not_granted')aiOff=true}}
if(!out){const n=norm(hist[hist.length-1].t);const f=FB.find(x=>x[0].test(n));out=f?f[1]:'Obrigado por compartilhar isso comigo. Estou aqui e quero entender melhor. Quer me contar um pouco mais sobre como você está se sentindo?'}
typing.textContent=out;hist.push({r:'a',t:out});$('cl').scrollTop=1e5}
function send(){const t=$('ci').value.trim();if(!t)return;$('ci').value='';bub(t,'u');hist.push({r:'u',t});
if(CR.test(norm(t))){const m='Sinto muito que você esteja sofrendo tanto. Sua vida importa. Por favor, fale agora com uma pessoa: ligue 188 (CVV, gratuito, 24 horas) ou 192 (SAMU) se estiver em perigo. Não fique sozinho neste momento.';bub(m,'a');hist.push({r:'a',t:m});$('sos').classList.add('on');return}
reply()}
$('cs').onclick=send;$('ci').onkeydown=e=>{if(e.key==='Enter'&&!e.shiftKey){e.preventDefault();send()}};
/* exercícios */
const EX=[{n:'Respiração 4-7-8',d:'Acalma o ritmo. 4 ciclos.',k:'b',c:4,p:[['Inspire',4,'in'],['Segure',7,'hold'],['Solte devagar',8,'out']]},
{n:'Respiração quadrada',d:'Equilíbrio em 4 tempos.',k:'b',c:5,p:[['Inspire',4,'in'],['Segure',4,'hold'],['Solte',4,'out'],['Pausa',4,'hold']]},
{n:'Meditação de 1 minuto',d:'Respire e apenas observe.',k:'b',c:6,p:[['Inspire',4,'in'],['Solte',6,'out']]},
{n:'Atenção plena 5-4-3-2-1',d:'Traz você para o agora.',k:'s',s:['Respire fundo uma vez. Olhe ao redor com calma.','Encontre 5 coisas que você consegue ver. Observe cores e formas.','Perceba 4 coisas que você consegue tocar. Sinta a textura.','Escute 3 sons ao seu redor, perto ou distante.','Note 2 cheiros, ou lembre de dois cheiros de que você gosta.','Perceba 1 gosto na boca. Respire fundo mais uma vez.','Muito bem. Você voltou para o momento presente.']},
{n:'Relaxamento do corpo',d:'Soltar a tensão, parte por parte.',k:'s',s:['Sente ou deite de forma confortável. Feche os olhos, se quiser.','Aperte os pés e as pernas por 5 segundos. Agora solte e sinta o alívio.','Aperte a barriga e as mãos por 5 segundos. Solte devagar.','Levante os ombros até as orelhas. Segure um pouco e solte.','Franza o rosto todo. Agora relaxe a testa, os olhos e a mandíbula.','Respire fundo e sinta o corpo mais pesado e solto.','Quando quiser, abra os olhos com calma.']},
{n:'Pausa de gratidão',d:'Um olhar gentil para o dia.',k:'s',s:['Respire fundo e desacelere por um instante.','Pense em algo pequeno que foi bom hoje, mesmo que simples.','Pense em uma pessoa que te faz bem. Imagine ela por um momento.','Agradeça a você mesmo por ter chegado até aqui hoje.']}];
let T1,T2;function stopEx(){clearTimeout(T1);clearInterval(T2);$('runner').style.display='none'}
EX.forEach(x=>{const b=mk('button','tile');b.append(mk('b','',x.n),mk('small','',x.d));b.onclick=()=>x.k==='b'?breath(x):steps(x);$('ex').appendChild(b)});
function shell(x){stopEx();const r=$('runner');r.style.display='block';r.innerHTML='';r.append(mk('h2','',x.n));r.scrollIntoView({behavior:'smooth'});return r}
function breath(x){const r=shell(x);const st=mk('div','stage'),o=mk('div','orb'),ph=mk('div','ph'),cy=mk('div','sub');st.append(o,ph,cy);const sp=mk('button','btn alt','Parar');sp.onclick=stopEx;r.append(st,sp);
let i=0,c=0;function go(){const p=x.p[i];ph.textContent=p[0];o.style.transitionDuration=p[1]+'s';if(p[2]==='in')o.style.transform='scale(1)';if(p[2]==='out')o.style.transform='scale(.55)';let n=p[1];o.textContent=n;clearInterval(T2);T2=setInterval(()=>{n--;o.textContent=n>0?n:''},1000);cy.textContent='Ciclo '+(c+1)+' de '+x.c;
T1=setTimeout(()=>{i++;if(i>=x.p.length){i=0;c++;if(c>=x.c){clearInterval(T2);o.textContent='';ph.textContent='Muito bem. Respire normalmente.';cy.textContent='';return}}go()},p[1]*1000)}
o.style.transform='scale(.55)';setTimeout(go,300)}
function steps(x){const r=shell(x);let i=0;const t=mk('div','stp'),p=mk('div','sub'),a=mk('button','btn alt','Voltar'),n=mk('button','btn','Próximo');
function s(){t.textContent=x.s[i];p.textContent='Passo '+(i+1)+' de '+x.s.length;a.disabled=i===0;n.textContent=i===x.s.length-1?'Concluir':'Próximo'}
a.onclick=()=>{i--;s()};n.onclick=()=>{if(i===x.s.length-1){stopEx();toast('Exercício concluído. Bom trabalho.');return}i++;s()};r.append(t,p,a,n);s()}
/* desabafo */
$('vs').onclick=()=>{const t=$('vt').value.trim();if(!t)return;vents.unshift({id:Date.now(),d:new Date().toISOString(),t});save('ml_vent',vents);$('vt').value='';renderVent();toast('Guardado só neste aparelho')};
$('vr').onclick=()=>{const t=$('vt');if(!t.value.trim())return;t.classList.add('gone');setTimeout(()=>{t.value='';t.classList.remove('gone');toast('Solto. Respire fundo.')},900)};
function renderVent(){const l=$('vl');l.innerHTML='';if(!vents.length){l.appendChild(mk('p','sub','Nada guardado.'));return}
vents.forEach(e=>{const r=mk('div','ent blur');const b=mk('div','tx',e.t);b.onclick=()=>r.classList.toggle('blur');const w=mk('div');w.style.flex='1';w.append(mk('small','',fmt(e.d)),b);r.append(w);const x=mk('button','','Apagar');x.onclick=()=>{vents=vents.filter(k=>k.id!==e.id);save('ml_vent',vents);renderVent()};r.append(x);l.appendChild(r)})}
renderVent();
/* evolução */
function chart(){const days=[];for(let i=13;i>=0;i--){const d=new Date();d.setDate(d.getDate()-i);days.push(d)}
const avg=days.map(d=>{const k=dk(d),es=diary.filter(e=>dk(new Date(e.d))===k);return es.length?es.reduce((s,e)=>s+e.m,0)/es.length:null});
const box=$('ch');
if(!avg.some(v=>v!=null)){box.innerHTML='';box.appendChild(mk('p','sub','Ainda não há registros. Anote como você se sente para ver o gráfico aqui.'))}
else{const W=600,H=220,pl=30,pb=26,sx=i=>pl+i*(W-pl-10)/13,sy=v=>H-pb-(v-1)*(H-pb-14)/4;let s='<svg class="chart" viewBox="0 0 '+W+' '+H+'" role="img" aria-label="Gráfico do humor nos últimos 14 dias">';
for(let v=1;v<=5;v++)s+='<line x1="'+pl+'" x2="'+(W-10)+'" y1="'+sy(v)+'" y2="'+sy(v)+'" stroke="var(--line)"/><text x="4" y="'+(sy(v)+5)+'" font-size="15" fill="var(--dim)">'+M[v-1][0]+'</text>';
let pts=[];avg.forEach((v,i)=>{if(v!=null)pts.push(sx(i)+','+sy(v))});s+='<polyline points="'+pts.join(' ')+'" fill="none" stroke="var(--lilac)" stroke-width="3" stroke-linejoin="round"/>';
avg.forEach((v,i)=>{if(v!=null)s+='<circle cx="'+sx(i)+'" cy="'+sy(v)+'" r="5" fill="var(--blue)"/>';if(i%2===0)s+='<text x="'+sx(i)+'" y="'+(H-6)+'" font-size="13" text-anchor="middle" fill="var(--dim)">'+days[i].getDate()+'</text>'});
box.innerHTML=s+'</svg>'}
const set=new Set(diary.map(e=>dk(new Date(e.d))));let streak=0;const d=new Date();if(!set.has(dk(d)))d.setDate(d.getDate()-1);while(set.has(dk(d))){streak++;d.setDate(d.getDate()-1)}
const mean=diary.length?(diary.reduce((s,e)=>s+e.m,0)/diary.length):0;
$('st').innerHTML='';[[diary.length,'registros'],[diary.length?M[Math.round(mean)-1][0]:'–','humor médio'],[streak,'dias seguidos']].forEach(([a,b])=>{const e=mk('div','stat');e.append(mk('b','',a),b);$('st').appendChild(e)})}
/* ajuda e privacidade */
$('sosOpen').onclick=()=>{$('sos').classList.add('on');$('sosClose').focus()};
$('sosClose').onclick=()=>$('sos').classList.remove('on');
addEventListener('keydown',e=>{if(e.key==='Escape')$('sos').classList.remove('on')});
let armed=false;$('del').onclick=()=>{if(!armed){armed=true;$('del').textContent='Tem certeza? Toque de novo para excluir';setTimeout(()=>{armed=false;$('del').textContent='Excluir tudo'},5000);return}
diary=[];vents=[];try{localStorage.removeItem('ml_diary');localStorage.removeItem('ml_vent')}catch(e){}renderDiary();renderVent();armed=false;$('del').textContent='Excluir tudo';toast('Todos os dados foram excluídos')};
route();
</script>
</body>
</html>
