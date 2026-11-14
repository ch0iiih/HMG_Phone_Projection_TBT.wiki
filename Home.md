# HMG Phone Projection TBT

HMG Phone Projection TBT는 **Apple CarPlay 및 Android Auto 내비게이션의 Turn-by-Turn(TBT) 길안내 정보를 현대·기아·제네시스 차량의 계기판과 HUD로 전달하기 위한 HMG-API 커뮤니티 모드**입니다.

CarPlay와 Android Auto의 길안내 수신 경로를 각각 처리하고, 최종적으로 차량의 `NavigationCluster` 계층을 통해 계기판 및 HUD에 안내 정보를 전달합니다.

> [!IMPORTANT]
> 이 모드는 **무선 CarPlay 또는 무선 Android Auto 자체를 활성화하지 않습니다.**
>
> Phone Projection 연결 기능은 별도로 정상 동작하고 있어야 합니다.

---

## 빠른 링크

- [[Installation|설치 및 업데이트]]
- [[Compatibility|차량·앱 호환성]]
- [[Features|지원 기능]]
- [[Known-Issues|알려진 문제와 제한]]
- [[Troubleshooting|문제 해결]]
- [[Logs-and-Issue-Reporting|로그 수집 및 문제 제보]]
- [[Development|개발 및 빌드]]

프로젝트 저장소:

https://github.com/ch0iiih/HMG_Phone_Projection_TBT

---

# 현재 버전

현재 공개 버전:

**v0.1.58**

주요 변경 내용과 세부 사항은 저장소의 `CHANGELOG.md` 및 Release 문서를 참고해 주세요.

---

# 요구 사항

설치 전 다음 조건이 필요합니다.

### HMG-API

**HMG-API 1.0.2 이상**

차량에 맞는 HMG-API 맵이 정상적으로 생성되어 있어야 하며 HMG-API에서 다음 상태를 확인해야 합니다.

`Hooks on (map checked)`

차량용 맵이 없는 경우 HMG-API의

`Map this car from its files`

기능을 이용하여 차량에서 직접 맵을 생성할 수 있습니다.

---

# 지원하는 Phone Projection

현재 다음 두 경로를 지원합니다.

### Apple CarPlay

CarPlay 내비게이션에서 전달되는 TBT 정보를 수신하여 계기판 및 HUD로 전달합니다.

현재 가장 많이 시험된 조합은 다음과 같습니다.

- NAVER 지도
- TMAP
- 카카오내비

앱마다 Apple이 제공하는 내비게이션 메타데이터의 종류와 내용이 다르기 때문에 표시 가능한 정보에도 차이가 있습니다.

### Android Auto

Android Auto TBT 수신 경로도 구현되어 있으나 현재는 **시험 기능**에 가깝습니다.

NAVER 지도와 TMAP에서 시험이 진행되었으며, 일부 기능은 아직 실차 검증이 충분하지 않습니다.

---

# 주요 기능

Phone Projection 앱에서 제공하는 데이터를 이용해 다음 정보를 계기판 또는 HUD에 전달합니다.

- 현재 TBT 안내
- 다음 TBT 안내
- 안내 지점까지의 거리
- 목적지까지의 잔여 거리
- 차선 안내
- 추천 차선
- 일부 도로 시설 및 특수 안내 심볼
- 계기판 및 HUD 동시 출력

실제 표시 여부는 다음 요소에 따라 달라집니다.

1. 사용 중인 내비게이션 앱이 해당 데이터를 제공하는지
2. CarPlay 또는 Android Auto에서 해당 정보를 전달하는지
3. 차량의 HMG-API 맵이 해당 기능을 지원하는지
4. 계기판 펌웨어가 해당 TBT 심볼 및 표현을 지원하는지

따라서 **모드에서 기능을 구현했다는 것과 모든 차량에서 동일하게 표시된다는 것은 같은 의미가 아닙니다.**

---

# 차선 안내

차선 정보가 충분히 제공되는 경우 다음과 같이 표시합니다.

- **회색** — 경로에서 벗어나는 방향
- **흰색** — 경로상 주행 가능한 방향
- **파란색** — 내비게이션 앱이 추천한 방향

모드가 존재하지 않는 추천 정보를 임의로 만들어내지는 않습니다.

순정 내비게이션에서 수신한 차선 정보와 Phone Projection의 차선 구성이 일치하는 경우 일부 포켓 차선 정보를 함께 이용할 수 있습니다.

자세한 내용은 [[Features]]를 참고하세요.

---

# 현재 확인된 차량

## Hyundai Palisade

**2023 Hyundai Palisade LX2 PE / 대한민국**

Gen5W 순정 AVN

확인된 소프트웨어:

`LX2PE.KOR.0000.V039.001.260902`

현재 개발 및 실차 검증의 기준 차량입니다.

---

## Kia Stinger Meister

사용자 제보를 통해 다른 차종에서도 동작이 확인되었습니다.

**2023 Kia Stinger Meister 3.3 / 대한민국**

AVN:

`CK_PE_22.KOR.S5W_M.V039.001.260902`

Product:

`CKPE22.KOR.0000.V039.001.260902`

환경:

- NEMESIS 1.16.7
- HMG-API 1.0.2
- Phone Projection TBT 0.1.58

확인 결과:

- 유선 CarPlay + NAVER 지도 → 계기판 정상
- 유선 CarPlay + NAVER 지도 → HUD 정상
- 무선 CarPlay + NAVER 지도 → 계기판 정상
- 무선 CarPlay + NAVER 지도 → HUD 정상

TMAP, 카카오내비 및 Android Auto는 해당 차량에서 아직 시험되지 않았습니다.

자세한 내용은 [[Compatibility]]를 참고하세요.

---

# Korea Projection과 함께 사용하는 경우

Korea Projection과 Phone Projection TBT를 함께 사용할 수 있지만 **계기판/HUD TBT 기능을 양쪽에서 동시에 활성화하지 않는 것을 권장합니다.**

Phone Projection TBT를 사용하는 경우 Korea Projection의

`Turn-by-turn on the cluster and HUD`

기능은 꺼 주세요.

또한 현재 Korea Projection의 Android Auto 네이티브 패치와 Phone Projection TBT가 동일한 `libautoreceiver_infobank.so` 영역을 수정하면서 패치 충돌이 발생할 수 있습니다.

확인된 로그 예:

`native patch libautoreceiver_infobank.so not applied`

`aa-tbt-48ee793a: conflict with wired-carplay-tbt-lx2pe's aa-tbt-48ee793a`

이는 Android Auto 관련 네이티브 패치의 중복 적용 문제이며 향후 구조 개선 대상입니다.

자세한 내용은 [[Known-Issues]] 및 [[Troubleshooting]]을 참고하세요.

---

# 휴게소 안내

현재 **휴게소 단독 심볼은 해결되지 않은 기능**입니다.

실차 시험에서 확인된 내용은 다음과 같습니다.

### Code 183

계기판에서 정상적으로 표시되지만,

**휴게소 단독 심볼이 아니라 진출로가 함께 표시되는 휴게소 안내 도식**으로 확인되었습니다.

### Code 181

휴게소 관련 후보 코드이나 현재 시험 차량에서는 원하는 단독 휴게소 심볼이 확인되지 않았습니다.

### Code 182

휴게시설 계열 후보 코드로 시험 중이며 단독 휴게소 심볼로 확인되지 않았습니다.

CarPlay TMAP 등의 경우 휴게소가 전방에 있으면 Phone Projection 화면에서는 **숟가락·포크 형태의 단독 휴게소 안내**를 주요 TBT 이벤트로 표시할 수 있지만, 해당 표현을 LX2 PE 계기판에서 어떤 방법으로 표시할 수 있는지는 아직 확인되지 않았습니다.

이는 현재 주요 조사 대상 중 하나입니다.

---

# 알려진 제한

현재 다음 항목은 차량·앱 또는 상황에 따라 완전하게 동작하지 않을 수 있습니다.

- 휴게소 단독 심볼
- 요금소 심볼
- 일부 터널 안내
- 고가도로 / 지하차도 옆길 구분
- 회전교차로 도식
- 일부 앱의 다음 안내
- Android Auto 목적지 잔여 거리
- Android Auto 추천 차선
- 일부 포켓 차선
- 앱에서 제공하지 않는 비보호 좌회전 정보

Phone Projection에서 정보가 전달되지 않는 경우 모드가 이를 임의로 추측하여 생성하지 않는 것을 기본 원칙으로 합니다.

---

# 설치

최초 설치와 업데이트 방법이 다릅니다.

## 최초 설치

1. HMG-API 설치
2. 차량 맵 생성 및 검사
3. `Hooks on (map checked)` 확인
4. NEMESIS에서 Phone Projection TBT NEMESIS 패키지 설치
5. AVN 재시작

## 기존 버전 업데이트

업데이트 ZIP을 압축 해제하지 않은 상태로 USB의 다음 경로에 복사합니다.

`HMGAPI/updates/`

이전 Phone Projection TBT 업데이트 ZIP이 있다면 제거합니다.

HMG-API에서 다음 순서로 진행합니다.

`Check USB updates`

→ `Apply changes`

→ `Restart Unit`

상세 설명은 [[Installation]]을 참고하세요.

---

# 문제를 발견했다면

GitHub Issues를 이용해 주세요.

가능하면 제목을 다음과 같이 작성해 주세요.

`[국가 / 차종 코드 / 펌웨어] 증상`

다음 정보를 포함하면 분석에 도움이 됩니다.

- 차량명
- 연식
- 국가
- AVN 종류
- AVN 전체 펌웨어 버전
- 계기판 정보
- HMG-API 버전
- Phone Projection TBT 버전
- 사용 앱
- CarPlay / Android Auto
- 유선 / 무선
- 기대한 동작
- 실제 동작
- 재현 과정
- 문제가 발생한 시각
- 관련 로그

---

# 로그 개인정보 주의

TBT 로그에는 다음과 같은 개인정보가 포함될 수 있습니다.

- 현재 도로명
- 안내 도로명
- 목적지 이름
- 주소
- GPS 좌표
- 이동 경로

예를 들어 다음과 같은 로그 항목에는 실제 경로 정보가 들어갈 수 있습니다.

`text=...`

`Stock guidance sendNaviInsideData ... array(5)[...]`

따라서 **공개 GitHub Issue에 로그를 첨부하기 전에 반드시 개인 위치 및 이동 경로 정보를 확인하고 필요한 부분을 마스킹해 주세요.**

함수 호출 정보, 패치 결과, 오류 메시지 및 TBT 코드 등 분석에 필요한 부분은 가능한 범위에서 유지해 주세요.

자세한 내용은 [[Logs-and-Issue-Reporting]]을 참고하세요.

---

# 개발 상태에 대한 주의

이 프로젝트는 순정 제조사 기능을 공식적으로 제공하는 소프트웨어가 아닙니다.

차량, 국가, AVN 소프트웨어, 계기판 펌웨어에 따라 동작이 달라질 수 있으며 현재 확인되지 않은 조합이 많습니다.

네이티브 수정은 확인된 라이브러리 빌드에서만 적용되도록 설계되어 있지만, 차량 시스템을 수정하는 작업인 만큼 사용자가 위험을 이해하고 진행해야 합니다.

---

# 관련 문서

저장소:

- `README.md`
- `README.en.md`
- `CHANGELOG.md`
- `BUILD.md`
- `NOTICE.md`
- `RELEASE-v0.1.58.md`

라이선스:

**AGPL-3.0**

---

## 기여 및 테스트 제보

새로운 차종에서 정상 작동했다면 차량 및 AVN 정보를 GitHub Issue로 알려 주세요.

특히 다음 정보가 도움이 됩니다.

- 차종 코드
- AVN 전체 버전
- 계기판 종류
- Phone Projection 앱
- 연결 방식
- 정상 동작한 기능
- 동작하지 않은 기능

다른 차종에서의 검증 데이터는 호환성을 확대하는 데 매우 중요합니다.