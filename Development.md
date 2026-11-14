
# Development — 개발 및 빌드

[Home](Home) · [Features](Features) · [Known Issues](Known-Issues)

HMG Phone Projection TBT의 구현 구조, 빌드 환경, 테스트 및 네이티브 패치에 관한 개발자 문서입니다.

이 프로젝트는 [HMG-API](https://github.com/VysseCodes/HMG-API)를 기반으로 하는 비공식 커뮤니티 모드입니다.

**현재 공개 릴리스:** `v0.1.58` (Prerelease)

---

## 1. 프로젝트 구조

Phone Projection TBT는 CarPlay와 Android Auto의 길안내 이벤트를 각각 처리하고, 최종적으로 차량의 계기판 출력 인터페이스를 이용합니다.

```text
Apple CarPlay ──┐
                ├── TBT 데이터 변환 ── NavigationCluster ── 계기판 / HUD
Android Auto ──┘
```

주요 처리 대상은 다음과 같습니다.

- 현재 안내 및 다음 안내
- 안내 지점과 목적지 잔여 거리
- 차선 방향 및 추천 상태
- 안내 시작·종료 상태
- 특수 도로 시설 및 심볼

CarPlay와 Android Auto는 서로 다른 안내 데이터 수신 경로를 사용합니다.

---

## 2. 소스 버전 주의 사항

현재 공개 저장소의 `README.md`는 v0.1.58 릴리스를 안내하지만, `main` 브랜치의 `mod.json`은 여전히 `0.1.46`을 기록하고 있습니다.

또한 해당 소스 트리의 일부 설명은 Android Auto가 아직 구현되지 않았던 시점을 기준으로 작성되어 있습니다.

따라서 **최신 v0.1.58의 정확한 구현을 확인하려면 해당 릴리스에 첨부된 소스 아카이브를 기준으로 확인해야 합니다.**

릴리스 소스:

`phone-projection-tbt-0.1.58-source.zip`

[Release v0.1.58](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/releases/tag/v0.1.58)

`main` 브랜치의 현재 소스를 최신 v0.1.58 구현과 완전히 동일하다고 가정하지 마세요.

---

## 3. 소스 구성

현재 공개 `main` 브랜치의 주요 구조는 다음과 같습니다.

```text
HMG_Phone_Projection_TBT/
├── src/
│   ├── ProjectionTbt.java
│   ├── CpTurns.java
│   ├── Dipo.java
│   ├── FacilityGlyphs.java
│   ├── LaneGlyphs.java
│   ├── StockLaneHints.java
│   ├── LaneDispatchPatch.java
│   └── WiredTbt.java
├── native/
├── recipes/
├── stubs/
├── tests/
├── mod.json
├── settings.json
├── export-logs.sh
├── build.sh
└── BUILD.md
```

<details>
<summary><strong>주요 구성 요소 설명</strong></summary>

| 구성 요소 | 역할 |
| --- | --- |
| `ProjectionTbt.java` | 모드 진입 및 관련 훅 처리 |
| `CpTurns.java` | CarPlay 경로 안내 데이터의 관리 및 변환 |
| `Dipo.java` | CarPlay iAP2 안내 수신 및 연결 처리 |
| `FacilityGlyphs.java` | 시설 및 안내 심볼 관련 처리 |
| `LaneGlyphs.java` | 차선 표시 데이터 변환 |
| `StockLaneHints.java` | 순정 차선 정보 보조 처리 |
| `LaneDispatchPatch.java` | 검증된 라이브러리의 차선 관련 네이티브 보정 |
| `export-logs.sh` | USB 진단 로그 내보내기 |
| `recipes/` | 네이티브 패치 레시피 |
| `native/` | 네이티브 패치 관련 소스 |
| `tests/` | 호스트 측 테스트 코드 |

이 표는 공개 `main` 브랜치의 소스 구조를 설명합니다.

v0.1.58 릴리스 소스의 구성은 해당 버전의 소스 아카이브를 기준으로 확인해야 합니다.

</details>

---

## 4. 빌드 요구 사항

공개 `BUILD.md`에서 안내하는 빌드 환경은 다음과 같습니다.

- `javac --release 8`을 지원하는 JDK
- Android SDK API 19
- D8을 포함한 Android SDK Build Tools
- HMG-API 소스 코드
- 모드 서명용 개인 키
- Java 및 Android 빌드 도구

HMG-API 소스는 다음 upstream commit을 기준으로 빌드 검사가 진행되었습니다.

`9b57914818e93cf62887349b60dacbca83396bfe`

해당 커밋은 공개 빌드 문서에 명시된 기준이며, 다른 커밋에서 동일한 결과를 보장하지 않습니다.

---

## 5. 빌드 방법

다음은 공개 `BUILD.md`에 기재된 명령입니다.

```sh
export HMG_API=/path/to/HMG-API
export ANDROID_JAR=/path/to/Android/sdk/platforms/android-19/android.jar
export D8=/path/to/Android/sdk/build-tools/35.0.0/d8
export SIGNING_KEY=/absolute/path/to/your.key

sh build.sh
```

서명 키는 HMG-API의 서명 도구를 사용하여 직접 생성해야 합니다.

공개 릴리스의 개인 서명 키는 배포되지 않습니다.

HMG-API는 업데이트 시 기존 작성자의 서명과 일치하는지 확인하므로, 새 서명 키로 만든 빌드가 공식 배포 버전의 업데이트로 인식된다고 보장할 수 없습니다.

### 빌드 출력

`build.sh`는 `mod.json`의 버전 값을 사용하여 다음 형식의 업데이트 파일을 만듭니다.

```text
dist/phone-projection-tbt-<version>.zip
```

현재 `main` 브랜치의 `mod.json`에는 0.1.46이 기록되어 있으므로, 이 브랜치에서 그대로 빌드한 파일명을 v0.1.58로 가정해서는 안 됩니다.

---

## 6. 테스트 및 검증

개발 과정에서는 다음 검증을 구분해야 합니다.

| 검증 | 목적 |
| --- | --- |
| Java 컴파일 | 소스 코드 컴파일 확인 |
| DEX 생성 | Android 실행 형식 변환 확인 |
| 모드 서명 검증 | 서명 및 패키지 구조 확인 |
| 호스트 회귀 검사 | 기록된 입력에 대한 변환 결과 검증 |
| 실차 시험 | 실제 계기판 및 HUD 출력 확인 |

`build.sh`는 컴파일, DEX 생성, 서명 및 서명 검증 단계를 포함합니다.

호스트 회귀 테스트가 모두 `build.sh`에 포함되어 있는 것은 아니므로 테스트 실행 절차는 사용하는 소스 버전별로 확인해야 합니다.

v0.1.58에서는 기록된 입력을 이용한 카카오내비 회전교차로 및 다음 안내 관련 회귀 검사가 통과했습니다.

그러나 **호스트 테스트 통과가 실제 계기판 렌더링 성공을 의미하지는 않습니다.**

---

## 7. 네이티브 패치

일부 차선 안내 및 Android Auto 기능은 네이티브 라이브러리와 관련이 있습니다.

### CarPlay 차선 관련 패치

확인된 대상:

`libiap2session.so`

현재 공개 소스에는 특정 순정 라이브러리 빌드의 차선 안내 처리에 대응하는 패치 레시피와 구현이 포함되어 있습니다.

네이티브 패치는 검증된 라이브러리 해시 및 내부 구조를 기준으로 적용됩니다.

다른 빌드에 동일한 바이트 패치를 무조건 적용하는 방식이 아닙니다.

관련 자료:

- `recipes/lane-notify-guard.recipe`
- `native/README.md`
- `src/LaneDispatchPatch.java`

### Android Auto 네이티브 패치

Korea Projection과 Phone Projection TBT 사이에서 다음 라이브러리의 네이티브 패치 충돌이 보고되었습니다.

`libautoreceiver_infobank.so`

두 모드가 동일한 패치 대상을 수정하는 문제로 파악되고 있습니다.

관련 오류:

```text
aa-tbt-48ee793a: conflict with wired-carplay-tbt-lx2pe's aa-tbt-48ee793a
```

서로 다른 모드가 동일한 패치를 중복 적용하지 않도록 하는 구조 개선이 필요합니다.

자세한 내용은 [[Known-Issues]]를 참고하세요.

---

## 8. TBT 및 계기판 인터페이스

프로젝트에서 관찰하거나 사용하는 계기판 관련 API에는 다음과 같은 항목이 있습니다.

```text
NavigationCluster.updateTBTInfo
NavigationCluster.updateTBTSubInfo
NavigationCluster.updateLaneInfo
```

이 인터페이스를 통해 현재 안내, 잔여 거리 및 차선 정보가 전달됩니다.

일부 기능은 별도의 HUD 안내 데이터 또는 순정 차선 정보를 활용할 수 있습니다.

### 휴게소 심볼 조사

현재 휴게소 관련 코드 181, 182, 183에 대한 검증이 진행되었습니다.

| 코드 | 현재 결과 |
| --- | --- |
| `181` | 단독 심볼 미확인 |
| `182` | 단독 심볼 미확인 |
| `183` | 휴게소 진출로 도식 확인 |

단독 휴게소 심볼이 계기판에 존재하는지, 어떤 인자 조합으로 출력되는지는 아직 확인되지 않았습니다.

원시 내비게이션 구조체의 필드와 Java API 인자의 의미가 반드시 동일하다고 가정해서는 안 됩니다.

---

## 9. 개발 시 주의 사항

- 검증되지 않은 차량에 네이티브 패치를 강제로 적용하지 마세요.
- 기존 모드의 서명 및 업데이트 호환성을 고려하세요.
- 컴파일 성공과 실차 기능 검증을 구분하세요.
- 내비게이션 앱이 제공하지 않는 안내 데이터를 임의로 만들어내지 마세요.
- 순정 라이브러리 바이너리와 개인 서명 키를 공개 저장소에 포함하지 마세요.
- 진단 로그를 게시할 때 실제 위치 및 이동 경로를 제거하세요.

특히 네이티브 패치의 적용 여부는 차량의 라이브러리 버전과 해시에 따라 달라질 수 있습니다.

---

## 10. 기여 및 문제 제보

버그 수정, 새로운 차량의 호환성 검증, 기능 개선 제안은 GitHub Issues를 통해 공유할 수 있습니다.

[GitHub Issues](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/issues)

문제 제보 시 다음 정보를 포함해 주세요.

- 모드 버전
- 차량 및 AVN 펌웨어
- 사용 앱과 연결 방식
- 기대한 동작 및 실제 결과
- 재현 방법
- 개인정보를 가린 로그
- 수정한 코드 또는 패치 정보(해당하는 경우)

---

## 11. 라이선스 및 참고 문서

**License:** GNU AGPL-3.0

- [Project Repository](https://github.com/ch0iiih/HMG_Phone_Projection_TBT)
- [BUILD.md](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/blob/main/BUILD.md)
- [CHANGELOG.md](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/blob/main/CHANGELOG.md)
- [v0.1.58 Release](https://github.com/ch0iiih/HMG_Phone_Projection_TBT/releases/tag/v0.1.58)
- [HMG-API](https://github.com/VysseCodes/HMG-API)

*개발 문서 기준: 2026-11-14.*
