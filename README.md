<!doctype html>
<html lang="fr"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Formation intello</title>
<style>
:root{--bg:#eef3f1;--card:#fff;--ink:#14302b;--line:#c5d5d0;--main:#0f6b57;--on:#fff;--bad:#a3341f;color-scheme:light}
@media(prefers-color-scheme:dark){:root{--bg:#0f1e1b;--card:#17302a;--ink:#e6f1ed;--line:#35544c;--main:#5cc7a8;--on:#08221b;--bad:#ff9b85;color-scheme:dark}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,sans-serif}
main{max-width:640px;margin:auto;padding:16px}
h1{font:700 1.6rem Georgia,serif;margin:0 0 12px}
nav{display:flex;gap:6px}
button,input,textarea,select{font:inherit;color:inherit;border:1px solid var(--line);border-radius:8px;background:var(--card);padding:10px}
nav button{flex:1}
.on{background:var(--main);color:var(--on)}
input,textarea,select{width:100%;margin:4px 0 10px}
.q{background:var(--card);border-left:5px solid var(--main);border-radius:8px;padding:12px;margin:0 0 12px;overflow-wrap:anywhere}
.c{display:block;width:100%;text-align:left;margin-top:6px}
.ko{color:var(--bad);border-color:var(--bad)}
</style></head><body><main>
<h1>Formation intello</h1>
<nav><button data-v="jouer">S’entraîner</button><button data-v="admin">Administrateur</button></nav>
<p id="msg" role="status">Connexion à la base…</p>
<div id="view"></div>
</main>
<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/13.1.0/firebase-app.js";
import {initializeFirestore,persistentLocalCache,collection,doc,addDoc,setDoc,deleteDoc,onSnapshot,query,orderBy} from "https://www.gstatic.com/firebasejs/13.1.0/firebase-firestore.js";
import {getAuth,signInWithEmailAndPassword,signOut,onAuthStateChanged} from "https://www.gstatic.com/firebasejs/13.1.0/firebase-auth.js";

const app=initializeApp({
  apiKey:"AIzaSyCBpm4pJRAffLqzJ0dSZ4wfqQMNCFi4ovY",
  authDomain:"formation-intello.firebaseapp.com",
  projectId:"formation-intello",
  storageBucket:"formation-intello.firebasestorage.app",
  messagingSenderId:"698716283255",
  appId:"1:698716283255:web:c37b030c677101d15a4172"
});
const db=initializeFirestore(app,{localCache:persistentLocalCache()});
const auth=getAuth(app);

let Q=[],S=[],view='jouer',edit=null,user=null,stop=null,answers={};
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"]/g,c=>'&#'+c.charCodeAt(0)+';');
const say=t=>$('msg').textContent=t;
const fail=e=>say('Action impossible : '+(e.code||e.message));
const num=id=>Q.findIndex(q=>q.id===id)+1;

onSnapshot(query(collection(db,'questions'),orderBy('date')),r=>{
  Q=r.docs.map(d=>({...d.data(),id:d.id}));
  say(Q.length+' question(s)');
  if(view==='jouer'||!edit)show();
},fail);

onAuthStateChanged(auth,u=>{
  user=u;S=[];if(stop)stop();stop=null;
  if(u)stop=onSnapshot(collection(db,'signalements'),r=>{
    S=r.docs.map(d=>({...d.data(),id:d.id}));if(!edit)show();
  },fail);
  show();
});

function show(){
  document.querySelectorAll('nav button').forEach(b=>b.className=b.dataset.v===view?'on':'');
  let h='';
  if(view==='jouer'){
    h=Q.map((q,i)=>`<div class="q"><b>${i+1}. ${esc(q.t)}</b>`+q.c.map((c,j)=>{
      const a=answers[q.id],k=a===undefined?'':j===q.r?'on':j===a?'ko':'';
      return `<button class="c ${k}" data-a="rep" data-id="${q.id}" data-j="${j}">${'ABCD'[j]}. ${esc(c)}${k==='on'?' ✓':k==='ko'?' ✗':''}</button>`;
    }).join('')+`<p><button data-a="sig" data-id="${q.id}">Signaler une erreur</button></p><div id="s${q.id}"></div></div>`).join('')||'<p>Aucune question pour le moment.</p>';
  }else if(!user){
    h='<div class="q"><label>E-mail<input id="em" type="email"></label><label>Mot de passe<input id="pw" type="password"></label><button class="on" data-a="in">Se connecter</button></div>';
  }else{
    const q=Q.find(x=>x.id===edit)||{t:'',c:['','','',''],r:0};
    h=`<button data-a="out">Se déconnecter</button>`+
    `<h2>Signalements (${S.length})</h2>`+S.map(s=>`<div class="q">Question ${num(s.q)||'supprimée'} : ${esc(s.msg)}<br><button data-a="edit" data-id="${esc(s.q)}">Corriger</button> <button data-a="done" data-id="${s.id}">Classer</button></div>`).join('')+
    `<div class="q"><b>${edit?'Corriger la question '+num(edit):'Nouvelle question'}</b><label>Énoncé<textarea id="t">${esc(q.t)}</textarea></label>`+
    q.c.map((c,i)=>`<label>Choix ${'ABCD'[i]}<input id="c${i}" value="${esc(c)}"></label>`).join('')+
    `<label>Bonne réponse<select id="r">${[0,1,2,3].map(i=>`<option value="${i}" ${i===q.r?'selected':''}>${'ABCD'[i]}</option>`).join('')}</select></label><button class="on" data-a="ok">Enregistrer</button> <button data-a="new">Vider</button></div>`+
    Q.map((q,i)=>`<div class="q">${i+1}. ${esc(q.t)}<br><button data-a="edit" data-id="${q.id}">Corriger</button> <button data-a="del" data-id="${q.id}">Supprimer</button></div>`).join('')+
    `<div class="q"><label>Importer votre sauvegarde<textarea id="x" rows="4"></textarea></label><button data-a="imp">Importer</button></div>`;
  }
  $('view').innerHTML=h;
}

document.addEventListener('click',async e=>{
  const b=e.target.closest('button');if(!b)return;
  const {a,id,v,j}=b.dataset;
  try{
    if(v){view=v;edit=null;answers={};show();return}
    if(a==='rep'){if(answers[id]===undefined){answers[id]=+j;show()}return}
    if(a==='sig'){$('s'+id).innerHTML=`<input id="m${id}" maxlength="400" placeholder="Quelle est l’erreur ?"><button data-a="send" data-id="${id}">Envoyer</button>`;return}
    if(a==='send'){
      const msg=$('m'+id).value.trim();if(!msg)return;
      $('s'+id).textContent='Envoi en cours…';
      await addDoc(collection(db,'signalements'),{q:id,msg,date:Date.now()});
      const z=$('s'+id);if(z)z.textContent='Signalement envoyé. Merci.';return}
    if(a==='in'){await signInWithEmailAndPassword(auth,$('em').value.trim(),$('pw').value);return}
    if(a==='out'){await signOut(auth);return}
    if(a==='new'){edit=null;show()}
    if(a==='edit'){if(!num(id))return;edit=id;show();$('t').scrollIntoView()}
    if(a==='done')await deleteDoc(doc(db,'signalements',id));
    if(a==='del'){
      if(b.textContent!=='Confirmer'){b.textContent='Confirmer';return}
      await deleteDoc(doc(db,'questions',id))}
    if(a==='ok'){
      const q={t:$('t').value.trim(),c:[0,1,2,3].map(i=>$('c'+i).value.trim()),r:+$('r').value};
      if(!q.t||q.c.some(c=>!c)){say('Remplissez l’énoncé et les quatre choix.');return}
      q.date=Q.find(x=>x.id===edit)?.date||Date.now();
      say('Enregistrement en cours…');
      await setDoc(edit?doc(db,'questions',edit):doc(collection(db,'questions')),q);
      edit=null;show();say('Question enregistrée.')}
    if(a==='imp'){
      const d=JSON.parse($('x').value),n=Date.now();
      if(!d.every(q=>q.t&&q.c?.length===4))throw new Error('sauvegarde non valide');
      b.disabled=true;
      await Promise.all(d.map((q,i)=>setDoc(doc(collection(db,'questions')),{t:q.t,c:q.c,r:q.r,date:n+i})));
      say(d.length+' question(s) importée(s).');show()}
  }catch(err){fail(err)}
});
show();
</script></body></html>
