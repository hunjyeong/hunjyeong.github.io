---
title: "ParallelEVM: Operation-Level Concurrent Transaction Execution for EVM-Compatible Blockchains"
date: 2026-12-08
categories: [Paper Review]
tags: [Blockchain, Ethereum, EVM, Parallel Execution, Concurrency Control]
---

### Paper Information

| Item | Details |
| --- | --- |
| Title | ParallelEVM: Operation-Level Concurrent Transaction Execution for EVM-Compatible Blockchains |
| Authors | Haoran Lin, Hang Feng, Yajin Zhou, Lei Wu |
| Venue | Twentieth European Conference on Computer Systems(EuroSys 2025), March 30-April 3, 2025 in Rotterdam, Netherlands, 211-225 |
| Link | [Conference Version](https://doi.org/10.1145/3689031.3696063) |

---

## TL;DR

- **What**: Ethereum Virtual Machine(EVM) 호환 Blockchain에서 Block 안의 Transaction을 병렬로 실행한다.

- **Why**: Blockchain Workload는 소수의 Contract와 Storage Slot에 접근이 몰린다. 기존 Concurrency Control(동시성 제어)은 Conflict(충돌)를 Transaction 단위로 처리한다. Lock을 쓰는 방식은 Transaction 전체를 기다리게 하고, 먼저 실행한 뒤 검증하는 방식은 검증에 실패한 Transaction 전체를 다시 실행한다. 그래서 이런 Workload에서는 병렬 실행의 이득이 작다.

- **How**: Conflict의 영향을 받는 Operation만 다시 실행한다. 이를 위해 실행 중에 Operation 사이의 Data 의존 관계를 기록하는 Static Single Assignment(SSA) Operation Log를 만들고, Optimistic Concurrency Control에 Redo Phase(Conflict에 의존하는 Operation만 다시 실행하는 단계)를 추가한다.

<br />

## Background

### Blockchain Throughput

논문은 Throughput(처리량)이 Block Time과 Block Size로 정해진다고 설명한다. Block Time은 새 Block이 만들어지는 평균 시간이고 보통 Consensus Protocol이 정한다. Block Size는 Block 하나에 담기는 Transaction의 양이다. 논문은 이 양이 Block Time 안에 실행할 수 있는 Transaction의 수로 정해진다고 본다.

Ethereum에서 Block 하나의 용량을 직접 제한하는 값은 [Gas Limit](https://ethereum.org/developers/docs/blocks/)이다. Block 안의 모든 Transaction이 쓴 Gas의 합은 이 값을 넘을 수 없다. 논문의 주장은 실행 속도가 빨라져야 이 용량을 키울 수 있다는 것이다.

논문은 Throughput의 병목이 Consensus에서 실행으로 옮겨 갔다고 본다. 근거는 다음과 같다.

1. 짧은 시간에 Block을 만드는 Consensus Protocol이 여럿 나왔다. Ethereum은 Proof-of-Stake(PoS)로 전환했고, Permissioned Blockchain은 더 공격적인 Consensus Protocol을 쓸 수 있다. 다만 논문은 Ethereum의 Block Time이 호환성 때문에 현재도 약 12초라고 밝힌다. Ethereum은 시간을 12초 길이의 Slot으로 나누고, 보통 12초마다 Block이 하나 만들어진다.

2. 논문은 Transaction 실행 속도가 그대로인 채 Block Time만 줄면 한 Block에 담을 수 있는 Transaction이 줄어든다고 본다. 실행 시간이 Block Time을 채우고 있을 때 성립하는 주장이다. Block Time이 줄어도 실행할 시간이 남는다면 담을 수 있는 양이 반드시 줄지는 않는다.

3. Block Size를 무작정 키울 수도 없다. 성능이 낮은 Full Node가 저장 공간과 실행 속도의 한계로 뒤처진다.

4. 논문은 Sharding이 저장 공간의 한계는 풀지만 실행 속도의 한계는 풀지 못한다고 본다. Transaction 대부분이 소수의 인기 Contract를 호출하므로 일부 Shard에 부하가 몰리고, 그 Shard의 Node가 처리할 양은 줄지 않기 때문이다. Sharding이 병렬 처리로 Throughput을 높일 수 없다는 뜻은 아니다.

대부분의 Blockchain은 Block 안의 Transaction을 순서대로 하나씩 실행한다. 이 방식은 Multi-Core Processor의 병렬성을 쓰지 못한다.

### Ethereum State와 EVM

Ethereum의 State는 World State라고 부르며, Account Address에서 Account State로 가는 대응이다. Account State는 네 가지로 이루어진다. 아래 이름은 논문의 표기이고, [Ethereum 문서](https://ethereum.org/developers/docs/accounts/)의 Field 이름은 balance, nonce, codeHash, storageRoot이다.

- Balance: Account가 가진 Ether의 양

- Nonce: Account가 보낸 Transaction의 수. 논문의 설명이다. Contract Account(Smart Contract Code를 가진 Account)에서는 그 Account가 Contract 생성을 실행할 때 올라가는 값이다. 생성 도중 초기화 Code가 실패해도 올라간 값이 그대로 남을 수 있으므로, 성공적으로 만든 Contract의 수와 항상 같지는 않다. 현재 Ethereum에서는 다른 Account가 보낸 Transaction에 담긴 Authorization을 처리할 때에도 서명한 Account의 Nonce가 올라간다([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)). 논문의 실험 시기에는 없던 규칙이다

- Code Hash: Smart Contract Code의 Hash. Code가 없는 Account에서는 빈 문자열의 Hash이다

- Storage Hash: Account의 Key-Value Storage를 담은 Merkle Patricia Trie(MPT)의 Root Hash

Storage는 256 Bit 정수에서 256 Bit 정수로 가는 대응이다. 이 대응의 Key 하나가 가리키는 칸을 Storage Slot이라고 한다.

EVM은 256 Bit Word를 쓰는 Stack Machine이다. 논문이 다루는 Data 영역은 아래 세 가지이다. EVM에는 이 밖에 현재 호출의 입력 Data를 담는 Calldata, Transaction이 끝나면 지워지는 Transient Storage([EIP-1153](https://eips.ethereum.org/EIPS/eip-1153)) 같은 영역도 있다. Contract가 다른 Contract를 호출하면 그 호출에는 별도의 Calldata가 전달된다.

| 영역 | 성격 | 접근 Instruction |
| --- | --- | --- |
| Stack | 연산의 입력과 출력을 두는 곳 | PUSH, POP, SWAP, DUP |
| Memory | Byte 단위 주소를 쓰는 휘발성 영역 | MLOAD, MSTORE, MSTORE8 |
| Storage | 영속적인 Key-Value 영역 | SLOAD, SSTORE |

이 글에서 Operation은 Transaction이 실행하는 EVM Instruction 하나의 실행을 뜻한다. 각 Operation에는 Gas 비용이 붙고, Transaction을 보낸 쪽이 이를 낸다.

### Concurrency Control

Concurrency Control은 여러 Transaction을 동시에 실행하면서도 각 Transaction이 다른 Transaction의 영향을 보지 않는 것처럼 만드는 기법이다. Database Management System(DBMS)에서 먼저 발전했다.

Conflict는 서로 다른 Transaction의 두 Operation이 같은 대상에 접근하고, 그중 하나 이상이 쓰기일 때 생긴다. Concurrency Control Algorithm은 Conflict를 다루는 방식에 따라 둘로 나뉜다.

- Pessimistic(비관적) 방식: Lock으로 Conflict를 미리 막는다. Two-Phase Locking(2PL)이 대표적이다.

- Optimistic(낙관적) 방식: Conflict가 드물다고 가정하고 먼저 실행한다. 실행한 뒤에 결과를 검증하고, 검증에 실패하면 Transaction을 Abort(중단)하고 다시 실행한다. Optimistic Concurrency Control(OCC)이 대표적이다.

Commit은 검사를 마친 Transaction의 결과를 다음 Transaction이 참조할 State에 반영하는 것이다. 논문은 Blockchain에 전통적인 DBMS에 없는 제약이 있다고 설명한다. Transaction은 Block에 적힌 순서대로 Commit되어야 한다. 논문이 설명하는 Blockchain용 2PL 변형은 Block의 순서에 따라 Lock을 얻고, OCC 변형은 앞선 Transaction이 모두 Commit된 뒤에야 다음 Transaction을 검증한다.

순서를 미리 정하는 방식이 Blockchain에만 있는 것은 아니다. [Calvin](https://cs.yale.edu/homes/thomson/publications/calvin-ieee13.pdf) 같은 Database는 Transaction의 순서를 먼저 정하고, 그 순서로 직렬 실행한 것과 같은 결과를 보장한다. 또한 모든 Blockchain용 OCC가 앞선 Transaction의 Commit을 기다린 뒤에 검증하는 것도 아니다. 뒤에 나오는 Block-STM은 검증을 병렬로 수행하고 필요하면 다시 검증한다.

### Static Single Assignment

SSA는 각 변수에 값을 정확히 한 번만 대입하고, 변수를 쓰기 전에 반드시 정의하는 Program 표현 형식이다. 대입문의 왼쪽에 놓인 변수는 Definition(정의)이고, 오른쪽에 놓인 변수는 Use(사용)이다. 변수마다 Definition이 하나뿐이므로, 한 변수의 Definition과 그 변수를 쓰는 모든 Operation을 잇는 Definition-Use Chain이 명확하게 정해진다.

## Problem

### Hot Spot Problem

Blockchain Workload에서는 접근이 소수의 대상에 몰린다. 논문은 이를 Hot Spot Problem이라고 부른다. 논문이 2022년 1월 1일부터 2022년 7월 1일까지의 Ethereum을 측정한 결과는 다음과 같다.

- 약 1천만 개 Contract 중 0.1%가 전체 호출의 76%를 받는다.

- 약 2억 개 Storage Slot 중 0.1%가 전체 Storage 접근의 62%를 받는다.

- 가장 많이 호출된 Contract 10개가 전체 호출의 약 25%를 차지한다. 그중 9개가 Ethereum Request for Comments 20([ERC20](https://eips.ethereum.org/EIPS/eip-20)) Token Contract이다.

62%의 분모는 Storage 접근 횟수이다. 이 수치만으로 Transaction 중 몇 퍼센트가 Conflict를 겪는지는 알 수 없다.

또한 논문은 Blockchain에서 가장 흔한 Storage 접근 형태가 Read-Modify-Write(RMW)라고 적는다. RMW는 값을 읽고, 고치고, 같은 자리에 다시 쓰는 것이다. 동시에 실행되는 여러 Transaction이 같은 Storage Slot에 RMW를 하면 서로 Conflict 관계가 된다. 논문은 이것이 기존 Concurrency Control Algorithm의 성능을 크게 떨어뜨린다고 적는다.

→ 문제: 이런 Workload에서 2PL은 Transaction이 Lock을 오래 기다리거나 우선순위가 높은 Transaction에게 선점된다. OCC는 Conflict 비율이 높아 Abort가 많아진다.

### Transaction-Level Conflict Resolution의 한계

논문은 기존 Algorithm의 성능이 낮은 근본 원인을 Conflict를 Transaction 단위로 다루는 데서 찾는다. 기존 Algorithm은 Transaction을 쪼갤 수 없는 하나의 단위로 본다. 2PL은 Lock이 겹치면 Transaction 전체를 기다리게 하고, OCC는 검증에 실패하면 Transaction 전체를 Abort한다. 실제로 영향을 받는 Operation이 일부뿐이어도 그렇다.

ERC20 Contract의 `transferFrom`으로 예를 든다. 아래는 논문의 예시를 필요한 부분만 남겨 다시 쓴 것이다.

```solidity
function transferFrom(from, to, amount) {
    // (1) 허용량 확인과 차감
    require(allowances[from][msg.sender] >= amount);
    allowances[from][msg.sender] -= amount;
    // (2) 잔액 확인과 이동
    require(balances[from] >= amount);
    balances[from] -= amount;
    balances[to] += amount;
}
```

`balances`는 Account별 Token 잔액이고, `allowances`는 소유자가 제3자에게 대신 보내도록 허용한 양이다. `balances[A]`는 Token Contract가 자신의 Storage에 기록한 A의 Token 잔액이다. A Account의 Balance에 기록된 Ether 잔액과는 다른 값이다. 두 Transaction이 동시에 실행된다고 하자.

- tx1: D가 `transferFrom(A, B, value1)`을 호출한다.

- tx2: E가 `transferFrom(A, C, value2)`를 호출한다.

두 Transaction은 `balances[A]`를 함께 읽고 쓰므로 Conflict가 난다. A의 처음 잔액을 x라고 하자. 두 Transaction이 동시에 x를 읽으면 tx1은 x - value1을, tx2는 x - value2를 계산한다. 두 결과를 그대로 쓰면 뒤에 쓴 값만 남아 A의 잔액은 한 번만 줄어든다. 두 전송이 모두 성공하는 경우 올바른 결과는 x - value1 - value2이다. 잔액이 모자라 뒤의 전송이 실패하는 경우는 Constraint Guard를 설명할 때 다룬다. 그러나 나머지는 서로 겹치지 않는다. tx1은 `allowances[A][D]`와 `balances[B]`를 쓰고, tx2는 `allowances[A][E]`와 `balances[C]`를 쓴다. A의 잔액이 두 전송을 모두 감당할 만큼 있으면, B와 C의 잔액은 Conflict와 무관하게 각각 value1, value2만큼 늘어난다.

→ 문제: Transaction 단위로 처리하면 `balances[A]` 하나 때문에 tx2 전체가 기다리거나, Abort되어 처음부터 다시 실행된다.

## Key Idea: Operation-Level Conflict Resolution

⇒ 해결: Conflict에 직접 또는 간접으로 의존하는 Operation만 순서대로 다시 실행하고, 나머지 Operation은 병렬 실행의 결과를 그대로 쓴다.

위 예시에서의 진행은 다음과 같다.

1. tx1과 tx2를 OCC처럼 병렬로 실행한다.

2. tx1을 검증하고 Commit한다.

3. tx2를 검증한다. tx2는 tx1이 고친 `balances[A]`를 보지 못하고 실행했으므로 검증에 실패한다.

4. tx2를 Abort하지 않는다. `balances[A]`의 새 값에 의존하는 Operation만 다시 실행하고 Commit한다. 잔액을 차감하는 계산과 그 앞의 잔액 검사가 여기에 해당한다.

이 방식에서 동시에 실행하는 단위는 Transaction이고, 다시 실행할 범위를 고르는 단위는 Operation이다. 논문은 Blockchain Workload의 Conflict 대부분이 소수의 Operation에만 영향을 준다는 선행 연구를 근거로 든다.

### Constraint Guard

다시 실행하는 것만으로는 정확하지 않은 경우가 있다. tx1이 실행된 뒤 A의 잔액이 tx2를 감당하지 못한다면, tx2는 `require(balances[from] >= amount)`에서 실패해야 한다. 이때 차감하는 줄만 다시 실행하면 틀린 결과가 나온다.

이를 막기 위해 Constraint Guard(제약 검사)를 둔다. Constraint Guard는 "처음 실행할 때 성립했던 조건이 다시 실행할 때도 성립하는가"를 확인하는 검사이다. 예시에서는 두 `require` 지점에 Constraint Guard가 들어간다. Redo 중에 Constraint Guard가 깨지면 Transaction을 Abort하고 처음부터 다시 실행한다.

아래는 이해를 돕기 위해 이 글이 덧붙인 경우 구분이다. 두 전송량을 모두 10이라고 하자.

- x가 20 이상인 경우: tx1을 반영한 뒤에도 A의 잔액이 10 이상 남으므로 잔액 검사를 통과한다. tx2의 차감 결과는 x - 20이 된다. Redo가 성공하려면 나머지 Constraint Guard도 모두 유지되어야 한다. x가 정확히 20일 때 생기는 Gas 문제는 검토에서 다룬다.

- x가 10 이상 20 미만인 경우: 두 Transaction 모두 처음에는 잔액 검사를 통과한다. tx1을 반영한 뒤에는 A의 잔액이 10 미만이므로 Constraint Guard가 깨진다. tx2는 처음부터 다시 실행된다.

둘째 경우에 다시 실행한 tx2는 [`require`](https://docs.soliditylang.org/en/v0.8.17/control-structures.html#panic-via-assert-and-error-via-require)에서 Revert(호출 중에 일어난 State 변경의 취소)된다. 먼저 차감했던 E의 허용량은 원래대로 돌아가고 C의 잔액도 늘지 않는다. tx1의 결과는 그대로 남는다. tx2를 보낸 E는 사용한 Gas의 수수료를 내고 Nonce도 증가한다.

Redo의 실패와 Transaction의 실패는 다르다. Redo의 실패는 처음 실행한 결과를 재사용할 수 없다는 뜻이다. Transaction의 성공 여부는 처음부터 다시 실행한 결과로 정해진다. 다른 Contract라면 바뀐 조건에서 다른 실행 경로를 따라 정상적으로 끝날 수도 있다.

### EVM Bytecode 수준에서의 어려움

이 생각을 Solidity Source가 아니라 EVM Bytecode 수준에서 구현하려면 두 가지가 어렵다.

1. **Conflict에 의존하는 Operation 식별**: EVM Operation은 앞선 Operation의 결과를 직접 입력으로 받지 않는다. Stack, Memory, Storage로 이루어진 Runtime Context에서 입력을 꺼낸다. 그래서 어떤 입력이 어느 Operation에서 왔는지가 Bytecode에 드러나지 않는다. 식별은 빠뜨려도 안 되고 넘쳐도 안 된다.

2. **Conflict에 의존하는 Operation의 재실행**: Operation을 실행하려면 그 시점의 Runtime Context가 필요하다. ADD는 Stack 맨 위 두 값을, MLOAD는 그 시점의 Memory 내용을 알아야 한다. 일부 Operation만 다시 실행할 때 이 Context를 복원하기 어렵다.

## SSA Operation Log

⇒ 해결: EVM Bytecode를 분석하지 않는다. 대신 Transaction을 실행하는 동안 Operation들을 SSA 형식으로 기록한다. 이 기록이 SSA Operation Log이다.

SSA Operation Log에서 각 Operation의 입력은 다음 세 가지 중 하나로 명시된다.

1. Immediate Value(즉시 값, 실행 중에 바뀌지 않는 상수)

2. 앞선 Operation의 출력

3. Committed Storage Slot. 현재 Transaction의 앞선 Operation이 쓰지 않은 Storage Slot을 말한다. 이 값은 앞선 Transaction들이 Commit한 State에서 온다.

**Why 이 구조로 해결되는가?**

- 입력의 출처가 Log에 적혀 있으므로 Definition-Use Chain을 따라가면 Conflict에 의존하는 Operation을 정확히 찾을 수 있다. (어려움 1 해결)

- 입력을 Runtime Context가 아니라 Definition Operation의 결과에서 다시 구성할 수 있다. Stack과 Memory를 복원할 필요가 없다. (어려움 2 해결)

### 예시: tx2의 SSA Operation Log

| LSN | Operation | 대응하는 Source | 종류 |
| --- | --- | --- | --- |
| L1 | `v1 = SLOAD(&allowances[A][E])` | 허용량 `require` | |
| L2 | `v2 = LT(v1, value2)` | 허용량 `require` | |
| L3 | `ASSERT_EQ(v2, 0)` | 허용량 `require` | Constraint Guard |
| L4 | `v3 = SUB(v1, value2)` | 허용량 차감 | |
| L5 | `SSTORE(&allowances[A][E], v3)` | 허용량 차감 | |
| L6 | `v4 = SLOAD(&balances[A])` | 잔액 `require` | |
| L7 | `v5 = LT(v4, value2)` | 잔액 `require` | |
| L8 | `ASSERT_EQ(v5, 0)` | 잔액 `require` | Constraint Guard |
| L9 | `v6 = SUB(v4, value2)` | A 잔액 차감 | |
| L10 | `SSTORE(&balances[A], v6)` | A 잔액 차감 | |
| L11 | `v7 = SLOAD(&balances[C])` | C 잔액 증가 | |
| L12 | `v8 = ADD(v7, value2)` | C 잔액 증가 | |
| L13 | `SSTORE(&balances[C], v8)` | C 잔액 증가 | |

LSN은 Log Sequence Number로, Log Entry의 순번이다. LT는 왼쪽 값이 오른쪽 값보다 작으면 1을, 아니면 0을 낸다. `ASSERT_EQ(v5, 0)`은 "잔액이 보내려는 양보다 작지 않다"는 조건이 유지되는지 확인한다. `ASSERT_EQ`는 ParallelEVM이 Log에 추가한 검사이며 EVM Instruction이 아니다.

`balances[A]`에 Conflict가 생겼을 때의 Redo는 다음과 같다.

1. Conflict가 난 값을 처음 들여온 Operation은 L6이다.

2. L6에서 Definition-Use Chain을 따라가면 L7, L8, L9, L10이 나온다. L1부터 L5, L11부터 L13은 의존하지 않는다.

3. L6의 `v4`를 tx1이 Commit한 값으로 바꾼다. Storage를 다시 읽을 필요는 없다. Validation에서 이미 올바른 값을 읽었기 때문이다.

4. L7부터 L10까지를 다시 실행한다. L8에서 `v5`가 여전히 0이면 계속 진행하고, 아니면 Redo는 실패한다.

5. `balances[A]`에 올바른 값이 기록된다.

13개 Entry 중 L7부터 L10까지 4개만 다시 처리된다. L6은 다시 실행하지 않고 값만 바꾼다.

## ParallelEVM Design

ParallelEVM은 OCC의 변형이다. OCC와 다른 점은 검증에 실패한 Transaction을 바로 Abort하지 않고 Redo Phase로 보낸다는 것이다. 실행은 네 Phase로 나뉜다.

```
Transactions (병렬 실행)
      |
      v
  Read Phase  -->  Validation Phase  --성공-->  Write Phase: Commit
                         |                            ^
                        실패                          |
                         v                            |
                    Redo Phase  ------성공------------+
                         |
                        실패
                         v
                    Write Phase: Abort 후 재실행하여 Commit
```

1. **Read Phase**: Transaction들을 병렬로, Speculative(투기적, 결과가 유효한지 모르는 상태에서 먼저 실행하는 방식)하게 실행한다. Transaction마다 읽고 쓴 Key-Value 쌍을 Read Set과 Write Set으로 기록하고, SSA Operation Log를 만든다.

2. **Validation Phase**: 앞선 Transaction이 모두 Commit된 뒤에 진행한다. Read Set의 모든 Key를 다시 읽어, 처음 읽은 값과 같은지 확인한다. 모두 같으면 Write Phase로, 하나라도 다르면 Redo Phase로 간다.

3. **Redo Phase**: SSA Operation Log로 Conflict에 의존하는 Operation을 찾아 다시 실행한다. 모든 Constraint Guard가 유지되면 Write Phase로 가서 Commit한다. 하나라도 깨지면 Transaction을 Abort한다.

4. **Write Phase**: Validation 또는 Redo를 통과한 Transaction은 Write Set을 Storage에 Commit한다. Redo에 실패한 Transaction은 여기서 다시 실행한 뒤 Commit한다.

Conflict와 Validation 실패는 판단 기준이 다르다. Conflict는 접근 방식으로 판단하고, Validation 실패는 실제로 읽은 값을 대조해 판단한다. tx1이 쓰고 tx2가 읽는 Storage Slot이 있으면 두 접근은 Conflict 관계이다. 그래도 tx2가 tx1이 Commit한 값을 이미 읽었고 다른 입력도 모두 같다면 Validation을 통과한다.

Validation과 Redo의 Constraint Guard도 서로 다른 것을 확인한다. Validation은 입력이 바뀌었는지를, Constraint Guard는 바뀐 입력으로도 처음 실행한 결과를 재사용할 수 있는지를 확인한다.

## SSA Operation Log Generation

SSA Operation Log는 Read Phase에서 실행과 함께 만들어진다. 핵심은 Data의 흐름을 추적해서 각 입력의 Definition Operation을 찾는 것이다. Log Entry 하나는 다음 Field를 가진다.

| Field | 내용 |
| --- | --- |
| LSN | Entry를 식별하는 순번 |
| Opcode | Operation의 Instruction Code |
| Operands | Operation의 입력 |
| Result | Operation의 출력 |
| Def | 입력의 Definition Operation. `stack`, `storage`, `memory` 세 하위 Field로 나뉜다 |

### Stack: Shadow Stack

`def.stack[i]`는 i번째 Stack 입력을 만든 Entry의 LSN이다. 그 입력이 앞선 Log Entry의 결과가 아니면 NULL이다.

이 값을 채우기 위해 Shadow Stack을 둔다. Shadow Stack은 실제 Stack과 같은 모양으로 움직이며, 실제 Stack의 각 항목이 어느 Entry의 결과인지를 담는다.

| 실제 Operation | Shadow Stack의 동작 |
| --- | --- |
| PUSH | NULL을 넣는다 (상수이므로) |
| POP, SWAP, DUP | 실제 Stack과 똑같이 조정한다 |
| 그 밖의 계산 Operation | 입력에 대응하는 Shadow 항목들을 꺼낸다. 모두 NULL이면 결과도 상수이므로 NULL을 넣는다. 하나라도 NULL이 아니면 새 Log Entry를 만들고, 꺼낸 항목들을 `def.stack`에 적고, 새 Entry의 LSN을 넣는다 |

예시: Stack에 30과 20이 있고, Shadow Stack에는 8과 NULL이 있다. 30은 8번 Entry의 결과이고 20은 상수라는 뜻이다. 여기서 ADD를 실행하면 다음과 같이 된다.

- 새 Entry: LSN 9, Opcode ADD, Operands (30, 20), Result 50, `def.stack` (8, NULL)

- 실제 Stack: 50

- Shadow Stack: 9

이후의 Operation은 Stack 맨 위의 50이 9번 Entry에서 왔다는 것을 알 수 있다.

### Storage: latest_writes와 direct_reads

SLOAD는 두 종류로 나뉜다.

- Type I: Committed Storage Slot을 읽는다. 읽은 값이 같은 Transaction의 앞선 SSTORE에서 온 것이 아니므로 `def.storage`는 NULL이다.

- Type II: 같은 Transaction의 앞선 SSTORE가 쓴 값을 읽는다. `def.storage`는 같은 Storage Slot에 쓴 가장 최근 SSTORE의 LSN이다.

둘을 구분하기 위해 Transaction마다 두 개의 대응표를 유지한다.

- `latest_writes`: Storage Slot마다 가장 최근 SSTORE의 LSN을 담는다.

- `direct_reads`: Storage Slot마다 Type I SLOAD들의 LSN 집합을 담는다.

동작 규칙은 다음과 같다.

- Slot A에 SSTORE를 실행하면 `latest_writes[A]`를 그 Operation의 LSN으로 고친다.

- Slot A에 SLOAD를 실행할 때 `latest_writes`에 A가 없으면 Type I이다. `def.storage`를 NULL로 두고 `direct_reads[A]`에 LSN을 넣는다.

- `latest_writes`에 A가 있으면 Type II이다. `def.storage`에 `latest_writes[A]`를 적는다.

첫 SSTORE 전에 같은 Storage Slot을 여러 번 읽으면 그 SLOAD는 모두 Type I이다. 실행이 끝나면 `direct_reads`에는 앞선 Transaction의 값을 직접 읽은 SLOAD가 모두 들어 있다. Redo Phase는 이 표로 잘못된 값을 읽은 SLOAD를 찾는다.

두 종류를 구분해야 하는 이유는 다음과 같다. 예시의 L6은 Type I이다. L10 뒤에 같은 Storage Slot을 다시 읽는다면 그 SLOAD는 L10이 쓴 값을 읽으므로 Type II이다. 둘을 구분하지 않고 모든 읽기 결과를 tx1 직후의 값으로 바꾸면 tx2가 직접 차감한 결과가 사라진다.

`def.storage`가 NULL이어도 Storage Slot의 Key를 계산한 Operation은 있을 수 있다. Key는 Stack 입력이므로 `def.stack`으로 따로 추적된다. 읽어 온 값의 출처와 읽을 위치의 출처는 별개이다.

### Memory: Shadow Memory

EVM의 Memory Operation은 임의의 Byte 주소에서 읽고 쓸 수 있다. 접근 범위가 일정한 단위로 정렬되어 있다는 보장이 없다. 그래서 여러 쓰기가 같은 Byte 범위에 겹칠 수 있고, 한 번의 읽기가 여러 쓰기에 의존할 수 있다.

이를 추적하기 위해 Shadow Memory를 둔다. MSTORE 또는 MSTORE8이 Byte를 쓸 때마다 Shadow Memory의 같은 위치에 `<LSN, offset>`을 적는다. LSN은 쓴 Operation의 순번이고, offset은 그 Operation이 쓴 첫 Byte로부터의 거리이다.

Memory를 읽는 Operation의 `def.memory`에는 `<start, len, lsn, offset>` 형태의 Tuple이 여러 개 들어간다. "읽은 범위의 [start, start+len) Byte는 lsn번 Entry의 Result 중 [offset, offset+len) Byte에 의존한다"는 뜻이다.

예시:

1. LSN 3: `MSTORE(주소 0, 값 0xFF...FF)`. 0번부터 31번 Byte에 32 Byte를 쓴다.

2. LSN 8: `MSTORE8(주소 16, 값 0x00)`. 16번 Byte 하나를 덮어쓴다.

이때 Shadow Memory는 0번부터 15번 Byte가 `<3,0>`부터 `<3,15>`, 16번 Byte가 `<8,0>`, 17번부터 31번 Byte가 `<3,17>`부터 `<3,31>`이 된다. 이 32 Byte를 MLOAD로 읽으면 `def.memory`는 다음과 같다.

| start | len | lsn | offset |
| --- | --- | --- | --- |
| 0 | 16 | 3 | 0 |
| 16 | 1 | 8 | 0 |
| 17 | 15 | 3 | 17 |

### Constraint Guard Generation

Constraint Guard는 `ASSERT_EQ` Log Entry로 기록된다. 논문이 구체적인 형식을 설명하는 것은 Control-Flow Constraint이다. 이 경우 Entry는 Read Phase에서 관찰한 입력값과, 그 값을 만든 Definition Operation의 LSN을 담는다. Redo Phase에서는 기록된 값과 Definition Operation의 현재 Result를 비교한다. 같으면 통과이고, 다르면 Redo는 실패한다. Data-Flow Constraint는 같은 `ASSERT_EQ`로 주소 입력을 고정한다고 설명한다. Gas-Flow Constraint는 `ASSERT_EQ`로 다시 실행한 Operation의 Gas 비용이 처음 실행의 비용과 같은지 확인한다고 설명한다.

Constraint는 세 종류이다.

| 종류 | 보장하는 것 | 생성 조건 |
| --- | --- | --- |
| Control-Flow Constraint | Redo의 실행 경로가 Read Phase의 실행 경로와 같다 | JUMPI, JUMP 같은 Control-Flow Operation의 입력(분기 조건, 목적지)이 상수가 아닐 때. 대응하는 Shadow Stack 항목이 NULL이 아닌 경우이다 |
| Data-Flow Constraint | Operation 사이의 Data 의존 관계가 그대로이다 | MLOAD, MSTORE처럼 Runtime Context에 접근하는 Operation의 대상 주소가 상수가 아닐 때 |
| Gas-Flow Constraint | Transaction의 총 Gas 비용이 그대로이다 | Gas 비용이 실행 상황에 따라 달라지는 Instruction마다 |

각 Constraint가 필요한 이유는 다음과 같다.

- Control-Flow: 분기 방향이 바뀌면 실행되는 Operation의 열 자체가 달라진다. 이 경우 Log는 더 이상 Transaction의 실행을 대표하지 못한다. 예시의 `require` 지점에 들어간 `ASSERT_EQ`는 비교 결과를 고정해 분기 방향을 유지하므로 이 종류로 볼 수 있다. 논문이 예시의 Constraint Guard가 어느 종류인지 명시하지는 않는다.

- Data-Flow: MSTORE의 대상 주소가 바뀌면 그 값을 읽는 Operation이 달라진다. Log에 기록된 의존 관계가 틀려지므로, Conflict에 의존하는 Operation을 올바르게 찾을 수 없다. 논문의 정확성 증명은 Storage Operation의 대상 Storage Slot도 이 Constraint로 고정된다고 전제한다.

- Gas-Flow: EVM Instruction은 Gas 비용이 고정인 것과 실행 상황에 따라 달라지는 것으로 나뉜다. 논문은 SSTORE가 Slot을 0에서 0이 아닌 값으로 바꿀 때 그 반대보다 Gas를 더 쓴다는 점을 예로 든다. 정확한 비용은 Transaction 시작 시의 값, 쓰기 직전의 값, 새 값에 따라 정해진다([EIP-2200](https://eips.ethereum.org/EIPS/eip-2200)). 그 Storage Slot이 Cold 상태인지에 따라서도 달라진다. Cold 상태는 해당 Transaction에서 아직 접근하지 않은 상태를 말하며, 이 상태의 Slot에 쓰면 2,100 Gas가 더 든다([EIP-2929](https://eips.ethereum.org/EIPS/eip-2929)). Transaction의 Access List에 미리 적어 둔 Slot은 처음 접근하더라도 Cold 상태가 아니다([EIP-2930](https://eips.ethereum.org/EIPS/eip-2930)). 같은 Transaction에서 이미 고친 Slot이면 두 방향의 비용이 같을 수도 있다. Gas 총량이 달라지면 Transaction Fee가 달라지므로, 다시 실행한 Operation의 Gas 비용이 처음과 같아야 한다.

### Definition-Use Graph

`def` Field는 "이 Operation이 의존하는 Operation"을 알려 준다. Redo Phase에는 반대 방향, 곧 "이 Operation에 의존하는 Operation"이 필요하다.

그래서 Log를 만들면서 Definition-Use Graph(DUG)를 함께 만든다. Log Entry 하나가 Node 하나이다. entry1에서 entry2로 가는 Edge는 entry2가 entry1의 Result를 쓴다는 뜻이다.

## Redo Phase

입력은 SSA Operation Log, DUG, 그리고 Conflict가 난 Storage Slot과 그 올바른 값의 대응표이다. 출력은 Redo의 성공 여부이다.

1. `direct_reads`에서 Conflict가 난 Storage Slot을 직접 읽은 SLOAD Entry를 모두 찾는다. 이들을 Source Entry라고 하자.

2. 각 Source Entry의 Result를 올바른 값으로 바꾼다.

3. DUG에서 Source Entry로부터 Depth-First Search(DFS)를 해서 Source Entry에 의존하는 모든 Entry를 찾는다.

4. 찾은 Entry 중 Source Entry를 뺀 나머지를 순서대로 처리한다.

   - `ASSERT_EQ`이면 기록된 값과 Definition Operation의 현재 Result를 비교한다. 다르면 실패로 끝낸다.

   - 그 밖의 Entry이면 `def` Field로 입력을 다시 구성하고, Operation을 다시 실행하고, Result를 고친다.

5. 끝까지 처리하면 성공이다.

각 Entry를 다시 실행하려면 그 입력을 만드는 Entry가 먼저 처리되어 있어야 한다. 예시에서는 L7의 새 결과를 얻은 뒤에 L8을 검사해야 한다. Log의 원래 순서(LSN 순서)로 처리하면 이 조건이 만족된다. 논문은 DFS로 찾은 Entry를 어떤 순서로 정렬하는지 명시하지 않는다.

## Correctness

논문은 ParallelEVM이 직렬 실행과 같은 결과를 낸다는 것을 두 Lemma와 한 Theorem으로 보인다.

**Lemma 1 (SSA Operation Log와 EVM Bytecode의 동등성).** SSA Operation Log 전체를 어떤 Storage 위에서 다시 실행했을 때 모든 Constraint Guard가 만족되면, 그 결과는 같은 Storage 위에서 Transaction을 직접 다시 실행한 결과와 같다.

증명은 두 부분이다.

- 다시 실행했을 때의 Bytecode 열이 Read Phase의 Bytecode 열과 같다고 가정하고, Log Entry와 대응하는 Bytecode의 결과가 같음을 귀납법으로 보인다. Gas 비용은 Gas-Flow Constraint가 보장한다. Stack 입력은 EVM Bytecode가 입력값과 무관하게 Stack의 크기와 순서를 결정적으로 바꾼다는 점에서 나온다. Storage 입력과 Memory 입력은 Data-Flow Constraint가 대상 위치를 고정한다는 점에서 나온다.

- 두 Bytecode 열이 실제로 같음을 귀류법으로 보인다. 처음으로 달라지는 지점이 있다면 그 직전은 목적지가 달라진 Control-Flow Operation이어야 하는데, 이는 Control-Flow Constraint가 만족되었다는 것과 모순이다.

**Lemma 2 (부분 재실행과 전체 재실행의 동등성).** Log를 Storage S1 ∪ S2 위에서 실행한 결과는, Log를 S1 ∪ S3 위에서 실행한 뒤 S3에 의존하는 Entry만 S3을 S2로 바꾸어 다시 실행한 결과와 같다.

**Theorem 1.** ParallelEVM은 직렬 실행과 같은 결과를 낸다.

Lemma 2에 따라 Redo Phase의 부분 재실행은 Log 전체의 재실행과 같다. Lemma 1에 따라 성공한 Log 전체의 재실행은 Bytecode의 재실행과 같다. Redo가 실패하면 Write Phase에서 Bytecode를 다시 실행한다. 따라서 "Redo Phase 다음 Write Phase"는 OCC의 "Abort 후 재시작"과 같은 효과를 낸다. OCC의 Serializability(직렬 가능성, 병렬 실행의 결과가 어떤 직렬 실행의 결과와 같다는 성질)는 이미 알려져 있으므로 ParallelEVM도 직렬 실행과 같은 결과를 낸다.

Serializability는 어떤 직렬 순서와 결과가 같다는 성질이다. Blockchain에서는 Block에 적힌 순서와 결과가 같아야 한다. ParallelEVM은 앞선 Transaction이 모두 Commit된 뒤에 Validation을 하고 그 순서대로 Commit하므로, 결과가 같아지는 직렬 순서는 Block의 순서이다. 논문의 증명은 이 연결을 따로 적지 않는다.

## Evaluation

### 실험 환경

| 항목 | 내용 |
| --- | --- |
| Machine | 8 Core 16 Thread CPU, Memory 16GB, Ubuntu 22.04 |
| Baseline | Geth 1.10.17의 직렬 실행 |
| 비교 대상 | 2PL, OCC, Block-STM (모두 Go Ethereum에 통합) |
| Workload | Ethereum Mainnet Block 14,000,000(2022년 1월)부터 15,000,000(2022년 6월) |

Block-STM은 OCC에 협력형 Scheduler를 결합한 Software Transactional Memory(STM) 기반 병렬 실행 Engine이다. Abort된 Transaction의 Write Set으로 이후의 의존 관계를 추정한다.

구현의 정확성은 Ethereum Mainnet의 첫 1,400만 Block을 ParallelEVM으로 실행해 확인했다. 모든 Block에서 MPT Root가 Mainnet과 일치했다.

### 실제 Ethereum Block에서의 Speedup

Speedup(속도 향상)은 Baseline 대비 몇 배 빠른지를 뜻한다.

| Baseline | 2PL | OCC | Block-STM | ParallelEVM |
| --- | --- | --- | --- | --- |
| 1배 | 1.26배 | 2.49배 | 2.82배 | 4.28배 |

- 대부분의 Block은 2배에서 7배 사이이다.

- 약 0.88%의 Block에서는 ParallelEVM이 Baseline보다 느리다. 논문은 실행 시간이 긴 Transaction이 Redo Phase에서 실패하는 경우를 주된 원인으로 든다.

- 2PL이 낮은 이유: 순서가 앞선 Transaction이 순서가 뒤인 Transaction이 가진 Lock을 얻으려 하면, 뒤의 Transaction이 Abort된다.

- OCC와 Block-STM이 ParallelEVM보다 낮은 이유: Validation에 실패한 Transaction 전체를 다시 실행한다. ParallelEVM은 그중 Conflict에 의존하는 Operation만 다시 실행한다.

논문은 Block-STM 원 논문의 성능 향상이 Diem Benchmark에서 20배, Aptos Benchmark에서 17배라고 적는다. 이 수치의 측정 조건은 검토에서 다룬다. 이 논문에서의 수치가 훨씬 낮은 이유를 저자들은 Workload의 차이로 설명한다. Block-STM의 평가는 무작위로 생성한 전송 Transaction 위주의 합성 Workload를 썼고, 이는 실제 Blockchain의 Hot Spot을 담지 못한다. 실제 Workload에서는 Critical Path(Block 안에서 의존 관계로 이어진 가장 긴 Transaction 열)가 길어져 병목이 된다. 논문이 인용한 선행 연구들은 실제 Blockchain에서 병렬 실행의 최적 이득을 2배에서 8배로 보고한다.

### 조건별 실험

- **Thread 수**: 1개부터 16개까지 바꾸어 측정했다. 논문은 ParallelEVM이 2PL, OCC, Block-STM보다 높은 Speedup과 더 나은 확장성을 보인다고 서술한다. 그래프에서 읽은 근삿값으로, 16 Thread에서 ParallelEVM은 약 4.2배, Block-STM은 약 2.8배, OCC는 약 2.5배, 2PL은 1.2배에서 1.3배 사이이다.

- **Contention(경합)**: ERC20 Transaction으로 Block을 채우고 Conflict가 나는 Transaction의 비율을 조절했다. 0%는 Conflict가 전혀 없는 경우이고, 100%는 첫 Transaction을 뺀 모두가 Conflict를 만나는 경우이다. 비율이 낮을 때는 ParallelEVM, OCC, Block-STM의 Speedup이 비슷하다. 비율이 높아질수록 ParallelEVM과 나머지의 차이가 커진다. 그래프에서 읽은 근삿값으로, 0%에서는 네 Algorithm 모두 약 10배이고, 100%에서 ParallelEVM은 약 4배, Block-STM은 약 2배, OCC는 2배 미만, 2PL은 1배 미만이다.

- **Block당 Transaction 수**: 논문은 현재 Ethereum의 Block이 보통 200개를 넘지 않는 Transaction을 담는다고 적는다. Block 크기를 키워 가며 모의 실험한 결과, Transaction 수가 늘수록 Speedup이 꾸준히 커졌다. 그래프에서 읽은 근삿값으로, 100개일 때 약 4배이고 1,000개일 때 약 7배이다.

### 다른 최적화와의 결합

**State Prefetching.** Profiling 결과 ParallelEVM의 병목은 Storage Operation, 특히 SLOAD였다. Disk의 LevelDB에서 State를 읽는 시간이 길기 때문이다. State Prefetching은 필요한 Storage Slot을 미리 Memory에 올려 두는 기법이다. 논문은 Block을 두 번 실행하는 방식으로 이를 모의했다. 첫 실행은 Storage Slot을 미리 올리는 데 쓰고, 두 번째 실행의 시간을 쟀다.

| Prefetch만 | 2PL + Prefetch | OCC + Prefetch | Block-STM + Prefetch | ParallelEVM + Prefetch |
| --- | --- | --- | --- | --- |
| 2.89배 | 2.23배 | 3.25배 | 5.52배 | 7.11배 |

이 수치에는 첫 실행의 비용이 포함되지 않는다. 논문은 실제 환경의 Speedup이 Prefetching 기법의 효과에 달려 있으며, 그 기법 자체는 논문의 범위 밖이라고 밝힌다.

**Pre-execution.** Transaction이 Network에 알려진 시점과 Block에서 실행되는 시점 사이에는 시간이 있다. 이 시간에 Read Phase와 같은 방식으로 Transaction을 미리 실행해 SSA Operation Log를 만들어 둔다. 실제 실행 때는 Read Phase를 건너뛰고 Validation Phase부터 시작한다. 미리 읽은 값이 실제와 다르면 Redo Phase가 미리 만든 Log로 바로잡는다. Constraint Guard가 깨지면 이때에도 Transaction 전체를 다시 실행한다. 이 최적화를 모의한 결과는 평균 8.81배이다.

4.28배, 7.11배, 8.81배는 조건이 서로 다른 측정값이다. 서로 곱하거나 단계별로 더해지는 이득으로 해석할 수 없다.

### Overhead

| 항목 | 수치 |
| --- | --- |
| SSA Operation Log 생성 | Transaction당 평균 약 4.5%의 실행 시간 증가 |
| 실제 Contract 호출의 평균 EVM Instruction 수 | 2,559개 |
| SSA Operation Log의 평균 길이 | 127개 Entry (EVM Instruction 수의 5.0%) |
| Redo Phase에서 다시 실행되는 Entry | 평균 7개 (EVM Instruction 수의 0.3%) |
| Redo Phase에 쓰인 시간 | 전체 Block 처리 시간의 4.9% |
| Redo Phase에서 Conflict가 해결된 비율 | Conflict가 난 Transaction의 87% (논문의 표현) |
| Memory 사용량 | ParallelEVM 평균 9.48GB, 공식 Geth 9.08GB (4.41% 증가) |

Log가 Instruction 수의 5.0%로 줄어드는 이유는 PUSH, POP 같은 Stack 조작 Instruction과 Storage Slot에 의존하지 않는 Instruction이 Log에 들어가지 않기 때문이다. 논문은 이를 근거로, Log의 모든 Entry를 다시 실행해야 하는 경우에도 OCC가 Transaction 전체를 다시 실행하는 것보다 효율적이라고 설명한다.

수치를 읽을 때 주의할 점은 세 가지이다. 첫째, 5.0%와 0.3%는 개수의 비율이다. Log의 크기나 소요 시간의 비율이 아니다. 둘째, 4.5%는 Transaction 실행 시간 대비이고 4.9%는 Block 처리 시간 대비이다. 분모가 다르므로 둘을 더해 총비용으로 쓸 수 없다. 셋째, 논문은 87%의 분모를 Conflict가 난 Transaction이라고 적는다. Redo Phase에 들어가는 것은 Validation에 실패한 Transaction이므로, 이 글은 분모를 Validation에 실패한 Transaction으로 읽는다. 논문이 분모를 명확히 정의하지는 않으므로 이것은 추정이다. 이 해석을 따르면 나머지 13%는 Redo에 실패해 전체를 다시 실행한 것으로 추정된다. 전체 Transaction 중 몇 퍼센트가 다시 실행되는지는 이 수치로 알 수 없다. Conflict가 없는 경우에 대해 논문은 ParallelEVM의 Overhead가 OCC와 비교해 무시할 만하다고 적는다.

## Related Work와의 차이

| 분류 | 선행 연구 | ParallelEVM과의 차이 |
| --- | --- | --- |
| Transaction Decomposition | Transaction Chopping, MV3C, Piece-Wise Visibility(PWV) | MV3C와 PWV는 수동 주석이나 정적 분석으로 얻은 Transaction Program에 대한 사전 지식이 필요하다. ParallelEVM은 실행 중에 의존 관계를 만든다 |
| Blockchain 실행 가속 | Saraph와 Herlihy의 2단계 실행, OCC-DA, BlockPilot, ParBlockchain | BlockPilot은 Block에 Read Set과 Write Set 정보를 추가한다. ParBlockchain은 Read Set과 Write Set을 사전에 알아야 한다. ParallelEVM은 둘 다 필요 없고, Conflict를 Transaction 단위가 아닌 Operation 단위로 해결한다 |
| STM 기반 | Dickerson 등의 Miner-Replay 방식, OptSmart, Block-STM | Block-STM은 Conflict가 풀릴 때까지 Transaction 전체를 막거나 다시 시작한다. ParallelEVM은 처음에 Transaction 전체를 실행하고, Validation에 실패하면 Conflict에 의존하는 Operation만 다시 실행한다. Conflict와 무관한 Operation의 결과는 그대로 쓴다 |
| Speculative Execution | Forerunner | Forerunner는 Transaction에 대한 사전 예측에 기반한다. ParallelEVM은 사전 지식이 없어도 동작하고, Forerunner처럼 Pre-execution을 결합할 수도 있다 |

## 한계

논문이 밝힌 한계와 적용 범위는 다음과 같다.

- 1% 미만의 Block에서 직렬 실행보다 느리다. 저자들은 해결 방향으로 두 단계 구조를 제안한다. Miner 또는 Proposer가 병렬 실행 Schedule을 만들어 Block에 넣고, Validator는 그 Schedule대로 실행한다. SSA Operation Log로 Operation 단위 Schedule을 만드는 것이 향후 과제이다.

- 구현과 평가는 Ethereum에 한정된다. 저자들은 다른 EVM 호환 Blockchain에 쉽게 적용할 수 있고, Account 기반 State Model과 Stack 기반 Virtual Machine을 쓰는 EVM 비호환 Blockchain으로도 확장할 수 있다고 주장한다. 이 주장에 대한 실험은 논문에 없다.

## 검토

논문을 읽으며 확인한 점이다. 논문 안의 표기 문제, 논문에 설명이 없는 부분, 외부 자료와 대조한 점으로 나눈다.

**표기 문제**

1. Theorem 1의 증명은 부분 재실행이 "Read Phase 동안" 일어난다고 적는다. 설계 설명에 따르면 부분 재실행은 Redo Phase에서 일어난다. 오기로 판단한다.

2. Memory Overhead를 설명하는 문장의 주어가 System 이름이 아니라 "name"으로 인쇄되어 있다. 조판 오류로 판단한다.

3. `ASSERT_EQ` Entry의 표기가 본문과 Algorithm에서 다르다. 본문은 관찰한 값을 `operands` Field에, Definition Operation의 LSN을 `def.stack` Field에 둔다고 설명한다. Algorithm은 둘을 `operands.value`와 `operands.lsn`으로 쓴다. 두 설명 모두 처음 기록한 값과 그 입력을 만든 Entry의 현재 Result를 비교한다는 점은 같다.

4. Committed Storage Slot의 정의가 두 곳에서 다르다. 주석은 "현재 Transaction의 앞선 Operation이 건드리지 않은 Slot"이라고 하고, Storage Log 생성 설명은 "앞선 Transaction이 쓴 Slot"이라고 한다. 실제 판정 규칙은 `latest_writes`에 없는 Slot, 곧 현재 Transaction이 아직 쓰지 않은 Slot이다. 이 글은 판정 규칙을 따랐다.

**설명이 없는 부분**

아래 항목은 논문에 서술이 없다는 뜻이다. 서술이 없다는 사실만으로 구현에서 해당 처리가 빠졌다고 볼 수는 없다.

5. 평균 4.28배를 측정할 때의 Thread 수가 명시되어 있지 않다. 실험 Machine은 16 Thread이다. Thread 수별 그래프에서 16 Thread일 때의 네 Algorithm 값(그래프에서 읽은 값)이 평균 Speedup 표의 값과 거의 같으므로, 16 Thread에서의 결과로 추정한다.

6. 정확성 검증은 첫 1,400만 Block에 대해 이루어졌고, 성능 평가는 Block 14,000,000부터 15,000,000에 대해 이루어졌다. 두 구간이 다르다. 또한 논문이 비교한 것은 State 전체를 요약한 MPT Root이다. Transaction별 실행 결과를 담은 Receipt까지 대조했는지는 적혀 있지 않다.

7. Prefetch와 결합한 실험에서 2PL + Prefetch(2.23배)는 Prefetch만 쓴 경우(2.89배)보다 낮다. 논문은 이 결과를 따로 설명하지 않는다.

8. Pre-execution 실험(8.81배)의 조건이 적혀 있지 않다. Prefetch를 함께 썼는지, 미리 실행한 Transaction의 비율이 얼마인지, 미리 실행하는 비용을 포함했는지 알 수 없다.

9. Redo Phase의 입력은 Conflict가 난 Storage Slot이다. Balance나 Nonce처럼 Storage Slot이 아닌 State에서 Conflict가 났을 때의 처리는 본문에 서술되어 있지 않다.

10. Gas-Flow Constraint에 대해 논문은 다시 실행한 Operation의 Gas 비용이 처음 실행의 비용과 같은지 확인한다고 적는다. 다시 실행한 Operation의 Gas 비용을 어떻게 구하는지와 이 `ASSERT_EQ` Entry의 Field 구성은 서술되어 있지 않다. 또한 논문은 SSTORE를 Gas 비용이 달라지는 Instruction의 예로 들지만, tx2의 SSA Operation Log 예시에는 SSTORE에 대한 `ASSERT_EQ`가 없다. 예시가 이를 생략한 것으로 판단한다.

11. Gas 환급의 처리가 서술되어 있지 않다. 앞의 경우 구분에서 x가 정확히 20이면 잔액 검사는 통과한다. 그런데 처음 실행에서는 `balances[A]`에 0이 아닌 값(10)을 쓰고, Redo에서는 0을 쓴다. SSTORE의 비용과 환급은 Transaction 시작 시의 값, 쓰기 직전의 값, 새 값에 따라 달라지고([EIP-2200](https://eips.ethereum.org/EIPS/eip-2200)), Storage Slot에 이미 접근했는지도 비용에 영향을 준다([EIP-2929](https://eips.ethereum.org/EIPS/eip-2929)). 0이 아닌 값을 0으로 만들면 환급이 생길 수 있다([EIP-3529](https://eips.ethereum.org/EIPS/eip-3529)). 따라서 잔액 비교의 결과가 같아도 Gas 처리까지 같다고 볼 수 없다. 이 경계에서 Redo가 채택되는지, 전체를 다시 실행하는지는 논문만으로 알 수 없다.

12. 동기 부분은 Source 한 줄만 다시 실행하면 된다고 설명하지만, SSA Operation Log 예시에서는 잔액 `require`에 해당하는 Operation(L7, L8)도 함께 다시 실행된다. 앞의 설명은 단순화한 것이다.

13. 논문은 Memory Operation의 예로 MLOAD, MSTORE, MSTORE8만 든다. KECCAK256이나 CALLDATACOPY처럼 Memory를 읽거나 쓰는 다른 Instruction의 처리는 서술되어 있지 않다. EVM에서 Stack과 Memory는 Contract 호출마다 새로 만들어지는데, 한 Contract가 다른 Contract를 호출하고 돌아올 때 Shadow Stack과 Shadow Memory를 어떻게 다루는지도 서술되어 있지 않다.

14. Theorem 1의 증명은 OCC의 Serializability에 기대지만, 결과가 같아지는 직렬 순서가 Block의 순서라는 점은 따로 적지 않는다. 이 점은 Block 순서대로 Validation하고 Commit한다는 설계에서 나온다.

**외부 자료와 대조한 점**

15. 논문은 Block-STM 원 논문의 수치를 Diem 20배, Aptos 17배라고만 적고, 자신의 실험과의 차이를 Workload의 차이로 설명한다. [Block-STM 논문](https://arxiv.org/abs/2203.06871)의 초록에서 이 수치는 32 Thread에서의 최댓값이다. 같은 논문의 본문은 32 Thread의 Diem 수치를 21배로 적어 초록과 다르고, 16 Thread 수치를 Diem 13배, Aptos 12배로 적는다. 이 논문의 실험 Machine은 Hardware Thread가 16개이므로 32 Thread 조건과 같지 않다. 다만 평균 4.28배를 측정할 때 실제로 쓴 Thread 수는 명시되어 있지 않으므로, Thread 수가 수치 차이에 얼마나 영향을 주었는지는 확정할 수 없다. 두 논문의 수치 차이에는 Workload 외에 실행 Program, 평균과 최댓값의 차이도 함께 들어 있다. ParallelEVM과 Block-STM을 비교할 때는 같은 실험에서 얻은 4.28배와 2.82배를 보는 것이 타당하다.

16. 평가에 쓴 Block(2022년 1월부터 6월)은 Ethereum이 2022년 9월 15일 [PoS로 전환](https://ethereum.org/roadmap/merge/)하기 전의 Block이다. 논문은 동기 부분에서 PoS 전환을 들지만, 평가 대상은 그 이전 시기의 Block이다.

## 결론

ParallelEVM은 Conflict를 Transaction 단위가 아니라 Operation 단위로 해결한다. 실행 중에 만든 SSA Operation Log로 Conflict에 의존하는 Operation만 찾아 다시 실행하고, Constraint Guard로 그 재실행이 Transaction을 처음부터 다시 실행한 것과 같은 결과를 내는지 확인한다. 실제 Ethereum Block에서 직렬 실행 대비 평균 4.28배의 Speedup을 얻었고, 이는 같은 조건의 OCC(2.49배)와 Block-STM(2.82배)보다 높다.