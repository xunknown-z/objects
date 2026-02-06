# Step01 코드 리뷰
`chapter01/step01`의 코드는 객체지향 설계의 핵심 원칙 중 하나인 **캡슐화(Encapsulation)** 가 부족하고,
객체 간의 **결합도(Coupling)** 가 너무 높은 전형적인 상태를 보여주고 있습니다. 이 코드는 소프트웨어 모듈의 목적(실행, 변경 용이성, 이해
가능성) 중 변경과 이해 측면에서 큰 결함을 가지고 있습니다.

## 1. 코드 분석 및 문제점
### A. 너무 높은 결합도 (High Coupling)
`Theater` 클래스의 `enter` 메서드를 보면, `Audience`의 `Bag`에 접근하고, `TicketSeller`의 `TicketOffice`에
접근합니다.
- `Theater`는 `Audience`가 `Bag`을 가지고 있다는 사실과, 그 `Bag` 안에 `Invitation`과 `Money`가 있다는
  사실을 모두 알아야 합니다.
- 만약 `Audience`가 가방을 들고 있지 않게 변경된다면, 전혀 상관없어 보이는 `Theater`의 코드도
  수정해야 합니다.

### B. 캡슐화의 부재 (Lack of Encapsulation)
객체는 자신의 데이터를 스스로 관리해야 함에도 불구하고, 현재 코드에서는 데이터(필드)를
외부(`Theater`)에서 직접 꺼내어 로직을 처리하고 있습니다.
- `audience.getBag()`: 가방을 노출함.
- `ticketSeller.getTicketOffice()`: 매표소를 노출함.
- 이는 객체를 수동적인 존재(Data Holder)로 전락시키며, 결과적으로 절차지향적 프로그래밍 방식이
  됩니다.

### C. 낮은 응집도 (Low Cohesion)
`Theater`가 관람객의 가방을 열어보고, 돈을 빼가는 등 너무 많은 책임을 지고 있습니다. 각 객체는
자신과 관련된 책임만 수행해야 하는데, 현재는 `Theater`가 "신(God Object)"처럼 모든 로직을
제어하고 있습니다.

---
## 2. 개선 방안
핵심은 **"객체의 자율성을 높이는 것"** 입니다. 외부에서 객체의 내부에 접근하지 못하도록 문을 닫고,
메시지를 통해서만 상호작용해야 합니다.

1. **TicketSeller의 자율성 높이기**: `Theater`에서 `TicketOffice`에 접근하는 로직을 `TicketSeller`
   내부로 옮깁니다. `Theater`는 그저 `seller.sellTo(audience)`만 호출하면 됩니다.
2. **Audience의 자율성 높이기**: `TicketSeller`가 관람객의 `Bag`을 직접 뒤지는 대신, `Audience`에게
   "표를 구매해라"라는 메시지를 보냅니다. `Audience`는 자신의 `Bag`을 확인해 스스로 돈을
   지불하거나 초대권을 내밀게 됩니다.
3. **Bag의 자율성 높이기**: `Audience` 내부에서도 `Bag`에 직접 접근하기보다 `Bag`이 스스로 돈을 계산하고
   티켓을 보관하게 합니다.

---
## 3. 개선된 구조의 모습 (개념적 코드)
```java
// Theater.java
public void enter(Audience audience) {
    // Theater는 이제 Seller가 표를 판다는 사실만 압니다.
    ticketSeller.sellTo(audience);
}
// TicketSeller.java
public void sellTo(Audience audience) {
    // TicketOffice는 캡슐화되어 외부에서 getTicketOffice()를 호출할 수 없게 합니다.
    ticketOffice.plusAmount(audience.buy(ticketOffice.getTicket()));
}
// Audience.java
public Long buy(Ticket ticket) {
    // Bag에 직접 접근하는 로직을 Audience 내부로 캡슐화합니다.
    return bag.hold(ticket);
}
```

## Pro-tip
> 객체지향 설계에서 가장 먼저 고려할 점은 "이 객체가 스스로 할 수 있는 일인가?"를 묻는
것입니다. Getter를 통해 데이터를 꺼내서 로직을 처리하고 있다면, 그 로직을 데이터를 가진 객체
내부로 옮기는 것을 검토하세요. 이를 "Tell, Don't Ask" (묻지 말고 시켜라) 원칙이라고 합니다.

## Potential Pitfalls
무분별한 캡슐화는 때로 객체 간의 중복 코드를 만들거나, 책임이 너무 잘게 쪼개져 전체적인 흐름을
파악하기 어렵게 만들 수도 있습니다. 하지만 초기 설계 단계에서는 결합도를 낮추는 것이 유지보수
측면에서 훨씬 유리합니다.