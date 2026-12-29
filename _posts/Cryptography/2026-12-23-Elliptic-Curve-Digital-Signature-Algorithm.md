---
title: "ECDSA (Elliptic Curve Digital Signature Algorithm)"
date: 2026-12-23 05:00:00 +0900
categories: [Cryptography]
tags: [Cryptography, ECC, Digital Signature]
math: true
---

>
> 1. [Symmetric-key & Asymmetric-key Cryptography (Public-key Cryptography)]({% post_url Cryptography/2026-12-23-Symmetric-Asymmetric-Key-Cryptography %})
> 2. [RSA (Rivest-Shamir-Adleman)]({% post_url Cryptography/2026-12-23-RSA %})
> 3. [Hash Function]({% post_url Cryptography/2026-12-23-Hash-Function %})
> 4. [MAC (Message Authentication Code)]({% post_url Cryptography/2026-12-23-MAC %})
> 5. [Digital Signature]({% post_url Cryptography/2026-12-23-Digital-Signature %})
> 6. **ECDSA (Elliptic Curve Digital Signature Algorithm)**

<br />

## TL;DR

- ECDSA는 타원곡선 위의 연산으로 전자서명을 생성하고 검증하는 알고리즘이다. Bitcoin과 Ethereum이 트랜잭션 서명에 쓴다(곡선은 secp256k1).

- 키: 개인키는 정수 $d$, 공개키는 타원곡선 위의 점 $Q = dG$다. $Q$와 $G$에서 $d$를 구하는 문제(ECDLP)가 어렵다는 가정에 안전성이 근거한다.

- 서명은 두 정수의 쌍 $(r, s)$다. 서명할 때마다 비밀값 $k$를 새로 만들어 점 $R = kG$를 계산하고, $R$의 $x$좌표로 $r = x_R \bmod n$을, 이어서 $s = k^{-1}(z + rd) \bmod n$을 계산한다.

- 검증자는 공개키 $Q$로 $R' = u_1 G + u_2 Q$를 계산하고 그 $x$좌표가 $r$과 같은지 확인한다. 개인키와 $k$는 필요 없다.

- 가장 중요한 주의점은 $k$다. $k$가 노출되거나, 두 서명에 같은 $k$를 쓰거나, $k$가 편향되면 개인키가 복구된다.

- RSA보다 키와 서명이 짧다. 256비트 곡선의 서명은 64바이트이고 보안 강도는 약 128비트다.

## ECC

**ECC**(Elliptic Curve Cryptography, 타원곡선 암호)는 유한체 위에 정의된 타원곡선의 점들이 이루는 군을 이용하는 공개키 암호다. ECDSA(전자서명), ECDH(키 합의), EdDSA(전자서명)가 ECC에 속한다.

### Elliptic Curve

소수 $p > 3$에 대해 유한체 $\mathbb{F}_p$ 위의 타원곡선은 다음 식을 만족하는 점 $(x, y)$의 집합에 Point at Infinity(무한원점) $\mathcal{O}$를 더한 것이다.

$$ y^2 \equiv x^3 + ax + b \pmod p $$

조건: $4a^3 + 27b^2 \not\equiv 0 \pmod p$. 곡선에 특이점이 없도록 하는 조건이다.

- 좌표 $x$, $y$는 $0$부터 $p-1$까지의 정수이고 모든 계산은 $\bmod p$로 한다. 실수 위의 곡선 그림과 달리 점들이 흩어져 있다.

- 이 점들에 덧셈을 정의하면 Abelian Group(아벨군)이 된다. $\mathcal{O}$가 항등원이다($P + \mathcal{O} = P$).

### Point Addition

두 점 $P = (x_1, y_1)$, $Q = (x_2, y_2)$의 합 $R = P + Q = (x_3, y_3)$은 다음과 같이 계산한다.

| **경우** | **기울기 $\lambda$** |
| --- | --- |
| Point Addition(점 덧셈), $P \ne Q$ | $\lambda = (y_2 - y_1)(x_2 - x_1)^{-1} \bmod p$ |
| Point Doubling(점 두 배), $P = Q$ | $\lambda = (3x_1^2 + a)(2y_1)^{-1} \bmod p$ |

$$ x_3 = \lambda^2 - x_1 - x_2 \bmod p, \qquad y_3 = \lambda(x_1 - x_3) - y_1 \bmod p $$

- $(x, y)$의 역원은 $(x, -y)$다. $P + (-P) = \mathcal{O}$이다.

- 위 식의 $^{-1}$은 나눗셈이 아니라 $\bmod p$에서의 곱셈 역원이다.

### Scalar Multiplication

**Scalar Multiplication**(스칼라 곱셈)은 점 $G$를 $d$번 더하는 연산이다.

$$ dG = \underbrace{G + G + \cdots + G}_{d\text{번}} $$

- 점의 좌표에 정수를 곱하는 연산이 아니다.

- 실제로는 $d$번 더하지 않는다. 점 두 배와 점 덧셈을 조합하는 Double-and-Add 방식으로 $d$의 비트 수에 비례하는 횟수만에 계산한다.

### Domain Parameters

서명자와 검증자는 같은 곡선 매개변수를 써야 한다.

| **기호** | **의미** |
| --- | --- |
| $p$ | 유한체를 정의하는 소수 |
| $a$, $b$ | 곡선 방정식의 계수 |
| $G$ | Base Point(기준점) |
| $n$ | $G$의 Order(위수). $nG = \mathcal{O}$를 만족하는 가장 작은 양의 정수 |
| $h$ | Cofactor(여인수). 곡선의 전체 점 개수를 $n$으로 나눈 값 |

### Key Generation

1. 개인키: $1 \le d \le n-1$ 범위에서 안전한 난수 $d$를 고른다.

2. 공개키: $Q = dG$를 계산한다.

개인키는 정수이고 공개키는 곡선 위의 점이다.

### ECDLP

$d$와 $G$를 알면 $Q = dG$는 빠르게 계산할 수 있다. 반대로 $Q$와 $G$에서 $d$를 구하는 문제를 **ECDLP**(Elliptic Curve Discrete Logarithm Problem, 타원곡선 이산로그 문제)라고 한다. 적절한 곡선에서는 고전 컴퓨터로 이 문제를 푸는 효율적인 방법이 알려져 있지 않다.

- 알려진 가장 좋은 일반 공격의 비용은 약 $\sqrt{n}$이다. $n$이 256비트인 곡선의 보안 강도는 약 128비트다.

- 충분한 규모의 양자 컴퓨터가 구현되면 Shor 알고리즘이 ECDLP를 다항 시간에 푼다.

### 작은 곡선 예시

$p = 17$, $a = 2$, $b = 2$인 곡선 $y^2 \equiv x^3 + 2x + 2 \pmod{17}$을 쓴다. 기준점은 $G = (5, 1)$이다. 실제로는 절대 쓰지 않는 크기다.

- 곡선 위의 점은 18개이고 $\mathcal{O}$를 포함하면 19개다. $19G = \mathcal{O}$이므로 $n = 19$, $h = 1$이다.

- $2G$ 계산: $\lambda = (3 \cdot 5^2 + 2)(2 \cdot 1)^{-1} \bmod 17 = 77 \cdot 9 \bmod 17 = 13$, $x_3 = 13^2 - 5 - 5 \bmod 17 = 6$, $y_3 = 13(5 - 6) - 1 \bmod 17 = 3$. 따라서 $2G = (6, 3)$이다.

| $k$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $kG$ | (5, 1) | (6, 3) | (10, 6) | (3, 1) | (9, 16) | (16, 13) | (0, 6) | (13, 7) | (7, 6) | (7, 11) |

## ECDSA

**ECDSA**(Elliptic Curve Digital Signature Algorithm)는 타원곡선 위에서 정의된 전자서명 알고리즘이다(FIPS 186-5). 키 생성, 서명 생성, 서명 검증으로 구성된다. 키 생성은 위의 ECC 키 생성과 같다.

### Signature Generation

Alice가 개인키 $d$로 메시지 $M$에 서명한다.

1. 메시지의 해시값 $h = H(M)$을 계산하고 정수 $z$로 변환한다. 해시값이 $n$보다 비트 수가 많으면 왼쪽(상위) 비트부터 $n$의 비트 길이만큼만 쓴다.

2. 서명용 비밀값 $k$를 $1 \le k \le n-1$ 범위에서 만든다. $k$를 Nonce(논스)라고도 한다.

3. 점 $R = kG = (x_R, y_R)$을 계산한다.

4. $r = x_R \bmod n$을 계산한다.

5. $s = k^{-1}(z + rd) \bmod n$을 계산한다. $k^{-1}$은 $\bmod n$에서 $k$의 곱셈 역원이다.

6. $r = 0$ 또는 $s = 0$이면 $k$를 새로 만들어 다시 계산한다.

서명은 두 정수의 쌍이다. Alice는 메시지와 서명을 Bob에게 보낸다.

$$ \sigma = (r, s) $$

### Signature Verification

Bob이 Alice의 공개키 $Q$, 메시지 $M$, 서명 $(r, s)$로 검증한다. 곡선 매개변수와 공개키가 유효하다는 것은 미리 확인되어 있어야 한다.

1. $1 \le r \le n-1$, $1 \le s \le n-1$인지 확인한다. 벗어나면 실패다.

2. $h = H(M)$을 계산하고 서명 생성과 같은 방식으로 $z$를 구한다.

3. $w = s^{-1} \bmod n$을 계산한다.

4. $u_1 = zw \bmod n$, $u_2 = rw \bmod n$을 계산한다.

5. 점 $R' = u_1 G + u_2 Q$를 계산한다. $R' = \mathcal{O}$이면 실패다.

6. $R' = (x_{R'}, y_{R'})$의 $x$좌표로 다음을 확인한다. 같으면 성공, 다르면 실패다.

$$ r \overset{?}{=} x_{R'} \bmod n $$

### Why does ECDSA work?

서명 생성에서 $s \equiv k^{-1}(z + rd) \pmod n$이므로 양변에 $k s^{-1}$을 곱하면 다음과 같다.

$$ k \equiv s^{-1}(z + rd) \pmod n $$

검증자가 계산하는 점에 $Q = dG$를 대입한다.

$$ R' = u_1 G + u_2 Q = (z s^{-1})G + (r s^{-1})dG = s^{-1}(z + rd)G = kG = R $$

$R' = R$이므로 $x_{R'} \bmod n = x_R \bmod n = r$이다. 검증자는 $d$와 $k$를 모르지만 공개된 $Q$, $z$, $r$, $s$만으로 서명자가 쓴 점 $R$을 다시 계산할 수 있다.

### 예시

위의 작은 곡선($n = 19$)에서 계산한다. 모든 정수 계산은 $\bmod 19$다.

| **단계** | **계산** |
| --- | --- |
| 키 | $d = 7$, $Q = 7G = (0, 6)$ |
| 해시 | $z = 26$ |
| 서명용 비밀값 | $k = 10$, $R = 10G = (7, 11)$ |
| $r$ | $7 \bmod 19 = 7$ |
| $s$ | $k^{-1} = 2$, $s = 2 \cdot (26 + 7 \cdot 7) \bmod 19 = 150 \bmod 19 = 17$ |
| 서명 | $(r, s) = (7, 17)$ |
| 검증: $w$ | $17^{-1} \bmod 19 = 9$ |
| 검증: $u_1$, $u_2$ | $u_1 = 26 \cdot 9 \bmod 19 = 6$, $u_2 = 7 \cdot 9 \bmod 19 = 6$ |
| 검증: $R'$ | $6G + 6Q = (16, 13) + (3, 1) = (7, 11)$ |
| 결과 | $x_{R'} \bmod 19 = 7 = r$. 성공 |

메시지가 바뀌어 $z = 25$가 되면 $u_1 = 16$이고 $R' = 16G + 6Q = (5, 1)$이다. $x$좌표가 $5$로 $r = 7$과 달라 검증에 실패한다.

## Security Considerations

### 서명용 비밀값 k

$k$는 개인키만큼 중요하다. 다음 세 경우 모두 개인키가 복구된다.

| **경우** | **결과** |
| --- | --- |
| $k$ 노출 | 서명 하나로 $d = (s \cdot k - z) r^{-1} \bmod n$을 계산할 수 있다. |
| $k$ 재사용 | 같은 $k$로 서로 다른 두 메시지에 서명하면 $r$이 같아진다. 두 서명에서 $k$와 $d$를 계산할 수 있다. |
| $k$ 편향 | $k$의 일부 비트가 알려지거나 분포가 치우쳐 있으면 여러 서명을 모아 격자 기반 공격으로 $d$를 구할 수 있다. |

$k$ 재사용 시 복구 식은 다음과 같다. 두 서명 $(r, s_1)$, $(r, s_2)$와 해시 $z_1$, $z_2$가 주어졌을 때 $s_1 - s_2 \equiv k^{-1}(z_1 - z_2)$이므로 다음이 성립한다.

$$ k = (z_1 - z_2)(s_1 - s_2)^{-1} \bmod n, \qquad d = (s_1 k - z_1) r^{-1} \bmod n $$

예시(위의 작은 곡선): $k = 10$으로 $z_1 = 26$과 $z_2 = 13$에 서명하면 $(7, 17)$과 $(7, 10)$이 나온다. $k = 13 \cdot 7^{-1} \bmod 19 = 13 \cdot 11 \bmod 19 = 10$, $d = (17 \cdot 10 - 26) \cdot 7^{-1} \bmod 19 = 7$로 개인키가 복구된다.

- 사례: 2010년 PlayStation 3의 코드 서명 키가 복구되었다. 모든 서명에 같은 $k$를 썼다. 2013년에는 Android의 난수 생성기 결함으로 $k$가 중복되어 Bitcoin 지갑에서 자산이 유출되었다.

- 대책: RFC 6979는 개인키와 메시지 해시로부터 HMAC 기반 난수 생성기로 $k$를 결정적으로 유도한다. 서명 시점의 난수 품질에 의존하지 않는다. FIPS 186-5는 이 방식을 Deterministic ECDSA로 승인한다.

- 주의: 결정적 방식에서도 $k$를 유도하는 연산과 스칼라 곱셈이 부채널 공격(Side-channel Attack)과 오류 주입 공격(Fault Attack)에 노출되지 않도록 구현해야 한다.

### Signature Malleability

$(r, s)$가 유효하면 $(r, n - s)$도 같은 메시지에 대해 유효하다. $-R$은 $R$과 $x$좌표가 같기 때문이다. 개인키 없이 누구나 유효한 서명을 다른 유효한 서명으로 바꿀 수 있다. 이를 **Signature Malleability**(서명 가변성)라고 한다.

- 예시(위의 작은 곡선): $(7, 17)$이 유효하면 $(7, 19 - 17) = (7, 2)$도 검증을 통과한다.

- 메시지 내용은 바뀌지 않는다. 다만 서명 값이 식별자 계산에 들어가는 시스템에서는 문제가 된다. 서명을 바꾸면 트랜잭션의 해시값이 달라진다.

- Ethereum은 트랜잭션 서명의 $s$를 $n/2$ 이하로 제한한다(EIP-2). Bitcoin은 $s$가 $n/2$ 이하인 서명만 표준 트랜잭션으로 중계하고, SegWit으로 서명을 트랜잭션 ID 계산에서 제외했다.

### 그 밖의 주의점

- 공개키 검증: 검증자는 공개키가 곡선 위의 유효한 점인지 확인해야 한다.

- 해시 함수: 충돌 저항성이 깨진 해시 함수를 쓰면 한 서명이 두 메시지에 유효해진다.

- 재전송: ECDSA 자체는 재전송을 막지 않는다. 서명 대상에 논스나 체인 ID를 포함해야 한다.

## 특징, 장점, 단점

### 특징

- 서명은 $(r, s)$ 두 정수다. 256비트 곡선에서는 각각 32바이트, 합쳐서 64바이트다. 인코딩에 따라 실제 길이는 달라진다(Bitcoin의 DER 인코딩은 약 70~72바이트, Ethereum은 복구용 값 1바이트를 더해 65바이트).

- 난수 $k$를 쓰면 같은 메시지에 서명할 때마다 서명이 달라진다. RFC 6979를 쓰면 같은 메시지에 같은 서명이 나온다.

- Public Key Recovery(공개키 복구): 서명 $(r, s)$와 해시 $z$에서 공개키 후보를 계산할 수 있다. Ethereum은 후보 중 하나를 지정하는 값(v 또는 y parity)을 서명에 함께 넣어, 트랜잭션에 공개키나 송신 주소를 넣지 않고 서명에서 송신 주소를 복구한다.

### 장점

- RSA보다 키와 서명이 짧다. 128비트 보안 강도에서 RSA는 3072비트 키와 384바이트 서명, ECDSA는 256비트 키와 64바이트 서명이다.

- 키 생성과 서명 생성이 RSA보다 빠르다.

- 표준(FIPS 186-5)이고 TLS, 인증서, 블록체인에서 널리 지원된다.

### 단점

- $k$ 관리에 실패하면 개인키가 유출된다.

- 서명 가변성이 있다.

- 서명 검증은 RSA보다 느리다. RSA는 작은 공개 지수를 써서 검증이 빠르다.

- $s$ 계산에 역원 $k^{-1}$이 들어가 구조가 선형이 아니다. 여러 참여자가 키를 나눠 갖고 함께 서명하는 Threshold Signature(임계 서명)나 서명 집계를 구현하기가 Schnorr 서명보다 복잡하다.

- 양자 컴퓨터의 Shor 알고리즘에 취약하다.

## 대표적인 곡선과 사용 사례

| **곡선** | **방정식** | **소수 $p$** | **사용처** |
| --- | --- | --- | --- |
| secp256k1 | $y^2 = x^3 + 7$ ($a = 0$, $b = 7$) | $2^{256} - 2^{32} - 977$ | Bitcoin, Ethereum |
| P-256 (secp256r1) | $y^2 = x^3 - 3x + b$ | $2^{256} - 2^{224} + 2^{192} + 2^{96} - 1$ | TLS, 인증서, WebAuthn(패스키) |
| P-384 (secp384r1) | $y^2 = x^3 - 3x + b$ | $2^{384} - 2^{128} - 2^{96} + 2^{32} - 1$ | TLS, 인증서 |

- Ethereum: 개인키는 secp256k1의 정수 $d$, 공개키는 $Q = dG$다. 주소는 공개키($x$, $y$ 좌표 64바이트)의 Keccak-256 해시값 중 마지막 20바이트다. 트랜잭션은 직렬화한 데이터의 Keccak-256 해시값에 ECDSA로 서명한다.

- Bitcoin: 기존 출력은 ECDSA로, Taproot 출력은 Schnorr 서명(BIP-340)으로 서명한다. 두 방식 모두 secp256k1을 쓴다.

- Ed25519는 ECDSA가 아니라 EdDSA다. Solana가 쓴다.

### ECDSA, EdDSA, Schnorr 비교

| **항목** | **ECDSA** | **EdDSA(Ed25519)** | **Schnorr(BIP-340)** |
| --- | --- | --- | --- |
| 곡선 | P-256, secp256k1 등 | edwards25519 | secp256k1 |
| 서명용 비밀값 | 난수 또는 RFC 6979 | 개인키와 메시지에서 결정적으로 유도 | 개인키, 메시지, 보조 난수에서 유도 |
| $s$의 구조 | $k^{-1}(z + rd)$. 역원 포함 | 선형 | 선형($s = k + ed$) |
| 서명 크기 | 64바이트 | 64바이트 | 64바이트 |
| 다중 서명, 임계 서명 | 복잡 | 비교적 단순 | 비교적 단순(MuSig2, FROST) |

## Summary

| **항목** | **내용** |
| --- | --- |
| 키 | 개인키 $d$(정수), 공개키 $Q = dG$(곡선 위의 점) |
| 관련 수학 문제 | ECDLP |
| 서명 | $R = kG$, $r = x_R \bmod n$, $s = k^{-1}(z + rd) \bmod n$ |
| 검증 | $w = s^{-1}$, $u_1 = zw$, $u_2 = rw$, $R' = u_1 G + u_2 Q$, $r = x_{R'} \bmod n$ 확인 |
| 서명 크기 | 64바이트(256비트 곡선) |
| 핵심 주의점 | $k$의 노출, 재사용, 편향은 개인키 유출로 이어짐. RFC 6979로 결정적 유도 |
| 가변성 | $(r, s)$와 $(r, n - s)$가 모두 유효. Ethereum은 $s \le n/2$로 제한 |
| 대표 곡선 | secp256k1(Bitcoin, Ethereum), P-256 |
| 양자 컴퓨터 | Shor 알고리즘에 취약 |

## References

- [NIST FIPS 186-5, Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)

- [RFC 6979, Deterministic Usage of DSA and ECDSA](https://www.rfc-editor.org/rfc/rfc6979.html)

- [SEC 2: Recommended Elliptic Curve Domain Parameters](https://www.secg.org/sec2-v2.pdf)

- [EIP-2: Homestead Hard-fork Changes](https://eips.ethereum.org/EIPS/eip-2)

- [BIP-340: Schnorr Signatures for secp256k1](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)
