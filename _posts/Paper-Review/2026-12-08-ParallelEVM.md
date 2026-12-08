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

- **무엇을**: Ethereum Virtual Machine(EVM) 호환 Blockchain에서 Block 안의 Transaction을 병렬로 실행한다.
- **왜**: Blockchain Workload는 소수의 Contract와 Storage Slot에 접근이 몰린다. 기존 Concurrency Control(동시성 제어)은 Conflict(충돌)가 생기면 Transaction 전체를 기다리게 하거나 다시 실행하므로, 이런 Workload에서는 병렬 실행의 이득이 작다.
- **어떻게**: Conflict의 영향을 받는 Operation만 다시 실행한다. 이를 위해 실행 중에 Operation 사이의 Data 의존 관계를 기록하는 Static Single Assignment(SSA) Operation Log를 만들고, Optimistic Concurrency Control에 Redo Phase(Conflict에 의존하는 Operation만 다시 실행하는 단계)를 추가한다.

<br />

## Background

### Blockchain Throughput

Throughput(처리량)은 Block Time과 Block Size로 정해진다. Block Time은 새 Block이 만들어지는 평균 시간이고 Consensus Protocol이 정한다. Block Size는 Block Time 안에 처리할 수 있는 Transaction의 양이다.

논문은 Throughput의 병목이 Consensus에서 실행으로 옮겨 갔다고 본다. 근거는 다음과 같다.

1. 짧은 시간에 Block을 만드는 Consensus Protocol이 여럿 나왔다. Ethereum은 Proof-of-Stake(PoS)로 전환했고, Permissioned Blockchain은 더 공격적인 Consensus Protocol을 쓸 수 있다. 다만 논문은 Ethereum의 Block Time이 호환성 때문에 현재도 약 12초라고 주석에 적는다.
2. Transaction 실행 속도가 그대로인 채 Block Time만 줄면, 한 Block에 담을 수 있는 Transaction이 줄어든다.
3. Block Size를 무작정 키울 수도 없다. 성능이 낮은 Full Node가 저장 공간과 실행 속도의 한계로 뒤처진다.
4. Sharding은 저장 공간의 한계는 풀지만 실행 속도의 한계는 풀지 못한다. Transaction 대부분이 소수의 인기 Contract를 호출하므로 일부 Shard에 부하가 몰린다.

대부분의 Blockchain은 Block 안의 Transaction을 순서대로 하나씩 실행한다. 이 방식은 Multi-Core Processor의 병렬성을 쓰지 못한다.

### Ethereum State와 EVM

Ethereum의 State는 World State라고 부르며, Account Address에서 Account State로 가는 대응이다. Account State는 네 가지로 이루어진다.

- Balance: Account가 가진 Ether의 양
- Nonce: Account가 보낸 Transaction의 수
- Code Hash: Smart Contract Code의 Hash
- Storage Hash: Account의 Key-Value Storage를 담은 Merkle Patricia Trie(MPT)의 Root Hash

Storage는 256 Bit 정수에서 256 Bit 정수로 가는 대응이다. 이 대응의 Key 하나가 가리키는 칸을 Storage Slot이라고 한다.

EVM은 256 Bit Word를 쓰는 Stack Machine이다. Data를 두는 곳은 세 가지이다.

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
- Optimistic(낙관적) 방식: Conflict가 드물다고 가정하고 먼저 실행한다. Conflict가 발견되면 Transaction을 Abort(중단)하고 다시 실행한다. Optimistic Concurrency Control(OCC)이 대표적이다.

Blockchain에는 DBMS에 없는 제약이 있다. Transaction은 Block에 적힌 순서대로 Commit되어야 한다. 그래서 Blockchain용 2PL 변형은 Block의 순서에 따라 Lock을 얻고, OCC 변형은 앞선 Transaction이 모두 Commit된 뒤에야 다음 Transaction을 검증한다.

### Static Single Assignment

SSA는 각 변수에 값을 정확히 한 번만 대입하고, 변수를 쓰기 전에 반드시 정의하는 Program 표현 형식이다. 대입문의 왼쪽에 놓인 변수는 Definition(정의)이고, 오른쪽에 놓인 변수는 Use(사용)이다. 변수마다 Definition이 하나뿐이므로, 한 변수의 Definition과 그 변수를 쓰는 모든 Operation을 잇는 Definition-Use Chain이 명확하게 정해진다.

## Problem

### Hot Spot Problem

Blockchain Workload에서는 접근이 소수의 대상에 몰린다. 논문은 이를 Hot Spot Problem이라고 부른다. 논문이 2022년 1월 1일부터 2022년 7월 1일까지의 Ethereum을 측정한 결과는 다음과 같다.

- 약 1천만 개 Contract 중 0.1%가 전체 호출의 76%를 받는다.
- 약 2억 개 Storage Slot 중 0.1%가 전체 Storage 접근의 62%를 받는다.
- 가장 많이 호출된 Contract 10개가 전체 호출의 약 25%를 차지한다. 그중 9개가 Ethereum Request for Comments 20([ERC20](https://eips.ethereum.org/EIPS/eip-20)) Token Contract이다.

또한 논문은 Blockchain에서 가장 흔한 Storage 접근 형태가 Read-Modify-Write(RMW)라고 적는다. RMW는 값을 읽고, 고치고, 같은 자리에 다시 쓰는 것이다. 여러 Transaction이 같은 Storage Slot에 RMW를 하면 반드시 Conflict가 난다.

→ 문제: 이런 Workload에서 2PL은 Transaction이 Lock을 오래 기다리거나 우선순위가 높은 Transaction에게 선점된다. OCC는 Conflict 비율이 높아 Abort가 많아진다.

### Transaction-Level Conflict Resolution의 한계

논문은 기존 Algorithm의 성능이 낮은 근본 원인을 Conflict를 Transaction 단위로 다루는 데서 찾는다. 기존 Algorithm은 Transaction을 쪼갤 수 없는 하나의 단위로 본다. Conflict가 생기면 실제로 영향을 받는 Operation이 일부뿐이어도 Transaction 전체를 기다리게 하거나 Abort한다.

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

`balances`는 Account별 Token 잔액이고, `allowances`는 소유자가 제3자에게 대신 보내도록 허용한 양이다. 두 Transaction이 동시에 실행된다고 하자.

- tx1: D가 `transferFrom(A, B, value1)`을 호출한다.
- tx2: E가 `transferFrom(A, C, value2)`를 호출한다.

두 Transaction은 `balances[A]`를 함께 읽고 쓰므로 Conflict가 난다. 그러나 나머지는 서로 겹치지 않는다. tx1은 `allowances[A][D]`와 `balances[B]`를 쓰고, tx2는 `allowances[A][E]`와 `balances[C]`를 쓴다. A의 잔액이 두 전송을 모두 감당할 만큼 있으면, B와 C의 잔액은 Conflict와 무관하게 각각 value1, value2만큼 늘어난다.

→ 문제: Transaction 단위로 처리하면 `balances[A]` 하나 때문에 tx2 전체가 기다리거나, Abort되어 처음부터 다시 실행된다.

## Key Idea: Operation-Level Conflict Resolution

⇒ 해결: Conflict에 직접 또는 간접으로 의존하는 Operation만 순서대로 다시 실행하고, 나머지 Operation은 병렬 실행의 결과를 그대로 쓴다.

위 예시에서의 진행은 다음과 같다.

1. tx1과 tx2를 OCC처럼 병렬로 실행한다.
2. tx1을 검증하고 Commit한다.
3. tx2를 검증한다. tx2는 tx1이 고친 `balances[A]`를 보지 못하고 실행했으므로 검증에 실패한다.
4. tx2를 Abort하지 않는다. `balances[A]`의 새 값으로 `balances[from] -= amount`에 해당하는 Operation만 다시 실행하고 Commit한다.

논문은 Blockchain Workload의 Conflict 대부분이 소수의 Operation에만 영향을 준다는 선행 연구를 근거로 든다.

### Constraint Guard

다시 실행하는 것만으로는 정확하지 않은 경우가 있다. tx1이 실행된 뒤 A의 잔액이 tx2를 감당하지 못한다면, tx2는 `require(balances[from] >= amount)`에서 실패해야 한다. 이때 차감하는 줄만 다시 실행하면 틀린 결과가 나온다.

이를 막기 위해 Constraint Guard(제약 검사)를 둔다. Constraint Guard는 "처음 실행할 때 성립했던 조건이 다시 실행할 때도 성립하는가"를 확인하는 검사이다. 예시에서는 두 `require` 지점에 Constraint Guard가 들어간다. Redo 중에 Constraint Guard가 깨지면 Transaction을 Abort하고 처음부터 다시 실행한다.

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

LSN은 Log Sequence Number로, Log Entry의 순번이다. LT는 왼쪽 값이 오른쪽 값보다 작으면 1을, 아니면 0을 낸다. `ASSERT_EQ(v5, 0)`은 "잔액이 보내려는 양보다 작지 않다"는 조건이 유지되는지 확인한다.

`balances[A]`에 Conflict가 생겼을 때의 Redo는 다음과 같다.

1. Conflict가 난 값을 처음 들여온 Operation은 L6이다.
2. L6에서 Definition-Use Chain을 따라가면 L7, L8, L9, L10이 나온다. L1부터 L5, L11부터 L13은 의존하지 않는다.
3. L6의 `v4`를 tx1이 Commit한 값으로 바꾼다.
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

- Type I: Committed Storage Slot을 읽는다. 같은 Transaction의 앞선 Operation과 무관하므로 `def.storage`는 NULL이다.
- Type II: 같은 Transaction의 앞선 SSTORE가 쓴 값을 읽는다. `def.storage`는 같은 Storage Slot에 쓴 가장 최근 SSTORE의 LSN이다.

둘을 구분하기 위해 Transaction마다 두 개의 대응표를 유지한다.

- `latest_writes`: Storage Slot마다 가장 최근 SSTORE의 LSN을 담는다.
- `direct_reads`: Storage Slot마다 Type I SLOAD들의 LSN 집합을 담는다.

동작 규칙은 다음과 같다.

- Slot A에 SSTORE를 실행하면 `latest_writes[A]`를 그 Operation의 LSN으로 고친다.
- Slot A에 SLOAD를 실행할 때 `latest_writes`에 A가 없으면 Type I이다. `def.storage`를 NULL로 두고 `direct_reads[A]`에 LSN을 넣는다.
- `latest_writes`에 A가 있으면 Type II이다. `def.storage`에 `latest_writes[A]`를 적는다.

실행이 끝나면 `direct_reads`에는 앞선 Transaction의 값을 직접 읽은 SLOAD가 모두 들어 있다. Redo Phase는 이 표로 잘못된 값을 읽은 SLOAD를 찾는다.

### Memory: Shadow Memory

EVM의 Memory Operation은 주소가 정렬되어 있지 않다. 여러 쓰기가 같은 Byte 범위에 겹칠 수 있고, 한 번의 읽기가 여러 쓰기에 의존할 수 있다.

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

Constraint Guard는 `ASSERT_EQ` Log Entry로 기록된다. 논문이 구체적인 형식을 설명하는 것은 Control-Flow Constraint이다. 이 경우 Entry는 Read Phase에서 관찰한 입력값과, 그 값을 만든 Definition Operation의 LSN을 담는다. Redo Phase에서는 기록된 값과 Definition Operation의 현재 Result를 비교한다. 같으면 통과이고, 다르면 Redo는 실패한다. Data-Flow Constraint는 같은 `ASSERT_EQ`로 주소 입력을 고정한다고 설명한다. Gas-Flow Constraint는 `ASSERT_EQ`로 Gas 비용이 같은지 확인한다고만 설명한다.

Constraint는 세 종류이다.

| 종류 | 보장하는 것 | 생성 조건 |
| --- | --- | --- |
| Control-Flow Constraint | Redo의 실행 경로가 Read Phase의 실행 경로와 같다 | JUMPI, JUMP 같은 Control-Flow Operation의 입력(분기 조건, 목적지)이 상수가 아닐 때. 대응하는 Shadow Stack 항목이 NULL이 아닌 경우이다 |
| Data-Flow Constraint | Operation 사이의 Data 의존 관계가 그대로이다 | MLOAD, MSTORE처럼 Runtime Context에 접근하는 Operation의 대상 주소가 상수가 아닐 때 |
| Gas-Flow Constraint | Transaction의 총 Gas 비용이 그대로이다 | Gas 비용이 실행 상황에 따라 달라지는 Instruction마다 |

각 Constraint가 필요한 이유는 다음과 같다.

- Control-Flow: 분기 방향이 바뀌면 실행되는 Operation의 열 자체가 달라진다. 이 경우 Log는 더 이상 Transaction의 실행을 대표하지 못한다. 예시의 `require` 지점에 들어간 `ASSERT_EQ`는 비교 결과를 고정해 분기 방향을 유지하므로 이 종류로 볼 수 있다. 논문이 예시의 Constraint Guard가 어느 종류인지 명시하지는 않는다.
- Data-Flow: MSTORE의 대상 주소가 바뀌면 그 값을 읽는 Operation이 달라진다. Log에 기록된 의존 관계가 틀려지므로, Conflict에 의존하는 Operation을 올바르게 찾을 수 없다. 논문의 정확성 증명은 Storage Operation의 대상 Storage Slot도 이 Constraint로 고정된다고 전제한다.
- Gas-Flow: EVM Instruction은 Gas 비용이 고정인 것과 실행 상황에 따라 달라지는 것으로 나뉜다. 예를 들어 SSTORE는 Slot을 0에서 0이 아닌 값으로 바꿀 때가 그 반대보다 비싸다. Gas 총량이 달라지면 Transaction Fee가 달라지므로, 다시 실행한 Operation의 Gas 비용이 처음과 같아야 한다.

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

## Correctness

논문은 ParallelEVM이 직렬 실행과 같은 결과를 낸다는 것을 두 Lemma와 한 Theorem으로 보인다.

**Lemma 1 (SSA Operation Log와 EVM Bytecode의 동등성).** SSA Operation Log 전체를 어떤 Storage 위에서 다시 실행했을 때 모든 Constraint Guard가 만족되면, 그 결과는 같은 Storage 위에서 Transaction을 직접 다시 실행한 결과와 같다.

증명은 두 부분이다.

- 다시 실행했을 때의 Bytecode 열이 Read Phase의 Bytecode 열과 같다고 가정하고, Log Entry와 대응하는 Bytecode의 결과가 같음을 귀납법으로 보인다. Gas 비용은 Gas-Flow Constraint가 보장한다. Stack 입력은 EVM Bytecode가 입력값과 무관하게 Stack의 크기와 순서를 결정적으로 바꾼다는 점에서 나온다. Storage 입력과 Memory 입력은 Data-Flow Constraint가 대상 위치를 고정한다는 점에서 나온다.
- 두 Bytecode 열이 실제로 같음을 귀류법으로 보인다. 처음으로 달라지는 지점이 있다면 그 직전은 목적지가 달라진 Control-Flow Operation이어야 하는데, 이는 Control-Flow Constraint가 만족되었다는 것과 모순이다.

**Lemma 2 (부분 재실행과 전체 재실행의 동등성).** Log를 Storage S1 ∪ S2 위에서 실행한 결과는, Log를 S1 ∪ S3 위에서 실행한 뒤 S3에 의존하는 Entry만 S3을 S2로 바꾸어 다시 실행한 결과와 같다.

**Theorem 1.** ParallelEVM은 직렬 실행과 같은 결과를 낸다.

Lemma 2에 따라 Redo Phase의 부분 재실행은 Log 전체의 재실행과 같다. Lemma 1에 따라 성공한 Log 전체의 재실행은 Bytecode의 재실행과 같다. Redo가 실패하면 Write Phase에서 Bytecode를 다시 실행한다. 따라서 "Redo Phase 다음 Write Phase"는 OCC의 "Abort 후 재시작"과 같은 효과를 낸다. OCC의 Serializability(직렬 가능성, 병렬 실행의 결과가 어떤 직렬 실행의 결과와 같다는 성질)는 이미 알려져 있으므로 ParallelEVM도 직렬 실행과 같은 결과를 낸다.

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
- OCC와 Block-STM이 ParallelEVM보다 낮은 이유: Conflict가 난 Transaction 전체를 다시 실행한다.

Block-STM 원 논문은 Diem Benchmark에서 20배, Aptos Benchmark에서 17배를 보고했다. 이 논문에서의 수치가 훨씬 낮은 이유를 저자들은 Workload의 차이로 설명한다. Block-STM의 평가는 무작위로 생성한 전송 Transaction 위주의 합성 Workload를 썼고, 이는 실제 Blockchain의 Hot Spot을 담지 못한다. 실제 Workload에서는 Critical Path(Block 안에서 의존 관계로 이어진 가장 긴 Transaction 열)가 길어져 병목이 된다. 논문이 인용한 선행 연구들은 실제 Blockchain에서 병렬 실행의 최적 이득을 2배에서 8배로 보고한다.

### 조건별 실험

- **Thread 수**: 1개부터 16개까지 바꾸어 측정했다. 논문은 ParallelEVM이 2PL, OCC, Block-STM보다 높은 Speedup과 더 나은 확장성을 보인다고 서술한다. 그래프에서 읽은 근삿값으로, 16 Thread에서 ParallelEVM은 약 4.2배, Block-STM은 약 2.8배, OCC는 약 2.5배, 2PL은 약 1.2배이다.
- **Contention(경합)**: ERC20 Transaction으로 Block을 채우고 Conflict가 나는 Transaction의 비율을 조절했다. 0%는 Conflict가 전혀 없는 경우이고, 100%는 첫 Transaction을 뺀 모두가 Conflict를 만나는 경우이다. 비율이 낮을 때는 ParallelEVM, OCC, Block-STM의 Speedup이 비슷하다. 비율이 높아질수록 ParallelEVM과 나머지의 차이가 커진다. 그래프에서 읽은 근삿값으로, 0%에서는 네 Algorithm 모두 약 10배이고, 100%에서 ParallelEVM은 약 4배, Block-STM은 약 2배, OCC는 2배 미만, 2PL은 1배 미만이다.
- **Block당 Transaction 수**: 논문은 현재 Ethereum의 Block이 보통 200개를 넘지 않는 Transaction을 담는다고 적는다. Block 크기를 키워 가며 모의 실험한 결과, Transaction 수가 늘수록 Speedup이 꾸준히 커졌다. 그래프에서 읽은 근삿값으로, 100개일 때 약 4배이고 1,000개일 때 약 7배이다.

### 다른 최적화와의 결합

**State Prefetching.** Profiling 결과 ParallelEVM의 병목은 Storage Operation, 특히 SLOAD였다. Disk의 LevelDB에서 State를 읽는 시간이 길기 때문이다. State Prefetching은 필요한 Storage Slot을 미리 Memory에 올려 두는 기법이다. 논문은 Block을 두 번 실행하는 방식으로 이를 모의했다. 첫 실행은 Storage Slot을 미리 올리는 데 쓰고, 두 번째 실행의 시간을 쟀다.

| Prefetch만 | 2PL + Prefetch | OCC + Prefetch | Block-STM + Prefetch | ParallelEVM + Prefetch |
| --- | --- | --- | --- | --- |
| 2.89배 | 2.23배 | 3.25배 | 5.52배 | 7.11배 |

논문은 실제 환경의 Speedup이 Prefetching 기법의 효과에 달려 있으며, 그 기법 자체는 논문의 범위 밖이라고 밝힌다.

**Pre-execution.** Transaction이 Network에 알려진 시점과 Block에서 실행되는 시점 사이에는 시간이 있다. 이 시간에 Read Phase와 같은 방식으로 Transaction을 미리 실행해 SSA Operation Log를 만들어 둔다. 실제 실행 때는 Read Phase를 건너뛰고 Validation Phase부터 시작한다. 미리 읽은 값이 실제와 달라도 Redo Phase가 미리 만든 Log로 바로잡는다. 이 최적화를 모의한 결과는 평균 8.81배이다.

### Overhead

| 항목 | 수치 |
| --- | --- |
| SSA Operation Log 생성 | Transaction당 평균 약 4.5%의 실행 시간 증가 |
| 실제 Contract 호출의 평균 EVM Instruction 수 | 2,559개 |
| SSA Operation Log의 평균 길이 | 127개 Entry (EVM Instruction 수의 5.0%) |
| Redo Phase에서 다시 실행되는 Entry | 평균 7개 (EVM Instruction 수의 0.3%) |
| Redo Phase에 쓰인 시간 | 전체 Block 처리 시간의 4.9% |
| Redo Phase에서 Conflict가 해결된 비율 | Conflict가 난 Transaction의 87% |
| Memory 사용량 | ParallelEVM 평균 9.48GB, 공식 Geth 9.08GB (4.41% 증가) |

Log가 Instruction 수의 5.0%로 줄어드는 이유는 PUSH, POP 같은 Stack 조작 Instruction과 Storage Slot에 의존하지 않는 Instruction이 Log에 들어가지 않기 때문이다. 논문은 이를 근거로, Log의 모든 Entry를 다시 실행해야 하는 경우에도 OCC가 Transaction 전체를 다시 실행하는 것보다 효율적이라고 설명한다.

87%라는 수치에서, Conflict가 난 Transaction의 나머지 13%는 Redo에 실패해 전체를 다시 실행한다는 것을 알 수 있다. Conflict가 없는 경우에 대해 논문은 ParallelEVM의 Overhead가 OCC와 비교해 무시할 만하다고 적는다.

## Related Work와의 차이

| 분류 | 선행 연구 | ParallelEVM과의 차이 |
| --- | --- | --- |
| Transaction Decomposition | Transaction Chopping, MV3C, Piece-Wise Visibility(PWV) | MV3C와 PWV는 수동 주석이나 정적 분석으로 얻은 Transaction Program에 대한 사전 지식이 필요하다. ParallelEVM은 실행 중에 의존 관계를 만든다 |
| Blockchain 실행 가속 | Saraph와 Herlihy의 2단계 실행, OCC-DA, BlockPilot, ParBlockchain | BlockPilot은 Block에 Read Set과 Write Set 정보를 추가한다. ParBlockchain은 Read Set과 Write Set을 사전에 알아야 한다. ParallelEVM은 둘 다 필요 없고, Transaction 단위가 아닌 Operation 단위로 병렬화한다 |
| STM 기반 | Dickerson 등의 Miner-Replay 방식, OptSmart, Block-STM | Block-STM은 Conflict가 풀릴 때까지 Transaction 전체를 막거나 다시 시작한다. ParallelEVM은 Conflict와 무관한 Operation을 먼저 실행하고 Conflict에 의존하는 Operation을 나중에 다시 실행한다 |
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
3. Write Phase 설명은 "두 Phase가 모두 실패하면 Abort한다"고 적는다. Redo Phase는 Validation에 실패한 Transaction만 들어가므로, 정확한 조건은 "Validation에 실패하고 Redo에도 실패하면"이다.
4. `ASSERT_EQ` Entry의 표기가 본문과 Algorithm에서 다르다. 본문은 관찰한 값을 `operands` Field에, Definition Operation의 LSN을 `def.stack` Field에 둔다고 설명한다. Algorithm은 둘을 `operands.value`와 `operands.lsn`으로 쓴다.
5. Committed Storage Slot의 정의가 두 곳에서 다르다. 주석은 "현재 Transaction의 앞선 Operation이 건드리지 않은 Slot"이라고 하고, Storage Log 생성 설명은 "앞선 Transaction이 쓴 Slot"이라고 한다. 실제 판정 규칙은 `latest_writes`에 없는 Slot, 곧 현재 Transaction이 아직 쓰지 않은 Slot이다. 이 글은 판정 규칙을 따랐다.

**설명이 없는 부분**

6. 평균 4.28배를 측정할 때의 Thread 수가 명시되어 있지 않다. 실험 Machine은 16 Thread이다. Thread 수별 그래프에서 16 Thread일 때의 네 Algorithm 값(그래프에서 읽은 값)이 평균 Speedup 표의 값과 거의 같으므로, 16 Thread에서의 결과로 추정한다.
7. 정확성 검증은 첫 1,400만 Block에 대해 이루어졌고, 성능 평가는 Block 14,000,000부터 15,000,000에 대해 이루어졌다. 두 구간이 다르다.
8. Prefetch와 결합한 실험에서 2PL + Prefetch(2.23배)는 Prefetch만 쓴 경우(2.89배)보다 낮다. 논문은 이 결과를 따로 설명하지 않는다.
9. Pre-execution 실험(8.81배)의 조건이 적혀 있지 않다. Prefetch를 함께 썼는지, 미리 실행한 Transaction의 비율이 얼마인지 알 수 없다.
10. Redo Phase의 입력은 Conflict가 난 Storage Slot이다. Balance나 Nonce처럼 Storage Slot이 아닌 State에서 Conflict가 났을 때의 처리는 본문에 서술되어 있지 않다.
11. Gas-Flow Constraint의 `ASSERT_EQ`가 무엇과 무엇을 비교하는지, 다시 실행한 Operation의 Gas 비용을 어떻게 구하는지는 서술되어 있지 않다. 또한 논문은 SSTORE를 Gas 비용이 달라지는 Instruction의 예로 들지만, tx2의 SSA Operation Log 예시에는 SSTORE에 대한 `ASSERT_EQ`가 없다. 예시가 이를 생략한 것으로 판단한다.
12. 동기 부분은 Source 한 줄만 다시 실행하면 된다고 설명하지만, SSA Operation Log 예시에서는 잔액 `require`에 해당하는 Operation(L7, L8)도 함께 다시 실행된다. 앞의 설명은 단순화한 것이다.

**외부 자료와 대조한 점**

13. 논문은 Block-STM 원 논문의 수치를 Diem 20배, Aptos 17배라고만 적고, 자신의 실험과의 차이를 Workload의 차이로 설명한다. [Block-STM 논문](https://arxiv.org/abs/2203.06871)에서 이 수치는 32 Thread에서의 최댓값이다. 같은 논문의 16 Thread 수치는 Diem 13배, Aptos 12배이다. 이 논문의 실험 Machine은 16 Thread이므로, 두 결과의 차이에는 Workload뿐 아니라 Thread 수의 차이도 들어 있다.

## 결론

ParallelEVM은 Conflict를 Transaction 단위가 아니라 Operation 단위로 해결한다. 실행 중에 만든 SSA Operation Log로 Conflict에 의존하는 Operation만 찾아 다시 실행하고, Constraint Guard로 그 부분 재실행이 전체 재실행과 같은 결과를 내는지 확인한다. 실제 Ethereum Block에서 직렬 실행 대비 평균 4.28배의 Speedup을 얻었고, 이는 같은 조건의 OCC(2.49배)와 Block-STM(2.82배)보다 높다.