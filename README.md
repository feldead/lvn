[last_asylum_guide_fr_v2_complet.html](https://github.com/user-attachments/files/27187762/last_asylum_guide_fr_v2_complet.html)
# lvn
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#0a0e0d;--surf:#111a16;--card:#162019;--brd:#1f3028;
  --grn:#1D9E75;--grn-l:#5DCAA5;--grn-d:#0F6E56;--grn-dim:#085041;
  --amb:#EF9F27;--amb-d:#BA7517;--red:#E24B4A;--red-d:#A32D2D;
  --txt:#e8ede9;--mut:#7a9484;--mut2:#4a6458;
}
body{background:var(--bg);color:var(--txt);font-family:var(--font-sans)}
.app{background:var(--bg);min-height:700px}

.topbar{background:var(--surf);border-bottom:1px solid var(--brd);padding:11px 16px;display:flex;align-items:center;gap:11px}
.logo-circle{width:34px;height:34px;border-radius:50%;background:var(--grn-d);display:flex;align-items:center;justify-content:center;font-size:16px;flex-shrink:0}
.logo-t{font-size:14px;font-weight:500;color:var(--txt);letter-spacing:.4px}
.logo-s{font-size:11px;color:var(--mut);margin-top:1px}
.code-alert{margin-left:auto;background:#1a2e22;border:1px solid var(--grn-d);color:var(--grn-l);font-size:11px;padding:4px 10px;border-radius:999px;cursor:pointer;white-space:nowrap}
.code-alert:hover{background:var(--grn-d)}

.nav{display:flex;background:var(--surf);border-bottom:1px solid var(--brd);overflow-x:auto}
.nb{padding:10px 14px;font-size:13px;color:var(--mut);background:none;border:none;border-bottom:2px solid transparent;cursor:pointer;white-space:nowrap;transition:all .15s}
.nb:hover{color:var(--grn-l)}
.nb.on{color:var(--grn-l);border-bottom-color:var(--grn-l)}

.ct{padding:14px}
.sec{display:none}.sec.on{display:block}

.banner{background:var(--surf);border:1px solid var(--brd);border-radius:12px;padding:18px;margin-bottom:12px;display:flex;gap:14px;align-items:center}
.skull{font-size:32px}
.ban-t{font-size:19px;font-weight:500;color:var(--txt);line-height:1.2}
.ban-s{font-size:12px;color:var(--mut);margin-top:3px}
.s4{margin-left:auto;background:#1a2e22;border:1px solid var(--grn-d);color:var(--grn-l);font-size:11px;padding:4px 10px;border-radius:999px;white-space:nowrap}

.sg{display:grid;grid-template-columns:repeat(auto-fit,minmax(110px,1fr));gap:9px;margin-bottom:12px}
.sc{background:var(--surf);border:1px solid var(--brd);border-radius:10px;padding:13px 10px;text-align:center}
.sv{font-size:20px;font-weight:500;color:var(--grn-l)}
.sl{font-size:11px;color:var(--mut);margin-top:2px}

.stl{font-size:11px;font-weight:500;color:var(--mut);text-transform:uppercase;letter-spacing:.7px;margin:14px 0 8px}

.cl{display:flex;flex-direction:column;gap:6px}
.cr{display:flex;align-items:center;gap:9px;background:var(--surf);border:1px solid var(--brd);border-radius:8px;padding:9px 12px;cursor:pointer;transition:all .15s}
.cr:hover{border-color:var(--grn-d)}
.cr.dn{background:#0d1f17;border-color:var(--grn-d)}
.cb{width:17px;height:17px;border-radius:4px;border:1.5px solid var(--brd);flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:10px;color:#fff}
.cr.dn .cb{background:var(--grn-d);border-color:var(--grn-d)}
.cl-t{font-size:13px;color:var(--txt);flex:1}
.cr.dn .cl-t{color:var(--mut)}
.tg{font-size:10px;padding:2px 7px;border-radius:999px;font-weight:500;flex-shrink:0}
.tm{background:#1f1010;color:#f09595;border:1px solid #a32d2d}
.ti{background:#1f1a08;color:#FAC775;border:1px solid #633806}
.to{background:#1a1f1a;color:#7a9484;border:1px solid #1f3028}

.ms-list{display:flex;flex-direction:column;gap:7px}
.ms{display:flex;gap:11px;background:var(--surf);border:1px solid var(--brd);border-radius:10px;padding:13px;cursor:pointer;transition:all .15s}
.ms:hover{border-color:var(--grn-d)}
.ms.dn{background:#0d1f17;border-color:var(--grn-l)}
.mn{width:30px;height:30px;border-radius:50%;flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:500;background:var(--card);color:var(--mut);border:1px solid var(--brd)}
.ms.dn .mn{background:var(--grn-d);color:#fff;border-color:var(--grn-d)}
.mw{font-size:10px;color:var(--grn-d);margin-bottom:2px;font-weight:500}
.ml{font-size:13px;font-weight:500;color:var(--txt)}
.ms.dn .ml{color:var(--grn-l)}
.md{font-size:12px;color:var(--mut);line-height:1.5;margin-top:2px}

.hg{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:9px}
.hc{background:var(--surf);border:1px solid var(--brd);border-radius:10px;padding:13px 10px;text-align:center;cursor:pointer;transition:all .15s}
.hc:hover{border-color:var(--grn-d)}
.hc.featured{border-color:var(--amb-d)}
.hav{width:44px;height:44px;border-radius:50%;margin:0 auto 7px;display:flex;align-items:center;justify-content:center;font-size:18px;border:1px solid var(--brd)}
.hn{font-size:13px;font-weight:500;color:var(--txt)}
.hr{font-size:11px;color:var(--mut);margin-top:1px}
.tp{display:inline-block;margin-top:5px;font-size:10px;padding:2px 9px;border-radius:999px;font-weight:500}
.ts{background:#1f1a08;color:#FAC775;border:1px solid #633806}
.ta{background:#0d1f17;color:#5DCAA5;border:1px solid #0F6E56}
.tb{background:#0d1520;color:#85B7EB;border:1px solid #185FA5}
.tc{background:#1a1f1a;color:#7a9484;border:1px solid #1f3028}

.hero-detail{display:none;background:var(--card);border:1px solid var(--brd);border-radius:10px;padding:14px;margin-top:10px}
.hero-detail.on{display:block}
.hd-name{font-size:15px;font-weight:500;color:var(--grn-l);margin-bottom:8px}
.skill-row{margin-bottom:6px}
.skill-type{font-size:10px;font-weight:500;color:var(--amb-d);text-transform:uppercase;letter-spacing:.5px;margin-bottom:2px}
.skill-desc{font-size:12px;color:var(--mut);line-height:1.5}
.f2p-tip{background:#0d1f17;border:1px solid var(--grn-d);border-radius:7px;padding:8px 10px;margin-top:8px;font-size:12px;color:#7fc4a8;line-height:1.5}
.close-btn{font-size:11px;color:var(--mut);cursor:pointer;float:right;margin-top:-2px}
.close-btn:hover{color:var(--red)}

.syn-card{background:var(--surf);border:1px solid var(--brd);border-radius:10px;padding:13px;margin-bottom:9px}
.syn-title{font-size:13px;font-weight:500;color:var(--grn-l);margin-bottom:6px}
.syn-slots{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:8px}
.slot{background:var(--card);border:1px solid var(--brd);border-radius:6px;padding:4px 10px;font-size:12px;color:var(--txt)}
.slot.main{background:#1a2e22;border-color:var(--grn-d);color:var(--grn-l)}
.syn-why{font-size:12px;color:var(--mut);line-height:1.5}

.pr-list{display:flex;flex-direction:column;gap:6px}
.pr{display:flex;align-items:flex-start;gap:11px;background:var(--surf);border:1px solid var(--brd);border-radius:8px;padding:11px 13px}
.pr-num{font-size:13px;font-weight:500;color:var(--grn-l);width:18px;flex-shrink:0;padding-top:1px}
.pr-body{flex:1}
.pr-t{font-size:13px;color:var(--txt);font-weight:500}
.pr-d{font-size:12px;color:var(--mut);line-height:1.5;margin-top:3px}
.pbar{width:100%;height:4px;background:var(--card);border-radius:2px;margin-top:6px;overflow:hidden}
.pfill{height:100%;background:var(--grn);border-radius:2px}

.code-box{background:var(--card);border:1px solid var(--brd);border-radius:10px;overflow:hidden;margin-bottom:12px}
.code-hd{padding:9px 13px;border-bottom:1px solid var(--brd);display:flex;justify-content:space-between;align-items:center}
.code-ht{font-size:12px;font-weight:500;color:var(--mut)}
.code-badge{font-size:10px;color:var(--grn-l);background:#0d1f17;padding:2px 8px;border-radius:999px;border:1px solid var(--grn-d)}
.code-row{display:flex;align-items:flex-start;gap:10px;padding:10px 13px;border-bottom:1px solid var(--brd)}
.code-row:last-child{border-bottom:none}
.code-val{font-family:var(--font-mono);font-size:13px;color:var(--grn-l);font-weight:500;min-width:100px}
.code-rew{font-size:11px;color:var(--mut);flex:1;line-height:1.5}
.cpbtn{font-size:11px;color:var(--grn-d);cursor:pointer;padding:3px 8px;border:1px solid var(--grn-d);border-radius:4px;white-space:nowrap;flex-shrink:0}
.cpbtn:hover{background:var(--grn-d);color:#fff}

.how-box{background:var(--surf);border:1px solid var(--brd);border-radius:9px;padding:12px 13px;margin-bottom:12px}
.how-step{display:flex;align-items:flex-start;gap:9px;margin-bottom:7px}
.how-step:last-child{margin-bottom:0}
.how-n{width:20px;height:20px;border-radius:50%;background:var(--grn-d);color:#fff;font-size:11px;font-weight:500;display:flex;align-items:center;justify-content:center;flex-shrink:0;margin-top:1px}
.how-t{font-size:13px;color:var(--txt)}

.faq-wrap{display:flex;flex-direction:column;gap:6px}
.faq-i{background:var(--surf);border:1px solid var(--brd);border-radius:8px;overflow:hidden}
.faq-q{padding:11px 13px;font-size:13px;color:var(--txt);cursor:pointer;display:flex;justify-content:space-between;align-items:center}
.faq-q:hover{color:var(--grn-l)}
.fa{font-size:11px;color:var(--mut);transition:transform .2s}
.faq-i.op .fa{transform:rotate(180deg)}
.faq-a{display:none;padding:0 13px 11px;font-size:12px;color:var(--mut);line-height:1.6;border-top:1px solid var(--brd)}
.faq-i.op .faq-a{display:block}

.tip{background:#0d1f17;border:1px solid var(--grn-d);border-radius:9px;padding:11px 13px;margin-top:12px}
.tip-t{font-size:10px;font-weight:500;color:var(--grn-l);text-transform:uppercase;letter-spacing:.6px;margin-bottom:4px}
.tip-d{font-size:12px;color:#7fc4a8;line-height:1.6}

.askbtn{margin-top:12px;display:block;width:100%;background:var(--surf);border:1px solid var(--brd);border-radius:8px;padding:10px 13px;font-size:13px;color:var(--mut);cursor:pointer;text-align:left;transition:all .15s}
.askbtn:hover{border-color:var(--grn-d);color:var(--grn-l)}

.warn{background:#1f1010;border:1px solid #a32d2d;border-radius:8px;padding:10px 13px;margin-bottom:10px;font-size:12px;color:#f09595;line-height:1.5}
</style>

<div class="app">
<h2 style="position:absolute;width:1px;height:1px;overflow:hidden">Guide complet Last Asylum Plague en français — héros, synergies, constructions, codes cadeaux</h2>

<div class="topbar">
  <div class="logo-circle">☠</div>
  <div><div class="logo-t">LAST ASYLUM · GUIDE FR</div><div class="logo-s">Guide F2P complet — Avril 2026</div></div>
  <div class="code-alert" onclick="goSec('codes')">5 codes actifs</div>
</div>

<div class="nav">
  <button class="nb on" onclick="nav(this,'accueil')">Accueil</button>
  <button class="nb" onclick="nav(this,'heroes')">Héros</button>
  <button class="nb" onclick="nav(this,'synergies')">Synergies</button>
  <button class="nb" onclick="nav(this,'batiments')">Bâtiments</button>
  <button class="nb" onclick="nav(this,'codes')">Codes</button>
  <button class="nb" onclick="nav(this,'faq')">FAQ</button>
</div>

<div class="ct">

<!-- ACCUEIL -->
<div id="accueil" class="sec on">
  <div class="banner">
    <div class="skull">☠</div>
    <div><div class="ban-t">Le Manuel du<br>Médecin de la Peste</div><div class="ban-s">Tier lists · Synergies · Bâtiments · Codes F2P gratuits</div></div>
    <div class="s4">Saison 4 · 2026</div>
  </div>
  <div class="sg">
    <div class="sc"><div class="sv">50+</div><div class="sl">Héros</div></div>
    <div class="sc"><div class="sv">5</div><div class="sl">Codes actifs</div></div>
    <div class="sc"><div class="sv">100%</div><div class="sl">Gratuit</div></div>
    <div class="sc"><div class="sv">F2P</div><div class="sl">Optimisé</div></div>
  </div>

  <div class="stl">Checklist quotidienne</div>
  <div class="cl">
    <div class="cr" onclick="chk(this)"><div class="cb"></div><span class="cl-t">Réclamer la récompense de connexion quotidienne</span><span class="tg tm">Obligatoire</span></div>
    <div class="cr" onclick="chk(this)"><div class="cb"></div><span class="cl-t">Lancer files de construction ET de recherche</span><span class="tg tm">Obligatoire</span></div>
    <div class="cr" onclick="chk(this)"><div class="cb"></div><span class="cl-t">Compléter toutes les quêtes quotidiennes</span><span class="tg tm">Obligatoire</span></div>
    <div class="cr" onclick="chk(this)"><div class="cb"></div><span class="cl-t">Collecter herbes et fermes alimentaires</span><span class="tg ti">Important</span></div>
    <div class="cr" onclick="chk(this)"><div class="cb"></div><span class="cl-t">Envoyer héros rassembler ressources sur la carte</span><span class="tg ti">Important</span></div>
    <div class="cr" onclick="chk(this)"><div class="cb"></div><span class="cl-t">Parler aux survivants (? = ressources gratuites)</span><span class="tg ti">Important</span></div>
    <div class="cr" onclick="chk(this)"><div class="cb"></div><span class="cl-t">Ouvrir les piles de ressources dans le Sac (Bag)</span><span class="tg ti">Important</span></div>
    <div class="cr" onclick="chk(this)"><div class="cb"></div><span class="cl-t">Donner à la technologie d'Alliance</span><span class="tg to">Optionnel</span></div>
    <div class="cr" onclick="chk(this)"><div class="cb"></div><span class="cl-t">Vérifier les événements limités en temps</span><span class="tg to">Optionnel</span></div>
  </div>

  <div class="stl">Jalons de progression</div>
  <div class="ms-list">
    <div class="ms" onclick="this.classList.toggle('dn');umn(this)"><div class="mn" data-n="J1">J1</div><div><div class="mw">Jour 1</div><div class="ml">Installation & Alliance</div><div class="md">Terminer le tutoriel, rejoindre une alliance, construire 2 jardins d'herbes.</div></div></div>
    <div class="ms" onclick="this.classList.toggle('dn');umn(this)"><div class="mn" data-n="S1">S1</div><div><div class="mw">Semaine 1</div><div class="ml">Premiers héros</div><div class="md">Débloquer Arthur & Marlena. Focus tank + DPS.</div></div></div>
    <div class="ms" onclick="this.classList.toggle('dn');umn(this)"><div class="mn" data-n="M1">M1</div><div><div class="mw">Mois 1</div><div class="ml">Rush Sanctuaire niv. 10</div><div class="md">Pousser le Sanctuaire niv. 10 — débloque tous les systèmes principaux.</div></div></div>
    <div class="ms" onclick="this.classList.toggle('dn');umn(this)"><div class="mn" data-n="M2">M2</div><div><div class="mw">Mois 2</div><div class="ml">Roi des Rats débloqué (HQ 8)</div><div class="md">Farmer chaque semaine pour les fragments UR. Arthur et Marlena maxés.</div></div></div>
    <div class="ms" onclick="this.classList.toggle('dn');umn(this)"><div class="mn" data-n="EG">EG</div><div><div class="mw">End Game</div><div class="ml">Stellar + Griffith + 5ème slot</div><div class="md">Après les deux UR. Stellar (soin) + Griffith (réduction dégâts). Claire ou Bestar en slot 5.</div></div></div>
  </div>
</div>

<!-- HEROES -->
<div id="heroes" class="sec">
  <div class="stl">Tier S — Priorité absolue</div>
  <div class="hg">
    <div class="hc featured" onclick="tog('d-arthur')">
      <div class="hav" style="background:#1a2e22">⚔</div>
      <div class="hn">Arthur</div><div class="hr">Warrior · Tank [UR]</div>
      <span class="tp ts">Tier S</span>
    </div>
    <div class="hc featured" onclick="tog('d-marlena')">
      <div class="hav" style="background:#1f1020">✦</div>
      <div class="hn">Marlena</div><div class="hr">Warrior · Carry [UR]</div>
      <span class="tp ts">Tier S</span>
    </div>
  </div>
  <div id="d-arthur" class="hero-detail">
    <span class="close-btn" onclick="tog('d-arthur')">✕ Fermer</span>
    <div class="hd-name">Arthur · Warrior Tank [UR]</div>
    <div class="skill-row"><div class="skill-type">Passif</div><div class="skill-desc">Réduit les dégâts subis par TOUS les tanks alliés.</div></div>
    <div class="skill-row"><div class="skill-type">Actif</div><div class="skill-desc">Génère un bouclier basé sur ses PV max.</div></div>
    <div class="skill-row"><div class="skill-type">Ultime — Earthshattering</div><div class="skill-desc">Dégâts AoE + réduit les dégâts subis par les alliés proches pendant plusieurs secondes.</div></div>
    <div class="f2p-tip">Premier héros à maxer absolument. Tout le monde performe mieux derrière un Arthur maxé. Ne divisez pas vos ressources.</div>
  </div>
  <div id="d-marlena" class="hero-detail">
    <span class="close-btn" onclick="tog('d-marlena')">✕ Fermer</span>
    <div class="hd-name">Marlena · Warrior Carry [UR]</div>
    <div class="skill-row"><div class="skill-type">Passif</div><div class="skill-desc">Augmente TOUS ses dégâts énergétiques.</div></div>
    <div class="skill-row"><div class="skill-type">Actif</div><div class="skill-desc">Réduit le temps de recharge de ses compétences (spam d'ultime).</div></div>
    <div class="skill-row"><div class="skill-type">Ultime</div><div class="skill-desc">Vents de lames sur ennemi aléatoire — lourds dégâts énergétiques multi-cibles.</div></div>
    <div class="f2p-tip">Deuxième priorité absolue après Arthur. Meilleure DPS du jeu. Doit toujours être placée derrière un tank.</div>
  </div>

  <div class="stl">Tier A+ — Très solides</div>
  <div class="hg">
    <div class="hc" onclick="tog('d-bella')">
      <div class="hav" style="background:#1a1020">🛡</div>
      <div class="hn">Bella</div><div class="hr">Warrior · Tank [SSR]</div>
      <span class="tp ta">Tier A+</span>
    </div>
    <div class="hc" onclick="tog('d-grenwald')">
      <div class="hav" style="background:#0d1520">🔮</div>
      <div class="hn">Grenwald</div><div class="hr">Warlock · Carry [SSR]</div>
      <span class="tp ta">Tier A+</span>
    </div>
    <div class="hc" onclick="tog('d-griffith')">
      <div class="hav" style="background:#1a2010">🏹</div>
      <div class="hn">Griffith</div><div class="hr">Ranger · Tank [SSR]</div>
      <span class="tp ta">Tier A+</span>
    </div>
  </div>
  <div id="d-bella" class="hero-detail">
    <span class="close-btn" onclick="tog('d-bella')">✕ Fermer</span>
    <div class="hd-name">Bella · Warrior Tank [SSR]</div>
    <div class="skill-row"><div class="skill-type">Passif — Purity & Crimson Prayer</div><div class="skill-desc">Réduit les dégâts des monstres sur les alliés.</div></div>
    <div class="skill-row"><div class="skill-type">Ultime</div><div class="skill-desc">Dégâts AoE massifs + réduit l'ATK des ennemis pendant 5 secondes.</div></div>
    <div class="f2p-tip">Meilleur substitut à Arthur. Si vous n'avez pas encore Arthur, Bella est votre tank principal.</div>
  </div>
  <div id="d-grenwald" class="hero-detail">
    <span class="close-btn" onclick="tog('d-grenwald')">✕ Fermer</span>
    <div class="hd-name">Grenwald · Warlock Carry [SSR]</div>
    <div class="skill-row"><div class="skill-type">Passif — Exorcism Spell</div><div class="skill-desc">Augmente les dégâts de TOUS les héros contre les monstres.</div></div>
    <div class="skill-row"><div class="skill-type">Actif — Cast Spell</div><div class="skill-desc">Dégâts magiques importants sur un ennemi.</div></div>
    <div class="f2p-tip">Remplaçant de Marlena. Glass cannon : doit absolument être protégé par un tank. Passif booste toute l'équipe.</div>
  </div>
  <div id="d-griffith" class="hero-detail">
    <span class="close-btn" onclick="tog('d-griffith')">✕ Fermer</span>
    <div class="hd-name">Griffith · Ranger Tank [SSR]</div>
    <div class="skill-row"><div class="skill-type">Passif — Spirit Snake</div><div class="skill-desc">Réduit les dégâts des monstres subis par les alliés proches.</div></div>
    <div class="skill-row"><div class="skill-type">Actif</div><div class="skill-desc">Dégâts monocible + réduction de dégâts d'équipe.</div></div>
    <div class="f2p-tip">Excellent en PvE. Peut surpasser des tanks classiques contre les boss et les vagues de Rats.</div>
  </div>

  <div class="stl">Tier A — Bons en soutien/flex</div>
  <div class="hg">
    <div class="hc" onclick="tog('d-stellar')"><div class="hav" style="background:#1a1a2e">🌟</div><div class="hn">Stellar</div><div class="hr">Warlock · Support [SSR]</div><span class="tp tb">Tier A</span></div>
    <div class="hc" onclick="tog('d-claire')"><div class="hav" style="background:#1f1a08">⚡</div><div class="hn">Claire</div><div class="hr">Warrior · Carry [SSR]</div><span class="tp tb">Tier A</span></div>
    <div class="hc" onclick="tog('d-bestar')"><div class="hav" style="background:#1a1010">🐱</div><div class="hn">Bestar</div><div class="hr">Ranger · Carry [SSR]</div><span class="tp tb">Tier A</span></div>
    <div class="hc" onclick="tog('d-hastar')"><div class="hav" style="background:#0f1a1f">🌀</div><div class="hn">Hastar</div><div class="hr">Warlock · Tank [SSR]</div><span class="tp tb">Tier A</span></div>
  </div>
  <div id="d-stellar" class="hero-detail">
    <span class="close-btn" onclick="tog('d-stellar')">✕ Fermer</span>
    <div class="hd-name">Stellar · Warlock Support [SSR]</div>
    <div class="skill-row"><div class="skill-type">Passif — Final Starlight</div><div class="skill-desc">À sa mort, soigne l'allié avec le moins de PV. Soin rare dans ce jeu.</div></div>
    <div class="skill-row"><div class="skill-type">Ultime</div><div class="skill-desc">Augmente les dégâts de toute l'équipe contre les monstres.</div></div>
    <div class="f2p-tip">Indispensable en PvE. Maintient vos DPS en vie au moment critique. Placez avec vos carries fragiles.</div>
  </div>
  <div id="d-claire" class="hero-detail">
    <span class="close-btn" onclick="tog('d-claire')">✕ Fermer</span>
    <div class="hd-name">Claire · Warrior Carry [SSR]</div>
    <div class="skill-row"><div class="skill-type">Passif</div><div class="skill-desc">Booste les dégâts des 3 Warriors ayant le plus d'ATK dans l'équipe.</div></div>
    <div class="skill-row"><div class="skill-type">Ultime</div><div class="skill-desc">Multi-frappes rapides sur cible unique — excellent contre les boss.</div></div>
    <div class="f2p-tip">Spécialiste boss. Amplifie aussi Marlena/Grenwald si Warriors. Slot 5 recommandé en Rat Swarm.</div>
  </div>
  <div id="d-bestar" class="hero-detail">
    <span class="close-btn" onclick="tog('d-bestar')">✕ Fermer</span>
    <div class="hd-name">Bestar · Ranger Carry [SSR]</div>
    <div class="skill-row"><div class="skill-type">Passif</div><div class="skill-desc">Augmente ses propres dégâts contre les ennemis saignants.</div></div>
    <div class="skill-row"><div class="skill-type">Actif</div><div class="skill-desc">Applique un effet de saignement aux ennemis.</div></div>
    <div class="skill-row"><div class="skill-type">Ultime — Chats fantômes</div><div class="skill-desc">Dégâts AoE + saignement sur tous les ennemis.</div></div>
    <div class="f2p-tip">Excellente dans les combats prolongés. Ses dégâts montent avec le temps (DoT). Préférez vagues longues.</div>
  </div>
  <div id="d-hastar" class="hero-detail">
    <span class="close-btn" onclick="tog('d-hastar')">✕ Fermer</span>
    <div class="hd-name">Hastar · Warlock Tank [SSR]</div>
    <div class="skill-row"><div class="skill-type">Passif</div><div class="skill-desc">Bouclier défensif quand les PV sont bas.</div></div>
    <div class="skill-row"><div class="skill-type">Ultime</div><div class="skill-desc">Dégâts massifs en ligne avant + effets knock-up et stun.</div></div>
    <div class="f2p-tip">Tank hybride offensif. Utile pour perturber les vagues. Bon flex en territoire.</div>
  </div>

  <div class="stl">Tier B & C — Ne pas prioriser</div>
  <div style="background:var(--surf);border:1px solid var(--brd);border-radius:9px;padding:12px 13px">
    <div style="font-size:12px;color:var(--mut);line-height:1.8">
      <span style="color:var(--txt)">Tier B</span> : Lucius · Ash · Kesso · Sivir · Celia — Situationnels, compétences inférieures aux tiers supérieurs.<br>
      <span style="color:var(--txt)">Tier C</span> : Durant · Robin · William · Kafa (SR) — Placeholders uniquement en tout début de partie. <span style="color:#f09595">N'investissez aucune ressource précieuse.</span>
    </div>
  </div>

  <div class="stl">Ordre d'investissement F2P</div>
  <div class="pr-list">
    <div class="pr"><span class="pr-num">①</span><div class="pr-body"><div class="pr-t">Arthur — étoiles max + compétences max</div><div class="pr-d">Premier et UNIQUE objectif. Ne divisez pas les ressources entre plusieurs héros.</div><div class="pbar"><div class="pfill" style="width:100%"></div></div></div></div>
    <div class="pr"><span class="pr-num">②</span><div class="pr-body"><div class="pr-t">Marlena — même traitement</div><div class="pr-d">Seulement APRÈS Arthur terminé. Duo cœur de toutes les compositions.</div><div class="pbar"><div class="pfill" style="width:85%"></div></div></div></div>
    <div class="pr"><span class="pr-num">③</span><div class="pr-body"><div class="pr-t">Stellar + Griffith</div><div class="pr-d">Après les deux UR. Soin PvE (Stellar) + réduction dégâts monstres (Griffith).</div><div class="pbar"><div class="pfill" style="width:65%"></div></div></div></div>
    <div class="pr"><span class="pr-num">④</span><div class="pr-body"><div class="pr-t">Claire ou Bestar (5ème slot)</div><div class="pr-d">Claire pour boss/monocible. Bestar pour vagues prolongées.</div><div class="pbar"><div class="pfill" style="width:45%"></div></div></div></div>
  </div>
</div>

<!-- SYNERGIES -->
<div id="synergies" class="sec">
  <div class="stl">Composition — Rat Swarm & Roi des Rats</div>
  <div class="syn-card">
    <div class="syn-title">Composition optimale F2P</div>
    <div class="syn-slots">
      <span class="slot main">1 — Arthur</span><span class="slot main">2 — Griffith</span><span class="slot main">3 — Marlena</span><span class="slot main">4 — Stellar</span><span class="slot main">5 — Claire / Bestar</span>
    </div>
    <div class="syn-why">2 tanks + 1 support = survie assez longue pour que tours + DPS fassent leur travail. Le Roi des Rats punit les équipes full-offense sans endurance.</div>
  </div>
  <div class="syn-card">
    <div class="syn-title">Sans Arthur ni Marlena (SSR uniquement)</div>
    <div class="syn-slots">
      <span class="slot">1 — Bella</span><span class="slot">2 — Griffith</span><span class="slot">3 — Grenwald</span><span class="slot">4 — Stellar</span><span class="slot">5 — Claire</span>
    </div>
    <div class="syn-why">Bella remplace Arthur, Grenwald remplace Marlena. Très fonctionnel en SSR uniquement.</div>
  </div>

  <div class="stl">Composition — Reconquête de territoire</div>
  <div class="syn-card">
    <div class="syn-title">Sans tours défensives</div>
    <div class="syn-slots">
      <span class="slot main">1 — Arthur</span><span class="slot main">2 — Marlena</span><span class="slot main">3 — Bestar</span><span class="slot">4 — Griffith</span><span class="slot">5 — Stellar</span>
    </div>
    <div class="syn-why">Bestar en slot 3 : dégâts saignement montent en puissance sur combats longs. Griffith protège avec son aura de réduction des dégâts.</div>
  </div>

  <div class="stl">Synergies clés à retenir</div>
  <div class="pr-list">
    <div class="pr"><span class="pr-num" style="font-size:16px">🛡</span><div class="pr-body"><div class="pr-t">Arthur + Grenwald</div><div class="pr-d">Arthur absorbe tout — Grenwald détruit sans risque. Le passif Grenwald booste tous les alliés contre les monstres.</div></div></div>
    <div class="pr"><span class="pr-num" style="font-size:16px">🌟</span><div class="pr-body"><div class="pr-t">Stellar + carries fragiles</div><div class="pr-d">Quand Stellar meurt, elle soigne l'allié le plus bas en PV. Placez avec DPS fragiles pour les maintenir en vie.</div></div></div>
    <div class="pr"><span class="pr-num" style="font-size:16px">⚡</span><div class="pr-body"><div class="pr-t">Claire + Warriors ATK</div><div class="pr-d">Passif Claire booste les 3 Warriors les plus forts en ATK. Avec Arthur + Marlena = amplification totale.</div></div></div>
    <div class="pr"><span class="pr-num" style="font-size:16px">🐱</span><div class="pr-body"><div class="pr-t">Bestar auto-synergie</div><div class="pr-d">Son actif applique le saignement, son passif booste ses dégâts contre cibles saignantes. Plus le combat dure = plus de dégâts.</div></div></div>
  </div>
  <button class="askbtn" onclick="sendPrompt('Quelle est la meilleure stratégie pour battre le Roi des Rats dans Last Asylum Plague avec une équipe F2P ?')">Stratégie complète Roi des Rats ↗</button>
</div>

<!-- BATIMENTS -->
<div id="batiments" class="sec">
  <div class="stl">Ordre de priorité des constructions</div>
  <div class="pr-list">
    <div class="pr"><span class="pr-num">1</span><div class="pr-body"><div class="pr-t">Jardin d'herbes — Priorité maximale</div><div class="pr-d">La médecine est le goulot d'étranglement n°1. Améliorez jusqu'à ce que les médicaments dépassent constamment la demande des patients.</div><div class="pbar"><div class="pfill" style="width:100%"></div></div></div></div>
    <div class="pr"><span class="pr-num">2</span><div class="pr-body"><div class="pr-t">Ferme + Lumberyard</div><div class="pr-d">Grain = nourriture + entraînement des troupes. Bois = matériau de construction principal. Au niveau max autorisé par le Sanctuaire.</div><div class="pbar"><div class="pfill" style="width:90%"></div></div></div></div>
    <div class="pr"><span class="pr-num">3</span><div class="pr-body"><div class="pr-t">Entrepôts (Stockage)</div><div class="pr-d">Calcul : production horaire × heures hors ligne (ex. 8h de nuit). L'entrepôt doit dépasser ce total. Ressources à cap = production gaspillée.</div><div class="pbar"><div class="pfill" style="width:80%"></div></div></div></div>
    <div class="pr"><span class="pr-num">4</span><div class="pr-body"><div class="pr-t">Niveau du Sanctuaire</div><div class="pr-d">Utilisez vos speedups ICI uniquement. N'avancez que si la production supporte le prochain palier.</div><div class="pbar"><div class="pfill" style="width:70%"></div></div></div></div>
    <div class="pr"><span class="pr-num">5</span><div class="pr-body"><div class="pr-t">Capacité des Salles (Hôpital)</div><div class="pr-d">Plus de patients traités = plus de récompenses. À améliorer après stabilisation de l'économie.</div><div class="pbar"><div class="pfill" style="width:55%"></div></div></div></div>
    <div class="pr"><span class="pr-num">6</span><div class="pr-body"><div class="pr-t">Tours défensives (points d'étranglement)</div><div class="pr-d">Concentrez sur 2-3 points étroits uniquement. Tours fortes et concentrées > couverture faible partout.</div><div class="pbar"><div class="pfill" style="width:40%"></div></div></div></div>
    <div class="pr"><span class="pr-num">7</span><div class="pr-body"><div class="pr-t">Recherche (en continu)</div><div class="pr-d">Lancez tôt, maintenez toujours en cours. Bonus permanents qui s'accumulent. Ne pas prioriser avant production + stockage.</div><div class="pbar"><div class="pfill" style="width:30%"></div></div></div></div>
    <div class="pr"><span class="pr-num">8</span><div class="pr-body"><div class="pr-t">Bâtiments secondaires</div><div class="pr-d">En dernier. Améliorez pendant les temps morts avec les ressources excédentaires.</div><div class="pbar"><div class="pfill" style="width:15%"></div></div></div></div>
  </div>

  <div class="stl">Règles F2P — Diamants & Speedups</div>
  <div style="display:flex;flex-direction:column;gap:7px">
    <div class="pr"><span class="pr-num" style="font-size:16px">💎</span><div class="pr-body"><div class="pr-t">Diamants</div><div class="pr-d">Ne jamais dépenser sur des complétions instantanées (même 10-15 diamants). Gardez pour les invocations de héros et urgences.</div></div></div>
    <div class="pr"><span class="pr-num" style="font-size:16px">⏩</span><div class="pr-body"><div class="pr-t">Speedups</div><div class="pr-d">Uniquement pour le Sanctuaire. Le gain de débloquer un nouveau palier est bien supérieur à accélérer un bâtiment ordinaire.</div></div></div>
    <div class="pr"><span class="pr-num" style="font-size:16px">👑</span><div class="pr-body"><div class="pr-t">VIP</div><div class="pr-d">Connectez-vous chaque jour pour des points VIP gratuits. Les Level 6/8 apportent des bonus permanents de production très rentables.</div></div></div>
  </div>
  <button class="askbtn" onclick="sendPrompt('Comment optimiser ma production de ressources dans Last Asylum Plague en F2P ?')">Optimiser la production de ressources ↗</button>
</div>

<!-- CODES -->
<div id="codes" class="sec">
  <div class="warn">Les codes expirent rapidement et sont à usage unique. Sensibles à la casse — copiez exactement tel qu'affiché.</div>

  <div class="code-box">
    <div class="code-hd"><span class="code-ht">Codes actifs — Avril 2026</span><span class="code-badge">Mis à jour</span></div>
    <div>
      <div class="code-row"><span class="code-val">LAiOSLA</span><span class="code-rew">100 Diamants · 10× Speedup 5min · 10k Grain · 10k Bois · 6k Herbes · 2 Tickets recrutement</span><span class="cpbtn" onclick="cp('LAiOSLA',this)">Copier</span></div>
      <div class="code-row"><span class="code-val">LAVD26</span><span class="code-rew">100 Diamants · 12× Speedup 5min · 3× 5k Grain · 3× 5k Bois</span><span class="cpbtn" onclick="cp('LAVD26',this)">Copier</span></div>
      <div class="code-row"><span class="code-val">LAEGG26</span><span class="code-rew">Ressources variées (à confirmer en jeu)</span><span class="cpbtn" onclick="cp('LAEGG26',this)">Copier</span></div>
      <div class="code-row"><span class="code-val">LA26FOOL</span><span class="code-rew">Ressources variées (à confirmer en jeu)</span><span class="cpbtn" onclick="cp('LA26FOOL',this)">Copier</span></div>
      <div class="code-row"><span class="code-val">LA1OW9F7X</span><span class="code-rew">Ressources variées (à confirmer en jeu)</span><span class="cpbtn" onclick="cp('LA1OW9F7X',this)">Copier</span></div>
    </div>
  </div>

  <div class="stl">Comment utiliser un code</div>
  <div class="how-box">
    <div class="how-step"><div class="how-n">1</div><div class="how-t">Ouvrez le jeu → Icône Profil (en haut à droite)</div></div>
    <div class="how-step"><div class="how-n">2</div><div class="how-t">Paramètres → Code Cadeau</div></div>
    <div class="how-step"><div class="how-n">3</div><div class="how-t">Entrez le code exactement tel qu'écrit (sensible à la casse)</div></div>
    <div class="how-step"><div class="how-n">4</div><div class="how-t">Confirmez → Vérifiez votre boîte mail en jeu</div></div>
    <div class="how-step"><div class="how-n">iOS</div><div class="how-t">Sur iOS uniquement : gevents.globallap.com/gamecode/index.html?gameId=440</div></div>
  </div>

  <div class="tip">
    <div class="tip-t">Pour de nouveaux codes</div>
    <div class="tip-d">Suivez les pages officielles Discord, Facebook et X du jeu. Les codes sont publiés lors des événements et mises à jour.</div>
  </div>
  <button class="askbtn" onclick="sendPrompt('Quels sont les derniers codes cadeaux pour Last Asylum Plague en 2026 ?')">Chercher de nouveaux codes ↗</button>
</div>

<!-- FAQ -->
<div id="faq" class="sec">
  <div class="stl">Questions fréquentes</div>
  <div class="faq-wrap">
    <div class="faq-i"><div class="faq-q" onclick="fq(this)">C'est quoi Last Asylum : Plague ? <span class="fa">▾</span></div><div class="faq-a">Un jeu de stratégie/survie mobile par 37Games. Tu incarnes un médecin de la peste gérant un sanctuaire : construire des installations médicales, préparer des remèdes, recruter des héros et repousser des essaims de rats mutants.</div></div>
    <div class="faq-i"><div class="faq-q" onclick="fq(this)">Quel héros maxer en premier ? <span class="fa">▾</span></div><div class="faq-a">Arthur en priorité absolue. Maxez-le complètement (étoiles + compétences) avant de toucher à quiconque d'autre. Ensuite Marlena. Ces deux UR forment le cœur de toutes les compositions viables.</div></div>
    <div class="faq-i"><div class="faq-q" onclick="fq(this)">Quel bâtiment upgrader en premier ? <span class="fa">▾</span></div><div class="faq-a">Le Jardin d'herbes, sans hésitation. La médecine est le goulot d'étranglement n°1 du jeu. Ensuite Ferme + Lumberyard, puis les entrepôts de stockage, et seulement ensuite le Sanctuaire.</div></div>
    <div class="faq-i"><div class="faq-q" onclick="fq(this)">Comment utiliser mes speedups ? <span class="fa">▾</span></div><div class="faq-a">Uniquement sur le Sanctuaire. Ne gaspillez jamais un speedup sur un bâtiment ordinaire. Débloquer un nouveau palier de Sanctuaire a un retour sur investissement bien supérieur.</div></div>
    <div class="faq-i"><div class="faq-q" onclick="fq(this)">L'alliance est-elle vraiment importante ? <span class="fa">▾</span></div><div class="faq-a">Critique. Les alliés réduisent vos timers de construction de plusieurs heures. Si votre alliance est silencieuse et n'aide pas, changez-en immédiatement. Aidez vos alliés aussi — quelques secondes de votre temps accélèrent des heures de construction.</div></div>
    <div class="faq-i"><div class="faq-q" onclick="fq(this)">Bella peut-elle remplacer Arthur ? <span class="fa">▾</span></div><div class="faq-a">Oui, c'est son substitut direct. Si vous n'avez pas encore Arthur, Bella est votre tank principal. Composition SSR uniquement : Bella · Griffith · Grenwald · Stellar · Claire.</div></div>
    <div class="faq-i"><div class="faq-q" onclick="fq(this)">Claire ou Bestar en slot 5 ? <span class="fa">▾</span></div><div class="faq-a">Claire pour les combats de boss et monocible (ultime multi-frappes rapides). Bestar pour les vagues prolongées — ses dégâts saignement montent avec le temps. Selon le contenu que vous priorisez.</div></div>
  </div>
  <button class="askbtn" onclick="sendPrompt('Quels sont tes meilleurs conseils pour un débutant sur Last Asylum Plague en F2P ?')">Plus de conseils F2P ↗</button>
</div>

</div>
</div>

<script>
function nav(btn, id) {
  document.querySelectorAll('.nb').forEach(b=>b.classList.remove('on'));
  document.querySelectorAll('.sec').forEach(s=>s.classList.remove('on'));
  btn.classList.add('on');
  document.getElementById(id).classList.add('on');
}
function goSec(id) {
  document.querySelectorAll('.nb').forEach(b=>{
    if(b.getAttribute('onclick')&&b.getAttribute('onclick').includes("'"+id+"'"))b.classList.add('on');
    else b.classList.remove('on');
  });
  document.querySelectorAll('.sec').forEach(s=>s.classList.remove('on'));
  document.getElementById(id).classList.add('on');
}
function chk(el){
  el.classList.toggle('dn');
  el.querySelector('.cb').textContent=el.classList.contains('dn')?'✓':'';
}
function umn(el){
  const n=el.querySelector('.mn');
  if(el.classList.contains('dn'))n.textContent='✓';
  else n.textContent=n.dataset.n;
}
function tog(id){
  const d=document.getElementById(id);
  d.classList.toggle('on');
}
function fq(q){q.closest('.faq-i').classList.toggle('op')}
function cp(code,btn){
  navigator.clipboard.writeText(code).catch(()=>{});
  const orig=btn.textContent;
  btn.textContent='Copié !';btn.style.background=var_grn_d();btn.style.color='#fff';
  setTimeout(()=>{btn.textContent=orig;btn.style.background='';btn.style.color='';},1600);
}
function var_grn_d(){return '#0F6E56'}
</script>
