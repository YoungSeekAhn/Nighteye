# Gateway Manager 협력 전체 프레임워크

## 1. 협력의 최종 목적

본 협력의 최종 목적은 SOJ 항공기용 Link 16 데이터링크 체계 개발을 위해 Gateway Manager 소프트웨어의 적용 가능성을 검토하고, Mission Computer, DLP/Gateway Manager, MIDS-JTRS 단말기 간 연동 구조를 기술적으로 구체화하는 것이다.

현재 체계에서는 Gateway Manager 소프트웨어는 GM 업체가 제공하고, DLP 하드웨어는 COTS SBC 기반으로 구현하는 것을 고려하고 있다. 또한 Mission Computer와 Gateway Manager 간 데이터 교환을 위해 별도의 Mission Computer interface software를 개발할 계획이다.

따라서 본 협력은 단순히 Gateway Manager 소프트웨어의 기능 확인에 그치지 않고, 다음 사항을 함께 확인하는 것을 목표로 한다.

- Gateway Manager가 지원하는 MIDS-JTRS Host Platform Type 확인
- SOJ 항공기 임무에 적합한 Host Platform Type 추천 확보
- Mission Computer와 Gateway Manager 간 공식 외부 인터페이스 확인
- Gateway Manager와 MIDS-JTRS 단말기 간 Host Interface 구조 확인
- COTS SBC 및 운영체제 적용 가능성 확인
- 항법, 시간, 송수신 억제 신호 연동 방식 확인
- BIM/BOM 및 주요 Link 16 메시지 처리 범위 확인
- 실제 MIDS-JTRS 단말기 확보 전 개발·검증 가능한 시험환경 확인
- 향후 통합, 검증, 시험 단계의 주요 기술 리스크 식별

---

## 2. 우리가 수행하려는 일

우리가 수행하려는 일은 크게 네 가지로 구분된다.

첫째, Mission Computer와 Gateway Manager 간 연동 소프트웨어를 개발하려는 것이다. Mission Computer interface software는 Gateway Manager 외부 인터페이스를 통해 ownship navigation data, time data, external track data, mission/platform status, Link 16 control command 등을 제공하고, Gateway Manager로부터 received Link 16 messages, terminal/network status, fault information 등을 수신하는 역할을 수행한다.

둘째, DLP 하드웨어를 COTS SBC 기반으로 구성하려는 것이다. 따라서 Gateway Manager 소프트웨어가 어떤 하드웨어 사양, 운영체제, 네트워크 환경, 실시간 처리 조건을 요구하는지 확인해야 한다. 이 과정에서 GM 업체의 COTS SBC 및 OS 추천이 필요하다.

셋째, MIDS-JTRS Host Platform Type을 결정하려는 것이다. 현재 Host Platform Type이 확정되지 않았으므로, Gateway Manager가 지원하는 Host Platform Type 목록과 SOJ 항공기 임무에 적합한 추천 Platform Type을 확인해야 한다. 또한 선택된 Platform Type에 따라 적용되는 FIM/FOM, BIM/BOM, TIM/TOM, Link 16 Waveform 버전, Host Interface 동작 방식도 확인해야 한다.

넷째, 실제 MIDS-JTRS 단말기나 실 Link 16 네트워크가 준비되기 전에도 사전 개발과 검증을 수행하려는 것이다. 이를 위해 Gateway Manager 외부 인터페이스 시뮬레이터, MIDS-JTRS Host Interface 에뮬레이터, logging/replay tool, fault/timing injection tool, sample code, API/SDK example, training material 등이 필요하다.

---

## 3. GM 업체에 기대하는 협력 범위

GM 업체에 기대하는 협력은 다음 여섯 개 영역으로 정리할 수 있다.

### 3.1 기술 구조 협력

GM 업체는 Gateway Manager가 MIDS-JTRS와 어떤 방식으로 연동되는지, Mission Computer와는 어떤 외부 인터페이스를 통해 데이터를 교환하는지 설명해 주어야 한다.

확인할 주요 항목은 다음과 같다.

- Gateway Manager의 전체 적용 구조
- Mission Computer–Gateway Manager 연동 구조
- Gateway Manager–MIDS-JTRS Host Interface 구조
- 지원 가능한 Host Platform Type
- SOJ 항공기 임무에 적합한 Host Platform Type 추천
- Gateway Manager의 운용 개념
- Gateway Manager가 처리하는 Link 16 기능 범위
- Gateway Manager와 Host/DLP의 책임 분담

이 단계의 핵심 질문은 다음과 같다.

> SOJ 항공기 Link 16 체계에서 Mission Computer, DLP/Gateway Manager, MIDS-JTRS 단말기를 어떤 구조로 연동하는 것이 기술적으로 가장 적절한가?

---

### 3.2 공식 인터페이스 문서 제공

우리는 Mission Computer interface software를 자체 개발할 계획이므로, GM 업체로부터 공식 외부 인터페이스 자료를 확보해야 한다.

요청 대상은 다음과 같다.

- EICD
- ICD
- API/SDK 문서
- Integration Guide
- Message Definition
- Data Mapping Document
- Sample Interface Description
- Configuration Guide
- Timing and Status Interface Description
- Host Interface 관련 문서
- Gateway Manager external interface document list

이 단계의 핵심 질문은 다음과 같다.

> Mission Computer interface software를 개발하기 위해 어떤 공식 문서와 개발 자료를 제공받을 수 있으며, 제공 조건은 무엇인가?

---

### 3.3 Mission Computer–Gateway Manager 연동 협력

Mission Computer와 Gateway Manager 사이에는 양방향 데이터 교환이 필요하다.

Mission Computer interface software가 Gateway Manager로 제공할 것으로 예상되는 데이터는 다음과 같다.

- Ownship navigation data
- Time data
- External track data
- Mission status
- Platform status
- Supported Link 16 control commands
- 송신 대상 메시지 또는 Gateway Manager가 처리할 입력 데이터

Gateway Manager가 Mission Computer interface software로 제공할 것으로 예상되는 데이터는 다음과 같다.

- Received Link 16 messages
- Terminal status
- Network status
- Synchronization status
- BIT/fault information
- Gateway Manager processing status
- 수신 메시지 변환 결과
- 오류 또는 상태 알림

여기서 중요한 점은 Mission Computer가 Gateway Manager의 운영체제나 내부 소프트웨어를 원격 제어하려는 것이 아니라는 점이다. 제어 범위는 Gateway Manager 외부 인터페이스에서 공식적으로 지원하는 기능으로 제한된다.

이 단계의 핵심 질문은 다음과 같다.

> Mission Computer와 Gateway Manager 간 양방향 데이터 교환은 어떤 인터페이스 방식으로 구현하는 것이 적절하며, 공식적으로 허용되는 제어 범위는 어디까지인가?

---

### 3.4 MIDS-JTRS Host Interface 협력

Gateway Manager는 MIDS-JTRS 단말기와 연동되어야 하므로, GM 업체가 지원하는 MIDS-JTRS Host Interface 범위를 확인해야 한다.

확인할 주요 항목은 다음과 같다.

- MIDS-JTRS Host Interface 지원 범위
- Host Platform Type별 차이
- FIM/FOM 적용 범위
- BIM/BOM 처리 범위
- TIM/TOM 또는 이에 상응하는 메시지 처리 범위
- Link 16 Waveform 버전 호환성
- Terminal initialization 처리
- Terminal readiness 처리
- Network status 처리
- Synchronization status 처리
- BIT/fault indication 처리
- Host control response 처리

이 단계의 핵심 질문은 다음과 같다.

> Gateway Manager는 선택된 MIDS-JTRS Host Platform Type에 대해 어떤 Host Interface 기능을 지원하며, Mission Computer/DLP가 직접 처리해야 하는 부분은 무엇인가?

---

### 3.5 시험지원 및 시뮬레이션 협력

실제 MIDS-JTRS 단말기 또는 실 Link 16 네트워크가 준비되기 전에도 개발과 검증을 진행해야 하므로, 시뮬레이션과 시험지원 도구가 중요하다.

요청할 시험지원 범위는 다음과 같다.

- Gateway Manager external interface simulator
- MIDS-JTRS Host Interface emulator
- Sample interface application
- API/SDK examples
- Message logger
- Message capture tool
- Replay tool
- Fault injection capability
- Timing injection capability
- Timeout/retry/invalid data 시험 기능
- Automated test scripts
- Test cases
- Configuration and message mapping tools
- Training material

J-Series 메시지 생성, 주입, 해석, 검증은 TIGER Tool 사용을 고려하고 있다. 따라서 GM 업체에는 J-Series 도구 자체보다는 Gateway Manager 및 MIDS-JTRS interface simulation, logging, replay, fault/timing injection, sample code, API/SDK example 등에 대한 지원 가능성을 확인하는 것이 핵심이다.

이 단계의 핵심 질문은 다음과 같다.

> 실제 MIDS-JTRS 단말기 없이 Mission Computer–Gateway Manager–MIDS-JTRS Host Interface 경로를 어디까지 사전 검증할 수 있으며, 이를 위해 어떤 도구와 교육이 제공 가능한가?

---

### 3.6 교육, 라이선스, 기술지원 협력

일부 도구나 문서는 제품 기본 제공이 아니라 정식 교육, 별도 라이선스, 기술지원 계약, 정부 승인 또는 수출통제 조건에 따라 제공될 수 있다.

따라서 다음 사항을 확인해야 한다.

- Gateway Manager 관련 공식 교육 과정
- Integration training 과정
- MIDS-JTRS Host Interface 관련 교육
- Tool 사용 교육
- Simulator 또는 test tool 제공 조건
- API/SDK 제공 조건
- 문서 제공 조건
- 라이선스 조건
- 유지보수 및 기술지원 조건
- 수출통제 또는 제3자 권리 제한
- 정부 승인 필요 여부

이 단계의 핵심 질문은 다음과 같다.

> 필요한 문서, 도구, 교육, 기술지원은 어떤 조건에서 제공 가능하며, 우리 체계 개발 일정에 맞추어 어떤 협력 경로를 선택해야 하는가?

---

## 4. 협력 단계별 진행 프레임워크

### Phase 1. 기술 범위 정렬

목적은 양측이 이해하는 체계 구조와 협력 범위를 맞추는 것이다.

주요 활동은 다음과 같다.

- SOJ 항공기 Link 16 체계 개념 설명
- Mission Computer–DLP/Gateway Manager–MIDS-JTRS 구성 설명
- COTS SBC 기반 DLP 구성 의도 설명
- Mission Computer interface software 자체 개발 의도 설명
- GM 업체가 이해한 구조와 우리의 구조가 일치하는지 확인
- GM 업체의 권장 아키텍처 수신

산출물은 다음과 같다.

- Initial architecture alignment note
- GM-recommended system architecture
- 주요 기술 질의응답 목록
- 협력 범위 정의서 초안

---

### Phase 2. Host Platform Type 및 적용 구조 결정

목적은 MIDS-JTRS Host Platform Type을 결정하기 위한 근거를 확보하는 것이다.

주요 활동은 다음과 같다.

- GM이 지원하는 Host Platform Type 목록 확인
- SOJ 임무에 적합한 Host Platform Type 추천 요청
- Platform Type별 장단점 확인
- FIM/FOM 및 Waveform 호환성 확인
- BIM/BOM 처리 범위 확인
- Host Interface 차이 확인
- 향후 개발 영향성 확인

산출물은 다음과 같다.

- Host Platform Type comparison
- Recommended Host Platform Type
- Host Interface impact assessment
- FIM/FOM compatibility matrix
- BIM/BOM responsibility matrix

---

### Phase 3. Mission Computer–Gateway Manager 외부 인터페이스 정의

목적은 Mission Computer interface software 개발에 필요한 공식 인터페이스 정보를 확보하는 것이다.

주요 활동은 다음과 같다.

- GM external interface 문서 목록 확보
- EICD/ICD/API/SDK 제공 가능성 확인
- 송수신 데이터 목록 정의
- 메시지 포맷 및 필드 정의 확인
- 데이터 매핑 확인
- 상태/고장/제어 메시지 확인
- 시간, 순서, freshness, timeout, retry 요구사항 확인
- Mission Computer와 Gateway Manager 간 책임 범위 정의

산출물은 다음과 같다.

- MC–GM Interface Definition
- Data exchange matrix
- Message mapping table
- Control scope definition
- Error handling and timing requirement
- Interface document release plan

---

### Phase 4. DLP 하드웨어 및 실행환경 검토

목적은 Gateway Manager를 COTS SBC 기반 DLP 하드웨어에서 운용할 수 있는지 확인하는 것이다.

주요 활동은 다음과 같다.

- GM 권장 COTS SBC 사양 확인
- CPU, memory, storage, network requirement 확인
- OS 및 runtime requirement 확인
- Real-time performance requirement 확인
- Redundancy 또는 reliability 요구사항 확인
- Airborne 환경 적용 시 고려사항 확인
- Porting/configuration 필요성 확인

산출물은 다음과 같다.

- COTS SBC requirement
- OS compatibility report
- Gateway Manager deployment concept
- Porting/configuration requirement
- DLP hardware risk assessment

---

### Phase 5. 항법, 시간, 송수신 억제 연동 방식 정의

목적은 Link 16 운용에 필수적인 항법, 시간동기, 송수신 억제 기능의 연동 구조를 확정하는 것이다.

주요 활동은 다음과 같다.

- Ownship navigation data 입력 방식 확인
- Time data/TOD 입력 방식 확인
- 1PPS 또는 외부 시간 기준 연동 방식 확인
- Time Figure of Merit 처리 방식 확인
- GPS/INS 연동 책임 범위 확인
- Transmit suppression 처리 방식 확인
- Receive suppression 또는 blanking 처리 방식 확인
- Mission Computer, DLP, Gateway Manager, MIDS-JTRS 간 신호 분담 확인

산출물은 다음과 같다.

- Navigation interface concept
- Timing interface concept
- Suppression signal interface concept
- Time synchronization responsibility matrix
- Integration risk list

---

### Phase 6. 시험환경 및 시뮬레이션 체계 구축

목적은 실제 MIDS-JTRS 단말기 없이 사전 개발과 검증을 가능하게 하는 것이다.

주요 활동은 다음과 같다.

- GM external interface simulator 확보 여부 확인
- MIDS-JTRS Host Interface emulator 확보 여부 확인
- Logging/replay tool 확보 여부 확인
- Fault/timing injection capability 확인
- Sample code/API example 확보
- TIGER Tool과 GM 시험환경 간 연계 가능성 확인
- PPLI, external track, received message, status/fault 처리 시험 시나리오 정의

산출물은 다음과 같다.

- Pre-integration test environment concept
- Simulator/tool availability matrix
- Test scenario list
- Test data set
- Logging and replay plan
- Fault injection test plan
- Training and tool access plan

---

### Phase 7. 통합, 검증, 시험 계획 수립

목적은 실제 체계 통합 전 주요 기술 리스크를 낮추고 단계별 검증 계획을 수립하는 것이다.

주요 활동은 다음과 같다.

- MC–GM 단위 연동시험 계획
- GM–MIDS-JTRS Host Interface 시험 계획
- End-to-end message processing 시험 계획
- Timing/freshness 시험 계획
- Error/fault handling 시험 계획
- BIT/status 시험 계획
- Live terminal integration 전 사전 검증 항목 정의
- 실제 단말기 연동 후 검증 항목 정의

산출물은 다음과 같다.

- Integration and verification plan
- Test readiness criteria
- Risk-based test matrix
- End-to-end verification scenario
- Terminal integration checklist
- Technical risk mitigation plan

---

## 5. 협력에서 반드시 명확히 해야 할 책임 분담

협력 과정에서 가장 중요한 것은 책임 분담이다. 특히 Gateway Manager가 어디까지 처리하고, 우리가 개발할 Mission Computer interface software와 DLP 하드웨어가 어디까지 담당해야 하는지 명확히 해야 한다.

### 5.1 Mission Computer 책임

- 임무 데이터 생성
- Ownship navigation data 제공
- Time data 제공 또는 전달
- External track data 제공
- Mission/platform status 제공
- 운용자 또는 임무 기반 Link 16 control command 생성
- 수신 Link 16 데이터 활용
- 전술상황 표시 또는 임무처리

### 5.2 Mission Computer interface software 책임

- Mission Computer 데이터와 GM external interface 간 변환
- GM으로 송신할 메시지 생성
- GM으로부터 수신한 메시지 해석
- 데이터 유효성 확인
- Timeout/freshness 처리
- 상태/고장 정보 전달
- 로그 및 진단 데이터 수집
- GM 공식 외부 인터페이스 준수

### 5.3 Gateway Manager 책임

- MIDS-JTRS Host Interface 처리
- Link 16 메시지 처리 지원
- Terminal/network status 관리
- BIT/fault 정보 제공
- Mission Computer와의 외부 인터페이스 제공
- Link 16 메시지 매핑 또는 변환 지원
- Host Platform Type에 따른 interface abstraction 제공
- 지원 가능한 Link 16 control function 처리

### 5.4 MIDS-JTRS Terminal 책임

- Link 16 waveform 처리
- RF 송수신
- TDMA network participation
- Terminal initialization
- Synchronization
- Network entry
- BIT/fault reporting
- Host Interface 메시지 송수신

### 5.5 GM 업체 책임

- Gateway Manager 기능 설명
- 지원 Host Platform Type 추천
- 공식 문서 제공
- Interface guide 제공
- API/SDK 또는 sample code 제공 가능성 확인
- Simulator/test tool 제공 가능성 확인
- Training/support 조건 안내
- 수출통제/제3자 제한사항 안내
- 기술 리스크 및 대안 제시

---

## 6. 주요 협력 질문 체계

GM 업체와의 후속 협의는 다음 질문 체계를 기준으로 진행하는 것이 좋다.

### 6.1 Architecture Questions

- What is the recommended architecture for integrating Mission Computer, Gateway Manager, and MIDS-JTRS for an SOJ aircraft?
- Which functions should be handled by the Mission Computer interface software, Gateway Manager, and MIDS-JTRS terminal respectively?
- Are there any recommended architecture alternatives based on your previous integration experience?

### 6.2 Host Platform Type Questions

- Which MIDS-JTRS Host Platform Types are supported by Gateway Manager?
- Which Host Platform Type do you recommend for the SOJ mission?
- What is the basis for this recommendation?
- What are the impacts of Host Platform Type selection on FIM/FOM, BIM/BOM, TIM/TOM, and host message processing?

### 6.3 External Interface Questions

- What official external interface does Gateway Manager provide for Mission Computer integration?
- Is an EICD, ICD, API/SDK, or integration guide available?
- What data can be exchanged through the external interface?
- What control functions are officially supported?
- What are the timing, validity, timeout, retry, and fault handling requirements?

### 6.4 Hardware and OS Questions

- What COTS SBC specifications are recommended for Gateway Manager?
- Which operating systems are supported?
- Are there any real-time or network performance requirements?
- Is additional porting or configuration required?

### 6.5 Navigation, Timing, and Suppression Questions

- How should ownship navigation data be provided to Gateway Manager?
- How should time data and external time reference be integrated?
- How are Time Figure of Merit and timing validity handled?
- How should transmit and receive suppression signals be integrated?
- Which functions are handled by Gateway Manager and which functions must be handled externally?

### 6.6 Simulation and Test Questions

- Is a Gateway Manager external interface simulator available?
- Is a MIDS-JTRS Host Interface emulator available?
- Are sample applications, API examples, or test scripts available?
- Are logging, replay, fault injection, and timing injection tools available?
- Can these tools be provided through training, license, or support agreement?
- How can TIGER Tool be used together with Gateway Manager integration testing?

### 6.7 Documentation and Release Questions

- What documents are available after NDA execution?
- What documents require additional approval?
- Are any documents subject to export control?
- Are any materials restricted by third-party proprietary rights?
- What is the recommended document release process?

---

## 7. 협력 산출물 목록

GM 업체와의 협력을 통해 최종적으로 확보해야 할 산출물은 다음과 같다.

### 7.1 기술자료 산출물

- Gateway Manager product technical overview
- Supported MIDS-JTRS Host Platform Type list
- Recommended Host Platform Type for SOJ mission
- Gateway Manager external interface document list
- MC–GM interface description
- GM–MIDS-JTRS Host Interface description
- FIM/FOM compatibility information
- BIM/BOM processing scope
- Link 16 message handling scope
- Navigation/timing/suppression integration guide
- COTS SBC/OS recommendation
- Configuration/porting requirement

### 7.2 개발지원 산출물

- EICD
- ICD
- API/SDK
- Integration guide
- Sample code
- Sample application
- Message mapping table
- Configuration file examples
- Development environment guide

### 7.3 시험지원 산출물

- GM external interface simulator
- MIDS-JTRS Host Interface emulator
- Logging tool
- Capture/replay tool
- Fault injection tool
- Timing injection tool
- Automated test scripts
- Test procedure examples
- Training material

### 7.4 사업/계약 관련 산출물

- Document release condition
- Tool license condition
- Training program recommendation
- Technical support condition
- Export control restriction
- Government authorization requirement
- Third-party proprietary restriction

---

## 8. 협력 리스크와 관리 방향

### 8.1 Host Platform Type 미확정 리스크

Host Platform Type이 확정되지 않으면 FIM/FOM, BIM/BOM, Host Interface 처리 방식, 시험환경 구성이 모두 지연될 수 있다.

관리 방향은 GM 업체로부터 SOJ 임무에 적합한 추천 Platform Type과 근거를 조기에 확보하는 것이다.

### 8.2 외부 인터페이스 문서 확보 지연 리스크

Mission Computer interface software 개발은 GM 외부 인터페이스 문서에 의존한다. 문서 확보가 지연되면 소프트웨어 개발도 지연된다.

관리 방향은 문서 목록, 제공 조건, 수출통제 여부, 승인 절차를 조기에 확인하는 것이다.

### 8.3 COTS SBC 적용성 리스크

Gateway Manager가 특정 OS, hardware, network, performance 조건을 요구할 수 있다. COTS SBC 선정이 잘못되면 포팅 또는 성능 문제가 발생할 수 있다.

관리 방향은 GM 권장 하드웨어/OS 사양을 먼저 확보한 후 DLP 하드웨어를 결정하는 것이다.

### 8.4 시험환경 부재 리스크

실제 MIDS-JTRS 단말기 확보 전 시험환경이 없으면 연동 소프트웨어 검증이 지연된다.

관리 방향은 GM external interface simulator와 MIDS-JTRS Host Interface emulator 확보 가능성을 우선 확인하는 것이다.

### 8.5 Control Scope 오해 리스크

Mission Computer가 Gateway Manager의 OS나 내부 소프트웨어를 직접 제어하려는 것으로 오해될 수 있다.

관리 방향은 제어 범위가 Gateway Manager external interface에서 공식 지원하는 기능으로 제한된다는 점을 명확히 설명하는 것이다.

### 8.6 J-Series 시험 범위 혼선 리스크

J-Series 메시지 생성·주입·해석 도구와 Gateway Manager 인터페이스 시험 도구의 역할이 혼동될 수 있다.

관리 방향은 J-Series message generation/analysis는 TIGER Tool 사용을 고려하고 있으며, GM 업체에는 GM/MIDS-JTRS interface simulation과 logging/replay/fault injection 지원을 요청한다는 점을 구분하는 것이다.

---

## 9. 협력 추진 전략

본 협력은 다음 순서로 추진하는 것이 적절하다.

1. GM 업체와 체계 아키텍처 인식 정렬
2. 지원 가능한 MIDS-JTRS Host Platform Type 확인
3. SOJ 임무에 적합한 Host Platform Type 추천 확보
4. Gateway Manager external interface 문서 목록 확보
5. Mission Computer–Gateway Manager 데이터 교환 범위 정의
6. COTS SBC 및 OS 권장 사양 확인
7. Navigation, timing, suppression 연동 방식 확인
8. GM external interface simulator 및 MIDS-JTRS Host Interface emulator 제공 가능성 확인
9. TIGER Tool과의 시험 연계 개념 정리
10. 교육, 라이선스, 기술지원 조건 확인
11. 통합·검증·시험 계획 수립
12. 주요 기술 리스크와 대안 정리

---

## 10. 한 문장으로 정리한 협력 프레임워크

본 협력은 SOJ 항공기용 Link 16 데이터링크 체계 개발을 위해 Gateway Manager의 적용 가능성, MIDS-JTRS Host Platform Type, Mission Computer 외부 인터페이스, COTS DLP 실행환경, 항법·시간·송수신 억제 연동, 그리고 실제 단말기 확보 전 사전검증을 위한 시뮬레이션·시험지원 체계를 GM 업체와 공동으로 구체화하는 기술협력이다.

---

## 11. 실무 관리용 3개 협력 트랙

실무적으로는 이 프레임워크를 기준으로 GM 협력을 3개 트랙으로 나누어 관리하는 것이 적절하다.

| 트랙 | 목적 | 핵심 질문 |
|---|---|---|
| Architecture Track | 체계 구조 확정 | MC–GM–MIDS-JTRS를 어떻게 연결할 것인가 |
| Interface Track | 개발 가능 정보 확보 | MC interface software 개발에 필요한 문서/API는 무엇인가 |
| Test Support Track | 사전검증 환경 확보 | 실제 단말기 없이 어디까지 시험할 수 있는가 |

가장 중요한 협력 포인트는 다음과 같다.

> 우리는 Gateway Manager를 단순히 사용하는 것이 아니라, SOJ 항공기 체계 안에서 Mission Computer, COTS 기반 DLP, MIDS-JTRS 단말기와 함께 통합하기 위해 공식 인터페이스, 권장 아키텍처, Host Platform Type, 시험지원 환경을 GM 업체와 함께 정의하려는 것이다.
