### SDP

connectivity 정보를 descripbe하기 위해서 사용하는 WebRTC의 프로토콜이다.

- 피어투피어 커넥션을 하기 위한 **멀티미디어 커뮤니케이션 세션**을 describe하는 스탠다드 포맷이다.

SDP는 다음과 같은 피어커넥션 정보를 포함한다. :

- Codec
- 소스 주소
- 오디오/비디오 media 타입
- 그외 관련 프로퍼티들

### SDP exchanging 시나리오

SDP 교환 시나리오는 상당히 간단하다. **앨리스**와 **밥**이 비디오 콜로 연결하고자 하는 상황을 가정하자.

1. **앨리스**가 SDP Offer를 생성해서 **밥**에게 피어커넥션을 요청한다.
    - SDP offer : 시그널링 서버가 deliver할 offer
2. **밥**이 SDP offer를 어셉트한다. 그리고 SDP Answer를 생성해서 리스폰한다.
    - SDP Answer : 시그널링 서버가 deliver할 answer
3. **앨리스**가 SDP Answer를 어셉트한다. 이제 **앨리스**와 **밥** 사이에 커넥션을 설립할 준비를 할 수 있다.