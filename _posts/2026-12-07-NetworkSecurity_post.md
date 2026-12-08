MAC 주소 구성=제조회사+일련번호
IP 주소 구성=네트워크ID+호스트ID
FQDN 주소 구성=호스트명+도메인명

논리적 주소(3계층주소)
종류
-Appletalk
-IPx
-IP (내 컴퓨터가 사용하고 있는 논리적 주소)

IP address 입력하게되면 Subnet Mask를 항상 쓰는데
IP address = Network ID + Host ID
cmd에서 ipconfig로 몇 번째 망의 몇 번째 컴퓨터인지 확인가능. ex) 192.168.55.30 이면 192.168.55.0 망의 30번째
+윈도우 검색창에 ncpa.cpl 검색으로도 확인 및 설정 가능.

내부망 = 네트워크 아이디를 기준으로 A 와 B의 송수신지가 동일하면 내부망
외부망 = 네트워크 아이디를 기준으로 A 와 C의 송수신지가 다르면 수신자 C는 외부망

물리적 주소(2계층 주소)
종류
-Token Ring, Ethernet, FDDI

cmd에서 ipconfig /all 입력하게되면 물리적 주소 확인가능
이더넷 카드의 물리적 주소 = MAC 주소(12자리 16진수 표현 48비트)
 ex)물리적 주소: 00-E0-4C-18-73-08
-00-E0-4C : OUI번호
-18-73-O8: 몇 번째 만들어진 랜카드 번호

클라이언트가 있어야만 서버가 존재한다.
Fully Qualified Domain Name (FQDN, 7계층 주소)
Host Name + Domain Name
Host Name -> 프로토콜명을 사용하고 있어서 사이트에 들어가지 않아도 알 수 있다.

LAN, WAN구간을 사용하냐에 따라서
컴퓨터가 데이터를 전송하기 위해서 반드시 필요한게 IP, MAC 주소

네트워크 주소 관련 서비스 프로토콜
-DNS: 문자주소를 기반으로 IP주소를 알려주는, IP주소를 기반으로 문자주소를 알려주는.
-ARP
-DHCP
-NAT
DNS, ARP, DHCP의 취약점을 이용한 공격이 많다.

1) 운영체계를 이해해야한다.
2) 이해를 바탕으로 취약점을 확인한다.
3) 취약점에 대한 대응 방안을 모색하는 것이 네트워크 보안
   네트워크 보안 = 네트워크 해킹 + 대응 방안

포트번호(4계층주소) 와 ProcessID는 다르다.
계산기 : ProcessID , (단독운영되는 건 포트번호가 없다.)
크롬   : ProcessID, 포트번호(데이터 통신과 관련이 있으면 포트번호가 있다.)
MS word: ProcessID, 포트번호
Melon  :  ProcessID, 포트번호

활성화된 프로그램 번호 = ProcessID
Client Program에 부착되는 번호를 Dynamic Port(운영체제가 부여하는 동적포트)가 관리.
서버용 프로그램의 포트 번호는 Well-Known Port (관리자가 부여, 한 번 세팅하면 영구적, static)
Well-Known Port : 클라이언트에게 잘 알려진 포트
프로그램 번호를
"C:\Windows\System32\drivers\etc\services" -> 메모장으로 열기
ㄴ 서비스 이름 -> 포트 번호 확인 가능 ex) http-> 80/tcp

2^16 = 65536 -> 포트번호는 0~65535 (동적포트)

패킷 분석
-unicast, broadcast, multicast packet 분석

Unicast 전송모드
OS를 통해 포트주소를 알아냄.
DNS(문자주소를 기반으로 IP주소를 알려줌)의 기능을 통해 수신지IP를 알아냄
-ARP를 통해 수신 IP로 수신지 MAC 주소를 알려줌

데이터통신에는 송신지 ,수신지 주소가 다 필요.

브로드캐스트 주소
-가상 주소
-시스템/애플리케이션 운영 시 사용하는 주소
*시스템: 운영체제 (PC, 라우터, 스위치, 방화벽 => 네트워크 장비)
-운영체제 설치 시 자동할당

- BIP : 255.255.255.255(local broadcast, 애플리케이션 운영 시)
  192.168.1.255(directed broadcast, 데이터 전송 시, 비연속 네트워크일 경우)
  -BMAC:
  FFFF.FFFF.FFFF (or FF.FF.FF.FF.FF.FF, FF:FF:FF:FF:FF:FF)

DHCP 데이터는 자동으로 포트주소 나오고, 자동으로 도미노처럼 수신IP, 수신MAC 주소들이 나와서,
DNS나 ARP의 네트워크 주소서비스가 필요없다.

멀티캐스트 주소 (224-239.X.X.X : Multicast IP주소)
-가상 주소
-시스템/애플리케이션 운영 시 사용하는 주소
*시스템: 운영체제 (PC, 라우터, 스위치, 방화벽 => 네트워크 장비)
-운영체제/애플리케이션 설치 시 자동할당

- MIP : 224~239
- MMAC: 01.00.5e.XX.XX.XX

cmd에서 arp -a : arp cache table을 확인하는 명령어

ARP : 브로드캐스트(질의 패킷: request패킷)/유니캐스트(응답 패킷: reply패킷) 방식으로 운영

ARP Cache table : IP주소와 MAC주소의 대응 관계를 저장한 테이블
cache table:
-휘발성 특징,
-aging time:캐시테이블에 저장되어 있는 정보가 일정시간동안 사용되지 않으면 자동으로 삭제되는 시간(동적에만 적용된다.)
-정적의 의미: 관리자(os)가 자주 사용되거나 자주 사용할 거 같은 것을 설정해둔 것이라 aging time 적용되지 않는다.
-동적의 의미: arp를 통해서 상대방의 ip와 mac주소를 알아냈다(전원을 끄거나 일정시간 사용되지 않으면 삭제)

table 별 대응관계 정리

MAC address table = MAC address : 출구번호

Routing table = IP address : 출구번호

ARP cache table = IP address : MAC address

게이트웨이
-기능: 망과 망을 연결시켜 줌
-장비: 라우터, 멀티레이어 스위치, 게이트웨이(방화벽)
-목적지가 외부망일 경우 게이트웨이를 사용

ping은 echo-request, echo-reply 라는 두 개의 패킷이 있다.(갔다가 돌아오는 건 아니고 가는 패킷, 오는 패킷 하나씩)
ping 192.168.1.20
1단계. ARP cache table 조회
2단계. ARP request
3단계. ARP reply
4단계. ARP cache table 목적지 주소 등록
5단계. echo request
6단계. echo reply

라우터, 스위치, 허브의 공통된 기능: 데이터 전달 기능
Forwarding : 하나의 송신지 포트에서 하나의 수신지 포트로 트래픽 전송
Flooding : 송신지 포트를 제외한 나머지 포트들로 트래픽 전송
-유니캐스트 패킷 : 포워드 또는 플러딩 방식으로 데이터 전달
-브로드캐스트/멀티캐스트 패킷 : 플러딩 방식으로 데이터 전달

스위치(수신지IP에 대해 인식못함)
-2계층 장비
-경로 DB : MAC address table(MAC address: 출구번호)
-2가지 데이터 전달 방법:
forwarding(MAC address table에 목적지 정보가 있는 경우),
flooding(MAC address table에 목적지 정보가 없는 경우)

브로드캐스트 전송방법: flooding

경로 DB: 브로드캐스트/멀티캐스트 주소는 등록되지 않음.

라우터
-3계층 장비
-경로 DB: Routing table(IP 주소: 출구번호)
-1가지 데이터 전달 방법
forwarding : 목적지 정보가 경로 DB에 있는 경우
 목적지 정보가 경로 DB에 없는 경우 폐기: drop
[정리]
유니캐스트 패킷: 포워딩 또는 폐기
브로드캐스트/ 멀티캐스트 패킷: 폐기

허브(1계층 장비)
-기준주소 없고, 경로DB도 없다.
-유니캐스트/브로드캐스트/멀티캐스트 패킷: 플러딩

전달 장비
-허브(하급 장비) : 목적지까지 데이터 전달 가능 / 오버헤드 문제
-라우터(상급 장비-drop기능으로 필터): 목적지까지 데이터 전달 불가능할 수 있음
-스위치(중급 장비): 목적지까지 데이터 전달가능 / 허브보다는 오버헤드가 작음

Media Translation(목적지가 외부망일 때만 사용)
-송신지에서 수신지까지 가는 동안
-3계층 변함이 없음
-2계층 주소가 계속 변함(Source MAC, Destination MAC)

DNS Server
-( 문자주소 : IP 주소 )레코드들로 구성되어 있는 DB
-외부망을 사용할 수 있다. ex) 192.168.50.20. 에서의 DNS Server가 192.168.10.20

arp cache table : arp -a
dns cache table : ipconfig/displaydns

`ipconfig /displaydns`에서 `CNAME`과 `A(호스트)` 레코드가 나뉘어 뜨는 이유

`[www.naver.com](https://www.naver.com)`은 실제 서버 IP에 직접 연결되지 않고, 트래픽 분산(CDN/GSLB)을 위해 별칭(`CNAME`)을 한 번 거쳐서 최종 IP(`A 레코드`)를 찾아가는 구조로 되어 있기 때문입니다. 


DNS 주소조회방법

- 정방향조회: 문자주소를 기반으로 IP 주소를 조회
- 역방향조회: IP주소를 기반으로 문자주소를 조회
  DNS Query: DNS클라이언트의 질의 메시지
  DNS Response: DNS서버의 응답 메시지
  DNS 클라이언트: DNS서버에게 DNS 서비스를 제공받는 컴퓨터

DNS 8.8.8.8 => google

수신지ip주소 조회(빠른 순서대로 진행)

1. DNS 캐시 조회: ipconfig /displaydns
2. Host.txt 파일 조회: \windows\system32\drivers\etc\hosts
3. DNS 서버: DNS Request/Response

수신지 ip를 알아냈으면 (송신자의)서브넷마스크를 이용하여 수신자가 내부망/외부망에 있는지 확인
arp request로 수신자 MAC주소 조회하기 전에
내부망이면
arp cache table에서 arp 캐쉬를 조회해서 ip주소에 해당하는 mac주소가 있는지 먼저 확인해보고 있으면
굳이 arp request reply 과정을 진행하지 않는다.
수신지 ip주소와 mac주소를 다 알아냈으면 트래픽 전송
외부망이면
게이트웨이의 MAC주소 조회
arp 캐쉬 조회
arp request/reply
media  translation 방법으로 트래픽 전송

상위계층 -개발자,분석,DB : 7,6,5계층
하위계층 -인프라담당자: 1,2,3계층 (전기,전자 담당쪽이 보통 physical 1계층)
중계계층 -4계층
서버 담당자: 3,4,5계층
switch : 2계층 장비
router : 3계층 장비
애플리케이션 보안 = 애플리케이션 취약점 + 대응방안 (7,6,5계층)
시스템 보안 = 서버의 취약점(계정관리, 파일관리) + 대응방안(5,4,3계층)
네트워크 보안 = 인프라 취약점 (네트워크 프로토콜 취약점 + 대응방안(3,2,1계층)

Application 7계층 : UI를 통해 데이터를 생성, http를 사용하는 melon, google등 전부 7계층이다, FTP, Telnet, SMTP 등
host = endpoint
HTTP는 stateless의 특징이 있다.
stateless: 서버가 클라이언트의 이전 요청이나 상태(State)를 저장하지 않고, 모든 요청을 완전히 독립적인 별개의 요청으로 처리

Presentation 6계층 :
-부호화(encoding) : 이진화 ex)ASCII, UNICODE, BCD 등
-압축 : 데이터 크기를 줄이는 작업 ex) png, jpg, mp4, zip 등
-암호화 : 기밀성 보장작업 ex) RSA, DES 등

Session 5계층 (

- swtich에는 라우터가 없다.
  -서비스 개시: 인증( ID/PW를 확인 후 인증값 발급)
  -서비스 유지: 지속적 인증(서비스 요청 시 서버가 발급해준 인증값 제시)
  -서비스 해지: 인증값 만료

router: 기기
routing: 최적 경로 선정하는 작업
route: 최적경로
Transport 4계층 (서비스 요청하기 전에 상대방의 상태를 확인하는 층)
-송수신지 간의 상태 점검 (데이터의 송수신 가능상태 확인)
-3 Way Handshaking (클라이언트와 서버가 정상적으로 송수신할 수 있는 상태인지 확인하는 것): 가상회선 설정, 유지, 해지
-가상회선 설정 ex)서버 활성화, 서비스 활성화
-가상회선 유지
-가상회선 해지 ex)서버 비활성화, 서버 활성화&서비스 비활성화

Routing
-데이터 전달기능
-오류제어
LAN
==> 공유장비(스위치,허브)를 이용해서 데이터 전달
==>데이터 충돌 ==>데이터 전송 실패 ==> 데이터 재전송
==> 데이터 전송 지연 유발 ==>해결안 공유매체접근제어 기술: CMSA/ CD

ethernet LAN card 에는 CSMA/CD기능, 오류검출 기능 있다.

오류 제어: 무결성 점금(가용성 점검)

- 송신지 : 원본데이터에 오류검출코드를 기반으로 무결성 점검 ==> LAN
- 수신지: 오류검출코드를 기반으로 원본데이터를 점검 ==> LAN

-캡슐화: 송신지 측
-역 캡슐화(De-encapsulation): 수신자 측(하위계층에서 상위계층), 제어정보 제거
Encapsulation(캡슐화) : 원본 데이터 + 송수신지 port 번호 처럼 payload된 원본 데이터에 제어 정보를 첨부하는 것

4,3 계층은 os(운영체제)가 캡슐화해서 준다.
7~5 계층은 service program(http등)이 캡슐화해서 준다.
2~1 계층은 LAN card가 캡슐화해서 준다.

제어 데이터
-헤더 : 원본 데이터 앞에 붙는 제어 데이터
-트레일러 : 원본 데이터 뒤에 붙는 제어 데이터

송신 데이터 = 원본 데이터 + 제어 데이터

7~5계층 데이터 - 데이터
4계층 데이터 - segment(=Datastream) : 송수신지 tcp(port번호)헤더 + payload
3계층 데이터 - packet (=Datagram) : 송수신지 ip 헤더 + payload
2계층 데이터 - frame : ethernet 헤더 + payload

tcp/ip에서
5,6,7 계층 : application layer (원하는 서비스를 제공해주는)
4 계층: transport layer
3계층: internet layer
1-2 계층 : NetworkAccess layer
ARP : 3계층 -> arp헤더 : arp > ethernet
TCP : 4계층 -> tcp 헤더: tcp > ip> ethernet
tcp계약의 서비스인 http: 7계층 -> HTTP 헤더 : http > tcp > ip > ethernet
DNS는 TCP/UDP 둘 다 부착 가능 : if) UDP 이면 udp헤더: udp > ip> ethernet

tcp : 느리고, 버려지는 것 없이
udp : 빠르지만 버려지는 것 있음
FTP: 파일전송 - tcp
TFTP - udp
SSH : 원격접속(암호문)
Telnet : 원격접속 (평문)

wireshark:  packet 수집+분석
LAN card 모드
-일반모드
[ ] => 메타 데이터: 속성
Hypertext Transfer Protocol = HTTP : 원본데이터
Transmission Control Protocol = TCP : 4계층 tcp헤더 확인가능
Internet Protocol = IP : 3계층 송수신지 ip헤더 확인가능
Ethernet :=2계층 이더넷에서 crc확인하려면 : 프로토콜 설정 -> have FCS -> always-> Frame check sequence 나타남(FCS)-> crc확인가능

Header Checksum: 전송 도중 전기적 간섭이나 장비 오류 등으로 인해 IPv4 헤더의 비트 값이 변조되거나 손상되었는지 검사하는 오류 검출 값
Fragment Offset: 큰 IP 패킷이 네트워크의 최대 전송 단위(MTU)를 초과하여 여러 조각으로 쪼개졌을 때(단편화, Fragmentation), 수신 측에서 이 조각이 원래 데이터의 몇 번째 위치에 있던 조각인지 알려주는 순서/위치 값입니다.
