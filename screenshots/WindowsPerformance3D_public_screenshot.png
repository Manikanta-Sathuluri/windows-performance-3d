#requires -Version 5.1
# WindowsPerformance3D_UNIVERSAL_FINAL.ps1
# Local-only Windows performance dashboard.
# Monitoring only. Does NOT uninstall apps, change services, or modify Windows settings.

$ErrorActionPreference = "SilentlyContinue"
$port = 8871

$html = @'
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Windows Performance 3D</title>
<style>
*{box-sizing:border-box}
html,body{margin:0;min-height:100%;background:#040810;color:#eaf2ff;font-family:Segoe UI,Arial,sans-serif}
body{
 background:
 radial-gradient(circle at 12% 8%,rgba(0,210,255,.16),transparent 25%),
 radial-gradient(circle at 88% 12%,rgba(135,80,255,.18),transparent 26%),
 radial-gradient(circle at 50% 100%,rgba(0,255,180,.09),transparent 30%),#040810;
}
.wrap{max-width:1550px;margin:auto;padding:22px}
header,.card{
 background:linear-gradient(145deg,rgba(17,28,48,.94),rgba(6,12,24,.92));
 border:1px solid rgba(255,255,255,.11);
 box-shadow:0 18px 55px rgba(0,0,0,.38),inset 0 1px rgba(255,255,255,.05);
 backdrop-filter:blur(18px)
}
header{padding:22px 26px;margin-bottom:18px;border-radius:26px;display:flex;justify-content:space-between;align-items:center;gap:20px;transform:perspective(1200px) rotateX(1deg)}
h1{margin:0;font-size:29px}.sub{margin-top:6px;color:#8fa4c0;font-size:13px}
.status{display:flex;align-items:center;gap:9px;color:#74f4b8;font-size:13px}.dot{width:10px;height:10px;border-radius:50%;background:#39f7a0;box-shadow:0 0 18px #39f7a0}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}.card{border-radius:22px;padding:18px;transform:perspective(1000px) rotateX(1deg);transition:.2s}.card:hover{transform:perspective(1000px) rotateX(0) translateY(-2px)}
.metric{font-size:35px;font-weight:800;margin:5px 0}.label{color:#8fa4c0;font-size:11px;letter-spacing:.8px}.detail{color:#7f94af;font-size:12px;margin-top:5px}
.bar{height:9px;background:#0d1728;border-radius:99px;overflow:hidden;margin-top:13px}.fill{height:100%;width:0;border-radius:99px;background:linear-gradient(90deg,#27d7ff,#7d5cff,#39f7a0);box-shadow:0 0 14px rgba(39,215,255,.35);transition:width .4s}
.big{grid-column:span 2}.wide{grid-column:span 4}
.score{font-size:52px;font-weight:900;line-height:1;margin-top:7px}.good{color:#55f2a3}.warn{color:#ffd166}.bad{color:#ff6b81}
.alert{margin-top:10px;padding:9px 11px;border-radius:10px;background:rgba(255,107,129,.10);color:#ff9baa;font-size:12px;display:none}
.kpis{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:12px}.mini{background:rgba(255,255,255,.035);border:1px solid rgba(255,255,255,.06);border-radius:14px;padding:12px}.mini b{display:block;font-size:19px;margin-top:4px}
.legend{display:flex;gap:18px;align-items:center;margin:9px 0 4px;color:#9eb0c8;font-size:12px}.legend span{display:flex;align-items:center;gap:7px}
.lineCpu,.lineRam,.lineDisk{width:18px;height:3px;border-radius:4px;background:#27d7ff;box-shadow:0 0 8px #27d7ff}.lineRam{background:#a58bff;box-shadow:0 0 8px #a58bff}.lineDisk{background:#39f7a0;box-shadow:0 0 8px #39f7a0}
.chartWrap{position:relative;height:250px;padding-left:48px}.chart{position:absolute;left:48px;right:0;top:0;bottom:0}.chart canvas{width:100%;height:100%;display:block}
.yaxis{position:absolute;left:0;top:0;bottom:0;width:42px;display:flex;flex-direction:column;justify-content:space-between;color:#657a95;font-size:10px;padding:2px 0}
.xaxis{display:flex;justify-content:space-between;color:#657a95;font-size:10px;margin:2px 0 0 48px}
.table{width:100%;border-collapse:collapse;font-size:13px}.table th,.table td{padding:9px 7px;border-bottom:1px solid rgba(255,255,255,.07);text-align:left}.table th{color:#91a5c0;font-weight:500}
.pill{display:inline-block;padding:4px 9px;border-radius:999px;background:#11223b;color:#a9dcff}.muted{color:#7186a1}.ok{color:#66f3b0}.warnText{color:#ffd166}.badText{color:#ff7d91}
.hw{display:grid;grid-template-columns:1.1fr 1fr;gap:18px;align-items:center}.scene{height:270px;display:flex;align-items:center;justify-content:center;perspective:800px}
.motherboard{width:360px;height:210px;border:2px solid #1e7a9b;border-radius:18px;background:linear-gradient(145deg,#0a2638,#071420);box-shadow:0 0 35px rgba(0,210,255,.18);position:relative;transform:rotateX(55deg) rotateZ(-18deg);transform-style:preserve-3d;animation:float 5s ease-in-out infinite}
@keyframes float{50%{transform:rotateX(55deg) rotateZ(-18deg) translateZ(18px)}}
.chip{position:absolute;border:1px solid rgba(120,220,255,.55);background:linear-gradient(145deg,#152e47,#081522);box-shadow:0 0 18px rgba(0,210,255,.16);border-radius:9px}
.cpuChip{width:92px;height:92px;left:132px;top:58px}.ramChip{width:28px;height:115px;right:28px;top:38px}.gpuChip{width:100px;height:54px;left:30px;top:32px}.ssdChip{width:100px;height:30px;left:32px;bottom:35px}
.trace{position:absolute;height:2px;background:#1bc8f5;opacity:.35;transform-origin:left center}.t1{width:100px;left:105px;top:105px;transform:rotate(12deg)}.t2{width:90px;left:215px;top:115px;transform:rotate(-18deg)}.t3{width:120px;left:78px;top:158px;transform:rotate(-8deg)}
.hwInfo{display:grid;gap:10px}.hwItem{padding:12px;border-radius:14px;background:rgba(255,255,255,.035);border:1px solid rgba(255,255,255,.06)}.hwItem b{font-size:18px}.hwItem span{display:block;color:#8398b2;font-size:11px;margin-bottom:4px}
.footer{text-align:center;color:#627792;font-size:11px;padding:18px 0 5px}
@media(max-width:1100px){.grid{grid-template-columns:repeat(2,1fr)}.wide{grid-column:span 2}.hw{grid-template-columns:1fr}.scene{height:230px}}
@media(max-width:680px){.grid{grid-template-columns:1fr}.big,.wide{grid-column:span 1}.kpis{grid-template-columns:1fr}header{display:block}.status{margin-top:12px}}

.diagnosis{border:1px solid rgba(255,107,129,.18);background:linear-gradient(145deg,rgba(80,20,35,.28),rgba(15,15,28,.82))}
.diagnosisTitle{font-size:19px;font-weight:800;margin:5px 0 7px}
.diagnosisMain{font-size:26px;font-weight:900;margin:4px 0 8px}
.reason{color:#9fb1c8;font-size:13px;line-height:1.55}
.recommend{margin-top:10px;padding:10px 12px;border-radius:12px;background:rgba(39,215,255,.07);border:1px solid rgba(39,215,255,.10);color:#b8dcf5;font-size:12px}
.netGrid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:12px}
.netMini{background:rgba(255,255,255,.035);border:1px solid rgba(255,255,255,.06);border-radius:14px;padding:12px}
.netMini b{display:block;font-size:20px;margin-top:4px}
.tempGrid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.tempBox{padding:12px;border-radius:14px;background:rgba(255,255,255,.035);border:1px solid rgba(255,255,255,.06)}
.tempVal{font-size:25px;font-weight:850;margin-top:4px}
.miniBar{height:6px;background:#0d1728;border-radius:99px;overflow:hidden;margin-top:9px}
.miniFill{height:100%;width:0;border-radius:99px;background:linear-gradient(90deg,#39f7a0,#ffd166,#ff6b81)}
.badge3d{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%) rotateX(55deg) rotateZ(-18deg);color:#9deaff;font-weight:800;font-size:14px;text-shadow:0 0 12px #27d7ff;pointer-events:none}
@media(max-width:680px){.netGrid,.tempGrid{grid-template-columns:1fr}}

</style>
</head>
<body>
<div class="wrap">
<header>
 <div><h1>Windows Performance 3D</h1><div class="sub" id="machine">Windows Performance Cockpit</div></div>
 <div class="status"><span class="dot"></span><span id="live">LIVE - updating</span></div>
</header>

<div class="grid">
 <div class="card"><div class="label">CPU LOAD</div><div class="metric" id="cpu">--%</div><div class="detail" id="cpuState">Waiting...</div><div class="bar"><div class="fill" id="cpuBar"></div></div></div>
 <div class="card"><div class="label">RAM USAGE</div><div class="metric" id="ram">--%</div><div class="detail" id="ramDetail">-- / -- GB</div><div class="bar"><div class="fill" id="ramBar"></div></div><div class="alert" id="ramAlert">HIGH RAM PRESSURE - Windows may use the page file.</div></div>
 <div class="card"><div class="label">SYSTEM DRIVE FREE SPACE</div><div class="metric" id="diskFree">-- GB</div><div class="detail" id="diskDetail">-- GB total</div><div class="bar"><div class="fill" id="diskBar"></div></div></div>
 <div class="card"><div class="label">PERFORMANCE SCORE</div><div class="score good" id="score">--</div><div class="detail" id="scoreText">Calculating...</div></div>
 <div class="card big diagnosis">
  <div class="label">TROUBLESHOOTING</div>
  <div class="diagnosisTitle">WHY IS MY SYSTEM SLOW?</div>
  <div class="diagnosisMain" id="diagnosisMain">Analyzing...</div>
  <div class="reason" id="diagnosisReason">Waiting for live system data.</div>
  <div class="recommend" id="diagnosisRec">Recommendation will appear here.</div>
 </div>

 <div class="card big">
  <div class="label">LIVE RESOURCE GRAPH - LAST 2 MINUTES</div>
  <div class="legend"><span><i class="lineCpu"></i> CPU</span><span><i class="lineRam"></i> RAM</span><span><i class="lineDisk"></i> DISK</span></div>
  <div class="chartWrap"><div class="yaxis"><span>100%</span><span>75%</span><span>50%</span><span>25%</span><span>0%</span></div><div class="chart"><canvas id="chart"></canvas></div></div>
  <div class="xaxis"><span>Older</span><span>Now</span></div>
 </div>

 <div class="card big">
  <div class="label">SYSTEM STATUS</div>
  <div class="kpis">
   <div class="mini"><span class="label">RAM AVAILABLE</span><b id="available">-- GB</b></div>
   <div class="mini"><span class="label">PAGE FILE</span><b id="page">--%</b></div>
   <div class="mini"><span class="label">DISK ACTIVITY</span><b id="diskActivity">--%</b></div>
  </div>
  <table class="table" style="margin-top:10px">
   <tr><td>Uptime</td><td id="uptime">--</td></tr><tr><td>Processes</td><td id="processes">--</td></tr><tr><td>Power</td><td id="power">--</td></tr><tr><td>Last update</td><td id="updated">--</td></tr>
  </table>
 </div>


 <div class="card big">
  <div class="label">TEMPERATURE HISTORY</div>
  <div class="tempGrid">
   <div class="tempBox"><div class="label">CPU TEMPERATURE</div><div class="tempVal" id="cpuTemp2">--</div><div class="miniBar"><div class="miniFill" id="cpuTempBar"></div></div></div>
   <div class="tempBox"><div class="label">GPU TEMPERATURE</div><div class="tempVal" id="gpuTemp2">--</div><div class="miniBar"><div class="miniFill" id="gpuTempBar"></div></div></div>
  </div>
  <div class="chartWrap" style="height:145px;margin-top:8px"><div class="yaxis"><span>100 C</span><span>75 C</span><span>50 C</span><span>25 C</span><span>0 C</span></div><div class="chart"><canvas id="tempChart"></canvas></div></div>
 </div>

 <div class="card big">
  <div class="label">NETWORK ACTIVITY</div>
  <div class="netGrid">
   <div class="netMini"><span class="label">DOWNLOAD</span><b id="netDown">-- Mbps</b></div>
   <div class="netMini"><span class="label">UPLOAD</span><b id="netUp">-- Mbps</b></div>
   <div class="netMini"><span class="label">ADAPTER</span><b id="netAdapter">--</b></div>
  </div>
  <div class="detail" id="netNote" style="margin-top:12px">Network counters are read locally from Windows.</div>
 </div>

 <div class="card big">
  <div class="label">HARDWARE TELEMETRY</div>
  <div class="kpis">
   <div class="mini"><span class="label">GPU USAGE</span><b id="gpu">--</b></div>
   <div class="mini"><span class="label">GPU TEMP</span><b id="gpuTemp">--</b></div>
   <div class="mini"><span class="label">VRAM</span><b id="gpuVram">--</b></div>
  </div>
  <div class="detail" id="gpuSource" style="margin-top:10px">GPU telemetry source: detecting... Sensor availability varies by GPU vendor and driver.</div>
  <div class="detail" id="sensorNote" style="margin-top:12px">Hardware sensor availability depends on Windows and the installed drivers.</div>
 </div>

 <div class="card big">
  <div class="label">BATTERY</div>
  <div class="kpis">
   <div class="mini"><span class="label">CHARGE</span><b id="battery">--</b></div>
   <div class="mini"><span class="label">STATUS</span><b id="batteryStatus">--</b></div>
   <div class="mini"><span class="label">HEALTH</span><b id="batteryHealth">--</b></div>
  </div>
  <div class="detail" id="batteryNote" style="margin-top:12px">Battery health requires Windows battery-report data when available.</div>
 </div>

 <div class="card wide">
  <div class="label">3D HARDWARE MAP</div>
  <div class="hw">
   <div class="scene">
    <div class="motherboard">
     <div class="badge3d" id="badge3d">SYSTEM</div>
     <div class="chip cpuChip"></div><div class="chip ramChip"></div><div class="chip gpuChip"></div><div class="chip ssdChip"></div>
     <div class="trace t1"></div><div class="trace t2"></div><div class="trace t3"></div>
    </div>
   </div>
   <div class="hwInfo">
    <div class="hwItem"><span>PROCESSOR</span><b id="hwCpu">Detecting...</b></div>
    <div class="hwItem"><span>MEMORY</span><b id="hwRam">Detecting...</b></div>
    <div class="hwItem"><span>INTEGRATED GRAPHICS</span><b id="hwIntegrated">Detecting...</b></div>
    <div class="hwItem"><span>DEDICATED GPU</span><b id="hwDedicated">Detecting...</b></div>
    <div class="hwItem"><span>ALL GRAPHICS ADAPTERS</span><b id="hwAllGraphics">Detecting...</b></div>
    <div class="hwItem"><span>SYSTEM DRIVE</span><b id="hwDisk">Detecting...</b></div>
   </div>
  </div>
 </div>

 <div class="card wide">
  <div class="label">TOP PROCESSES BY MEMORY</div>
  <table class="table"><thead><tr><th>Process</th><th>PID</th><th>RAM</th><th>CPU</th></tr></thead><tbody id="top"><tr><td colspan="4">Waiting for data...</td></tr></tbody></table>
 </div>

 <div class="card wide">
  <div class="label">STARTUP APPLICATIONS</div>
  <table class="table"><thead><tr><th>Application</th><th>Location</th><th>Impact</th><th>Recommendation</th></tr></thead><tbody id="startup"><tr><td colspan="4">Loading...</td></tr></tbody></table>
 </div>
</div>
<div class="footer">Local-only dashboard - no data is uploaded - refreshes every 2 seconds | Universal Windows build | Laptop + Desktop + Workstation</div>
</div>

<script>
const hist=[],tempHist=[],$=id=>document.getElementById(id);
function clamp(v){return Math.max(0,Math.min(100,Number(v)||0))}
function esc(v){return String(v).replace(/[&<>"']/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]))}
function score(d){
 let s=100;
 if(d.cpu>95)s-=25;else if(d.cpu>85)s-=15;else if(d.cpu>75)s-=8;
 if(d.availableGB<0.75)s-=30;else if(d.availableGB<1.0)s-=24;else if(d.availableGB<1.5)s-=15;else if(d.availableGB<2.0)s-=8;
 if(d.ram>95)s-=20;else if(d.ram>90)s-=15;else if(d.ram>80)s-=8;
 if(d.page>70)s-=20;else if(d.page>40)s-=8;
 if(d.diskActivity>95)s-=15;else if(d.diskActivity>80)s-=7;
 if(d.cpuTemp!=null && d.cpuTemp>90)s-=15;else if(d.cpuTemp!=null && d.cpuTemp>80)s-=8;
 if(d.gpuTemp!=null && d.gpuTemp>90)s-=10;else if(d.gpuTemp!=null && d.gpuTemp>80)s-=5;
 if(d.freeDisk<20)s-=12;else if(d.freeDisk<30)s-=6;
 return Math.max(0,Math.min(100,Math.round(s)));
}
function draw(){
 const c=$('chart'),r=c.getBoundingClientRect(),d=devicePixelRatio||1,w=Math.max(1,r.width),h=Math.max(1,r.height);
 c.width=Math.round(w*d);c.height=Math.round(h*d);const x=c.getContext('2d');x.setTransform(d,0,0,d,0,0);x.clearRect(0,0,w,h);
 x.strokeStyle='rgba(255,255,255,.075)';x.lineWidth=1;for(let i=0;i<5;i++){let y=h*i/4;x.beginPath();x.moveTo(0,y);x.lineTo(w,y);x.stroke()}
 if(hist.length<2)return;const step=w/(hist.length-1);
 [['cpu','#27d7ff'],['ram','#a58bff'],['disk','#39f7a0']].forEach(([key,color])=>{x.beginPath();hist.forEach((v,i)=>{let px=i*step,py=h-clamp(v[key])/100*h;i?x.lineTo(px,py):x.moveTo(px,py)});x.strokeStyle=color;x.lineWidth=2.2;x.shadowBlur=8;x.shadowColor=color;x.stroke();x.shadowBlur=0})
}
function val(obj,k,unit=''){return obj[k]===null||obj[k]===undefined||obj[k]===''?'Unavailable':obj[k]+unit}

function drawTemp(){
 const c=$('tempChart'),r=c.getBoundingClientRect(),d=devicePixelRatio||1,w=Math.max(1,r.width),h=Math.max(1,r.height);
 c.width=Math.round(w*d);c.height=Math.round(h*d);const x=c.getContext('2d');x.setTransform(d,0,0,d,0,0);x.clearRect(0,0,w,h);
 x.strokeStyle='rgba(255,255,255,.075)';x.lineWidth=1;for(let i=0;i<5;i++){let y=h*i/4;x.beginPath();x.moveTo(0,y);x.lineTo(w,y);x.stroke()}
 if(tempHist.length<2)return;const step=w/(tempHist.length-1);
 [['cpu','#ffd166'],['gpu','#ff6b81']].forEach(([key,color])=>{x.beginPath();tempHist.forEach((v,i)=>{let n=v[key];if(n===null||n===undefined){return}let px=i*step,py=h-Math.max(0,Math.min(100,n))/100*h;if(i===0)x.moveTo(px,py);else x.lineTo(px,py)});x.strokeStyle=color;x.lineWidth=2;x.shadowBlur=6;x.shadowColor=color;x.stroke();x.shadowBlur=0});
}

let lastGoodData=null;
async function update(){
 try{
  const d=await (await fetch('/api',{cache:'no-store'})).json();if(d.error){throw new Error(d.error)};lastGoodData=d;if($('machine'))$('machine').textContent=(d.machine||'WINDOWS-PC')+' | '+(d.os||'Microsoft Windows')+' | '+(d.architecture||'')
  $('cpu').textContent=d.cpu.toFixed(0)+'%';$('cpuBar').style.width=clamp(d.cpu)+'%';$('cpuState').textContent=d.cpu>=80?'High CPU load':d.cpu>=50?'Moderate CPU load':'Normal CPU load';
  $('ram').textContent=d.ram.toFixed(0)+'%';$('ramBar').style.width=clamp(d.ram)+'%';$('ramDetail').textContent=d.usedGB.toFixed(2)+' / '+d.totalGB.toFixed(2)+' GB used';$('ramAlert').style.display=d.ram>=90?'block':'none';
  $('diskFree').textContent=d.freeDisk.toFixed(1)+' GB';$('diskDetail').textContent=d.totalDisk.toFixed(1)+' GB total | '+d.diskUsed.toFixed(0)+'% used';$('diskBar').style.width=clamp(d.diskUsed)+'%';
  $('available').textContent=d.availableGB.toFixed(2)+' GB';$('page').textContent=d.page.toFixed(1)+'%';$('diskActivity').textContent=d.diskActivity.toFixed(0)+'%';$('uptime').textContent=d.uptime;$('processes').textContent=d.processes;$('power').textContent=d.power;$('updated').textContent=new Date().toLocaleTimeString();
  $('gpu').textContent=val(d,'gpuUsage','%');$('gpuTemp').textContent=val(d,'gpuTemp',' C');$('gpuVram').textContent=d.gpuVramTotal==null?'Not available':(d.gpuVramUsed==null?0:d.gpuVramUsed)+' / '+d.gpuVramTotal+' MB';$('gpuSource').textContent='GPU telemetry source: '+d.gpuSource+' | Monitoring: '+(d.gpuName||'Unavailable');$('sensorNote').textContent=d.sensorNote;
  $('battery').textContent=val(d,'batteryCharge','%');$('batteryStatus').textContent=d.batteryStatus;$('batteryHealth').textContent=val(d,'batteryHealth','%');$('batteryNote').textContent=d.batteryNote;
  $('hwCpu').textContent=d.cpuName;
  $('hwRam').textContent=d.totalGB.toFixed(1)+' GB RAM';
  $('hwIntegrated').textContent=d.integratedGpuName||'None detected';
  $('hwDedicated').textContent=d.dedicatedGpuName||'None detected';
  $('hwAllGraphics').textContent=(d.graphics&&d.graphics.length)?d.graphics.map(function(g){return g.name;}).join(' | '):'None detected';
  $('hwDisk').textContent=(d.systemDrive||'C:')+' '+d.totalDisk.toFixed(0)+' GB | '+d.freeDisk.toFixed(1)+' GB free';
  const s=score(d);$('score').textContent=s;$('score').className='score '+(s>=80?'good':s>=60?'warn':'bad');$('scoreText').textContent=s>=85?'Healthy':s>=70?'Watch':s>=50?'Under Load':'Performance Limited';
  $('top').innerHTML=d.top.map(p=>'<tr><td>'+esc(p.name)+'</td><td>'+p.pid+'</td><td><span class="pill">'+p.ram+' MB</span></td><td>'+p.cpu+'%</td></tr>').join('');
  $('startup').innerHTML=d.startup.map(p=>'<tr><td>'+esc(p.name)+'</td><td class="muted">'+esc(p.location)+'</td><td>'+esc(p.impact)+'</td><td class="'+(p.rec==='KEEP'?'ok':p.rec==='REVIEW'?'warnText':'badText')+'">'+p.rec+'</td></tr>').join('');
  
  $('cpuTemp2').textContent=d.cpuTemp==null?'Not available':d.cpuTemp.toFixed(1)+' C';
  $('gpuTemp2').textContent=d.gpuTemp==null?'Not available':d.gpuTemp.toFixed(1)+' C';
  $('cpuTempBar').style.width=d.cpuTemp==null?'0%':Math.min(100,d.cpuTemp)+'%';
  $('gpuTempBar').style.width=d.gpuTemp==null?'0%':Math.min(100,d.gpuTemp)+'%';
  $('netDown').textContent=d.netDown.toFixed(2)+' Mbps';
  $('netUp').textContent=d.netUp.toFixed(2)+' Mbps';
  $('netAdapter').textContent=d.netAdapter;
  $('netNote').textContent=d.netNote;

  let main='SYSTEM LOOKS HEALTHY',reason='No major resource bottleneck detected right now.',rec='Keep monitoring. If the laptop slows down, check the graph at that moment.';
  if(d.ram>=90 || d.availableGB<0.8){main='RAM PRESSURE';reason='Memory usage is very high and available RAM is low. Windows may start paging more heavily.';rec='Close applications you do not need. Chrome can stay open; if this happens frequently, upgrading RAM is the strongest long-term fix.'}
  else if(d.ram>=80 || d.availableGB<1.2){main='HIGH MEMORY USE';reason='RAM is the current limiting resource. CPU and disk do not appear to be the main bottleneck right now.';rec='Keep required Chrome tabs open, but close unnecessary background apps. Consider 16 GB RAM for a large improvement in multitasking.'}
  else if(d.cpu>=85){main='HIGH CPU LOAD';reason='CPU utilization is currently high.';rec='Check the Top Processes table for the process consuming CPU.'}
  else if(d.diskActivity>=90){main='HIGH DISK ACTIVITY';reason='The system drive is currently very busy.';rec='Check Windows Update, Defender, installers, sync tools, and the Top Processes list.'}
  $('diagnosisMain').textContent=main;$('diagnosisReason').textContent=reason;$('diagnosisRec').textContent=rec;

  const badge=(d.ram>=90||d.availableGB<0.8)?'RAM PRESSURE':(d.cpu>=85?'CPU LOAD':'SYSTEM OK');
  $('badge3d').textContent=badge;


  hist.push({cpu:d.cpu,ram:d.ram,disk:d.diskActivity});if(hist.length>60)hist.shift();tempHist.push({cpu:d.cpuTemp,gpu:d.gpuTemp});if(tempHist.length>60)tempHist.shift();draw();drawTemp();$('live').textContent='LIVE - updating';
 }catch(e){
  $('live').textContent=lastGoodData?'WAITING - retrying':'STARTING - retrying';
  if(lastGoodData){
    // Keep the last known-good dashboard values visible during a transient
    // collection/API failure. A single optional sensor failure must not blank
    // the entire dashboard.
  }
 }
}
window.addEventListener('resize',()=>{draw();drawTemp()});update();setInterval(update,2000);
</script>
</body>
</html>
'@

function Get-CpuTemperature {
    try {
        $temps = Get-CimInstance -Namespace root/wmi -ClassName MSAcpi_ThermalZoneTemperature -ErrorAction Stop
        if($temps){
            $vals = $temps | Where-Object { $_.CurrentTemperature } |
                ForEach-Object { ($_.CurrentTemperature/10)-273.15 }
            if($vals){
                return [math]::Round(($vals | Measure-Object -Average).Average,1)
            }
        }
    } catch {}
    return $null
}
function Get-GpuInfo {
    $controllers=@()
    try { $controllers=@(Get-CimInstance Win32_VideoController -ErrorAction Stop | Where-Object {$_.Name}) } catch {}

    $graphics=@()
    foreach($c in $controllers){
        $n=$c.Name
        $vendor='Unknown'
        if($n -match 'NVIDIA|GeForce|Quadro|RTX|GTX|Tesla'){$vendor='NVIDIA'}
        elseif($n -match 'AMD|Radeon|ATI'){$vendor='AMD'}
        elseif($n -match 'Intel|Iris|UHD|HD Graphics|Arc'){$vendor='Intel'}

        # Heuristic classification only for presentation. Telemetry availability
        # is determined separately and a missing sensor never breaks the dashboard.
        $type='Integrated'
        if($vendor -eq 'NVIDIA'){$type='Dedicated'}
        elseif($vendor -eq 'AMD' -and $n -match 'RX|XT|Pro|W[0-9]'){$type='Dedicated'}
        elseif($vendor -eq 'Intel' -and $n -match '\bArc\b'){$type='Dedicated'}

        $graphics += [pscustomobject]@{
            name=$n;vendor=$vendor;type=$type
        }
    }

    if($graphics.Count -eq 0){
        $graphics=@([pscustomobject]@{name='Unavailable';vendor='Unknown';type='Unknown'})
    }

    $dedicated=$graphics | Where-Object {$_.type -eq 'Dedicated'} | Select-Object -First 1
    $integrated=$graphics | Where-Object {$_.type -eq 'Integrated'} | Select-Object -First 1
    $telemetryGpu=if($dedicated){$dedicated}else{$graphics | Select-Object -First 1}

    $name=$telemetryGpu.name
    $vendor=$telemetryGpu.vendor
    $usage=$null;$temp=$null;$vramUsed=$null;$vramTotal=$null;$source='Windows GPU telemetry (vendor-neutral)'

    # NVIDIA: nvidia-smi is optional. It is used only when an NVIDIA adapter exists and the tool is available.
    if($vendor -eq 'NVIDIA'){
        try {
            $smi=Get-Command nvidia-smi.exe -ErrorAction Stop
            $args=@('--query-gpu=name,temperature.gpu,utilization.gpu,memory.used,memory.total','--format=csv,noheader,nounits')
            $line=& $smi.Source @args 2>$null | Select-Object -First 1
            if($line){
                $p=$line -split '\s*,\s*'
                if($p.Count -ge 5){
                    $name=$p[0].Trim()
                    [double]$n=0
                    if([double]::TryParse($p[1].Trim(),[ref]$n) -and $n -ge 0){$temp=[math]::Round($n,1)}
                    [double]$n=0
                    if([double]::TryParse($p[2].Trim(),[ref]$n)){$usage=[math]::Round([math]::Max(0,[math]::Min(100,$n)),1)}
                    [double]$n=0
                    if([double]::TryParse($p[3].Trim(),[ref]$n)){$vramUsed=[math]::Round($n,0)}
                    [double]$n=0
                    if([double]::TryParse($p[4].Trim(),[ref]$n)){$vramTotal=[math]::Round($n,0)}
                    $source='NVIDIA SMI'
                }
            }
        } catch {}
    }

    if($usage -eq $null){
        try {
            $samples=Get-Counter '\GPU Engine(*)\Utilization Percentage' -ErrorAction Stop
            $vals=$samples.CounterSamples |
                Where-Object { $_.InstanceName -match 'engtype_3D|engtype_Copy|engtype_VideoDecode|engtype_VideoEncode|engtype_Compute' } |
                Measure-Object CookedValue -Sum
            if($vals -and $vals.Count -gt 0 -and $vals.Sum -ne $null){
                $usage=[math]::Round([math]::Min(100,[math]::Max(0,$vals.Sum)),1)
                if($source -ne 'NVIDIA SMI'){$source='Windows GPU Engine counters (vendor-neutral)'}
            }
        } catch {}
    }

    if($usage -eq $null -and $source -ne 'NVIDIA SMI'){$source='GPU telemetry unavailable on this Windows/driver configuration'}

    if($vramTotal -eq $null -and $telemetryGpu){
        try {
            $controller=$controllers | Where-Object {$_.Name -eq $telemetryGpu.name} | Select-Object -First 1
            if($controller.AdapterRAM -and [double]$controller.AdapterRAM -gt 0){
                $vramTotal=[math]::Round(([double]$controller.AdapterRAM/1MB),0)
            }
        } catch {}
    }

    [pscustomobject]@{
        name=$name;vendor=$vendor;usage=$usage;temp=$temp
        vramUsed=$vramUsed;vramTotal=$vramTotal;source=$source
        graphics=@($graphics)
        dedicatedName=if($dedicated){$dedicated.name}else{$null}
        integratedName=if($integrated){$integrated.name}else{$null}
        primaryType=$telemetryGpu.type
    }
}

$script:BatteryHealthCache=$null
$script:BatteryHealthNote='Battery health will be calculated once from Windows battery-report data.'

function Get-BatteryInfo {
    try {
        $b=@(Get-CimInstance Win32_Battery -ErrorAction Stop)
        if(-not $b -or $b.Count -eq 0){
            return [pscustomobject]@{
                present=$false;charge=$null;status='Not applicable';health=$null
                designWh=$null;fullWh=$null;note='No Windows battery device was detected.'
            }
        }
        $x=$b | Select-Object -First 1
        $charge=if($x.EstimatedChargeRemaining -ne $null){[int]$x.EstimatedChargeRemaining}else{$null}
        $statusMap=@{1='Discharging';2='AC Connected';3='Fully Charged';4='Low';5='Critical';6='Charging';7='Charging, High';8='Charging, Low';9='Charging, Critical';10='Undefined';11='Partially Charged'}
        $status=if($statusMap.ContainsKey([int]$x.BatteryStatus)){$statusMap[[int]$x.BatteryStatus]}else{'Unknown'}

        if($script:BatteryHealthCache -eq $null){
            try {
                $r=Join-Path $env:TEMP 'WindowsPerformance3D-battery-report.html'
                & powercfg /batteryreport /output $r /duration 1 2>$null | Out-Null
                if(Test-Path $r){
                    $raw=Get-Content $r -Raw
                    $matches=[regex]::Matches($raw,'(?i)(Design Capacity|DESIGN CAPACITY).*?([0-9,]+)\s*mWh.*?(Full Charge Capacity|FULL CHARGE CAPACITY).*?([0-9,]+)\s*mWh','Singleline')
                    if($matches.Count -gt 0){
                        $design=[double](($matches[0].Groups[2].Value)-replace ',','')
                        $full=[double](($matches[0].Groups[4].Value)-replace ',','')
                        if($design -gt 0 -and $full -gt 0){
                            $script:BatteryHealthCache=[math]::Round(($full/$design)*100,0)
                            $script:BatteryHealthNote="Windows battery report: Design $([math]::Round($design/1000,0)) Wh | Full charge $([math]::Round($full/1000,1)) Wh"
                        }
                    }
                    Remove-Item $r -Force -ErrorAction SilentlyContinue
                }
            } catch {}
            if($script:BatteryHealthCache -eq $null){
                $script:BatteryHealthNote='Windows did not expose enough battery-report data to calculate health.'
                $script:BatteryHealthCache=0
            }
        }

        [pscustomobject]@{
            present=$true;charge=$charge;status=$status
            health=if($script:BatteryHealthCache -eq 0){$null}else{$script:BatteryHealthCache}
            designWh=$null;fullWh=$null;note=$script:BatteryHealthNote
        }
    } catch {
        [pscustomobject]@{
            present=$false;charge=$null;status='Not applicable';health=$null
            designWh=$null;fullWh=$null;note='Battery information is unavailable on this Windows system.'
        }
    }
}

function Get-NetworkInfo {
    $down=0;$up=0;$adapter='No active adapter';$note='No active network counters found.'
    try {
        $stats=Get-NetAdapterStatistics -ErrorAction Stop | Where-Object {$_.ReceivedBytes -ne $null -and $_.SentBytes -ne $null}
        $active=Get-NetAdapter -ErrorAction Stop | Where-Object Status -eq 'Up' | Select-Object -First 1
        if($active){$adapter=$active.Name}

        $rx=($stats | Measure-Object ReceivedBytes -Sum).Sum
        $tx=($stats | Measure-Object SentBytes -Sum).Sum
        $now=[DateTime]::UtcNow

        if($script:NetPrevious -and $script:NetPreviousTime){
            $seconds=($now-$script:NetPreviousTime).TotalSeconds
            if($seconds -gt 0.05){
                $down=(($rx-$script:NetPrevious.rx)*8/$seconds/1MB)
                $up=(($tx-$script:NetPrevious.tx)*8/$seconds/1MB)
                $down=[math]::Max(0,$down);$up=[math]::Max(0,$up)
            }
        }

        $script:NetPrevious=[pscustomobject]@{rx=$rx;tx=$tx}
        $script:NetPreviousTime=$now
        $note='Measured locally from Windows network adapter counters.'
    } catch {}

    [pscustomobject]@{down=[math]::Round($down,2);up=[math]::Round($up,2);adapter=$adapter;note=$note}
}

$script:ProcessCpuPrevious=@{}
$script:ProcessCpuPreviousTime=$null
$script:PerfCache=$null
$script:PerfCacheTime=[DateTime]::MinValue
$script:StartupCache=$null


function Get-StartupInfo {
    $items=@()
    $paths=@(
      @{p='HKCU:\Software\Microsoft\Windows\CurrentVersion\Run';loc='User Run'},
      @{p='HKLM:\Software\Microsoft\Windows\CurrentVersion\Run';loc='Machine Run'},
      @{p='HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run';loc='32-bit Machine Run'}
    )

    foreach($x in $paths){
        try {
            $props=Get-ItemProperty -Path $x.p -ErrorAction SilentlyContinue
            if($props){
                foreach($pr in $props.PSObject.Properties){
                    if($pr.Name -in 'PSPath','PSParentPath','PSChildName','PSDrive','PSProvider'){continue}
                    $n=$pr.Name
                    $rec='REVIEW'
                    $impact='MEDIUM'

                    if($n -match 'Security|Defender|SecurityHealth|NVIDIA|AMD|Intel|ASUS|GoogleDrive|OneDrive'){
                        $rec='KEEP';$impact='LOW'
                    }
                    elseif($n -match 'Teams|Grammarly|Comet|Opera|Ollama|Docker|WPS|Adobe|Phone|Lightshot'){
                        $rec='REVIEW';$impact='MEDIUM'
                    }
                    elseif($n -match 'ChromeAutoLaunch|EdgeAutoLaunch'){
                        $rec='REVIEW';$impact='LOW'
                    }

                    $items += [pscustomobject]@{
                        name=$n
                        location=$x.loc
                        impact=$impact
                        rec=$rec
                    }
                }
            }
        } catch {}
    }

    @($items | Sort-Object name -Unique | Select-Object -First 30)
}




function Get-SystemIdentity {
    $computer = $env:COMPUTERNAME
    $os = $null
    try { $os = Get-CimInstance Win32_OperatingSystem -ErrorAction Stop } catch {}

    $osCaption = if($os -and $os.Caption){$os.Caption}else{'Microsoft Windows'}
    $osVersion = if($os -and $os.Version){$os.Version}else{[Environment]::OSVersion.Version.ToString()}
    $build = if($os -and $os.BuildNumber){$os.BuildNumber}else{''}
    $arch = if([Environment]::Is64BitOperatingSystem){'64-bit'}else{'32-bit'}
    $edition = $osCaption

    [pscustomobject]@{
        computerName = if($computer){$computer}else{'WINDOWS-PC'}
        osName = $osCaption
        osVersion = $osVersion
        osBuild = $build
        architecture = $arch
        displayName = "$computer | $osCaption"
        systemDrive = if($os -and $os.SystemDrive){$os.SystemDrive}else{'C:'}
    }
}

function Get-PerfData {
    # Serve a recent snapshot if requests arrive faster than collection can finish.
    $now=[DateTime]::UtcNow
    if($script:PerfCache -and (($now-$script:PerfCacheTime).TotalSeconds -lt 1.5)){
        return $script:PerfCache
    }

    $identity=Get-SystemIdentity
    $os=Get-CimInstance Win32_OperatingSystem
    $cs=Get-CimInstance Win32_ComputerSystem

    $cpu=0
    try {
        $cpuCim=Get-CimInstance Win32_PerfFormattedData_PerfOS_Processor -Filter "Name='_Total'"
        if($cpuCim){$cpu=[double]$cpuCim.PercentProcessorTime}
    } catch {
        try{$cpu=(Get-Counter '\Processor(_Total)\% Processor Time' -ErrorAction Stop).CounterSamples[0].CookedValue}catch{}
    }

    $diskActivity=0
    try {
        $diskCim=Get-CimInstance Win32_PerfFormattedData_PerfDisk_PhysicalDisk -Filter "Name='_Total'"
        if($diskCim){$diskActivity=[double]$diskCim.PercentDiskTime}
    } catch {
        try{$diskActivity=(Get-Counter '\PhysicalDisk(_Total)\% Disk Time' -ErrorAction Stop).CounterSamples[0].CookedValue}catch{}
    }

    $page=0
    try {
        $pageCim=Get-CimInstance Win32_PerfFormattedData_PerfOS_PagingFile -Filter "Name='_Total'"
        if($pageCim){$page=[double]$pageCim.PercentUsage}
    } catch {
        try{$page=(Get-Counter '\Paging File(_Total)\% Usage' -ErrorAction Stop).CounterSamples[0].CookedValue}catch{}
    }

    $totalGB=[double]$os.TotalVisibleMemorySize/1MB
    $availableGB=[double]$os.FreePhysicalMemory/1MB
    $usedGB=$totalGB-$availableGB
    $ram=if($totalGB){$usedGB/$totalGB*100}else{0}

    $systemDrive=$identity.systemDrive.TrimEnd(':')
    $drive=Get-PSDrive -Name $systemDrive -ErrorAction SilentlyContinue
    if(-not $drive){$drive=Get-PSDrive C -ErrorAction SilentlyContinue}
    $usedDisk=if($drive){$drive.Used/1GB}else{0}
    $freeDisk=if($drive){$drive.Free/1GB}else{0}
    $totalDisk=$usedDisk+$freeDisk
    $diskPct=if($totalDisk){$usedDisk/$totalDisk*100}else{0}

    $up=(Get-Date)-$os.LastBootUpTime
    $uptime="{0}d {1}h {2}m" -f [int]$up.TotalDays,$up.Hours,$up.Minutes

    $gpu=Get-GpuInfo
    $bat=Get-BatteryInfo
    $cpuTemp=Get-CpuTemperature
    $net=Get-NetworkInfo

    # Fast process collection. RAM comes from Get-Process; CPU uses TotalProcessorTime deltas
    # instead of one expensive Get-Counter call per process.
    $procNow=@{}
    $processes=Get-Process | Sort-Object WorkingSet64 -Descending
    foreach($p in $processes){
        try{$procNow[$p.Id]=[pscustomobject]@{name=$p.ProcessName;pid=$p.Id;cpu=$p.TotalProcessorTime.TotalMilliseconds;ram=[math]::Round($p.WorkingSet64/1MB,0)}}catch{}
    }

    $sampleTime=[DateTime]::UtcNow
    $top=$processes | Select-Object -First 10 | ForEach-Object {
        $cpuPct=0
        try {
            if($script:ProcessCpuPrevious.ContainsKey($_.Id) -and $script:ProcessCpuPreviousTime){
                $elapsed=($sampleTime-$script:ProcessCpuPreviousTime).TotalSeconds
                $delta=$procNow[$_.Id].cpu-$script:ProcessCpuPrevious[$_.Id]
                if($elapsed -gt 0 -and $env:NUMBER_OF_PROCESSORS){
                    $cpuPct=($delta/1000/$elapsed/[double]$env:NUMBER_OF_PROCESSORS)*100
                }
            }
        } catch {}
        [pscustomobject]@{name=$_.ProcessName;pid=$_.Id;ram=[math]::Round($_.WorkingSet64/1MB,0);cpu=[math]::Round([math]::Max(0,[math]::Min(100,$cpuPct)),1)}
    }

    $script:ProcessCpuPrevious=@{}
    foreach($k in $procNow.Keys){$script:ProcessCpuPrevious[$k]=$procNow[$k].cpu}
    $script:ProcessCpuPreviousTime=$sampleTime

    $cpuName=(Get-CimInstance Win32_Processor | Select-Object -First 1 -ExpandProperty Name);$cpuDisplay=($cpuName -replace '\s+with\s+Radeon\s+Graphics$','')

    $result=[pscustomobject]@{
      machine=$identity.computerName;os=$identity.osName;osVersion=$identity.osVersion;osBuild=$identity.osBuild;architecture=$identity.architecture
      cpu=[math]::Round([math]::Max(0,[math]::Min(100,$cpu)),1)
      ram=[math]::Round([math]::Max(0,[math]::Min(100,$ram)),1)
      totalGB=[math]::Round($totalGB,2);usedGB=[math]::Round($usedGB,2);availableGB=[math]::Round($availableGB,2)
      freeDisk=[math]::Round($freeDisk,2);totalDisk=[math]::Round($totalDisk,2);diskUsed=[math]::Round([math]::Max(0,[math]::Min(100,$diskPct)),1)
      diskActivity=[math]::Round([math]::Max(0,$diskActivity),1);page=[math]::Round([math]::Max(0,$page),1)
      uptime=$uptime;processes=$processes.Count
      power=if($bat.status -eq 'Not applicable'){'Desktop / AC'}else{$bat.status}
      gpuUsage=$gpu.usage;gpuTemp=$gpu.temp;gpuVramUsed=$gpu.vramUsed;gpuVramTotal=$gpu.vramTotal;gpuSource=$gpu.source;gpuName=$gpu.name;gpuVendor=$gpu.vendor;graphics=$gpu.graphics;dedicatedGpuName=$gpu.dedicatedName;integratedGpuName=$gpu.integratedName;gpuPrimaryType=$gpu.primaryType
      cpuTemp=$cpuTemp
      netDown=[math]::Round($net.down,2);netUp=[math]::Round($net.up,2);netAdapter=$net.adapter;netNote=$net.note
      sensorNote=if($gpu.usage -eq $null -and $gpu.temp -eq $null){'GPU usage/temperature sensors are not exposed by the current Windows/driver interfaces. The dashboard remains functional and reports other available metrics.'}elseif($gpu.source -like 'Windows GPU Engine*'){'GPU usage is collected through Windows GPU Engine counters. GPU temperature/VRAM availability depends on the vendor driver.'}else{'Sensor values are available from Windows/driver interfaces.'}
      batteryCharge=$bat.charge;batteryStatus=$bat.status;batteryHealth=$bat.health;batteryNote=$bat.note
      cpuName=$cpuDisplay;cpuNameRaw=$cpuName;top=$top;startup=if($script:StartupCache){$script:StartupCache}else{@(try { Get-StartupInfo } catch { @() })}
      systemDrive=$identity.systemDrive
    }

    $script:StartupCache=$result.startup
    $script:PerfCache=$result
    $script:PerfCacheTime=$now
    return $result
}

# Compatibility guard. The dashboard is designed for Windows PowerShell 5.1+
# and PowerShell 7+ on supported Windows desktop/server releases.
if(-not $IsWindows -and $PSVersionTable.PSVersion.Major -ge 6){
    Write-Host "This dashboard requires Windows." -ForegroundColor Red
    exit 1
}
if($PSVersionTable.PSVersion.Major -lt 5){
    Write-Host "PowerShell 5.1 or newer is required." -ForegroundColor Red
    exit 1
}

$listener=New-Object System.Net.HttpListener;$started=$false
for($p=$port;$p -le ($port+20);$p++){try{$listener.Prefixes.Clear();$listener.Prefixes.Add("http://localhost:$p/");$listener.Start();$port=$p;$started=$true;break}catch{}}
if(-not $started){Write-Host "Could not start the local dashboard server." -ForegroundColor Red;exit 1}
Write-Host "";Write-Host "====================================================" -ForegroundColor Cyan
Write-Host "       WINDOWS PERFORMANCE 3D PRO DASHBOARD" -ForegroundColor Cyan
Write-Host "====================================================" -ForegroundColor Cyan
Write-Host "Dashboard: http://localhost:$port/" -ForegroundColor Green
Write-Host "Monitoring only - no Windows changes are made." -ForegroundColor Yellow
Write-Host "Read-only monitoring. Keep this PowerShell window running. Press Ctrl+C to stop." -ForegroundColor Yellow
Write-Host ""
Start-Process "http://localhost:$port/"
try{
 while($listener.IsListening){
  $context=$listener.GetContext()
  try{
   if($context.Request.Url.AbsolutePath -eq "/api"){
    try {
        $json=(Get-PerfData|ConvertTo-Json -Depth 6 -Compress)
    } catch {
        $json=(@{error=$_.Exception.Message}|ConvertTo-Json -Compress)
    }
    $bytes=[Text.Encoding]::UTF8.GetBytes($json);$context.Response.ContentType="application/json; charset=utf-8"
   } else {$bytes=[Text.Encoding]::UTF8.GetBytes($html);$context.Response.ContentType="text/html; charset=utf-8"}
   $context.Response.Headers.Add("Cache-Control","no-store");$context.Response.ContentLength64=$bytes.Length;$context.Response.OutputStream.Write($bytes,0,$bytes.Length)
  }finally{$context.Response.OutputStream.Close()}
 }
}finally{$listener.Stop();$listener.Close()}
