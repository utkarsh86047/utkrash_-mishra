<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CITS Exam - Turner Trade</title>
<style>
  /* Maine yaha zyada fancy CSS nahi rakha, simple rakha hai taaki koi bhi samajh sake */
  *{box-sizing:border-box;margin:0;padding:0;font-family:Arial, sans-serif;}
  body{background:#eef2f5;color:#111;min-height:100vh;display:flex;flex-direction:column;}
  header{background:#0b2f4a;color:#fff;text-align:center;padding:16px 10px;}
  header h1{font-size:22px;}
  header p{font-size:13px;margin-top:4px;color:#dbeafe;}
  .yellow-patti{background:#facc15;color:#000;font-weight:bold;font-size:13px;padding:6px;text-align:center;}
  .wrap{max-width:900px;width:95%;margin:18px auto;flex:1;}
  .card{background:#fff;border:1px solid #cbd5e1;border-radius:8px;padding:18px;margin-bottom:16px;}
  h2{font-size:18px;color:#0b2f4a;border-bottom:2px solid #facc15;padding-bottom:6px;margin-bottom:12px;}
  h3{font-size:16px;}
  label{display:block;font-weight:bold;font-size:13px;margin-top:10px;color:#334155;}
  input,select,textarea{width:100%;padding:9px 10px;margin:6px 0 10px;border:1.5px solid #94a3b8;border-radius:6px;font-size:14px;}
  textarea{min-height:90px;}
  .btn{background:#1d63b8;color:#fff;border:1px solid #000;padding:9px 14px;border-radius:6px;font-weight:bold;cursor:pointer;margin:4px 4px 4px 0;font-size:13px;}
  .btn-success{background:#15803d;}
  .btn-danger{background:#b91c1c;}
  .btn-accent{background:#facc15;color:#000;}
  .btn-dark{background:#0b2f4a;}
  .hidden{display:none !important;}
  .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;}
  .tile{border:2px solid #cbd5e1;border-radius:8px;padding:18px 10px;text-align:center;cursor:pointer;background:#f8fafc;}
  .tile:hover{border-color:#1d63b8;background:#eff6ff;}
  .q-box{background:#f8fafc;border-left:4px solid #1d63b8;padding:12px;border-radius:6px;margin-bottom:12px;}
  .opt{display:flex;align-items:center;gap:10px;background:#fff;border:1px solid #94a3b8;padding:8px 10px;border-radius:6px;margin-top:7px;cursor:pointer;}
  .opt input{width:auto;margin:0;}
  .topbar{position:sticky;top:0;z-index:10;background:#0b2f4a;color:#fff;padding:12px;border-radius:8px;display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;}
  .alert{background:#fef2f2;border:1px solid #b91c1c;color:#b91c1c;padding:9px;border-radius:6px;font-weight:bold;margin-bottom:10px;}
  .notice{background:#eff6ff;border:1px solid #93c5fd;color:#1e3a8a;padding:9px;border-radius:6px;font-size:13px;margin-bottom:10px;}
  table{width:100%;border-collapse:collapse;margin-top:10px;font-size:13px;}
  th,td{border:1px solid #000;padding:8px;text-align:left;}
  th{background:#0b2f4a;color:#fff;}
  tr:nth-child(even){background:#f1f5f9;}
  footer{text-align:center;padding:12px;background:#0b2f4a;color:#cbd5e1;font-size:12px;}
  .sign-area{display:none;justify-content:space-between;margin-top:40px;font-size:14px;}
  @media(max-width:700px){.grid-3{grid-template-columns:1fr;}}
  @media print{
    header,footer,.no-print{display:none !important;}
    body{background:#fff;}
    .card{border:1px solid #000;box-shadow:none;}
    .sign-area{display:flex !important;}
  }
</style>
</head>
<body>

<header>
  <h1>CITS Smart Exam & Marksheet</h1>
  <p>Turner Trade | Roster Verified | Ek Baar Attempt | Sir Ke Control Me Result</p>
  <p id="aajKiDate" style="font-size:12px;margin-top:4px;"></p>
</header>
<div class="yellow-patti">Note: Ye portal ek hi mobile / laptop ke browser me data save karta hai. Dusre phone me result nahi dikhega.</div>

<div class="wrap">

  <!-- HOME PAGE - 3 dabbe -->
  <div id="home-view" class="card">
    <h2>Portal Chunein</h2>
    <div class="grid-3">
      <div class="tile" onclick="openStudentLogin()">
        <h3>Student Exam</h3>
        <p style="font-size:13px;color:#475569;margin-top:6px;">Roll No + PIN se exam dein</p>
      </div>
      <div class="tile" onclick="openStudentMarksheetView()">
        <h3>Class Marksheet</h3>
        <p style="font-size:13px;color:#475569;margin-top:6px;">Sir ke publish karne ke baad result dekhein</p>
      </div>
      <div class="tile" onclick="openInstructorLogin()">
        <h3>Instructor Panel</h3>
        <p style="font-size:13px;color:#475569;margin-top:6px;">Roster, PIN, Test, Results</p>
      </div>
    </div>
    <p style="font-size:12px;color:#64748b;margin-top:14px;">Agar exam ke beech page refresh kiya to exam band ho sakta hai. Isliye beech me back mat dabana.</p>
  </div>

  <!-- SIR KA LOGIN -->
  <div id="instructor-login-view" class="card hidden">
    <h2>Instructor Login</h2>
    <label>Password (Pehli baar: <b>sir123</b>)</label>
    <input type="password" id="inst-pass-input" placeholder="Password daalein">
    <button class="btn" onclick="loginInstructor()">Login</button>
    <button class="btn btn-danger" onclick="goHome()">Back</button>
  </div>

  <!-- SIR KA PANEL -->
  <div id="instructor-panel-view" class="hidden">
    <div class="card">
      <h2>1. Class Setup - PIN aur Roster</h2>
      <div class="notice">Roster aise likhna hai - Har line me <b>Roll, Naam</b> jaise <b>101, Rahul Verma</b></div>
      <label>Class Exam PIN (4 ank ka):</label>
      <input type="text" id="cfg-pin" maxlength="6" placeholder="Jaise 4821">
      <label>Students Roster (Roll, Name):</label>
      <textarea id="cfg-roster" placeholder="101, Aman Kumar&#10;102, Priya Sharma"></textarea>
      <label>Naya Instructor Password (Badalna ho to hi likhein):</label>
      <input type="password" id="cfg-new-pass" placeholder="Khali chhod diya to purana hi rahega">
      <button class="btn btn-success" onclick="saveClassConfig()">Save Karo</button>
      <p id="cfg-status" style="font-weight:bold;color:green;margin-top:6px;"></p>
      <p id="class-stats" style="font-size:13px;margin-top:8px;color:#334155;"></p>
    </div>

    <div class="card">
      <h2>2. Questions aur Test Live Karna</h2>
      <label>Test Ka Naam:</label>
      <input type="text" id="cfg-test-title" value="Workshop & Trade Practice Test">
      <label>Time (Minute me):</label>
      <input type="number" id="cfg-duration" value="15" min="1" max="180">
      <div style="background:#f8fafc;padding:12px;border:1px solid #94a3b8;border-radius:6px;margin-bottom:10px;">
        <b>+ Question Add Karein</b>
        <input type="text" id="q-text" placeholder="Question yaha likhein...">
        <input type="text" id="opt-0" placeholder="Option A">
        <input type="text" id="opt-1" placeholder="Option B">
        <input type="text" id="opt-2" placeholder="Option C">
        <input type="text" id="opt-3" placeholder="Option D">
        <select id="q-ans">
          <option value="0">Sahi Jawab: Option A</option>
          <option value="1">Sahi Jawab: Option B</option>
          <option value="2">Sahi Jawab: Option C</option>
          <option value="3">Sahi Jawab: Option D</option>
        </select>
        <button class="btn" onclick="addQuestion()">Add Question</button>
      </div>
      <p><b>Total Questions:</b> <span id="q-total-badge">0</span></p>
      <div id="q-list-preview" style="max-height:220px;overflow-y:auto;margin:8px 0;"></div>
      <button class="btn btn-success" onclick="publishExam()">Exam Live Karo</button>
      <button class="btn btn-danger" onclick="clearQuestions()">Saare Question Saaf Karo</button>
    </div>

    <div class="card">
      <h2>3. Result aur Marksheet</h2>
      <p style="font-size:13px;color:#475569;">Jab tak aap Publish nahi dabayenge, bachho ko marks nahi dikhenge.</p>
      <div style="margin-top:10px;">
        <button class="btn" onclick="renderInstructorResults()">Refresh Karo</button>
        <button class="btn btn-accent" onclick="publishMarksheet()">Publish Marksheet</button>
        <button class="btn btn-danger" onclick="unpublishMarksheet()">Hide Karo</button>
        <button class="btn btn-dark" onclick="copyMarksheetText()">WhatsApp Ke Liye Copy</button>
        <button class="btn" onclick="downloadCSV()">CSV Download</button>
        <button class="btn" onclick="window.print()">Print / PDF</button>
        <button class="btn btn-danger" onclick="resetAttemptsAndResults()">Sab Reset Karo</button>
      </div>
      <p id="pub-status" style="font-weight:bold;margin-top:8px;"></p>
      <div id="instructor-marksheet-area"></div>
      <div class="sign-area"><span>Instructor Sign: __________</span><span>Date: __________</span></div>
    </div>
    <button class="btn btn-danger no-print" onclick="goHome()">Logout / Home</button>
  </div>

  <!-- STUDENT LOGIN -->
  <div id="student-login-view" class="card hidden">
    <h2>Student Exam Login</h2>
    <label>Roll Number:</label>
    <input type="text" id="stu-roll-input" oninput="previewMatchedStudent()" placeholder="Apna Roll Number daalein">
    <p id="stu-matched-name" style="font-weight:bold;color:#1d63b8;margin-bottom:10px;"></p>
    <label>Class PIN:</label>
    <input type="password" id="stu-pin-input" maxlength="6" placeholder="Sir ne jo PIN diya hai">
    <div id="stu-login-error" class="alert hidden"></div>
    <button class="btn btn-success" onclick="beginStudentExam()">Exam Shuru Karo</button>
    <button class="btn btn-danger" onclick="goHome()">Back</button>
  </div>

  <!-- EXAM CHAL RAHA HAI -->
  <div id="student-exam-view" class="hidden" oncopy="return false" oncut="return false">
    <div class="topbar">
      <div><strong id="active-exam-title">Exam</strong><br><small id="active-student-info"></small><br><small id="attempted-count" style="color:#facc15;">Attempted: 0</small></div>
      <div style="font-weight:bold;font-size:17px;">Time: <span id="timer-text">00:00</span></div>
    </div>
    <div id="tab-warning-box" class="alert hidden"></div>
    <div class="notice">Tab badla ya copy kiya to warning milegi. 3 warning par exam apne aap submit ho jayega.</div>
    <div id="exam-questions-area"></div>
    <button class="btn btn-success" style="width:100%;padding:13px;" onclick="submitExamWala()">Submit Karo</button>
  </div>

  <!-- SUBMIT HO GAYA -->
  <div id="student-done-view" class="card hidden" style="text-align:center;">
    <h2 style="color:green;border:none;">Exam Submit Ho Gaya</h2>
    <p style="color:#475569;margin:10px 0 16px;">Aapka attempt lock ho gaya hai. Marks abhi nahi dikhenge. Sir jab marksheet publish karenge tab <b>Class Marksheet</b> me dekhna.</p>
    <button class="btn" onclick="goHome()">Home</button>
  </div>

  <!-- MARKSHEET - SABKE LIYE -->
  <div id="public-marksheet-view" class="card hidden">
    <h2>Official Class Marksheet</h2>
    <div id="public-marksheet-content"></div>
    <div class="sign-area"><span>Instructor Sign: __________</span><span>Date: __________</span></div>
    <div class="no-print" style="margin-top:14px;">
      <button class="btn" onclick="window.print()">Print / PDF</button>
      <button class="btn btn-danger" onclick="goHome()">Back</button>
    </div>
  </div>

</div>
<footer>CITS Exam System - Turner Batch | Sab kuch browser me save hota hai</footer>

<script>
  // Purana data kharab na ho isliye same keys rakhi hain
  const DB = { pass:'cits_inst_pass', pin:'cits_class_pin', roster:'cits_roster_map', draftQs:'cits_draft_questions', liveExam:'cits_live_exam', submissions:'cits_submissions', lockedRolls:'cits_locked_rolls', published:'cits_marksheet_published' };
  if(!localStorage.getItem(DB.pass)) localStorage.setItem(DB.pass,'sir123');
  document.getElementById('aajKiDate').innerText = 'Aaj Ki Date: ' + new Date().toLocaleDateString('en-IN', {day:'numeric', month:'long', year:'numeric'});

  let examTimer=null, secondsLeft=0, activeExam=null, activeStudent=null, tabSwitchCount=0, isExamRunning=false;

  function showOnly(id){
    ['home-view','instructor-login-view','instructor-panel-view','student-login-view','student-exam-view','student-done-view','public-marksheet-view'].forEach(x=>document.getElementById(x).classList.add('hidden'));
    document.getElementById(id).classList.remove('hidden');
  }
  function goHome(){ isExamRunning=false; clearInterval(examTimer); showOnly('home-view'); }
  function openInstructorLogin(){ document.getElementById('inst-pass-input').value=''; showOnly('instructor-login-view'); }
  function loginInstructor(){
    const entered=document.getElementById('inst-pass-input').value;
    if(entered===localStorage.getItem(DB.pass)){ loadInstructorPanel(); showOnly('instructor-panel-view'); }
    else alert('Galat password!');
  }
  function loadInstructorPanel(){
    document.getElementById('cfg-pin').value=localStorage.getItem(DB.pin)||'';
    const rosterObj=JSON.parse(localStorage.getItem(DB.roster)||'{}');
    document.getElementById('cfg-roster').value=Object.entries(rosterObj).map(([r,n])=>r+', '+n).join('\n');
    document.getElementById('cfg-new-pass').value='';
    renderDraftQuestions(); renderInstructorResults(); updatePublishBanner(); updateClassStats();
  }
  function updateClassStats(){
    const roster=JSON.parse(localStorage.getItem(DB.roster)||'{}');
    const subs=JSON.parse(localStorage.getItem(DB.submissions)||'[]');
    const totalRoster=Object.keys(roster).length;
    document.getElementById('class-stats').innerText='Total Roster: '+totalRoster+' | Exam Diya: '+subs.length+' | Baki (Absent): '+(totalRoster-subs.length);
  }
  function saveClassConfig(){
    const pin=document.getElementById('cfg-pin').value.trim();
    const raw=document.getElementById('cfg-roster').value.trim();
    const newPass=document.getElementById('cfg-new-pass').value.trim();
    if(!pin || pin.length<4){ alert('Kam se kam 4 ank ka PIN daalo.'); return; }
    const rosterMap={};
    if(raw){
      raw.split(/\r?\n/).forEach(line=>{
        const parts=line.split(',');
        if(parts.length>=2){
          const roll=parts[0].trim();
          const name=parts.slice(1).join(',').trim();
          if(roll && name) rosterMap[roll]=name;
        }
      });
    }
    if(!Object.keys(rosterMap).length){ alert('Kam se kam 1 student to daalo.'); return; }
    localStorage.setItem(DB.pin,pin);
    localStorage.setItem(DB.roster,JSON.stringify(rosterMap));
    if(newPass) localStorage.setItem(DB.pass,newPass);
    document.getElementById('cfg-status').innerText='Save ho gaya ('+Object.keys(rosterMap).length+' students).';
    updateClassStats();
  }

  function getDraftQuestions(){ return JSON.parse(localStorage.getItem(DB.draftQs)||'[]'); }
  function addQuestion(){
    const q=document.getElementById('q-text').value.trim();
    const o0=document.getElementById('opt-0').value.trim();
    const o1=document.getElementById('opt-1').value.trim();
    const o2=document.getElementById('opt-2').value.trim();
    const o3=document.getElementById('opt-3').value.trim();
    const ans=parseInt(document.getElementById('q-ans').value,10);
    if(!q || !o0 || !o1 || !o2 || !o3){ alert('Question aur 4 option bharna zaroori hai.'); return; }
    const list=getDraftQuestions(); list.push({q,options:[o0,o1,o2,o3],ans});
    localStorage.setItem(DB.draftQs,JSON.stringify(list));
    ['q-text','opt-0','opt-1','opt-2','opt-3'].forEach(id=>document.getElementById(id).value='');
    renderDraftQuestions();
  }
  function deleteDraftQuestion(i){ const l=getDraftQuestions(); l.splice(i,1); localStorage.setItem(DB.draftQs,JSON.stringify(l)); renderDraftQuestions(); }
  function editDraftQuestion(i){
    const l=getDraftQuestions(); const old=l[i];
    const nq=prompt('Question badlo:', old.q); if(nq===null) return;
    const no=prompt('Options comma se likho (A,B,C,D):', old.options.join(', ')); if(no===null) return;
    const arr=no.split(',').map(s=>s.trim()).filter(Boolean);
    if(arr.length!==4){ alert('4 option hi chahiye.'); return; }
    const na=prompt('Sahi jawab ka number (1-4):', old.ans+1); if(na===null) return;
    l[i]={q:nq.trim(), options:arr, ans:parseInt(na,10)-1};
    localStorage.setItem(DB.draftQs,JSON.stringify(l)); renderDraftQuestions();
  }
  function clearQuestions(){ if(confirm('Saare questions delete kar dun?')){ localStorage.setItem(DB.draftQs,'[]'); renderDraftQuestions(); } }
  function renderDraftQuestions(){
    const list=getDraftQuestions();
    document.getElementById('q-total-badge').innerText=list.length;
    const box=document.getElementById('q-list-preview');
    if(!list.length){ box.innerHTML='<p style="font-size:13px;color:#64748b;">Abhi koi question nahi hai.</p>'; return; }
    box.innerHTML=list.map((item,idx)=>'<div style="padding:7px;border-bottom:1px solid #e2e8f0;font-size:13px;"><b>Q'+(idx+1)+':</b> '+item.q+' <button style="float:right;color:red;background:none;border:none;cursor:pointer;" onclick="deleteDraftQuestion('+idx+')">Delete</button> <button style="float:right;color:#1d63b8;background:none;border:none;cursor:pointer;margin-right:8px;" onclick="editDraftQuestion('+idx+')">Edit</button><div style="color:green;font-size:12px;">Ans: '+item.options[item.ans]+'</div></div>').join('');
  }
  function publishExam(){
    const list=getDraftQuestions();
    if(!list.length){ alert('Pehle 1 question to add karo.'); return; }
    if(!localStorage.getItem(DB.pin) || !localStorage.getItem(DB.roster)){ alert('Pehle PIN aur Roster save karo.'); return; }
    const examObj={ title:document.getElementById('cfg-test-title').value.trim()||'CITS Class Test', duration:parseInt(document.getElementById('cfg-duration').value,10)||15, questions:list };
    localStorage.setItem(DB.liveExam,JSON.stringify(examObj));
    alert('Exam live ho gaya hai!');
  }

  function openStudentLogin(){
    document.getElementById('stu-roll-input').value=''; document.getElementById('stu-pin-input').value='';
    document.getElementById('stu-matched-name').innerText=''; document.getElementById('stu-login-error').classList.add('hidden');
    showOnly('student-login-view');
  }
  function previewMatchedStudent(){
    const roll=document.getElementById('stu-roll-input').value.trim();
    const roster=JSON.parse(localStorage.getItem(DB.roster)||'{}');
    const m=document.getElementById('stu-matched-name');
    if(!roll){ m.innerText=''; return; }
    if(roster[roll]){ m.style.color='green'; m.innerText='Verified: '+roster[roll]; }
    else{ m.style.color='red'; m.innerText='Ye roll roster me nahi mila'; }
  }
  function showStudentError(msg){ const b=document.getElementById('stu-login-error'); b.innerText=msg; b.classList.remove('hidden'); }

  // Har student ko alag order me question mile, isliye shuffle
  function shuffleArray(arr){ for(let i=arr.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [arr[i],arr[j]]=[arr[j],arr[i]]; } return arr; }
  function shuffleExam(original){
    let qs=JSON.parse(JSON.stringify(original));
    qs.forEach(q=>{
      let withAns=q.options.map((opt,i)=>({opt, isAns:i===q.ans}));
      withAns=shuffleArray(withAns);
      q.options=withAns.map(x=>x.opt);
      q.ans=withAns.findIndex(x=>x.isAns);
    });
    return shuffleArray(qs);
  }

  function beginStudentExam(){
    const roll=document.getElementById('stu-roll-input').value.trim();
    const pin=document.getElementById('stu-pin-input').value.trim();
    const savedPin=localStorage.getItem(DB.pin)||'';
    const roster=JSON.parse(localStorage.getItem(DB.roster)||'{}');
    const locked=JSON.parse(localStorage.getItem(DB.lockedRolls)||'[]');
    const liveExam=JSON.parse(localStorage.getItem(DB.liveExam)||'null');
    if(!liveExam || !liveExam.questions || !liveExam.questions.length){ showStudentError('Abhi koi test live nahi hai.'); return; }
    if(!roster[roll]){ showStudentError('Invalid Roll Number! Roster me nahi hai.'); return; }
    if(pin!==savedPin){ showStudentError('Galat PIN! Sir se sahi PIN lo.'); return; }
    if(locked.includes(roll)){ showStudentError('Is roll se exam pehle hi submit ho chuka hai.'); return; }

    activeExam={ ...liveExam, questions: shuffleExam(liveExam.questions) };
    activeStudent={roll, name:roster[roll]};
    tabSwitchCount=0; isExamRunning=true; secondsLeft=(liveExam.duration||15)*60;
    document.getElementById('active-exam-title').innerText=liveExam.title;
    document.getElementById('active-student-info').innerText=activeStudent.name+' (Roll: '+activeStudent.roll+')';
    document.getElementById('tab-warning-box').classList.add('hidden');
    document.getElementById('exam-questions-area').innerHTML=activeExam.questions.map((item,qIdx)=>'<div class="q-box"><strong>Q'+(qIdx+1)+'. '+item.q+'</strong>'+item.options.map((opt,oIdx)=>'<label class="opt"><input type="radio" name="ans_'+qIdx+'" value="'+oIdx+'" onchange="updateAttempted()"><span>'+opt+'</span></label>').join('')+'</div>').join('');
    document.getElementById('attempted-count').innerText='Attempted: 0 / '+activeExam.questions.length;
    showOnly('student-exam-view'); renderTimer();
    examTimer=setInterval(()=>{ secondsLeft--; renderTimer(); if(secondsLeft<=0) finishStudentExam('Time Up Auto-Submit'); },1000);
  }
  function updateAttempted(){
    let c=0; activeExam.questions.forEach((_,i)=>{ if(document.querySelector('input[name="ans_'+i+'"]:checked')) c++; });
    document.getElementById('attempted-count').innerText='Attempted: '+c+' / '+activeExam.questions.length;
  }
  function submitExamWala(){
    let unans=0; activeExam.questions.forEach((_,i)=>{ if(!document.querySelector('input[name="ans_'+i+'"]:checked')) unans++; });
    if(unans>0){ if(!confirm(unans+' question chhute hue hain. Phir bhi submit kar dun?')) return; }
    else if(!confirm('Pakka submit karna hai? Baad me change nahi hoga.')) return;
    finishStudentExam('Submitted');
  }
  function renderTimer(){
    const m=String(Math.floor(Math.max(0,secondsLeft)/60)).padStart(2,'0');
    const s=String(Math.max(0,secondsLeft)%60).padStart(2,'0');
    const el=document.getElementById('timer-text'); el.innerText=m+':'+s;
    el.style.color = secondsLeft<120 ? '#facc15' : '#fff';
  }
  // Refresh / back dabane par warning
  window.addEventListener('beforeunload', function(e){ if(isExamRunning){ e.preventDefault(); e.returnValue=''; } });
  document.addEventListener('visibilitychange', ()=>{
    if(isExamRunning && document.hidden){
      tabSwitchCount++;
      const box=document.getElementById('tab-warning-box');
      box.innerText='Warning '+tabSwitchCount+'/3: Tab mat badlo!';
      box.classList.remove('hidden');
      if(tabSwitchCount>=3) finishStudentExam('Auto-Submitted (Tab Switch)');
    }
  });
  function finishStudentExam(reason){
    if(!isExamRunning) return;
    isExamRunning=false; clearInterval(examTimer);
    let score=0;
    activeExam.questions.forEach((item,qIdx)=>{
      const ch=document.querySelector('input[name="ans_'+qIdx+'"]:checked');
      if(ch && parseInt(ch.value,10)===item.ans) score++;
    });
    const locked=JSON.parse(localStorage.getItem(DB.lockedRolls)||'[]');
    if(!locked.includes(activeStudent.roll)){ locked.push(activeStudent.roll); localStorage.setItem(DB.lockedRolls,JSON.stringify(locked)); }
    const total=activeExam.questions.length;
    const pct= total ? ((score/total)*100).toFixed(1) : '0.0';
    const subs=JSON.parse(localStorage.getItem(DB.submissions)||'[]');
    subs.push({ roll:activeStudent.roll, name:activeStudent.name, score, total, percentage:pct, status: tabSwitchCount>0 ? reason+' ('+tabSwitchCount+' alerts)' : reason, submittedAt:new Date().toLocaleString() });
    localStorage.setItem(DB.submissions,JSON.stringify(subs));
    showOnly('student-done-view');
  }

  function buildMarksheetTableHTML(title, isInstructor){
    const subs=JSON.parse(localStorage.getItem(DB.submissions)||'[]').sort((a,b)=>b.score-a.score);
    const roster=JSON.parse(localStorage.getItem(DB.roster)||'{}');
    if(!subs.length) return '<p style="color:#64748b;">Abhi koi submission nahi hai.</p>';
    let rows=subs.map((r,i)=>{
      const pass=parseFloat(r.percentage)>=40;
      const passTxt=pass ? '<span style="color:green;font-weight:bold;">Pass</span>' : '<span style="color:red;font-weight:bold;">Fail</span>';
      const delBtn = isInstructor ? ' <button style="color:red;background:none;border:none;cursor:pointer;font-size:12px;" onclick="ekResultHatao(\''+r.roll+'\')">Delete</button>' : '';
      return '<tr><td>'+(i+1)+'</td><td>'+r.roll+'</td><td>'+r.name+'</td><td><b>'+r.score+' / '+r.total+'</b></td><td>'+r.percentage+'%</td><td>'+passTxt+'</td><td>'+r.status+delBtn+'</td></tr>';
    }).join('');
    // Absent wale
    const doneRolls=subs.map(s=>s.roll);
    const absent=Object.entries(roster).filter(([roll])=>!doneRolls.includes(roll));
    let absentHtml='';
    if(absent.length){
      absentHtml='<h4 style="margin-top:16px;">Absent / Exam Nahi Diya ('+absent.length+')</h4><p style="font-size:13px;margin-top:6px;">'+absent.map(([roll,name])=>roll+' - '+name).join(', ')+'</p>';
    }
    return '<h3 style="margin-bottom:6px;">'+title+'</h3>'
      + '<input type="text" placeholder="Naam ya Roll se search karo..." oninput="marksheetFilter(this.value)" class="no-print" style="margin-bottom:6px;">'
      + '<table id="marksheetTable"><thead><tr><th>Rank</th><th>Roll</th><th>Naam</th><th>Marks</th><th>%</th><th>Result</th><th>Status</th></tr></thead><tbody>'+rows+'</tbody></table>' + absentHtml;
  }
  function marksheetFilter(val){
    val=val.toLowerCase();
    document.querySelectorAll('#marksheetTable tbody tr').forEach(tr=>{ tr.style.display = tr.innerText.toLowerCase().includes(val) ? '' : 'none'; });
  }
  function ekResultHatao(roll){
    if(!confirm('Roll '+roll+' ka result delete kar dun? Uska attempt bhi khul jayega.')) return;
    let subs=JSON.parse(localStorage.getItem(DB.submissions)||'[]').filter(s=>s.roll!==roll);
    let locked=JSON.parse(localStorage.getItem(DB.lockedRolls)||'[]').filter(r=>r!==roll);
    localStorage.setItem(DB.submissions,JSON.stringify(subs));
    localStorage.setItem(DB.lockedRolls,JSON.stringify(locked));
    renderInstructorResults(); updateClassStats();
  }
  function renderInstructorResults(){
    const exam=JSON.parse(localStorage.getItem(DB.liveExam)||'null');
    document.getElementById('instructor-marksheet-area').innerHTML=buildMarksheetTableHTML(exam?exam.title:'Class Test Marksheet', true);
  }
  function updatePublishBanner(){
    const isPub=localStorage.getItem(DB.published)==='true';
    const el=document.getElementById('pub-status');
    el.style.color=isPub?'green':'red';
    el.innerText=isPub ? 'Status: PUBLISHED - Bachhe dekh sakte hain' : 'Status: HIDDEN - Bachho ko nahi dikh raha';
  }
  function publishMarksheet(){ localStorage.setItem(DB.published,'true'); updatePublishBanner(); alert('Marksheet publish ho gayi.'); }
  function unpublishMarksheet(){ localStorage.setItem(DB.published,'false'); updatePublishBanner(); alert('Marksheet hide kar di.'); }
  function copyMarksheetText(){
    const subs=JSON.parse(localStorage.getItem(DB.submissions)||'[]').sort((a,b)=>b.score-a.score);
    if(!subs.length){ alert('Copy karne ke liye koi result nahi hai.'); return; }
    const lines=subs.map((r,i)=>(i+1)+'. Roll '+r.roll+' - '+r.name+': '+r.score+'/'+r.total+' ('+r.percentage+'%) '+(parseFloat(r.percentage)>=40?'Pass':'Fail'));
    navigator.clipboard.writeText(lines.join('\n')).then(()=>alert('Copy ho gaya!'));
  }
  function downloadCSV(){
    const subs=JSON.parse(localStorage.getItem(DB.submissions)||'[]').sort((a,b)=>b.score-a.score);
    if(!subs.length){ alert('CSV ke liye koi data nahi hai.'); return; }
    let csv='Rank,Roll,Name,Score,Total,Percentage,Result,Status\n';
    subs.forEach((r,i)=>{ csv+=(i+1)+','+r.roll+',"'+r.name+'",'+r.score+','+r.total+','+r.percentage+','+(parseFloat(r.percentage)>=40?'Pass':'Fail')+',"'+r.status+'"\n'; });
    const blob=new Blob([csv],{type:'text/csv'}); const a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download='marksheet.csv'; a.click();
  }
  function resetAttemptsAndResults(){
    if(!confirm('Saare attempts aur results clear kar dun? Ye wapas nahi aayega.')) return;
    localStorage.setItem(DB.submissions,'[]'); localStorage.setItem(DB.lockedRolls,'[]'); localStorage.setItem(DB.published,'false');
    renderInstructorResults(); updatePublishBanner(); updateClassStats();
  }
  function openStudentMarksheetView(){
    const isPub=localStorage.getItem(DB.published)==='true';
    const target=document.getElementById('public-marksheet-content');
    if(!isPub){ target.innerHTML='<div class="alert">Marksheet abhi publish nahi hui hai. Sir ke publish karne ke baad yaha dikhega.</div>'; }
    else{ const exam=JSON.parse(localStorage.getItem(DB.liveExam)||'null'); target.innerHTML=buildMarksheetTableHTML(exam?exam.title:'Official Class Marksheet', false); }
    showOnly('public-marksheet-view');
  }
</script>
</body>
</html>
