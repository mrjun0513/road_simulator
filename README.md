<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>저시력 보행 체험 시뮬레이터 - 00약국</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      background-color: #121212;
      color: #ffffff;
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, Roboto, sans-serif;
      overflow: hidden;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }

    #game-container {
      position: relative;
      width: 100vw;
      height: 100vh;
      background: #1e1e1e;
    }

    /* 3D Canvas */
    canvas {
      width: 100%;
      height: 100%;
      display: block;
    }

    /* 저시력 오버레이 */
    #low-vision-overlay {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      background: radial-gradient(circle at center, rgba(255, 255, 255, 0.02) 0%, rgba(0, 0, 0, 0.6) 25%, rgba(0, 0, 0, 0.93) 60%);
      backdrop-filter: blur(7px) contrast(125%);
      z-index: 10;
    }

    /* HUD UI */
    #hud {
      position: absolute;
      top: 20px;
      left: 20px;
      z-index: 20;
      background: rgba(0, 0, 0, 0.8);
      padding: 20px;
      border-radius: 12px;
      border: 1px solid #333;
      max-width: 360px;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
    }

    h1 {
      font-size: 1.1rem;
      color: #f1c40f;
      margin-bottom: 10px;
    }

    .controls-info {
      font-size: 0.85rem;
      color: #aaa;
      margin-bottom: 15px;
      line-height: 1.4;
    }

    .status-item {
      margin-bottom: 10px;
    }

    .status-label {
      font-size: 0.8rem;
      color: #888;
      display: block;
      margin-bottom: 4px;
    }

    .status-value {
      font-size: 1rem;
      font-weight: bold;
    }

    .stress-bar-bg {
      width: 100%;
      height: 10px;
      background: #333;
      border-radius: 5px;
      overflow: hidden;
      margin-top: 4px;
    }

    #stress-bar {
      width: 0%;
      height: 100%;
      background: #e74c3c;
      transition: width 0.3s ease;
    }

    #speed-warning {
      font-size: 0.8rem;
      color: #e74c3c;
      margin-top: 6px;
      display: none;
      font-weight: bold;
      line-height: 1.3;
    }

    /* 하단 탐색 로그 박스 */
    #log-box {
      position: absolute;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 20;
      width: 90%;
      max-width: 600px;
      background: rgba(0, 0, 0, 0.85);
      border: 1px solid #f1c40f;
      border-radius: 8px;
      padding: 15px;
      text-align: center;
      font-size: 1rem;
      color: #fff;
      min-height: 60px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* 모달 */
    .modal {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.9);
      z-index: 100;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    .modal-content {
      background: #222;
      border: 2px solid #f1c40f;
      padding: 30px;
      border-radius: 16px;
      max-width: 500px;
      text-align: center;
    }

    .modal-content h2 {
      color: #f1c40f;
      margin-bottom: 15px;
    }

    .modal-content p {
      font-size: 0.95rem;
      line-height: 1.6;
      color: #ccc;
      margin-bottom: 20px;
    }

    .btn {
      background: #f1c40f;
      color: #000;
      border: none;
      padding: 12px 24px;
      font-size: 1rem;
      font-weight: bold;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.2s;
    }

    .btn:hover {
      background: #f39c12;
    }
  </style>

  <!-- Three.js 라이브러리 -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>

  <div id="game-container">
    <div id="low-vision-overlay"></div>

    <!-- HUD -->
    <div id="hud">
      <h1>저시력 보행 시뮬레이터</h1>
      <div class="controls-info">
        <b>[W/S]</b>: 전진 / 후진<br>
        <b>[A/D]</b>: 좌 / 우 신속 우회<br>
        <b>[Spacebar]</b>: 흰지팡이 전방 탐색
      </div>

      <div class="status-item">
        <span class="status-label">보행 상태</span>
        <span id="paving-status" class="status-value" style="color: #2ecc71;">점자블록 위 (안전)</span>
      </div>

      <div class="status-item">
        <span class="status-label">목적지(00약국) 거리</span>
        <span id="distance-status" class="status-value">37.0 m</span>
      </div>

      <div class="status-item">
        <span class="status-label">스트레스 지수</span>
        <span id="stress-value" class="status-value">0 / 100</span>
        <div class="stress-bar-bg">
          <div id="stress-bar"></div>
        </div>
        <div id="speed-warning">⚠️ 스트레스 50 이상! 보행 및 우회 속도가 저하됩니다.</div>
      </div>
    </div>

    <!-- 탐색 로그 박스 -->
    <div id="log-box">
      <span id="log-text">Spacebar를 이용해 장애물을 미리 감지하고 A/D 키로 우회하세요.</span>
    </div>

    <!-- 시작 모달 -->
    <div id="start-modal" class="modal">
      <div class="modal-content">
        <h2>저시력 보행 체험 시뮬레이터</h2>
        <p>
          보도 위에는 킥보드, 볼라드, 입간판 등 다양한 장애물이 방치되어 있습니다.<br><br>
          <b>Spacebar 탐색</b>으로 전방의 다양한 장애물을 미리 파악해 <b>A/D 키로 우회</b>하세요.<br>
          <span style="color: #e74c3c;">※ 스트레스 50 이상 달성 시 보행 및 우회 속도가 일정 비율 감소합니다.</span>
        </p>
        <button id="start-btn" class="btn">체험 시작하기</button>
      </div>
    </div>

    <!-- 성공 모달 -->
    <div id="end-modal" class="modal" style="display: none;">
      <div class="modal-content">
        <h2>00약국 입구 도착 성공!</h2>
        <p id="result-text"></p>
        <p style="font-size: 0.85rem; color: #888;">
          위험 요소를 만났을 때 생기는 불안과 스트레스는 보행 및 우회 속도를 낮추어 이동을 지체시킵니다.
        </p>
        <button onclick="location.reload()" class="btn">다시 체험하기</button>
      </div>
    </div>
  </div>

  <script>
    // --- Three.js 3D 환경 구성 ---
    const container = document.getElementById('game-container');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x222222);

    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    container.appendChild(renderer.domElement);

    // 조명
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.9);
    scene.add(ambientLight);
    const dirLight = new THREE.DirectionalLight(0xffffff, 0.6);
    dirLight.position.set(10, 20, 10);
    scene.add(dirLight);

    // 1. 넓은 보도 (16m 폭)
    const sidewalkGeo = new THREE.PlaneGeometry(16, 50);
    const sidewalkMat = new THREE.MeshStandardMaterial({ color: 0x666666 });
    const sidewalk = new THREE.Mesh(sidewalkGeo, sidewalkMat);
    sidewalk.rotation.x = -Math.PI / 2;
    sidewalk.position.set(0, 0, -20);
    scene.add(sidewalk);

    // 2. 점자블록
    const tactileGeo = new THREE.PlaneGeometry(0.8, 40);
    const tactileMat = new THREE.MeshStandardMaterial({ color: 0xf1c40f });
    const tactilePaving = new THREE.Mesh(tactileGeo, tactileMat);
    tactilePaving.rotation.x = -Math.PI / 2;
    tactilePaving.position.set(0, 0.01, -15);
    scene.add(tactilePaving);

    // --- 3. 목적지: "00약국" 건물 3D 모델링 ---
    const targetPos = new THREE.Vector3(0, 1.5, -35);

    function createSignboardTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 1024;
      canvas.height = 256;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.fillStyle = '#333333';
      ctx.font = 'bold 36px sans-serif';
      ctx.fillText('000-0000', 60, 150);

      ctx.font = 'bold 96px sans-serif';
      ctx.fillStyle = '#10b981';
      ctx.fillText('00약국', 380, 150);

      ctx.fillStyle = '#475569';
      ctx.font = 'bold 24px sans-serif';
      ctx.fillText('0 0   P H A R M A C Y', 410, 200);

      ctx.fillStyle = '#0284c7';
      ctx.font = 'bold 60px sans-serif';
      ctx.fillText('Rx 💊', 880, 150);

      return new THREE.CanvasTexture(canvas);
    }

    function createPharmacyBuilding() {
      const buildingGroup = new THREE.Group();

      const mainBuildingGeo = new THREE.BoxGeometry(10, 6, 4);
      const mainBuildingMat = new THREE.MeshStandardMaterial({ color: 0xcccccc, roughness: 0.6 });
      const mainBuilding = new THREE.Mesh(mainBuildingGeo, mainBuildingMat);
      mainBuilding.position.set(0, 3, -37);
      buildingGroup.add(mainBuilding);

      const glassGeo = new THREE.PlaneGeometry(9.6, 2.8);
      const glassMat = new THREE.MeshStandardMaterial({ color: 0x88bbdd, roughness: 0.1, metalness: 0.8, transparent: true, opacity: 0.7 });
      const glass = new THREE.Mesh(glassGeo, glassMat);
      glass.position.set(0, 1.5, -34.95);
      buildingGroup.add(glass);

      const signGeo = new THREE.PlaneGeometry(9.8, 1.5);
      const signTex = createSignboardTexture();
      const signMat = new THREE.MeshBasicMaterial({ map: signTex });
      const signMesh = new THREE.Mesh(signGeo, signMat);
      signMesh.position.set(0, 3.8, -34.93);
      buildingGroup.add(signMesh);

      const awningGeo = new THREE.BoxGeometry(10, 0.15, 0.8);
      const awningMat = new THREE.MeshStandardMaterial({ color: 0x0284c7 });
      const awning = new THREE.Mesh(awningGeo, awningMat);
      awning.position.set(0, 3.0, -34.5);
      awning.rotation.x = 0.15;
      buildingGroup.add(awning);

      const sideSignGeo = new THREE.BoxGeometry(0.8, 1.2, 0.1);
      const sideSignMat = new THREE.MeshStandardMaterial({ color: 0xec4899 });
      const sideSign = new THREE.Mesh(sideSignGeo, sideSignMat);
      sideSign.position.set(5.1, 3.5, -35);
      buildingGroup.add(sideSign);

      return buildingGroup;
    }

    const pharmacyBuilding = createPharmacyBuilding();
    scene.add(pharmacyBuilding);

    // --- 4. 장애물 목록 관리 및 생성 ---
    const obstaclesList = [];

    // 1) 전동 킥보드 (Z = -18, 점자블록 부근)
    function createScooter(pos) {
      const group = new THREE.Group();
      const darkMat = new THREE.MeshStandardMaterial({ color: 0x2a2a2a, roughness: 0.5 });
      const blackMat = new THREE.MeshStandardMaterial({ color: 0x111111, roughness: 0.8 });
      const yellowRingMat = new THREE.MeshStandardMaterial({ color: 0xf1c40f, roughness: 0.3 });

      const deckGeo = new THREE.BoxGeometry(0.35, 0.12, 1.2);
      const deck = new THREE.Mesh(deckGeo, darkMat);
      deck.position.set(0, 0.15, 0);
      group.add(deck);

      const wheelGeo = new THREE.CylinderGeometry(0.18, 0.18, 0.08, 24);
      const frontWheel = new THREE.Mesh(wheelGeo, blackMat);
      frontWheel.rotation.z = Math.PI / 2;
      frontWheel.position.set(0, 0.18, -0.55);
      group.add(frontWheel);

      const ringGeo = new THREE.CylinderGeometry(0.12, 0.12, 0.085, 16);
      const frontRing = new THREE.Mesh(ringGeo, yellowRingMat);
      frontRing.rotation.z = Math.PI / 2;
      frontRing.position.set(0, 0.18, -0.55);
      group.add(frontRing);

      const rearWheel = frontWheel.clone();
      rearWheel.position.set(0, 0.18, 0.55);
      group.add(rearWheel);

      const rearRing = frontRing.clone();
      rearRing.position.set(0, 0.18, 0.55);
      group.add(rearRing);

      const stemGeo = new THREE.CylinderGeometry(0.03, 0.04, 1.1, 16);
      const stem = new THREE.Mesh(stemGeo, darkMat);
      stem.position.set(0, 0.65, -0.48);
      stem.rotation.x = -0.15;
      group.add(stem);

      const barGeo = new THREE.CylinderGeometry(0.025, 0.025, 0.6, 16);
      const bar = new THREE.Mesh(barGeo, darkMat);
      bar.rotation.z = Math.PI / 2;
      bar.position.set(0, 1.15, -0.56);
      group.add(bar);

      group.position.copy(pos);
      return { mesh: group, name: "전동 킥보드", radius: 0.8, pos: pos };
    }

    // 2) 차량 진입 방지 봉 (볼라드 - Z = -8)
    function createBollard(pos) {
      const group = new THREE.Group();
      const bollardMat = new THREE.MeshStandardMaterial({ color: 0xd97706, roughness: 0.4 });
      const reflectMat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.2 });

      const bodyGeo = new THREE.CylinderGeometry(0.15, 0.15, 0.8, 16);
      const body = new THREE.Mesh(bodyGeo, bollardMat);
      body.position.set(0, 0.4, 0);
      group.add(body);

      const ringGeo = new THREE.CylinderGeometry(0.152, 0.152, 0.1, 16);
      const ring = new THREE.Mesh(ringGeo, reflectMat);
      ring.position.set(0, 0.6, 0);
      group.add(ring);

      group.position.copy(pos);
      return { mesh: group, name: "볼라드(차량진입방지봉)", radius: 0.5, pos: pos };
    }

    // 3) 불법 배너 입간판 (Z = -26)
    function createSignboard(pos) {
      const group = new THREE.Group();
      const frameMat = new THREE.MeshStandardMaterial({ color: 0x333333 });
      const bannerMat = new THREE.MeshStandardMaterial({ color: 0xef4444 });

      const standGeo = new THREE.BoxGeometry(0.8, 0.1, 0.5);
      const stand = new THREE.Mesh(standGeo, frameMat);
      stand.position.set(0, 0.05, 0);
      group.add(stand);

      const bannerGeo = new THREE.BoxGeometry(0.7, 1.4, 0.05);
      const banner = new THREE.Mesh(bannerGeo, bannerMat);
      banner.position.set(0, 0.8, 0);
      group.add(banner);

      group.position.copy(pos);
      return { mesh: group, name: "불법 입간판", radius: 0.6, pos: pos };
    }

    // 장애물 배치 및 등록
    const obstacleData = [
      createBollard(new THREE.Vector3(-0.3, 0, -8)),      // 초기 진입 구간 볼라드
      createScooter(new THREE.Vector3(0, 0, -18)),        // 중앙 점자블록 위 킥보드
      createSignboard(new THREE.Vector3(0.5, 0, -26))     // 약국 앞 입간판
    ];

    obstacleData.forEach(obs => {
      scene.add(obs.mesh);
      obstaclesList.push(obs);
    });


    // --- 보행 및 우회 속도 제어 변수 ---
    const baseSpeed = 0.08;
    const baseSideSpeed = 0.11;

    const player = {
      pos: new THREE.Vector3(0, 1.6, 2),
      speed: baseSpeed,
      sideSpeed: baseSideSpeed,
      stress: 0
    };

    const keys = {};
    let isGameOver = false;

    window.addEventListener('keydown', (e) => {
      keys[e.key.toLowerCase()] = true;
      if (e.code === 'Space') {
        sweepCane();
      }
    });
    window.addEventListener('keyup', (e) => {
      keys[e.key.toLowerCase()] = false;
    });

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });


    // --- 흰지팡이 및 위치 안내 탐색 ---
    function sweepCane() {
      if (isGameOver) return;

      const logText = document.getElementById('log-text');
      let detectedObstacle = null;

      // 가장 가까운 장애물 탐색
      for (const obs of obstaclesList) {
        const dist = player.pos.distanceTo(obs.pos);
        if (dist < 3.5 && player.pos.z > obs.pos.z) {
          detectedObstacle = obs;
          break;
        }
      }

      if (detectedObstacle) {
        logText.innerHTML = `⚠️ <b style='color:#e74c3c;'>[장애물 감지]</b> 전방에 <b>${detectedObstacle.name}</b>이(가) 있습니다! <b>A/D 키</b>로 우회하세요.`;
        increaseStress(15);
      } else if (Math.abs(player.pos.x) <= 0.5 && player.pos.z <= 0 && player.pos.z >= -35) {
        logText.innerHTML = "<b>[안전]</b> 올바른 점자블록 경로입니다.";
      } else {
        logText.innerHTML = "<b style='color:#f39c12;'>[우회 중]</b> 점자블록 바깥입니다. 장애물을 지난 후 다시 중앙으로 복귀하세요.";
      }
    }

    function increaseStress(amount) {
      player.stress = Math.min(100, player.stress + amount);
      document.getElementById('stress-value').innerText = `${Math.round(player.stress)} / 100`;
      document.getElementById('stress-bar').style.width = `${player.stress}%`;
    }


    // --- 메인 애니메이션 루프 ---
    function animate() {
      if (isGameOver) return;
      requestAnimationFrame(animate);

      // 1. 스트레스 50 이상 시 속도 저하
      const speedWarningEl = document.getElementById('speed-warning');
      if (player.stress >= 50) {
        player.speed = baseSpeed * 0.4;
        player.sideSpeed = baseSideSpeed * 0.4;
        speedWarningEl.style.display = 'block';
      } else {
        player.speed = baseSpeed;
        player.sideSpeed = baseSideSpeed;
        speedWarningEl.style.display = 'none';
      }

      // 2. 이동 조작
      if (keys['w'] || keys['arrowup']) {
        player.pos.z -= player.speed;
      }
      if (keys['s'] || keys['arrowdown']) {
        player.pos.z += player.speed;
      }
      if (keys['a'] || keys['arrowleft']) {
        player.pos.x -= player.sideSpeed;
      }
      if (keys['d'] || keys['arrowright']) {
        player.pos.x += player.sideSpeed;
      }

      // 보도 경계 제한 (-7m ~ 7m)
      player.pos.x = Math.max(-7, Math.min(7, player.pos.x));

      // 카메라 위치 적용
      camera.position.copy(player.pos);

      // 3. 점자블록 이탈 여부
      const pavingStatusEl = document.getElementById('paving-status');
      if (Math.abs(player.pos.x) <= 0.5 && player.pos.z <= 0 && player.pos.z >= -35) {
        pavingStatusEl.innerText = "점자블록 위 (안전)";
        pavingStatusEl.style.color = "#2ecc71";
      } else {
        pavingStatusEl.innerText = "⚠️ 우회 / 점자블록 이탈";
        pavingStatusEl.style.color = "#f39c12";
      }

      // 4. 목적지 거리 업데이트
      const distToTarget = player.pos.distanceTo(targetPos);
      document.getElementById('distance-status').innerText = `${distToTarget.toFixed(1)} m`;

      // 5. 모든 장애물 물리 충돌 처리
      for (const obs of obstaclesList) {
        const distToObs = player.pos.distanceTo(obs.pos);
        if (distToObs < obs.radius + 0.4) {
          player.pos.z += 0.1; // 반동 처리
          document.getElementById('log-text').innerHTML = `<b style='color:#e74c3c;'>[충돌]</b> <b>${obs.name}</b>에 부딪혔습니다! 측면(A/D 키)으로 우회하세요.`;
          increaseStress(20);
        }
      }

      // 6. 목적지 도착 판정
      if (distToTarget < 2.5) {
        isGameOver = true;
        showSuccessModal();
      }

      renderer.render(scene, camera);
    }


    // --- 모달 ---
    document.getElementById('start-btn').addEventListener('click', () => {
      document.getElementById('start-modal').style.display = 'none';
      requestAnimationFrame(animate);
    });

    function showSuccessModal() {
      const endModal = document.getElementById('end-modal');
      const resultText = document.getElementById('result-text');
      resultText.innerHTML = `00약국 입구에 도착했습니다!<br>최종 누적 스트레스 지수: <b>${Math.round(player.stress)} / 100</b>`;
      endModal.style.display = 'flex';
    }
  </script>
</body>
</html>
