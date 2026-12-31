V11 업데이트 (기존 V10 저장소 전용)
1. GitHub 기존 파일 및 Firestore Rules를 백업합니다. 기존 firebase-config.js, xlsx.js, manifest, 아이콘은 그대로 유지합니다.
2. Firestore Rules 변경 사항을 기존 운영 규칙과 비교한 뒤 Firebase 콘솔에서 게시합니다. commandText 필드가 추가됩니다. 기존 데이터 삭제 금지.
3. ZIP의 8개 운영 파일을 저장소 루트에 덮어쓰기, Commit changes. README는 선택.
4. Pages 배포 완료 후 Safari에서 새로고침. 상단 V11 확인. 필요시 기존 홈 화면 앱 종료 후 재실행.
5. 편성 등록 > 날짜 > 전체 부서 > 기존 편성 불러오기 > 엑셀 가져오기. 당직자, 사고자, 통제단 명단 확인 후 일괄 공유 저장. 통제단은 기존 xlsx.js가 반환한 command 배열을 사용하며 원본 P~W 4열을 | 로 구분하여 직접 수정 가능.
6. 기존 사고자 파서의 고정 셀(T4/V4, B47/C60 등)은 원본 양식에 의존합니다. 실제 엑셀로 대조 필수. 사고자 명단과 집계가 다르면 기존 규칙상 저장 거부될 수 있으므로 공식 원본 확인 후 수정. 병명 등 민감정보 입력 금지.
7. 날씨는 해남읍 고정 좌표 Open-Meteo 예보 모델, 10분 갱신, 실패 시 오류 표시. 현재 기상은 편성 날짜와 별개. 공식 기상특보 대체 불가. 기관 사용 조건 확인.
검증: JS 문법, 모델 단위 검증, ZIP 무결성. 실제 Firebase 및 원본 엑셀, iPhone 화면 테스트 미실시. 운영 전 별도 테스트 권장.

V11.1 최종 UI 변경: 6개 하단 고정 메뉴, 사고자 별도 화면, 통제단 별도 화면, 기상청 전용 연동으로 교체. 위 7번 Open-Meteo 안내는 폐기.
기상청 단기예보 API 활용 신청 후 PC에서 Firebase CLI 로그인, 프로젝트 선택(haenam-119-dispatch), firebase functions:secrets:set KMA_SERVICE_KEY (디코딩 인증키 입력), firebase deploy --only functions:kmaWeather 실행. Blaze 요금제 필요. functions/ 및 firebase.json은 서버 배포용이며 GitHub 업로드 불필요. 기존 firebase.json이 있다면 functions 설정을 병합. 기상청 격자 54,61은 해남읍 대상 설정값으로 운영 전 공식 격자표 대조 필요. 특보 API는 아직 미구현, 날씨누리 링크로 확인. 최고/최저가 해당 발표에 없으면 — 표시. 인증키 및 실제 기상청 호출, Firebase 배포, 아이폰 실기 테스트 미실시.

V11.2: 하단 5개 메뉴로 복원. 사고자 명단은 출동부대 내부에 표시하며 사고 인원 카드를 누르면 해당 명단으로 이동합니다. 통제단 명단은 기존 통제단 메뉴에서 조회합니다. V11.1 대비 Firestore 규칙과 기상청 서버 코드는 변경하지 않았습니다.
