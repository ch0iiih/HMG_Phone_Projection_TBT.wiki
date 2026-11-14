
# HMG Phone Projection TBT

**Apple CarPlay 및 Android Auto의 내비게이션 길안내 정보를 현대·기아·제네시스 차량의 계기판과 HUD로 전달하는 HMG-API 커뮤니티 모드입니다.**

HMG Phone Projection TBT는 Phone Projection 내비게이션에서 제공하는 Turn-by-Turn(TBT) 정보를 수신하고, 차량의 `NavigationCluster` 인터페이스를 통해 계기판 및 HUD에 안내 정보를 표시합니다.

CarPlay와 Android Auto의 수신 경로를 각각 구현하며, 공통 계기판 출력 계층을 사용합니다.

> **중요:** 이 모드는 무선 CarPlay 또는 Android Auto 연결 기능 자체를 활성화하지 않습니다. 유선 또는 무선 Phone Projection 연결이 먼저 정상적으로 작동해야 합니다.

**현재 공개 버전:** `v0.1.58` (Prerelease)

[GitHub Repository](https://github.com/ch0iiih/HMG_Phone_Projection_TBT) · [Release Notes](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/blob/main/RELEASE-v0.1.58.md) · [GitHub Issues](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/issues)

---

## Documentation

| 문서 | 내용 |
| --- | --- |
| [[Installation]] | 최초 설치, 업데이트 및 설정 |
| [[Compatibility]] | 차량·AVN·내비게이션 앱 호환성 |
| [[Features]] | 지원 기능 및 TBT 표시 방식 |
| [[Known-Issues]] | 알려진 문제와 미해결 기능 |
| [[Troubleshooting]] | 설치 오류 및 문제 해결 |
| [[Logs-and-Issue-Reporting]] | 로그 수집과 문제 제보 |
| [[Development]] | 프로젝트 구조, 빌드 및 개발 |

---

## 1. 주요 기능

내비게이션 앱에서 수신한 데이터를 기반으로 다음 정보를 계기판 또는 HUD에 전달합니다.

| 기능 | 설명 |
| --- | --- |
| 현재 안내 | 진행 중인 회전 및 경로 안내 |
| 다음 안내 | 다음 안내 지점의 방향과 거리 |
| 안내 지점 거리 | 현재 안내 지점까지의 남은 거리 |
| 목적지 잔여 거리 | 최종 목적지까지의 남은 거리 |
| 차선 안내 | 차선별 진행 방향과 추천 상태 |
| 특수 안내 | 일부 회전교차로 및 도로 시설 안내 |
| 계기판 표시 | 계기판의 내비게이션 안내 영역에 TBT 표시 |
| HUD 표시 | 해당 차량에서 지원되는 경우 HUD에 안내 표시 |

실제 표시 가능한 정보는 다음 조건에 따라 달라집니다.

- 내비게이션 앱이 제공하는 데이터
- CarPlay 또는 Android Auto의 안내 이벤트
- 해당 차량의 HMG-API 맵
- AVN 및 계기판 펌웨어
- 차량별 HUD 지원 여부

**기능이 코드에 구현되어 있다는 사실이 모든 차량에서 동일하게 표시된다는 의미는 아닙니다.**

---

## 2. Phone Projection 지원 현황

### Apple CarPlay

CarPlay 내비게이션 TBT 수신 경로가 구현되어 있으며 실차 동작이 확인되었습니다.

| 내비게이션 앱 | 기본 TBT | 검증 상태 |
| --- | --- | --- |
| NAVER 지도 | 정상 동작 | 실차 확인 |
| TMAP | 정상 동작 | 실차 확인 |
| 카카오내비 | 수신 및 변환 구현 | 일부 최신 수정 실차 재검증 필요 |

#### NAVER 지도

현재 안내, 수신된 다음 안내, 목적지 잔여 거리 및 차선 정보를 처리합니다.

개발 차량에서 시험되었으며, 외부 사용자로부터 스팅어 마이스터의 유선·무선 CarPlay 계기판 및 HUD 동작도 확인되었습니다.

#### TMAP

**CarPlay TMAP의 기본 TBT 기능은 실차에서 정상 작동이 확인되었습니다.**

다만 일부 주행 가능·추천 차선의 세부 표현, 휴게소 단독 심볼 및 특정 도로 시설 심볼은 여전히 개선 대상입니다.

#### 카카오내비

현재·다음 안내와 거리 수신 경로가 구현되어 있습니다.

v0.1.58에서는 출구 각도가 없는 회전교차로 안내와 일부 다음 안내 누락을 보완했습니다.

기록된 입력을 이용한 호스트 회귀 검사는 통과했지만, 최신 변경 사항 전체의 실차 검증은 아직 필요합니다.

### Android Auto

Android Auto 내비게이션의 TBT 수신 및 계기판 변환 기능이 구현되어 있습니다.

**최신 실차 시험에서 NAVER 지도와 TMAP 양쪽 모두 다음 기능의 정상 동작이 확인되었습니다.**

- 기본 TBT 안내 표시
- 목적지까지의 잔여 거리 표시
- 한글 안내 문구 표시
- 경로 안내 종료 및 계기판 상태 정리

| 기능 | NAVER 지도 | TMAP |
| --- | --- | --- |
| 기본 TBT 안내 | 동작 확인 | 동작 확인 |
| 목적지 잔여 거리 | 정상 | 정상 |
| 한글 안내 | 정상 | 정상 |
| 안내 종료 | 정상 | 정상 |
| 다음 안내 | 추가 검증 필요 | 추가 검증 필요 |
| 추천 차선 | 추가 검증 필요 | 추가 검증 필요 |

Android Auto의 다음 안내, 추천 차선 및 일부 특수 안내 심볼은 추가 검증이 필요합니다.

Android Auto 카카오내비는 아직 앱별 실차 검증 결과가 없습니다.

> **검증 상태:** Android Auto는 핵심 TBT 기능의 실차 동작이 확인되었으며, 일부 세부 기능의 호환성 검증을 계속 진행하고 있습니다.

---

## 3. 차선 안내

Phone Projection에서 차선 데이터가 전달되면 이를 계기판의 차선 표시 형식으로 변환합니다.

| 색상 | 의미 |
| --- | --- |
| 회색 | 현재 경로에서 벗어나는 방향 |
| 흰색 | 경로상 주행 가능한 방향 |
| 파란색 | 내비게이션 앱이 추천하는 방향 |

복합 차선에서는 각 화살표 방향별로 표시 상태를 적용하도록 구현되어 있습니다.

다만 내비게이션 앱이 차선 방향과 추천 상태를 충분히 제공해야 하며, 수신되지 않은 정보는 임의로 생성하지 않습니다.

포켓 차선 표시는 최신 순정 차선 데이터와 Phone Projection의 차선 수 및 방향 구성이 일치하는 경우에만 적용할 수 있습니다.

---

## 4. 차량 호환성

현재 다음 차량에서 TBT 동작이 확인되었습니다.

| 차량 | 국가 | AVN | 검증 구분 |
| --- | --- | --- | --- |
| Hyundai Palisade LX2 PE (2023) | KOR | Gen5W | 개발 차량 |
| Kia Stinger Meister 3.3 (2023) | KOR | Gen5W S5W_M | 사용자 확인 |

### Hyundai Palisade LX2 PE

개발 및 실차 검증 기준 차량입니다.

AVN 소프트웨어:

`LX2PE.KOR.0000.V039.001.260902`

CarPlay 및 Android Auto TBT 개발과 실차 시험에 사용되었습니다.

### Kia Stinger Meister 3.3

외부 사용자가 유선·무선 CarPlay에서 계기판과 HUD의 TBT 동작을 확인했습니다.

AVN 소프트웨어:

`CK_PE_22.KOR.S5W_M.V039.001.260902`

Product 버전:

`CKPE22.KOR.0000.V039.001.260902`

확인된 조합:

- 유선 CarPlay + NAVER 지도: 계기판·HUD 정상
- 무선 CarPlay + NAVER 지도: 계기판·HUD 정상

스팅어의 TMAP, 카카오내비 및 Android Auto 동작은 아직 확인되지 않았습니다.

다른 차종도 작동할 가능성이 있지만, 검증되지 않은 차량·국가·펌웨어에 대한 호환성을 보장하지 않습니다.

차량별 세부 사항은 [[Compatibility]]를 참고하세요.

---

## 5. 설치 요구 사항

다음 조건이 필요합니다.

- NEMESIS 사용 환경
- HMG-API 1.0.2 이상
- 해당 차량에 맞는 HMG-API 맵
- HMG-API의 `Hooks on (map checked)` 상태
- 정상 작동하는 유선 또는 무선 CarPlay / Android Auto

차량에 대한 HMG-API 맵이 없는 경우 HMG-API의 다음 기능으로 직접 생성할 수 있습니다.

`Map this car from its files`

### 최초 설치

1. HMG-API를 설치합니다.
2. 차량 맵을 생성하거나 기존 맵을 확인합니다.
3. `Hooks on (map checked)` 상태를 확인합니다.
4. NEMESIS에서 Phone Projection TBT 최초 설치 패키지를 설치합니다.
5. AVN을 재시작한 뒤 기능을 확인합니다.

v0.1.58 최초 설치 패키지:

`phone-projection-tbt-0.1.58-nemesis-package.zip`

### 기존 버전 업데이트

업데이트 ZIP을 압축 해제하지 않고 USB의 다음 경로에 복사합니다.

```text
HMGAPI/updates/
```

업데이트 파일:

`phone-projection-tbt-0.1.58.zip`

기존 Phone Projection TBT 업데이트 ZIP은 제거합니다.

정차 상태에서 다음 절차를 실행합니다.

1. `Check USB updates`
2. `Apply changes`
3. `Restart Unit`

상세한 설치 절차는 [[Installation]]을 참고하세요.

---

## 6. 다른 모드와 함께 사용하는 경우

Phone Projection 모드와 함께 사용할 경우, 계기판 TBT 기능의 중복 출력을 피해야 합니다.

폰 프로젝션 모드의 다음과 같은 옵션은 비활성화하는 것을 권장합니다.

`Turn-by-turn on the cluster and HUD`

Phone Projection TBT에서 TBT 출력을 담당하도록 설정합니다.

---

## 7. 알려진 문제

### 휴게소 단독 심볼

CarPlay TMAP 등에서는 전방 휴게소를 주요 TBT 안내로 제공할 수 있습니다.

그러나 현재 팰리세이드 LX2 PE 계기판에서 숟가락·포크 형태의 단독 휴게소 심볼을 출력하는 방법은 확인되지 않았습니다.

| TBT 코드 | 시험 결과 |
| --- | --- |
| `181` | 단독 휴게소 심볼 미확인 |
| `182` | 단독 휴게소 심볼 미확인 |
| `183` | 휴게소 진출로 도식 표시 확인 |

코드별 출력 조건과 계기판 플랫폼별 지원 여부는 추가 분석이 필요합니다.

### 기타 개선 대상

- 일부 요금소 및 터널 안내 심볼
- 고가도로·지하차도 옆길 구분
- 일부 회전교차로 도식
- 앱별 다음 안내의 세부 동작
- 추천·주행 가능 차선의 일부 표현
- 포켓 차선 표시 조건
- 앱에서 제공하지 않는 비보호 좌회전 정보

특수 시설을 구별할 수 있는 정보가 수신되지 않는 경우 전용 심볼을 정확히 선택하기 어려울 수 있습니다.

자세한 내용은 [[Known-Issues]]를 참고하세요.

---

## 8. 문제 신고 및 호환성 제보

다른 차량에서 동작을 확인했거나 문제가 발생했다면 GitHub Issues에 제보해 주세요.

[Create a New Issue](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/issues/new)

권장 제목:

```text
[국가 / 차종 코드 / AVN 펌웨어] 증상
```

가능하면 다음 정보를 포함해 주세요.

- 차량명 및 연식
- 국가와 AVN 전체 소프트웨어 버전
- 계기판과 HUD 정보
- NEMESIS 및 HMG-API 버전
- Phone Projection TBT 버전
- CarPlay / Android Auto
- 유선 / 무선 연결
- 내비게이션 앱 및 버전
- 기대한 동작과 실제 결과
- 문제 발생 시각 및 재현 방법
- 관련 로그

### 로그 개인정보 보호

TBT 로그에는 도로명, 목적지, 주소, 위치 좌표 및 실제 이동 경로가 포함될 수 있습니다.

공개 이슈에 로그를 첨부하기 전에 개인정보를 반드시 확인하고 마스킹해 주세요.

함수 호출, TBT 심볼 코드, 패치 상태 및 오류 메시지는 개인정보를 노출하지 않는 범위에서 유지하면 분석에 도움이 됩니다.

---

## 9. 개발 및 라이선스

HMG Phone Projection TBT는 비공식 커뮤니티 프로젝트이며 현대자동차·기아·제네시스의 공식 소프트웨어가 아닙니다.

관련 문서:

- [README.md](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/blob/main/README.md)
- [README.en.md](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/blob/main/README.en.md)
- [BUILD.md](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/blob/main/BUILD.md)
- [CHANGELOG.md](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/blob/main/CHANGELOG.md)
- [NOTICE.md](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/blob/main/NOTICE.md)

**License:** [GNU AGPL-3.0](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/blob/main/LICENSE)

---

*문서 검토 및 실차 시험 결과 반영: 2026-11-14.*
