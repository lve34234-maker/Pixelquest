<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>PIXEL QUEST - 픽셀 퀘스트</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<div id="app">
  <div id="stage">
    <!-- 게임 화면(캔버스) -->
    <canvas id="scene"></canvas>

    <!-- ===== 타이틀 화면 ===== -->
    <div id="title">
      <div class="sub">◆ 64×64 도트 감성 RPG ◆</div>
      <h1>PIXEL&nbsp;QUEST</h1>
      <div class="sub">~ 도트로 빚어낸 작은 모험 ~</div>
      <div class="press">▶ 화면을 누르거나 ENTER ◀</div>
    </div>

    <!-- ===== 캐릭터 생성 ===== -->
    <div id="create">
      <h2>◆ 캐릭터 생성 ◆</h2>
      <div class="field">
        <span>[이름]</span>
        <input id="namein" type="text" maxlength="10" placeholder="용사의 이름...">
      </div>
      <div>[직업을 선택하세요]</div>
      <div class="classrow">
        <div class="classcard sel" data-cls="warrior">
          <canvas id="pv-warrior"></canvas>
          <div class="cname">⚔ 전사</div>
          <div class="cdesc">HP 튼튼! 묵직한 검</div>
        </div>
        <div class="classcard" data-cls="mage">
          <canvas id="pv-mage"></canvas>
          <div class="cname">🔮 마법사</div>
          <div class="cdesc">MP 풍부! 강한 마법</div>
        </div>
        <div class="classcard" data-cls="rogue">
          <canvas id="pv-rogue"></canvas>
          <div class="cname">🗡 도적</div>
          <div class="cdesc">빠름! 치명타 특화</div>
        </div>
      </div>
      <button id="startbtn" class="pixbtn">▶ 모험 시작!</button>
    </div>

    <!-- ===== 상태창 ===== -->
    <div id="statusbox" class="textbox">
      <div class="row"><span class="lbl-hero">[HERO]</span><span id="st-name">용사</span></div>
      <div class="row"><span class="lbl-hero">[직업]</span><span id="st-cls">전사</span></div>
      <div class="row"><span class="lbl-hp">HP</span><span id="st-hp">100/100</span></div>
      <div class="row"><span class="lbl-mp">MP</span><span id="st-mp">50/50</span></div>
      <div class="row"><span class="lbl-gold">GOLD</span><span id="st-gold">10</span></div>
      <div class="row"><span class="lbl-gold">포션</span><span id="st-pot">3</span></div>
    </div>

    <!-- 음소거 버튼 -->
    <button id="mutebtn" class="pixbtn" style="position:absolute;top:2.5%;right:2%;z-index:30;">🔊</button>

    <!-- ===== 메시지 + 선택지 ===== -->
    <div id="msgbox" class="textbox">
      <div id="msgtext"></div>
      <div id="choices"></div>
      <div id="freeinput">
        <input id="freecmd" type="text" placeholder="원하는 행동을 직접 입력... (예: 주변을 살핀다)">
        <button id="freego">전송</button>
      </div>
    </div>

    <!-- CRT 효과 -->
    <div id="crt"></div>
  </div>
</div>

<script src="js/sprites.js"></script>
<script src="js/game.js"></script>
</body>
</html>
