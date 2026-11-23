# NW 단어장 사실 검토 (중간 보고, 2026-11-09)

상태: 레이아웃 작업(한 화면, 목차, 알아요/몰라요 제거)은 반영 완료. 아래 사실 오류는 **찾아만 둔 것이고 아직 `_data/overrides/nw.json`에 반영하지 않음**.
분류: A 사실 오류 / B 구버전 / C 모호·참고 / D 파싱 깨짐

## A. 사실 오류 (수정 필요)
| 토픽 | PDF 내용 | 바른 내용 | 근거 |
|---|---|---|---|
| NW_026 DNS | Domain Name **Server** | Domain Name **System** | RFC 1034/1035 |
| NW_032 Multicast | 정의 "모든 사용자에게" 전달 / 키워드 "225~239: 라우팅" | 그룹에 가입한 수신자에게만 전달(모두에게는 브로드캐스트). 224.0.0.0/24는 링크 로컬 예약(라우팅 안 됨), 239/8은 관리 범위(사설) | RFC 5771, RFC 2365 |
| NW_041 Transport | 수신측이 CRC로 오류 프레임 재전송 요청 | TCP는 **체크섬** 사용, NAK 없이 ACK·타임아웃·3 dup ACK로 재전송 (CRC는 2계층) | RFC 9293 |
| NW_043 Data Link | 흐름제어(ARQ) | ARQ는 오류제어. 흐름제어는 Stop-and-Wait·Sliding Window | Forouzan, Tanenbaum |
| NW_046 TCP | 정의 "다수 프로토콜이 모인 4계층 프로토콜 집합" | TCP 자체는 연결지향·신뢰성 전송 프로토콜 하나(집합은 TCP/IP 스위트) | RFC 9293 |
| NW_056 VLSM | "RFC 1878이 VLSM 표준" / "C급 네트워크(128.3.2.0)" | RFC 1878은 정보용 서브넷 표(VLSM 개념은 RFC 1009), 128.x는 **B 클래스** | RFC 1009, 1878 |
| NW_059 단편화 | "IPv4 MTU 최소 권고값 576" | IPv4 최소 MTU는 68바이트, 576은 모든 호스트가 받아야 하는 재조립 크기. IPv6 최소 MTU 1280 | RFC 791, RFC 8200 |
| NW_062 IGMP | 호스트가 가입할 때 "멤버십 **문의**" 전송 | 가입할 때는 **Membership Report**, Query는 라우터가 보냄 | RFC 2236, RFC 3376 |
| NW_071 QUIC | 키워드 DTLS | DTLS가 아니라 **TLS 1.3 내장** | RFC 9001 |
| NW_082·NW_119 V2X | V2N = Vehicle to Nomadic device | V2N = Vehicle-to-**Network** | 3GPP TS 22.185 |
| NW_085_02 CAN | Bosch 1985년 개발 | 1983년 개발 시작, **1986년** SAE에서 발표 | Bosch, ISO 11898 |
| NW_099 Wi-Fi 8 | 최대속도 100Gbps | 최대 속도는 Wi-Fi 7과 같음. 목표는 Wi-Fi 7 대비 처리량 25%↑(같은 SINR), 95% 지연 25%↓, MPDU 손실 25%↓ | IEEE P802.11bn PAR |
| NW_101 WPA3 | "WPA 단점 보완해 AES 적용", "EAP 도입" | AES-CCMP·EAP는 WPA2부터. WPA3는 SAE·PMF 필수·192비트 모드(GCMP-256, P-384) | Wi-Fi Alliance WPA3 Spec |
| NW_106 CoAP | 물리계층 6LoWPAN | 물리/MAC은 IEEE 802.15.4, 6LoWPAN은 적응 계층 | RFC 7252, RFC 4944 |
| NW_127 터널링 | "수신자 외에는 알아볼 수 없게" | 터널링은 **캡슐화**이며 암호화는 필수가 아님(6in4·GRE). 기밀성은 IPsec 등이 담당 | RFC 4213, RFC 2784 |
| NW_181 PS-LTE | HSS = Home Subscriber **System** / Rel-12 2015.12 freezing | Home Subscriber **Server** / Rel-12는 2015년 3월 freeze | 3GPP |
| NW_184 RAN Sharing | 2021년 7월 전국 재난망 구축 | 2021년 3월 구축 완료, **5월 14일** 개통 | 행정안전부 2021.5.14 보도자료 |
| NW_185 5G | 체감 전송속도 100~1,000Mbps | IMT-2020 요구치는 **100Mbps** | ITU-R M.2410 |
| NW_188 NSA/SA | "두 구조 모두 단말이 4G·5G 동시 지원" | NSA는 LTE 앵커+NR(EN-DC), SA는 NR+5GC 단독 | 3GPP TS 37.340 |
| NW_206 내외부라우팅 | IGP "(Multicast)", EGP "(Unicast)" 표기 | 해당 구분은 근거 없음, 삭제 | RFC 4271 |
| NW_211 OSPF | 1990년 제정 / 메트릭에 Hop·Delay·Throughput 등 | OSPFv1 RFC 1131(1989), v2 RFC 2328. 메트릭은 **Cost**(참조 대역폭/인터페이스 대역폭) | RFC 2328 |
| NW_212_01 STP | Spinning Tree | **Spanning** Tree (IEEE 802.1D) | IEEE 802.1D |
| NW_240 O-RAN | O-DU를 "분배 역할"로, RRC/PDCP를 별도 요소로 설명 | O-DU = Distributed Unit(RLC/MAC/High-PHY), RRC/PDCP는 O-CU 기능 | O-RAN Alliance WG1 |
| NW_276 IBN | IETF NMRG | NMRG는 **IRTF** 연구 그룹(RFC 9315) | RFC 9315 |

## B. 구버전 (최신화 필요)
- NW_049: RTO = 2×RTT, 단순 EWMA → 현재는 RTO = SRTT + 4·RTTVAR, 최소 1초 (RFC 6298)
- NW_064 SCTP: RFC 4960 → **RFC 9260** (2022), 키워드 "HEATBEAT" 오타(D)
- NW_066 RARP: 현재는 DHCP로 대체 (RFC 903, 사실상 폐기)
- NW_069 DHCP: RFC 1541 → **RFC 2131** (1997)
- NW_071 QUIC: "IETF 표준 제안 계획" → **RFC 9000**(2021) 표준화, HTTP/3은 RFC 9114. 이제 QUIC은 약어가 아님
- NW_073 MPTCP: RFC 8684 (MPTCP v1)
- NW_082·NW_084·NW_119 V2X/WAVE: 국내 C-ITS는 2023년 12월 12일 **LTE-V2X 단일 방식**으로 결정됨(과기정통부·국토부). 미국 FCC는 2020년에 5.9GHz 상위 30MHz를 C-V2X에 배정. 후속 표준은 802.11bd(NGV)와 NR-V2X(Rel-16)
- NW_088 WLAN: WEP는 폐기 → WPA2/WPA3. 정의의 "OFMD"는 OFDM 오타(D)
- NW_107 MQTT: MQTT 5.0(OASIS 2019), ISO/IEC 20922
- NW_108 XMPP: RFC 3920/3921 → **RFC 6120/6121**
- NW_136/137 혼잡제어: AQM은 CoDel·PIE(RFC 7567), 리눅스 기본 CUBIC(RFC 9438), BBR
- NW_140 MPLS: CR-LDP 폐기(RFC 3468) → RSVP-TE. "ERP"는 ERO 오타(D)
- NW_142 QoE: PESQ → POLQA (ITU-T P.863)
- NW_147 Bluetooth: 최신은 6.0(2024, Channel Sounding). Mesh는 5.0이 아닌 별도 Mesh Profile. "기존 장비와 호환 불가"는 틀림(하위 호환, 신기능만 못 씀)
- NW_167 CA: Rel-10은 CC 최대 5개, Rel-13부터 **32개**까지 확장. "Infra-band"는 Intra-band 오타(D)
- NW_188: 국내 SA 상용화는 2021년 7월(KT)부터
- NW_189 MEC: ETSI가 2017년 Multi-access Edge Computing으로 이름 바꿈
- NW_191 6G: ITU-R M.2160(IMT-2030, 2023) 6대 사용 시나리오 추가 필요
- NW_192_0/1 이음5G: 4.7GHz(100MHz) 대역은 이미 공급됨("6GHz 이하 추후 검토"는 구버전)
- NW_197 망중립성: 미국은 2017년 폐지 후 2024년 복원했으나 2025년 1월 제6순회항소법원이 무효화함
- NW_199 디지털세: 필라2(최저한세 15%) 국내 시행은 2024년. 2025년 6월 G7이 미국 기업을 IIR/UTPR에서 빼는 side-by-side에 합의했고, 필라1은 사실상 중단됨
- NW_203/206 IGRP: 단종(EIGRP로 대체)
- NW_212_01: RSTP(802.1w)와 MSTP(802.1s, 802.1Q로 통합) 추가
- NW_234 OpenFlow: Header/Counter/Action은 1.0 기준. 1.1 이후는 Match/Priority/Counters/Instructions
- NW_238 OPNFV: 2021년 **Anuket**으로 통합(LF Networking)
- NW_275 SATIN: NTN은 Rel-17(2022)에서 표준화됨

## C. 모호·참고 (메모만)
NW_001 cross-entropy 표현 부정확 / NW_004_01 비교표 문장 뒤섞임(D 성격) / NW_012 "K>15"는 교재 예시(802.11은 retry limit 사용) / NW_031_02 NOMA는 5G NR 표준에 미채택 / NW_042 ISO/IEC 8208(X.25) 키워드 부적절 / NW_065 ARP 계층 논란(2.5계층) / NW_079 "스스로 차로 변경"은 V2V 기능 아님 / NW_083 국내 DSRC(5.8GHz 하이패스)와 미국 DSRC(5.9GHz) 구분 / NW_133 WFQ 확장성 문제의 원인은 플로우별 상태 / NW_150 NFC "해킹 원천 차단"은 과장(릴레이 공격) / NW_178 LTE-M(해상)과 LTE-M(Cat-M1 IoT) 명칭 혼동 주의 / NW_192_1 "표준 보안 취약점에 노출 안 됨"은 틀림(3GPP 5G 그대로 씀) / NW_198 대상 사업자 수는 연도별로 다름 / NW_201 Push/Pull 설명이 뒤섞임 / NW_212_00 EIGRP는 MTU를 메트릭 계산에 쓰지 않음 / NW_213과 NW_222 중복

## D. 파싱 깨짐·오타
NW_023_00(HTTP/PDA 문장 섞임), NW_073 제목 MTCP→MPTCP, NW_072 VRRS/HSRP 명칭, NW_132 QoS 요소 표, NW_150 동작방식 표, NW_187 "NR-MINO"→NR-MIMO, NW_190_00 "3Lt", NW_191 "1Tbs", 이 밖에 원문 발췌 bullet 다수(이제 기본 화면에서는 숨기고 "원문 발췌 보기"에서만 보임)

## ST(통계) 검토 메모
- ST_005: 원문 Precision(정확도) → 정밀도로 정정(정확도=Accuracy 구분)
- ST_014: probability "destiny" function → density로 정정
- ST_030/ST_031_00 가설검정 중복 토픽을 ST_030으로 통합
- ST_019_02: 중심극한정리로 정리(t/z 검정 비교는 ST_019에 서술)
- ST 리뷰: PDF 표·그림 키워드 반영(필수/참고 추가 23토픽·제거 23토픽·사실/표현 정정 14토픽). ST_043 원문의 VIF=1/(1−r), "결정계수 높아 과적합" → VIF=1/(1−Rj²), 계수 분산 증가로 정정. ST_042_01 이상치 유형을 원문 4유형(점·구간·패턴·추세)으로 정리

## SW 키워드 사실 검수 (2026-11-10)
- SW_261 임치제도: 사용자(수치인) → 사용자(이용자), 수치인=임치기관(협력재단·한국저작권위원회)
- SW_199 12207(1995): 224개 작업 → 232개 작업
- SW_212 McCabe: V(G)=영역 수+1 → 닫힌 영역 수+1
- SW_160 스모크: 회귀 테스트 부분집합 → 인수 테스트 부분집합(새니티가 회귀 부분집합)
- SW_153_1 알파·베타: 근거 없는 완료율(70~90%·90~95%) 삭제 → 통제/비통제 환경
- SW_194 25010 두음: 원문 두음(기신사효유이 + 보호)으로 복원
- SW_037/038/040: 불확실한 조문 번호(구 SW산업진흥법 제20조, 국가계약법 시행규칙 제84조, 진흥법 제50조-원격지) 제거
- SW_100/101/124_1/169_02/183/234/278: 사소한 예시·중복·부정확 키워드 교체(PageMaker·토핑, 글렌포드 마이어스, 역공학 중복, SWEBOK KA 정리 등)
- 약어 문맥 풀이: 41토픽 gloss 추가(ADR·ISP·LSP·MVC·MVP·OSS·PIM·PSM·TPS·SAM·PPP·EDM 등), 다의 약어 glossary 목록화

## DS(자료구조) 신규 도메인 — 원문 대비 바로잡은 사항
- DS_004 우선순위 큐: 힙 구현 복잡도 O(n log n) → 연산당 O(log n)(n개 처리 시 O(n log n))
- DS_009 이진 탐색 트리: 성질 '완전 이진 트리' 삭제(BST는 완전 이진 트리일 필요 없음)
- DS_012 B* 트리: '모든 키·레코드가 리프에 존재'는 B+ 트리 설명 → 2/3 채움·형제 재분배로 정정
- DS_013 수식 트리: 7+4*2-1의 후위식 74+2*1- → 742*+1-
- DS_015 2-3 트리: 'binary search tree' → 다진(차수 3) 탐색 트리
- DS_017 힙: '각 노드는 유일한 키' → 중복 키 허용
- DS_018 T-트리: LUB = Lowest Upper Bound → Least Upper Bound
- DS_007 원형 연결 리스트: 장점(O(1) 삽입)은 테일 포인터 유지 전제임을 명시

## AL(알고리즘) 신규 도메인 — 원문 대비 바로잡은 사항
- AL_035 대기행렬 M/M/1 톨게이트 사례: 서비스율 μ = 60/14 → 60/15 = 4대/분으로 정정, 누락된 L·W·Wq 값을 계산해 보충(L = 1대, W = 30초, Wq = 15초). "시간당 240대 이상이 아닌 경우 증설 불필요" 문장은 ρ → 1(시간당 240대 근접) 시 대기 급증으로 해석을 명확화.
- 별표(★): 시트 '9주차_AIgorithm' 37개 중 36개를 PDF 토픽에 매핑(시트의 'DAG' 항목은 PDF 토픽이 없어 미생성).
- 약어: 영상 부호화·탐색·대기행렬 약어 43개 glossary 추가, 문맥 의존 약어(CPM, SMA, TS, DS, MPU, MV, DC)는 토픽별 gloss로 지정.

## SV 수작업 재작성 7차 (2026-11-16) — 원문 대비 바로잡은 사항
- SV_389 간편결제: FIDO2.0 → FIDO2(WebAuthn·CTAP), 공인인증서 → 공동인증서(2020.12 전자서명법 개정), 근거 없는 'MST 한국/미국 90%' 삭제
- SV_392_01 토큰화: 토근화 오타, Generalized-Fiestel → Feistel, 'WPRNG' 표기 삭제(PRNG), FPE 표준 NIST SP 800-38G(FF1·FF3-1) 명시
- SV_397 OLED: 'LCD의 약 1,000배 응답속도' → μs 수준(LCD는 ms 수준)으로 정리, 키워드 '유기재표' → 유기재료
- SV_398 플렉서블: 박망봉지 → 박막 봉지(TFE), PI 기판 = 폴리이미드(polyarylate는 별개 소재), Polycrystaline 오타
- SV_399 3D 터치: 정저닉 → 정전식, Forece → Force, 2019년 iPhone 11부터 햅틱 터치로 대체된 사실 추가
- SV_085 분류 표기 '디지털서비스(SV)>RFID' → '디지털서비스 > RFID'
- SV_401 지능형 영상분석: Loitering을 '잘못된 방향 움직임'으로 설명한 오류 → 배회(일정 구역 장시간 머묾), 역방향 이동은 별도 이벤트
- SV_402 컴퓨터 비전: 민 시프트 → 평균 이동(Mean Shift)
- SV_404 지능형 CCTV: '주택공사법 기준 최소 30일 녹화' 근거 불명 삭제 → 개인정보 보호법 제25조(고정형 영상정보처리기기) 기준으로 정리, 마르크포 → 마르코프, i-LDS → i-LIDS, 토픽 gloss CAM(Content Aggregation Model) 오풀이 해제
- SV_405_1 안면인식 결제: 생체인식정보는 개인정보 보호법 시행령상 민감정보 → 별도 동의 명시, PAD 표준 ISO/IEC 30107 추가
- SV_407 시빅 해킹: 소화전 입양하기는 2011년 보스턴 폭설 계기(원문 '2011년 10월 미국 동부' 월 표기 삭제)
- SV_411 디지털 노마드: 원문 암기법(문장형)은 두음이 아니므로 제거, 용어 대중화 인물 자크 아탈리 추가
- SV_412 에너지 하베스팅: 'PVDF·PZT는 납을 포함하지 않는' 오류 → PZT는 납 함유(무연 대안이 PVDF 등), AIN → AlN(질화알루미늄), 광전·RF·마찰 전기 방식과 PMIC·MPPT 보강
- SV_413_0 데이터 리터러시: 출처 불명 수치('Zara 영업이익률 57%, 신제품 실패율 1% 미만') 삭제
- SV_414 TRL: 'NASA 1989년 처음 도입' → 1970년대 개념, 1989년 정식화(7단계), 1990년대 9단계, ISO 16290 표준화로 정리
- SV_416 마세라티 문제: 근거 확인 안 되는 유사 개념 '보트 네이밍' 삭제, 시기상조 최적화·YAGNI로 대체
- SV_417_0 전자증명서: 아키텍쳐 → 아키텍처, 제목을 행정 용어 '전자증명서'로 정리
- SV_417_1 디지털 출처: 컨텐츠 → 콘텐츠, MLSBOM → AI BOM, C2PA 콘텐츠 자격 증명 보강
- SV_419 다크 패턴: Bringnull → 브리그널(Brignull), '미국 상원 다크패턴 금지 법안 통과' 오류 → DETOUR Act는 발의 단계, 국내 전자상거래법 6개 유형 규제(2025.2.14 시행) 반영
- SV_422 제론테크놀로지: 원문 암기법 '노인모실헬메에'를 키워드 순서대로 풀이해 유지, 초고령 사회 진입(2024년 말) 반영
- SV_424 디지털서비스 전문계약제도: 시행일(2020.10.1)과 근거(클라우드컴퓨팅법 제20조, 조달사업법 시행령 제16조 카탈로그 계약) 확인, 불명확한 '국가계약법 시행령 제26조·30조' 표기 대신 국가계약법 시행령으로 정리
- SV_425 다크 팩토리: '인가+기계 협업' 오타 → 인간+기계

## DB(데이터베이스/데이터 분석) 별도 사실·키워드 검토 (2026-11-16)
대상: DB_1·DB_2 PDF 191토픽(PDF 세그먼트 195개 중 중복 4개 병합: DB_007→DB_034_1, DB_075→DB_068, DB_078→DB_179, DB_164→DB_109). 패치는 `rv.py`로 빌드 시 적용.

### A. 원문 대비 바로잡은 사항(작성 단계)
- DB_127 CQL: Rstream을 'updated'로 설명한 원문 → 매 시점 릴레이션 전체를 스트림으로 내보내는 Relation stream으로 정정
- DB_138 JDBC: Type 2 'Native-API, Party-Java' → Partly Java로 정정, 4개 드라이버를 Type 1~4로 정리
- DB_157 TPC: TPC-R·TPC-W도 이후 폐지됨을 명시(원문은 TPC-A·B·D만 폐지로 기재)
- DB_172 더블린 코어: 15개 요소 3분류를 표준 분류(콘텐츠 7·지적 재산 4·구현 4, Type은 콘텐츠·Language는 구현)로 정정
- DB_133 스몰 데이터: 장점 'Efficient(효율적)'는 일반어라 필수 키워드에서 제외
- DB_154·DB_140~143: 'DA'를 토픽별로 Data Administrator / Data Architecture / Data Architect로 구분(토픽 gloss)
- 약어 오확장 교정: PHP(→PHP: Hypertext Preprocessor), HCE(→Hierarchical Clustering Explorer), IOPS(→Input/Output Operations Per Second), SPC(DB_183은 Statistical Process Control, DB_157은 Storage Performance Council)

### B. 별도 검토에서 수정(rv.py)
- DB_034_1 엔티티: 행위 엔티티 영문 'Active Entity' → Action Entity
- DB_181 NewSQL: 'New Structured Query Language'는 공식 확장 명칭이 아님 → 제목 NewSQL
- DB_148 데이터 패브릭: 'Data Preparation and Integration' → Gartner 용어 Data Preparation and Delivery
- 키워드: '~ 비교' 형태의 목차 제목형 키워드 18개(필수 4, 참고 14)를 실제 용어로 교체 (DB_005·013·014·021·025·043_1·063·081_0·088·096·098_01·104·106_02·106_04·112·171·179·181)
- DB_005: 문장형 참고 키워드 → 'DBMS별 기본 격리 수준'

### C. 확인 결과 이상 없음(주요 확인 항목)
- 데이터 기본법 제14조(가치평가)·제20조(품질인증), 안전성 확보조치 기준(접근권한 내역 3년·접속기록 1년 이상), Oracle RBO 순위(12 = Sort Merge Join), 부트스트랩 포함 확률 약 63.2%, Kafka 2011년 공개, R 1993년(Ihaka·Gentleman), TPC·SPEC 1988년 설립, 인포노믹스 기본 지표(IVI·BVI·PVI)·재무 지표(CVI·MVI·EVI), Hadoop 3 다중 Standby NameNode·이레이저 코딩

### D. 남은 검사기 참고 경고(오류 아님)
- pdf_not_located 40건(제목 매칭 휴리스틱), soft_generic 3건(CAP의 가용성, IOT 등 정당한 용어), dropped_component_table 2건(DB_051·DB_131은 구성 항목을 다른 절 제목으로 수록), heading_as_keyword 1건(DB_034_1 '업무 필요성'은 엔티티 자격요건 용어)

## 2차 전체 검토 — MG·PM·SW·SV·NW·DB·CA·OS·DS·AL·ST·SE (2026-11-16, AI 제외)
수정은 `_data/<domain>.json`과 `_data/overrides/<domain>.json`(있는 도메인)에 같이 반영.

### A. 약어 풀이(화면 PE.gl 기준) 문맥 오류 정정
- 전역 값이 토픽 문맥과 다른 경우 토픽 gloss 지정: CAS(OS 동기화 = Compare-and-Swap, SE_180 = Conditional Access System), DFS(AL·SW·SV 탐색 = Depth-First Search), SRP(SW = Single Responsibility Principle), MPP(SV·CA = Massively Parallel Processing), STS(MG·SV = Static Transfer Switch, NW_148 = Scrambled Timestamp Sequence, SE_012 = Station-to-Station), CPI(PM = Cost Performance Index), IOPS·IDS·SSE·SPC·RLC·VLC·MSD·FDD·FCA/PCA·CLR·CDA·CCM·CFD·UBI·ETC·MMF·SFU·SDM·DDC·STL/BML·SSI·CSR·BIS·RTE·ESP·AV·IP(지식재산)·RCA·OPA·LCP·EBS·EVC·MVT·CTR·MOS(Metal-Oxide-Semiconductor)·PU 등
- ARM 전역 값 Asynchronous Response Mode → Advanced RISC Machines(대부분 CPU 문맥), NW_043·NW_068은 HDLC 응답 모드, MG_068은 FEAF Application Reference Model
- 다의어 목록형 약어에 토픽 풀이 지정: AP·PLC·EMS·ESS·GPS·CDP·RAM·BOM·ECC·SCM·SOA·DX·ISP·CMP·IPS·PC(Program Counter)·SVC·MAC·CSS 등
- 브랜드·제품명이라 풀이를 막음(null): AVR(CA_014), SAS(MG 분석 도구), XP(Windows XP), IDA(IDA Pro), RET(반환 주소), ABC(AL_026 문자열)
- SE: BCP 38(Best Current Practice), DLP(SE_012 이산대수 문제), DSA(Digital Signature Algorithm), IoC(Inversion of Control로 잘못 풀리던 3곳), PMI(Privilege Management Infrastructure), SDP(Software Defined Perimeter), CFG(Control Flow Guard), PHP, TOC(Time of Check), MFT(Master File Table), PCI·SSC, CSF(NIST Cybersecurity Framework)

### B. 시트 전용 토픽
- OS_084 호송 효과와 에이징: OS PDF 목차에 없는 시트 전용 토픽 → 삭제(important.json 별표도 제거)
- 확인: OS_064는 PDF OS_065 '디스크 블록 할당 기법', DS_021은 PDF DS_999 '데이터구조' — 원문 토픽(번호만 다름)

### C. 두음
- 풀이 없는 두음에 원문 기준 풀이 추가: SW_028·136·157·166·171·172·188·193·197·200·203·204·210·242·243, AL_032, SE_004·016_00·038·082_0·084·111·114·116·186·236
- NW_204 '라우터에 탄 승객'은 원문에 없는 두음이라 삭제
- SW_204 A-SPICE 5단계는 Innovating(혁신)으로 표기(SPICE의 최적화와 구분)
- SE_116 AAA: 원문 동작 과정(요청 → 전달 → 통지 → 설정)을 필수 키워드에 추가

### D. 사실·최신화
- PM_001: PMBOK 8판(2025.11)은 7원칙이 아니라 6원칙·7성과 영역(거버넌스·범위·일정·재무·이해관계자·자원·리스크)·5중점 영역 40프로세스
- SE_074·SE_075: OWASP Top 10:2025에서 Injection은 A05(2021판 A03)
- SW_205: '25023 8대 품질 특성' → ISO/IEC 25010:2011 8대 특성(25023으로 측정)
- SW_252_0: 'ISO/IEC19770-1' 띄어쓰기
- CA_061: 목차 '읽기 전용 메모리 개념'(토픽명 반복) → '비휘발성과 분류 기준', 종류 소제목에 PROM·EPROM·EEPROM 병기
- MG_039: 두음을 참고 키워드로 중복 수록한 항목 제거(두음 칸에만 둠) / MG_040: ITIL (Version 5) 2026.2 출시·ITIL 4 2027년 말 종료 예정 참고 키워드 추가

### E. overrides 동기화(재파싱 시 수작업 손실 방지)
- `_data/overrides/mg·sv·sw.json`이 수작업 재작성 이전 내용(‘관련 표준·사례’ 같은 틀 문구 포함)으로 남아 있어, `parse_topics.py`를 다시 돌리면 재작성한 정의·키워드·목차·자세히가 옛 내용으로 덮어써질 상태였음 → 현재 `_data/<domain>.json` 값으로 동기화(MG 1,119·SV 2,298·SW 579·NW 83·PM 1 필드). overrides에만 있고 본 데이터에 없는 id(MG_181~ 25개, NW_279~ 17개, PM_094~ 4개)는 건드리지 않음

## AI 2차 검토 (2026-11-16)
- 시트 전용 토픽 없음(158개 모두 AI PDF 목차에 있음). PDF AI_044(그래프 신경망)·AI_074(딥페이크)는 AI_039_02·AI_097_0으로 수록
- 약어 풀이: GPT(AI_008)·SOM(AI_042)·PC(AI_073)·TPS(AI_108) 토픽 풀이 지정, AI_039_03 RZ는 양자 Z축 회전 게이트라 풀이 막음(Return to Zero 오표시)
- AI_020: 퍼셉트론 제안 연도 1958 → 1957(AI_003·AI_019와 통일), 'Papert' 표기 페퍼트로 통일
- AI_081_1: 일반어 필수 키워드 '다양한 모달리티' → '멀티모달(텍스트·이미지·음성) 모델 지원'
- AI_005: 원문 두음 '클라큰신의' 누락 → 추가(풀이는 원문 키워드 기준 추정)

## 상용 SW 직접구매(구 분리발주) 반영 — 2026-11-23
- 근거: 소프트웨어 진흥법 제54조제2항(법률 제17348호 전부개정, 2020.6.9 공포·2020.12.10 시행, 현행 법률 제20476호 2025.4.23 시행), SW사업 계약 및 관리감독에 관한 지침(과기정통부 고시 제2023-15호) 제7~9조, 국가계약법 시행규칙 제84조②, 상용SW 직접구매 가이드(2025.11).
- SW_038·SW_280: 제목·정의·키워드·목차를 '상용 SW 직접구매'로 바꾸고 구 명칭(분리발주) 병기. 대상 사업 5억→3억 원(VAT 포함), 대상 SW(종합쇼핑몰·디지털서비스몰 등록 SW·SaaS 포함, 5천만 원 이상 GS·CC·국정원·NET·NEP), 제외사유(민간투자형 추가)·사전검토·30일 내 등록 반영.
- SW_157(BMT): 적용 대상 5천만 원 → 경쟁입찰 직접구매 대상 중 1억 원 이상(품질성능 평가시험 운영 지침 제7조).
- SW_039·SW_255_0·SW_257·SW_261·MG_056: 용어를 상용 SW 직접구매(구 분리발주)로 정리.
