---
title: "Symmetric-key & Asymmetric-key Cryptography (Public-key Cryptography)"
date: 2026-12-23 00:00:00 +0900
categories: [Cryptography]
tags: [Cryptography, Symmetric-key Cryptography, Public-key Cryptography]
math: true
media_subpath: /assets/img/posts/symmetric-asymmetric-key-cryptography/
---

>
> 1. **Symmetric-key & Asymmetric-key Cryptography (Public-key Cryptography)**
> 2. [RSA (Rivest-Shamir-Adleman)]({% post_url Cryptography/2026-12-23-RSA %})
> 3. [Hash Function]({% post_url Cryptography/2026-12-23-Hash-Function %})
> 4. [MAC (Message Authentication Code)]({% post_url Cryptography/2026-12-23-MAC %})
> 5. [Digital Signature]({% post_url Cryptography/2026-12-23-Digital-Signature %})
> 6. [ECDSA (Elliptic Curve Digital Signature Algorithm)]({% post_url Cryptography/2026-12-23-Elliptic-Curve-Digital-Signature-Algorithm %})

<br />

## TL;DR

대칭키 암호는 암호화와 복호화에 같은 키를 쓰는 방식이고, 비대칭키(공개키) 암호는 수학적으로 연관된 공개키와 개인키 한 쌍을 쓰는 방식이다. 대칭키 암호(AES, ChaCha20)는 빠르지만, 키 분배 문제가 있고 부인 방지가 불가능하다. 공개키 암호(RSA, ECDH, ECDSA, EdDSA)는 키 분배 문제를 완화하고 전자서명으로 부인 방지를 지원하지만, 느리고 키가 길며 공개키 소유자 확인이 필요하다. 또한 RSA, ECC 같은 기존 방식은 충분히 큰 양자 컴퓨터에 취약하다. 실제 시스템은 공개키 암호로 대칭키를 확보하고 데이터는 대칭키로 암호화하는 하이브리드 방식을 쓴다. 암호화는 기밀성을, MAC과 전자서명은 무결성과 인증을 제공하며, AEAD는 이 세 가지를 함께 제공한다.

## What is Cryptography?

암호학(Cryptography)은 공격자가 존재하는 환경에서 정보를 안전하게 저장, 전송, 처리하기 위한 수학적 원리와 기법을 연구하는 학문이다.

**Security Objectives**

공격자가 존재하는 환경에서는 데이터가 지나가는 통신로와 저장소를 신뢰할 수 없다. 공격자는 데이터를 엿보거나 바꾸고 다른 사람으로 위장할 수 있으며, 통신 당사자가 자신이 한 행위를 나중에 부인할 수도 있다. 아래 성질들은 각각 이러한 위협에 대응한다. 하나를 만족한다고 해서 다른 성질이 보장되지는 않으므로, 시스템이 막아야 할 위협에 따라 필요한 성질을 모두 갖추어야 한다.

A가 은행에 "B에게 100만 원 송금"이라는 메시지를 보내는 상황을 예로 든다.

- **Confidentiality(기밀성)**: 인가된 사용자나 시스템만 정보의 내용을 알 수 있는 성질
  
  - **막는 위협**: Eavesdropping(도청). 공격자가 전송 중이거나 저장된 데이터를 몰래 읽는 것
  - **필요한 이유**: 만족하지 못하면 제3자가 송금 상대와 금액을 알게 된다.

- **Integrity(무결성)**: 정보가 생성, 저장, 전송되는 과정에서 허가 없이 변경되거나 삭제되지 않은 성질. 암호 기술은 변경 자체를 막는 것이 아니라 변경된 사실을 탐지한다.
  
  - **막는 위협**: Tampering(변조). 공격자가 데이터를 바꾸어 정상적인 데이터로 받아들이게 하는 것
  - **필요한 이유**: 만족하지 못하면 받는 사람이나 금액이 바뀌어도 은행이 알아채지 못하고 송금을 처리한다.

- **Authentication(인증)**: 통신 상대방의 신원 또는 메시지의 출처가 주장하는 바와 일치함을 확인할 수 있는 성질
  
  - **막는 위협**: Impersonation(위장). 공격자가 다른 사람이나 시스템인 것처럼 행동하는 것
  - **필요한 이유**: 만족하지 못하면 공격자가 A인 것처럼 송금을 요청해도 은행이 구별하지 못한다.

- **Non-repudiation(부인 방지)**: 특정 주체가 수행한 행위(예를 들어 메시지에 서명한 사실)를 나중에 부인하더라도 해당 사실을 제3자에게 입증할 수 있도록 하는 성질
  
  - **막는 위협**: Repudiation(부인). 행위를 수행한 당사자가 그 사실을 부정하는 것
  - **필요한 이유**: 만족하지 못하면 A가 송금을 요청하고도 요청한 적이 없다고 주장할 때, 은행이 제3자에게 요청 사실을 입증할 수 없다.

**Cryptographic Primitives**

암호학적 기본 요소(Cryptographic Primitive)는 다양한 암호 시스템과 보안 프로토콜을 구성하는 기본적인 알고리즘을 의미한다.

| **Primitive** | **주요 기능 및 보안 성질** | **설명** | **대표 예시** |
| --- | --- | --- | --- |
| **Encryption** | Confidentiality | 올바른 복호화 키를 가진 주체만 암호문에서 평문을 복원할 수 있도록 한다. | • 대칭키: AES(운용 모드와 함께 사용), ChaCha20<br>• 비대칭키: RSA-OAEP, ECIES(대칭키 암호를 결합한 하이브리드 방식) |
| **Cryptographic Hash Function** | Integrity Verification, Preimage Resistance, Second-preimage Resistance, Collision Resistance | 다양한 길이의 입력을 고정 길이의 해시값으로 변환한다. 해시값에서 입력을 찾거나, 해시값이 같은 서로 다른 입력을 찾는 것이 계산적으로 어렵다. 신뢰할 수 있는 경로로 확보한 해시값과 비교하여 데이터의 변경 여부를 확인한다. | SHA-256, SHA3-256, Keccak-256 |
| **Message Authentication Code (MAC)** | Integrity, Message Authentication | 공유 비밀키로 생성한 인증 태그를 이용하여, 메시지가 변경되지 않았고 같은 키를 가진 주체가 생성했음을 확인한다. 키를 공유하므로 부인 방지는 제공하지 않는다. | HMAC, Poly1305(일회용 키 사용) |
| **Digital Signature** | Integrity, Message Authentication, Non-repudiation | 개인키로 서명하고 공개키로 검증하여 메시지의 무결성과 출처를 확인하며 부인 방지를 지원한다. 출처 확인과 부인 방지는 공개키의 소유자가 확인되어 있어야 성립한다. | RSA-PSS, ECDSA, EdDSA(Ed25519), Schnorr |
| **Key Agreement** | Key Establishment | 통신 참여자들이 각자 제공한 정보를 이용하여 동일한 공유 비밀을 계산한다. 도청자는 공개된 정보만으로 공유 비밀을 계산하기 어렵다. 기본 DH와 ECDH는 상대방을 인증하지 않으므로 중간자 공격을 막으려면 별도의 인증이 필요하다. | DH, ECDH(X25519) |
| **Cryptographically Secure Pseudorandom Number Generator (CSPRNG)** | Unpredictability | 충분한 엔트로피를 가진 시드로부터 계산적으로 예측하기 어려운 의사난수를 생성한다. 암호키 생성 등에 사용한다. | Fortuna, HMAC-DRBG |

### Encryption & Decryption

Alice가 작성한 원본 메시지를 **Plaintext**(평문)이라고 한다. Alice는 암호 알고리즘에 평문과 Key(키)를 입력해 **Ciphertext**(암호문)을 만든다. 이 과정을 **Encryption**(암호화)라고 한다. Bob이 적절한 키를 사용해 암호문에서 평문을 복원하는 과정은 **Decryption**(복호화)다.

여기서 키는 암호 알고리즘이 데이터를 어떻게 변환할지 결정하는 데 쓰이는 값이다. Alice가 암호화에 사용한 키와 Bob이 복호화에 사용할 키의 관계에 따라 대칭키 암호와 공개키 암호를 구분한다.

- 암호화: $C = E(K_e, P)$

- 복호화: $P = D(K_d, C)$

- Correctness: $D(K_d, E(K_e, P)) = P$

- 대칭키 암호는 $K_e = K_d$이고, 공개키 암호는 $K_e$가 공개키, $K_d$가 개인키다.

위 수식은 키의 관계를 설명하기 위한 개념적 표현이다. 실제 방식에서 쓰는 난수, 논스, 인증 태그는 생략했다.

## Symmetric-key Cryptography

대칭키 암호에서는 암호화와 복호화에 같은 Secret Key(비밀키)를 사용한다. Alice와 Bob이 비밀키 $K$를 공유하고 있다고 가정하자. Alice는 $C = E(K, P)$를 계산해 보내고, Bob은 $P = D(K, C)$로 복원한다.

![Symmetric-key encryption](symmetric-key.png)

https://en.wikipedia.org/wiki/Symmetric-key_algorithm

그림에서 Encryption과 Decryption 양쪽에 같은 Secret key가 들어간다. Plaintext document가 $P$, Encrypted document가 $C$, Secret key가 $K$에 해당한다.

### 특징

- 암호화 키와 복호화 키가 같다. 이 키는 통신 당사자만 알아야 한다.

- 블록 암호와 스트림 암호로 나뉜다.

    - Block Cipher(블록 암호): 고정 길이 블록 단위로 변환한다. 블록보다 긴 메시지를 처리하려면 Mode of Operation(운용 모드)가 필요하다.

    - Stream Cipher(스트림 암호): 비밀키와 논스 등으로 Keystream(키스트림)을 만들고 평문과 XOR한다.

- 내부 구조는 알고리즘마다 다르다. AES와 ARIA는 SPN(Substitution-Permutation Network), DES와 SEED는 Feistel 구조다. LEA는 ARX(Addition-Rotation-XOR) 연산 기반의 GFN(Generalized Feistel Network) 구조이고, ChaCha20은 ARX 연산으로 구성된 스트림 암호다.

- AES, ChaCha20 같은 대칭키 알고리즘 자체의 안전성은 수학적 난제로 환원되지 않고, 설계에 대한 공개 암호 분석으로 평가된다. 일부 운용 모드는 기반 블록 암호의 안전성과 모드별 사용 조건(예: CBC의 예측 불가능한 IV, GCM의 논스 유일성)을 가정하여 특정 보안 성질을 증명할 수 있다.

- 기밀성만 제공하는 방식은 무결성을 보장하지 않는다. 무결성과 메시지 인증은 MAC 또는 Authenticated Encryption with Associated Data(연관 데이터를 지원하는 인증 암호화, AEAD)로 얻는다.

### 장점

- 연산이 빠르다. 대용량 데이터 암호화에 쓴다. AES는 AES-NI를 지원하는 CPU에서 가속된다.

- 기존의 대표적인 공개키 암호보다 키가 짧다. 예를 들어 AES는 128비트, 192비트, 256비트 키를 지원한다.

- 기존 공개키 암호보다 양자 컴퓨터의 영향을 적게 받는다. Grover 알고리즘은 전수 조사 단계 수를 이론상 제곱근으로 줄이지만, 병렬화가 어려워 실제 이득은 그보다 작다. NIST는 AES-128, AES-192, AES-256을 계속 사용할 수 있다고 본다(NIST PQC FAQ).

### 단점

- Key Distribution Problem(키 분배 문제): 송신자와 수신자가 같은 비밀키를 안전하게 확보해야 한다. 사전에 비밀키를 공유하지 않았다면 별도의 키 분배 또는 키 설정 방법이 필요하다.

- 키 개수: $n$명의 사용자가 모든 사용자 쌍마다 서로 다른 장기 비밀키를 하나씩 공유한다면 키가 $\binom{n}{2} = n(n-1)/2$개 필요하다. Key Distribution Center(키 분배 센터, KDC)를 두거나 세션마다 키를 설정하는 구조에는 이 계산이 그대로 적용되지 않는다.

- 공유 비밀키만으로는 부인 방지를 제공하지 못한다. 양쪽이 같은 키를 가지므로 누가 만든 메시지인지 제3자에게 증명할 수 없다.

### 대표적인 알고리즘

| **알고리즘** | **종류** | **블록 / 키 길이** | **비고** |
| --- | --- | --- | --- |
| AES | 블록 암호 | 블록 128비트, 키 128/192/256비트 | NIST 표준(FIPS 197). 현재 사실상 표준 |
| ChaCha20 | 스트림 암호 | 키 256비트 | Poly1305와 결합해 AEAD로 사용(RFC 8439). TLS 1.3 채택 |
| DES | 블록 암호 | 블록 64비트, 키 56비트 | 키가 짧아 전수 조사로 깨짐. NIST 표준(FIPS 46-3)은 2005년 철회 |
| 3DES | 블록 암호 | 블록 64비트 | DES를 3회 적용. NIST 기준 2024년 1월 1일부터 새 데이터 보호에 사용 금지. 기존 데이터의 복호화는 허용 |
| ARIA | 블록 암호 | 블록 128비트, 키 128/192/256비트 | 국내 표준 |
| SEED | 블록 암호 | 블록 128비트, 키 128비트 | 국내 표준 |
| LEA | 블록 암호 | 블록 128비트, 키 128/192/256비트 | 국내 표준 |

**AES**(Advanced Encryption Standard)는 데이터를 128비트 블록 단위로 처리한다. AES-128, AES-192, AES-256에서 뒤의 숫자는 키의 길이를 비트 단위로 나타낸다. AES-256의 블록 크기도 128비트다.

AES 자체는 128비트 블록 하나만 변환하므로, 실제 메시지를 암호화하려면 GCM 같은 운용 모드와 함께 사용해야 한다. AES-GCM은 AEAD 방식으로, 암호문과 함께 Authentication Tag(인증 태그)를 생성한다. Bob은 복호화 과정에서 태그를 검증하고, 검증에 실패하면 메시지를 받아들이지 않는다. AES-GCM에는 Nonce(논스)라는 입력값도 필요하다. 같은 키로 암호화할 때마다 서로 다른 논스를 사용해야 하며, 논스는 암호문과 함께 보내도 된다.

주의: AES-GCM에서 같은 키로 서로 다른 평문을 암호화할 때 논스를 재사용하면, 그 두 평문의 기밀성이 깨지고(평문의 XOR 노출) 그 키가 제공하는 무결성과 인증 보장이 모두 깨진다(인증 태그 위조 가능). 같은 키를 쓰는 모든 암호화에서 논스가 유일해야 한다. 복호화에 같은 논스를 다시 넣는 것은 문제가 없다(RFC 5116 5.1.1절).

대칭키 암호는 대용량 데이터를 효율적으로 처리할 수 있다. 다만 앞의 예시에서는 두 사람이 이미 $K$를 가지고 있다고 가정했다. 처음 통신하는 두 사람이 어떻게 같은 키를 안전하게 확보할 수 있을까? 이 문제를 해결하는 대표적인 방법이 공개키 암호다.

## Public-key Cryptography (Asymmetric-key Cryptography)

공개키 암호는 수학적으로 연관된 두 키를 한 쌍으로 사용하는 방식으로, **Asymmetric-key Cryptography**(비대칭키 암호)라고도 한다. 공개키로부터 개인키를 계산하는 것은 계산상 불가능해야 한다.

- **Public Key**(공개키)는 다른 사람에게 공개할 수 있다.

- **Private Key**(개인키)는 소유자가 비밀로 보관한다.

공개키 암호의 대표적인 용도는 전자서명, 암호화, 키 설정(키 합의, 키 전송, 키 캡슐화)이다. 용도에 따라 어느 쪽 키를 누가 쓰는지가 달라진다.

### 예시 1. 전자서명

![public-key-signature.png](public-key-signature.png)

https://en.wikipedia.org/wiki/Public-key_cryptography

그림은 전자서명의 예다. 암호화가 아니다.

1. Alice가 서명용 키 쌍을 생성하고 공개키를 공개한다.

2. Alice는 메시지 "Hello Bob!"과 자신의 개인키를 Sign(서명 알고리즘)에 넣어 서명을 만든다. 그림에서 메시지 아래에 붙은 값(BE459576785039E8)이 서명이다.

3. Alice는 메시지와 서명을 함께 Bob에게 보낸다.

4. Bob은 메시지, 서명, Alice의 공개키를 Verify(검증 알고리즘)에 넣는다. Alice의 공개키가 올바르게 확인되었고 개인키가 안전하게 관리되었다는 전제에서, 검증에 성공하면 이 메시지가 Alice의 개인키로 서명되었고 서명 이후 변경되지 않았음을 확인한다.

- 주의: 메시지 "Hello Bob!"은 평문 그대로 전송된다. 전자서명은 무결성과 출처 인증을 제공하고 부인 방지를 지원한다. 기밀성은 제공하지 않는다. Alice가 직접 전송했다는 사실이나 메시지가 방금 만들어졌다는 사실도 보장하지 않는다.

- 조건: Bob은 그 공개키가 Alice의 것인지 확인해야 한다. 공격자의 공개키를 Alice의 것으로 잘못 알고 있으면 공격자가 만든 서명이 검증을 통과한다.

### 예시 2. 공개키 암호화

![public-key-signature2.png](public-key-signature2.png)

https://en.wikipedia.org/wiki/Public-key_cryptography

전자서명에는 서명자의 키 쌍을 쓰고, 공개키 암호화에는 수신자의 키 쌍을 쓴다.

1. Bob이 암호화용 키 쌍을 생성하고 공개키를 공개한다.

2. Alice는 그 공개키가 Bob의 것인지 확인하고, Bob의 공개키로 메시지를 암호화한다.

3. Bob은 공개키와 쌍을 이루는 자신의 개인키로 암호문을 복호화한다.

Alice는 Bob의 개인키를 몰라도 메시지를 보낼 수 있다. 대신 공개키의 소유자를 확인해야 한다. 예를 들어 다른 사람의 공개키를 Bob의 것으로 잘못 알고 사용하면 그 키의 소유자가 메시지를 읽을 수 있다.

| **용도** | **Alice가 사용하는 키** | **Bob이 사용하는 키** | **제공 성질** |
| --- | --- | --- | --- |
| 전자서명 | Alice의 개인키 | Alice의 공개키 | 무결성, 출처 인증, 부인 방지 지원 |
| 공개키 암호화 | Bob의 공개키 | Bob의 개인키 | 기밀성 |

두 경우 모두 공개키의 소유자를 확인해야 한다. 디지털 인증서는 공개키와 그 소유자의 관계를 확인하는 데 쓰인다.

### 특징

- 수학적으로 연관된 공개키와 개인키를 사용하며, 알고리즘의 목적에 따라 두 키의 역할이 달라진다.

- 대표적인 용도는 다음과 같다.

| **용도** | **동작** | **대표 알고리즘** |
| --- | --- | --- |
| Digital Signature(전자서명) | 개인키로 서명하고 공개키로 검증한다 | RSA-PSS, ECDSA, EdDSA, Schnorr |
| Public-key Encryption(공개키 암호화) | 공개키로 암호화하고 개인키로 복호화한다 | RSA-OAEP, ECIES |
| Key Agreement(키 합의) | 양쪽이 각자 제공한 정보로 같은 공유 비밀을 계산한다. DH, ECDH에서는 자신의 개인키와 상대의 공개키를 쓴다 | DH, ECDH |
| Key Encapsulation Mechanism(키 캡슐화, KEM) | 송신자는 수신자의 공개키로 공유 비밀과 캡슐화 암호문을 함께 생성한다. 수신자는 개인키와 캡슐화 암호문으로 같은 공유 비밀을 얻는다 | ML-KEM |

- KEM은 세 알고리즘으로 구성된다: $(pk, sk) \leftarrow \mathrm{KeyGen}()$, $(K, c) \leftarrow \mathrm{Encaps}(pk)$, $K' \leftarrow \mathrm{Decaps}(sk, c)$. 정상적으로 생성된 키 쌍과 캡슐화 암호문에 대해 무시할 수 있는 확률을 제외하고 $K = K'$가 성립한다. Encaps는 수신자의 공개키를 입력받고 내부에서 난수를 생성하여 공유 비밀 $K$와 캡슐화 암호문 $c$를 출력한다. 송신자가 $K$를 정해서 입력하지 않는다. $K$를 내부에서 만드는 방식은 KEM 알고리즘마다 다르다.

- 안전성은 특정 수학 문제를 풀기 어렵다는 가정에 근거한다.

    - 소인수분해 문제: RSA

    - 이산로그 문제: DH, DSA

    - 타원곡선 이산로그 문제: ECDH, ECDSA, EdDSA

    - 격자 문제: ML-KEM, ML-DSA

- 공개키가 실제 소유자의 것인지 확인하는 절차가 따로 필요하다.

주의: 전자서명을 "개인키로 암호화하는 것"이라고 설명하면 부정확하다. RSA에서는 암호화와 서명에 쓰는 기본 수학 연산이 비슷하지만, 실제 암호화(RSA-OAEP)와 서명(RSA-PSS)은 서로 다른 인코딩과 검증 절차를 쓴다. ECDSA, EdDSA, Schnorr는 암호화 연산을 쓰지 않는 서명 알고리즘이다.

### 장점

- 키 분배 문제를 완화한다. 사전에 같은 비밀키를 공유하지 않고도 암호화하거나 공유 비밀을 확립할 수 있다. 다만 상대방의 공개키가 올바른지 확인해야 한다.

- 사용자 수가 늘수록 키 관리에 유리하다. 사용자 쌍마다 장기 비밀키를 공유하는 대칭키 방식은 $n(n-1)/2$개, 즉 $O(n^2)$개의 키가 필요하다. 특정 용도에 대해 사용자마다 키 쌍 하나를 보유하는 공개키 방식은 $n$개, 즉 $O(n)$개의 키 쌍이 필요하다. 실제 시스템은 암호화용, 서명용, 세션별 키 쌍을 구분해 관리하기도 한다.

- 전자서명으로 메시지의 출처와 무결성을 검증하고, 서명 사실을 제3자에게 입증할 수 있어 부인 방지를 지원한다.

### 단점

- 공개키 연산은 대칭키 연산보다 비용이 크다. 대용량 데이터는 하이브리드 암호화로 처리한다.

- RSA-OAEP 같은 일부 방식은 한 번에 암호화할 수 있는 평문 크기가 제한된다. RSA-OAEP(2048비트 키, SHA-256)는 최대 190바이트다. ECIES, HPKE 같은 하이브리드 방식은 실제 데이터를 대칭키 암호로 처리하므로 RSA-OAEP의 평문 크기 제한을 받지 않는다. 다만 내부에서 쓰는 대칭키 암호화 방식의 입력 길이 제한은 있다(AES-GCM은 한 번의 암호화에서 평문 최대 $2^{36} - 32$바이트, NIST SP 800-38D).

- 기존의 대표적인 공개키 암호는 같은 보안 강도에서 대칭키 암호보다 긴 키를 쓴다. NIST SP 800-57 Part 1 Rev. 5의 비교표에서 128비트 보안 강도에 해당하는 예는 AES-128, ECC P-256, RSA-3072다.

- 공개키와 소유자의 관계를 확인하는 절차가 필요하다. 대표적인 방법은 디지털 인증서와 Public Key Infrastructure(공개키 기반 구조, PKI)다. PKI가 유일한 방법은 아니며, 신뢰할 수 있는 별도 경로로 공개키를 직접 확인할 수도 있다.

- 소인수분해와 이산로그에 기반한 기존 공개키 암호(RSA, DH, ECC)는 양자 컴퓨터에 취약하다. 충분한 규모의 양자 컴퓨터가 구현되면 Shor 알고리즘이 두 문제를 다항 시간에 푼다. 이들은 Post-Quantum Cryptography(양자내성 암호, PQC)로의 전환 대상이며, NIST는 2024년 8월 13일 ML-KEM(FIPS 203), ML-DSA(FIPS 204), SLH-DSA(FIPS 205)를 표준으로 발표했다.

### 대표적인 알고리즘

| **알고리즘** | **용도** | **관련 수학 문제** | **비고** |
| --- | --- | --- | --- |
| RSA | 암호화(RSA-OAEP), 서명(RSA-PSS) | 소인수분해 | 인증서에서 널리 사용. TLS 1.3은 RSA 키 전송을 제거했고 RSA 서명은 지원 |
| DH | 키 합의 | 이산로그 | 1976년 Diffie와 Hellman이 공개 발표 |
| ECDH | 키 합의 | 타원곡선 이산로그 | X25519, P-256. TLS 1.3의 대표적인 키 합의 방식. 별도 프로파일이 다르게 규정하지 않는 한 P-256 지원은 필수, X25519 지원은 권고(RFC 9846 9.1절) |
| ECDSA | 서명 | 타원곡선 이산로그 | 비트코인, 이더리움(secp256k1) |
| EdDSA | 서명 | 타원곡선 이산로그 | Ed25519. 솔라나의 서명 방식. Aptos와 Sui도 지원(두 체인은 다른 서명 방식도 지원) |
| Schnorr (BIP-340) | 서명 | 타원곡선 이산로그 | 비트코인 Taproot(BIP-341)이 BIP-340의 Schnorr 서명을 사용 |
| ECIES | 암호화 | 타원곡선 이산로그 | ECDH, KDF, 대칭키 암호, MAC을 결합한 하이브리드 방식 |
| ML-KEM | 키 캡슐화 | 격자 | NIST 양자내성 표준(FIPS 203) |

## Hybrid Cryptosystem

실제 시스템에서는 두 방식을 결합하는 경우가 많다. 공개키 암호로 공유 비밀이나 대칭키를 확보하고, 데이터는 대칭키 암호로 보호한다.

대칭키를 확보하는 대표적인 방법은 다음과 같다.

| **구분** | **동작** | **대표 알고리즘** |
| --- | --- | --- |
| Key Agreement(키 합의) | 양쪽이 각자 제공한 정보로 공유 비밀을 확립하고 KDF로 대칭키를 유도한다. DH, ECDH에서는 자신의 개인키와 상대의 공개키를 쓴다 | DH, ECDH |
| Key Transport(키 전송) | 송신자가 대칭키를 만들고 수신자의 공개키로 암호화해 전달한다 | RSA-OAEP |
| Key Encapsulation(키 캡슐화) | 송신자가 수신자의 공개키로 공유 비밀과 캡슐화 암호문을 생성하고, 수신자는 개인키와 암호문으로 같은 공유 비밀을 얻는다 | ML-KEM |

예: TLS 1.3(RFC 9846)의 인증서 기반 핸드셰이크는 ECDHE 등으로 공유 비밀을 만들고, HKDF로 통신에 쓸 키를 유도한다. 서버 인증에는 전자서명을 쓰고, 데이터는 AES-GCM이나 ChaCha20-Poly1305 같은 AEAD로 보호한다. TLS 1.3은 이 외에 Pre-Shared Key(사전 공유 키, PSK) 기반 핸드셰이크도 지원한다.

## Summary

| **항목** | **대칭키 암호** | **공개키 암호** |
| --- | --- | --- |
| 키 구조 | 공유 비밀키 | 공개키와 개인키 쌍 |
| 연산 속도 | 상대적으로 빠름 | 상대적으로 느림 |
| 키 길이(128비트 보안 강도, NIST SP 800-57) | AES-128 | ECC P-256, RSA-3072 |
| 키 분배 | 같은 비밀키를 안전하게 확보해야 함 | 사전 비밀키 공유 불필요. 공개키 소유자 확인 필요 |
| 키 개수($n$명, 단순 모델) | 사용자 쌍마다 키 하나면 $n(n-1)/2$개 | 사용자당 키 쌍 하나면 $n$쌍 |
| 기밀성 | 대칭키 암호화 | 공개키 암호화 |
| 무결성과 인증 | MAC, AEAD | 전자서명 |
| 부인 방지 | 공유 비밀키만으로는 제공하지 못함 | 전자서명으로 지원 |
| 양자 컴퓨터 | AES 계속 사용 가능 | RSA, DH, ECC는 취약(Shor). 양자내성 암호로 전환 대상 |
| 대표 알고리즘 | AES, ChaCha20 | RSA, ECDH, ECDSA, EdDSA, ML-KEM |
| 주 용도 | 데이터 암호화, 메시지 인증 | 키 설정, 전자서명, 공개키 암호화 |
