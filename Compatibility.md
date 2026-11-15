
# Compatibility — 차량 및 앱 호환성

[Home](Home) · [Installation](Installation) · [Features](Features) · [Known Issues](Known-Issues)

HMG Phone Projection TBT의 차량, AVN 소프트웨어 및 내비게이션 앱별 호환성 정보를 정리합니다.

호환성 정보는 개발 차량의 실차 시험과 사용자 제보를 기반으로 작성됩니다.

> **참고:** 설치 파일은 차종·국가·펌웨어를 제한하지 않지만, 모든 차량에서 정상 작동한다는 의미는 아닙니다. 실제 호환성은 차량의 HMG-API 맵, AVN 소프트웨어 및 계기판에 따라 달라질 수 있습니다.

---

## 1. 호환성 검증 기준

| 상태 | 의미 |
| --- | --- |
| ✅ 정상 확인 | 실차에서 정상 동작 확인 |
| 🟡 부분 지원 | 기본 기능 동작, 일부 기능 제한 |
| 🔧 구현됨 | 코드에 구현되었으나 실차 검증 부족 |
| ⬜ 미검증 | 시험 결과 없음 |
| ❌ 동작 실패 | 해당 환경에서 동작 실패 확인 |

---


## 2. 확인된 차량

| 제조사 | 차량 | AVN | 검증 상태 |
| --- | --- | --- | --- |
| Hyundai | Palisade LX2 PE (2023) | Gen5W | ✅ 개발 차량 |
| Hyundai | Palisade (2022) | Gen5W | ✅ 사용자 확인 |
| Kia | Stinger Meister 3.3 (2023) | Gen5W S5W_M | ✅ 사용자 확인 |
| Kia | K5 DL3 1.6T (2022) | Gen5W | 🟡 기본 동작 확인 |
| Hyundai | Sonata DN8 HEV (2022) | Gen5W | 🟡 기본 동작 확인 |

현재 총 5개 차량 구성에서 TBT 동작 사례가 확인되었습니다.

각 차량의 검증 범위는 서로 다르며, 특정 앱의 정상 동작이 모든 기능의 호환성을 의미하지는 않습니다.

<details>
<summary><strong>Hyundai Palisade LX2 PE (2023) — 개발 차량</strong></summary>

### 차량 정보

| 항목 | 정보 |
| --- | --- |
| 연식 | 2023 |
| 국가 | 대한민국 (KOR) |
| AVN | 순정 Gen5W |
| 소프트웨어 | `LX2PE.KOR.0000.V039.001.260902` |
| 검증 구분 | 개발 및 실차 시험 |

### 확인된 기능

- CarPlay NAVER 지도 및 TMAP 기본 TBT 정상 동작
- Android Auto NAVER 지도 및 TMAP 기본 TBT 동작
- Android Auto 목적지 잔여 거리 정상 표시
- Android Auto 한글 안내 정상 표시
- Android Auto 안내 종료 정상 동작
- 현재 안내 및 일부 다음 안내 처리
- 차선 안내 데이터 변환

### 추가 검증 대상

- Android Auto 다음 안내 및 추천 차선
- 일부 특수 심볼
- 카카오내비 최신 변경 사항

</details>

<details>
<summary><strong>Hyundai Palisade (2022) — 사용자 확인</strong></summary>

### 차량 정보

| 항목 | 정보 |
| --- | --- |
| 연식 | 2022 (22MY) |
| 국가 | 대한민국 (KOR) |
| AVN | Gen5W |
| 소프트웨어 | 미확인 |
| 검증 구분 | 사용자 제보 |

### 확인된 기능

| 연결 방식 | 앱 | 결과 |
| --- | --- | --- |
| 유선 CarPlay | TMAP | ✅ 기본 TBT 정상 |

계기판·HUD의 세부 기능과 다른 내비게이션 앱은 별도로 검증되지 않았습니다.

</details>

<details>
<summary><strong>Kia Stinger Meister 3.3 (2023) — 사용자 확인</strong></summary>

### 차량 정보

| 항목 | 정보 |
| --- | --- |
| 연식 | 2023 |
| 국가 | 대한민국 (KOR) |
| AVN | 순정 Gen5W S5W_M |
| 소프트웨어 | `CK_PE_22.KOR.S5W_M.V039.001.260902` |
| Product | `CKPE22.KOR.0000.V039.001.260902` |
| NEMESIS | 1.16.7 |
| HMG-API | 1.0.2 |
| TBT 버전 | 0.1.46 / 0.1.58 |

### 확인된 기능

| 구성 | 계기판 | HUD |
| --- | --- | --- |
| 유선 CarPlay + NAVER 지도 | ✅ 정상 | ✅ 정상 |
| 무선 CarPlay + NAVER 지도 | ✅ 정상 | ✅ 정상 |
| CarPlay + TMAP | ⬜ 미검증 | ⬜ 미검증 |
| CarPlay + 카카오내비 | ⬜ 미검증 | ⬜ 미검증 |
| Android Auto | ⬜ 미검증 | ⬜ 미검증 |

### 추가 확인 사항

- HMG-API 차량 맵 생성 및 검사 완료
- `Hooks on (map checked)` 확인
- `updateTBTInfo`, `updateTBTSubInfo`, `updateLaneInfo` 호출 확인
- `libiap2session.so` 네이티브 차선 패치 적용 확인
- Korea Projection과 함께 무선 CarPlay 동작 확인

Korea Projection의 `Turn-by-turn on the cluster and HUD` 옵션은 비활성화한 상태에서 시험했습니다.

Android Auto 관련 네이티브 패치 충돌이 보고되었습니다.

**관련 제보:** [GitHub Issue #2](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/issues/2)

</details>

<details>
<summary><strong>Kia K5 DL3 1.6T (2022) — 기본 동작 확인</strong></summary>

### 차량 정보

| 항목 | 정보 |
| --- | --- |
| 연식 | 2022 (22MY) |
| 국가 | 대한민국 (KOR) |
| AVN | Gen5W |
| 소프트웨어 | `DL322.KOR.0000.V039.001.260902` |
| TBT 버전 | 0.1.58 |
| 검증 구분 | 사용자 제보 및 로그 확인 |

### 확인된 기능

| 연결 방식 | 앱 | 결과 |
| --- | --- | --- |
| Android Auto | NAVER 지도 | 🟡 기본 TBT 동작 |

### 제보된 증상

v0.1.58 환경에서 과속카메라 접근 시 기존 경로 안내가 일시적으로 직진 심볼로 변경되었다가 복귀하는 현상이 보고되었습니다.

그 외 기본 TBT 동작은 정상으로 제보되었습니다.

다음 안내, 추천 차선, HUD 세부 기능 등에 대한 별도 검증 결과는 없습니다.

</details>

<details>
<summary><strong>Hyundai Sonata DN8 HEV (2022) — 기본 동작 확인</strong></summary>

### 차량 정보

| 항목 | 정보 |
| --- | --- |
| 연식 | 2022 |
| 국가 | 대한민국 (KOR) |
| AVN | Gen5W |
| 소프트웨어 | `DN822HEV.KOR.0000.V039.001.260902` |
| TBT 버전 | 0.1.58 |
| 검증 구분 | 사용자 제보 및 로그 확인 |

### 확인된 기능

| 연결 방식 | 앱 | 결과 |
| --- | --- | --- |
| Android Auto | NAVER 지도 | 🟡 기본 TBT 동작 |

### 제보된 증상

v0.1.58 환경에서 실제 목적지까지 약 1.3km 남았으나 계기판과 HUD에 목적지 도착 안내가 표시되는 현상이 보고되었습니다.

그 외 기본 TBT 동작은 정상으로 제보되었습니다.

다른 내비게이션 앱과 차선·다음 안내의 세부 기능은 별도로 검증되지 않았습니다.

</details>

---

## 3. 내비게이션 앱별 지원 현황

아래 표는 프로젝트 전체의 구현 및 실차 검증 상태입니다. 모든 차량에서 동일한 기능이 보장되는 것은 아닙니다.

| 연결 방식 | 앱 | 기본 TBT | 주요 상태 |
| --- | --- | --- | --- |
| CarPlay | NAVER 지도 | ✅ 정상 | 계기판·HUD 동작 확인 |
| CarPlay | TMAP | ✅ 정상 | 일부 차선·특수 심볼 개선 필요 |
| CarPlay | 카카오내비 | 🔧 구현 | 최신 수정 실차 검증 필요 |
| Android Auto | NAVER 지도 | ✅ 동작 | 잔여 거리·한글·안내 종료 정상 |
| Android Auto | TMAP | ✅ 동작 | 잔여 거리·한글·안내 종료 정상 |
| Android Auto | 카카오내비 | ⬜ 미검증 | 공통 수신 경로만 구현 |

### Apple CarPlay

NAVER 지도와 TMAP의 기본 TBT 동작이 실차에서 확인되었습니다.

카카오내비도 수신 및 변환 기능이 구현되어 있으며, v0.1.58에서 회전교차로 및 일부 다음 안내 처리 기능이 개선되었습니다. 최신 변경 사항의 실차 검증은 아직 필요합니다.

### Android Auto

NAVER 지도와 TMAP 양쪽에서 다음 기능의 정상 동작이 확인되었습니다.

- 기본 TBT 안내
- 목적지 잔여 거리
- 한글 안내 문구
- 경로 안내 종료

다음 안내, 추천 차선 및 일부 특수 심볼은 추가 검증 대상입니다.

Android Auto 카카오내비는 아직 시험되지 않았습니다.

---

## 4. 공통 제한 사항

차량 및 내비게이션 앱에 따라 다음 기능의 표현이 제한될 수 있습니다.

- **휴게소 단독 심볼:** 미해결. TBT 코드 183은 진출로 도식으로 표시되며, 181·182는 단독 심볼 출력이 확인되지 않았습니다.
- **차선 안내:** 앱이 추천 방향을 제공하지 않으면 추천 차선 표시가 제한됩니다.
- **포켓 차선:** 최신 순정 차선 데이터와 차선 수·방향이 일치해야 합니다.
- **특수 시설 안내:** 요금소·터널·고가도로·지하차도 등의 정보가 앱에서 구분되지 않으면 전용 심볼을 선택하기 어려울 수 있습니다.
- **HUD:** 계기판과 HUD의 지원 여부는 차량별로 다를 수 있습니다.

자세한 내용은 [[Known-Issues]]를 참고하세요.

---

## 5. 설치 요구 사항

- [HMG-API](https://github.com/VysseCodes/HMG-API) 1.0.2 이상
- 차량에 맞는 HMG-API 맵
- `Hooks on (map checked)` 상태
- 정상 작동하는 CarPlay 또는 Android Auto 연결
- Phone Projection TBT 설치 패키지

네이티브 수정은 확인된 라이브러리 빌드에서만 적용됩니다.

자세한 설치 방법은 [[Installation]]을 참고하세요.

---

## 6. 새로운 차량의 호환성 제보

다른 차량에서 정상 작동했다면 테스트 결과를 공유해 주세요.

[GitHub Issues에서 제보하기](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/issues/new)

**권장 제목**

`[국가 / 차종 코드 / 펌웨어] TBT 호환성 확인`

**제보 시 포함할 정보**

- 차량명, 연식 및 국가
- AVN 세대와 전체 소프트웨어 버전
- 계기판 및 HUD 정보
- HMG-API 및 Phone Projection TBT 버전
- CarPlay / Android Auto 및 유선 / 무선 연결 방식
- 사용한 내비게이션 앱
- 정상 작동한 기능과 발생한 문제
- 관련 로그(가능한 경우)

> **개인정보 주의:** TBT 로그에는 도로명, 목적지, 주소 및 위치 좌표가 포함될 수 있습니다. 공개 전에 개인의 이동 경로를 식별할 수 있는 정보를 반드시 마스킹해 주세요.

자세한 로그 제출 방법은 [[Logs-and-Issue-Reporting]]을 참고하세요.

---

*최종 검토: 2026-11-14. 실차 시험 및 사용자 제보에 따라 호환성 정보가 갱신됩니다.*
