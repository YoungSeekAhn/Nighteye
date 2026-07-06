# GM 협력 메일 수발신 이력

> 문서 목적: Gateway Manager(GM) 협력 관련 메일의 발신·수신 이력과 주요 내용을 별도 관리하기 위한 이력관리 문서이다.  
> 관리 기준: 본 문서는 향후 GM 협력 과정에서 발생하는 주요 메일, 질의, 답변, 후속 조치사항을 지속적으로 업데이트한다.  
> 관련 문서: `GM_협력_전체_프레임워크.md`

---

## 1. 문서 개요

본 문서는 SOJ 항공기용 Link 16 데이터링크 체계 개발과 관련하여 Gateway Manager 업체와 수행한 기술협력 메일 수발신 이력을 정리한 것이다.

협력의 주요 목적은 Mission Computer, DLP/Gateway Manager, MIDS-JTRS 단말기 간 연동 구조를 구체화하고, Gateway Manager 적용 가능성, MIDS-JTRS Host Platform Type, 공식 외부 인터페이스, COTS SBC 기반 실행환경, 시험지원 도구, 교육 및 라이선스 조건을 확인하는 것이다.

---

## 2. 메일 이력 요약

| No. | 날짜 | 구분 | 제목/주제 | 주요 내용 | 상태 |
|---:|---|---|---|---|---|
| 1 | 2026-06-23 | 발신 | Request for Technical Information on MIDS-JTRS Host Platform Type and Gateway Manager Integration | NDA 체결 후 최초 기술정보 요청. GM 적용성, MIDS-JTRS Host Platform Type, MC-GM 연동, COTS SBC, 시험지원 도구 등 문의 | 발신 완료 |
| 2 | 2026-07-01 | 수신 | GM 추가 문의 | MC-GM 연동 의도, API/문서 요청 범위, 시뮬레이션/시험지원 요청 범위 등에 대한 GM 측 추가 질문 수신 | 답변 필요 → 완료 |
| 3 | 2026-07-02 | 발신 | Response to Additional Questions on Gateway Manager Integration | GM 추가 질문에 대한 답변. 양방향 인터페이스 의도, GM OS/내부 SW 원격제어 아님, 공식 외부 인터페이스 문서 요청, 시험지원 범위 및 TIGER Tool 사용 계획 설명 | 발신 완료 |

---

## 3. 상세 이력

## 3.1 2026-06-23 최초 발신 메일

### 구분

발신

### 제목

Request for Technical Information on MIDS-JTRS Host Platform Type and Gateway Manager Integration

### 수신자

Mark Darrieulat

### 목적

NDA 체결 이후 최초 기술협력 메일로, SOJ 항공기용 Link 16 데이터링크 체계 개발을 위해 Gateway Manager 소프트웨어의 기술적 적합성과 MIDS-JTRS 연동 가능성을 확인하고자 발신하였다.

### 핵심 문의사항

- Gateway Manager가 지원하는 MIDS-JTRS Host Platform Type
- SOJ 임무에 적합한 Host Platform Type 추천 및 근거
- 적용 가능한 FIM/FOM 및 Link 16 Waveform 버전 호환성
- Gateway Manager 운용을 위한 COTS SBC 및 OS 권장 사양
- Navigation, timing, transmit/receive suppression 연동 방식
- BIM/BOM 처리 범위 및 주요 Link 16 메시지 처리 범위
- Mission Computer interface software와 Gateway Manager 간 권장 인터페이스 방식
- GM 외부 인터페이스 정의를 위한 EICD, ICD, API/SDK, Integration Guide 제공 가능성
- Interface simulator, sample code, test support tool 제공 가능성
- MIDS-JTRS 또는 유사 항공 플랫폼 통합 경험
- 추가 개발, 설정, 포팅 요구사항
- 통합, 검증, 시험 접근방식 및 주요 기술 리스크
- 문서 제공 조건, 수출통제, 제3자 권리, 정부 승인 필요 여부

### 메일 원문

```text
Subject: Request for Technical Information on MIDS-JTRS Host Platform Type and Gateway Manager Integration

Dear Mr. Darrieulat,

My name is [Name/Title] from [Department], [Company].

First of all, thank you for your cooperation in completing the Non-Disclosure Agreement (NDA) between our companies. It is a pleasure to contact you for the first time following the execution of the NDA.

We are currently reviewing the development of a data link system for an SOJ aircraft and would like to evaluate the technical suitability of your Gateway Manager software and its integration feasibility with MIDS-JTRS.

For this program, your company is expected to provide the Gateway Manager software, while the DLP hardware is planned to be implemented using a COTS single-board computer (SBC). We also plan to develop separate interface software to support data exchange between the Mission Computer and the Gateway Manager.

As the MIDS-JTRS Host Platform Type has not yet been determined, we would appreciate your recommendations and any relevant technical information regarding the following:

- MIDS-JTRS Host Platform Types supported by the Gateway Manager
- Recommended Host Platform Type for the SOJ mission and the basis for the recommendation
- Supported host interfaces and compatibility with applicable FIM/FOM and Link 16 Waveform versions
- Recommended COTS SBC and operating system specifications for running the Gateway Manager
- Recommended integration approach for navigation, timing, and transmit/receive suppression functions
- Scope of BIM/BOM processing and major Link 16 message handling supported by the Gateway Manager
- Recommended interface method between the Mission Computer interface software and the Gateway Manager
- Availability of an EICD, ICD, API/SDK, or integration guide defining the Gateway Manager external interface
- Availability of interface simulators, sample code, and test support tools
- Previous integration experience with MIDS-JTRS or similar airborne platforms
- Additional development, configuration, or porting requirements
- Recommended integration, verification, and test approach, including major technical risks

In particular, we intend to develop the Mission Computer interface software based on the official external interface and related documentation provided by your company. Therefore, we would appreciate it if you could also provide a list of available interface documents and development support materials, together with the applicable conditions for their release.

If any part of this inquiry or your response involves third-party proprietary information, export-controlled technical data, or information requiring separate government authorization, please identify the applicable restrictions and specify the extent of information that may be provided.

If there is a separate technical point of contact responsible for these matters, we would appreciate it if you could forward this email or advise us of the appropriate contact.

Thank you in advance for your review and support. We look forward to receiving your technical information and recommendations.

Best regards,

[Your Name]
```

### 후속 관리 포인트

- GM이 제공 가능한 공식 문서 목록 확인 필요
- Host Platform Type 추천 및 근거 확보 필요
- COTS SBC/OS 요구사항 확인 필요
- 시험지원 도구 제공 가능성 확인 필요
- 수출통제 및 문서 제공 조건 확인 필요

---

## 3.2 2026-07-01 GM 추가 문의 수신

### 구분

수신

### 제목/주제

GM 측 추가 문의

### 목적

GM 측에서 최초 문의 내용에 대해 추가 확인이 필요한 사항을 질의하였다. 주요 관심은 Mission Computer와 Gateway Manager 간 연동 의도, API 요청 범위, 시뮬레이션 및 시험지원 요청 범위로 파악된다.

### 수신 문의의 핵심 쟁점

1. Mission Computer interface software와 Gateway Manager 간에 어떤 방식의 인터페이스를 의도하는지
2. Mission Computer가 Gateway Manager를 어느 범위까지 제어하려는 것인지
3. API 요청이 Gateway Manager의 원격제어 API를 의미하는지, 아니면 공식 외부 인터페이스 문서를 의미하는지
4. 시험지원 도구 요청 범위가 GM 외부 인터페이스 시뮬레이터인지, MIDS-JTRS Host Interface 에뮬레이터인지, J-Series 메시지 생성/검증 도구까지 포함하는지
5. 교육, 라이선스, 지원계약을 통한 도구 접근 가능성 확인 필요 여부

### 해석 및 대응 방향

GM 측 추가 문의는 우리의 의도를 명확히 구분해 달라는 성격으로 판단된다. 따라서 답변에서는 다음 사항을 명확히 해야 한다.

- 우리는 Mission Computer interface software와 Gateway Manager 간 양방향 데이터 교환을 의도한다.
- Mission Computer는 Gateway Manager의 OS나 내부 소프트웨어를 원격제어하려는 것이 아니다.
- 제어 범위는 Gateway Manager external interface에서 공식 지원하는 기능으로 제한된다.
- 요청하는 것은 단순 remote-control API가 아니라, MC-GM 간 데이터 교환을 위한 공식 외부 인터페이스 문서 및 개발자료이다.
- J-Series 메시지 생성·주입·해석·검증은 TIGER Tool 사용을 고려하고 있다.
- GM 측에는 Gateway Manager external interface 및 MIDS-JTRS Host Interface 관련 simulator, sample code, logging/replay, fault/timing injection 지원 가능성을 확인하고자 한다.

### 후속 조치

2026-07-02에 GM 추가 문의에 대한 답변 메일을 발신하였다.

---

## 3.3 2026-07-02 추가 문의 답변 발신

### 구분

발신

### 제목

Response to Additional Questions on Gateway Manager Integration

### 목적

GM 측 추가 질문에 대해 우리의 의도와 요청 범위를 명확히 설명하고, 향후 협력 방향을 정렬하기 위해 발신하였다.

### 답변 핵심 내용

- Mission Computer interface software와 Gateway Manager 간 양방향 인터페이스를 구축하고자 함
- Mission Computer가 제공할 데이터:
  - Ownship navigation data
  - Time data
  - External track data
  - Mission/platform status
  - Supported Link 16 control commands
- Gateway Manager가 제공할 데이터:
  - Received Link 16 messages
  - Terminal status
  - Network status
  - Fault information
- Gateway Manager OS 또는 내부 소프트웨어를 원격 접근하거나 직접 제어하려는 의도가 아님
- 제어 범위는 GM external interface에서 공식 지원하는 기능으로 제한된다고 가정함
- 공식 외부 인터페이스 문서 및 개발자료 요청:
  - EICD
  - ICD
  - API/SDK
  - Integration guide
- 시험지원 요청 범위:
  - Gateway Manager external interface simulator
  - MIDS-JTRS Host Interface simulator/emulator
  - Sample code
  - API/SDK examples
  - Logging/replay tools
  - Fault/timing injection capabilities
- J-Series message generation, injection, decoding, validation은 TIGER Tool 사용을 고려 중
- 도구가 formal training, license, support agreement를 통해 제공되는 경우 추천 프로그램 및 조건 안내 요청

### 메일 원문

```text
Subject: Response to Additional Questions on Gateway Manager Integration

Dear Mr. Darrieulat,

First of all, thank you for your prompt and proactive response to our inquiry. Your additional questions are very helpful for clarifying our intended system design and integration approach.

Regarding your first question, our current intent is to establish a bidirectional interface between the Mission Computer interface software and the Gateway Manager.

The Mission Computer interface software would provide ownship navigation and time data, external track data, mission and platform status, and supported Link 16 control commands to the Gateway Manager.

The Gateway Manager would provide received Link 16 messages, terminal and network status, and fault information to the Mission Computer interface software.

At this stage, we assume that any control would be limited to the functions officially supported through the Gateway Manager external interface. The intent is not to remotely access the Gateway Manager operating system or directly control its internal software.

As the detailed interface concept has not yet been finalized, we would appreciate your recommendation on the most appropriate interface method and control scope for this architecture.

Regarding your second question, our request is not limited to an API for remotely controlling the Gateway Manager.

We are seeking the official external interface documentation and development materials required for bidirectional data exchange between the Mission Computer interface software and the Gateway Manager, such as an EICD, ICD, API/SDK, or integration guide.

We would appreciate your guidance on the recommended interface method and the documents or development tools available for this integration.

Regarding your third question, our primary interest is in simulation and test support for both the Gateway Manager external interface and the MIDS-JTRS Host Interface.

For Link 16 J-Series message generation, injection, decoding, and validation, we are currently considering the use of the TIGER Tool. Therefore, our main request is to understand the available support for Gateway Manager and MIDS-JTRS interface simulation, including interface simulators, sample code, API/SDK examples, logging and replay tools, and fault or timing injection capabilities.

If access to these tools or capabilities can be provided through formal training, we would appreciate your recommendation on the most appropriate training program and any applicable licensing or support conditions.

As the system architecture is still under development, we would greatly appreciate any recommendations, corrections, or alternative approaches you may suggest based on your experience with Gateway Manager and MIDS-JTRS integration.

Thank you again for your continued support and cooperation. We look forward to your guidance.

Best regards,

[Your Name]
```

### 후속 관리 포인트

- GM 측이 제안하는 MC-GM 인터페이스 방식 확인
- GM external interface 공식 문서 목록 확보
- API/SDK 또는 integration guide 제공 가능성 확인
- GM external interface simulator 제공 가능성 확인
- MIDS-JTRS Host Interface emulator 제공 가능성 확인
- TIGER Tool과 GM 시험환경의 연계 가능성 확인
- Formal training, license, support agreement 조건 확인

---

## 4. 현재까지의 협력 의도 정리

현재까지의 메일 수발신을 기준으로 볼 때, 우리의 협력 의도는 다음과 같이 정리된다.

우리는 Gateway Manager를 단순 운용 소프트웨어로 검토하는 것이 아니라, SOJ 항공기용 Link 16 데이터링크 체계 안에서 Mission Computer, COTS SBC 기반 DLP, Gateway Manager, MIDS-JTRS 단말기를 통합하기 위한 공식 아키텍처, 인터페이스, 시험환경, 개발지원 체계를 확인하고자 한다.

특히 Mission Computer interface software는 자체 개발 예정이므로, GM 업체가 제공하는 공식 외부 인터페이스 문서, 메시지 정의, 데이터 매핑, API/SDK, sample code, integration guide가 중요하다.

또한 실제 MIDS-JTRS 단말기 확보 전에도 개발 및 사전검증을 진행하기 위해 Gateway Manager external interface simulator와 MIDS-JTRS Host Interface emulator, logging/replay tool, fault/timing injection capability 등 시험지원 환경이 필요하다.

---

## 5. 향후 업데이트 방식

본 문서는 GM 협력 메일 발생 시 다음 형식으로 계속 업데이트한다.

```markdown
## X.X YYYY-MM-DD [발신/수신] 메일 제목 또는 주제

### 구분
발신 또는 수신

### 제목
메일 제목

### 목적
메일 발신/수신 목적

### 핵심 내용
- 주요 내용 1
- 주요 내용 2
- 주요 내용 3

### 원문 또는 요약
```text
메일 원문 또는 핵심 발췌
```

### 후속 조치
- 후속 조치 1
- 후속 조치 2
```

---

## 6. 향후 확인 필요 항목

| No. | 확인 항목 | 필요성 | 상태 |
|---:|---|---|---|
| 1 | GM 지원 Host Platform Type 목록 | SOJ 체계 적용 가능성 판단 | 미확인 |
| 2 | SOJ 임무 권장 Host Platform Type | 초기 아키텍처 결정 | 미확인 |
| 3 | GM external interface 문서 목록 | MC interface software 개발 | 미확인 |
| 4 | EICD/ICD/API/SDK 제공 조건 | 개발자료 확보 | 미확인 |
| 5 | COTS SBC 및 OS 권장 사양 | DLP 하드웨어 선정 | 미확인 |
| 6 | Navigation/timing/suppression 연동 방식 | Link 16 운용 필수 기능 정의 | 미확인 |
| 7 | BIM/BOM 처리 범위 | Host Interface 책임 분담 | 미확인 |
| 8 | GM external interface simulator | MC-GM 사전검증 | 미확인 |
| 9 | MIDS-JTRS Host Interface emulator | 실제 단말기 전 사전검증 | 미확인 |
| 10 | Logging/replay/fault injection 도구 | 시험 자동화 및 오류검증 | 미확인 |
| 11 | TIGER Tool 연계 가능성 | J-Series 메시지 시험환경 구성 | 미확인 |
| 12 | Formal training 및 licensing 조건 | 도구/문서 접근경로 확인 | 미확인 |
| 13 | 수출통제/제3자 제한 | 자료 제공 가능 범위 확인 | 미확인 |

---

## 7. 문서 변경 이력

| 버전 | 날짜 | 변경 내용 | 작성/수정 |
|---|---|---|---|
| v0.1 | 2026-07-06 | 2026-06-23 최초 발신, 2026-07-01 추가문의 수신, 2026-07-02 답변 발신 이력 정리 | ChatGPT |

