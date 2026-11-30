# 오픈소스 라이선스 검토

## 기능 선택과 사용 권한을 함께 기록한다

에이전트 프로젝트는 모델, 실행 코드, 스킬, 웹 자료, 브라우저, 저장소를 결합한다. 하나의 저장소에 MIT 표시가 있다고 해서 이 모든 구성요소를 같은 조건으로 사용할 수 있는 것은 아니다. 직접 사용한 파일과 패키지를 먼저 목록화한 다음, 선택한 버전에서 라이선스와 고지를 확인한다. 공개 소스를 읽어 구조를 배우는 일, 코드를 복사해 수정하는 일, 바이너리나 서비스로 제공하는 일은 검토 범위가 다르다.

이 부록은 2026-12-01 KST에 확인한 원문과 실습을 위한 검토 절차다. 표의 판정은 직접 확인한 저장소의 지정 파일 범위에 한정한다. 모든 하위 패키지·컨테이너·모델 가중치에 대한 감사 완료나 제품 배포 승인으로 해석하지 않는다. 실제 제품에 포함될 구성과 배포 방식이 정해지면 그 범위에서 다시 판정한다.

## 확인한 프로젝트와 고정 근거

| 프로젝트 | 확인한 라이선스 | 확인 커밋과 LICENSE 원문 |
|---|---|---|
| [garrytan/gstack](https://github.com/garrytan/gstack) | MIT | [3ece09991a6b](https://github.com/garrytan/gstack/blob/3ece09991a6b938d5ddc7ffaaa75f5e1eda1f5fc/LICENSE) |
| [garrytan/gbrain](https://github.com/garrytan/gbrain) | MIT | [7d655067867c](https://github.com/garrytan/gbrain/blob/7d655067867c0979efb29085c10e5589839e8f86/LICENSE) |
| [anthropics/skills](https://github.com/anthropics/skills) | Apache-2.0 (selected skill files) | [e4bb5d960d87](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/docx/LICENSE.txt) |
| [anomalyco/opencode](https://github.com/anomalyco/opencode) | MIT | [095d8634f8ff](https://github.com/anomalyco/opencode/blob/095d8634f8ffb5041b74726b4fe7c0f76efb7c5d/LICENSE) |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | MIT | [ec0dc54cd01a](https://github.com/OpenHands/OpenHands/blob/ec0dc54cd01adbc2ac9c8c6612981e6cf3fb666d/LICENSE) |
| [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | MIT | [98abc267284d](https://github.com/bytedance/deer-flow/blob/98abc267284da83602536cfacf8a64802ecfe5fc/LICENSE) |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | MIT | [211fd14d6db1](https://github.com/browser-use/browser-use/blob/211fd14d6db10abbe843c2da8b567274776910f0/LICENSE) |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | MIT | [5b0d40a2facd](https://github.com/NousResearch/hermes-agent/blob/5b0d40a2facdef6f8b7f75bbb2267e7a85d40b53/LICENSE) |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | MIT | [eb301f8c3d41](https://github.com/openclaw/openclaw/blob/eb301f8c3d41d9314d5d88b451c2e5f446b4f618/LICENSE) |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | MIT | [3e3dbd42c532](https://github.com/langchain-ai/langgraph/blob/3e3dbd42c5329dd404669ccd923c005c814bee3a/LICENSE) |
| [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | MIT | [cfc8872dce04](https://github.com/openai/openai-agents-python/blob/cfc8872dce04bcd66a50aaf7c91731591d93c94d/LICENSE) |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | Apache-2.0 | [cae3d8cda894](https://github.com/mem0ai/mem0/blob/cae3d8cda89437863e047a311688d7f44cceef60/LICENSE) |
| [pgvector/pgvector](https://github.com/pgvector/pgvector) | PostgreSQL | [3f4f1be3560e](https://github.com/pgvector/pgvector/blob/3f4f1be3560e0c645d7b0765f6b7f9ad91492148/LICENSE) |
| [microsoft/playwright](https://github.com/microsoft/playwright) | Apache-2.0 | [f1b88380ff01](https://github.com/microsoft/playwright/blob/f1b88380ff01eeb677a8779caacbdd274aae819b/LICENSE) |

전체 커밋·파일 해시·GitHub 자동 감지값은 [관측 원장](../data/upstream-snapshot-2026-12-01.json)에 기록했다. GitHub 메타데이터의 SPDX 값만으로 판정하지 않았다. 예를 들어 pgvector는 API에서 `NOASSERTION`으로 표시되지만 실제 LICENSE 본문을 [SPDX PostgreSQL License](https://spdx.org/licenses/PostgreSQL.html)와 대조해 표에 기록했다.

### 파일 단위로 추가 확인한 사항

Anthropic Skills에는 저장소 루트의 단일 LICENSE가 없고 스킬별 LICENSE.txt가 있다. 확인 커밋에서 docx·pdf·pptx·xlsx의 LICENSE 파일은 같은 blob 해시 `7a4a3ea2424c09fbe48d455aed1eaa94d9124835`를 가리키며 Apache-2.0 본문이다. mcp-builder와 frontend-design의 LICENSE도 별도로 읽어 Apache-2.0임을 확인했다. 따라서 이 판에서는 과거 문서의 source-available 설명을 현재 문서 스킬 전체에 적용하지 않는다. 동시에 [THIRD_PARTY_NOTICES.md](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/THIRD_PARTY_NOTICES.md)의 구성요소 고지를 별도로 보존해야 한다.

gstack 루트는 MIT이지만 [NOTICE.md](https://github.com/garrytan/gstack/blob/3ece09991a6b938d5ddc7ffaaa75f5e1eda1f5fc/NOTICE.md)는 Apache-2.0과 MIT 자료에서 파생된 파일을 명시한다. 문장을 다시 쓰거나 파일 일부만 가져오는 것도 원래 고지를 없앨 근거가 되지 않는다. 선택한 파일의 변경 고지와 `licenses/` 내용을 함께 검토한다.

OpenClaw도 루트 MIT 외에 [서드파티 고지](https://github.com/openclaw/openclaw/blob/eb301f8c3d41d9314d5d88b451c2e5f446b4f618/THIRD_PARTY_NOTICES.md)가 있다. OpenHands 표의 판정은 위 메인 저장소 LICENSE에 관한 것이며 별도 SDK·플러그인·호스팅 서비스의 조건까지 확장하지 않는다. Playwright를 배포할 때도 라이브러리 라이선스와 함께 브라우저 바이너리·배포 이미지의 고지를 따로 확인한다.

## 자주 만나는 조건을 읽는 법

MIT은 폭넓은 사용·수정·배포 권한을 부여하지만 복사본이나 상당 부분에 저작권과 허락 고지를 포함하는 조건이 있다. 프로젝트 이름만 README에 적는 것으로 원문 고지를 모두 대체했다고 보지 않는다. [MIT 원문](https://opensource.org/license/mit)

Apache-2.0은 라이선스 사본, 해당 고지 보존, 변경 파일의 변경 표시, 포함된 NOTICE의 관련 고지 전달을 요구한다. 특허 허락과 종료 조건이 있고 상표 사용권을 일반적으로 부여하지 않는다. MIT과 똑같이 처리하지 말고 수정·재배포한 파일과 NOTICE를 추적한다. [Apache-2.0 원문](https://www.apache.org/licenses/LICENSE-2.0)

GPL·AGPL 구성요소를 만나면 실제 결합 형태와 배포·제공 방식을 따져야 한다. AGPL에는 수정 프로그램과 원격 네트워크 상호작용에 관한 소스 제공 조건이 있으므로 서버에서만 사용한다는 이유로 검토를 생략하지 않는다. 반대로 어떤 라이선스를 사용했다는 사실만으로 무관한 모든 코드의 공개 의무가 생긴다고 단정하지 않는다. 이 교재의 실습 후보를 모두 AGPL 프로젝트로 분류하지도 않는다. [AGPL-3.0 원문](https://opensource.org/license/agpl-3.0)

라이선스가 없거나 범위가 불분명하면 코드를 볼 수 있다는 사실과 재사용 허락을 구분한다. 설명 자료로 링크하는 것과 소스나 데이터셋을 재배포하는 것은 같은 행위가 아니다. 필요한 허락이 확인되지 않으면 대체 구성요소를 선택하거나 권한을 확인한 뒤 포함한다.

## 실습에서 관리할 다섯 층

| 층 | 기록할 대상 | 확인할 질문 |
|---|---|---|
| 실행 코드 | SDK, 에이전트, 의존성, 컨테이너 | 어떤 버전을 복사·수정·배포하는가? |
| 스킬·프롬프트 | SKILL.md, 스크립트, 템플릿, 예제 | 각 파일의 라이선스와 원저작권이 있는가? |
| 모델 | 가중치, 토크나이저, API | 모델 사용 조건과 API 서비스 조건이 무엇인가? |
| 데이터 | 문서, 웹 자료, 임베딩 원본, 평가 세트 | 수집·저장·재배포·학습 목적의 권한이 있는가? |
| 서비스·브랜드 | 호스팅, 관리형 브라우저, 로고 | 서비스 약관·요금·상표 조건을 따로 확인했는가? |

벡터로 바꾸거나 모델에 넣었다는 이유로 원문 데이터의 사용 조건이 없어지지 않는다. 또한 OSS 라이선스가 허용한다고 API 호출이 무료가 되거나 서비스 계정 사용 조건이 사라지는 것은 아니다.

## 도입과 배포의 검토 절차

먼저 직접 의존성과 그 버전, 사용 목적, 수정 여부, 배포 형태를 원장에 적는다. 다음으로 잠금 파일이나 이미지 목록에서 전이 의존성을 추출하고 누락된 라이선스와 예외를 검토한다. 자동 스캐너는 후보 발견에 유용하지만 모든 파일의 저작권·계약 범위를 판단해 주지는 않는다.

검토 결과에는 구성요소명, 소스 URL, 커밋 또는 패키지 버전, SPDX 또는 확인 불가 사유, 라이선스 파일, NOTICE, 수정 표시, 담당자, 판정일을 남긴다. 배포 전에는 실제 산출물에 필요한 고지가 포함되는지 확인한다. 소스에 고지가 있어도 빌드 과정에서 제외되면 배포물에는 없을 수 있다.

도입 검토에서는 직접 참조한 프로젝트의 LICENSE를 읽고 변경한 파일을 기록한다. 모델·임베딩·저장소·원본 문서를 분리하고 실제 설치 목록을 기준으로 원장을 갱신한다. 미확인 항목은 도입 판단서에 남기며 문서 집필 시점의 이 표를 최종 SBOM으로 제출하지 않는다.

## 본 교재의 저작권

외부 프로젝트 코드를 대량으로 복제하지 않고 구조를 설명하는 자체 서술과 작은 교육 예제를 사용한다. 원문의 이용 조건은 저장소 [LICENSE](../LICENSE)를 따른다. 외부 프로젝트에 링크하거나 해당 라이선스를 설명했다고 교재 전체를 그 라이선스로 재배포하는 권한을 새로 부여하지 않는다.

