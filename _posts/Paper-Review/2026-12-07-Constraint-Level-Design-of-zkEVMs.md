---
title: "Constraint-Level Design of zkEVMs: Architectures, Trade-offs, and Evolution"
date: 2026-12-07
categories: [Paper Review]
tags: [Blockchain, Ethereum, zkEVM, ZKP]
math: true
---

### Paper Information

| Item | Details |
| --- | --- |
| Title | Constraint-Level Design of zkEVMs: Architectures, Trade-offs, and Evolution |
| Authors | Yahya Hassanzadeh-Nazarabadi, Sanaz Taheri-Boshrooyeh |
| Venue | arXiv Preprint (arXiv:2510.05376, cs.CR). 이 글은 v1(2025년 10월 6일 제출) 기준 |
| Type | Survey |
| Link | [arXiv](https://arxiv.org/abs/2510.05376) |

---

### TL;DR

Ethereum의 Full Node는 Block에 담긴 Transaction을 다시 실행해 결과를 검증한다. zkEVM(Zero-Knowledge Ethereum Virtual Machine)은 EVM(Ethereum Virtual Machine) 실행이 올바르다는 ZKP(Zero-Knowledge Proof)를 만들어, 재실행을 증명 검증으로 바꾼다. 그런데 EVM은 순차 실행과 Dynamic Control Flow를 전제로 설계되었고, ZKP는 계산을 미리 고정된 Circuit의 저차 다항식 Constraint로 표현해야 한다. 두 요구가 충돌한다.

이 논문은 Polygon zkEVM, zkSync Era, Scroll, Linea, Taiko가 이 충돌을 푸는 방법을 Arithmetization, Constraint Dispatch, Semantic Rewrite, Recursion의 네 층으로 나누어 비교하는 Survey다. 논문은 EVM 호환성(Type 1~4)과 증명 효율을 동시에 최적화할 수 없다고 결론짓는다. 이는 비교한 설계에서 관찰한 절충이며 증명된 정리는 아니다. 기법에 대한 설명은 개념 정리에 쓸 수 있으나 단순화되었거나 반례가 있는 부분이 있다. 구현체별 분류에는 논문 안에서 서로 맞지 않는 서술과 공식 자료와 다른 서술이 있고, 대상 구현체 다수가 이후 구조를 바꾸었다.

<br />

## EVM

### What is EVM?

EVM은 Ethereum에서 Smart Contract를 실행하고, 그 결과에 따라 State를 바꾸는 Virtual Machine이다. Solidity 같은 언어로 작성한 Contract는 Bytecode로 Compile되고, EVM은 Bytecode를 Opcode(EVM의 기본 명령어)의 나열로 읽어 실행한다.

- **State Transition**: 현재 State $\sigma$와 Transaction $tx$를 입력으로 받아 새로운 State $\sigma'$를 만든다.

$$
\sigma' = \delta(\sigma, tx)
$$

- **Global State**: $\sigma$는 160-bit Address에서 Account Record(Balance, Nonce, Contract Code, Storage)로 가는 Mapping이다.

- **Deterministic**: 같은 $\sigma$와 $tx$에서는 항상 같은 $\sigma'$가 나온다. 단, Block의 실행 환경(Timestamp, Block Number 등)과 적용되는 Fork 규칙도 같아야 한다. 논문의 식은 이 조건을 생략하고 $\delta(\sigma, tx)$로 적는다.

- **Block 실행**: Block $blk = [tx_1, \dots, tx_m]$의 실행 결과는 $\delta$를 순서대로 적용한 것이다.

$$
\sigma' = \delta(\cdots\delta(\delta(\sigma, tx_1), tx_2)\cdots, tx_m)
$$

#### EVM 구성 요소

| 구성 요소 | 역할 | 실행 후 |
| --- | --- | --- |
| Stack | Opcode가 연산할 값을 쌓아 두는 LIFO(Last-In-First-Out) 구조. 최대 깊이 1024, 값 하나는 256-bit | 폐기 |
| Memory | 실행 중 임시 Data를 두는 Byte 단위 배열 | 폐기 |
| PC(Program Counter) | Bytecode에서 현재 실행 위치 | 폐기 |
| Gas | Opcode마다 소모되는 연산 비용 단위. 한도를 넘으면 그 실행으로 생긴 State 변경이 취소됨. 발신자의 Nonce 증가와 Gas 비용 지불은 남음 | 폐기 |
| Storage | Account마다 있는 256-bit Key-Value 저장소 | 유지 |

### How EVM Works

- 예시: 3과 4를 더해 Storage의 0x00에 저장하는 Program

    - 실행 전: Stack = [], PC = 0, Gas = 100

    - 이 Program과 값은 설명을 위한 예시이며 논문에는 없다.

    - Gas는 계산을 단순하게 하려고 모든 Opcode에 3을 썼다. 실제 EVM에서 PUSH1과 ADD는 3 Gas이지만, 빈 Slot에 처음 쓰는 SSTORE는 22,100 Gas다(값을 0에서 0이 아닌 값으로 바꾸는 비용 20,000과 [EIP-2929](https://eips.ethereum.org/EIPS/eip-2929)의 Cold 접근 비용 2,100의 합, [Berlin 이후 Gas 비용 정리](https://hackmd.io/@0XdFpIk7THuZuOIHC1WpuQ/ryzXaHJI_)). 실제 비용으로는 Gas 100으로 이 Program을 끝까지 실행할 수 없고, SSTORE에서 Gas가 부족해 실행으로 생긴 State 변경이 취소된다.

| Step | Opcode | Stack (top → bottom) | PC | Gas | Storage |
| --- | --- | --- | --- | --- | --- |
| 0 | PUSH1 0x03 | [3] | 2 | 97 | {} |
| 1 | PUSH1 0x04 | [4, 3] | 4 | 94 | {} |
| 2 | ADD | [7] | 5 | 91 | {} |
| 3 | PUSH1 0x00 | [0x00, 7] | 7 | 88 | {} |
| 4 | SSTORE | [] | 8 | 85 | {0x00→7} |

각 행은 해당 Opcode를 실행한 뒤의 값이다. PUSH1은 Opcode 1 byte와 값 1 byte로 이루어져 PC가 2 증가하고, ADD와 SSTORE는 1 byte라서 1 증가한다.

## Re-execution Problem

Ethereum의 Full Node는 Block에 담긴 Transaction을 처음부터 끝까지 다시 실행해 결과가 맞는지 확인한다. Light Client는 Block Header만 처리하고 재실행하지 않는다([ethereum.org](https://ethereum.org/developers/docs/nodes-and-clients/light-clients/)).

- 논문은 전체 처리량이 가장 성능이 낮은 Node들의 Super-Majority가 처리할 수 있는 양을 넘지 못한다고 설명한다. Protocol에 그런 규칙이 있는 것은 아니다. 처리량을 직접 제한하는 것은 Block Gas Limit과 Slot 시간이고, Node 성능은 Block을 제때 검증할 수 있는지에 영향을 준다.

- 수요가 몰리면 Gas 비용이 올라 일반 사용자가 쓰기 어려워진다.

**⇒ 실행을 Chain 밖으로 옮기고, 그 실행이 올바르다는 것만 Chain에서 확인하는 방법이 필요하다.**

### Rollup

**L2(Layer 2) Rollup**은 Transaction을 Batch로 묶어 Chain 밖에서 실행하고, Transaction Data와 결과 State Root를 L1(Layer 1)에 제출한다. Transaction Data 대신 State의 변화분(State Diff)을 제출하는 Rollup도 있으며, ZKsync Era가 그 예다([ZKsync 문서](https://docs.zksync.io/zk-stack/concepts/data-availability)).

- **Optimistic Rollup**: 실행이 올바르다고 가정하고, Challenge Window(흔히 7일) 동안 Fraud Proof로 이의 제기가 성공하면 그 결과를 무효화한다.

- **ZK Rollup**: 실행이 올바르다는 증명을 함께 제출한다. L1의 Rollup Contract는 Transaction을 다시 실행하지 않고 증명만 검증한 뒤 State Root를 갱신한다.

    - 운영자 구성: Sequencer(Transaction을 Batch로 정렬), Executor(Batch를 실행), Prover(증명 생성)

<br />

## zkEVM

### What is zkEVM?

**zkEVM**은 Ethereum의 State Transition Function $\delta$를 ZKP로 증명할 수 있는 수식 체계로 옮긴 것이다. ZK Rollup에서 "이 Batch를 실행하면 State가 $\sigma$에서 $\sigma'$로 바뀐다"를 증명하는 데 쓰인다.

- **ZKP**: "공개 입력 x에 대해 조건을 만족하는 비밀값 w(Witness)가 존재한다"는 명제가 참임을 증명자가 검증자에게 증명하는 Protocol이다. 증명자는 x와 w로 Proof $\pi$를 만들고, 검증자는 x와 $\pi$만으로 수락 여부를 정한다.

    - Completeness(완전성): 정직한 증명자의 Proof는 무시할 수 있는 확률을 제외하고 수락된다.

    - Soundness(건전성): 거짓 명제의 Proof는 무시할 수 있는 확률로만 수락된다. 증명자가 w를 실제로 알고 있다는 보장은 Knowledge Soundness라는 별도의 더 강한 성질이며, 논문의 정의에는 들어 있지 않다.

    - Zero Knowledge(영지식): Proof가 w를 드러내지 않는다. w를 모르는 Simulator가 검증자 관점에서 구별할 수 없는 기록을 만들 수 있다는 것으로 정의한다.

- **Blockchain에서 추가로 필요한 성질**

    - Succinctness(간결성): Proof 크기와 검증 시간이 계산 크기의 Polylogarithm 수준이다.

    - Non-Interactivity(비대화성): 증명자와 검증자가 메시지를 주고받지 않고, 검증자가 받은 Proof만으로 검증한다.

- **zkEVM에서의 x와 w**

    - 공개 입력 x: 실행 전후의 State Commitment. 논문은 Calldata Hash, Block Header 정보, L2에서 L1로 가는 메시지도 공개 입력의 예로 든다.

    - Witness(증거) w: Execution Trace

### How zkEVM Works

- 예시: 위와 같은 Program (3과 4를 더해 Storage의 0x00에 저장)

1. **Execution Trace 생성**

    EVM은 실행이 끝나면 Stack, Memory, PC를 버린다. zkEVM은 모든 단계의 값을 표로 남긴다. 이 표가 **Execution Trace(실행 기록)**다. 행은 실행 단계이고 열은 Stack, PC, Gas 같은 변수다.

    | Row | Opcode | Stack (top → bottom) | PC | Gas | Storage |
    | --- | --- | --- | --- | --- | --- |
    | 0 | PUSH1 0x03 | [3] | 2 | 97 | {} |
    | 1 | PUSH1 0x04 | [4, 3] | 4 | 94 | {} |
    | 2 | ADD | [7] | 5 | 91 | {} |
    | 3 | PUSH1 0x00 | [0x00, 7] | 7 | 88 | {} |
    | 4 | SSTORE | [] | 8 | 85 | {0x00→7} |

2. **Constraint로 변환**

    각 행이 규칙을 따랐는지 확인하려면 규칙을 수식으로 바꿔야 한다. 이 과정이 **Arithmetization(산술화)**이다. 모든 규칙은 "식 = 0" 형태의 다항식 조건으로 표현하며, 이 조건 하나하나가 **Constraint(제약식)**다. Constraint 전체의 집합이 **Circuit(회로)**이다.

    0번째 행의 PUSH1 0x03 (실행 전: Stack = [], PC = 0, Gas = 100). 아래 식은 원리를 보이기 위한 예시이며 논문의 식이 아니다. PUSH1이 지켜야 할 규칙 가운데 세 가지만 적었다.

    | 대상 | Constraint | 값 대입 |
    | --- | --- | --- |
    | Stack | $stack_{top} - immediate = 0$ | $3 - 3 = 0$ |
    | PC | $PC_{after} - PC_{before} - 2 = 0$ | $2 - 0 - 2 = 0$ |
    | Gas | $Gas_{before} - Gas_{after} - 3 = 0$ | $100 - 97 - 3 = 0$ |

    2번째 행의 ADD. 논문은 ADD의 Constraint를 $T_a(i) + T_b(i) - T_c(i) = 0$으로, PC의 Constraint를 $T_{PC}(i+1) = T_{PC}(i) + 1$로 적는다. $T_a$, $T_b$는 Stack 위의 두 값이고 $T_c$는 결과다. 아래 표는 이 식에 예시의 값을 넣은 것이고, Gas 행은 같은 방식으로 만든 예시다.

    | 대상 | Constraint | 값 대입 |
    | --- | --- | --- |
    | Stack | $a + b - c = 0$ | $4 + 3 - 7 = 0$ |
    | PC | $PC_{after} - PC_{before} - 1 = 0$ | $5 - 4 - 1 = 0$ |
    | Gas | $Gas_{before} - Gas_{after} - 3 = 0$ | $94 - 91 - 3 = 0$ |

    모든 행에서 모든 Constraint가 0이면 Execution Trace 전체가 규칙을 따른 것이다. 논문도 자신의 덧셈 예시가 실제 EVM 연산에 필요한 Bit 폭 제한, Range Check, Overflow 처리를 생략한 것이라고 밝힌다.

3. **열을 다항식으로 변환**

    실행 단계가 $\ell + 1$개일 때 검증자가 모든 값을 직접 확인하려면 $O(\ell)$의 작업이 필요하다. 검증자는 $\ell$의 Polylogarithm 수준으로만 계산한다고 가정하므로 이 방법은 쓸 수 없다. 그래서 Trace의 각 열을 다항식 하나로 바꾼다. 이를 **Witness Polynomial**이라고 한다.

    예시의 Gas 열은 행 0부터 4까지 97, 94, 91, 88, 85이고, 이 다섯 점을 지나는 다항식은 다음과 같다.

    $$
    f_{Gas}(x) = 97 - 3x
    $$

    값이 $\ell + 1$개이면 차수는 최대 $\ell$이다. 논문은 zkEVM에서의 차수로 $2^{20}$을 예로 든다.

    행마다 확인하던 규칙도 다항식에 대한 조건이 된다. 예시에서 "Gas가 매 단계 3씩 줄어든다"는 규칙은 다음 식이 $x = 0, 1, 2, 3$에서 성립한다는 뜻이다.

    $$
    f_{Gas}(x) - f_{Gas}(x+1) - 3 = 0
    $$

    행 $x$와 행 $x+1$의 Gas 차이가 행 $x+1$의 Opcode 비용 3과 같다는 뜻이다. 첫 행에는 시작값 조건 $f_{Gas}(0) = 100 - 3 = 97$이 따로 붙는다. 예시에서는 모든 Opcode의 비용이 3이라서 식이 하나다. Opcode마다 규칙이 다른 실제 경우는 Solution 2의 Selector로 구분한다.

    $f_{Gas}(x) = 97 - 3x$를 넣으면 $(97 - 3x) - (94 - 3x) - 3 = 0$으로 성립한다. Witness Polynomial은 차수가 높지만, 규칙을 나타내는 **Constraint Polynomial**은 차수가 낮다(보통 2차나 3차). 여기서 2차, 3차는 Trace 값에 대한 식의 차수다. 열 다항식을 대입한 결과의 차수는 열 다항식 차수의 약 2배, 3배가 된다.

4. **Commit**

    증명자는 각 Witness Polynomial에 대한 Commitment를 먼저 공개한다. **Polynomial Commitment(다항식 약정)**는 다항식 자체를 공개하지 않으면서 증명자를 그 다항식 하나에 묶어 두는 값이다.

5. **Challenge와 Open**

    무작위 점 $\zeta$가 정해진다. 검증자가 직접 고르는 대신, 지금까지의 Commitment를 Hash한 값을 쓴다(Fiat-Shamir Heuristic). 이것으로 증명자와 검증자가 메시지를 주고받을 필요가 없어진다.

    증명자는 그 점에서의 값과, 그 값이 Commit한 다항식에서 나온 것이라는 증명을 낸다. 예를 들어 $\zeta = 7$이면 $f_{Gas}(7) = 76$과 $f_{Gas}(8) = 73$을 낸다. 실제 $\zeta$는 크기가 $p$인 유한체에서 뽑은 무작위 원소이고, 7은 설명을 위한 값이다.

    Commit이 Challenge보다 먼저여야 한다. 점을 본 뒤에 다항식을 고를 수 있으면 증명자는 그 점에서만 맞는 다항식을 만들 수 있다.

6. **검증**

    검증자는 무작위 점에서 받은 값으로 Constraint 식을 평가해 확인한다. 예시에서는 $76 - 73 - 3 = 0$이다. 검증자의 입력은 실행 전 State $\sigma$와 실행 후 State $\sigma'$의 Commitment, 그리고 Proof $\pi$다. 검증이 통과하면 $\sigma'$가 확정된다.

    이 예시는 식이 모든 $x$에서 성립하는 특수한 경우라서 $\zeta = 7$에서도 그대로 0이 된다. 일반적으로 Constraint는 행 위치($x = 0, 1, 2, 3$)에서만 0이면 되므로, 행 위치가 아닌 무작위 점에서 확인할 수 있는 등식으로 바꾸는 단계가 더 필요하다. 그 구체적인 방법은 Proof System마다 다르며, 논문은 그 세부를 다루지 않는다. 여러 다항식 사이의 관계를 Round마다 무작위 Challenge로 확인하는 틀을 **IOP(Interactive Oracle Proof)**라고 한다.

**한 점만 확인해도 되는 이유**

- 증명자가 값을 하나라도 틀리게 쓰면 다항식 자체가 달라진다.

- 서로 다른 두 다항식은 차수보다 많은 점에서 같은 값을 가질 수 없다.

- Schwartz-Zippel Lemma: 0이 아닌 다항식이 무작위 점에서 0이 될 확률은 최대 (그 다항식의 차수) / $p$다. $p$는 계산에 쓰는 유한체의 크기다.

    - 논문은 이 상한을 $\ell / p$로 적고, $\ell \approx 2^{20}$, $p \approx 2^{256}$이면 $2^{-236}$보다 작다고 설명한다.

    - 정확히는 분자가 Trace 길이가 아니라 검사하는 다항식의 차수다. 차수가 약 $\ell$인 열 다항식 둘을 곱한 Constraint는 차수가 약 $2\ell$이다. $2^{20} / 2^{256}$은 정확히 $2^{-236}$이다. 또 이 검사 한 번의 확률이 Proof System 전체의 오류 확률을 정하지는 않는다.

### SNARK와 STARK

논문은 Proof System을 SNARK(Succinct Non-Interactive Argument of Knowledge)와 STARK(Scalable Transparent Argument of Knowledge)로 나누어 대비한다. n은 Constraint 수다.

| | SNARK | STARK |
| --- | --- | --- |
| Trusted Setup | 필요 | 불필요 |
| 증명 시간 | $O(n \log n)$ | $O(n \log^2 n)$ |
| 증명 크기 | $O(1)$ | $O(\log^2 n)$ |
| 검증 복잡도 | $O(1)$ | $O(\log^2 n)$ |
| $2^{20}$~$2^{24}$ Constraint일 때 증명 크기 | Groth16 400 B, PLONK 1 kB | 수십 kB |
| L1 검증 Gas | 20만~40만 | 약 600만 |

- SNARK: 증명 시간이 Elliptic Curve 연산에 좌우된다.

- STARK: Hash 함수만 사용해 Post-Quantum 안전성을 가지며, 증명을 병렬화할 수 있다.

- 이 구분은 논문의 단순화다. Trusted Setup이 필요 없는 SNARK도 있고(예: [Spartan](https://eprint.iacr.org/2019/550)), 증명 크기와 검증 복잡도는 Proof System과 공개 입력의 크기에 따라 달라진다.

<br />

## EVM vs ZK Circuit

논문은 EVM이 투명한 순차 실행을 위해 설계되었고, ZKP는 계산을 대수적 Circuit으로 표현해야 한다는 점을 근본적인 모순으로 든다.

| | EVM의 특징 | Circuit의 요구 사항 |
| --- | --- | --- |
| 1 | 실행해 봐야 경로가 정해지는 Dynamic Control Flow | Circuit은 증명 전에 고정되어야 함 |
| 2 | 140개가 넘는 Opcode가 서로 다른 의미와 복잡도를 가짐 | 모든 행이 같은 구조이고, Constraint는 저차 다항식이어야 함 |
| 3 | 모든 값이 256-bit이고 Bit 연산과 Keccak-256을 씀 | Constraint는 유한체의 덧셈과 곱셈으로 씀 |
| 4 | 나중 단계가 한참 앞 단계의 결과에 의존함 | Gate는 미리 정한 상대 위치의 행만 묶음 |

논문은 충돌을 번호로 나누지 않는다. 네 가지로 나눈 것은 이 글의 구분이며, 각 항목의 내용은 논문의 서술이다.

#### 충돌 1: Dynamic Control Flow vs 고정된 Circuit

- EVM: JUMPI는 Stack의 조건 값에 따라 다음 실행 위치가 정해짐. 어느 경로로 갈지 실행 전에 알 수 없음

- Circuit: 증명 전에 완전히 고정되어야 함. 논문은 가능한 모든 실행 경로가 미리 Encoding되어야 한다고 설명함

**→ 문제 (논문의 설명): `if (cond) { A } else { B }`가 있으면 A와 B를 모두 Circuit에 넣어야 하고, Loop는 전부 펼쳐야 함. 실행되지 않은 경로에도 증명 비용이 듦**

- 이 설명은 Program마다 Circuit을 따로 만드는 방식에 해당함. Virtual Machine 방식의 Circuit은 "한 단계의 실행 규칙"만 고정하고, 실제로 실행한 경로를 Trace에 기록함. 이 경우 분기의 양쪽을 넣거나 Loop를 펼칠 필요가 없음 ("검토"에서 다룸)

#### 충돌 2: 불규칙한 Opcode vs 균일한 저차 Constraint

- EVM: ADD는 단순한 덧셈, SLOAD는 State Tree의 경로 탐색, SHA3는 Keccak-256 Hash 전체 계산

- Circuit: 모든 행이 같은 열 구조를 가지고, 각 행에서 어떤 Opcode가 실행되었는지도 Constraint로 증명해야 함

- Circuit: Constraint Polynomial은 차수가 낮아야 함. 논문은 검증자의 계산량이 차수에 비례한다고 설명함

    - 논문의 예: 100차 Constraint는 2차 Constraint보다 50배의 연산이 필요

**→ 문제: 140개가 넘는 서로 다른 규칙을 같은 모양의 행에 담아야 함. SHA3를 한 행에 담으려면 1600-bit Keccak 상태와 24 Round의 중간값이 모두 그 행에 있어야 하고 Constraint의 차수도 높아짐**

#### 충돌 3: 256-bit 연산 vs 유한체 연산

- EVM: 모든 값이 256-bit. Bit 단위 연산과 Keccak-256을 기본으로 씀

- Circuit: Constraint는 유한체 원소의 덧셈과 곱셈으로 씀. 256-bit 덧셈의 Overflow, 값의 범위, Bit 연산은 직접 표현되지 않음

    - 값을 Bit 단위로 쪼개고 각 Bit가 0 또는 1인지 확인하는 Constraint를 따로 넣어야 함

**→ 문제: Constraint 수가 크게 늘어남 (R1CS 형식 기준)**

- 256-bit ADD 하나에 200~300개

- SHA3 하나에 약 15만 개

- 256-bit 값 하나를 32개 Byte로 쪼개는 데 289개 (논문의 식대로 세면 Bit 256개의 0 또는 1 검사, Byte 재구성 32개, 전체 재구성 1개)

- Opcode가 반복 호출되므로 Block 하나에 수천만 개

#### 충돌 4: 멀리 떨어진 단계 사이의 의존 vs 행 단위 Constraint

- EVM: Memory에서 읽는 값은 이전 어느 단계에서 쓴 값. Stack에서 꺼내는 값도 이전에 넣은 값

    - 예시에서 4번째 행의 SSTORE가 저장하는 7은 2번째 행의 ADD가 만든 값

- Circuit: Gate 형태의 Constraint는 미리 정한 상대 위치(같은 행, 이웃한 행 등)의 값만 묶음. 실행 중에 정해지는 임의의 먼 행은 Gate로 가리킬 수 없음

    - 논문: 단계 $i$의 읽기가 그보다 앞선 단계 $i'$의 쓰기에 의존하는 관계는 행 단위 Constraint로 표현할 수 없음

**→ 문제: 과거 값을 모든 행에 들고 다녀야 함. Stack을 그대로 옮기면 Slot 1024개가 각각 열이 되고, 대부분 쓰이지 않는 열까지 모두 Commit해야 함. Storage는 State Tree의 경로를 Hash로 검증해야 하므로 충돌 3의 비용이 겹침**

**⇒ 논문은 구현체들이 이 충돌을 푸는 방법을 네 층으로 정리한다: Arithmetization(Constraint의 형식), Constraint Dispatch(어떤 Constraint를 켤지), Semantic Rewrite(EVM 쪽을 바꾸는 방법), Recursion(증명을 합치는 방법).**

| 충돌 | 해결 기법 | 위치 |
| --- | --- | --- |
| 1. Dynamic Control Flow | Selector, Custom Gate, ROM, Control Flow Rewrite | Solution 1, 2, 3 |
| 2. 불규칙한 Opcode | Opcode Grouping, Sparse Dispatch, Opcode Decomposition, Auxiliary Table | Solution 2, 3 |
| 3. 256-bit와 Bit 연산 | Lookup Argument | Solution 1 |
| 4. 떨어진 단계 사이의 의존 | Permutation Argument, Memory Table, Stack 모델 변경 | Solution 1, 3 |

기법은 모두 논문이 설명한 것이고, 충돌에 대응시킨 것은 이 글의 구분이다.

<br />

## Solution 1: Arithmetization

Constraint를 어떤 형식으로 쓰는지에 대한 선택이다. 논문은 세 형식을 비교한다.

### R1CS

**R1CS(Rank-1 Constraint System)**는 모든 Constraint가 "두 Linear Combination의 곱 = 세 번째 Linear Combination" 형태다. Witness Vector를 $z = (1, z_1, \dots, z_n)$이라 하면 다음과 같다.

$$
\langle a, z \rangle \times \langle b, z \rangle = \langle c, z \rangle
$$

- 예: $c = a + b$는 $z = (1, a, b, c)$에 계수 $(0,1,1,0)$, $(1,0,0,0)$, $(0,0,0,1)$을 주어 $(a + b) \times 1 = c$로 씀

    - 예시의 ADD에 대입: $z = (1, 4, 3, 7)$이면 $(4 + 3) \times 1 = 7$

**한계 (논문의 설명)**

- **Constraint 폭증**: Opcode의 논리를 매 단계 통째로 펼쳐야 함. 충돌 3의 수치가 이 형식에서 나온 값

- **Control Flow 표현 불가**: 조건 분기는 양쪽 경로를 복제해야 하고, Loop는 전부 펼쳐야 하며, 간접 Jump는 모든 경우를 나열해야 함

**⇒ R1CS는 Production zkEVM에 쓰기 어렵다.**

### PLONKish

**PLONKish**는 Execution Trace를 표 $T \in \mathbb{F}_p^{\ell \times k}$로 두고(행 $\ell$개, 열 $k$개) Constraint를 행 단위로 건다. 한 행 안의 값을 묶는 Constraint와 이웃한 두 행을 묶는 Constraint가 있다. 논문은 다섯 zkEVM이 모두 이 형식을 쓴다고 정리한다.

1. **Selector(선택자)**: 0 또는 1 값을 가지는 열. 해당 행에서 특정 Constraint를 켜고 끔

    $$
    s_{add}(i) \times (T_a(i) + T_b(i) - T_c(i)) = 0
    $$

    - $s_{add}(i) = 1$인 행에서만 덧셈 조건이 강제되고, 0인 행에서는 식이 자동으로 0이 됨

2. **Custom Gate**: 복잡한 연산을 하나의 저차 Constraint로 표현. 논문의 예는 JUMPI이며 분기의 두 경우를 한 식에 담음 (충돌 1)

    $$
    s_{jumpi}(i) \times [(1 - T_{cond}(i))(T_{PC}(i+1) - T_{PC}(i) - 1) + T_{cond}(i)(T_{PC}(i+1) - T_{target}(i))] = 0
    $$

    - $T_{cond} = 0$: 앞쪽 항만 남아 PC가 1 증가해야 함

    - $T_{cond} = 1$: 뒤쪽 항만 남아 PC가 목적지와 같아야 함

    - $T_{cond}$는 0 또는 1만 가지는 값임. 실제 JUMPI의 조건은 256-bit 값이고 0이 아니면 Jump함. 따라서 $T_{cond}$를 "조건 값이 0이 아닌가"를 나타내는 Boolean으로 두고 원래 조건 값과 잇는 Constraint가 따로 필요함. 목적지가 유효한 JUMPDEST인지도 따로 확인해야 함([Execution Specs](https://ethereum.github.io/execution-specs/diffs/prague/osaka/vm/instructions/control_flow.py.html)). 논문의 식은 이 부분을 생략함

    - 값 대입(설명용): PC = 10에 있는 JUMPI의 목적지가 20일 때, 조건이 1이고 다음 PC가 20이면 $0 \times (20 - 10 - 1) + 1 \times (20 - 20) = 0$으로 통과함. 조건이 1인데 다음 PC가 11이면 $0 \times (11 - 10 - 1) + 1 \times (11 - 20) = -9$로 0이 아니므로 통과하지 못함

3. **Lookup Argument**: Witness 값이 미리 정해 둔 Table 안에 있다는 것을 증명 (충돌 3)

    - 256-bit 값을 32개 Byte로 쪼개는 예: Bit 단위로는 289개, Lookup을 쓰면 각 Byte가 Table $\{0, 1, \dots, 255\}$ 안에 있다는 Lookup 32개와 재구성 1개로 33개 (약 9분의 1)

    - 예시의 값 7에 대입: 가장 낮은 Byte는 7(Bit로 00000111)이고 나머지 Byte 31개는 0. Lookup 방식에서는 7과 0이 Table에 있다는 것과, Byte들을 다시 합치면 7이 된다는 것만 보이면 됨

    - 주의: Lookup은 값이 Table에 있다는 것만 증명함. Table의 내용이 올바른지는 증명하지 않음

        - 예: "입력, Hash" 쌍을 담은 Table을 쓰려면, 그 쌍들이 올바른 Hash 관계라는 것을 별도의 Circuit이 증명해야 함

4. **Permutation Argument**: 두 값 집합이 순서만 다르고 내용이 같다는 것을 증명 (충돌 4)

    - 서로 다른 Trace 열 사이의 Copy Constraint(두 위치의 값이 같다는 조건)를 Constraint 논리를 복제하지 않고 표현

    - 예: Stack에서 꺼낸 값이 Opcode가 쓴 값과 같다는 것, Memory에 쓴 값이 나중에 읽은 값과 같다는 것

**한계**

- **Selector 열**: Opcode마다 Selector 열이 필요해 대부분 0인 열이 많아짐

- **정적 Circuit**: 모든 경로를 미리 배치해야 함

- **Recursion**: Verifier Circuit을 직접 넣어야 함

### AIR

**AIR(Algebraic Intermediate Representation)**는 모든 Opcode의 규칙을 이웃한 두 행 사이의 Constraint $C(T(i), T(i+1)) = 0$ 하나로 통합한다. Trace는 Merkle Commitment로 묶고 FRI(Fast Reed-Solomon IOP)로 검증한다.

- **대수적 활성화**: 논문은 AIR가 Selector 열 없이 Opcode 값 자체로 Constraint를 켠다고 설명하고, Fermat의 소정리($a \neq 0$이면 $a^{p-1} = 1$)를 쓴 다음 식을 예로 듦

$$
(1 - (T_{op}(i) - ADD)^{p-1}) \times (T_a(i) + T_b(i) - T_c(i+1)) = 0
$$

- **Range Check**: Lookup 대신 Vanishing Polynomial 사용. Byte 범위는 $P(x) = \prod_{i=0}^{255}(x - i) = 0$이라는 256차 Constraint

- 논문은 AIR에서 Constraint의 차수가 높아져도 검증자 복잡도가 실질적으로 늘지 않고 고차 관계를 효율적으로 수용한다고 설명함 (이 설명의 문제는 "검토"에서 다룸)

**zkEVM에서 쓰이지 않는 이유 (논문의 설명)**

- AIR는 모든 단계에 같은 전이 규칙을 적용함. EVM은 Opcode마다 의미가 달라, 전이 규칙이 모든 Opcode를 고려한 넓은 Constraint가 됨

- AIR는 고정 폭 연산과 예측 가능한 Control Flow로 Instruction Set을 처음부터 설계한 zkVM(Zero-Knowledge Virtual Machine)인 Cairo, Miden에서 쓰임

- 논문은 이를 기술적 한계가 아니라 구조적 불일치로 봄

### 비교

| | R1CS | PLONKish | AIR |
| --- | --- | --- | --- |
| Constraint 형태 | 두 Linear Combination의 곱 | 다항식 등식 | 전이 규칙 |
| Opcode 처리 | 논리를 통째로 삽입 | Selector로 활성화 | 대수적 활성화 |
| Bit, Byte 연산 | Bit 분해 | Lookup Table | Vanishing Polynomial |
| Memory 일관성 | 수동 연결 | Permutation Check | State Transition |
| Control Flow | 수동 분기 | Selector 논리 | 산술적 활성화 |
| Recursion | 미지원 | Verifier를 직접 삽입 | 자체 지원 |
| zkEVM 사용 | 없음 | 널리 사용 | 없음 (zkVM에서 사용) |

이 표는 논문의 정리다. "R1CS는 Recursion 미지원"과 "AIR는 zkEVM에서 쓰이지 않음"에는 반례가 있다("검토"에서 다룸).

<br />

## Solution 2: Constraint Dispatch

**Dispatch**는 각 행에서 그 행의 Opcode에 해당하는 Constraint만 켜는 장치다. 논문은 Dispatch가 없는 경우부터 ROM 방식까지 단계별로 설명한다.

#### Step 1: Static Constraint Inlining

실행 기록마다 Circuit을 새로 만들고, 실행된 모든 Opcode의 Constraint를 통째로 넣는 방식 (Dispatch 없음)

**→ 문제: 규모가 감당할 수 없이 커짐**

- Constraint

    - ADD 200~300개, SHA3 15만 개, ECDSA(Elliptic Curve Digital Signature Algorithm) 서명 검증 8천~3만 2천 개

    - SHA3 호출 50번이면 750만 개, Batch 하나가 $2^{24}$~$2^{27}$개

- Witness: 실행 길이에 비례해 증가

    - Poseidon Hash로 깊이 20의 Merkle 증명을 하면 Constraint는 5천 개(Hash당 250개)인데 Witness 원소는 약 $2^{13}$개(Hash당 390개 이상)

- 증명 시간

    - ERC-20 전송 100건이 1억~10억 개의 Constraint가 되고, 초당 100만 Constraint로 증명해도 100~1,000초

    - Ethereum Block 전체는 1~4시간

#### Step 2: Selector-Based Dispatch

**⇒ 해결: 모든 Opcode의 Constraint $C_j$를 Circuit에 미리 정의하고, 행마다 하나만 1인 Selector $s_j(i)$로 켬**

$$
\sum_{j=1}^{m} s_j(i) \times C_j(i) = 0
$$

- $m$: 지원하는 Opcode 수. 각 행에서 Selector가 1인 Constraint만 식에 남음

- 예시의 Execution Trace에 Selector 열을 붙인 모습 (설명을 위해 만든 표)

| Row | Opcode | $s_{push}$ | $s_{add}$ | $s_{sstore}$ |
| --- | --- | --- | --- | --- |
| 0 | PUSH1 0x03 | 1 | 0 | 0 |
| 1 | PUSH1 0x04 | 1 | 0 | 0 |
| 2 | ADD | 0 | 1 | 0 |
| 3 | PUSH1 0x00 | 1 | 0 | 0 |
| 4 | SSTORE | 0 | 0 | 1 |

- 2번째 행: $s_{add} = 1$이므로 $4 + 3 - 7 = 0$을 만족해야 함. 나머지 행에서는 $s_{add} = 0$이므로 덧셈 Constraint가 자동으로 0

Why 이 구조로 Step 1의 문제가 해결되는가?

- Circuit을 다시 만들지 않고 임의의 EVM Program을 실행할 수 있음 → Constraint의 활성화가 Compile 시점에서 실행 시점으로 옮겨짐

- 같은 Constraint 논리가 서로 다른 Witness 값에 재사용됨

#### Step 3: Opcode Grouping과 Sparse Dispatch

**→ 문제: Opcode마다 Selector 열이 필요하고, 그 열은 대부분 0임. 모든 열을 Commit해야 함**

**⇒ 해결: Selector 수를 줄임 (충돌 2)**

- **Opcode Grouping**: 비슷한 Opcode(ADD, SUB, MUL 등)를 묶어 Constraint를 공유 → Selector 수가 $m$에서 $g$로 감소

    - 논문의 예: 140개가 넘는 Opcode를 약 115개 Group으로 묶음

- **Sparse Dispatch**: Selector 열들을 Opcode 열 $T_{op}(i)$ 하나로 대체. 행마다 활성 Constraint만 평가해 하나의 Sparse Polynomial로 만듦 → Selector Commitment가 $g$개에서 1개로 감소

#### Step 4: ROM-Based Dispatch

**→ 문제 (논문의 설명): Selector 방식과 Sparse 방식은 행 순서대로 실행함. 분기는 양쪽 경로를 모두 Encoding하고 쓰지 않는 쪽을 가려야 하며, Loop는 전부 펼쳐야 함 (충돌 1)**

**⇒ 해결: Program을 ROM(Read-Only Memory) Table로 Commit하고, PC로 조회함**

- $ROM = \{(j, r_j)\}$: $j$는 Instruction Address, $r_j$는 Opcode

- 각 단계에서 $T_{PC}(i)$로 ROM을 Lookup해 실행할 Instruction을 가져옴

- 예시 Program으로 만든 ROM (EVM의 PC 값을 Address로 쓴 설명용 표)

| Address | Instruction |
| --- | --- |
| 0 | PUSH1 0x03 |
| 2 | PUSH1 0x04 |
| 4 | ADD |
| 5 | PUSH1 0x00 |
| 7 | SSTORE |

- 예시의 다섯 단계는 실행 전 PC 값 0, 2, 4, 5, 7로 ROM을 조회함. Execution Trace 표의 PC 열은 실행 후 값(2, 4, 5, 7, 8)이므로, 조회에는 한 행 앞의 값을 씀

- 이 Program에는 Jump가 없어서 Selector 방식과 Trace가 같음. 차이는 JUMP나 JUMPI가 있을 때 생김. PC가 목적지 Address로 바뀌면 그 Address의 Instruction을 조회하면 됨

Why 이 구조로 Step 4의 문제가 해결되는가?

- PC가 어디로 가든 그 Address의 Instruction을 가져오면 됨 → 논문은 임의의 Address로 Jump할 수 있다고 설명함 (EVM에서는 유효한 JUMPDEST로만 Jump할 수 있음)

- 실제로 실행한 경로만 Trace에 남음

- 두 단계 Dispatch: ROM이 무엇을 실행할지 정하고, Selector나 Sparse 방식이 그 Instruction의 Constraint를 어떻게 강제할지 정함

### 비교

| | Selector-Based | Sparse Activation | ROM-Based |
| --- | --- | --- | --- |
| Instruction 출처 | Trace | Trace | ROM |
| Dispatch 기준 | 행 Index | Opcode 열 | PC Lookup |
| Opcode 검증 | Range Check | 정적 Table | ROM Lookup |
| Committed Polynomial 수 | 여러 개 | 1개 | 1개 (Sparse와 결합 시) |
| Trace 길이 | 모든 경로 | 모든 경로 | 실행한 경로 (가능) |
| 분기 처리 | 양쪽 Encoding | 양쪽 Encoding | 실행한 쪽만 |
| Program 감사 가능성 | Witness에 암묵적 | Witness에 암묵적 | ROM Table로 명시 |
| 논문이 든 예 | Scroll, Polygon | Taiko, Linea | Linea |

이 표는 논문의 분류다. Selector 방식의 "Trace 길이: 모든 경로"와 "분기 처리: 양쪽 Encoding"은 논문이 예로 든 구현의 문서와 맞지 않는다("검토"에서 다룸).

<br />

## Solution 3: Semantic Rewrite

EVM의 실행 방식을 그대로 옮기면 Constraint가 듬성듬성하고 차수가 높아진다. **Semantic Rewrite**는 EVM의 Stack, Memory, Control Flow, Opcode를 증명하기 쉬운 형태로 바꾼다. 바꾸는 정도가 클수록 Bytecode 호환성을 잃는다.

#### Stack

**→ 문제: Stack을 그대로 옮기면 Slot 1024개가 각각 열이 됨 (충돌 4)**

| 방식 | 구조 | 열 수 | 호환성 |
| --- | --- | --- | --- |
| Canonical | Stack Slot마다 열 하나 | 1024 | 유지 |
| Read-Only | 각 행에 Stack 최상단 값과, 그 아래 값이 있는 행을 가리키는 Pointer | 2 | 유지 (Type 1과 양립) |
| Register | Stack을 고정된 수의 Register로 대체 | Register 수 (zkSync Era는 16) | 상실 (Type 4) |

- Read-Only: Push와 Pop은 기존 행을 고치지 않고 새 행을 추가함. Pointer로 이어진 관계는 Lookup으로 검증

- Register: ADD는 "위 두 값을 꺼내 합을 넣는다"가 아니라 $r_0 = r_1 + r_2$ 같은 명시적 대입이 됨. Solidity를 EVM이 아닌 EraVM Bytecode로 Compile

#### Memory

**→ 문제: 단계 $i$의 읽기는 그 이전 단계의 쓰기에 의존함. Main Trace에 직접 넣으면 과거 상태를 위한 열과 Selector가 늘어남 (충돌 4)**

**⇒ 해결: Memory 접근을 별도의 Table로 분리**

1. Memory 접근을 $(addr, val, op)$ 형태의 기록으로 내보내 Memory Table에 모음

2. Table을 $(addr, timestamp)$ 순으로 정렬 → 같은 Address에 대한 접근이 시간순으로 모임

3. 정렬된 Table에서 각 읽기가 같은 Address에 대한 가장 최근 쓰기와 같은 값을 가지는지 확인

    - 논문은 "앞선 쓰기"라고만 적음. 같은 Address에 3을 쓰고 7을 썼다면 다음 읽기는 7이어야 하므로 "가장 최근 쓰기"가 정확함

    - EVM의 Memory는 Call마다 따로 있고 0으로 초기화됨. 따라서 같은 Call 안의 접근끼리 비교해야 하고, 쓴 적 없는 Address의 읽기는 0이어야 함

4. Main Trace는 자신의 Memory 접근이 이 Table에 있다는 것만 Lookup으로 증명

- Memory의 의미를 바꾸지 않으므로 Type 분류에 영향을 주지 않음

#### Control Flow

**→ 문제: 모든 단계에서 모든 전이 Constraint를 평가해야 함 (충돌 1)**

- **Selective Branch Rewriting**: Compile 시점에 목적지가 정해지는 Jump만 고정된 전이로 바꿈. 실행 중에 정해지는 JUMPI는 그대로 Constraint로 검증

    - Bytecode 호환성을 일부 잃음 → 논문은 Type 2.5로 봄

- **Full Control Flattening**: Bytecode를 Basic Block(내부에 Jump가 없는 Opcode 묶음)으로 나누고 `switch(pc)` 형태의 정적 Dispatch로 다시 씀

    - 논문은 이 방식이 Loop를 Compile 시점에 펼치고 조건 분기를 정적으로 정한다고 설명함

    - Bytecode 호환성을 잃음 → Type 3 또는 Type 4

#### Opcode Decomposition과 Auxiliary Table

**→ 문제: SHA3, CALL, SSTORE 같은 Opcode를 Constraint 하나로 구현하면 한 행에 많은 열과 고차 다항식이 필요함 (충돌 2)**

**⇒ 해결: 저차 하위 연산으로 쪼개고, 계산을 전용 Table로 옮김**

논문은 SHA3를 예로 세 구조를 비교한다.

| 구조 | Main Trace에 두는 것 | Constraint |
| --- | --- | --- |
| Monolithic | SHA3의 모든 중간 상태 | 고차 Constraint 하나 |
| Decomposed | SHA3의 모든 중간 상태 | 하위 연산별 저차 Constraint 여러 개 |
| Decomposed + Auxiliary Table | SHA3의 입력과 출력만 | Main Trace와 Auxiliary Table을 잇는 Boundary Constraint |

- Decomposed: 차수는 낮아지지만 중간 상태 열이 Main Trace의 모든 행에 남음

- Auxiliary Table: Main Trace는 입력과 출력만 가지고, 24 Round의 Keccak 계산은 Auxiliary Table이 처리함. Table의 크기는 실제 호출 횟수에 맞춤

- Circuit의 구조만 바꾸고 EVM의 의미는 바꾸지 않으므로 Type 분류에 영향을 주지 않음

- 논문이 든 사용 예: Linea, Polygon zkEVM, Scroll, Taiko

#### IR

**IR(Intermediate Representation)** 방식은 EVM의 실행 형태 자체를 바꾼다. EVM 실행을 SSA(Static Single Assignment) 형태로 옮긴다. SSA에서는 각 변수가 한 번만 대입된다.

```
EVM (Stack 기반)          IR (SSA)
PUSH 3                    tmp1 = 3
PUSH 4                    tmp2 = 4
ADD                       tmp3 = tmp1 + tmp2
```

- Stack의 깊이와 Push, Pop을 추적하는 Constraint가 필요 없어짐

- 값이 만들어진 직후 가까운 행에서 쓰임 → 저차 Constraint, Lookup 감소

- Compiler 최적화 적용 가능

    - Inlining: 함수 호출을 본문으로 대체

    - Dead Code Elimination: 결과가 쓰이지 않는 Instruction 제거

    - Memory Coalescing: 연속한 Byte 접근을 Word 접근 하나로 병합

**한계**

- **호환성**: Bytecode 호환 zkEVM(Type 1, 2)에는 부적합. 논문은 Scroll(Type 2.5), Linea(Type 3), zkSync Era(Type 4)를 예로 듦

- **Trust Model 변화**: 원래의 Bytecode가 아니라 IR의 실행을 증명함. Bytecode에서 IR로 가는 Compiler가 올바른지는 증명 범위 밖

    - 논문은 Compiler에 Formal Verification, 결정적 재현 가능성, 또는 Attestation이 필요하다고 지적함

<br />

## Solution 4: Recursion

**Recursive Proof**는 Proof가 자신의 계산뿐 아니라 다른 Proof의 검증까지 함께 증명하는 구성이다. 여러 Batch의 Proof를 하나로 합쳐 L1에 제출할 수 있다.

- Batch $i$의 Execution Trace: $T_i$, 공개 입력: $x_i$

- zkEVM Circuit: $C$, Verifier Circuit: $V$

#### Vertical Recursion

Proof를 일렬로 이음. $i$번째 Proof는 현재 Trace의 실행과 직전 Proof의 검증을 함께 증명

$$
C^{rec}_i := [C(T_i, x_i) = 0 \land V(x_{i-1}, \pi_{i-1}) = accept]
$$

- 마지막 Proof 하나가 모든 Trace를 보증하고, L1에서의 Proof 크기와 검증 비용은 일정

- 모든 단계의 Circuit에 Verifier가 들어감 → Constraint 수가 Recursion 없는 Circuit의 약 두 배가 되는 경우가 많음

- Circuit 안의 Hash 비용을 줄이려고 Keccak 대신 Poseidon 같은 Hash를 씀

- 깊이는 Proof 개수 $r$에 비례

#### Horizontal Recursion

Proof를 Binary Tree로 합침. 각 Trace의 Base Proof를 독립적으로 만든 뒤 두 개씩 합침

$$
C_{agg} := [V(x_a, \pi_a) = accept \land V(x_b, \pi_b) = accept]
$$

- 합치는 Circuit에는 $C$가 없고 $V$만 있음 → 실행을 증명하는 Circuit과 Proof를 검증하는 Circuit이 분리됨

- 깊이는 $O(\log r)$

- Base Proof는 병렬로 만들 수 있음

위 두 식은 Proof가 유효한지만 검사한다. 여러 Batch를 하나의 연속된 실행으로 이으려면 앞 Batch의 종료 State Root와 뒤 Batch의 시작 State Root가 같다는 조건이 더 필요하다. 논문의 식에는 이 조건이 적혀 있지 않다.

#### 비용 비교

$C$의 비용을 $c$, $V$의 비용을 $v$라 하면 논문은 다음과 같이 비교한다.

| | 논문의 식 |
| --- | --- |
| Vertical | $r \times (c + v)$ |
| Horizontal | $r \times c + \log_2 r \times v$ |

Horizontal 쪽 식에는 문제가 있다("검토"에서 다룸).

<br />

## zkEVM Design Spectrum

Solution 1~4의 기법 중 일부는 EVM의 의미를 유지하고, 일부는 바꾼다. Ethereum의 실행을 얼마나 그대로 재현하는지에 따라 zkEVM을 다섯 Type으로 나눈다. 논문은 호환성이 높을수록 증명 비용이 크다고 정리한다. 아래는 논문의 정의다.

| | Type 1 | Type 2 | Type 2.5 | Type 3 | Type 4 |
| --- | --- | --- | --- | --- | --- |
| 호환 수준 | Ethereum-Equivalent | EVM-Equivalent | EVM-Complete | Solidity-Compatible | Source-Compatible |
| Opcode 지원 | 전체 | 전체 | 전체 | 일부 | 미지원 |
| Bytecode 실행 | Ethereum과 동일 | EVM과 동일 | 부분적 | 변환 후 실행 | 미지원 |
| Gas 규칙 | Ethereum과 동일 | EVM 호환 | 수정 | 수정 | ZK 전용 |
| Precompile | Ethereum과 동일 | 내부 구현 대체, 출력 동일 | Interface 유지, 내부 재구현 | 일부만 구현 | 미지원 |
| L1 Client 대체 | 가능 | 불가 | 불가 | 불가 | 불가 |
| 기존 개발 도구 지원 | 전체 | 높음 | 제한적 | 부분적 | 전용 도구 |
| Prover 비용 | 최대 | 높음 | 중간 | 낮음 | 최소 |
| 논문이 든 예 | Taiko | Polygon zkEVM | Scroll | Linea | zkSync Era |

- **Type 1**: $\delta_1 \equiv \delta$. Opcode의 결과가 Bit 단위까지 같고 State Root, Receipt, Log가 같음

- **Type 2**: Opcode 수준 실행은 같지만 Block 구조 같은 Protocol 세부가 다를 수 있음

- **Type 2.5**: Opcode를 모두 구현하지만 Gas 비용을 다시 매김. Gas에 민감한 Contract는 실행 경로가 달라질 수 있음

- **Type 3**: 일부 Opcode를 바꾸거나 합침. 수정 없는 Bytecode를 그대로 실행하지 못하는 경우가 있음

- **Type 4**: 자체 Instruction Set을 가진 zkVM을 씀. Solidity Source는 쓸 수 있지만 자체 IR로 다시 Compile해야 함. $\delta_4 \neq \delta$

기법이 Type에 주는 영향을 논문의 서술대로 모으면 다음과 같다.

| 기법 | EVM 의미 | Type에 주는 영향 |
| --- | --- | --- |
| Opcode Decomposition, Auxiliary Table, Memory Table, Read-Only Stack | 유지 | 없음 (논문이 명시) |
| Selective Branch Rewriting | Bytecode 일부 변경 | 논문은 Type 2.5로 봄 |
| Full Control Flattening | Bytecode 호환 상실 | Type 3 또는 Type 4 |
| IR 기반 Rewrite | IR의 실행을 증명 | Type 1과 2에는 부적합 |
| Register 기반 Stack | Stack 의미 상실 | Type 4 |

이 표는 논문의 대응이다. Type을 정하는 기준은 내부에서 IR이나 Register를 쓰는지가 아니라, 원래의 Bytecode와 밖에서 관찰되는 실행 결과, Gas 규칙을 얼마나 보존하는지다("검토"에서 다룸).

## zkEVM vs zkVM

**zkVM**은 EVM과 무관한 자체 Instruction Set을 실행한다. EVM과 비슷한 동작은 Solidity나 Yul을 zkVM Program으로 옮기거나, EVM Interpreter를 zkVM 위에서 돌려서 얻는다.

논문은 이 구조의 Trust Model을 세 계층으로 설명한다.

| 계층 | 역할 | 증명으로 보장되는가 |
| --- | --- | --- |
| Compiler, Transpiler | Solidity나 Yul을 zkVM Program으로 변환 | 아니다 |
| Execution Runtime | zkVM Instruction을 해석하고 Trace를 생성 | 아니다 |
| Constraint System | Trace가 zkVM 규칙을 따르는지 증명 | 그렇다 |

- 논문은 zkEVM이 EVM의 의미를 Constraint로 Encoding하므로 의미 위반이 증명 단계에서 걸러진다고 설명함

- zkVM의 Proof는 "zkVM Instruction이 올바르게 실행되었다"만 보장함. 논문은 Compiler나 Runtime에 Bug가 있으면 잘못된 계산에 대해서도 유효한 Proof가 나온다고 설명함

    - 어디의 Bug인지에 따라 다름. Trace를 만드는 쪽이 zkVM 규칙에 어긋난 값을 쓰면, Constraint가 올바르고 Proof System이 Sound한 한 그 Proof는 통과하지 못함

    - 증명 대상인 Program(예: zkVM 위에서 도는 EVM Interpreter)이나 그것을 만든 Compiler가 잘못되었다면, zkVM은 그 잘못된 Program이 zkVM 규칙대로 실행되었다는 유효한 Proof를 만듦

논문이 비교한 세 zkVM

- **Cairo**: AIR 기반. Warp가 Solidity를 Cairo Assembly로 옮김

- **Miden VM**: AIR 기반 Stack Machine. 64-bit Field 원소를 다루고 Gas 계산이 없음

- **RISC Zero**: LLVM(Low Level Virtual Machine)으로 Compile한 RISC-V Binary의 실행을 증명. Ethereum Execution Client인 Reth를 그 위에서 실행

**⇒ 세 zkVM 모두 Ethereum의 State Transition Function을 Constraint로 Encoding하지 않으므로, 논문은 이들을 Type 1~4의 범위 밖에 둔다.**

## zkEVM 구현체 비교

논문의 종합 비교 표다.

| Project | Proof System | Type | Recursion | IR | Opcode Decomposition | Stack | Memory | Control Flow |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Taiko | SNARK | Type 1 | 없음 | 없음 | 사용 | Column | Inline Constraint | Selector-Based |
| Polygon | SNARK | Type 2 | Horizontal | 없음 | 사용 | Column | Permutation Table | Selector-Based |
| Scroll | SNARK | Type 2.5 | Horizontal | Opcode-IR | 사용 | Column | Inline Constraint | Selector-Based |
| Linea | SNARK | Type 3 | Vertical | ZK-IR | 사용 | ROM | Permutation Table | ROM-Based |
| zkSync | SNARK | Type 4 | Horizontal | ZK-IR | 미사용 | Flattened | Permutation Table | Static Flattening |
| Cairo | STARK | zkVM | Vertical | Native IR | 미사용 | AIR 기반 Address-Value 쌍 | Segment-Offset | PC-Based |
| Miden | STARK | zkVM | Vertical | Native IR | 미사용 | AIR 기반 Register | Flat Memory | PC-Based |
| RISC Zero | Hybrid | zkVM | Vertical | Native IR | 미사용 | Native CPU Stack | Byte-Addressable | PC-Based |

- 논문은 RISC Zero만 STARK 방식의 AIR와 Recursive SNARK Wrapper를 결합한 Hybrid로 분류함

**⇒ 논문의 결론: 모든 차원에서 우월한 구조는 없다. 기존 Contract를 그대로 옮겨야 하는 경우에는 증명 비용을 감수하고 높은 호환성을 택하고, 새로 시작하는 경우에는 공격적인 최적화를 택한다.**

<br />

### 응용

- **Cryptographic Finality**: L1에서 Proof가 검증되면 L2 State의 올바름이 확정됨. 다만 L1 Block 자체의 Finality(약 12.8분)는 별도로 기다려야 하므로 Finality가 두 단계가 됨

- **Cross-Chain Bridge**: L2에서 L1로 가는 메시지를 Proof의 공개 입력에 포함함. Relay나 Fraud Window 없이 L1 Contract가 처리

- **Verifiable Exploit Disclosure**: 공격 경로를 공개하지 않고 공격이 가능하다는 것만 증명. 논문은 대체로 이론 단계라고 밝힘

- **L1 Proof-Based Validation**: Block 제안자가 실행 Proof를 제출하고 Node는 재실행 없이 검증. 논문은 증명 지연 시간을 장벽으로 듦

- **Private DeFi(Decentralized Finance) Compliance**: 규제 준수 여부만 증명. 현재 zkEVM은 비공개 Witness Data를 지원하지 않아 이론 단계라고 밝힘

### 미해결 문제

논문은 일곱 영역이라고 밝히고 여덟 항목으로 서술한다. 성능 영역에 해당하는 항목이 둘(증명 지연 시간, Hardware 가속)이다.

1. **증명 지연 시간**: Batch 증명에 10~70초, 단일 Block에 최소 50초

2. **Hardware 가속**: MSM(Multi-Scalar Multiplication)과 NTT(Number-Theoretic Transform)가 계산 시간의 70~80%를 차지

3. **Formal Verification**: Proof System은 Constraint가 만족되었는지만 검증함. 그 Constraint가 EVM 동작을 올바르게 구현했는지는 검증하지 않음

4. **Hybrid Model**: 논문은 zkEVM의 증명 비용이 범용 zkVM의 10~100배이고, zkVM 안에 EVM Interpreter를 넣은 초기 시도는 1,000배의 비용이 든다고 적음. Storage와 암호 연산은 전용 Constraint로, 나머지 계산은 zkVM으로 처리하는 구조가 연구되고 있음

5. **Benchmark 표준 부재**: 공개된 비교는 자체 보고 수치이고 Hardware와 Batch 구성이 빠져 있어 재현할 수 없음

6. **Prover 탈중앙화**: 주요 L2에서 단일 운영자가 Proof를 생성함. 안전성이 아니라 Liveness에 영향

7. **Privacy**: 논문은 현재 zkEVM이 Transaction Data를 전부 On-Chain에 공개한다고 적음 (ZKsync Era는 Transaction Data 대신 State Diff를 공개함)

8. **L2 사이의 Interoperability**: 서로 다른 Type의 zkEVM 사이에는 Proof를 합치는 표준이 없음

<br />

## 검토

논문을 읽으며 확인한 문제다. 세 종류로 나눈다.

### 논문 안에서 서로 맞지 않는 서술

- **Linea의 Type**: 분류 표와 종합 비교 표, 대부분의 본문은 Type 3으로 둠. Selective Branch Rewriting을 설명하는 부분에서는 이 방식을 쓰는 Linea가 Type 2.5에 해당한다고 적음

- **Linea의 Opcode 호환성**: IR을 설명하는 부분에서는 Linea가 Solidity를 IR로 Compile하고 Opcode Equivalence를 깬다고 적음. 종합 비교를 설명하는 부분에서는 Linea가 EVM Bytecode를 변환하며 Opcode 수준의 Fidelity를 유지한다고 적음

- **Scroll의 Opcode 호환성**: IR을 설명하는 부분에서는 "Partial Opcode Fidelity", 종합 비교를 설명하는 부분에서는 "Full Opcode Fidelity"라고 적음. Rewrite 분류 표는 IR 기반 Rewrite가 Bytecode Fidelity와 Opcode Fidelity를 모두 잃는다고 표시하면서 Scroll을 예로 듦

- **Stack 모델**

    - 결론은 Linea가 IR로 Stack 연산을 Register 기반 실행으로 바꾼다고 적음. 본문에서 Register 방식의 예는 zkSync Era이고, Linea의 명세는 Read-Only Stack의 출처로 인용됨. 종합 비교 표는 Linea를 "ROM", zkSync를 "Flattened"로 표기함

    - Rewrite 분류 표는 Stack Flattening의 예로 Polygon과 Scroll을 드는데, 종합 비교 표는 두 Project의 Stack을 Slot마다 열을 두는 "Column"으로 표기함

- **Taiko의 Dispatch**: Dispatch 비교 표는 Sparse Activation의 예로 듦. 종합 비교 표와 그 설명은 Binary Selector를 쓰는 Selector-Based로 분류함

- **L1 검증에 필요한 증명 시간**: 응용 부분은 12초 미만이면 L1 Proof-Based Validation이 가능하다고 적음. 미해결 문제 부분은 같은 목적에 1초 미만의 증명이 필요하다고 적음

- **SNARK 증명 크기**: 배경 부분은 400 B~1 kB의 상수 크기라고 적음. Recursion 비용 부분은 Aggregation 결과로 43 kB의 SNARK가 나온다고 적음. 서로 다른 Proof System의 수치라면 둘 다 성립할 수 있으므로 모순은 아님. 어떤 Proof System의 수치인지 밝히지 않아 비교 조건이 불명확함

- **Opcode 수**: 대부분의 본문은 140개가 넘는다고 적음. PLONKish의 한계를 설명하는 부분은 수백 개라고 적음. 두 표현은 양립할 수 있으나 집계 기준이 밝혀져 있지 않음

- **Type 4와 zkVM의 경계**: Type 4를 "자체 Instruction Set을 가진 zkVM에 Solidity를 Compile하는 방식"으로 정의함. 한편 Solidity를 Transpile하는 zkVM은 Bytecode, Opcode, Source 수준의 호환성이 모두 없다고 적고 Type 1~4의 범위 밖에 둠. 두 범주를 가르는 기준이 제시되지 않음

    - 이 분류의 출처인 [Vitalik Buterin의 글](https://vitalik.eth.limo/general/2022/08/04/zkevm.html)은 Solidity를 Cairo로 옮기는 Warp가 StarkNet을 사실상 Type 4로 만든다고 적음

### 논문의 식에서 도출되는 문제

아래 두 항목은 논문의 식과 수치만으로 계산한 결과다.

**Horizontal Recursion의 비용 식**

- 논문의 식: $r \times c + \log_2 r \times v$

- $\log_2 r$은 Tree의 계층 수이지 Aggregation Node의 수가 아님

- Leaf가 $r$개인 Binary Tree에는 내부 Node가 $r - 1$개 있음. 논문의 정의대로 각 Node가 Verifier를 두 번 포함하면 Verifier 비용의 합은 $2(r - 1) \times v$

- 따라서 총 작업량은 $r \times c + 2(r-1) \times v$

논문의 예시 값 $c = 2^{20}$, $v = 2^{18}$에 $r = 1024$를 넣으면 다음과 같다.

| 방식 | 식 | 값 ($2^{20}$ 단위) |
| --- | --- | --- |
| Vertical | $r(c + v)$ | 1280 |
| Horizontal (논문의 식) | $rc + \log_2 r \times v$ | 1026.5 |
| Horizontal (Node 수로 계산) | $rc + 2(r-1)v$ | 1535.5 |

**⇒ 논문의 비용 모형과 위 예시 값에서, 총 작업량은 Horizontal 방식이 Vertical 방식보다 크다. Horizontal 방식의 이점은 깊이가 $O(\log r)$이라는 점과 Base Proof를 병렬로 만들 수 있다는 점이다. 논문도 이 두 가지는 따로 언급한다.**

**AIR의 대수적 활성화**

- $(T_{op}(i) - ADD)^{p-1}$은 $T_{op}$에 대해 차수가 $p - 1$인 식. Opcode 열 다항식의 차수를 $d$라 하면, 열 다항식을 대입한 결과의 차수는 $d(p-1)$

- 논문의 Parameter $p \approx 2^{256}$을 쓰고 $d$가 $2^{20}$ 규모라고 하면, 그 차수는 약 $2^{276}$

    - 논문이 Soundness의 근거로 쓰는 오류 확률의 상한은 차수를 $p$로 나눈 값. 차수가 $p$보다 크면 이 상한은 1을 넘으므로 아무것도 보장하지 않음

    - 평가 점은 $\mathbb{F}_p$의 원소이므로 $p$개를 넘을 수 없음. 차수가 $p$ 이상인 다항식은 평가값으로 결정되지 않음

**⇒ 이 식은 원리를 보이는 예로는 성립하지만, 그대로 전개하면 저차 Constraint로 쓸 수 없다. 같은 조건은 보조 열과 여러 개의 저차 Constraint로 표현할 수 있다. AIR에서 Constraint의 차수가 높아져도 검증자 복잡도가 실질적으로 늘지 않고 고차 관계를 효율적으로 수용한다는 논문의 설명과 맞지 않는다.** STARK에서 Constraint 차수가 증명자의 평가 영역 크기를 키운다는 점은 일반적으로 알려진 내용이지만, 이 글에서 별도 출처로 확인하지는 않았다.

### 외부 자료와 다른 서술

**Type의 정의**

논문은 분류의 출처로 [Vitalik Buterin의 글](https://vitalik.eth.limo/general/2022/08/04/zkevm.html)을 인용하지만 정의가 다르다.

| Type | 원문의 정의 | 논문의 정의 |
| --- | --- | --- |
| Type 2 | State Tree, Block 구조 같은 바깥쪽 자료 구조만 다름 | Precompile의 내부 구현을 바꾸고 일부 Gas 규칙을 생략할 수 있음 |
| Type 2.5 | 증명하기 어려운 연산의 Gas 비용만 올림 | Precompile은 Interface만 유지하고 Bytecode 호환은 부분적 |
| Type 3 | "Almost EVM-Equivalent". Precompile처럼 구현이 어려운 기능 일부를 뺌 | "Solidity-Compatible". Opcode의 일부만 구현하고 Bytecode를 Compiler가 변환 |

- 원문(2022년)은 Scroll과 Polygon을 당시 Type 3으로 두고 Type 2를 목표로 한다고 적음

- Linea는 Type 2 zkEVM으로 소개되고([MetaMask 문서](https://docs.metamask.io/services/reference/linea/), [Consensys](https://consensys.io/zkevm)), Type 1을 Roadmap의 목표로 둠([Linea Community](https://community.linea.build/t/linea-product-roadmap-update/10607)). 논문은 Linea를 Opcode의 일부만 구현하는 Type 3으로 분류함

**Proof System 분류**

논문은 종합 비교 표에서 다섯 zkEVM을 모두 SNARK로 분류하고, STARK와 SNARK Wrapper를 결합한 구조는 표 안에서 RISC Zero뿐이라고 적는다. 배경 부분에서는 일부 zkEVM이 STARK 증명과 SNARK 압축을 결합한 방식을 시도한다고 언급하지만, 어느 구현체인지는 밝히지 않는다.

- **Polygon zkEVM**: zkProver는 PIL(Polynomial Identity Language) 기반의 PIL-STARK로 STARK Proof를 만들고, Recursion을 거친 뒤 마지막에 SNARK로 변환함([Polygon 문서](https://docs.polygon.technology/zkEVM/architecture/zkprover/stark-recursion)). 문서는 zkProver가 Arithmetic Circuit Model이 아니라 State Machine Model을 따른다고 설명함. [L2BEAT](https://www.l2beat.com/zk-catalog/zkprover)는 이를 Goldilocks Field 위의 STARK와 FFLONK 최종 Wrap으로 정리함

- **zkSync Era**: Boojum은 STARK 기반 Proof System이면서 PLONK 방식의 Arithmetization을 씀([zkSync 발표](https://zksync.mirror.xyz/HJ2Pj45EJkRdt5Pau-ZXwkV2ctPx8qFL19STM5jdYhc)). FRI 기반 Commitment를 쓰고 마지막에 KZG(Kate-Zaverucha-Goldberg) 기반 SNARK로 감쌈([L2BEAT](https://l2beat.com/zk-catalog/boojum))

**⇒ 두 구현체 모두 STARK Proof를 SNARK로 감싸는 구조다. 논문은 이 구조를 RISC Zero에만 Hybrid로 표기한다. 또한 Boojum의 사례는 Arithmetization의 종류(PLONKish, AIR)와 Commitment 방식(KZG, FRI)이 서로 독립된 선택임을 보여 준다. 논문은 PLONKish를 KZG와, AIR를 FRI와 묶어서 설명한다.**

**Polygon zkEVM의 ROM**

- 논문: Polygon을 Selector-Based로 분류하고 ROM-Based의 예로는 Linea만 듦

- Polygon 문서는 Prover의 입력으로 [zkEVM의 ROM을 기술하는 파일](https://docs.polygon.technology/zkEVM/architecture/zkprover/stark-recursion/proof-generation-phase)을 들고, L2BEAT는 zkProver가 zkASM이라는 Instruction Set 위에서 EVM Transaction의 실행을 증명한다고 설명함

- ROM이 있다는 사실만으로 논문의 Selector-Based 분류가 틀렸다고 할 수는 없음. 논문도 ROM이 실행할 Instruction을 정하고 Selector가 Constraint를 켜는 두 단계 구조를 설명함. 확인되는 것은 논문이 ROM-Based의 예에 Polygon을 넣지 않았다는 점까지임

**Cairo의 Field와 구조**

- 논문: Cairo가 64-bit Prime Field를 쓴다고 적음

- Cairo VM의 Field는 $P = 2^{251} + 17 \times 2^{192} + 1$로 정의됨([Starknet 문서](https://docs.starknet.io/documentation/architecture_and_concepts/Cryptography/p-value/))

- 논문은 "Cairo의 Stack"이라고 표현하지만, Cairo의 Machine Model은 pc, ap, fp 세 Register를 가진 CPU 구조임([관련 논문](https://arxiv.org/pdf/2501.15002))

**zkSync Era의 Control Flow**

- 논문: zkSync Era를 Full Control Flattening의 예로 들고, Loop를 Compile 시점에 펼치며 조건 분기를 정적으로 정한다고 설명함

- EraVM 문서는 EraVM에 Jump Instruction과 Flag에 따라 실행 여부가 정해지는 조건부 Instruction이 있다고 설명함([ZKsync 문서](https://docs.zksync.io/build/developer-reference/era-vm)). Compiler 문서에는 Loop를 계속할지 정하는 [조건부 Jump의 예](https://docs.zksync.io/zksync-protocol/compiler/specification/instructions/evm/environment)가 있음

- 논문은 EraVM이 Stack을 Register로 완전히 대체한다고 적지만, 같은 문서는 EraVM이 Register 16개와 함께 주소로 접근하는 Stack 영역을 가진다고 설명함

**증명 지연 시간**

- 논문: 단일 Ethereum Block의 증명에 최소 50초가 걸리고, 12초 미만의 증명은 미래의 돌파구가 필요하다고 적음

- 논문 제출 전인 2025년 5월에 Succinct는 SP1 Hypercube가 Mainnet Block 10,000개 중 93%를 12초 안에 증명했다고 발표함([The Block](https://www.theblock.co/post/355013/succinct-introduces-zkvm-sp1-hypercube-claims-real-time-ethereum-proving)). 이 실험은 GPU(Graphics Processing Unit) 약 200대를 사용함

- 2025년 10월에는 Brevis가 Pico Prism으로 99.6%를 12초 안에 증명했다고 발표함([Cointelegraph](https://cointelegraph.com/news/pico-prism-proves-99-eth-blocks-real-time-10k-tps-on-l1-comes-closer?rand=6792))

- 두 수치는 모두 개발사의 자체 발표임. Vitalik Buterin은 SP1 Hypercube의 결과가 평균적인 경우의 성능이고 최악의 경우의 성능은 아니라고 지적함([CryptoSlate](https://cryptoslate.com/ethereum-community-celebrates-real-time-zk-proof-milestone-years-ahead-of-schedule/))

- 두 System은 모두 zkVM임

### 논문의 설명이 단순화되었거나 반례가 있는 부분

**Selector 방식과 Control Flow**

- 논문: Selector 방식은 분기의 양쪽을 Encoding하고 Loop를 펼쳐야 하며, Trace가 모든 경로를 담는다고 설명함. 그 예로 Scroll을 듦

- Scroll이 쓰던 zkEVM Circuit의 문서는 다르게 설명함

    - EVM Circuit은 Execution Trace의 단계를 따라 실행 단계마다 Constraint를 검([Scroll EVM Circuit 문서](https://hackmd.io/@huwenqing0606/BJF7RZad2))

    - Opcode는 (code_hash, index, opcode) 조합으로 Bytecode Table에서 Lookup함([zkEVM 문서](https://privacy-scaling-explorations.github.io/zkevm-docs/architecture/evm-circuit.html))

    - JUMP와 JUMPI에서는 PC를 목적지로 바꾸고, 목적지가 JUMPDEST인지 확인함([Opcode Fetching](https://privacy-ethereum.github.io/zkevm-docs/architecture/evm-circuit/opcode-fetching.html))

**⇒ 이 구현에서는 실제로 실행한 단계만 Trace에 있고, Program은 별도 Table에서 PC로 조회한다. 논문이 ROM 방식의 특징으로 든 것을, 논문이 Selector 방식의 예로 든 구현이 갖고 있다. "고정된 Circuit이면 분기의 양쪽을 넣고 Loop를 펼쳐야 한다"는 설명은 Program마다 Circuit을 만드는 방식에만 해당한다.**

**행 사이의 Constraint**

- 논문: PLONKish의 Constraint를 한 행 안의 것과 이웃한 두 행 사이의 것으로 설명함

- halo2 문서: Constraint의 변수는 현재 행의 Cell뿐 아니라 현재 행을 기준으로 한 다른 행의 Cell도 가리킬 수 있고, Equality Constraint로 임의의 두 Cell이 같다는 조건을 걸 수 있음([halo2 Book](https://zcash.github.io/halo2/concepts/arithmetization.html))

**AIR와 zkEVM**

- 논문: AIR는 Production zkEVM에서 쓰이지 않는다고 정리함

- Polygon Zero의 Type 1 zkEVM은 3차 Constraint를 쓰는 AIR 기반 STARK로 설계됨([evm_arithmetization](https://docs.rs/evm_arithmetization)). 논문이 다룬 Polygon zkEVM과는 별개의 구현임

**R1CS와 Recursion**

- 논문: 비교 표에서 R1CS는 Recursion을 지원하지 않는다고 표시함

- Nova는 Relaxed R1CS에 대한 Folding Scheme으로 Incrementally Verifiable Computation을 구성함([Nova](https://eprint.iacr.org/2021/370))

**Type을 정하는 기준**

- 논문: Register 기반 Stack은 Type 4, IR 기반 Rewrite는 Type 2.5 이하로 대응시킴

- 이 분류의 출처인 [Vitalik Buterin의 글](https://vitalik.eth.limo/general/2022/08/04/zkevm.html)에서 Type은 Ethereum, EVM과 얼마나 동등한지로 정해짐. 내부에서 다른 Instruction Set을 쓰더라도 원래 Bytecode의 실행을 그대로 증명하면 높은 Type이 될 수 있음. 아래의 Scroll과 Taiko처럼 범용 zkVM 위에서 EVM 실행 Program을 증명하는 구조가 그 예임

본문에 표시한 나머지 항목(Full Node와 Light Client, 결정론의 조건, Gas 부족 시 남는 변경, State Diff를 공개하는 Rollup, Knowledge Soundness, Trusted Setup이 없는 SNARK, Schwartz-Zippel 상한의 분자, JUMPI의 조건 값과 JUMPDEST, Memory의 가장 최근 쓰기, Recursion 식의 연결 조건, zkVM에서 Bug의 위치)도 같은 종류다.

### 논문이 다룬 구현체의 현재 상태

논문은 다섯 구현체를 "Production zkEVM"으로 다루지만, 그중 셋은 논문이 설명한 Constraint 수준 설계를 더는 쓰지 않거나 운영을 종료했다.

- **Scroll**: 2025년 4월 Euclid Upgrade에서 halo2 Circuit을 폐기하고 OpenVM 기반 Prover로 옮김([Scroll 문서](https://docs.scroll.io/en/technology/overview/scroll-upgrades/euclid-upgrade)). 논문 제출보다 앞선 시점

- **Taiko**: RISC Zero, SP1, SGX(Software Guard Extensions)를 쓰는 Multi-Proof 구조. Prover 저장소는 이전의 zkEVM Circuit이 폐기되었다고 밝힘([Raiko](https://www.github.com/taikoxyz/raiko))

- **Polygon zkEVM**: Mainnet Beta는 2026년 7월에 Sequencer 운영을 종료함([Polygon](https://www.polygon.technology/polygon-zkevm)). 종료 계획은 2025년에 공지됨([Polygon Forum](https://forum.polygon.technology/t/sunsetting-polygon-zkevm-mainnet-beta-in-2026/21020))

**⇒ Scroll과 Taiko는 논문이 "EVM을 Emulation하는 zkVM"으로 분류한 구조, 즉 범용 zkVM 위에서 EVM 실행 Program을 증명하는 방식으로 옮겼다. 논문의 종합 비교 표는 두 Project의 현재 구조를 설명하지 않는다. 그 표가 이전 설계를 정확히 기술했는지는 이 글에서 확인하지 않았다.**

### 결론

이 논문은 zkEVM이 EVM의 실행을 Constraint로 옮기는 방법을 Arithmetization, Constraint Dispatch, Semantic Rewrite, Recursion의 네 층으로 정리한 Survey다. 핵심은 EVM의 설계(Dynamic Control Flow, 불규칙한 Opcode, 256-bit 연산, 멀리 떨어진 단계 사이의 의존)가 Circuit의 요구(고정된 구조, 저차 Constraint, 유한체 연산, 행 단위 Constraint)와 충돌한다는 것이고, Selector, Lookup, ROM, Auxiliary Table, Memory Table, Read-Only Stack, IR이 그 충돌을 푸는 기법이다. 논문은 기법을 EVM의 의미를 바꾸지 않는 것과 바꾸는 것으로 나누고, 바꾸는 정도를 Type 1~4의 호환성 분류와 연결한다. 논문은 호환성과 증명 효율을 동시에 최적화할 수 없다고 결론짓는다. 이는 비교한 설계에서 관찰한 절충이며 증명된 명제는 아니다.

기법의 설명에도 단순화되었거나 반례가 있는 부분이 있다. 구현체별 분류는 그대로 인용하기 어렵다. 같은 Project에 대한 서술이 논문 안에서 엇갈리고, Proof System과 Type 분류가 공식 자료와 다르며, 대상 구현체 다수가 이후 구조를 바꾸었다. 구현체에 대한 사실은 각 Project의 문서로 다시 확인해야 한다.
