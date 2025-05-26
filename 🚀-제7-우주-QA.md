<html>
<body>
<!--StartFragment--><h3>1️⃣ <strong>기본 정보</strong></h3>

항목 | 내용
-- | --
프로젝트명 | 🕹️ 7짱 오락실 - 제7 우주
테스트 기간 | 2025.05.20 ~ 2025.05.22
담당자 및 팀원 | 황유빈(PL)
테스트 환경 | Windows 11 / macOS Sonoma  Chrome 124.0, Edge, Safari  데스크탑 / 노트북 (FHD 기준 1920×1080)

<hr><h3>2️⃣ <strong>테스트 개요</strong></h3>
<ul>
<li><strong>테스트 목적</strong>
<ul>
<li>게임 로직 및 UI 동작 검증</li>
<li>충돌 처리(플레이어 총알 ↔ 적, 플레이어 ↔ 적 총알, 플레이어 ↔ 적 본체) 검증</li>
<li>점수 저장(localStorage &amp; Firebase 연동) 기능 확인</li>
<li>BGM on/off 및 ESC 키 제어 검증</li>
</ul>
</li>
<li><strong>테스트 범위</strong>
<ul>
<li>인트로 화면, How-Play 팝업, 게임 화면, 팝업(게임오버, 점수 저장, 점수 보기)</li>
<li>충돌 처리
<ul>
<li>플레이어 총알 ↔ 일반 적</li>
<li>플레이어 ↔ 적 본체</li>
<li>플레이어 총알 ↔ 보스</li>
<li>적(및 보스) 총알 ↔ 플레이어</li>
</ul>
</li>
<li>각 충돌 시 폭발 이펙트, 점수/목숨 변화, 무적 상태 동작 확인</li>
<li>화면 밖으로 나간 총알 자동 제거</li>
<li>폭발 이펙트의 자동 삭제</li>
</ul>
</li>
<li><strong>테스트 방법</strong>
<ul>
<li><strong>수동 테스트</strong> 중심 (크로스 브라우징 포함)</li>
<li>각 충돌 시나리오별로 플레이어 및 적/보스 위치 고정 후 반복 플레이</li>
<li>Console 로그 확인(<code>spawnExplosion</code>, <code>Player.explode()</code>, <code>score</code> 변화 등)</li>
<li>Firebase 상위 5점 랭킹 데이터 검증</li>
</ul>
</li>
</ul>
🔍 주요 이슈 목록

| ID | 항목 | 재현 조건 | 실제 결과 | 예상 결과 | 심각도 |
| --- | --- | --- | --- | --- | --- |
| BUG-01 | 총알 위치 잡기 | 플레이어 위치 중앙으로 총알이 발사 | `const bulletX = this.x + this.width / 2- 넓이;` | 총알이 중앙으로 잘 간다! | Minor |
| BUG-02 | **`object`가 중복 생성되는 문제** | `pushState` → `popstate` 로직에서 매번 무조건 새 `<object>`만 생성 | `currentObj.hidden = true;` `currentObj.style.display = 'none';` | 오브젝트 중복을 잘 막았다. | Minor |


<hr><h3>3️⃣ 결론 및 개선 사항</h3>
<ul>
<li>주요 문제 요약
<ul>
<li><strong>총알 위치 보정 오류 (BUG-01)</strong>
<ul>
<li>플레이어 총알 발사 시 X축 기준 위치 계산식에 오타가 있어, 중앙이 아닌 좌측으로 치우쳐 발사되는 현상 발생</li>
</ul>
</li>
<li><strong>오브젝트 중복 생성 (BUG-02)</strong>
<ul>
<li><code>popstate</code> 이벤트 핸들러에서 기존 <code>&lt;object&gt;</code> 엘리먼트를 숨기기만 하고, 매 이벤트마다 새로운 엘리먼트를 생성해 누적되는 문제 발생</li>
</ul>
</li>
</ul>
</li>
<li>해결된 이슈
<ul>
<li><strong>총알 위치 정렬</strong>
<ul>
<li>발사 위치 계산식을 <code>this.x + (this.width / 2) - (bulletWidth / 2)</code> 형태로 수정하여 플레이어 중앙에서 정확히 발사되도록 보정</li>
</ul>
</li>
<li><strong>중복 오브젝트 방지</strong>
<ul>
<li><code>popstate</code> 핸들러 진입 시 기존 <code>currentObj</code> 유무를 체크하고, 이미 존재하면 재생성 로직을 스킵하도록 조건문 추가</li>
</ul>
</li>
</ul>
</li>
<li>추가 테스트 필요 여부
<ul>
<li><strong>크로스 브라우징 검증</strong>
<ul>
<li>수정된 충돌 처리 및 오브젝트 로직이 Edge, Safari 등 타 브라우저에서도 정상 동작하는지 확인</li>
</ul>
</li>
<li><strong>스트레스 테스트</strong>
<ul>
<li>짧은 간격으로 빠르게 <code>pushState</code>/<code>popstate</code>를 반복 호출했을 때도 오브젝트가 중복되지 않고, 메모리 누수 없이 안정적으로 동작하는지 점검</li>
</ul>
</li>
<li><strong>Firebase 연동 신뢰성</strong>
<ul>
<li>네트워크 지연 시에도 점수 저장 및 조회가 오류 없이 처리되는지 시나리오별 재검증</li>
</ul>
</li>
</ul>
</li>
<li>향후 개선 방향
<ul>
<li><strong>모듈화 및 코드 커버리지 강화</strong>
<ul>
<li>충돌 처리, 오브젝트 관리, 상태 전환 로직 각각을 별도 모듈로 분리하고, Jest 등 단위 테스트 프레임워크로 기능별 커버리지를 80% 이상 확보</li>
</ul>
</li>
<li><strong>자동화 CI/CD 파이프라인</strong>
<ul>
<li>GitHub Actions 등을 도입해 코드 푸시 시 유닛 테스트·린트 검사·빌드 검증을 자동화하여 품질 보증</li>
</ul>
</li>
</ul>
</li>
</ul>
<!-- notionvc: 60cac601-c63c-4762-9193-85ca31170b16 --><!--EndFragment-->
</body>
</html>