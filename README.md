<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="mobile-web-app-capable" content="yes">
<title>Сева</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%}
body{font-family:system-ui,-apple-system,Segoe UI,sans-serif;background:#0e1320;color:#e7ecf5;display:flex;flex-direction:column}
#auth{margin:auto;background:#161e30;padding:28px;border-radius:14px;width:min(340px,92vw)}
#auth h1{margin-bottom:16px;font-size:22px}
#auth input{width:100%;padding:10px;margin-bottom:10px;border-radius:8px;border:1px solid #2a3550;background:#0e1320;color:#fff}
#auth button{width:100%;padding:10px;border:0;border-radius:8px;background:#3f7dff;color:#fff;font-size:15px;cursor:pointer}
#auth .switch{margin-top:12px;text-align:center;color:#7f92b8;cursor:pointer;font-size:14px}
#err{color:#ff7a7a;font-size:13px;margin-bottom:8px;min-height:16px}
#app{display:none;flex:1;min-height:0}
#app.show{display:flex}
#sidebar{width:280px;background:#141b2c;display:flex;flex-direction:column;flex-shrink:0}
#sidebar .top{padding:12px;display:flex;gap:8px;align-items:center;border-bottom:1px solid #232d45}
#newchat{border:0;border-radius:8px;background:#3f7dff;color:#fff;padding:6px 10px;cursor:pointer}
#chatlist{flex:1;overflow-y:auto;padding:6px}
#chatlist h3{font-size:11px;color:#7f92b8;padding:10px 8px 4px;text-transform:uppercase;letter-spacing:.5px}
.chat{padding:10px;border-radius:10px;cursor:pointer}
.chat:hover,.chat.active{background:#1f2a44}
.chat .nm{font-weight:600}
.chat .lst{font-size:12px;color:#7f92b8;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#main{flex:1;display:flex;flex-direction:column;min-width:0}
header{background:#1a2233;padding:10px 14px;font-weight:700;display:flex;gap:10px;align-items:center}
#me{color:#7f92b8;font-size:13px;font-weight:400;margin-left:auto}
#back,#callbtn{border:0;background:none;color:#fff;font-size:20px;cursor:pointer}
#callbtn{display:none;font-size:18px}
#msgs{flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:10px}
.msg{max-width:70%;background:#1c2740;padding:8px 12px;border-radius:12px;align-self:flex-start}
.msg.mine{background:#2b4a8f;align-self:flex-end}
.msg .who{font-size:12px;color:#8fa5cf;margin-bottom:2px}
.msg.mine .who{color:#a9c2ff}
.msg .txt{white-space:pre-wrap;word-break:break-word}
.msg .file{display:block;color:#7fb0ff;text-decoration:none;margin-top:4px}
#bar{display:flex;gap:8px;padding:10px;border-top:1px solid #232d45;background:#141b2c}
#bar input[type=text]{flex:1;padding:10px;border-radius:8px;border:1px solid #2a3550;background:#0e1320;color:#fff}
#bar button{padding:10px 14px;border:0;border-radius:8px;background:#3f7dff;color:#fff;cursor:pointer}
#callov{position:fixed;inset:0;background:rgba(8,12,22,.96);display:none;flex-direction:column;align-items:center;justify-content:center;gap:14px;z-index:50}
#callov.show{display:flex}
#cname{font-size:24px;font-weight:700}
#cstate{color:#7f92b8}
#callstatus{color:#7f92b8;font-size:13px}
#callov button{border:0;border-radius:50%;width:60px;height:60px;font-size:22px;cursor:pointer;color:#fff}
#cmute{background:#2a3550}
#caccept{background:#2fa860}
#cdecline,#changup{background:#d84a4a}
@media(max-width:640px){
  #sidebar{position:absolute;top:0;bottom:0;left:0;width:82%;z-index:5}
  #main{width:100%}
  body.chat-open #sidebar{display:none}
  body.chat-open #back{display:block}
}
</style>
</head>
<body>
<div id="auth">
  <h1>Сева 💬</h1>
  <div id="err"></div>
  <input id="username" placeholder="Имя пользователя">
  <input id="password" type="password" placeholder="Пароль">
  <button id="go">Войти</button>
  <div class="switch" id="sw">Нет аккаунта? Зарегистрироваться</div>
</div>
<div id="app">
  <div id="sidebar">
    <div class="top"><strong>Сева</strong><span style="flex:1"></span><button id="newchat">+ чат</button></div>
    <div id="chatlist"></div>
  </div>
  <div id="main">
    <header><button id="back">←</button><button id="callbtn">📞</button><span id="chatname">Выберите чат</span><span id="me"></span></header>
    <div id="msgs"></div>
    <div id="bar">
      <input type="file" id="file" style="display:none">
      <button id="attach" title="Прикрепить файл">📎</button>
      <input type="text" id="text" placeholder="Сообщение…">
      <button id="send">➤</button>
    </div>
  </div>
</div>
<div id="callov">
  <div id="cname"></div>
  <div id="cstate"></div>
  <div id="callstatus"></div>
  <div style="display:flex;gap:16px;margin-top:10px">
    <button id="cmute" title="Микрофон">🔊</button>
    <button id="caccept" title="Принять">✓</button>
    <button id="cdecline" title="Отклонить">✕</button>
    <button id="changup" title="Завершить">✕</button>
  </div>
</div>
<audio id="remote" autoplay></audio>
<script>
let token=localStorage.getItem("seva_token")||"", me=null, chats=[], users=[], current=0, lastId=0, lastSignal=0, reg=false, pending=null;
let pc=null, localStream=null, callPeer=null, callName="", callIncoming=false, inCall=false, callTimeout=null, pendingIce=[];
const $=id=>document.getElementById(id);
const ICE={iceServers:[{urls:["stun:stun.l.google.com:19302","stun:stun1.l.google.com:19302"]}]};
async function api(p,body,method){
  const o={method:method||(body?"POST":"GET"),headers:{"X-Token":token}};
  if(body){o.headers["Content-Type"]="application/json";o.body=JSON.stringify(body)}
  const r=await fetch("/api"+p,o), d=await r.json().catch(()=>({}));
  if(!r.ok){if(r.status===401)logout();throw new Error(d.error||"Ошибка")}
  return d;
}
function esc(s){return (s||"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
$("sw").onclick=()=>{reg=!reg;$("go").textContent=reg?"Создать аккаунт":"Войти";
  $("sw").textContent=reg?"Уже есть аккаунт? Войти":"Нет аккаунта? Зарегистрироваться";$("err").textContent=""};
$("go").onclick=async()=>{try{
  const d=await api(reg?"/register":"/login",{username:$("username").value.trim(),password:$("password").value});
  token=d.token;localStorage.setItem("seva_token",token);start();
}catch(e){$("err").textContent=e.message||String(e)}};
function logout(){localStorage.removeItem("seva_token");token="";location.reload()}
async function start(){
  $("auth").style.display="none";$("app").classList.add("show");
  me=await api("/me");$("me").textContent="@"+me.username;
  await refresh();setInterval(tick,1500);
}
async function tick(){
  await poll().catch(()=>{});
  await pollSignals().catch(()=>{});
  await refresh().catch(()=>{});
}
async function refresh(){chats=await api("/chats");users=await api("/users");renderChats()}
function renderChats(){
  let h="<h3>Чаты</h3>";
  chats.forEach(c=>{h+='<div class="chat '+(c.id==current?"active":"")+'" data-id="'+c.id+'"><div class="nm">'+esc(c.name)+'</div>'+(c.last?'<div class="lst">'+esc(c.last)+'</div>':"")+'</div>'});
  h+="<h3>Люди</h3>";
  users.filter(u=>u.id!==me.id).forEach(u=>{h+='<div class="chat" data-user="'+u.id+'"><div class="nm">'+esc(u.username)+'</div><div class="lst">написать</div></div>'});
  $("chatlist").innerHTML=h;
  document.querySelectorAll(".chat").forEach(el=>{el.onclick=async()=>{
    let id;
    if(el.dataset.user){const d=await api("/chats",{with_user_id:+el.dataset.user});await refresh();id=d.id;}
    else id=+el.dataset.id;
    openChat(id);document.body.classList.add("chat-open");
  }});
}
$("newchat").onclick=async()=>{
  const n=prompt("Название чата:");if(!n)return;
  const d=await api("/chats",{name:n});await refresh();openChat(d.id);
};
async function openChat(id){
  current=id;lastId=0;$("msgs").innerHTML="";
  const c=chats.find(x=>x.id===id);$("chatname").textContent=c?c.name:"";
  $("callbtn").style.display=(c&&c.peer)?"inline":"none";
  await poll().catch(()=>{});
}
async function poll(){
  if(!current)return;
  const d=await api("/messages?chat_id="+current+"&after="+lastId);
  d.forEach(m=>{if(m.id>lastId)lastId=m.id;add(m)});
  $("msgs").scrollTop=$("msgs").scrollHeight;
}
function add(m){
  const div=document.createElement("div");
  div.className="msg"+(m.user===me.id?" mine":"");
  let inner='<div class="who">'+esc(m.username)+" · "+new Date(m.ts*1000).toLocaleTimeString([],{hour:"2-digit",minute:"2-digit"})+'</div>';
  if(m.text)inner+='<div class="txt">'+esc(m.text)+'</div>';
  if(m.file)inner+='<a class="file" href="/api/file?id='+m.file.id+'&token='+token+'" download>📎 '+esc(m.file.name)+'</a>';
  div.innerHTML=inner;$("msgs").appendChild(div);
}
$("send").onclick=send;
$("text").addEventListener("keydown",e=>{if(e.key==="Enter")send()});
async function send(){
  if(!current)return;
  const t=$("text").value.trim();
  if(!t&&!pending)return;
  const body={chat_id:current,text:t};
  if(pending){body.file=pending;pending=null;$("attach").textContent="📎"}
  $("text").value="";
  await api("/messages",body).catch(()=>{});
  await refresh();
}
$("attach").onclick=()=>$("file").click();
$("file").onchange=()=>{
  const f=$("file").files[0];if(!f)return;
  if(f.size>15*1024*1024){alert("Файл больше 15 МБ");return}
  const r=new FileReader();
  r.onload=()=>{pending={name:f.name,mime:f.type||"application/octet-stream",data:r.result.split(",")[1]};$("attach").textContent="✔";$("text").focus()};
  r.readAsDataURL(f);
};
$("back").onclick=()=>document.body.classList.remove("chat-open");

/* ===== Звонки ===== */
$("callbtn").onclick=async()=>{
  const c=chats.find(x=>x.id===current);
  if(!c||!c.peer){alert("Звонить можно только в личном чате");return}
  if(inCall)return;
  callPeer=c.peer;callName=c.name;callIncoming=false;inCall=true;
  $("cname").textContent=callName;$("cstate").textContent="Звоним…";$("callstatus").textContent="";
  $("caccept").style.display="none";$("cdecline").style.display="none";
  $("cmute").style.display="none";$("changup").style.display="inline-block";
  $("callov").classList.add("show");
  try{localStream=await navigator.mediaDevices.getUserMedia({audio:true})}
  catch(e){endCall(false);alert("Нужен доступ к микрофону");return}
  clearTimeout(callTimeout);
  callTimeout=setTimeout(()=>{if(inCall&&!pc){$("cstate").textContent="Не отвечает";setTimeout(()=>endCall(false),2000)}},45000);
  await api("/signal",{to:callPeer,type:"call"}).catch(()=>endCall(false));
};
function newPc(){
  const p=new RTCPeerConnection(ICE);
  p.onicecandidate=e=>{if(e.candidate)api("/signal",{to:callPeer,type:"ice",data:{c:e.candidate.toJSON()}}).catch(()=>{})};
  p.ontrack=e=>{$("remote").srcObject=e.streams[0]};
  p.onconnectionstatechange=()=>{
    if(!pc)return;
    if(p.connectionState==="connected")$("cstate").textContent="Соединено";
    if(["failed","disconnected","closed"].includes(p.connectionState))endCall(false);
  };
  localStream.getTracks().forEach(t=>p.addTrack(t,localStream));
  return p;
}
function flushIce(){
  while(pendingIce.length&&pc&&pc.remoteDescription){
    const c=pendingIce.shift();
    pc.addIceCandidate(new RTCIceCandidate(c)).catch(()=>{});
  }
}
async function acceptCall(){
  callIncoming=false;inCall=true;
  $("caccept").style.display="none";$("cdecline").style.display="none";
  $("cstate").textContent="Соединяем…";
  $("cmute").style.display="inline-block";$("changup").style.display="inline-block";
  try{localStream=await navigator.mediaDevices.getUserMedia({audio:true})}
  catch(e){endCall(true);alert("Нужен доступ к микрофону");return}
  pc=newPc();
  await api("/signal",{to:callPeer,type:"accept"}).catch(()=>endCall(false));
}
async function declineCall(){
  callIncoming=false;
  await api("/signal",{to:callPeer,type:"decline"}).catch(()=>{});
  endCall(false);
}
async function endCall(send){
  clearTimeout(callTimeout);
  if(send&&callPeer)api("/signal",{to:callPeer,type:"hangup"}).catch(()=>{});
  if(pc){try{pc.close()}catch(e){}pc=null}
  if(localStream){localStream.getTracks().forEach(t=>t.stop());localStream=null}
  $("remote").srcObject=null;inCall=false;callPeer=null;pendingIce=[];
  $("callov").classList.remove("show");
}
$("changup").onclick=()=>endCall(true);
$("cdecline").onclick=declineCall;
$("caccept").onclick=acceptCall;
$("cmute").onclick=()=>{
  if(!localStream)return;
  const on=localStream.getTracks()[0].enabled=!localStream.getTracks()[0].enabled;
  $("cmute").textContent=on?"🔊":"🔇";
};
function onSignal(s){
  if(s.type==="call"){
    if(Date.now()/1000-s.ts>60){api("/signal",{to:s.from,type:"decline"}).catch(()=>{});return}
    if(inCall){api("/signal",{to:s.from,type:"decline"}).catch(()=>{});return}
    callPeer=s.from;callName=s.from_name;callIncoming=true;
    $("cname").textContent=callName;$("cstate").textContent="Входящий звонок…";
    $("caccept").style.display="inline-block";$("cdecline").style.display="inline-block";
    $("cmute").style.display="none";$("changup").style.display="none";
    $("callov").classList.add("show");
    if(navigator.vibrate)navigator.vibrate([300,200,300]);
  }
  else if(s.type==="accept"&&!pc){
    (async()=>{pc=newPc();
      const o=await pc.createOffer();await pc.setLocalDescription(o);
      await api("/signal",{to:callPeer,type:"offer",data:{sdp:o}}).catch(()=>endCall(false));
    })();
  }
  else if(s.type==="decline"){$("cstate").textContent="Звонок отклонён";setTimeout(()=>endCall(false),1500)}
  else if(s.type==="offer"){
    (async()=>{if(!pc)return;
      await pc.setRemoteDescription(new RTCSessionDescription(s.data.sdp));
      const a=await pc.createAnswer();await pc.setLocalDescription(a);
      await api("/signal",{to:callPeer,type:"answer",data:{sdp:a}}).catch(()=>endCall(false));
      flushIce();
    })();
  }
  else if(s.type==="answer"){
    (async()=>{if(!pc)return;
      await pc.setRemoteDescription(new RTCSessionDescription(s.data.sdp));flushIce();
    })();
  }
  else if(s.type==="ice"){
    if(pc&&pc.remoteDescription)pc.addIceCandidate(new RTCIceCandidate(s.data.c)).catch(()=>{});
    else pendingIce.push(s.data.c);
  }
  else if(s.type==="hangup")endCall(false);
}
async function pollSignals(){
  const d=await api("/signals?after="+lastSignal);
  d.forEach(s=>{if(s.id>lastSignal)lastSignal=s.id;onSignal(s)});
}
if(token){api("/me").then(d=>{me=d;start()}).catch(()=>$("auth").style.display="block")}
else $("auth").style.display="block";
</script>
</body>
</html>
