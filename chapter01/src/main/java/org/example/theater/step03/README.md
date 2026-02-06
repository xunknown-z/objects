# Step03 코드 리뷰
## 1. 코드 리뷰 요약
`step03`의 핵심은 "객체 스스로 자신의 데이터를 책임지게 하는 것"입니다. `TicketOffice`와 `Audience`, `Bag`이 모두 내부
구현을 캡슐화하고 외부에는 최소한의 인터페이스만 노출하여 자율적인 객체로 거듭났습니다.

## 2. 주요 설계 결정 (The 'Why')
### 캡슐화와 자율성 (Encapsulation & Autonomy)
* `Audience`와 `Bag`: `Audience`가 `Bag`에게 `hold(ticket)` 메시지를 보내어 소지품 관리를 위임합니다. 이제
  `Audience`는 `Bag`이 가방 안에 무엇이 있는지(돈, 초대장 등)를 직접 확인하지 않아도 됩니다.
* `TicketOffice`의 자율화: `TicketSeller`가 `TicketOffice`의 금액을 직접 수정하던 방식에서, `TicketOffice`가 스스로
  `sellTicketTo(audience)`를 수행하도록 변경되었습니다. 이는 Information Expert(정보 전문가) 패턴을 잘 따르고
  있습니다. 데이터를 가진 객체가 그 데이터를 처리하는 로직도 가지게 된 것입니다.

### 의인화 (Anthropomorphism)
* 현실 세계에서는 `TicketOffice`나 `Bag`이 스스로 움직일 수 없는 수동적인 존재이지만, 소프트웨어 객체 설계에서는
  이들을 생명력을 가진 자율적인 존재로 다룹니다. 이를 통해 응집도가 높아지고 결합도가 낮아지는 효과를
  얻었습니다.

## 3. 설계의 트레이드오프: 결합도(Coupling) vs 자율성
가장 중요한 포인트는 `TicketOffice`와 `Audience` 사이의 새로운 의존성입니다.

* 변경 전: `TicketOffice`는 `Audience`를 몰랐습니다. (`TicketSeller`가 중간 역할을 수행)
* 변경 후: `TicketOffice`가 자율적으로 티켓을 팔기 위해 `Audience`를 인자로 받게 되면서, `TicketOffice` →
  `Audience` 의존성이 생겼습니다.
* 결론: 이 설계는 `TicketOffice`의 자율성을 높였지만, 시스템 전체의 결합도는 오히려 증가시켰습니다. 책에서도
  언급하듯, 완벽한 설계란 없으며 상황에 따라 자율성과 결합도 사이에서 적절한 균형을 선택하는 것이 중요합니다.

---
## 4. 코드 수준의 개선 제안
```java
// Bag.java
public Long hold(Ticket ticket) {
    if (hasInvitation()) {
        setTicket(ticket);
        return 0L;
    }
    
    setTicket(ticket);
    Long fee = ticket.getFee();
    minusAmount(fee);
    return fee;
}
```
- **Potential Pitfall**: `this.amount -= amount;` 부분에서 `amount`가 `null`일 경우 `NullPointerException`이 발생할 수
  있습니다. 생성자에서 초기값을 강제하거나 기본값을 설정하는 것이 안전합니다.
- **TicketOffice**: `tickets.remove(0)` 호출 시 티켓이 한 장도 없는 경우에 대한 예외 처리가 필요합니다.

---
## 💡 Pro-tip: 설계는 '선택'의 연속입니다
설계가 '좋다' 혹은 '나쁘다'를 판단할 때, 단순히 원칙(SOLID 등)을 지켰는지만 보는 것이 아니라 **"어떤 변경에
취약해졌는가?"** 를 봐야 합니다. `step03` 설계는 `TicketOffice`의 내부 구현이 바뀌어도 `TicketSeller`는 영향을 받지
않지만, `Audience` 인터페이스가 바뀌면 `TicketOffice`가 영향을 받게 됩니다.

## ⚠️ Potential Pitfalls
1. **순환 참조 위험**: 객체들이 서로 너무 '스마트'해지려다 보면 서로를 참조하게 되어 순환 의존성이 발생할 수
   있습니다.
2. **과도한 위임**: 단순히 호출을 전달하기만 하는 메소드(Middle Man)가 너무 많아지면 코드 추적이 어려워질 수
   있습니다.