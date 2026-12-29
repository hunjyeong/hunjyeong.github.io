---
title: "Digital Signature"
date: 2026-12-23 04:00:00 +0900
categories: [Cryptography]
tags: [Cryptography, Digital Signature]
math: true
---

>
> 1. [Symmetric-key & Asymmetric-key Cryptography (Public-key Cryptography)]({% post_url Cryptography/2026-12-23-Symmetric-Asymmetric-Key-Cryptography %})
> 2. [RSA (Rivest-Shamir-Adleman)]({% post_url Cryptography/2026-12-23-RSA %})
> 3. [Hash Function]({% post_url Cryptography/2026-12-23-Hash-Function %})
> 4. [MAC (Message Authentication Code)]({% post_url Cryptography/2026-12-23-MAC %})
> 5. **Digital Signature**
> 6. [ECDSA (Elliptic Curve Digital Signature Algorithm)]({% post_url Cryptography/2026-12-23-Elliptic-Curve-Digital-Signature-Algorithm %})

<br />

## TL;DR

- Digital Signature(전자서명)는 개인키로 메시지에 대한 서명을 만들고, 대응하는 공개키로 그 서명을 검증하는 공개키 기술이다.

- 세 알고리즘으로 구성된다: 키 생성(KeyGen), 서명 생성(Sign), 서명 검증(Verify).

- 제공하는 성질은 무결성, 출처 인증이고, 부인 방지를 지원한다. 기밀성은 제공하지 않는다.

- MAC과의 차이: MAC은 생성과 검증에 같은 비밀키를 쓴다. 전자서명은 서명자만 개인키로 서명을 만들 수 있고, 공개키를 가진 누구나 검증할 수 있다.

- 조건: 검증자는 공개키가 실제 서명자의 것인지 확인해야 하고, 서명자는 개인키를 안전하게 관리해야 한다.

- 대표 알고리즘은 RSA-PSS, ECDSA, EdDSA, Schnorr다.

## Why Digital Signature?

MAC은 무결성과 메시지 인증을 제공하지만 두 가지 한계가 있다.

- 송신자와 수신자가 비밀키를 미리 공유해야 한다.

- 양쪽이 같은 키를 가지므로 누가 만든 메시지인지 제3자에게 증명할 수 없다(부인 방지 불가).

필요한 것은 메시지를 만든 사람만 생성할 수 있고, 누구나 검증할 수 있는 값이다. 서명 생성과 검증에 서로 다른 키를 쓰면 가능하다.

## What is a Digital Signature?

**Digital Signature**(전자서명)는 개인키로 메시지에 대한 서명을 생성하고, 대응하는 공개키로 서명의 유효성을 검증하는 암호 기술이다.

- **Private Key**(개인키): 서명 생성에 사용한다. 서명자만 보관한다.

- **Public Key**(공개키): 서명 검증에 사용한다. 검증자에게 공개한다.

이 글에서 "전자서명"은 Digital Signature를 가리킨다. 법률 용어인 전자서명(Electronic Signature)과의 차이는 아래에서 따로 정리한다.

### 제공하는 성질

| **성질** | **설명** |
| --- | --- |
| Integrity(무결성) | 서명 이후 메시지가 변경되면 검증에 실패한다. |
| Authentication(인증) | 해당 공개키에 대응하는 개인키로 만든 서명인지 검증한다. |
| Non-repudiation(부인 방지) | 서명을 제3자도 검증할 수 있으므로, 서명자가 서명 사실을 부인하기 어렵다. |

조건: 위 성질은 다음 두 가지를 전제로 한다.

- 공개키가 실제 서명자의 것임이 확인되어야 한다. 공격자의 공개키를 Alice의 것으로 잘못 알고 있으면 공격자의 서명이 검증을 통과한다. 공개키와 소유자의 관계는 디지털 인증서와 Public Key Infrastructure(공개키 기반 구조, PKI) 또는 신뢰할 수 있는 별도 경로로 확인한다.

- 개인키가 안전하게 관리되어야 한다. 개인키가 유출되면 공격자가 만든 서명과 원래 서명자가 만든 서명을 구분할 수 없다.

### 제공하지 않는 것

- 기밀성: 메시지는 평문 그대로 전송된다.

- 재전송 방지: 유효한 메시지와 서명을 그대로 다시 보내면 검증을 통과한다. 메시지에 일련번호나 논스를 포함해 서명하고 수신자가 중복을 확인해야 한다.

- 전송자와 시점: 서명은 Alice가 직접 전송했다는 사실이나 메시지가 방금 만들어졌다는 사실을 보장하지 않는다.

- 서명자의 의도: 서명은 서명된 바이트열에 대해서만 유효하다. 서명자가 화면에서 본 내용과 실제로 서명한 데이터가 다르면, 서명은 유효하지만 서명자의 의도와 다르다.

## How Digital Signature Works

전자서명은 세 알고리즘으로 구성된다.

**Step 1. Key Generation(키 생성)**

Alice가 서명용 키 쌍을 생성한다. 개인키 $sk$는 자신만 보관하고 공개키 $pk$는 공개한다.

$$ (sk, pk) \leftarrow \mathrm{KeyGen}() $$

**Step 2. Signature Generation(서명 생성)**

Alice가 개인키로 메시지 $M$에 대한 서명 $\sigma$를 만들고, 메시지와 서명을 Bob에게 보낸다.

$$ \sigma \leftarrow \mathrm{Sign}(sk, M) $$

$$ \text{Alice} \rightarrow \text{Bob} : (M, \sigma) $$

**Step 3. Signature Verification(서명 검증)**

Bob이 Alice의 공개키, 받은 메시지, 서명을 넣어 검증한다. 결과는 유효 또는 유효하지 않음이다.

$$ \mathrm{Verify}(pk, M, \sigma) \in \{\text{valid}, \text{invalid}\} $$

```mermaid
flowchart TB
    subgraph A["Alice (서명자)"]
        M["Message"] --> S["Sign"]
        SK["Alice의 Private Key"] --> S
        S --> SIG["Signature"]
    end
    M --> V
    SIG --> V
    subgraph B["Bob (검증자)"]
        PK["Alice의 Public Key"] --> V["Verify"]
        V --> R{"검증 결과"}
        R --> T["Valid"]
        R --> F["Invalid"]
    end
```

- Correctness: 정상적으로 생성한 키 쌍과 서명에 대해 $\mathrm{Verify}(pk, M, \mathrm{Sign}(sk, M))$은 항상 valid다.

- 요구되는 안전성: 공격자가 원하는 메시지들의 서명을 얼마든지 받아 볼 수 있더라도, 개인키 없이는 새로운 메시지에 대한 유효한 서명을 만들 수 없어야 한다.

- 검증은 메시지를 복원하는 과정이 아니다. 검증자는 메시지를 따로 입력해야 한다.

### Hash-then-Sign

RSA-PSS, ECDSA 같은 서명 알고리즘은 메시지 전체가 아니라 메시지의 해시값에 서명 연산을 적용한다.

- 이유: 공개키 연산이 다룰 수 있는 입력 크기가 제한되어 있고, 긴 메시지를 그대로 처리하면 느리다. 해시값은 길이가 고정되어 있다.

- 조건: 해시 함수의 충돌 저항성이 필요하다. 해시값이 같은 두 메시지가 있으면 한 메시지의 서명이 다른 메시지에도 유효하다. 2008년에는 MD5 충돌을 이용해 위조한 인증 기관 인증서가 시연되었다.

주의: 전자서명을 "해시값을 개인키로 암호화하고 공개키로 복호화하는 것"이라고 설명하면 부정확하다. RSA에서는 서명과 복호화의 기본 수학 연산이 같지만 인코딩과 검사 절차가 다르다. ECDSA, EdDSA, Schnorr는 암호화와 복호화 연산을 쓰지 않는다.

## MAC과 Digital Signature

| **구분** | **MAC** | **Digital Signature** |
| --- | --- | --- |
| 기반 | 대칭키 | 공개키 |
| 생성에 쓰는 키 | 공유 비밀키 | 서명자의 개인키 |
| 검증에 쓰는 키 | 공유 비밀키 | 서명자의 공개키 |
| 생성할 수 있는 사람 | 키를 공유한 모든 당사자 | 서명자 |
| 검증할 수 있는 사람 | 키를 공유한 당사자 | 공개키를 가진 누구나 |
| 부인 방지 | 제공하지 않음 | 지원 |
| 속도와 크기 | 빠르고 태그가 짧음 | 느리고 서명이 김 |

## Electronic Signature와 Digital Signature

한국어 "전자서명"은 두 가지 뜻으로 쓰인다.

| **구분** | **Electronic Signature** | **Digital Signature** |
| --- | --- | --- |
| 성격 | 법률상 개념 | 암호 기술 |
| 범위 | 전자적 형태의 서명 전반 | 공개키 암호 기반의 서명 |
| 구현 방식 | 자필 서명 이미지, 터치스크린 서명, 본인 인증과 동의 기록, Digital Signature 등 | RSA-PSS, ECDSA, EdDSA 등 |
| 암호학적 무결성 검증 | 구현 방식에 따라 다름 | 제공 |

- 「전자서명법」 제2조 제2호는 전자서명을 "서명자의 신원"과 "서명자가 해당 전자문서에 서명하였다는 사실"을 나타내는 데 이용하기 위하여 전자문서에 첨부되거나 논리적으로 결합된 전자적 형태의 정보로 정의한다. 특정 기술을 요구하지 않는다.

- 암호학 문서에서는 Digital Signature를 보통 "전자서명"으로 옮긴다. "디지털 서명"이라고도 한다.

- Digital Signature는 Electronic Signature를 구현하는 암호학적 방법 중 하나다.

## 특징, 장점, 단점

### 특징

- 서명은 메시지마다 다르다. 한 메시지의 서명을 다른 메시지에 붙이면 검증에 실패한다.

- 서명 알고리즘은 결정적인 것과 확률적인 것이 있다. RSASSA-PKCS1-v1_5와 EdDSA는 같은 메시지에 같은 서명을 만들고, RSA-PSS와 난수 $k$를 쓰는 ECDSA는 서명할 때마다 값이 달라진다.

- 암호화용 키 쌍과 서명용 키 쌍은 분리한다.

### 장점

- 비밀키를 미리 공유하지 않아도 된다.

- 공개키를 가진 누구나 검증할 수 있다.

- 서명 사실을 제3자에게 입증할 수 있어 부인 방지를 지원한다.

### 단점

- MAC보다 연산이 느리고 서명이 길다.

- 공개키와 소유자의 관계를 확인하는 절차가 필요하다.

- 개인키가 유출되면 공격자가 서명자 이름으로 유효한 서명을 만든다. 블록체인에서는 개인키가 곧 자산에 대한 통제권이다.

- RSA, ECDSA, EdDSA, Schnorr는 양자 컴퓨터의 Shor 알고리즘에 취약하다.

## 대표적인 알고리즘

| **알고리즘** | **관련 수학 문제** | **서명 크기** | **비고** |
| --- | --- | --- | --- |
| RSA-PSS | 소인수분해 | 256바이트(2048비트 키) | RFC 8017, FIPS 186-5. 솔트를 쓰는 확률적 서명 |
| RSASSA-PKCS1-v1_5 | 소인수분해 | 256바이트(2048비트 키) | 결정적 서명. 호환용. 인증서에서 널리 사용 |
| ECDSA | 타원곡선 이산로그 | 64바이트(P-256, secp256k1) | FIPS 186-5. Bitcoin, Ethereum |
| EdDSA | 타원곡선 이산로그 | 64바이트(Ed25519) | RFC 8032, FIPS 186-5. Solana |
| Schnorr (BIP-340) | 타원곡선 이산로그 | 64바이트 | Bitcoin Taproot |
| ML-DSA | 격자 | 2,420바이트(ML-DSA-44) | NIST 양자내성 표준(FIPS 204) |
| SLH-DSA | 해시 함수 | 7,856바이트(SLH-DSA-SHA2-128s) | NIST 양자내성 표준(FIPS 205) |

- DSA: FIPS 186-5(2023년)에서 서명 생성 용도로는 더 이상 승인되지 않는다. 이전에 만든 서명의 검증에만 쓸 수 있다.

- ECDSA의 서명 크기는 $r$, $s$ 두 값을 이어 붙인 길이다. 인코딩 방식에 따라 실제 길이는 달라진다.

## 사용 사례

- TLS: 인증 기관이 인증서에 서명하고, 서버는 핸드셰이크에서 서명으로 자신이 인증서의 개인키를 가지고 있음을 증명한다.

- 코드 서명: 배포한 소프트웨어가 변조되지 않았고 배포자가 만든 것임을 검증한다.

- JWT: RS256, PS256(RSA), ES256(ECDSA), EdDSA

- 블록체인: 트랜잭션에 계정 소유자의 개인키로 서명한다. 노드는 서명을 검증해 계정 소유자가 승인한 트랜잭션인지 확인한다.

    - Ethereum의 서명 대상에는 계정 논스와 체인 ID(EIP-155)가 들어 있다. 같은 서명을 다시 제출하거나 다른 체인에 제출하는 재전송을 막는다.

    - 서명한 뒤 금액이나 수신 주소를 바꾸면 기존 서명은 검증에 실패한다.

## Summary

### Hash, MAC, Digital Signature 비교

| **구분** | **Hash** | **MAC** | **Digital Signature** |
| --- | --- | --- | --- |
| 기반 | 해시 함수 | 대칭키 | 공개키 |
| 생성에 필요한 키 | 없음 | 공유 비밀키 | 개인키 |
| 검증에 필요한 키 | 없음 | 공유 비밀키 | 공개키 |
| 무결성 | 신뢰할 수 있는 기준 해시값이 있을 때 | 제공 | 제공 |
| 메시지 출처 인증 | 제공하지 않음 | 제공(키를 공유한 당사자 사이에서) | 제공 |
| 부인 방지 | 제공하지 않음 | 제공하지 않음 | 지원 |
| 제3자의 검증 | 해시값 비교만 가능 | 불가능 | 가능 |
| 기밀성 | 제공하지 않음 | 제공하지 않음 | 제공하지 않음 |
| 재전송 방지 | 제공하지 않음 | 제공하지 않음 | 제공하지 않음 |
| 대표 알고리즘 | SHA-256, SHA3-256 | HMAC, CMAC | RSA-PSS, ECDSA, EdDSA |

### 검증 예시

메시지 `민수에게 1만 원 송금`에 대해 SHA-256 해시값, HMAC-SHA-256 태그, ECDSA(P-256) 서명을 만든 뒤, 아래 세 메시지를 각각 검증한 결과다.

| **검증 대상** | **원본 해시값과 비교** | **기존 태그 검증** | **기존 서명 검증** |
| --- | --- | --- | --- |
| `민수에게 1만 원 송금` | 일치 | 성공 | 성공 |
| `민수에게 10만 원 송금` | 불일치 | 실패 | 실패 |
| 원본 메시지를 그대로 재전송 | 일치 | 성공 | 성공 |

세 방식 모두 변조는 탐지하지만 재전송은 탐지하지 못한다.

### 개념 정리

- Hash: 키 없이 메시지의 변경 여부를 확인하는 데 쓰는 기반 기술

- MAC: 공유 비밀키로 메시지를 인증하는 대칭키 기술

- Electronic Signature: 전자적 형태의 서명을 포괄하는 법률상 개념

- Digital Signature: 공개키 암호로 서명을 생성하고 검증하는 암호 기술

- ECDSA: 타원곡선 암호에 기반한 Digital Signature 알고리즘

## References

- [NIST FIPS 186-5, Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)

- [RFC 8017, PKCS #1 v2.2](https://www.rfc-editor.org/rfc/rfc8017.html)

- [RFC 8032, EdDSA](https://www.rfc-editor.org/rfc/rfc8032.html)

- [NIST FIPS 204, ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)

- [NIST FIPS 205, SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)

- [전자서명법](https://www.law.go.kr/법령/전자서명법)
