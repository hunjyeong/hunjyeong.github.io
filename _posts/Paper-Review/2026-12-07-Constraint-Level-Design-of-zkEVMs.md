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
| Authors | Yahya Hassanzadeh-Nazarabadi, Sanaz Taheri-Boshrooyeh (MathCrypt Research Inc.) |
| Venue | arXiv preprint (v1: 2025-10-06, v3: 2026-09-23) |
| Link | [arXiv:2510.05376](https://arxiv.org/abs/2510.05376) |

---

### TL;DR

~~

## 1. EVM 구조

### EVM의 정의

Ethereum Virtual Machine(EVM)은 Ethereum에서 Smart Contract를 실행하고, 그 결과에 따라 State를 바꾸는 Virtual Machine이다. Solidity 같은 언어로 작성한 Contract는 Bytecode로 Compile된다. EVM은 Bytecode를 Opcode(EVM의 기본 명령어) 단위로 하나씩 읽어 순서대로 실행한다.

EVM은 현재 State $\sigma$와 Transaction $tx$를 입력으로 받아 새로운 State $\sigma'$를 만든다.

$$\sigma' = \delta(\sigma, tx)$$

$\sigma$는 모든 Account의 Balance, Nonce, Storage, Contract Code로 구성된다. $\delta$는 결정론적이다. 같은 $\sigma$와 $tx$에서는 항상 같은 $\sigma'$가 나온다. Block은 Transaction의 나열이므로, Block을 실행한 결과는 $\delta$를 순서대로 적용한 것이다.

$$\sigma' = \delta(\cdots\delta(\delta(\sigma, tx_1), tx_2)\cdots, tx_m)$$

### 구성 요소

| 구성 요소 | 역할 | 실행 후 |
|---|---|---|
| Stack | Opcode가 연산할 값을 쌓아 두는 공간. 최대 깊이 1024, 값 하나는 256-bit | 폐기 |
| Memory | 실행 중 임시 Data를 두는 Byte 단위 배열 | 폐기 |
| Program Counter(PC) | Bytecode에서 현재 실행 위치 | 폐기 |
| Gas | Opcode마다 소모되는 연산 비용 단위. 한도를 넘으면 모든 변경이 취소된다 | 폐기 |
| Storage | Contract마다 따로 있는 256-bit Key-Value 저장소 | 유지 |

Stack은 Last-In-First-Out(LIFO) 구조이다. 마지막에 넣은 값을 먼저 꺼낸다.

### 실행 예시

아래는 "3과 4를 더해 Storage의 0x00에 저장한다"는 Program의 실행 과정이다. 이 Program과 값은 설명을 위한 예시이며 논문에는 없다. 실행 전 상태는 Stack이 비어 있고 PC = 0, Gas = 100이다. 표의 각 행은 해당 Opcode를 실행한 뒤의 값이다.

| Step | Opcode | Stack (top → bottom) | PC | Gas | Storage |
|---|---|---|---|---|---|
| 0 | PUSH1 0x03 | [3] | 2 | 97 | {} |
| 1 | PUSH1 0x04 | [4, 3] | 4 | 94 | {} |
| 2 | ADD | [7] | 5 | 91 | {} |
| 3 | PUSH1 0x00 | [0x00, 7] | 7 | 88 | {} |
| 4 | SSTORE | [] | 8 | 85 | {0x00→7} |

PUSH1은 Opcode 1 byte와 값 1 byte로 이루어져 PC가 2 증가한다. ADD와 SSTORE는 1 byte라서 1 증가한다. Gas는 계산을 단순하게 하려고 모든 Opcode에 3을 썼다. 실제 SSTORE의 Gas는 이보다 훨씬 크다.

### 검증 방식과 문제

Ethereum의 모든 Node는 Block에 담긴 Transaction을 처음부터 끝까지 다시 실행해 결과가 맞는지 확인한다. 논문은 이 구조 때문에 전체 처리량이 가장 성능이 낮은 Node들의 Super-Majority가 처리할 수 있는 양을 넘지 못한다고 설명한다.

## 2. zkEVM 구조

### zkEVM의 정의

Zero-Knowledge Proof(ZKP)는 Prover(증명자)가 공개 입력 $x$에 대해 조건을 만족하는 비공개 값 $w$를 알고 있음을 Verifier(검증자)에게 증명하는 Protocol이다. Prover는 $x$와 $w$로 증명 $\pi$를 만들고, Verifier는 $x$와 $\pi$만으로 수락 여부를 정한다. ZKP는 세 성질을 만족해야 한다.

- Completeness: 정직한 Prover의 증명은 무시할 수 있는 확률을 제외하고 수락된다.
- Soundness: 거짓 명제에 대한 증명은 무시할 수 있는 확률로만 수락된다.
- Zero-Knowledge: 증명이 $w$를 드러내지 않는다. $w$를 모르는 Simulator가 Verifier 관점에서 구별할 수 없는 기록을 만들 수 있다는 것으로 정의한다.

Blockchain에서 쓰려면 두 성질이 더 필요하다. Succinctness는 증명 크기와 검증 시간이 계산 크기의 Polylogarithm 수준이라는 뜻이다. Non-Interactivity는 Prover와 Verifier가 메시지를 주고받지 않고, Verifier가 받은 증명만으로 검증한다는 뜻이다.

Zero-Knowledge Ethereum Virtual Machine(zkEVM)은 Ethereum의 State Transition Function $\delta$를 ZKP로 증명할 수 있는 수식 체계로 옮긴 것이다.

zkEVM은 ZK Rollup에서 쓰인다. ZK Rollup은 Layer 2(L2)에서 Transaction을 Batch로 묶어 Chain 밖에서 실행하고, Transaction Data와 결과 State Root, 증명을 Layer 1(L1)에 제출한다. 운영자는 Sequencer(Transaction을 Batch로 정렬), Executor(Batch를 실행), Prover(증명 생성)로 구성된다. L1의 Rollup Contract는 Transaction을 다시 실행하지 않고 증명만 검증한 뒤 State Root를 갱신한다. 비교 대상인 Optimistic Rollup은 실행이 올바르다고 가정하고, 7일의 Challenge Window 동안 Fraud Proof가 제출되면 무효화한다.

### Execution Trace

EVM은 실행이 끝나면 Stack, Memory, PC를 버린다. zkEVM은 모든 단계의 값을 표로 남긴다. 이 표가 Execution Trace(실행 기록)이다. 행은 실행 단계이고 열은 Stack, PC, Gas 같은 변수이다.

| Row | Opcode | Stack (top → bottom) | PC | Gas | Storage |
|---|---|---|---|---|---|
| 0 | PUSH1 0x03 | [3] | 2 | 97 | {} |
| 1 | PUSH1 0x04 | [4, 3] | 4 | 94 | {} |
| 2 | ADD | [7] | 5 | 91 | {} |
| 3 | PUSH1 0x00 | [0x00, 7] | 7 | 88 | {} |
| 4 | SSTORE | [] | 8 | 85 | {0x00→7} |

공개 입력 $x$는 실행 전후의 State Commitment를 담는다. 논문은 Calldata Hash, Block Header 정보, L2에서 L1로 가는 메시지도 공개 입력의 예로 든다. Execution Trace는 비공개 입력 $w$이며 이를 Witness(증인)라고 한다. Prover가 증명하는 내용은 "공개된 실행 전 State에서 출발해 공개된 실행 후 State에 도달하는, 모든 규칙을 만족하는 Execution Trace를 알고 있다"이다.

### Constraint

Execution Trace의 각 행이 EVM 규칙을 따랐는지 확인하려면 규칙을 수식으로 바꿔야 한다. 이 과정이 Arithmetization(산술화)이다. 모든 규칙은 "식 = 0" 형태의 다항식 조건으로 표현하며, 이 조건 하나하나가 Constraint(제약식)이다. Constraint 전체의 집합이 Circuit(회로)이다.

0번째 행의 PUSH1 0x03을 예로 든다. 실행 전 값은 Stack = [], PC = 0, Gas = 100이다. 아래 식은 원리를 보이기 위한 예시이며 논문의 식이 아니다.

| 대상 | Constraint | 값 대입 |
|---|---|---|
| Stack | $stack_{top} - immediate = 0$ | $3 - 3 = 0$ |
| PC | $PC_{after} - PC_{before} - 2 = 0$ | $2 - 0 - 2 = 0$ |
| Gas | $Gas_{before} - Gas_{after} - 3 = 0$ | $100 - 97 - 3 = 0$ |

2번째 행의 ADD도 같은 방식이다. 논문은 ADD의 Constraint를 $T_a(i) + T_b(i) - T_c(i) = 0$으로 적는다. $T_a$, $T_b$는 Stack 위의 두 값이고 $T_c$는 결과이다. PC에 대해서는 $T_{PC}(i+1) = T_{PC}(i) + 1$을 예로 든다. 아래 표는 이 식에 예시의 값을 넣은 것이고, Gas 행은 같은 방식으로 만든 예시이다.

| 대상 | Constraint | 값 대입 |
|---|---|---|
| Stack | $a + b - c = 0$ | $4 + 3 - 7 = 0$ |
| PC | $PC_{after} - PC_{before} - 1 = 0$ | $5 - 4 - 1 = 0$ |
| Gas | $Gas_{before} - Gas_{after} - 3 = 0$ | $94 - 91 - 3 = 0$ |

모든 행에서 모든 Constraint가 0이면 Execution Trace 전체가 규칙을 따른 것이다. 논문도 자신의 덧셈 예시가 실제 EVM 연산에 필요한 Bit 폭 제한, Range Check, Overflow 처리를 생략한 것이라고 밝힌다. 그 이유는 3장의 충돌 3에서 다룬다.

### 열을 다항식으로 바꾸기

실행 단계가 $\ell + 1$개일 때 Verifier가 모든 값을 직접 확인하려면 $O(\ell)$의 작업이 필요하다. Verifier는 $\ell$의 Polylogarithm 수준으로만 계산한다고 가정하므로 이 방법은 쓸 수 없다. 그래서 Trace의 각 열을 다항식 하나로 바꾼다. 이를 Witness Polynomial이라고 한다.

예시의 Gas 열은 행 0부터 4까지 97, 94, 91, 88, 85이다. 이 다섯 점을 지나는 다항식은 다음과 같다.

$$f_{Gas}(x) = 97 - 3x$$

값이 $\ell + 1$개이면 다항식의 차수는 최대 $\ell$이다. 논문은 zkEVM에서의 차수로 $2^{20}$을 예로 든다.

행마다 확인하던 규칙도 다항식에 대한 조건이 된다. 예시에서 "Gas가 매 단계 3씩 줄어든다"는 규칙은 다음 식이 $x = 0, 1, 2, 3$에서 성립한다는 뜻이다.

$$f_{Gas}(x) - f_{Gas}(x+1) - 3 = 0$$

$f_{Gas}(x) = 97 - 3x$를 넣으면 $(97 - 3x) - (94 - 3x) - 3 = 0$으로 성립한다. Witness Polynomial은 차수가 높지만, 규칙을 나타내는 Constraint Polynomial은 차수가 낮다(보통 2차나 3차).

### 증명 생성과 검증

증명은 네 단계로 만들어진다.

1. **Commit.** Prover는 각 Witness Polynomial에 대한 Commitment를 먼저 공개한다. Polynomial Commitment(다항식 약정)는 다항식 자체를 공개하지 않으면서 Prover를 그 다항식 하나에 묶어 두는 값이다.
2. **Challenge.** 무작위 점 $\zeta$가 정해진다. Verifier가 직접 고르는 대신, 지금까지의 Commitment를 Hash한 값을 쓴다. 이 방법이 Fiat-Shamir Heuristic이고, 이것으로 Prover와 Verifier가 메시지를 주고받을 필요가 없어진다.
3. **Open.** Prover는 그 점에서의 값과, 그 값이 Commit한 다항식에서 나온 것이라는 증명을 낸다. 예를 들어 $\zeta = 7$이면 $f_{Gas}(7) = 76$을 낸다.
4. **Check.** Verifier는 무작위 점에서 받은 값으로 Constraint 식을 평가해 확인한다.

순서가 중요하다. Commit이 Challenge보다 먼저여야 한다. 점을 본 뒤에 다항식을 고를 수 있으면 Prover는 그 점에서만 맞는 다항식을 만들 수 있다.

한 점만 확인해도 되는 이유는 다음과 같다. Prover가 Gas 값을 하나라도 틀리게 쓰면 다항식 자체가 달라진다. 서로 다른 두 다항식은 차수보다 많은 점에서 같은 값을 가질 수 없다. Schwartz-Zippel Lemma에 따라 Constraint가 한 곳이라도 깨졌는데 무작위 점에서 발각되지 않을 확률은 최대 $\ell / p$이다. $p$는 계산에 쓰는 유한체의 크기이다. $\ell \approx 2^{20}$, $p \approx 2^{256}$이면 $2^{-236}$보다 작다.

"모든 행에서 Constraint가 성립한다"를 무작위 점 하나에서 확인할 수 있는 등식으로 바꾸는 구체적인 방법은 Proof System마다 다르며, 논문은 그 세부를 다루지 않는다. 여러 다항식 사이의 관계를 Round마다 무작위 Challenge로 확인하는 틀을 Interactive Oracle Proof(IOP)라고 한다.

Verifier의 입력은 실행 전 State $\sigma$와 실행 후 State $\sigma'$의 Commitment, 그리고 증명 $\pi$이다. 검증이 통과하면 $\sigma'$가 확정된다.

### SNARK와 STARK

논문은 Proof System을 Succinct Non-Interactive Argument of Knowledge(SNARK)와 Scalable Transparent Argument of Knowledge(STARK)로 나누어 대비한다. $n$은 Constraint 수이다.

| 항목 | SNARK | STARK |
|---|---|---|
| Trusted Setup | 필요 | 불필요 |
| 증명 시간 | $O(n \log n)$ | $O(n \log^2 n)$ |
| 증명 크기 | $O(1)$ | $O(\log^2 n)$ |
| 검증 복잡도 | $O(1)$ | $O(\log^2 n)$ |
| $2^{20}$에서 $2^{24}$ Constraint일 때 증명 크기 | Groth16 400 byte, PLONK 1KB | 수십 KB |
| L1 검증 Gas | 20만에서 40만 | 약 600만 |

논문의 정리에 따르면 검증 복잡도는 SNARK에서 Constraint 수와 무관하게 일정하고, STARK에서는 $\log^2 n$에 비례한다. 논문은 SNARK의 증명 시간이 Elliptic Curve 연산에 좌우되고, STARK는 Hash 함수만 사용해 Post-Quantum 안전성을 가지며 증명을 병렬화할 수 있다고 설명한다.

## 3. 구조적 충돌

논문은 EVM이 투명한 순차 실행을 위해 설계되었고, ZKP는 계산을 대수적 Circuit으로 표현해야 한다는 점을 근본적인 모순으로 든다. EVM의 특징과 Circuit의 요구 사항을 나란히 놓으면 다음과 같다.

| | EVM의 특징 | Circuit의 요구 사항 |
|---|---|---|
| 1 | 실행해 봐야 경로가 정해지는 Dynamic Control Flow | Circuit은 증명 전에 고정되어야 한다 |
| 2 | 140개가 넘는 Opcode가 서로 다른 의미와 복잡도를 가진다 | 모든 행이 같은 구조이고, Constraint는 저차 다항식이어야 한다 |
| 3 | 모든 값이 256-bit이고 Bit 연산과 Keccak-256을 쓴다 | Constraint는 유한체의 덧셈과 곱셈으로만 쓴다 |
| 4 | 나중 단계가 한참 앞 단계의 결과에 의존한다 | Constraint는 한 행 또는 이웃한 두 행만 묶는다 |

논문은 충돌을 번호로 나누지 않는다. 네 가지로 나눈 것은 이 글의 구분이며, 각 항목의 내용은 논문의 서술이다.

### 충돌 1: Dynamic Control Flow와 고정된 Circuit

EVM의 JUMPI는 Stack의 조건 값에 따라 다음 실행 위치가 정해진다. 어느 경로로 갈지는 실행 전에 알 수 없다.

Circuit은 증명 전에 완전히 고정되어야 한다. 가능한 모든 실행 경로가 미리 들어 있어야 한다.

그 결과 `if (cond) { A } else { B }`가 있으면 A와 B를 모두 Circuit에 넣어야 한다. Loop는 반복 횟수만큼 펼쳐야 한다. 실제로 실행되지 않은 경로에도 증명 비용이 든다.

### 충돌 2: 불규칙한 Opcode와 균일한 저차 Constraint

EVM의 Opcode는 성격이 제각각이다. ADD는 단순한 덧셈이고, SLOAD는 State Tree의 경로를 따라가야 하고, SHA3는 Keccak-256 Hash 전체를 계산한다.

Execution Trace는 모든 행이 같은 열 구조를 가진다. 각 행에서 어떤 Opcode가 실행되었는지도 Constraint로 증명해야 한다. 또 Constraint Polynomial은 차수가 낮아야 한다. Verifier의 계산량이 차수에 비례하기 때문이다. 논문은 100차 Constraint가 2차 Constraint보다 50배의 연산을 요구한다고 설명한다.

그 결과 140개가 넘는 서로 다른 규칙을 같은 모양의 행에 담아야 한다. SHA3를 한 행에 담으려면 1600-bit Keccak 상태와 24 Round의 중간값이 모두 그 행에 있어야 하고 Constraint의 차수도 높아진다.

### 충돌 3: 256-bit 연산과 유한체 연산

EVM의 모든 값은 256-bit이다. Bit 단위 연산과 Keccak-256을 기본으로 쓴다.

Constraint는 유한체 원소의 덧셈과 곱셈으로 쓴다. 256-bit 덧셈의 Overflow, 값의 범위, Bit 연산은 유한체 연산으로 직접 표현되지 않는다. 값을 Bit 단위로 쪼개고 각 Bit가 0 또는 1인지 확인하는 Constraint를 따로 넣어야 한다.

그 결과 논문이 제시한 수치는 다음과 같다. 4장에서 설명하는 R1CS 형식을 기준으로 한 값이다.

- 256-bit ADD 하나에 200개에서 300개의 Constraint
- SHA3 하나에 약 15만 개의 Constraint
- 256-bit 값 하나를 32개 Byte로 쪼개는 데 289개의 Constraint (논문의 식대로 세면 Bit 256개의 0 또는 1 검사, Byte 재구성 32개, 전체 재구성 1개)
- Opcode가 반복 호출되므로 Block 하나에 수천만 개의 Constraint

### 충돌 4: 멀리 떨어진 단계 사이의 의존과 행 단위 Constraint

EVM에서는 앞 단계의 결과가 한참 뒤 단계에 영향을 준다. Memory에서 읽는 값은 이전 어느 단계에서 쓴 값이다. Stack에서 꺼내는 값도 이전에 넣은 값이다. 예시에서 4번째 행의 SSTORE가 저장하는 7은 2번째 행의 ADD가 만든 값이다. Transaction 사이에도 같은 의존이 있다. 앞 Transaction이 Storage에 쓴 값을 뒤 Transaction이 읽는다.

Constraint는 한 행 안의 값 또는 이웃한 두 행의 값만 묶는다. 논문은 단계 $i$의 읽기가 그보다 앞선 단계 $i'$의 쓰기에 의존하는 관계를 행 단위 Constraint로는 표현할 수 없다고 설명한다.

그 결과 과거 값을 모든 행에 들고 다녀야 한다. Stack을 그대로 옮기면 Slot 1024개가 각각 열이 되고, 대부분 쓰이지 않는 열까지 모두 Commit해야 한다. Storage는 State Tree의 경로를 Hash로 검증해야 하므로 충돌 3의 비용이 겹친다.

## 4. 해결 방법

충돌과 해결 기법의 대응은 다음과 같다. 기법은 모두 논문이 설명한 것이고, 충돌에 대응시킨 것은 이 글의 구분이다.

| 충돌 | 해결 기법 |
|---|---|
| 1. Dynamic Control Flow | Constraint Dispatch (Selector, ROM), Custom Gate, Control Flow Rewrite |
| 2. 불규칙한 Opcode | Opcode Grouping, Sparse Activation, Opcode Decomposition, Auxiliary Table |
| 3. 256-bit와 Bit 연산 | Lookup Argument |
| 4. 떨어진 단계 사이의 의존 | Permutation Argument, Memory Table, Stack 모델 변경 |
| 공통 | Intermediate Representation, Recursion |

### Constraint의 형식 선택

기법을 보기 전에 Constraint를 어떤 형식으로 쓰는지를 정해야 한다. 논문은 세 형식을 비교한다.

**Rank-1 Constraint System(R1CS).** 모든 Constraint가 "두 Linear Combination의 곱 = 세 번째 Linear Combination" 형태이다. Witness Vector를 $z = (1, z_1, \dots, z_n)$이라 하면 $\langle a, z \rangle \times \langle b, z \rangle = \langle c, z \rangle$이다. 예를 들어 $c = a + b$는 $z = (1, a, b, c)$에 계수 $(0,1,1,0)$, $(1,0,0,0)$, $(0,0,0,1)$을 주어 $(a + b) \times 1 = c$로 쓴다. Opcode의 논리를 매 단계 통째로 펼쳐야 한다. 조건 분기는 양쪽 경로를 복제해야 하고, Loop는 전부 펼쳐야 하며, 간접 Jump는 모든 경우를 나열해야 한다. 충돌 3의 수치가 이 형식에서 나온 값이다.

**PLONKish.** Execution Trace를 표 $T \in \mathbb{F}_p^{\ell \times k}$로 두고 Constraint를 행 단위로 건다. Selector, Custom Gate, Lookup Argument, Permutation Argument를 쓸 수 있다. 아래 기법 대부분이 이 형식의 도구이다. 논문은 다섯 zkEVM이 모두 이 형식을 쓴다고 정리한다. 논문이 드는 한계는 세 가지다. Opcode마다 Selector 열이 필요해 대부분 0인 열이 많아진다. 모든 경로를 미리 배치해야 하므로 Circuit이 정적이다. Recursion을 하려면 Verifier Circuit을 직접 넣어야 한다.

**Algebraic Intermediate Representation(AIR).** 모든 Opcode의 규칙을 이웃한 두 행 사이의 Constraint $C(T(i), T(i+1)) = 0$ 하나로 통합한다. Trace는 Merkle Commitment로 묶고 Fast Reed-Solomon IOP(FRI)로 검증한다. 논문은 AIR가 Selector 열 없이 Opcode 값 자체로 Constraint를 켠다고 설명하고 다음 예를 든다. Fermat의 소정리($a \neq 0$이면 $a^{p-1} = 1$)를 쓴 식이다.

$$(1 - (T_{op}(i) - ADD)^{p-1}) \times (T_a(i) + T_b(i) - T_c(i+1)) = 0$$

범위 확인은 Lookup 대신 Vanishing Polynomial로 한다. Byte 범위는 $P(x) = \prod_{i=0}^{255}(x - i) = 0$이라는 256차 Constraint이다. 논문은 AIR에서 Constraint의 차수가 높아져도 Verifier 복잡도가 실질적으로 늘지 않고 고차 관계를 효율적으로 수용한다고 설명한다. 그리고 zkEVM이 AIR를 쓰지 않는 이유를 모든 단계에 같은 규칙을 적용하는 AIR의 구조가 불규칙한 EVM Opcode와 맞지 않기 때문이라고 본다. 이 설명에는 문제가 있으며 검토 절에 적었다.

| 항목 | R1CS | PLONKish | AIR |
|---|---|---|---|
| Constraint 형태 | 두 Linear Combination의 곱 | 다항식 등식 | 전이 규칙 |
| Opcode 처리 | 논리를 통째로 삽입 | Selector로 활성화 | 대수적 활성화 |
| Bit, Byte 연산 | Bit 분해 | Lookup Table | Vanishing Polynomial |
| Memory 일관성 | 수동 연결 | Permutation Check | State Transition |
| Recursion | 미지원 | Verifier를 직접 삽입 | 자체 지원 |
| zkEVM 사용 | 없음 | 널리 사용 | 없음 (Zero-Knowledge Virtual Machine(zkVM)에서 사용) |

### 충돌 1의 해결: Constraint Dispatch

Dispatch는 각 행에서 그 행의 Opcode에 해당하는 Constraint만 켜는 장치이다. Circuit에는 모든 Constraint를 미리 정의해 두고, 어떤 Constraint를 켤지는 실행 시점에 정한다.

Dispatch 없이 실행 기록마다 Circuit을 새로 만들면 모든 Opcode의 Constraint를 통째로 넣어야 한다. 논문이 든 규모는 다음과 같다.

- SHA3 호출 50번이면 750만 개이고, Batch 하나가 $2^{24}$에서 $2^{27}$개의 Constraint에 이른다.
- ERC-20 전송 100건이 1억 개에서 10억 개의 Constraint가 되고, 초당 100만 Constraint로 증명해도 100초에서 1,000초가 걸린다.
- Ethereum Block 전체는 1시간에서 4시간이 걸린다.

Dispatch가 있으면 같은 Constraint 논리가 서로 다른 Witness 값에 재사용된다.

**Selector(선택자).** 0 또는 1 값을 가지는 열이다. Opcode마다 Selector 열을 두고, 각 행에서 하나만 1로 둔다. 예시의 Execution Trace에 Selector 열을 붙이면 다음과 같다. 이 표는 설명을 위해 만든 것이다.

| Row | Opcode | $s_{push}$ | $s_{add}$ | $s_{sstore}$ |
|---|---|---|---|---|
| 0 | PUSH1 0x03 | 1 | 0 | 0 |
| 1 | PUSH1 0x04 | 1 | 0 | 0 |
| 2 | ADD | 0 | 1 | 0 |
| 3 | PUSH1 0x00 | 1 | 0 | 0 |
| 4 | SSTORE | 0 | 0 | 1 |

ADD의 Constraint 앞에 $s_{add}$를 곱한다.

$$s_{add}(i) \times (T_a(i) + T_b(i) - T_c(i)) = 0$$

2번째 행에서는 $s_{add} = 1$이므로 $4 + 3 - 7 = 0$을 만족해야 한다. 나머지 행에서는 $s_{add} = 0$이므로 식이 자동으로 0이 된다. Opcode $m$개의 Constraint $C_j$ 전체에 대해 Dispatch는 다음 식으로 표현된다. 각 행에서 Selector가 1인 Constraint만 식에 남는다.

$$\sum_{j=1}^{m} s_j(i) \times C_j(i) = 0$$

**Custom Gate.** 복잡한 연산을 하나의 저차 Constraint로 표현한다. 논문의 예는 JUMPI이며, 분기의 두 경우를 한 식에 담는다. JUMPI는 조건 $T_{cond}(i)$가 1이면 목적지로, 0이면 다음 Instruction으로 간다.

$$s_{jumpi}(i) \times [(1 - T_{cond}(i))(T_{PC}(i+1) - T_{PC}(i) - 1) + T_{cond}(i)(T_{PC}(i+1) - T_{target}(i))] = 0$$

$T_{cond} = 0$이면 앞쪽 항만 남아 $PC$가 1 증가해야 하고, $T_{cond} = 1$이면 뒤쪽 항만 남아 $PC$가 목적지와 같아야 한다.

**Read-Only Memory(ROM) 방식.** Selector 방식은 행 순서대로 실행하므로 분기의 양쪽을 모두 Trace에 넣고 쓰지 않는 쪽을 가려야 한다. Loop도 전부 펼쳐야 한다. ROM 방식은 Program을 "Instruction Address, Opcode" 쌍의 Table로 Commit한다. 예시 Program으로 ROM을 만들면 다음과 같다. EVM의 PC 값을 Address로 쓴 설명용 표이다.

| Address | Instruction |
|---|---|
| 0 | PUSH1 0x03 |
| 2 | PUSH1 0x04 |
| 4 | ADD |
| 5 | PUSH1 0x00 |
| 7 | SSTORE |

각 단계에서 PC 값으로 이 Table을 조회해 실행할 Instruction을 가져온다. PC가 어디로 가든 그 Address의 Instruction을 가져오면 되므로 임의의 Jump가 가능하고, 실제로 실행한 경로만 Trace에 남는다. ROM이 무엇을 실행할지 정하고, Selector가 그 Instruction의 Constraint를 어떻게 강제할지 정한다.

**Control Flow Rewrite.** Bytecode 쪽을 바꾸는 방법도 있다. Selective Branch Rewriting은 Compile 시점에 목적지가 정해지는 Jump만 고정된 전이로 바꾼다. 실행 중에 정해지는 JUMPI는 그대로 Constraint로 검증한다. Bytecode 호환성을 일부 잃는다. Full Control Flattening은 Bytecode를 Basic Block(내부에 Jump가 없는 Opcode 묶음)으로 나누고 `switch(pc)` 형태의 정적 Dispatch로 다시 쓴다. 논문은 이 방식이 Loop를 Compile 시점에 펼치고 조건 분기를 정적으로 정한다고 설명한다. Bytecode 호환성을 잃는다.

| 항목 | Selector-Based | Sparse Activation | ROM-Based |
|---|---|---|---|
| Instruction 출처 | Trace | Trace | ROM |
| Dispatch 기준 | 행 Index | Opcode 열 | PC Lookup |
| Opcode 검증 | Range Check | 정적 Table | ROM Lookup |
| Trace 길이 | 모든 경로 | 모든 경로 | 실행한 경로 (가능) |
| 분기 처리 | 양쪽 Encoding | 양쪽 Encoding | 실행한 쪽만 |
| 논문이 든 예 | Scroll, Polygon | Taiko, Linea | Linea |

Sparse Activation은 Selector 방식의 최적화이며 바로 아래에서 설명한다.

### 충돌 2의 해결: Grouping과 Opcode Decomposition

**Opcode Grouping.** Opcode마다 Selector 열을 두면 대부분 0인 열이 Opcode 수만큼 생긴다. 비슷한 Opcode(ADD, SUB, MUL 등)를 묶어 Constraint를 공유한다. 논문은 140개가 넘는 Opcode를 약 115개 Group으로 묶는 예를 든다. Sparse Activation은 Selector 열들을 Opcode 열 하나로 대체해 Selector Commitment를 1개로 줄인다.

**Opcode Decomposition.** 복잡한 Opcode를 저차 하위 연산으로 쪼갠다. SHA3는 Keccak의 Round 단위로 나눈다.

**Auxiliary Table.** 쪼개기만 하면 중간 상태 열이 Main Trace의 모든 행에 남는다. 그래서 복잡한 계산을 전용 Table로 옮긴다. 논문은 SHA3를 예로 세 구조를 비교한다.

| 구조 | Main Trace에 두는 것 | Constraint |
|---|---|---|
| Monolithic | SHA3의 모든 중간 상태 | 고차 Constraint 하나 |
| Decomposed | SHA3의 모든 중간 상태 | 하위 연산별 저차 Constraint 여러 개 |
| Decomposed + Auxiliary Table | SHA3의 입력과 출력만 | Main Trace와 Auxiliary Table을 잇는 Boundary Constraint |

세 번째 구조에서 Main Trace는 "이 입력의 Hash가 이 출력이다"만 기록한다. 실제 Hash 계산은 Auxiliary Table이 증명한다. Table의 크기는 SHA3를 실제로 호출한 횟수에 맞춘다. 이 기법은 Circuit의 구조만 바꾸고 EVM의 의미는 바꾸지 않는다.

### 충돌 3의 해결: Lookup Argument

Lookup Argument는 Witness 값이 미리 정해 둔 Table 안에 있다는 것을 증명한다.

256-bit 값을 32개 Byte로 쪼개는 예를 다시 보면, Bit 단위로는 Constraint가 289개였다. Lookup을 쓰면 각 Byte가 Table $\{0, 1, \dots, 255\}$ 안에 있다는 Lookup 32개와 재구성 1개로 33개이다. 약 9분의 1이다.

주의할 점이 있다. Lookup은 값이 Table에 있다는 것만 증명한다. Table의 내용이 올바른지는 증명하지 않는다. 예를 들어 "입력, Hash" 쌍을 담은 Table을 쓰려면, 그 쌍들이 올바른 Hash 관계라는 것을 별도의 Circuit이 증명해야 한다.

### 충돌 4의 해결: Permutation Argument와 전용 Table

**Permutation Argument.** 두 값 집합이 순서만 다르고 내용이 같다는 것을 증명한다. 서로 다른 Trace 열 사이의 Copy Constraint(두 위치의 값이 같다는 조건)를 Constraint 논리를 복제하지 않고 표현한다. Stack에서 꺼낸 값이 Opcode가 쓴 값과 같다는 것, Memory에 쓴 값이 나중에 읽은 값과 같다는 것을 이 방법으로 묶는다.

**Memory Table.** Memory 접근을 $(addr, val, op)$ 형태의 기록으로 내보내 별도의 Table에 모은다. 이 Table을 $(addr, timestamp)$ 순으로 정렬하면 같은 Address에 대한 접근이 시간순으로 모인다. 정렬된 Table에서 각 읽기가 같은 Address에 대한 앞선 쓰기와 같은 값을 가지는지 확인하면 된다. Main Trace는 자신의 Memory 접근이 이 Table에 있다는 것만 Lookup으로 증명한다. 이 방식은 Memory의 의미를 바꾸지 않는다.

**Stack 모델.** 논문은 세 가지를 비교한다.

| 방식 | 구조 | 열 수 | 호환성 |
|---|---|---|---|
| Canonical | Stack Slot마다 열 하나 | 1024 | 유지 |
| Read-Only | 각 행에 Stack 최상단 값과, 그 아래 값이 있는 행을 가리키는 Pointer | 2 | 유지 (Type 1과 양립) |
| Register | Stack을 고정된 수의 Register로 대체 | Register 수 (zkSync Era는 16) | 상실 (Type 4) |

Read-Only 방식에서 Push와 Pop은 기존 행을 고치지 않고 새 행을 추가한다. Pointer로 이어진 관계는 Lookup으로 검증한다. Register 방식에서 ADD는 "위 두 값을 꺼내 합을 넣는다"가 아니라 $r_0 = r_1 + r_2$ 같은 명시적 대입이 된다.

### EVM 쪽을 바꾸는 방법: Intermediate Representation(IR)

IR 방식은 EVM의 실행 형태 자체를 바꾼다. EVM 실행을 Static Single Assignment(SSA) 형태로 옮긴다. SSA에서는 각 변수가 한 번만 대입된다.

```
EVM (Stack 기반)          IR (SSA)
PUSH 3                    tmp1 = 3
PUSH 4                    tmp2 = 4
ADD                       tmp3 = tmp1 + tmp2
```

Stack의 깊이와 Push, Pop을 추적하는 Constraint가 필요 없어지고, 값이 만들어진 직후 가까운 행에서 쓰인다. Inlining(함수 호출을 본문으로 대체), Dead Code Elimination(쓰이지 않는 Instruction 제거), Memory Coalescing(연속한 Byte 접근을 Word 접근 하나로 병합) 같은 Compiler 최적화도 적용할 수 있다.

대가는 Trust Model이 바뀐다는 점이다. IR 기반 zkEVM은 원래의 Bytecode가 아니라 IR의 실행을 증명한다. Bytecode에서 IR로 가는 Compiler가 올바른지는 증명 범위 밖에 있다. 논문은 Compiler에 Formal Verification, 결정적 재현 가능성, 또는 Attestation이 필요하다고 지적한다.

### 증명을 합치는 방법: Recursion

Recursive Proof는 증명이 자신의 계산뿐 아니라 다른 증명의 검증까지 함께 증명하는 구성이다. 여러 Batch의 증명을 하나로 합쳐 L1에 제출할 수 있다. Batch $i$의 Execution Trace를 $T_i$, 공개 입력을 $x_i$, zkEVM Circuit을 $C$, Verifier Circuit을 $V$라고 한다.

**Vertical Recursion.** 증명을 일렬로 잇는다. $i$번째 증명은 현재 Trace의 실행과 직전 증명의 검증을 함께 증명한다.

$$C^{rec}_i := [C(T_i, x_i) = 0 \land V(x_{i-1}, \pi_{i-1}) = accept]$$

모든 단계의 Circuit에 Verifier가 들어간다. Verifier를 넣으면 Constraint 수가 약 두 배가 되는 경우가 많다. 깊이는 증명 개수 $r$에 비례한다.

**Horizontal Recursion.** 증명을 Binary Tree로 합친다. 각 Trace의 Base Proof를 독립적으로 만든 뒤 두 개씩 합친다.

$$C_{agg} := [V(x_a, \pi_a) = accept \land V(x_b, \pi_b) = accept]$$

합치는 Circuit에는 $C$가 없고 $V$만 있다. 깊이는 $O(\log r)$이고 Base Proof는 병렬로 만들 수 있다.

$C$의 비용을 $c$, $V$의 비용을 $v$라 하면 논문은 Vertical을 $r \times (c + v)$, Horizontal을 $r \times c + \log_2 r \times v$로 비교한다. Horizontal 쪽 식에는 문제가 있으며 검토 절에 적었다.

## 5. zkEVM 구현체 비교

### 호환성 분류: Type 1부터 Type 4

4장의 기법 중 일부는 EVM의 의미를 유지하고, 일부는 바꾼다. 얼마나 바꾸는지에 따라 zkEVM을 다섯 Type으로 나눈다. 호환성이 높을수록 증명 비용이 크다. 아래 표는 논문의 정의이며, 이 분류의 출처인 Vitalik Buterin의 글과 다른 점은 검토 절에 적었다.

| 항목 | Type 1 | Type 2 | Type 2.5 | Type 3 | Type 4 |
|---|---|---|---|---|---|
| 호환 수준 | Ethereum-Equivalent | EVM-Equivalent | EVM-Complete | Solidity-Compatible | Source-Compatible |
| Opcode 지원 | 전체 | 전체 | 전체 | 일부 | 미지원 |
| Bytecode 실행 | Ethereum과 동일 | EVM과 동일 | 부분적 | 변환 후 실행 | 미지원 |
| Gas 규칙 | Ethereum과 동일 | EVM 호환 | 수정 | 수정 | ZK 전용 |
| Precompile | Ethereum과 동일 | 내부 구현 대체, 출력 동일 | Interface 유지, 내부 재구현 | 일부만 구현 | 미지원 |
| L1 Client 대체 | 가능 | 불가 | 불가 | 불가 | 불가 |
| 기존 개발 도구 지원 | 전체 | 높음 | 제한적 | 부분적 | 전용 도구 |
| Prover 비용 | 최대 | 높음 | 중간 | 낮음 | 최소 |
| 논문이 든 예 | Taiko | Polygon zkEVM | Scroll | Linea | zkSync Era |

4장의 기법이 Type에 주는 영향을 논문의 서술대로 모으면 다음과 같다.

| 기법 | EVM 의미 | Type에 주는 영향 |
|---|---|---|
| Opcode Decomposition, Auxiliary Table, Memory Table, Read-Only Stack | 유지 | 없음 (논문이 명시) |
| Selective Branch Rewriting | Bytecode 일부 변경 | 논문은 Type 2.5로 본다 |
| Full Control Flattening | Bytecode 호환 상실 | Type 3 또는 Type 4 |
| IR 기반 Rewrite | IR의 실행을 증명 | Type 1과 2에는 부적합. Scroll은 Type 2.5, Linea는 Type 3, zkSync Era는 Type 4 |
| Register 기반 Stack | Stack 의미 상실 | Type 4 |

### 논문의 종합 비교

| Project | Proof System | Type | Recursion | IR | Opcode Decomposition | Stack | Memory | Control Flow |
|---|---|---|---|---|---|---|---|---|
| Taiko | SNARK | Type 1 | 없음 | 없음 | 사용 | Column | Inline Constraint | Selector-Based |
| Polygon | SNARK | Type 2 | Horizontal | 없음 | 사용 | Column | Permutation Table | Selector-Based |
| Scroll | SNARK | Type 2.5 | Horizontal | Opcode-IR | 사용 | Column | Inline Constraint | Selector-Based |
| Linea | SNARK | Type 3 | Vertical | ZK-IR | 사용 | ROM | Permutation Table | ROM-Based |
| zkSync | SNARK | Type 4 | Horizontal | ZK-IR | 미사용 | Flattened | Permutation Table | Static Flattening |
| Cairo | STARK | zkVM | Vertical | Native IR | 미사용 | AIR 기반 Address-Value 쌍 | Segment-Offset | PC-Based |
| Miden | STARK | zkVM | Vertical | Native IR | 미사용 | AIR 기반 Register | Flat Memory | PC-Based |
| RISC Zero | Hybrid | zkVM | Vertical | Native IR | 미사용 | Native CPU Stack | Byte-Addressable | PC-Based |

논문은 RISC Zero만 STARK 방식의 AIR와 Recursive SNARK Wrapper를 결합한 Hybrid로 분류한다.

### zkVM과의 차이

zkVM은 EVM과 무관한 자체 Instruction Set을 실행한다. EVM과 비슷한 동작은 Solidity를 zkVM Program으로 옮기거나, EVM Interpreter를 zkVM 위에서 돌려서 얻는다. 논문은 이 구조의 Trust Model을 세 계층으로 설명한다.

| 계층 | 역할 | 증명으로 보장되는가 |
|---|---|---|
| Compiler, Transpiler | Solidity나 Yul을 zkVM Program으로 변환 | 아니다 |
| Execution Runtime | zkVM Instruction을 해석하고 Trace를 생성 | 아니다 |
| Constraint System | Trace가 zkVM 규칙을 따르는지 증명 | 그렇다 |

논문은 zkEVM이 EVM의 의미를 Constraint로 Encoding하므로 의미 위반이 증명 단계에서 걸러진다고 설명한다. zkVM의 증명은 "zkVM Instruction이 올바르게 실행되었다"만 보장한다. Compiler나 Runtime에 Bug가 있으면 잘못된 계산에 대해서도 유효한 증명이 나온다.

- Cairo: AIR 기반이다. Warp가 Solidity를 Cairo Assembly로 옮겼다.
- Miden VM: AIR 기반 Stack Machine이다. 64-bit Field 원소를 다루고 Gas 계산이 없다.
- RISC Zero: Low Level Virtual Machine(LLVM)으로 Compile한 RISC-V Binary의 실행을 증명한다. Ethereum Execution Client인 Reth를 그 위에서 실행한다.

논문은 세 zkVM을 Type 1부터 4의 범위 밖에 둔다.

## 6. 논문의 나머지 내용

### 응용

- Cryptographic Finality: L1에서 증명이 검증되면 L2 State의 올바름이 확정된다. 다만 L1 Block 자체의 Finality(약 12.8분)는 별도로 기다려야 하므로 Finality가 두 단계가 된다.
- Cross-Chain Bridge: L2에서 L1로 가는 메시지를 증명의 공개 입력에 포함한다. Relay나 Fraud Window 없이 L1 Contract가 처리한다.
- Verifiable Exploit Disclosure: 공격 경로를 공개하지 않고 공격이 가능하다는 것만 증명한다. 논문은 대체로 이론 단계라고 밝힌다.
- L1 Proof-Based Validation: Block 제안자가 실행 증명을 제출하고 Node는 재실행 없이 검증한다. 논문은 증명 지연 시간을 장벽으로 든다.
- Private Decentralized Finance(DeFi) Compliance: 규제 준수 여부만 증명한다. 현재 zkEVM은 비공개 Witness Data를 지원하지 않아 이론 단계라고 밝힌다.

### 미해결 문제

논문은 일곱 영역이라고 밝히고 여덟 항목으로 서술한다. 성능 영역에 해당하는 항목이 둘(증명 지연 시간, Hardware 가속)이다.

1. 증명 지연 시간: 논문은 Batch 증명에 10초에서 70초, 단일 Block에 최소 50초가 걸린다고 적는다.
2. Hardware 가속: Multi-Scalar Multiplication(MSM)과 Number-Theoretic Transform(NTT)이 계산 시간의 70%에서 80%를 차지한다.
3. Formal Verification: 증명 시스템은 Constraint가 만족되었는지만 검증한다. 그 Constraint가 EVM 동작을 올바르게 구현했는지는 검증하지 않는다.
4. Hybrid Model: 논문은 zkEVM의 증명 비용이 범용 zkVM의 10배에서 100배이고, zkVM 안에 EVM Interpreter를 넣은 초기 시도는 1,000배의 비용이 든다고 적는다. Storage와 암호 연산은 전용 Constraint로, 나머지 계산은 zkVM으로 처리하는 구조가 연구되고 있다.
5. Benchmark 표준 부재: 공개된 비교는 자체 보고 수치이고 Hardware와 Batch 구성이 빠져 있어 재현할 수 없다.
6. Prover 탈중앙화: 주요 L2에서 단일 운영자가 증명을 생성한다. 안전성이 아니라 Liveness에 영향을 준다.
7. Privacy: 현재 zkEVM은 Transaction Data를 전부 On-Chain에 공개한다.
8. L2 사이의 Interoperability: 서로 다른 Type의 zkEVM 사이에는 증명을 합치는 표준이 없다.

## 검토에서 확인한 문제

### 논문 안에서 서로 맞지 않는 서술

**Linea의 Type.** 분류 표와 종합 비교 표, 대부분의 본문은 Linea를 Type 3으로 둔다. Selective Branch Rewriting을 설명하는 부분에서는 이 방식을 쓰는 Linea가 Type 2.5에 해당한다고 적는다.

**Linea의 Opcode 호환성.** IR을 설명하는 부분에서는 Linea가 Solidity를 IR로 Compile하고 Opcode Equivalence를 깬다고 적는다. 종합 비교를 설명하는 부분에서는 Linea가 EVM Bytecode를 변환하며 Opcode 수준의 Fidelity를 유지한다고 적는다.

**Scroll의 Opcode 호환성.** IR을 설명하는 부분에서는 "Partial Opcode Fidelity"라고 적고, 종합 비교를 설명하는 부분에서는 "Full Opcode Fidelity"라고 적는다. Rewrite 분류 표는 IR 기반 Rewrite가 Bytecode Fidelity와 Opcode Fidelity를 모두 잃는다고 표시하면서 Scroll을 예로 든다.

**Stack 모델.** 결론은 Linea가 IR로 Stack 연산을 Register 기반 실행으로 바꾼다고 적는다. 본문에서 Register 방식의 예는 zkSync Era이고, Linea의 명세는 Read-Only Stack의 출처로 인용된다. 종합 비교 표는 Linea를 "ROM", zkSync를 "Flattened"로 표기한다. 또 Rewrite 분류 표는 Stack Flattening의 예로 Polygon과 Scroll을 드는데, 종합 비교 표는 두 Project의 Stack을 Slot마다 열을 두는 "Column"으로 표기한다.

**Taiko의 Dispatch.** Dispatch 비교 표는 Taiko를 Sparse Activation의 예로 든다. 종합 비교 표와 그 설명은 Taiko를 Binary Selector를 쓰는 Selector-Based로 분류한다.

**L1 검증에 필요한 증명 시간.** 응용 부분은 증명 시간이 12초 미만이 되면 L1 Proof-Based Validation이 가능하다고 적는다. 미해결 문제 부분은 같은 목적에 1초 미만의 증명이 필요하다고 적는다.

**SNARK 증명 크기.** 배경 부분은 SNARK 증명이 400 byte에서 1KB의 상수 크기라고 적는다. Recursion 비용 부분은 Aggregation 결과로 43KB의 SNARK가 나온다고 적는다.

**Opcode 수.** 대부분의 본문은 140개가 넘는다고 적는다. PLONKish의 한계를 설명하는 부분은 수백 개라고 적는다.

**Type 4와 zkVM의 경계.** 논문은 Type 4를 "자체 Instruction Set을 가진 zkVM에 Solidity를 Compile하는 방식"으로 정의한다. 한편 Solidity를 Transpile하는 zkVM은 Bytecode, Opcode, Source 수준의 호환성이 모두 없다고 적고 Type 1부터 4의 범위 밖에 둔다. 두 범주를 가르는 기준이 제시되지 않는다. 이 분류의 출처인 [Vitalik Buterin의 글](https://vitalik.eth.limo/general/2022/08/04/zkevm.html)은 Solidity를 Cairo로 옮기는 Warp가 StarkNet을 사실상 Type 4로 만든다고 적는다.

### 논문의 식에서 도출되는 문제

아래 두 항목은 논문의 식과 수치만으로 계산한 결과이다.

**Horizontal Recursion의 비용 식.** 논문은 총 비용을 $r \times c + \log_2 r \times v$로 적는다. $\log_2 r$은 Tree의 계층 수이지 Aggregation Node의 수가 아니다. Leaf가 $r$개인 Binary Tree에는 내부 Node가 $r - 1$개 있고, 논문의 정의대로 각 Node가 Verifier를 두 번 포함하면 Verifier 비용의 합은 $2(r - 1) \times v$이다. 따라서 총 작업량은 $r \times c + 2(r-1) \times v$이다.

논문의 예시 값 $c = 2^{20}$, $v = 2^{18}$에 $r = 1024$를 넣으면 다음과 같다.

| 방식 | 식 | 값 ($2^{20}$ 단위) |
|---|---|---|
| Vertical | $r(c + v)$ | 1280 |
| Horizontal (논문의 식) | $rc + \log_2 r \times v$ | 1026.5 |
| Horizontal (Node 수로 계산) | $rc + 2(r-1)v$ | 1535.5 |

총 작업량으로는 Horizontal 방식이 Vertical 방식보다 크다. Horizontal 방식의 이점은 총 작업량이 아니라 깊이가 $O(\log r)$이라는 점과 Base Proof를 병렬로 만들 수 있다는 점이다. 논문도 이 두 가지는 따로 언급한다.

**AIR의 대수적 활성화.** $(T_{op}(i) - ADD)^{p-1}$은 차수가 $p - 1$인 식이다. 논문의 Parameter $p \approx 2^{256}$, $\ell \approx 2^{20}$을 그대로 쓰면 이 Constraint를 Trace 다항식에 합성한 다항식의 차수는 약 $2^{276}$이다. 두 가지 문제가 생긴다.

- 논문이 Soundness의 근거로 쓰는 오류 확률의 상한은 차수를 $p$로 나눈 값이다. 차수가 $p$보다 크면 이 상한은 1을 넘으므로 아무것도 보장하지 않는다.
- 평가 점은 $\mathbb{F}_p$의 원소이므로 $p$개를 넘을 수 없다. 차수가 $p$ 이상인 다항식은 평가값으로 결정되지 않는다.

즉 이 식은 원리를 보이는 예로는 성립하지만 실제 Constraint로는 쓸 수 없다. 논문은 AIR에서 Constraint의 차수가 높아져도 Verifier 복잡도가 실질적으로 늘지 않고 고차 관계를 효율적으로 수용한다고 설명하는데, 이 예는 그 설명과 맞지 않는다. STARK에서 Constraint 차수가 Prover의 평가 영역 크기를 키운다는 점은 일반적으로 알려진 내용이지만, 이 글에서 별도 출처로 확인하지는 않았다.

### 외부 자료와 다른 서술

**Type의 정의.** 논문은 분류의 출처로 [Vitalik Buterin의 글](https://vitalik.eth.limo/general/2022/08/04/zkevm.html)을 인용하지만 정의가 다르다.

| Type | 원문의 정의 | 논문의 정의 |
|---|---|---|
| Type 2 | State Tree, Block 구조 같은 바깥쪽 자료 구조만 다르다 | Precompile의 내부 구현을 바꾸고 일부 Gas 규칙을 생략할 수 있다 |
| Type 2.5 | 증명하기 어려운 연산의 Gas 비용만 올린다 | Precompile은 Interface만 유지하고 Bytecode 호환은 부분적이다 |
| Type 3 | "Almost EVM-Equivalent". Precompile처럼 구현이 어려운 기능 일부를 뺀다 | "Solidity-Compatible". Opcode의 일부만 구현하고 Bytecode를 Compiler가 변환한다 |

원문(2022년)은 Scroll과 Polygon을 당시 Type 3으로 두고 Type 2를 목표로 한다고 적었다. Linea는 Type 2 zkEVM으로 소개되고([MetaMask 문서](https://docs.metamask.io/services/reference/linea/), [Consensys](https://consensys.io/zkevm)), Type 1을 Roadmap의 목표로 둔다([Linea Community](https://community.linea.build/t/linea-product-roadmap-update/10607)). 논문은 Linea를 Opcode의 일부만 구현하는 Type 3으로 분류한다.

**Proof System 분류.** 논문은 종합 비교 표에서 다섯 zkEVM을 모두 SNARK로 분류하고, STARK와 SNARK Wrapper를 결합한 구조는 표 안에서 RISC Zero뿐이라고 적는다. 배경 부분에서는 일부 zkEVM이 STARK 증명과 SNARK 압축을 결합한 방식을 시도한다고 언급하지만, 어느 구현체인지는 밝히지 않는다. 두 구현체의 공식 자료는 이와 다르다.

- Polygon zkEVM의 zkProver는 Polynomial Identity Language(PIL) 기반의 PIL-STARK로 STARK 증명을 만들고, Recursion을 거친 뒤 마지막에 SNARK로 변환한다([Polygon 문서](https://docs.polygon.technology/zkEVM/architecture/zkprover/stark-recursion)). 문서는 zkProver가 Arithmetic Circuit Model이 아니라 State Machine Model을 따른다고 설명한다. [L2BEAT](https://www.l2beat.com/zk-catalog/zkprover)는 이를 Goldilocks Field 위의 STARK와 FFLONK 최종 Wrap으로 정리한다.
- zkSync Era의 Boojum은 STARK 기반 Proof System이면서 PLONK 방식의 Arithmetization을 쓴다([zkSync 발표](https://zksync.mirror.xyz/HJ2Pj45EJkRdt5Pau-ZXwkV2ctPx8qFL19STM5jdYhc)). FRI 기반 Commitment를 쓰고 마지막에 Kate-Zaverucha-Goldberg(KZG) 기반 SNARK로 감싼다([L2BEAT](https://l2beat.com/zk-catalog/boojum)).

두 구현체 모두 STARK 증명을 SNARK로 감싸는 구조이다. 논문은 이 구조를 RISC Zero에만 Hybrid로 표기한다. 또한 Boojum의 사례는 Arithmetization의 종류(PLONKish, AIR)와 Commitment 방식(KZG, FRI)이 서로 독립된 선택임을 보여 준다. 논문은 PLONKish를 KZG와, AIR를 FRI와 묶어서 설명한다.

**Polygon zkEVM의 Dispatch.** 논문은 Polygon을 Selector-Based로 분류하고 ROM-Based의 예로는 Linea만 든다. Polygon 문서는 Prover의 입력으로 [zkEVM의 ROM을 기술하는 파일](https://docs.polygon.technology/zkEVM/architecture/zkprover/stark-recursion/proof-generation-phase)을 들고, L2BEAT는 zkProver가 zkASM이라는 Instruction Set 위에서 EVM Transaction의 실행을 증명한다고 설명한다.

**Cairo의 Field와 구조.** 논문은 Cairo가 64-bit Prime Field를 쓴다고 적는다. Cairo VM의 Field는 $P = 2^{251} + 17 \times 2^{192} + 1$로 정의된다([Starknet 문서](https://docs.starknet.io/documentation/architecture_and_concepts/Cryptography/p-value/)). 또 논문은 "Cairo의 Stack"이라고 표현하지만, Cairo의 Machine Model은 pc, ap, fp 세 Register를 가진 CPU 구조이다([관련 논문](https://arxiv.org/pdf/2501.15002)).

**zkSync Era의 Control Flow.** 논문은 zkSync Era를 Full Control Flattening의 예로 들고, Loop를 Compile 시점에 펼치며 조건 분기를 정적으로 정한다고 설명한다. EraVM 문서는 EraVM에 Jump Instruction과 Flag에 따라 실행 여부가 정해지는 조건부 Instruction이 있다고 설명한다([ZKsync 문서](https://docs.zksync.io/build/developer-reference/era-vm)). Compiler 문서에는 Loop를 계속할지 정하는 [조건부 Jump의 예](https://docs.zksync.io/zksync-protocol/compiler/specification/instructions/evm/environment)가 있다. 또 논문은 EraVM이 Stack을 Register로 완전히 대체한다고 적지만, 같은 문서는 EraVM이 Register 16개와 함께 주소로 접근하는 Stack 영역을 가진다고 설명한다.

**증명 지연 시간.** 논문은 단일 Ethereum Block의 증명에 최소 50초가 걸리고, 12초 미만의 증명은 미래의 돌파구가 필요하다고 적는다. 논문 제출 전인 2025년 5월에 Succinct는 SP1 Hypercube가 Mainnet Block 10,000개 중 93%를 12초 안에 증명했다고 발표했다([The Block](https://www.theblock.co/post/355013/succinct-introduces-zkvm-sp1-hypercube-claims-real-time-ethereum-proving)). 이 실험은 Graphics Processing Unit(GPU) 약 200대를 사용했다. 2025년 10월에는 Brevis가 Pico Prism으로 99.6%를 12초 안에 증명했다고 발표했다([Cointelegraph](https://cointelegraph.com/news/pico-prism-proves-99-eth-blocks-real-time-10k-tps-on-l1-comes-closer?rand=6792)). 두 수치는 모두 개발사의 자체 발표이다. Vitalik Buterin은 SP1 Hypercube의 결과가 평균적인 경우의 성능이고 최악의 경우의 성능은 아니라고 지적했다([CryptoSlate](https://cryptoslate.com/ethereum-community-celebrates-real-time-zk-proof-milestone-years-ahead-of-schedule/)). 두 System은 모두 zkVM이다.

### 논문이 다룬 구현체의 현재 상태

논문은 다섯 구현체를 "Production zkEVM"으로 다루지만, 그중 셋은 논문이 설명한 Constraint 수준 설계를 더는 쓰지 않거나 운영을 종료했다.

- Scroll은 2025년 4월 Euclid Upgrade에서 halo2 Circuit을 폐기하고 OpenVM 기반 Prover로 옮겼다([Scroll 문서](https://docs.scroll.io/en/technology/overview/scroll-upgrades/euclid-upgrade)). 논문 제출보다 앞선 시점이다.
- Taiko는 RISC Zero, SP1, Software Guard Extensions(SGX)를 쓰는 Multi-Proof 구조이다. Prover 저장소는 이전의 zkEVM Circuit이 폐기되었다고 밝힌다([Raiko](https://www.github.com/taikoxyz/raiko)).
- Polygon zkEVM Mainnet Beta는 2026년 7월에 Sequencer 운영을 종료했다([Polygon](https://www.polygon.technology/polygon-zkevm)). 종료 계획은 2025년에 공지되었다([Polygon Forum](https://forum.polygon.technology/t/sunsetting-polygon-zkevm-mainnet-beta-in-2026/21020)).

Scroll과 Taiko는 논문이 "EVM을 Emulation하는 zkVM"으로 분류한 구조, 즉 범용 zkVM 위에서 EVM 실행 Program을 증명하는 방식으로 옮겼다. 따라서 논문의 종합 비교 표는 각 Project의 현재 구조가 아니라 자체 zkEVM Circuit을 쓰던 시기의 설계에 대한 정리로 읽어야 한다. 이 문장은 위 사실에서 내린 해석이다.

## 정리

이 논문의 가치는 "EVM의 어떤 특징이 Circuit의 어떤 요구와 부딪히고, 어떤 기법이 그것을 푸는가"를 한 틀로 설명하는 데 있다. Selector, Lookup, ROM, Auxiliary Table, Memory Table, Read-Only Stack, IR에 대한 설명은 개념을 익히는 데 쓸 수 있다.

구현체별 분류는 그대로 인용하기 어렵다. 같은 Project에 대한 서술이 논문 안에서 엇갈리고, Proof System과 Type 분류가 공식 자료와 다르며, 대상 구현체 다수가 이후 구조를 바꾸었다. 구현체에 대한 사실은 각 Project의 문서로 다시 확인해야 한다.
