피어들이 offer/answer를 통해서 SDP 메시지를 교환했고, 이제 실시간 데이터를 전송하기 위한 연결이 필요하다.  
- 그러나, 피어간의 연결 설립은 NAT/Firewall 때문에 쉽지 않다.
   - 피어들은 로컬 네트워크 안의 NAT/Firewall 뒤에 있는데 이는 WAN에 있는 도착지를 가는 방법을 모른다.
- 따라서 WebRTC는 ICE(Interactive Connectivity Establishment) 프로토콜을 사용한다.
- 피어들은 ICE candidates를 서로 교환함으로써 실제 커넥션을 성사시킬수 있다.
    
### ICE = 상호 연결 설립    
ICE는 NAT를 통한 연결을 만들기위한 전체적인 메소드를 찾는데 사용한다.  
- STUN과 TURN 프로토콜의 콤비네이션이 있는 NAT
   - STUN(세션 트래버설 유틸리티s for NAT) 프로토콜
   - TURN(트래버설 유싱 릴레이s around NAT) 프로토콜