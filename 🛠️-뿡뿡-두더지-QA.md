<html>
<body>
<!--StartFragment--><h3>1️⃣ <strong>기본 정보</strong></h3>

항목 | 내용
-- | --
프로젝트명 | 🕹️ 7짱 오락실 - 뿡뿡 두더지
테스트 기간 | 2025.05.20 ~ 2025.05.22
담당자 및 팀원 | 배동초 (Content Writer), 전체 팀 리뷰
테스트 환경 | Windows 11 / macOS Sonoma  Chrome 124.0, Edge, Safari  데스크탑 / 노트북 (FHD 기준 1920×1080)


<hr>
<h3>2️⃣ <strong>테스트 개요</strong></h3>
<ul>
<li><strong>테스트 목적</strong>
<ul>
<li>게임 로직 및 UI 동작 검증</li>
<li>점수 저장(localStorage &amp; Firebase 연동) 기능 확인</li>
<li>반응형 UI 없이 고정 크기(920×600, 팝업 400×500) 기반 동작성 점검</li>
</ul>
</li>
<li><strong>테스트 범위</strong>
<ul>
<li>인트로 화면, 게임 화면, 팝업(게임오버, 점수 저장, 점수 보기)</li>
<li>두더지 스폰/타격 판정</li>
<li>BGM on/off 버튼 및 ESC 제어</li>
<li>닉네임 저장 및 점수 랭킹 표시</li>
</ul>
</li>
<li><strong>테스트 방법</strong>
<ul>
<li><strong>수동 테스트</strong> 중심 (크로스 브라우징 확인 포함)</li>
<li>점수 및 타이밍 관련 기능은 여러 케이스 반복 플레이로 테스트</li>
<li>Firebase 연동 후 데이터 확인</li>
</ul>
</li>
</ul>

<h3>🔍 주요 이슈 목록</h3>

ID | 항목 | 재현 조건 | 실제 결과 | 예상 결과 | 심각도
-- | -- | -- | -- | -- | --
BUG-01 | 점수 랭킹 오류 | 같은 점수 두 명 저장 시 정렬 순서 불일치 | 가나다순 아님 | 같은 점수일 경우 가나다순 정렬 | Minor
BUG-02 | 사운드 전환 | ON→OFF 버튼 빠르게 연속 클릭 시 BGM 재생 잔상 발생 | OFF 상태임에도 소리 잠깐 재생됨 | 완전히 mute 되어야 함 | Minor


<hr>
<h3>3️⃣ <strong>결론 및 개선 사항</strong></h3>
<ul>
<li><strong>주요 문제 요약</strong>
<ul>
<li>점수 정렬 기준 정확성 부족</li>
<li>사운드 제어 로직 타이밍 필요</li>
</ul>
</li>
<li><strong>해결된 이슈</strong>
<ul>
<li>닉네임 입력 제한 (한글+영문 3자 이내 필터링 적용 완료)</li>
<li>타격 시 애니메이션 중첩 문제 수정</li>
<li>ESC로 설명 팝업 닫고 게임 시작 가능하도록 개선</li>
</ul>
</li>
<li><strong>추가 테스트 필요 여부</strong>
<ul>
<li>모바일 환경 또는 태블릿에서는 UI가 깨질 수 있어 추후 별도 테스트 필요</li>
</ul>
</li>
<li><strong>향후 개선 방향</strong>
<ul>
<li>개발자 모드 도입 (테스트 목적의 BGM 강제 재생, 점수 조작 등)</li>
<li>히트박스 조절 기능 및 타격 피드백 강화</li>
</ul>
</li>
</ul>


<!-- notionvc: 21ad8865-6a83-4765-b678-786d4a05671f --><!--EndFragment-->
</body>
</html>