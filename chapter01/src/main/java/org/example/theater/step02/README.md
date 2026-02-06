# Step02 코드 리뷰
`step02` 코드는 `step01`의 결정적인 문제였던 `Theater`의 과도한 책임을 분산시키고, `Audience`와
`TicketSeller`에게 어느 정도의 자율성을 부여한 상태입니다. 하지만 여전히 몇몇 객체들은 스스로
판단하고 행동하지 못하는 '수동적인 상태'에 머물러 있습니다.

## 1. 코드 분석 및 개선된 점
- **Theater의 캡슐화**: `Theater`는 이제 `Audience`가 가방을 가졌는지, `TicketOffice`가 어디에 있는지 알
  필요가 없습니다. 그저 `TicketSeller`에게 "관람객을 입장시켜라(`sellTo`) "고 시킬 뿐입니다.
- **자율성 부여 시작**: `Audience`와 `TicketSeller`가 내부 로직을 스스로 관리하기 시작했습니다.
  외부에서 이들의 가방이나 매표소를 직접 뒤지는 행위가 사라졌습니다.

## 2. 남아있는 문제점
### A. Bag의 수동성 (Audience와의 결합도)
`Audience`의 `buy` 메서드를 보면, `Bag`의 내부 상태를 일일이 확인하고 제어합니다.

```java
public Long buy(Ticket ticket) {
   if (bag.hasInvitation()) { // 1. 가방을 열어 초대권 확인
       bag.setTicket(ticket); // 2. 가방에 티켓을 넣음
       return 0L;
   }
   // ... 돈을 빼고 티켓을 넣는 과정을 Audience가 제어함
}
```
이는 `Audience`가 `Bag`의 구현 세부사항에 너무 깊게 결합되어 있음을 의미합니다. `Bag`이 스스로 티켓을
처리하도록 할 수 있습니다.

### B. TicketOffice의 수동성 (TicketSeller와의 결합도)
`TicketSeller` 역시 `TicketOffice`에서 티켓을 꺼내고, 받은 돈을 직접 `TicketOffice`에 넣어줍니다.

```java
public void sellTo(Audience audience) {
    Long amount = audience.buy(ticketOffice.getTicket()); // 1. 티켓 꺼내기
    ticketOffice.plusAmount(amount); // 2. 판매 금액 입금
}
```
`TicketOffice`는 그저 돈과 티켓을 담고 있는 상자 역할만 수행하고 있습니다.

---
## 3. 개선 방안
### 1단계: Bag의 자율성 높이기 (Encapsulate Bag)
`Bag` 내부에 `hold` 메서드를 추가하여, 초대권 유무에 따른 로직을 `Bag` 스스로 처리하게 합니다.

```java
// Bag.java에 추가
public Long hold(Ticket ticket) {
    if (hasInvitation()) {
        setTicket(ticket);
        return 0L;
    } else {
        setTicket(ticket);
        minusAmount(ticket.getFee());
        return ticket.getFee();
    }
}

// Audience.java는 이제 Bag에게 시키기만 합니다.
public Long buy(Ticket ticket) {
    return bag.hold(ticket);
}
```

### 2단계: TicketOffice의 자율성 높이기
`TicketOffice`에 `sellTicketTo` 메서드를 추가하여 판매 과정을 캡슐화할 수 있습니다. (다만, 이 경우
`TicketOffice`가 `Audience`를 알아야 하는 새로운 의존성이 생기는데, 이는 설계상의 트레이드오프
대상입니다.)

---
## Pro-tip
> "데이터를 사용하는 로직을 데이터가 있는 곳으로 옮기세요." 이것이 객체지향의 가장 기초적인
설계 원칙입니다. `Bag`의 데이터를 `Audience`가 쓰고 있다면, 그 로직은 원래 `Bag`의 것이었을 확률이
높습니다.

## Potential Pitfalls
모든 객체를 완벽하게 자율적으로 만들려고 하다 보면, 오히려 의존성 그래프가 복잡해질 수
있습니다. 예를 들어 `TicketOffice`를 자율적으로 만들면 `Audience`에 대한 의존성이 생깁니다. 이때는
결합도를 낮추는 것(`TicketOffice`의 자율성)과 새로운 의존성을 피하는 것 중 무엇이 더 중요한지
판단해야 합니다.

---
현실 세계의 관점에서 보면 가방(`Bag`)이나 매표소(`TicketOffice`)는 스스로
행동할 수 없는 수동적인 존재입니다. 관람객이 가방을 열어 돈을 꺼내는 것이지, 가방이 스스로 돈을
내놓지는 않으니까요.

하지만 **객체지향의 세계(Object-Oriented World)** 에서는 이 관점을 조금 다르게 접근해야 합니다. 이를
이해하는 것이 객체지향 설계의 실력을 높이는 핵심입니다.

## 1. 객체지향의 의인화 (Anthropomorphism)
   객체지향 설계의 거장인 레베카 워프스브록은 이를 '의인화'라고 설명합니다.
- 소프트웨어 객체는 현실의 사물보다 훨씬 더 똑똑합니다. 현실에서는 수동적인 존재일지라도,
  소프트웨어 안에서는 자신의 상태를 스스로 관리하는 자율적인 존재로 설계해야 합니다.
- 가방이 스스로 티켓을 넣고 돈을 처리하게 만드는 이유는 가방을 사용하는 `Audience`가 가방의 내부
  구조(돈이 있는지, 초대권이 있는지)를 너무 자세히 알게 되는 것을 막기 위해서입니다.

## 2. 왜 자율성을 높이는 것을 망설이게 될까? (설계의 트레이드오프)
   `TicketOffice` 등에 자율성을 부여하지 않는 설계자들의 논리적인 근거도 분명히 있습니다.

1. **현실 세계와의 괴리**: 가방이 돈을 계산한다는 개념이 직관적이지 않다고 느낄 수 있습니다.
2. **새로운 의존성의 발생**: 만약 `TicketOffice`를 자율적으로 만들어 `sellTicketTo(Audience audience)`
   메서드를 추가하면, 원래는 `Audience`를 몰랐던 `TicketOffice`가 이제 `Audience`라는 객체를
   알아야만 합니다.
    * 자율성(캡슐화)은 높아지지만, 객체 사이의 결합도(의존성)는 오히려 새로 생겨나는 셈이죠.
3. **결론: 무엇이 더 중요한가?**
- 자율성을 높이면: 내부 구현이 바뀌어도 외부(`Audience`, `Seller`)가 영향을 받지 않아 변경에
  유연해집니다.
- 자율성을 포기하면: 현실의 직관을 유지하고 객체 간의 불필요한 의존성을 줄일 수 있습니다.

'오브젝트' 예제에서 결국 `Bag`과 `TicketOffice`까지 자율성을 높이는 방향으로
리팩토링을 진행하는 이유는, 객체 내부의 변경이 외부로 전파되는 것을 막는 것이 객체지향 설계의
최우선 가치 중 하나라고 보기 때문입니다.

---
## Pro-tip
> 설계에 정답은 없습니다. "가방이 스스로 행동하는 것이 어색하다"는 느낌과 "가방 내부가 바뀌어도
관람객 코드를 고치고 싶지 않다"는 욕구 사이에서 트레이드오프(Trade-off)를 결정하는 것이 바로
설계자의 몫입니다.

## Potential Pitfalls
모든 사물을 완벽하게 의인화하려다 보면, `TicketOffice`가 `Audience`를 알고, `Audience`가 `Ticket`을
아는 등 서로가 서로를 너무 많이 아는 '순환 의존성'에 빠질 위험이 있습니다. 이때는 자율성을 조금
포기하더라도 의존성을 끊는 것이 현명할 수 있습니다.