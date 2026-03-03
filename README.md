<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CK Contabilidade — Gerador de Propostas</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600;700&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
:root{--b:#6B1F1F;--bd:#4A1515;--bl:#8B3333;--bp:#F5EEEE;--bp2:#EDE0E0;--g:#C9A96E;--gl:#E8D4A8;--ow:#F8F3F0;--dk:#1A0F0F;--gr:#7A6A6A;--lg:#E8E0E0;--green:#2E7D32;--gbg:#E8F5E9;}
*{margin:0;padding:0;box-sizing:border-box;}
body{font-family:'DM Sans',sans-serif;background:var(--ow);color:var(--dk);min-height:100vh;}
.hdr{background:var(--bd);padding:0 14px;display:flex;align-items:center;justify-content:space-between;height:56px;position:sticky;top:0;z-index:100;box-shadow:0 2px 16px rgba(74,21,21,0.45);}
.hbrand{display:flex;align-items:center;gap:9px;}
.hmon{width:32px;height:32px;background:var(--g);border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'Cormorant Garamond',serif;font-size:14px;font-weight:700;color:var(--bd);flex-shrink:0;}
.hlogoimg{height:30px;width:auto;object-fit:contain;}
.htxt{font-family:'Cormorant Garamond',serif;color:var(--gl);font-size:17px;font-weight:600;}
.hsub{font-size:8px;color:rgba(232,212,168,0.45);letter-spacing:2px;text-transform:uppercase;display:block;margin-top:1px;}
.hnav{display:flex;gap:2px;}
.nbtn{background:none;border:none;color:rgba(232,212,168,0.6);font-family:'DM Sans',sans-serif;font-size:11px;font-weight:500;padding:5px 8px;border-radius:7px;cursor:pointer;transition:all 0.2s;white-space:nowrap;}
.nbtn:hover{background:rgba(201,169,110,0.15);color:var(--gl);}
.nbtn.active{background:rgba(201,169,110,0.2);color:var(--g);}
.uchip{display:flex;align-items:center;gap:5px;background:rgba(255,255,255,0.08);border-radius:18px;padding:4px 9px;font-size:11px;color:var(--gl);flex-shrink:0;}
.uav{width:22px;height:22px;border-radius:50%;background:var(--g);display:flex;align-items:center;justify-content:center;font-size:9px;font-weight:700;color:var(--bd);}
.soBtn{background:none;border:none;color:rgba(232,212,168,0.35);cursor:pointer;font-size:13px;padding:0 0 0 2px;}
.lscreen{display:flex;align-items:center;justify-content:center;min-height:calc(100vh - 56px);padding:32px 16px;}
.lcard{background:white;border-radius:22px;padding:40px 34px;text-align:center;max-width:380px;width:100%;box-shadow:0 8px 48px rgba(107,31,31,0.12);border:1px solid var(--bp2);}
.lmon{width:64px;height:64px;background:var(--b);border-radius:50%;display:flex;align-items:center;justify-content:center;margin:0 auto 16px;font-family:'Cormorant Garamond',serif;font-size:28px;font-weight:700;color:var(--gl);box-shadow:0 6px 20px rgba(107,31,31,0.3);}
.llogoimg{height:52px;width:auto;object-fit:contain;margin:0 auto 16px;display:block;}
.ltitle{font-family:'Cormorant Garamond',serif;font-size:22px;font-weight:600;color:var(--bd);margin-bottom:5px;}
.lsub{font-size:12px;color:var(--gr);margin-bottom:20px;line-height:1.5;}
.ldiv{display:flex;align-items:center;gap:10px;margin:14px 0;color:var(--gr);font-size:11px;}
.ldiv::before,.ldiv::after{content:'';flex:1;height:1px;background:var(--lg);}
.gbtn{display:flex;align-items:center;justify-content:center;gap:10px;width:100%;padding:11px 16px;background:white;border:2px solid var(--lg);border-radius:10px;font-family:'DM Sans',sans-serif;font-size:13px;font-weight:500;color:var(--dk);cursor:pointer;transition:all 0.2s;margin-bottom:10px;}
.gbtn:hover{border-color:var(--bl);background:var(--bp);}
.lbtn{width:100%;padding:11px;background:var(--b);color:white;border:none;border-radius:10px;font-family:'DM Sans',sans-serif;font-size:13px;font-weight:600;cursor:pointer;}
.lbtn:hover{background:var(--bd);}
.mc{max-width:880px;margin:0 auto;padding:20px 12px;}
.screen{display:none;}.screen.active{display:block;}
.stitle{font-family:'Cormorant Garamond',serif;font-size:25px;font-weight:600;color:var(--bd);}
.ssub{font-size:12px;color:var(--gr);margin-top:3px;margin-bottom:18px;}
.card{background:white;border-radius:13px;padding:20px;margin-bottom:14px;border:1px solid var(--bp2);box-shadow:0 2px 8px rgba(107,31,31,0.05);}
.ctitle{font-family:'Cormorant Garamond',serif;font-size:16px;font-weight:600;color:var(--b);margin-bottom:14px;padding-bottom:9px;border-bottom:2px solid var(--bp);display:flex;align-items:center;gap:7px;}
.fg{display:grid;grid-template-columns:1fr 1fr;gap:11px;}
.fg3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:11px;}
.fgroup{display:flex;flex-direction:column;gap:4px;}
.fgroup.full{grid-column:1/-1;}
label{font-size:10px;font-weight:600;color:var(--b);text-transform:uppercase;letter-spacing:0.7px;}
input,select,textarea{padding:8px 11px;border:1.5px solid var(--lg);border-radius:8px;font-family:'DM Sans',sans-serif;font-size:13px;color:var(--dk);background:var(--ow);transition:all 0.2s;outline:none;}
input:focus,select:focus,textarea:focus{border-color:var(--bl);background:white;box-shadow:0 0 0 3px rgba(107,31,31,0.07);}
textarea{resize:vertical;min-height:60px;}
.rtabs{display:flex;gap:5px;margin-bottom:13px;flex-wrap:wrap;}
.rtab{padding:5px 13px;border-radius:16px;border:2px solid var(--lg);background:white;font-size:11px;font-weight:500;color:var(--gr);cursor:pointer;transition:all 0.2s;}
.rtab:hover{border-color:var(--bl);color:var(--b);}
.rtab.active{border-color:var(--b);background:var(--b);color:white;}
.erow{display:flex;align-items:center;justify-content:space-between;padding:9px 13px;background:var(--ow);border-radius:8px;border:1.5px solid var(--lg);margin-bottom:5px;cursor:pointer;transition:all 0.2s;}
.erow:hover{border-color:var(--bp2);background:var(--bp);}
.elabel{font-size:12px;font-weight:500;color:var(--dk);}
.elabel small{display:block;font-size:10px;color:var(--gr);}
.tog{position:relative;width:38px;height:20px;background:var(--lg);border-radius:10px;transition:background 0.2s;flex-shrink:0;}
.tog.on{background:var(--b);}
.tog::after{content:'';position:absolute;top:2px;left:2px;width:16px;height:16px;background:white;border-radius:50%;transition:transform 0.2s;box-shadow:0 1px 3px rgba(0,0,0,0.15);}
.tog.on::after{transform:translateX(18px);}
.esub{padding:12px;background:var(--bp);border-radius:8px;margin-bottom:5px;border-left:3px solid var(--b);}
.descrow{display:grid;grid-template-columns:1fr 1fr 1fr;gap:9px;align-items:end;background:var(--ow);border-radius:8px;padding:10px;border:1px solid var(--lg);}
.tbox{background:var(--b);color:white;border-radius:11px;padding:14px 18px;display:flex;justify-content:space-between;align-items:center;margin-top:12px;}
.tbox-lbl{font-size:11px;opacity:0.8;}
.tbox-val{font-family:'Cormorant Garamond',serif;font-size:26px;font-weight:600;}
.atabs{display:flex;gap:5px;flex-wrap:wrap;margin-bottom:13px;}
.atab{padding:6px 13px;border-radius:16px;border:2px solid var(--lg);background:white;font-size:11px;font-weight:600;color:var(--gr);cursor:pointer;transition:all 0.2s;}
.atab:hover{border-color:var(--bl);color:var(--b);}
.atab.active{border-color:var(--b);background:var(--b);color:white;}
.rbox{background:linear-gradient(135deg,var(--bd),var(--b));color:white;border-radius:13px;padding:20px;text-align:center;margin-top:14px;}
.rbox-val{font-family:'Cormorant Garamond',serif;font-size:36px;font-weight:600;}
.rgrid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:9px;margin-top:11px;}
.ritem{background:var(--bp);border-radius:9px;padding:10px;text-align:center;}
.ritem-lbl{font-size:10px;color:var(--gr);margin-bottom:3px;}
.ritem-val{font-size:14px;font-weight:700;color:var(--b);}
.cltabs{display:flex;gap:5px;margin-bottom:13px;flex-wrap:wrap;}
.cltab{padding:6px 13px;border-radius:16px;border:2px solid var(--lg);background:white;font-size:11px;font-weight:500;color:var(--gr);cursor:pointer;transition:all 0.2s;}
.cltab:hover{border-color:var(--bl);color:var(--b);}
.cltab.active{border-color:var(--b);background:var(--b);color:white;}
.clitem{display:flex;align-items:flex-start;gap:9px;padding:9px 12px;background:white;border-radius:8px;border:1px solid var(--bp2);margin-bottom:5px;cursor:pointer;transition:all 0.2s;}
.clitem:hover{border-color:var(--bp);}
.clitem.checked{background:var(--gbg);border-color:#A5D6A7;}
.cbox{width:18px;height:18px;border-radius:4px;border:2px solid var(--lg);display:flex;align-items:center;justify-content:center;flex-shrink:0;transition:all 0.2s;margin-top:1px;font-size:10px;}
.clitem.checked .cbox{background:var(--green);border-color:var(--green);color:white;}
.clitxt{font-size:12px;}
.clisub{font-size:10px;color:var(--gr);margin-top:1px;}
.progbar{height:5px;background:var(--lg);border-radius:3px;overflow:hidden;flex:1;}
.progfill{height:100%;background:var(--b);border-radius:3px;transition:width 0.3s;}
/* FAIXAS EDITÁVEIS */
.faixa-edit-row{display:grid;grid-template-columns:1fr auto auto;gap:8px;align-items:center;padding:8px 12px;background:var(--ow);border-radius:8px;border:1.5px solid var(--lg);margin-bottom:6px;transition:border-color 0.2s;}
.faixa-edit-row:hover{border-color:var(--bp2);}
.faixa-edit-row input[type="text"]{font-size:12px;background:white;}
.faixa-val-wrap{display:flex;align-items:center;gap:4px;}
.faixa-val-wrap span{font-size:11px;color:var(--b);font-weight:600;flex-shrink:0;}
.faixa-val-wrap input{width:100px;padding:6px 8px;text-align:right;font-weight:600;font-size:13px;color:var(--b);}
.faixa-del{background:none;border:none;color:var(--gr);cursor:pointer;font-size:16px;padding:0 3px;flex-shrink:0;}
.faixa-del:hover{color:#C62828;}
.regime-section{margin-bottom:20px;}
.regime-section-title{font-size:13px;font-weight:600;color:var(--bd);margin-bottom:8px;padding:6px 12px;background:var(--bp);border-left:4px solid var(--b);border-radius:0 7px 7px 0;display:flex;justify-content:space-between;align-items:center;}
.add-faixa-btn{background:none;border:1.5px dashed var(--bl);color:var(--bl);padding:5px 12px;border-radius:8px;font-size:11px;font-weight:500;cursor:pointer;width:100%;margin-top:4px;transition:all 0.2s;}
.add-faixa-btn:hover{background:var(--bp);border-color:var(--b);color:var(--b);}
/* HISTÓRICO */
.hist-item{background:white;border-radius:11px;padding:14px 16px;margin-bottom:10px;border:1px solid var(--bp2);box-shadow:0 2px 6px rgba(107,31,31,0.04);display:flex;align-items:center;justify-content:space-between;gap:12px;transition:all 0.2s;}
.hist-item:hover{border-color:var(--bl);}
.hist-info{flex:1;min-width:0;}
.hist-cliente{font-size:14px;font-weight:600;color:var(--bd);}
.hist-regime{font-size:11px;color:var(--gr);margin-top:2px;}
.hist-meta{display:flex;gap:7px;margin-top:5px;flex-wrap:wrap;}
.hist-badge{font-size:10px;padding:2px 8px;border-radius:10px;background:var(--bp);color:var(--b);font-weight:500;}
.hist-total{font-family:'Cormorant Garamond',serif;font-size:18px;font-weight:600;color:var(--b);text-align:right;white-space:nowrap;}
.hist-actions{display:flex;gap:6px;flex-shrink:0;}
.hist-empty{text-align:center;padding:40px 20px;color:var(--gr);}
/* PREVIEW */
#propPreview{background:white;border-radius:13px;padding:28px;border:1px solid var(--bp2);box-shadow:0 3px 16px rgba(107,31,31,0.07);}
.ph{display:flex;justify-content:space-between;align-items:flex-start;padding-bottom:12px;border-bottom:3px solid var(--b);margin-bottom:16px;}
.plw{display:flex;align-items:center;gap:9px;}
.plogo{font-family:'Cormorant Garamond',serif;font-size:20px;font-weight:700;color:var(--b);}
.plogoimg{height:38px;width:auto;object-fit:contain;}
.plogosub{font-size:9px;color:var(--gr);letter-spacing:1.5px;text-transform:uppercase;}
.pcontact{text-align:right;font-size:10px;color:var(--gr);line-height:1.9;}
.pbanner{background:var(--b);color:white;padding:12px 18px;border-radius:9px;text-align:center;margin-bottom:16px;}
.pbanner h2{font-family:'Cormorant Garamond',serif;font-size:18px;font-weight:600;}
.pbanner p{font-size:10px;opacity:0.75;margin-top:2px;}
.psec{margin-bottom:13px;}
.psectitle{font-family:'Cormorant Garamond',serif;font-size:11px;font-weight:700;color:var(--b);text-transform:uppercase;letter-spacing:1px;padding:5px 11px;background:var(--bp);border-left:4px solid var(--b);border-radius:0 5px 5px 0;margin-bottom:8px;}
.ptbl{width:100%;border-collapse:collapse;font-size:11px;}
.ptbl th{background:var(--b);color:white;padding:7px 9px;text-align:left;font-size:10px;}
.ptbl td{padding:7px 9px;border-bottom:1px solid var(--bp2);}
.ptbl tr:nth-child(even) td{background:var(--bp);}
.ptbl .val{font-weight:700;color:var(--b);text-align:right;}
.ptbl .ttr td{background:var(--bp2)!important;font-weight:700;color:var(--bd);border-top:2px solid var(--b);}
.cgrid{display:grid;grid-template-columns:1fr 1fr;gap:7px;}
.cfield strong{display:block;font-size:9px;color:var(--b);text-transform:uppercase;letter-spacing:0.5px;margin-bottom:1px;}
.cfield span{font-size:11px;}
.psvcs{list-style:none;}
.psvcs li{padding:3px 0;display:flex;align-items:flex-start;gap:5px;border-bottom:1px solid var(--bp);font-size:11px;}
.psvcs li::before{content:'◆';color:var(--b);font-size:7px;flex-shrink:0;margin-top:3px;}
.pobs{background:var(--ow);border-left:3px solid var(--g);padding:9px 12px;border-radius:0 7px 7px 0;font-size:11px;white-space:pre-line;margin-top:7px;}
.sigrow{display:grid;grid-template-columns:1fr 1fr;gap:28px;margin-top:22px;}
.sigblk{text-align:center;padding-top:22px;border-top:2px solid var(--b);font-size:10px;color:var(--gr);}
.pfooter{display:flex;justify-content:space-between;padding-top:9px;border-top:2px solid var(--b);margin-top:16px;font-size:9px;}
.pfooter-l{color:var(--b);font-weight:600;}
.pfooter-r{color:var(--gr);}
.btn{padding:9px 18px;border-radius:10px;border:none;font-family:'DM Sans',sans-serif;font-size:12px;font-weight:600;cursor:pointer;transition:all 0.2s;}
.btn-p{background:var(--b);color:white;}
.btn-p:hover{background:var(--bd);transform:translateY(-1px);box-shadow:0 4px 14px rgba(107,31,31,0.28);}
.btn-s{background:var(--bp);color:var(--b);border:2px solid var(--bp2);}
.btn-s:hover{background:var(--bp2);}
.btn-g{background:var(--g);color:var(--bd);}
.btn-g:hover{background:#b8955a;transform:translateY(-1px);}
.btn-w{background:#25D366;color:white;display:flex;align-items:center;gap:6px;}
.btn-w:hover{background:#1ebe5b;}
.btn-red{background:#FFEBEE;color:#C62828;border:1.5px solid #EF9A9A;}
.btn-red:hover{background:#FFCDD2;}
.btn-sm{padding:5px 11px;font-size:11px;border-radius:7px;}
.brow{display:flex;gap:7px;flex-wrap:wrap;margin-top:14px;}
.bsave{display:flex;justify-content:flex-end;gap:7px;margin-top:14px;padding-top:12px;border-top:1px solid var(--bp2);}
.uarea{border:2px dashed var(--lg);border-radius:9px;padding:16px;text-align:center;cursor:pointer;transition:all 0.2s;background:var(--ow);}
.uarea:hover,.uarea.has{border-color:var(--bl);background:var(--bp);}
.uprev{height:50px;object-fit:contain;margin-bottom:4px;}
.moverlay{position:fixed;top:0;left:0;right:0;bottom:0;background:rgba(0,0,0,0.5);z-index:200;display:none;align-items:center;justify-content:center;padding:16px;}
.moverlay.open{display:flex;}
.modal{background:white;border-radius:14px;padding:22px;max-width:480px;width:100%;max-height:88vh;overflow-y:auto;box-shadow:0 20px 60px rgba(0,0,0,0.2);}
.mtitle{font-family:'Cormorant Garamond',serif;font-size:20px;font-weight:600;color:var(--bd);margin-bottom:13px;}
.mclose{float:right;background:none;border:none;font-size:18px;color:var(--gr);cursor:pointer;margin-top:-3px;}
.alert{padding:9px 13px;border-radius:8px;margin-bottom:11px;font-size:12px;display:none;}
.alert.ok{background:var(--gbg);color:var(--green);border:1px solid #A5D6A7;display:block;}
.alert.err{background:#FFEBEE;color:#C62828;border:1px solid #EF9A9A;display:block;}
.dstatus{display:flex;align-items:center;gap:6px;padding:7px 11px;border-radius:8px;font-size:12px;margin-bottom:12px;}
.dstatus.ok2{background:var(--gbg);color:var(--green);}
.dstatus.warn{background:#FFF8E1;color:#E65100;}
.dstatus.info{background:#E3F2FD;color:#1565C0;}
.ddot{width:7px;height:7px;border-radius:50%;flex-shrink:0;}
.ok2 .ddot{background:#4CAF50;}.warn .ddot{background:#FF9800;}.info .ddot{background:#2196F3;}
.spin{display:inline-block;width:13px;height:13px;border:2px solid rgba(255,255,255,0.3);border-top-color:currentColor;border-radius:50%;animation:spin 0.8s linear infinite;flex-shrink:0;}
@keyframes spin{to{transform:rotate(360deg);}}
@media(max-width:600px){
  .fg,.fg3{grid-template-columns:1fr;}
  .descrow{grid-template-columns:1fr;}
  .rgrid{grid-template-columns:1fr;}
  .cgrid,.sigrow{grid-column:1fr;}
  .hsub{display:none;}.nbtn{padding:5px 6px;font-size:10px;}
  #propPreview{padding:14px 10px;}
  .hist-item{flex-direction:column;align-items:flex-start;}
  .hist-actions{width:100%;}
}
</style>
</head>
<body>

<header class="hdr">
  <div class="hbrand">
    <div id="hLogoWrap"><div class="hmon">CK</div></div>
    <div><div class="htxt" id="hNome">CK Contabilidade</div><span class="hsub">Gerador de Propostas</span></div>
  </div>
  <nav class="hnav" id="mainNav" style="display:none">
    <button class="nbtn active" onclick="showScreen('nova',this)">📄 Proposta</button>
    <button class="nbtn" onclick="showScreen('historico',this)">📋 Histórico</button>
    <button class="nbtn" onclick="showScreen('simulador',this)">🧮 Simulador</button>
    <button class="nbtn" onclick="showScreen('checklist',this)">✅ Checklist</button>
    <button class="nbtn" onclick="showScreen('config',this)">⚙️ Config</button>
  </nav>
  <div id="uChip" style="display:none" class="uchip">
    <div class="uav" id="uAv">CK</div><span id="uName">CK</span>
    <button class="soBtn" onclick="signOut()">×</button>
  </div>
</header>

<!-- LOGIN -->
<div id="loginScreen" class="lscreen">
  <div class="lcard">
    <div id="lLogoWrap"><div class="lmon">CK</div></div>
    <h1 class="ltitle">Bem-vinda!</h1>
    <p class="lsub">Acesse o gerador de propostas da CK Contabilidade.</p>
    <button class="gbtn" id="gLoginBtn" onclick="googleLogin()">
      <svg width="17" height="17" viewBox="0 0 24 24"><path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/><path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/><path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/><path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/></svg>
      Entrar com Google
    </button>
    <div class="ldiv">ou</div>
    <div style="margin-bottom:10px;text-align:left">
      <label style="font-size:10px;font-weight:600;color:var(--b);text-transform:uppercase;letter-spacing:0.7px;display:block;margin-bottom:5px">Senha de acesso</label>
      <input type="password" id="loginPwd" placeholder="••••••" onkeydown="if(event.key==='Enter')pwdLogin()" style="width:100%;padding:11px 14px;border:1.5px solid var(--lg);border-radius:9px;font-family:'DM Sans',sans-serif;font-size:18px;text-align:center;letter-spacing:6px;outline:none;background:var(--ow)">
    </div>
    <div id="loginErr" style="display:none;color:#C62828;font-size:11px;margin-bottom:9px;background:#FFEBEE;padding:7px 11px;border-radius:7px;text-align:center">Senha incorreta 🔒</div>
    <button class="lbtn" onclick="pwdLogin()">Entrar com senha →</button>
    <p style="font-size:10px;color:var(--gr);margin-top:11px;line-height:1.5">O login com Google sincroniza config e histórico entre as sócias automaticamente.</p>
  </div>
</div>

<!-- APP -->
<div id="appContent" style="display:none">

<!-- NOVA PROPOSTA -->
<div id="screen-nova" class="screen active mc">
  <div class="stitle">Nova Proposta</div>
  <div class="ssub">Preencha os dados do cliente e gere a proposta</div>
  <div class="card">
    <div class="ctitle">👤 Dados do Cliente</div>
    <div class="fg">
      <div class="fgroup"><label>Nome / Razão Social</label><input type="text" id="cNome" placeholder="Empresa XYZ Ltda"></div>
      <div class="fgroup"><label>CNPJ / CPF</label><input type="text" id="cCNPJ" placeholder="00.000.000/0000-00"></div>
      <div class="fgroup"><label>Ramo de Atividade</label><input type="text" id="cRamo" placeholder="Ex: Comércio varejista"></div>
      <div class="fgroup"><label>Cidade / Estado</label><input type="text" id="cCidade" placeholder="Goiânia – GO"></div>
      <div class="fgroup"><label>Responsável</label><input type="text" id="cResp" placeholder="Nome do responsável"></div>
      <div class="fgroup"><label>Telefone</label><input type="text" id="cTel" placeholder="(62) 9 0000-0000"></div>
      <div class="fgroup full"><label>E-mail</label><input type="email" id="cEmail" placeholder="email@empresa.com.br"></div>
    </div>
  </div>

  <div class="card">
    <div class="ctitle">🏛️ Regime Tributário e Honorários</div>
    <div class="rtabs">
      <button class="rtab active" data-regime="mei" onclick="selRegime(this)">MEI</button>
      <button class="rtab" data-regime="ss" onclick="selRegime(this)">Simples — Serviços</button>
      <button class="rtab" data-regime="sc" onclick="selRegime(this)">Simples — Comércio</button>
      <button class="rtab" data-regime="lp" onclick="selRegime(this)">Lucro Presumido</button>
      <button class="rtab" data-regime="lr" onclick="selRegime(this)">Lucro Real</button>
    </div>

    <!-- MEI -->
    <div id="meiWrap">
      <div style="background:var(--bp);border-radius:9px;padding:12px;border-left:4px solid var(--b)">
        <div class="fg">
          <div class="fgroup"><label>Honorário Mensal MEI</label><input type="number" id="vMei" placeholder="0,00" min="0" step="0.01" oninput="updTotal()"></div>
          <div class="fgroup"><label>DAS Estimado</label><input type="text" value="R$ 71,60 (estimado)" readonly style="background:#eee;font-size:12px"></div>
        </div>
      </div>
    </div>

    <!-- FAIXAS -->
    <div id="faixaWrap" style="display:none">
      <label style="font-size:10px;font-weight:600;color:var(--b);text-transform:uppercase;letter-spacing:0.7px;display:block;margin-bottom:8px">Selecione a faixa de faturamento</label>
      <div id="faixaOpcoes"></div>
      <div id="honorarioSelecionado" style="display:none;margin-top:10px">
        <div style="background:var(--bp);border-radius:9px;padding:12px;border-left:4px solid var(--b)">
          <div style="font-size:10px;font-weight:600;color:var(--b);text-transform:uppercase;letter-spacing:0.7px;margin-bottom:8px">✏️ Honorários desta proposta (editável)</div>
          <div class="fg3" id="editHonGrid"></div>
        </div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="ctitle">➕ Serviços Adicionais</div>
    <div class="erow" onclick="togExtra('folha')"><div class="elabel">Folha de Pagamento (RH)<small>Processamento mensal da folha</small></div><div class="tog" id="togFolha"></div></div>
    <div id="subFolha" style="display:none" class="esub">
      <div class="fg3">
        <div class="fgroup"><label>Nº funcionários</label><input type="number" id="nFunc" min="0" max="999" value="1" oninput="updTotal()"></div>
        <div class="fgroup"><label>Base folha (até 5)</label><input type="number" id="vFolhaBase" placeholder="0,00" min="0" step="0.01" oninput="updTotal()"></div>
        <div class="fgroup"><label>Adicional por func. extra</label><input type="number" id="vFolhaExtra" placeholder="0,00" min="0" step="0.01" oninput="updTotal()"></div>
      </div>
    </div>
    <div class="erow" onclick="togExtra('prolabore')"><div class="elabel">Pró-labore<small>Processamento por sócio</small></div><div class="tog" id="togProlabore"></div></div>
    <div id="subProlabore" style="display:none" class="esub">
      <div class="fg">
        <div class="fgroup"><label>Nº de sócios</label><input type="number" id="nSocios" min="1" max="20" value="2" oninput="updTotal()"></div>
        <div class="fgroup"><label>Valor por sócio</label><input type="number" id="vProlabore" placeholder="0,00" min="0" step="0.01" oninput="updTotal()"></div>
      </div>
    </div>
    <div class="erow" onclick="togExtra('abertura')"><div class="elabel">Abertura de Empresa<small>Taxa única</small></div><div class="tog" id="togAbertura"></div></div>
    <div id="subAbertura" style="display:none" class="esub">
      <div class="descrow" style="margin-bottom:10px">
        <div class="fgroup"><label>Valor original</label><input type="number" id="vAbertura" placeholder="0,00" min="0" step="0.01" oninput="calcDesc('Abertura')"></div>
        <div class="fgroup"><label>Desconto (R$)</label><input type="number" id="vAberturaDesc" placeholder="0,00" min="0" step="0.01" oninput="calcDesc('Abertura')"></div>
        <div class="fgroup"><label>Valor final</label><input type="text" id="vAberturaFinal" readonly style="background:#eee;font-weight:600;color:var(--b)"></div>
      </div>
      <div style="font-size:10px;font-weight:600;color:var(--b);text-transform:uppercase;letter-spacing:0.7px;margin-bottom:5px">Taxas ao cliente</div>
      <div id="taxasAberturaList"></div>
      <button class="btn btn-s btn-sm" onclick="openModal('mChecklist');selCLTipo('abertura')" style="margin-top:7px">📋 Checklist documentos</button>
    </div>
    <div class="erow" onclick="togExtra('encerramento')"><div class="elabel">Encerramento de Empresa<small>Taxa única</small></div><div class="tog" id="togEncerramento"></div></div>
    <div id="subEncerramento" style="display:none" class="esub">
      <div class="descrow">
        <div class="fgroup"><label>Valor original</label><input type="number" id="vEnc" placeholder="0,00" min="0" step="0.01" oninput="calcDesc('Enc')"></div>
        <div class="fgroup"><label>Desconto (R$)</label><input type="number" id="vEncDesc" placeholder="0,00" min="0" step="0.01" oninput="calcDesc('Enc')"></div>
        <div class="fgroup"><label>Valor final</label><input type="text" id="vEncFinal" readonly style="background:#eee;font-weight:600;color:var(--b)"></div>
      </div>
      <button class="btn btn-s btn-sm" onclick="openModal('mChecklist');selCLTipo('encerramento')" style="margin-top:7px">📋 Checklist</button>
    </div>
    <div class="erow" onclick="togExtra('alteracao')"><div class="elabel">Alteração Contratual<small>Taxa única</small></div><div class="tog" id="togAlteracao"></div></div>
    <div id="subAlteracao" style="display:none" class="esub">
      <div class="descrow">
        <div class="fgroup"><label>Valor original</label><input type="number" id="vAlt" placeholder="0,00" min="0" step="0.01" oninput="calcDesc('Alt')"></div>
        <div class="fgroup"><label>Desconto (R$)</label><input type="number" id="vAltDesc" placeholder="0,00" min="0" step="0.01" oninput="calcDesc('Alt')"></div>
        <div class="fgroup"><label>Valor final</label><input type="text" id="vAltFinal" readonly style="background:#eee;font-weight:600;color:var(--b)"></div>
      </div>
      <button class="btn btn-s btn-sm" onclick="openModal('mChecklist');selCLTipo('alteracao')" style="margin-top:7px">📋 Checklist</button>
    </div>
    <div class="tbox">
      <div><div class="tbox-lbl">Total Estimado</div><div style="font-size:10px;opacity:0.5;margin-top:1px">Honorários + adicionais</div></div>
      <div class="tbox-val" id="totalVal">R$ —</div>
    </div>
  </div>

  <div class="card">
    <div class="ctitle">📝 Observações</div>
    <div class="fgroup"><label>Observações (aparece na proposta)</label><textarea id="propObs" placeholder="Ex: Proposta válida por 30 dias."></textarea></div>
  </div>

  <div class="brow">
    <button class="btn btn-p" onclick="gerarProposta()">📄 Visualizar Proposta</button>
    <button class="btn btn-s" onclick="openModal('mSimulador')">🧮 Simular Impostos</button>
    <button class="btn btn-s" onclick="limpar()">🗑️ Limpar</button>
  </div>

  <div id="prevWrap" style="display:none;margin-top:22px">
    <div class="stitle" style="margin-bottom:4px">Proposta Gerada</div>
    <div class="ssub">Revise antes de baixar ou compartilhar</div>
    <div id="propPreview"></div>
    <div class="brow">
      <button class="btn btn-g" onclick="downloadPDF()">⬇️ Baixar PDF</button>
      <button class="btn btn-w" onclick="shareWA()">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.136.564 4.14 1.544 5.876L.057 23.929l6.188-1.517A11.94 11.94 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.818a9.797 9.797 0 01-5.031-1.388l-.361-.214-3.741.917.956-3.645-.236-.374A9.795 9.795 0 012.182 12C2.182 6.58 6.58 2.182 12 2.182S21.818 6.58 21.818 12 17.42 21.818 12 21.818z"/></svg>
        WhatsApp
      </button>
      <button class="btn btn-p" onclick="salvarHistorico()">💾 Salvar no Histórico</button>
    </div>
  </div>
</div>

<!-- HISTÓRICO -->
<div id="screen-historico" class="screen mc">
  <div style="display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:18px;flex-wrap:wrap;gap:10px">
    <div><div class="stitle">Histórico de Propostas</div><div class="ssub" style="margin-bottom:0">Todas as propostas salvas</div></div>
    <input type="text" id="histSearch" placeholder="🔍 Buscar cliente..." oninput="renderHistorico()" style="padding:7px 11px;font-size:12px;width:180px">
  </div>
  <div id="histList"></div>
</div>

<!-- SIMULADOR -->
<div id="screen-simulador" class="screen mc">
  <div class="stitle">Simulador de Impostos</div>
  <div class="ssub">Calcule o DAS estimado pelo Simples Nacional</div>
  <div class="card">
    <div class="ctitle">🧮 Parâmetros</div>
    <div class="fg" style="margin-bottom:14px">
      <div class="fgroup"><label>Faturamento do mês (R$)</label><input type="number" id="simMes" placeholder="Ex: 50000" min="0" oninput="calcSim()"></div>
      <div class="fgroup"><label>Faturamento acumulado 12 meses (R$)</label><input type="number" id="sim12" placeholder="Ex: 360000" min="0" oninput="calcSim()"></div>
    </div>
    <label style="font-size:10px;font-weight:600;color:var(--b);text-transform:uppercase;letter-spacing:0.7px;display:block;margin-bottom:7px">Anexo do Simples Nacional</label>
    <div class="atabs" id="atabs">
      <button class="atab active" data-a="1" onclick="selAnexo(this)">Anexo I — Comércio</button>
      <button class="atab" data-a="2" onclick="selAnexo(this)">Anexo II — Indústria</button>
      <button class="atab" data-a="3" onclick="selAnexo(this)">Anexo III — Serviços</button>
      <button class="atab" data-a="4" onclick="selAnexo(this)">Anexo IV — Serviços</button>
      <button class="atab" data-a="5" onclick="selAnexo(this)">Anexo V — Serviços</button>
    </div>
    <div id="anexoInfo" style="font-size:11px;color:var(--gr);padding:7px 11px;background:var(--ow);border-radius:7px;margin-bottom:10px"></div>
    <div id="simRes" style="display:none">
      <div class="rbox">
        <div style="font-size:11px;opacity:0.75;margin-bottom:5px">DAS estimado do mês</div>
        <div class="rbox-val" id="sDAS">R$ 0,00</div>
        <div style="font-size:12px;opacity:0.8;margin-top:3px">Alíquota efetiva: <strong id="sAliqEf">0%</strong></div>
      </div>
      <div class="rgrid">
        <div class="ritem"><div class="ritem-lbl">Faixa</div><div class="ritem-val" id="sFaixa">—</div></div>
        <div class="ritem"><div class="ritem-lbl">Alíquota Nominal</div><div class="ritem-val" id="sAliqNom">—</div></div>
        <div class="ritem"><div class="ritem-lbl">Parcela a Deduzir</div><div class="ritem-val" id="sPD">—</div></div>
      </div>
      <div style="margin-top:10px;padding:9px;background:var(--ow);border-radius:7px;font-size:10px;color:var(--gr)">
        <strong>Fórmula:</strong> (RBT12 × Alíq. Nominal − PD) ÷ RBT12 = Alíq. Efetiva × Fat. Mês = DAS<br>
        <span style="color:#C62828">* Estimativa. Valores reais podem variar.</span>
      </div>
    </div>
  </div>
</div>

<!-- CHECKLIST -->
<div id="screen-checklist" class="screen mc">
  <div class="stitle">Checklist de Documentos</div>
  <div class="ssub">Acompanhe os documentos necessários por serviço</div>
  <div class="card">
    <div class="cltabs" id="cltabs">
      <button class="cltab active" data-tipo="abertura" onclick="selCLTipo('abertura');hilightCL(this)">🏢 Abertura</button>
      <button class="cltab" data-tipo="encerramento" onclick="selCLTipo('encerramento');hilightCL(this)">🔒 Encerramento</button>
      <button class="cltab" data-tipo="alteracao" onclick="selCLTipo('alteracao');hilightCL(this)">📝 Alteração</button>
      <button class="cltab" data-tipo="mei" onclick="selCLTipo('mei');hilightCL(this)">👤 MEI</button>
    </div>
    <div style="display:flex;align-items:center;gap:9px;margin-bottom:12px">
      <div class="progbar"><div class="progfill" id="clProg" style="width:0%"></div></div>
      <span style="font-size:11px;color:var(--gr);white-space:nowrap" id="clProgTxt">0 / 0</span>
    </div>
    <div id="clItems"></div>
    <div class="brow">
      <button class="btn btn-s btn-sm" onclick="resetCL()">↺ Reiniciar</button>
      <button class="btn btn-p btn-sm" onclick="printCL()">🖨️ Imprimir</button>
    </div>
  </div>
</div>

<!-- CONFIGURAÇÕES -->
<div id="screen-config" class="screen mc">
  <div class="stitle">Configurações</div>
  <div class="ssub">Dados do escritório, faixas de honorários e taxas</div>
  <div id="dStatus" class="dstatus warn"><div class="ddot"></div><span id="dStatusTxt">Carregando...</span></div>
  <div id="alertBox" class="alert"></div>

  <div class="card">
    <div class="ctitle">🖼️ Logo</div>
    <div class="fg">
      <div>
        <label style="font-size:10px;font-weight:600;color:var(--b);text-transform:uppercase;letter-spacing:0.7px;display:block;margin-bottom:6px">Upload da Logo</label>
        <div class="uarea" id="uArea" onclick="document.getElementById('logoInp').click()">
          <img id="logoPrev" class="uprev" style="display:none">
          <div id="uPH"><div style="font-size:22px;margin-bottom:3px">🖼️</div><div style="font-size:12px;color:var(--gr)">Clique para upload</div><div style="font-size:10px;color:var(--gr);margin-top:1px">PNG recomendado</div></div>
        </div>
        <input type="file" id="logoInp" accept="image/*" style="display:none" onchange="handleLogo(event)">
        <button class="btn btn-s btn-sm" onclick="removeLogo()" id="rmLogoBtn" style="margin-top:5px;display:none">Remover logo</button>
      </div>
      <div style="display:flex;flex-direction:column;justify-content:center;align-items:center;padding:14px;background:var(--bp);border-radius:9px">
        <div style="font-size:10px;color:var(--gr);margin-bottom:7px">Prévia</div>
        <img id="logoPrevH" style="height:32px;width:auto;object-fit:contain;display:none">
        <div id="logoPrevMon" style="font-family:'Cormorant Garamond',serif;font-size:20px;font-weight:700;color:var(--b)">CK</div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="ctitle">🏢 Dados do Escritório</div>
    <div class="fg">
      <div class="fgroup"><label>Nome</label><input type="text" id="cfgNome" value="CK Contabilidade"></div>
      <div class="fgroup"><label>CNPJ</label><input type="text" id="cfgCNPJ" placeholder="00.000.000/0000-00"></div>
      <div class="fgroup"><label>Telefone</label><input type="text" id="cfgTel" placeholder="(62) 9 0000-0000"></div>
      <div class="fgroup"><label>E-mail</label><input type="email" id="cfgEmail" placeholder="contato@ckcontabilidade.com.br"></div>
      <div class="fgroup"><label>Site</label><input type="text" id="cfgSite" placeholder="www.ckcontabilidade.com.br"></div>
      <div class="fgroup"><label>Cidade</label><input type="text" id="cfgCidade" value="Goiânia – GO"></div>
      <div class="fgroup full"><label>CRC</label><input type="text" id="cfgCRC" placeholder="CRC/GO 000000/O-0"></div>
    </div>
  </div>

  <div class="card">
    <div class="ctitle">🔒 Senha</div>
    <div class="fg">
      <div class="fgroup"><label>Senha atual</label><input type="password" id="pwdAtual" placeholder="••••••"></div>
      <div class="fgroup"><label>Nova senha</label><input type="password" id="pwdNova" placeholder="••••••"></div>
    </div>
    <button class="btn btn-s btn-sm" onclick="changePwd()" style="margin-top:9px">Alterar senha</button>
  </div>

  <!-- FAIXAS EDITÁVEIS -->
  <div class="card">
    <div class="ctitle">💰 Faixas de Honorários por Regime
      <span style="font-size:10px;color:var(--gr);font-family:'DM Sans',sans-serif;font-weight:400;margin-left:4px">— Nome e valor editáveis, adicione ou remova faixas</span>
    </div>

    <div class="regime-section">
      <div class="regime-section-title">👤 MEI</div>
      <div id="faixas-mei"></div>
      <button class="add-faixa-btn" onclick="addFaixaRow('mei')">+ Nova faixa MEI</button>
    </div>

    <div class="regime-section">
      <div class="regime-section-title">📊 Simples Nacional — Serviços</div>
      <div id="faixas-ss"></div>
      <button class="add-faixa-btn" onclick="addFaixaRow('ss')">+ Nova faixa</button>
    </div>

    <div class="regime-section">
      <div class="regime-section-title">🛒 Simples Nacional — Comércio</div>
      <div id="faixas-sc"></div>
      <button class="add-faixa-btn" onclick="addFaixaRow('sc')">+ Nova faixa</button>
    </div>

    <div class="regime-section">
      <div class="regime-section-title">📈 Lucro Presumido</div>
      <div id="faixas-lp"></div>
      <button class="add-faixa-btn" onclick="addFaixaRow('lp')">+ Nova faixa</button>
    </div>

    <div class="regime-section">
      <div class="regime-section-title">📋 Lucro Real</div>
      <div id="faixas-lr"></div>
      <button class="add-faixa-btn" onclick="addFaixaRow('lr')">+ Nova faixa</button>
    </div>
  </div>

  <div class="card">
    <div class="ctitle">➕ Valores Padrão Adicionais</div>
    <div style="display:grid;grid-template-columns:1fr auto;gap:9px;align-items:center;padding:9px 12px;background:var(--bp);border-radius:8px;border-left:4px solid var(--b);margin-bottom:5px">
      <div style="font-size:12px;font-weight:500;color:var(--bd)">Folha — Base até 5 func.</div>
      <div style="display:flex;align-items:center;gap:4px"><span style="font-size:11px;color:var(--b);font-weight:600">R$</span><input type="number" id="cfg_fb" placeholder="0,00" min="0" step="0.01" style="width:105px;padding:6px 8px;font-weight:600;text-align:right"></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr auto;gap:9px;align-items:center;padding:9px 12px;background:var(--bp);border-radius:8px;border-left:4px solid var(--b);margin-bottom:5px">
      <div style="font-size:12px;font-weight:500;color:var(--bd)">Folha — Por func. extra (acima de 5)</div>
      <div style="display:flex;align-items:center;gap:4px"><span style="font-size:11px;color:var(--b);font-weight:600">R$</span><input type="number" id="cfg_fe" placeholder="0,00" min="0" step="0.01" style="width:105px;padding:6px 8px;font-weight:600;text-align:right"></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr auto;gap:9px;align-items:center;padding:9px 12px;background:var(--bp);border-radius:8px;border-left:4px solid var(--b);margin-bottom:5px">
      <div style="font-size:12px;font-weight:500;color:var(--bd)">Pró-labore — Por sócio</div>
      <div style="display:flex;align-items:center;gap:4px"><span style="font-size:11px;color:var(--b);font-weight:600">R$</span><input type="number" id="cfg_pl" placeholder="0,00" min="0" step="0.01" style="width:105px;padding:6px 8px;font-weight:600;text-align:right"></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr auto;gap:9px;align-items:center;padding:9px 12px;background:var(--bp);border-radius:8px;border-left:4px solid var(--b);margin-bottom:5px">
      <div style="font-size:12px;font-weight:500;color:var(--bd)">Abertura — Sem contrato mensal</div>
      <div style="display:flex;align-items:center;gap:4px"><span style="font-size:11px;color:var(--b);font-weight:600">R$</span><input type="number" id="cfg_absem" placeholder="0,00" min="0" step="0.01" style="width:105px;padding:6px 8px;font-weight:600;text-align:right"></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr auto;gap:9px;align-items:center;padding:9px 12px;background:var(--bp);border-radius:8px;border-left:4px solid var(--b);margin-bottom:5px">
      <div style="font-size:12px;font-weight:500;color:var(--bd)">Abertura — Com contrato mensal</div>
      <div style="display:flex;align-items:center;gap:4px"><span style="font-size:11px;color:var(--b);font-weight:600">R$</span><input type="number" id="cfg_abcom" placeholder="0,00" min="0" step="0.01" style="width:105px;padding:6px 8px;font-weight:600;text-align:right"></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr auto;gap:9px;align-items:center;padding:9px 12px;background:var(--bp);border-radius:8px;border-left:4px solid var(--b);margin-bottom:5px">
      <div style="font-size:12px;font-weight:500;color:var(--bd)">Encerramento de Empresa</div>
      <div style="display:flex;align-items:center;gap:4px"><span style="font-size:11px;color:var(--b);font-weight:600">R$</span><input type="number" id="cfg_enc" placeholder="0,00" min="0" step="0.01" style="width:105px;padding:6px 8px;font-weight:600;text-align:right"></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr auto;gap:9px;align-items:center;padding:9px 12px;background:var(--bp);border-radius:8px;border-left:4px solid var(--b)">
      <div style="font-size:12px;font-weight:500;color:var(--bd)">Alteração Contratual</div>
      <div style="display:flex;align-items:center;gap:4px"><span style="font-size:11px;color:var(--b);font-weight:600">R$</span><input type="number" id="cfg_alt" placeholder="0,00" min="0" step="0.01" style="width:105px;padding:6px 8px;font-weight:600;text-align:right"></div>
    </div>
  </div>

  <div class="card">
    <div class="ctitle">🏛️ Taxas por Órgão (repassadas ao cliente)</div>
    <div style="font-size:11px;color:var(--gr);margin-bottom:9px">Aparecem ao selecionar Abertura de Empresa</div>
    <div id="taxasGrid"></div>
    <button class="add-faixa-btn" onclick="addTaxaRow()" style="margin-top:7px">+ Adicionar taxa</button>
  </div>

  <div class="bsave">
    <button class="btn btn-s" onclick="loadData()">↺ Recarregar</button>
    <button class="btn btn-p" onclick="saveConfig()">💾 Salvar Configurações</button>
  </div>
</div>
</div>

<!-- MODALS -->
<div class="moverlay" id="mChecklist">
  <div class="modal">
    <button class="mclose" onclick="closeModal('mChecklist')">×</button>
    <div class="mtitle" id="mCLTitle">Checklist</div>
    <div id="mCLItems"></div>
    <div class="brow" style="margin-top:13px"><button class="btn btn-p btn-sm" onclick="closeModal('mChecklist')">Fechar</button></div>
  </div>
</div>
<div class="moverlay" id="mSimulador">
  <div class="modal">
    <button class="mclose" onclick="closeModal('mSimulador')">×</button>
    <div class="mtitle">🧮 Simular Impostos</div>
    <div class="fg" style="margin-bottom:11px">
      <div class="fgroup"><label>Faturamento do mês (R$)</label><input type="number" id="mSimMes" placeholder="Ex: 50000" oninput="calcSimModal()"></div>
      <div class="fgroup"><label>Faturamento 12 meses (R$)</label><input type="number" id="mSim12" placeholder="Ex: 360000" oninput="calcSimModal()"></div>
    </div>
    <div class="atabs" id="mAtabs"></div>
    <div id="mSimRes"></div>
  </div>
</div>
<div class="moverlay" id="mConfirmDel">
  <div class="modal" style="max-width:340px;text-align:center">
    <div class="mtitle" style="text-align:center">Confirmar exclusão</div>
    <p style="font-size:13px;color:var(--gr);margin-bottom:16px">Tem certeza? Esta ação não pode ser desfeita.</p>
    <div style="display:flex;gap:8px;justify-content:center">
      <button class="btn btn-s btn-sm" onclick="closeModal('mConfirmDel')">Cancelar</button>
      <button class="btn btn-red btn-sm" id="confirmDelBtn">Excluir</button>
    </div>
  </div>
</div>

<script>
// ===== CONSTANTES =====
const GOOGLE_CLIENT_ID='1044644613646-kpv1lrtdqqil2p28e8qfcb5ek27vkfma.apps.googleusercontent.com';
const DRIVE_SCOPE='https://www.googleapis.com/auth/drive.appdata';
const CFG_FILE='ck_config_v4.json';
const HIST_FILE='ck_historico_v4.json';

const RL={mei:'MEI',ss:'Simples — Serviços',sc:'Simples — Comércio',lp:'Lucro Presumido',lr:'Lucro Real'};
const SVCS={
  mei:['Emissão de DAS-MEI mensal','Declaração Anual do MEI (DASN-SIMEI)','Orientação sobre obrigações do MEI','Suporte para emissão de notas fiscais'],
  ss:['Escrituração contábil completa (DRE, Balanço)','Apuração mensal do Simples Nacional (DAS)','Declarações obrigatórias (DEFIS, PGDAS-D)','Relatórios gerenciais mensais','Escrituração de notas fiscais de serviços','Orientação fiscal mensal'],
  sc:['Escrituração contábil completa (DRE, Balanço)','Apuração mensal do Simples Nacional (DAS)','Declarações obrigatórias (DEFIS, PGDAS-D)','Escrituração de NF de compra e venda','Apuração de ICMS — Simples Nacional','Gestão do SPED Fiscal'],
  lp:['Escrituração contábil completa (SPED Contábil)','Apuração trimestral do IRPJ e CSLL','Apuração mensal de PIS, COFINS, ISS e ICMS','SPED Fiscal, EFD Contribuições e ECD','ECF anual','DCTF mensal e DCTFWeb'],
  lr:['Escrituração contábil completa (ECD)','Apuração IRPJ e CSLL pelo Lucro Real','Controle de adições, exclusões e compensações','LALUR e LACS','Apuração de PIS/COFINS não-cumulativo','DCTF mensal, DCTFWeb e ECF'],
};
const SIMTAB={
  1:{nome:'Comércio (revenda de mercadorias)',f:[{a:180000,al:4,pd:0},{a:360000,al:7.3,pd:5940},{a:720000,al:9.5,pd:13860},{a:1800000,al:10.7,pd:22500},{a:3600000,al:14.3,pd:87300},{a:4800000,al:19,pd:378000}]},
  2:{nome:'Indústria',f:[{a:180000,al:4.5,pd:0},{a:360000,al:7.8,pd:5940},{a:720000,al:10,pd:13860},{a:1800000,al:11.2,pd:22500},{a:3600000,al:14.7,pd:85500},{a:4800000,al:30,pd:720000}]},
  3:{nome:'Instalação, reparos, academias, escritórios contábeis',f:[{a:180000,al:6,pd:0},{a:360000,al:11.2,pd:9360},{a:720000,al:13.5,pd:17640},{a:1800000,al:16,pd:35640},{a:3600000,al:21,pd:125640},{a:4800000,al:33,pd:648000}]},
  4:{nome:'Construção civil, limpeza, vigilância, advocacia',f:[{a:180000,al:4.5,pd:0},{a:360000,al:9,pd:8100},{a:720000,al:10.2,pd:12420},{a:1800000,al:14,pd:39780},{a:3600000,al:22,pd:183780},{a:4800000,al:33,pd:828000}]},
  5:{nome:'Auditoria, tecnologia, publicidade, medicina',f:[{a:180000,al:15.5,pd:0},{a:360000,al:18,pd:4500},{a:720000,al:19.5,pd:9900},{a:1800000,al:20.5,pd:17100},{a:3600000,al:23,pd:62100},{a:4800000,al:30.5,pd:540000}]},
};
const CHECKLISTS={
  abertura:[{t:'RG e CPF de todos os sócios',s:'Documentos originais e cópias'},{t:'Comprovante de endereço dos sócios',s:'Últimos 3 meses'},{t:'Comprovante de endereço da empresa',s:'Local onde funcionará'},{t:'Título de eleitor ou quitação eleitoral',s:''},{t:'Certidão de casamento (se casado)',s:'Para verificar regime de bens'},{t:'Definição do capital social',s:'Valor por sócio'},{t:'Definição do objeto social',s:'Atividades exercidas'},{t:'Nome empresarial',s:'Razão social e nome fantasia'},{t:'Quotas de participação de cada sócio',s:''},{t:'Contrato de locação ou escritura',s:'Endereço comercial'},{t:'Alvará de funcionamento (se necessário)',s:'Conforme atividade'}],
  encerramento:[{t:'Contrato Social atualizado',s:'Última versão registrada'},{t:'RG e CPF de todos os sócios',s:''},{t:'Cartão CNPJ atualizado',s:''},{t:'Certidão negativa federal',s:'Receita Federal'},{t:'Certidão negativa estadual',s:'SEFAZ'},{t:'Certidão negativa municipal',s:'Prefeitura'},{t:'Certidão negativa do FGTS',s:'CEF'},{t:'Última declaração entregue',s:'DEFIS, ECF etc.'},{t:'Balanço de encerramento',s:''},{t:'Rescisão de contratos trabalhistas',s:'Se houver funcionários'},{t:'Baixa de inscrição estadual',s:''},{t:'Baixa do alvará municipal',s:''}],
  alteracao:[{t:'Contrato Social vigente',s:'Última versão na Junta'},{t:'RG e CPF dos sócios envolvidos',s:''},{t:'Tipo de alteração definido',s:'Ex: endereço, entrada/saída de sócio'},{t:'Novo endereço (se alteração de sede)',s:'Contrato de locação'},{t:'Certidão do novo sócio (se entrada)',s:''},{t:'Comprovante de endereço do novo sócio',s:''},{t:'Novas quotas definidas',s:'Se cessão de quotas'},{t:'Procuração (se necessário)',s:'Reconhecida em cartório'}],
  mei:[{t:'RG e CPF do empresário',s:'Documentos originais'},{t:'Comprovante de endereço',s:'Residencial e do local de atividade'},{t:'Título de eleitor',s:''},{t:'Recibo do último IR (se contribuinte)',s:''},{t:'Atividade definida (CNAE)',s:'Serviço ou produto'},{t:'Endereço da sede do MEI',s:'Pode ser residencial'},{t:'Telefone e e-mail ativos',s:'Para notificações da Receita'}],
};

// FAIXAS PADRÃO (usadas na primeira vez)
const FAIXAS_PADRAO={
  mei:[{label:'MEI — até R$ 81.000,00/ano',valor:0}],
  ss:[{label:'Até R$ 100.000,00/mês',valor:0},{label:'R$ 100.001 a R$ 250.000/mês',valor:0},{label:'R$ 250.001 a R$ 500.000/mês',valor:0},{label:'R$ 500.001 a R$ 1.500.000/mês',valor:0}],
  sc:[{label:'Até R$ 100.000,00/mês',valor:0},{label:'R$ 100.001 a R$ 250.000/mês',valor:0},{label:'R$ 250.001 a R$ 500.000/mês',valor:0},{label:'R$ 500.001 a R$ 1.500.000/mês',valor:0}],
  lp:[{label:'Até R$ 200.000,00/mês',valor:0},{label:'R$ 200.001 a R$ 500.000/mês',valor:0},{label:'R$ 500.001 a R$ 1.000.000/mês',valor:0},{label:'Acima de R$ 1.000.000/mês',valor:0}],
  lr:[{label:'Até R$ 500.000,00/mês',valor:0},{label:'R$ 500.001 a R$ 1.000.000/mês',valor:0},{label:'R$ 1.000.001 a R$ 3.000.000/mês',valor:0},{label:'Acima de R$ 3.000.000/mês',valor:0}],
};

// ===== STATE =====
let cfg={};
let historico=[];
let regime='mei';
let faixaSelecionada=null;
let extras={folha:false,prolabore:false,abertura:false,encerramento:false,alteracao:false};
let curAnexo=1;
let curCL='abertura';
let clState={};
let logoURL=null;
let useGoogleDrive=false;
let accessToken=null;
let cfgFileId=null;
let histFileId=null;

// ===== AUTH =====
function getPwd(){try{const d=localStorage.getItem('ck_cfg4');if(d){const c=JSON.parse(d);if(c.senha)return c.senha;}return '123456';}catch(e){return '123456';}}

function pwdLogin(){
  const p=document.getElementById('loginPwd').value;
  if(p===getPwd()){document.getElementById('loginErr').style.display='none';enterApp('CK','senha');}
  else{document.getElementById('loginErr').style.display='block';document.getElementById('loginPwd').value='';document.getElementById('loginPwd').focus();}
}

function googleLogin(){
  const btn=document.getElementById('gLoginBtn');
  btn.innerHTML='<div class="spin"></div> Conectando...';btn.disabled=true;
  loadGapi().then(()=>{
    const tc=google.accounts.oauth2.initTokenClient({
      client_id:GOOGLE_CLIENT_ID,scope:DRIVE_SCOPE,
      callback:async(resp)=>{
        if(resp.error){resetGBtn();return;}
        accessToken=resp.access_token;useGoogleDrive=true;
        gapi.client.setToken({access_token:accessToken});
        enterApp('Google','google');
        await syncDrive();
      }
    });
    tc.requestAccessToken({prompt:'consent'});
  }).catch(()=>{resetGBtn();alert('Erro ao carregar Google. Use a senha por enquanto.');});
}
function resetGBtn(){
  const btn=document.getElementById('gLoginBtn');btn.disabled=false;
  btn.innerHTML='<svg width="17" height="17" viewBox="0 0 24 24"><path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/><path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/><path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/><path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/></svg>Entrar com Google';
}
function loadGapi(){
  return new Promise((res,rej)=>{
    if(window.google&&window.gapi){res();return;}
    let loaded=0;const check=()=>{loaded++;if(loaded===2)res();};
    const s1=document.createElement('script');s1.src='https://accounts.google.com/gsi/client';s1.onload=check;s1.onerror=rej;
    const s2=document.createElement('script');s2.src='https://apis.google.com/js/api.js';
    s2.onload=()=>gapi.load('client',async()=>{await gapi.client.init({discoveryDocs:['https://www.googleapis.com/discovery/v1/apis/drive/v3/rest']});check();});
    s2.onerror=rej;document.head.appendChild(s1);document.head.appendChild(s2);
  });
}
function signOut(){
  if(accessToken&&window.google)try{google.accounts.oauth2.revoke(accessToken);}catch(e){}
  accessToken=null;useGoogleDrive=false;cfgFileId=null;histFileId=null;
  document.getElementById('loginScreen').style.display='flex';
  document.getElementById('appContent').style.display='none';
  document.getElementById('mainNav').style.display='none';
  document.getElementById('uChip').style.display='none';
  document.getElementById('loginPwd').value='';
  resetGBtn();
}
function changePwd(){
  const a=document.getElementById('pwdAtual').value,n=document.getElementById('pwdNova').value;
  if(!a||!n){showAlert('Preencha a senha atual e a nova.','err');return;}
  if(a!==getPwd()){showAlert('Senha atual incorreta.','err');return;}
  if(n.length<4){showAlert('Mínimo 4 caracteres.','err');return;}
  cfg.senha=n;saveConfig();
  document.getElementById('pwdAtual').value='';document.getElementById('pwdNova').value='';
  showAlert('✓ Senha alterada!','ok');
}
function enterApp(name,method){
  document.getElementById('loginScreen').style.display='none';
  document.getElementById('appContent').style.display='block';
  document.getElementById('mainNav').style.display='flex';
  document.getElementById('uChip').style.display='flex';
  document.getElementById('uName').textContent=name.split(' ')[0];
  document.getElementById('uAv').textContent=name.charAt(0).toUpperCase();
  buildFaixasUI();buildTaxas();renderCL();buildSimModal();
  if(method==='senha'){loadLocal();setDStatus('warn','Modo senha — dados locais');}
}

// ===== GOOGLE DRIVE =====
async function syncDrive(){
  if(!accessToken)return;
  setDStatus('info','🔄 Sincronizando...');
  try{
    await loadDriveFile(CFG_FILE,'cfg');
    await loadDriveFile(HIST_FILE,'hist');
    populateCfg();buildFaixasUI();renderHistorico();
    setDStatus('ok2','✓ Sincronizado — '+new Date().toLocaleTimeString('pt-BR'));
  }catch(e){setDStatus('warn','Erro ao sincronizar. Usando dados locais.');loadLocal();}
}
async function loadDriveFile(fname,type){
  const res=await gapi.client.drive.files.list({spaces:'appDataFolder',fields:'files(id,name)',q:`name='${fname}'`});
  const files=res.result.files;
  if(files&&files.length>0){
    const fid=files[0].id;
    if(type==='cfg')cfgFileId=fid;else histFileId=fid;
    const content=await gapi.client.drive.files.get({fileId:fid,alt:'media'});
    const data=typeof content.result==='string'?JSON.parse(content.result):content.result;
    if(type==='cfg'){cfg=data;if(cfg.logo)logoURL=cfg.logo;}
    else{historico=Array.isArray(data)?data:[];}
  }
}
async function saveToDrive(fname,data,type){
  if(!accessToken)return;
  const json=JSON.stringify(data);
  const fid=type==='cfg'?cfgFileId:histFileId;
  try{
    if(fid){
      await fetch(`https://www.googleapis.com/upload/drive/v3/files/${fid}?uploadType=media`,{method:'PATCH',headers:{'Authorization':'Bearer '+accessToken,'Content-Type':'application/json'},body:json});
    }else{
      const boundary='ck_'+Date.now();
      const meta={name:fname,parents:['appDataFolder']};
      const body=`--${boundary}\r\nContent-Type: application/json\r\n\r\n${JSON.stringify(meta)}\r\n--${boundary}\r\nContent-Type: application/json\r\n\r\n${json}\r\n--${boundary}--`;
      const resp=await fetch('https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart',{method:'POST',headers:{'Authorization':'Bearer '+accessToken,'Content-Type':`multipart/related; boundary="${boundary}"`},body});
      const d=await resp.json();
      if(type==='cfg')cfgFileId=d.id;else histFileId=d.id;
    }
  }catch(e){console.error(e);}
}

// ===== FAIXAS EDITÁVEIS =====
function getFaixas(){return cfg.faixas||JSON.parse(JSON.stringify(FAIXAS_PADRAO));}

function buildFaixasUI(){
  const faixas=getFaixas();
  ['mei','ss','sc','lp','lr'].forEach(r=>{
    const container=document.getElementById('faixas-'+r);
    if(!container)return;container.innerHTML='';
    (faixas[r]||[]).forEach((f,i)=>renderFaixaRow(r,i,f.label,f.valor));
  });
}

function renderFaixaRow(regime2,idx,label,valor){
  const container=document.getElementById('faixas-'+regime2);
  const row=document.createElement('div');
  row.className='faixa-edit-row';
  row.dataset.regime=regime2;row.dataset.idx=idx;
  row.innerHTML=`
    <input type="text" class="faixa-label" value="${label||''}" placeholder="Ex: Até R$ 100.000,00/mês" style="font-size:12px">
    <div class="faixa-val-wrap"><span>R$</span><input type="number" class="faixa-valor" value="${valor||''}" placeholder="0,00" min="0" step="0.01"></div>
    <button class="faixa-del" onclick="delFaixaRow(this)">×</button>`;
  container.appendChild(row);
}

function addFaixaRow(regime2){
  const faixas=getFaixas();
  if(!faixas[regime2])faixas[regime2]=[];
  const idx=faixas[regime2].length;
  faixas[regime2].push({label:'',valor:0});
  renderFaixaRow(regime2,idx,'',0);
}

function delFaixaRow(btn){
  btn.parentElement.remove();
}

function collectFaixas(){
  const result={};
  ['mei','ss','sc','lp','lr'].forEach(r=>{
    result[r]=[];
    document.querySelectorAll(`#faixas-${r} .faixa-edit-row`).forEach(row=>{
      const label=row.querySelector('.faixa-label')?.value||'';
      const valor=parseFloat(row.querySelector('.faixa-valor')?.value)||0;
      if(label)result[r].push({label,valor});
    });
  });
  return result;
}

// ===== CONFIG =====
function collectCfg(){
  cfg.escritorio={nome:gv('cfgNome'),cnpj:gv('cfgCNPJ'),telefone:gv('cfgTel'),email:gv('cfgEmail'),site:gv('cfgSite'),cidade:gv('cfgCidade'),crc:gv('cfgCRC')};
  cfg.faixas=collectFaixas();
  cfg.adicionais={fb:parseFloat(gv('cfg_fb'))||0,fe:parseFloat(gv('cfg_fe'))||0,pl:parseFloat(gv('cfg_pl'))||0,absem:parseFloat(gv('cfg_absem'))||0,abcom:parseFloat(gv('cfg_abcom'))||0,enc:parseFloat(gv('cfg_enc'))||0,alt:parseFloat(gv('cfg_alt'))||0};
  cfg.taxas=[];
  document.querySelectorAll('.taxaRow').forEach(row=>{const n=row.querySelector('.tn')?.value;const v2=parseFloat(row.querySelector('.tv')?.value)||0;if(n)cfg.taxas.push({n,v:v2});});
  if(logoURL)cfg.logo=logoURL;
  if(!cfg.senha)cfg.senha=getPwd();
}

function populateCfg(){
  const e=cfg.escritorio||{};
  sv('cfgNome',e.nome||'CK Contabilidade');sv('cfgCNPJ',e.cnpj);sv('cfgTel',e.telefone);sv('cfgEmail',e.email);sv('cfgSite',e.site);sv('cfgCidade',e.cidade||'Goiânia – GO');sv('cfgCRC',e.crc);
  const a=cfg.adicionais||{};
  if(a.fb)sv('cfg_fb',a.fb);if(a.fe)sv('cfg_fe',a.fe);if(a.pl)sv('cfg_pl',a.pl);
  if(a.absem)sv('cfg_absem',a.absem);if(a.abcom)sv('cfg_abcom',a.abcom);if(a.enc)sv('cfg_enc',a.enc);if(a.alt)sv('cfg_alt',a.alt);
  if(cfg.logo){logoURL=cfg.logo;showLogo(cfg.logo);}
  updHeaderLogo();buildTaxas();buildFaixasUI();
}

async function saveConfig(){
  collectCfg();
  try{localStorage.setItem('ck_cfg4',JSON.stringify(cfg));}catch(e){}
  if(useGoogleDrive){setDStatus('info','💾 Salvando...');await saveToDrive(CFG_FILE,cfg,'cfg');setDStatus('ok2','✓ Salvo no Drive — '+new Date().toLocaleTimeString('pt-BR'));}
  showAlert('✓ Configurações salvas!','ok');
  // Atualizar faixas na proposta
  updFaixas();
}
function loadLocal(){
  try{const d=localStorage.getItem('ck_cfg4');if(d){cfg=JSON.parse(d);if(cfg.logo)logoURL=cfg.logo;}else cfg={};}catch(e){cfg={};}
  try{const d=localStorage.getItem('ck_hist4');if(d)historico=JSON.parse(d);else historico=[];}catch(e){historico=[];}
  populateCfg();renderHistorico();setDStatus('warn','Dados locais — faça login com Google para sincronizar');
}
function loadData(){useGoogleDrive?syncDrive():loadLocal();}

function buildTaxas(){
  const g=document.getElementById('taxasGrid');g.innerHTML='';
  const taxas=cfg.taxas||[{n:'Junta Comercial (JUCEG — GO)',v:0},{n:'Prefeitura / Alvará de Funcionamento',v:0},{n:'Certificado Digital e-CNPJ (A1)',v:0},{n:'Cartório / Reconhecimento de firma',v:0}];
  taxas.forEach(t=>addTaxaRowData(t.n,t.v));
}
function addTaxaRow(){addTaxaRowData('',0);}
function addTaxaRowData(n,v){
  const g=document.getElementById('taxasGrid');const d=document.createElement('div');d.className='taxaRow';
  d.style.cssText='display:grid;grid-template-columns:1fr auto auto;gap:7px;align-items:center;padding:7px 10px;background:var(--ow);border-radius:7px;border:1px solid var(--bp2);margin-bottom:5px';
  d.innerHTML=`<input type="text" class="tn" value="${n||''}" placeholder="Ex: Junta Comercial" style="padding:6px 9px;border:1.5px solid var(--lg);border-radius:7px;font-size:12px;outline:none"><div style="display:flex;align-items:center;gap:3px"><span style="font-size:10px;color:var(--b);font-weight:600">R$</span><input type="number" class="tv" value="${v||''}" placeholder="0,00" min="0" step="0.01" style="width:82px;padding:6px 7px;border:1.5px solid var(--lg);border-radius:7px;font-size:12px;text-align:right;outline:none"></div><button onclick="this.parentElement.remove()" style="background:none;border:none;color:var(--gr);cursor:pointer;font-size:15px;padding:0 3px">×</button>`;
  g.appendChild(d);
}

// ===== LOGO =====
function handleLogo(e){const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=(ev)=>{logoURL=ev.target.result;showLogo(logoURL);cfg.logo=logoURL;updHeaderLogo();};r.readAsDataURL(f);}
function showLogo(src){document.getElementById('logoPrev').src=src;document.getElementById('logoPrev').style.display='block';document.getElementById('uPH').style.display='none';document.getElementById('uArea').classList.add('has');document.getElementById('logoPrevH').src=src;document.getElementById('logoPrevH').style.display='block';document.getElementById('logoPrevMon').style.display='none';document.getElementById('rmLogoBtn').style.display='inline-flex';}
function removeLogo(){logoURL=null;cfg.logo=null;document.getElementById('logoPrev').style.display='none';document.getElementById('uPH').style.display='block';document.getElementById('uArea').classList.remove('has');document.getElementById('logoPrevH').style.display='none';document.getElementById('logoPrevMon').style.display='block';document.getElementById('rmLogoBtn').style.display='none';updHeaderLogo();}
function updHeaderLogo(){
  const nome=gv('cfgNome')||cfg.escritorio?.nome||'CK Contabilidade';
  document.getElementById('hNome').textContent=nome;
  const ini=nome.split(' ').slice(0,2).map(w=>w[0]).join('').toUpperCase().substring(0,2);
  if(logoURL){document.getElementById('hLogoWrap').innerHTML=`<img src="${logoURL}" class="hlogoimg">`;document.getElementById('lLogoWrap').innerHTML=`<img src="${logoURL}" class="llogoimg">`;}
  else{document.getElementById('hLogoWrap').innerHTML=`<div class="hmon">${ini}</div>`;document.getElementById('lLogoWrap').innerHTML=`<div class="lmon">${ini}</div>`;}
}

// ===== PROPOSTA =====
function selRegime(btn){
  document.querySelectorAll('.rtab').forEach(b=>b.classList.remove('active'));btn.classList.add('active');
  regime=btn.dataset.regime;faixaSelecionada=null;updFaixas();updTotal();
}

function updFaixas(){
  const mw=document.getElementById('meiWrap'),fw=document.getElementById('faixaWrap');
  if(regime==='mei'){
    mw.style.display='block';fw.style.display='none';
    const faixas=getFaixas();
    const meiVal=faixas.mei?.[0]?.valor||0;
    if(meiVal)sv('vMei',meiVal);
  }else{
    mw.style.display='none';fw.style.display='block';
    const faixas=getFaixas();
    const opcoes=document.getElementById('faixaOpcoes');opcoes.innerHTML='';
    (faixas[regime]||[]).forEach((f,i)=>{
      const btn=document.createElement('div');
      btn.style.cssText='padding:9px 13px;background:var(--ow);border-radius:8px;border:1.5px solid var(--lg);margin-bottom:5px;cursor:pointer;transition:all 0.2s;display:flex;justify-content:space-between;align-items:center;';
      btn.innerHTML=`<div style="font-size:12px;font-weight:500;color:var(--dk)">${f.label||'Faixa '+(i+1)}</div><div style="font-size:13px;font-weight:700;color:var(--b)">${f.valor>0?fmt(f.valor):'A definir'}</div>`;
      btn.onclick=()=>selecionarFaixa(i,btn);
      btn.dataset.idx=i;
      opcoes.appendChild(btn);
    });
    document.getElementById('honorarioSelecionado').style.display='none';
  }
}

function selecionarFaixa(idx,clickedBtn){
  faixaSelecionada=idx;
  document.querySelectorAll('#faixaOpcoes > div').forEach(b=>{b.style.borderColor='var(--lg)';b.style.background='var(--ow)';});
  clickedBtn.style.borderColor='var(--b)';clickedBtn.style.background='var(--bp)';
  const faixas=getFaixas();
  const f=faixas[regime]?.[idx];
  const a=cfg.adicionais||{};
  const grid=document.getElementById('editHonGrid');grid.innerHTML='';
  [{id:'eContab',lbl:'Contabilidade',val:f?.valor||0},{id:'eFB',lbl:'Base folha',val:a.fb||0},{id:'ePL',lbl:'Pró-labore/sócio',val:a.pl||0}].forEach(item=>{
    grid.innerHTML+=`<div class="fgroup"><label>${item.lbl}</label><input type="number" id="${item.id}" value="${item.val||''}" placeholder="0,00" min="0" step="0.01" oninput="syncEdits()"></div>`;
  });
  document.getElementById('honorarioSelecionado').style.display='block';
  syncEdits();updTotal();
}

function syncEdits(){sv('vFolhaBase',parseFloat(document.getElementById('eFB')?.value)||0);sv('vProlabore',parseFloat(document.getElementById('ePL')?.value)||0);updTotal();}

function togExtra(t){
  extras[t]=!extras[t];
  const n=t.charAt(0).toUpperCase()+t.slice(1);
  document.getElementById('tog'+n).classList.toggle('on',extras[t]);
  document.getElementById('sub'+n).style.display=extras[t]?'block':'none';
  if(extras[t]){
    const a=cfg.adicionais||{};
    if(t==='abertura'){sv('vAbertura',a.absem||'');calcDesc('Abertura');renderTaxasAbertura();}
    if(t==='encerramento'){sv('vEnc',a.enc||'');calcDesc('Enc');}
    if(t==='alteracao'){sv('vAlt',a.alt||'');calcDesc('Alt');}
    if(t==='folha'){sv('vFolhaBase',a.fb||'');sv('vFolhaExtra',a.fe||'');}
    if(t==='prolabore'){sv('vProlabore',a.pl||'');}
  }
  updTotal();
}

function renderTaxasAbertura(){
  const list=document.getElementById('taxasAberturaList');
  const taxas=(cfg.taxas||[]).filter(t=>t.v>0);
  if(!taxas.length){list.innerHTML='<div style="font-size:10px;color:var(--gr)">Nenhuma taxa configurada. Adicione em ⚙️ Config.</div>';return;}
  list.innerHTML=taxas.map(t=>`<div style="display:flex;justify-content:space-between;padding:4px 0;border-bottom:1px solid var(--bp2);font-size:11px"><span>${t.n}</span><span style="font-weight:600;color:var(--b)">${fmt(t.v)}</span></div>`).join('');
}

function calcDesc(t){
  const orig=parseFloat(document.getElementById('v'+t)?.value)||0;
  const desc=parseFloat(document.getElementById('v'+t+'Desc')?.value)||0;
  const el=document.getElementById('v'+t+'Final');if(el)el.value=fmt(Math.max(0,orig-desc));
  updTotal();
}

function calcTotais(){
  const a=cfg.adicionais||{};let total=0;const lines=[];
  if(regime==='mei'){const v2=parseFloat(gv('vMei'))||0;if(v2>0){total+=v2;lines.push({d:'Honorário Mensal MEI',v:v2});}}
  else{const cv=parseFloat(document.getElementById('eContab')?.value)||0;if(faixaSelecionada!==null&&cv>=0){total+=cv;lines.push({d:'Honorário Contábil',v:cv});}}
  if(extras.folha){const nf=parseInt(gv('nFunc'))||0;const base=parseFloat(gv('vFolhaBase'))||a.fb||0;const ex=parseFloat(gv('vFolhaExtra'))||a.fe||0;const tot=base+ex*Math.max(0,nf-5);total+=tot;lines.push({d:`Folha (${nf} func.)`,v:tot});}
  if(extras.prolabore){const ns=parseInt(gv('nSocios'))||1;const pv=(parseFloat(gv('vProlabore'))||a.pl||0)*ns;total+=pv;lines.push({d:`Pró-labore (${ns} sócio${ns>1?'s':''})`,v:pv});}
  if(extras.abertura){const v2=Math.max(0,(parseFloat(gv('vAbertura'))||0)-(parseFloat(gv('vAberturaDesc'))||0));total+=v2;lines.push({d:'Abertura de Empresa',v:v2});}
  if(extras.encerramento){const v2=Math.max(0,(parseFloat(gv('vEnc'))||0)-(parseFloat(gv('vEncDesc'))||0));total+=v2;lines.push({d:'Encerramento de Empresa',v:v2});}
  if(extras.alteracao){const v2=Math.max(0,(parseFloat(gv('vAlt'))||0)-(parseFloat(gv('vAltDesc'))||0));total+=v2;lines.push({d:'Alteração Contratual',v:v2});}
  return{total,lines};
}
function updTotal(){const{total}=calcTotais();document.getElementById('totalVal').textContent=total>0?fmt(total):'R$ —';}

function getFaixaLabel(){
  if(regime==='mei')return getFaixas().mei?.[0]?.label||'MEI';
  const f=getFaixas()[regime]?.[faixaSelecionada];return f?.label||'—';
}

function gerarProposta(){
  if(regime!=='mei'&&faixaSelecionada===null){alert('Selecione uma faixa de faturamento.');return;}
  if(!gv('cNome')){alert('Informe o nome do cliente.');return;}
  const e=cfg.escritorio||{};const{total,lines}=calcTotais();
  const today=new Date().toLocaleDateString('pt-BR');
  const valid=new Date(Date.now()+30*24*60*60*1000).toLocaleDateString('pt-BR');
  const taxas=(cfg.taxas||[]).filter(t=>t.v>0&&extras.abertura);
  const obs=gv('propObs');const logoH=logoURL?`<img src="${logoURL}" class="plogoimg">`:'';
  const descontos=[];
  if(extras.abertura&&parseFloat(gv('vAberturaDesc'))>0)descontos.push({d:'↳ Desconto Abertura',v:-parseFloat(gv('vAberturaDesc'))});
  if(extras.encerramento&&parseFloat(gv('vEncDesc'))>0)descontos.push({d:'↳ Desconto Encerramento',v:-parseFloat(gv('vEncDesc'))});
  if(extras.alteracao&&parseFloat(gv('vAltDesc'))>0)descontos.push({d:'↳ Desconto Alteração',v:-parseFloat(gv('vAltDesc'))});
  const taxasHtml=taxas.length?`<div class="psec"><div class="psectitle">Taxas Repassadas ao Cliente</div><table class="ptbl"><thead><tr><th>Taxa</th><th style="text-align:right">Valor</th></tr></thead><tbody>${taxas.map(t=>`<tr><td>${t.n}</td><td class="val">${fmt(t.v)}</td></tr>`).join('')}<tr class="ttr"><td>Total taxas</td><td class="val">${fmt(taxas.reduce((a,b)=>a+b.v,0))}</td></tr></tbody></table></div>`:'';
  const svcsExtra=[extras.folha?`<li>Folha de Pagamento / RH (${gv('nFunc')||0} func.)</li>`:'',extras.prolabore?`<li>Pró-labore (${gv('nSocios')||2} sócio(s))</li>`:'',extras.abertura?'<li>Abertura de Empresa</li>':'',extras.encerramento?'<li>Encerramento de Empresa</li>':'',extras.alteracao?'<li>Alteração Contratual</li>':''].join('');

  document.getElementById('propPreview').innerHTML=`
    <div class="ph"><div class="plw">${logoH}<div><div class="plogo">${e.nome||'CK Contabilidade'}</div><div class="plogosub">Assessoria Contábil</div></div></div><div class="pcontact">${[e.telefone,e.email,e.site,e.cidade].filter(Boolean).join('<br>')}</div></div>
    <div class="pbanner"><h2>PROPOSTA COMERCIAL</h2><p>${RL[regime]} · ${getFaixaLabel()}</p></div>
    <div class="psec"><div class="psectitle">Dados do Cliente</div><div class="cgrid">
      <div class="cfield"><strong>Razão Social</strong><span>${gv('cNome')||'—'}</span></div>
      <div class="cfield"><strong>CNPJ / CPF</strong><span>${gv('cCNPJ')||'—'}</span></div>
      <div class="cfield"><strong>Ramo de Atividade</strong><span>${gv('cRamo')||'—'}</span></div>
      <div class="cfield"><strong>Cidade</strong><span>${gv('cCidade')||'—'}</span></div>
      <div class="cfield"><strong>Responsável</strong><span>${gv('cResp')||'—'}</span></div>
      <div class="cfield"><strong>Telefone</strong><span>${gv('cTel')||'—'}</span></div>
      <div class="cfield"><strong>Data</strong><span>${today}</span></div>
      <div class="cfield"><strong>Validade</strong><span>${valid}</span></div>
    </div></div>
    <div class="psec"><div class="psectitle">Serviços Incluídos</div><ul class="psvcs">${(SVCS[regime]||[]).map(s=>`<li>${s}</li>`).join('')}${svcsExtra}</ul></div>
    <div class="psec"><div class="psectitle">Honorários</div><table class="ptbl"><thead><tr><th>Descrição</th><th style="text-align:right">Valor</th></tr></thead><tbody>${lines.map(l=>`<tr><td>${l.d}</td><td class="val">${fmt(l.v)}</td></tr>`).join('')}${descontos.map(d=>`<tr><td style="color:#2E7D32;font-size:10px">${d.d}</td><td style="color:#2E7D32;text-align:right;font-size:10px">${fmt(d.v)}</td></tr>`).join('')}<tr class="ttr"><td><strong>TOTAL</strong></td><td class="val">${fmt(total)}</td></tr></tbody></table></div>
    ${taxasHtml}
    <div class="psec"><div class="psectitle">Condições Gerais</div><ul class="psvcs"><li>Contrato com fidelidade mínima de 12 meses</li><li>Reajuste anual pelo INPC/IPCA</li><li>Vencimento: dia 10 de cada mês</li><li>Formas de pagamento: PIX, boleto ou débito automático</li><li>Proposta válida até: ${valid}</li></ul></div>
    ${obs?`<div class="psec"><div class="psectitle">Observações</div><div class="pobs">${obs}</div></div>`:''}
    <div class="sigrow"><div class="sigblk">Cliente<br><small>${gv('cNome')||'_______________________'}</small><br><small>Data: ___/___/______</small></div><div class="sigblk">${e.nome||'CK Contabilidade'}<br><small>${e.crc||''}</small><br><small>Data: ___/___/______</small></div></div>
    <div class="pfooter"><div class="pfooter-l">${e.nome||'CK Contabilidade'} — Assessoria Contábil</div><div class="pfooter-r">${[e.cidade,e.site].filter(Boolean).join(' | ')}</div></div>`;
  document.getElementById('prevWrap').style.display='block';
  setTimeout(()=>document.getElementById('prevWrap').scrollIntoView({behavior:'smooth',block:'start'}),100);
}

// ===== HISTÓRICO =====
async function salvarHistorico(){
  if(!gv('cNome')){alert('Gere uma proposta primeiro.');return;}
  const{total,lines}=calcTotais();
  const entrada={id:'p'+Date.now(),data:new Date().toLocaleDateString('pt-BR'),dataISO:new Date().toISOString(),
    cliente:{nome:gv('cNome'),cnpj:gv('cCNPJ'),ramo:gv('cRamo'),cidade:gv('cCidade'),responsavel:gv('cResp'),telefone:gv('cTel'),email:gv('cEmail')},
    regime,faixaIdx:faixaSelecionada,faixaLabel:getFaixaLabel(),
    extras:{...extras},
    valores:{nFunc:gv('nFunc'),nSocios:gv('nSocios'),vFolhaBase:gv('vFolhaBase'),vFolhaExtra:gv('vFolhaExtra'),vProlabore:gv('vProlabore'),vAbertura:gv('vAbertura'),vAberturaDesc:gv('vAberturaDesc'),vEnc:gv('vEnc'),vEncDesc:gv('vEncDesc'),vAlt:gv('vAlt'),vAltDesc:gv('vAltDesc'),vMei:gv('vMei'),eContab:document.getElementById('eContab')?.value||''},
    obs:gv('propObs'),total,lines};
  historico.unshift(entrada);
  try{localStorage.setItem('ck_hist4',JSON.stringify(historico));}catch(e){}
  if(useGoogleDrive)await saveToDrive(HIST_FILE,historico,'hist');
  showAlert('✓ Proposta salva no histórico!','ok');renderHistorico();
}

function renderHistorico(){
  const container=document.getElementById('histList');if(!container)return;
  const busca=(document.getElementById('histSearch')?.value||'').toLowerCase();
  const filtrado=historico.filter(p=>!busca||p.cliente.nome.toLowerCase().includes(busca));
  if(!filtrado.length){container.innerHTML=`<div class="hist-empty"><div style="font-size:36px;margin-bottom:10px">📋</div><div style="font-size:14px;font-weight:600;color:var(--bd);margin-bottom:6px">${busca?'Nenhum resultado':'Nenhuma proposta salva'}</div><div style="font-size:12px">${busca?'Tente outro nome':'Gere uma proposta e clique em "Salvar no Histórico"'}</div></div>`;return;}
  container.innerHTML=filtrado.map(p=>`<div class="hist-item">
    <div class="hist-info">
      <div class="hist-cliente">${p.cliente.nome}</div>
      <div class="hist-regime">${RL[p.regime]||p.regime} · ${p.faixaLabel||''}</div>
      <div class="hist-meta"><span class="hist-badge">📅 ${p.data}</span>${p.cliente.cidade?`<span class="hist-badge">${p.cliente.cidade}</span>`:''}${p.extras.abertura?'<span class="hist-badge">Abertura</span>':''}${p.extras.encerramento?'<span class="hist-badge">Encerramento</span>':''}${p.extras.alteracao?'<span class="hist-badge">Alteração</span>':''}</div>
    </div>
    <div style="text-align:right;flex-shrink:0"><div class="hist-total">${fmt(p.total)}</div><div style="font-size:10px;color:var(--gr)">${p.lines?.length||0} serviço(s)</div></div>
    <div class="hist-actions">
      <button class="btn btn-p btn-sm" onclick="reabrirProposta('${p.id}')">✏️ Abrir</button>
      <button class="btn btn-red btn-sm" onclick="confirmarDel('${p.id}')">🗑️</button>
    </div>
  </div>`).join('');
}

function reabrirProposta(id){
  const p=historico.find(x=>x.id===id);if(!p)return;
  sv('cNome',p.cliente.nome);sv('cCNPJ',p.cliente.cnpj);sv('cRamo',p.cliente.ramo);sv('cCidade',p.cliente.cidade);sv('cResp',p.cliente.responsavel);sv('cTel',p.cliente.telefone);sv('cEmail',p.cliente.email);sv('propObs',p.obs);
  regime=p.regime;
  document.querySelectorAll('.rtab').forEach(b=>b.classList.toggle('active',b.dataset.regime===regime));
  updFaixas();
  if(regime!=='mei'&&p.faixaIdx!==null){
    setTimeout(()=>{const btns=document.querySelectorAll('#faixaOpcoes > div');if(btns[p.faixaIdx])btns[p.faixaIdx].click();},100);
  }
  const v2=p.valores||{};sv('vMei',v2.vMei);
  Object.keys(extras).forEach(t=>{extras[t]=p.extras[t]||false;});
  ['Folha','Prolabore','Abertura','Encerramento','Alteracao'].forEach(t=>{const k=t.toLowerCase();document.getElementById('tog'+t).classList.toggle('on',extras[k]);document.getElementById('sub'+t).style.display=extras[k]?'block':'none';});
  sv('nFunc',v2.nFunc);sv('nSocios',v2.nSocios);sv('vFolhaBase',v2.vFolhaBase);sv('vFolhaExtra',v2.vFolhaExtra);sv('vProlabore',v2.vProlabore);
  sv('vAbertura',v2.vAbertura);sv('vAberturaDesc',v2.vAberturaDesc);sv('vEnc',v2.vEnc);sv('vEncDesc',v2.vEncDesc);sv('vAlt',v2.vAlt);sv('vAltDesc',v2.vAltDesc);
  calcDesc('Abertura');calcDesc('Enc');calcDesc('Alt');
  if(extras.abertura)renderTaxasAbertura();
  updTotal();
  showScreen('nova',document.querySelector('.nbtn'));
  setTimeout(()=>gerarProposta(),400);
}

function confirmarDel(id){document.getElementById('confirmDelBtn').onclick=()=>{deletar(id);closeModal('mConfirmDel');};openModal('mConfirmDel');}
async function deletar(id){historico=historico.filter(x=>x.id!==id);try{localStorage.setItem('ck_hist4',JSON.stringify(historico));}catch(e){}if(useGoogleDrive)await saveToDrive(HIST_FILE,historico,'hist');renderHistorico();}

// ===== PDF =====
function downloadPDF(){
  const{jsPDF}=window.jspdf;const doc=new jsPDF({orientation:'portrait',unit:'mm',format:'a4'});
  const e=cfg.escritorio||{};const{total,lines}=calcTotais();
  const BR=[107,31,31],BRP=[245,238,238],BRPP=[237,224,224],DK=[26,15,15],GR=[122,106,106],WH=[255,255,255];
  const W=210,M=14,CW=W-2*M;let y=14;
  const rect=(x,yr,w,h,c)=>{doc.setFillColor(...c);doc.rect(x,yr,w,h,'F');};
  const ln=(x1,y1,x2,y2,c,lw=0.3)=>{doc.setDrawColor(...c);doc.setLineWidth(lw);doc.line(x1,y1,x2,y2);};
  const txt=(t,x,yr,sz,c,align='left',bold=false)=>{doc.setFontSize(sz);doc.setTextColor(...c);doc.setFont('helvetica',bold?'bold':'normal');doc.text(String(t||''),x,yr,{align});};
  rect(M,y-3,CW,20,BRP);rect(M,y-3,3,20,BR);
  let txOff=M+6;if(logoURL){try{doc.addImage(logoURL,'PNG',M+5,y-1,26,13);txOff=M+34;}catch(er){}}
  txt(e.nome||'CK Contabilidade',txOff,y+5,13,BR,'left',true);txt('ASSESSORIA CONTÁBIL',txOff,y+10,7,GR);
  txt([e.telefone,e.email,e.cidade].filter(Boolean).join('  |  '),M+CW,y+5,7,GR,'right');if(e.site)txt(e.site,M+CW,y+10,7,GR,'right');
  y+=24;ln(M,y,M+CW,y,BR,0.7);y+=5;
  rect(M,y,CW,13,BR);txt('PROPOSTA COMERCIAL',M+CW/2,y+5.5,12,WH,'center',true);txt(RL[regime]+' · '+getFaixaLabel(),M+CW/2,y+10,7,[232,212,168],'center');y+=17;
  const sec=(t)=>{rect(M,y,CW,7,BRP);rect(M,y,3,7,BR);txt(t.toUpperCase(),M+6,y+5,7,BR,'left',true);y+=11;};
  sec('Dados do Cliente');
  const flds=[['Razão Social',gv('cNome')],['CNPJ/CPF',gv('cCNPJ')],['Ramo',gv('cRamo')],['Cidade',gv('cCidade')],['Responsável',gv('cResp')],['Data',new Date().toLocaleDateString('pt-BR')]];
  for(let i=0;i<flds.length;i+=2){const[l1,v1]=flds[i];const pp=flds[i+1];txt(l1+':',M,y+4,7,BR,'left',true);txt(v1||'—',M+22,y+4,7,DK);if(pp){txt(pp[0]+':',M+CW/2,y+4,7,BR,'left',true);txt(pp[1]||'—',M+CW/2+22,y+4,7,DK);}y+=7;}
  y+=3;sec('Serviços Incluídos');
  const svcs2=[...SVCS[regime]||[]];if(extras.folha)svcs2.push(`Folha (${gv('nFunc')||0} func.)`);if(extras.prolabore)svcs2.push(`Pró-labore (${gv('nSocios')||2} sócios)`);if(extras.abertura)svcs2.push('Abertura de Empresa');if(extras.encerramento)svcs2.push('Encerramento de Empresa');if(extras.alteracao)svcs2.push('Alteração Contratual');
  svcs2.forEach(s=>{doc.setFillColor(...BR);doc.circle(M+2,y+2.5,0.7,'F');txt(s,M+6,y+4,7,DK);y+=6;});y+=3;
  sec('Honorários');const TH=7;
  rect(M,y,CW,TH,BR);txt('Descrição',M+3,y+5,7,WH,'left',true);txt('Valor',M+CW-3,y+5,7,WH,'right',true);y+=TH;
  lines.forEach((r2,i)=>{if(i%2===0)rect(M,y,CW,TH,[248,245,245]);ln(M,y,M+CW,y,[210,190,190]);txt(r2.d,M+3,y+5,7,DK);txt(fmt(r2.v),M+CW-3,y+5,7,DK,'right');y+=TH;});
  rect(M,y,CW,TH+1,BRPP);ln(M,y,M+CW,y,BR,0.5);txt('TOTAL',M+3,y+5.5,8,BR,'left',true);txt(fmt(total),M+CW-3,y+5.5,9,BR,'right',true);y+=TH+5;
  const obs=gv('propObs');if(obs){sec('Observações');doc.splitTextToSize(obs,CW-8).forEach(l=>{txt(l,M+3,y+4,7,DK);y+=5.5;});y+=3;}
  sec('Condições Gerais');['Fidelidade mínima: 12 meses','Reajuste anual INPC/IPCA','Vencimento: dia 10','PIX, boleto ou débito automático'].forEach(c=>{doc.setFillColor(...BR);doc.circle(M+2,y+2.5,0.7,'F');txt(c,M+6,y+4,7,DK);y+=6;});y+=7;
  const sy=Math.min(y+5,244);ln(M,sy,M+CW/2-5,sy,BR,0.5);ln(M+CW/2+5,sy,M+CW,sy,BR,0.5);txt('Cliente',M+CW/4,sy+4,7,GR,'center');txt(e.nome||'CK Contabilidade',M+CW*3/4,sy+4,7,GR,'center');
  ln(M,284,M+CW,284,BR,0.5);txt((e.nome||'CK Contabilidade')+' — Assessoria Contábil',M,288,7,BR,'left',true);txt([e.cidade,e.site].filter(Boolean).join(' | '),M+CW,288,7,GR,'right');
  doc.save(`Proposta_CK_${(gv('cNome')||'Cliente').replace(/\s+/g,'_')}.pdf`);
}

// ===== WHATSAPP =====
function shareWA(){
  const e=cfg.escritorio||{};const{total}=calcTotais();const nome=gv('cNome')||'Cliente';
  const msg=`Olá, ${nome.split(' ')[0]}! 👋\n\nSegue nossa proposta:\n\n🏛️ *Regime:* ${RL[regime]}\n📊 *Faixa:* ${getFaixaLabel()}\n📋 *Serviços:*\n${(SVCS[regime]||[]).slice(0,3).map(s=>`• ${s}`).join('\n')}\n\n💰 *Total: ${fmt(total)}*\n\n📅 Válida por 30 dias.\n\n_${e.nome||'CK Contabilidade'}_\n${[e.telefone,e.email].filter(Boolean).join(' | ')}`;
  window.open('https://wa.me/?text='+encodeURIComponent(msg),'_blank');
}

// ===== SIMULADOR =====
function selAnexo(btn){document.querySelectorAll('#atabs .atab').forEach(b=>b.classList.remove('active'));btn.classList.add('active');curAnexo=parseInt(btn.dataset.a);updAnexoInfo();calcSim();}
function updAnexoInfo(){const el=document.getElementById('anexoInfo');if(el&&SIMTAB[curAnexo])el.textContent='Atividades: '+SIMTAB[curAnexo].nome;}
function calcSim(){
  const fat12=parseFloat(document.getElementById('sim12')?.value)||0;const fatMes=parseFloat(document.getElementById('simMes')?.value)||0;
  if(!fat12||!fatMes){document.getElementById('simRes').style.display='none';return;}
  const r=getDAS(fat12,fatMes,curAnexo);if(!r)return;
  document.getElementById('sDAS').textContent=fmt(r.das);document.getElementById('sAliqEf').textContent=r.ef.toFixed(2)+'%';
  document.getElementById('sFaixa').textContent='Faixa '+r.fi;document.getElementById('sAliqNom').textContent=r.an+'%';document.getElementById('sPD').textContent=fmt(r.pd);
  document.getElementById('simRes').style.display='block';
}
function getDAS(fat12,fatMes,a){
  const tab=SIMTAB[a];if(!tab)return null;
  let fi=tab.f.length-1;for(let i=0;i<tab.f.length;i++){if(fat12<=tab.f[i].a){fi=i;break;}}
  const f=tab.f[fi];const ef=((fat12*f.al/100)-f.pd)/fat12*100;
  return{das:fatMes*ef/100,ef,an:f.al,pd:f.pd,fi:fi+1};
}
function buildSimModal(){
  const tabs=document.getElementById('mAtabs');if(!tabs)return;tabs.innerHTML='';
  for(let i=1;i<=5;i++){const btn=document.createElement('button');btn.className='atab'+(i===1?' active':'');btn.dataset.a=i;btn.textContent=`Anexo ${['I','II','III','IV','V'][i-1]}`;btn.onclick=function(){document.querySelectorAll('#mAtabs .atab').forEach(b=>b.classList.remove('active'));this.classList.add('active');curAnexo=parseInt(this.dataset.a);calcSimModal();};tabs.appendChild(btn);}
}
function calcSimModal(){
  const fat12=parseFloat(document.getElementById('mSim12')?.value)||0;const fatMes=parseFloat(document.getElementById('mSimMes')?.value)||0;
  const el=document.getElementById('mSimRes');if(!el)return;if(!fat12||!fatMes){el.innerHTML='';return;}
  const r=getDAS(fat12,fatMes,curAnexo);if(!r)return;
  el.innerHTML=`<div style="background:var(--b);color:white;border-radius:11px;padding:16px;text-align:center;margin-top:11px"><div style="font-size:11px;opacity:0.75;margin-bottom:4px">DAS estimado do mês</div><div style="font-family:'Cormorant Garamond',serif;font-size:32px;font-weight:600">${fmt(r.das)}</div><div style="font-size:11px;opacity:0.8;margin-top:3px">Alíquota efetiva: ${r.ef.toFixed(2)}% · Faixa ${r.fi} · Nominal: ${r.an}%</div></div><div style="font-size:10px;color:var(--gr);padding:7px;margin-top:7px">* Estimativa. Valores podem variar.</div>`;
}

// ===== CHECKLIST =====
function selCLTipo(t){
  curCL=t;
  const titles={abertura:'Checklist — Abertura',encerramento:'Checklist — Encerramento',alteracao:'Checklist — Alteração',mei:'Checklist — MEI'};
  const mt=document.getElementById('mCLTitle');if(mt)mt.textContent=titles[t]||'Checklist';
  const mc=document.getElementById('mCLItems');
  if(mc){const items=CHECKLISTS[t]||[];mc.innerHTML=items.map(item=>`<div style="padding:7px 10px;border-bottom:1px solid var(--bp);font-size:12px;display:flex;gap:7px"><span style="color:var(--b);font-size:8px;margin-top:4px">◆</span><div><strong>${item.t}</strong>${item.s?`<br><span style="font-size:10px;color:var(--gr)">${item.s}</span>`:''}</div></div>`).join('');}
  renderCL();
}
function hilightCL(btn){document.querySelectorAll('#cltabs .cltab').forEach(b=>b.classList.remove('active'));btn.classList.add('active');}
function renderCL(){
  const items=CHECKLISTS[curCL]||[];const state=clState[curCL]=clState[curCL]||{};
  const container=document.getElementById('clItems');if(!container)return;container.innerHTML='';
  items.forEach((item,i)=>{const checked=state[i]||false;const div=document.createElement('div');div.className='clitem'+(checked?' checked':'');div.onclick=()=>{state[i]=!state[i];renderCL();};div.innerHTML=`<div class="cbox">${checked?'✓':''}</div><div><div class="clitxt">${item.t}</div>${item.s?`<div class="clisub">${item.s}</div>`:''}</div>`;container.appendChild(div);});
  const done=Object.values(state).filter(Boolean).length;const pct=items.length?Math.round(done/items.length*100):0;
  document.getElementById('clProg').style.width=pct+'%';document.getElementById('clProgTxt').textContent=`${done} / ${items.length}`;
}
function resetCL(){clState[curCL]={};renderCL();}
function printCL(){
  const items=CHECKLISTS[curCL]||[];const state=clState[curCL]||{};const e=cfg.escritorio||{};
  const nomes={abertura:'Abertura de Empresa',encerramento:'Encerramento',alteracao:'Alteração Contratual',mei:'MEI'};
  const html=`<html><head><title>Checklist</title><style>body{font-family:Arial,sans-serif;padding:26px;color:#1A0F0F}.hdr{display:flex;justify-content:space-between;border-bottom:3px solid #6B1F1F;padding-bottom:8px;margin-bottom:16px}.htl{font-size:18px;font-weight:bold;color:#6B1F1F}h2{font-size:13px;color:#4A1515;margin-bottom:13px}li{margin:6px 0;list-style:none;display:flex;gap:7px;align-items:flex-start}.bx{width:12px;height:12px;border:2px solid #6B1F1F;display:inline-block;flex-shrink:0;margin-top:2px}.ck .bx{background:#6B1F1F}.ft{margin-top:26px;font-size:9px;color:#7A6A6A;border-top:1px solid #EDE0E0;padding-top:7px}</style></head><body><div class="hdr"><div class="htl">${e.nome||'CK Contabilidade'}</div><div style="font-size:10px;color:#7A6A6A">${new Date().toLocaleDateString('pt-BR')}</div></div><h2>Checklist — ${nomes[curCL]}</h2><ul>${items.map((item,i)=>`<li class="${state[i]?'ck':''}"><span class="bx"></span><div><strong>${item.t}</strong>${item.s?`<br><span style="font-size:10px;color:#7A6A6A">${item.s}</span>`:''}</div></li>`).join('')}</ul><div class="ft">${e.nome||'CK Contabilidade'} — ${e.cidade||'Goiânia – GO'}</div></body></html>`;
  const w=window.open('','_blank');w.document.write(html);w.document.close();w.print();
}

// ===== UTILS =====
function showScreen(name,btn){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById('screen-'+name).classList.add('active');
  document.querySelectorAll('.nbtn').forEach(b=>b.classList.remove('active'));
  if(btn)btn.classList.add('active');
  if(name==='config'){populateCfg();buildFaixasUI();}
  if(name==='checklist')renderCL();
  if(name==='simulador')updAnexoInfo();
  if(name==='historico')renderHistorico();
}
function openModal(id){document.getElementById(id).classList.add('open');}
function closeModal(id){document.getElementById(id).classList.remove('open');}
function gv(id){const el=document.getElementById(id);return el?el.value.trim():'';}
function sv(id,val){const el=document.getElementById(id);if(el&&val!=null&&val!==''&&val!==undefined)el.value=val;}
function fmt(val){return new Intl.NumberFormat('pt-BR',{style:'currency',currency:'BRL'}).format(val||0);}
function showAlert(msg,type){const el=document.getElementById('alertBox');if(!el)return;el.textContent=msg;el.className='alert '+type;setTimeout(()=>el.className='alert',4000);}
function setDStatus(cls,msg){const el=document.getElementById('dStatus');if(!el)return;el.className='dstatus '+cls;document.getElementById('dStatusTxt').textContent=msg;}
function limpar(){
  ['cNome','cCNPJ','cRamo','cCidade','cResp','cTel','cEmail','propObs'].forEach(id=>{const el=document.getElementById(id);if(el)el.value='';});
  faixaSelecionada=null;document.getElementById('honorarioSelecionado').style.display='none';
  Object.keys(extras).forEach(k=>extras[k]=false);
  ['Folha','Prolabore','Abertura','Encerramento','Alteracao'].forEach(t=>{const tog=document.getElementById('tog'+t);if(tog)tog.classList.remove('on');const sub=document.getElementById('sub'+t);if(sub)sub.style.display='none';});
  document.getElementById('totalVal').textContent='R$ —';document.getElementById('prevWrap').style.display='none';
  document.querySelectorAll('#faixaOpcoes > div').forEach(b=>{b.style.borderColor='var(--lg)';b.style.background='var(--ow)';});
}
window.addEventListener('load',()=>{setTimeout(updAnexoInfo,400);});
</script>
</body>
</html>
