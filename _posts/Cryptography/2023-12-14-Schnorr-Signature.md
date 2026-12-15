---
title: "Schnorr Signature"
date: 2023-12-14
categories: [Cryptography]
tags: [Cryptography, ECC, Digital Signature, Schnorr]
math: true
---

## What is Schnorr Signature?

### Definition

Schnorr Signature(슈노르 서명): Discrete Logarithm Problem(DLP, 이산로그 문제)의 어려움에 안전성을 두는 Digital Signature(디지털 서명) 방식.

- 출처: Claus-Peter Schnorr가 1989년 CRYPTO에서 발표한 [Efficient Identification and Signatures for Smart Cards](https://doi.org/10.1007/0-387-34805-0_22). 저널판은 1991년의 [Efficient Signature Generation by Smart Cards](https://link.springer.com/article/10.1007/BF00196725)다.

- 구조: 신원 확인 Protocol인 Schnorr Protocol에 Fiat–Shamir Heuristic을 적용한 것이다.

  - Schnorr Protocol: Prover가 Discrete Logarithm을 안다는 것을 Verifier와의 대화로 보인다.

  - Fiat–Shamir: Verifier의 무작위 Challenge를 Hash 값으로 바꾼다. Hash 입력에 Message를 넣으면 서명이 된다.

  - 두 개념은 [ZKP 글]({% post_url Cryptography/2026-04-06-zkp %}) 참고.

### Notation

타원곡선 위의 Schnorr Signature 기준.

- $G$: Generator(생성원). 곡선 위의 정해진 점

- $n$: $G$의 위수. $nG = \mathcal{O}$(무한원점)가 되는 가장 작은 양의 정수

- $x$: Private Key. $1 \le x \le n - 1$인 정수

- $X = xG$: Public Key. 곡선 위의 점

- $H$: Hash Function. 출력을 정수로 읽고 $\bmod n$을 취한다

- $\Vert$: Byte 열을 이어 붙이는 연산

예시는 숫자를 작게 하려고 $\bmod p$ 곱셈 Group을 쓴다. 대응 관계: $xG \leftrightarrow g^x \bmod p$, 점의 덧셈 $A + B \leftrightarrow$ 곱셈 $A \times B \bmod p$.

### Core Idea

- 서명자는 서명마다 새 비밀 값 $k$를 뽑아 $R = kG$를 만들고 $s = k + ex$를 공개한다.

- $e$는 $R$, Public Key, Message의 Hash다.

- $k$가 무작위이므로 $s$는 $x$를 가린다.

- 검증: $sG = R + eX$

기억할 것: 서명 식 $s = k + ex$는 Private Key에 대해 1차식이다. Schnorr Signature의 성질 대부분이 여기서 나온다.

- 여러 서명자가 같은 $e$를 쓰면 $s$의 합이 Public Key의 합에 대한 서명이 된다.

- 조건: $e$는 합친 Nonce와 합친 Public Key로 계산한 값이어야 한다. $e = H(R_1 + R_2 \Vert X_1 + X_2 \Vert m)$

- 각자 따로 만든 Schnorr 서명은 $e$가 서로 다르므로 더해도 유효한 서명이 되지 않는다(Linearity 참고).

## Why Schnorr Signature?

Bitcoin과 Ethereum은 secp256k1 곡선 위의 ECDSA를 쓴다([ECDSA 글]({% post_url Cryptography/2026-10-10-ECDSA %}) 참고). [BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)이 정리한, 같은 곡선 위에서 Schnorr가 ECDSA보다 나은 점 세 가지.

1. Provable Security: Random Oracle Model에서 타원곡선 DLP의 어려움만으로 SUF-CMA(Strong Unforgeability under Chosen Message Attack)가 증명된다. ECDSA에 대해 알려진 증명은 더 강한 가정을 쓴다.

2. Non-Malleability: SUF-CMA는 Non-Malleability를 포함한다. ECDSA는 $(r, s)$가 유효하면 $(r, n - s)$도 유효하다.

3. Linearity: 여러 참여자가 협력해서 Public Key의 합에 대해 유효한 서명 하나를 만들 수 있다. Multisignature와 Threshold Signature의 기반이다.

ECDSA가 다자간 서명에 불리한 이유:

- ECDSA 서명 식 $s = k^{-1}(z + rx)$에는 $k$의 역원이 있다.

- $k$와 $x$가 Share로 나뉘어 있으면 Share끼리 더하는 것만으로 이 식을 계산할 수 없다.

- 그래서 Threshold ECDSA가 Schnorr 기반 Threshold Signature보다 복잡하다([TSS 글]({% post_url Cryptography/2023-12-14-TSS %}) 참고).

## Background

### Discrete Logarithm Problem

- 문제: 위수 $n$인 Group에서 $X = xG$가 주어졌을 때 $x$를 찾는다.

- 비용: 적절히 고른 곡선에서 알려진 최선의 알고리즘은 약 $\sqrt{n}$번의 연산이 든다.

- secp256k1: $n \approx 2^{256}$이므로 약 $2^{128}$번.

### From Identification to Signature

Schnorr Protocol은 메시지 세 번으로 이루어진다.

$$
\begin{array}{lcl}
\textbf{Prover} & & \textbf{Verifier} \\[4pt]
k \text{를 무작위로 고른다},\ R = kG & \xrightarrow{\quad R \quad} & \\[4pt]
& \xleftarrow{\quad e \quad} & e \text{를 무작위로 고른다} \\[4pt]
s = k + ex \bmod n & \xrightarrow{\quad s \quad} & \\[4pt]
& & sG \overset{?}{=} R + eX
\end{array}
$$

Fiat–Shamir Heuristic:

- Verifier가 고르던 $e$를 $H(R \Vert X \Vert m)$으로 바꾼다.

- 대화가 없어지고 $(R, s)$가 Message $m$에 대한 서명이 된다.

- $e$는 $R$이 정해져야 계산된다. Prover가 $e$를 먼저 정하고 거기에 맞는 $R$을 만들 수는 없다.

주의: 대화형 Protocol의 Challenge와 완전히 같지는 않다.

- 대화형에서는 Verifier가 Prover와 독립으로 $e$를 고른다.

- 비대화형에서는 Prover가 $R$ 후보를 여러 개 넣어 보고 Hash 결과를 확인한 뒤 하나를 고를 수 있다.

- 그래서 안전성은 Hash를 Random Oracle로 보는 Random Oracle Model에서 분석하고, Challenge 공간이 충분히 커야 한다.

## How Schnorr Signature Works

### Key Generation

1. $1 \le x \le n - 1$인 $x$를 CSPRNG(Cryptographically Secure Pseudo-Random Number Generator)로 고른다.

2. $X = xG$

### Sign

1. 서명마다 새 Nonce $k$를 $1 \le k \le n - 1$에서 고른다.

2. $R = kG$

3. $e = H(R \Vert X \Vert m) \bmod n$

4. $s = (k + ex) \bmod n$

5. 서명은 $(R, s)$

Key Prefixing: Hash 입력에 Public Key $X$를 넣는 것.

- 빼면($e = H(R \Vert m)$) 서명 $(R, s)$를 Public Key $X + aG$에 대한 서명 $(R, s + ae)$로 바꿀 수 있다(Related-Key Attack). $(s + ae)G = R + eX + aeG = R + e(X + aG)$이기 때문이다.

- [BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki): BIP-32의 일반 파생이나 Taproot처럼 기존 Key에 값을 더해 새 Key를 만드는 경우에 문제가 된다.

- 일반 파생은 [HD Wallet 글]({% post_url Blockchain/2023-12-14-HD-Wallet %}) 참고.

### Verify

1. $e = H(R \Vert X \Vert m) \bmod n$

2. $sG = R + eX$인지 확인한다.

### Why the Verification Equation Holds

$$
sG = (k + ex)G = kG + e(xG) = R + eX
$$

ECDSA와 달리 검증에 역원 계산이 없다.

#### Example: Sign and Verify

설정: $p = 23$, $n = 11$, $g = 2$. 2를 11번 곱하면 mod 23으로 1이 된다($2^{11} \equiv 1 \pmod{23}$). Public Key와 $R$은 mod 23으로, $s$는 mod 11로 계산한다.

Key: $x = 4$, $X = 2^4 \bmod 23 = 16$

서명:

$$
\begin{aligned}
k &= 7, \qquad R = 2^7 \bmod 23 = 13 \\
e &= 5 \\
s &= 7 + 5 \times 4 = 27 \equiv 5 \pmod{11}
\end{aligned}
$$

$e$는 실제로는 $H(R \Vert X \Vert m) \bmod n$이다. 여기서는 값을 정해 둔다. 서명은 $(R, s) = (13, 5)$다.

검증:

$$
\begin{aligned}
g^s &= 2^5 = 32 \equiv 9 \pmod{23} \\
R \times X^e &= 13 \times 16^5 \\
&\qquad 16^2 = 256 \equiv 3, \quad 16^4 \equiv 3^2 = 9, \quad 16^5 \equiv 9 \times 16 = 144 \equiv 6 \\
&\equiv 13 \times 6 = 78 \equiv 9 \pmod{23}
\end{aligned}
$$

양쪽이 9로 같으므로 통과한다.

#### Example: Nonce Reuse

같은 Private Key와 같은 $k$로 만든 서명 두 개가 있고 두 Challenge가 다르면($e \not\equiv e^\prime \pmod n$) Private Key가 계산된다. 위 예시와 같은 $x = 4$, $k = 7$을 쓴다.

$$
\begin{aligned}
\text{서명 1:}\quad & e = 5, \quad s = 5 \\
\text{서명 2:}\quad & e^\prime = 9, \quad s^\prime = 7 + 9 \times 4 = 43 \equiv 10 \pmod{11}
\end{aligned}
$$

두 서명의 $R$이 같은 13이므로 같은 $k$를 썼다는 것이 보인다. $s - s^\prime = (e - e^\prime)x$이므로

$$
\begin{aligned}
x &= \frac{s - s^\prime}{e - e^\prime} = \frac{5 - 10}{5 - 9} = \frac{-5}{-4} \equiv 5 \times 4^{-1} \pmod{11} \\
4^{-1} &\equiv 3 \pmod{11} \qquad (4 \times 3 = 12 \equiv 1) \\
x &\equiv 5 \times 3 = 15 \equiv 4 \pmod{11}
\end{aligned}
$$

Private Key $x = 4$가 복원된다.

- $e = e^\prime$이면 분모 $e - e^\prime$이 0이라 이 식으로는 복원되지 않는다. 같은 Key, 같은 $k$, 같은 Message면 $e$도 같고 서명도 같은 값이 나온다.

- 다른 Message에 서명하면 $e$가 Hash 값이므로 사실상 항상 $e \ne e^\prime$이다.

Nonce 편향(Bias):

- $k$가 재사용되지 않아도 분포가 치우쳐 있으면 공격 대상이 된다. 여러 서명을 모아 Lattice 기법으로 Private Key를 찾는 공격이 알려져 있다.

- 성립 여부는 편향의 크기와 형태, 모은 서명의 수에 달려 있다. 편향이 있다고 해서 항상 Private Key가 드러나는 것은 아니다.

- ECDSA에서의 같은 문제는 [ECDSA 글]({% post_url Cryptography/2026-10-10-ECDSA %})의 Nonce Reuse 참고.

### Linearity

서명자 두 명이 각자 $x_1$, $x_2$와 $k_1$, $k_2$를 가진다.

- 합친 값: $R = R_1 + R_2$, $X = X_1 + X_2$

- 공통 Challenge: $e = H(R \Vert X \Vert m)$. 두 서명자가 합친 $R$과 $X$로 계산한 같은 값을 쓴다.

- 부분 서명: $s_i = k_i + e x_i$

$$
s_1 + s_2 = (k_1 + k_2) + e(x_1 + x_2)
$$

- $(R, s_1 + s_2)$는 Public Key $X$에 대한 보통의 Schnorr Signature다.

- 검증자는 서명자가 몇 명인지 알 수 없다.

- 주의: 각자 $e_i = H(R_i \Vert X_i \Vert m)$으로 따로 만든 서명은 더할 수 없다. $e$가 다르면 위 식처럼 묶이지 않는다.

#### Example: Two-Party Signature

설정은 위와 같다($p = 23$, $n = 11$, $g = 2$).

$$
\begin{aligned}
\text{서명자 1:}\quad & x_1 = 4, \quad X_1 = 16, \quad k_1 = 2, \quad R_1 = 4 \\
\text{서명자 2:}\quad & x_2 = 3, \quad X_2 = 8, \quad k_2 = 5, \quad R_2 = 9
\end{aligned}
$$

합친 Public Key와 Nonce:

$$
\begin{aligned}
X &= X_1 \times X_2 = 128 \equiv 13 \pmod{23} \qquad (= 2^7,\ 4 + 3 = 7) \\
R &= R_1 \times R_2 = 36 \equiv 13 \pmod{23} \\
e &= 6
\end{aligned}
$$

$e$는 실제로는 $H(R \Vert X \Vert m)$이다. 합친 $R$과 $X$로 계산한다.

부분 서명:

$$
\begin{aligned}
s_1 &= 2 + 6 \times 4 = 26 \equiv 4 \pmod{11} \\
s_2 &= 5 + 6 \times 3 = 23 \equiv 1 \pmod{11} \\
s &= s_1 + s_2 = 4 + 1 = 5
\end{aligned}
$$

검증:

$$
\begin{aligned}
g^s &= 2^5 \equiv 9 \pmod{23} \\
R \times X^6 &= 13 \times 13^6 \\
&\qquad 13^2 = 169 \equiv 8, \quad 13^4 \equiv 64 \equiv 18, \quad 13^6 \equiv 18 \times 8 = 144 \equiv 6 \\
&\equiv 13 \times 6 = 78 \equiv 9 \pmod{23}
\end{aligned}
$$

양쪽이 9로 같으므로 통과한다.

#### Example: Rogue-Key Attack

Public Key를 그대로 더하면 생기는 문제. 공격자가 상대의 Public Key를 본 뒤 자기 Public Key를 정하면, 합친 Key의 Private Key를 혼자 알게 된다.

정직한 서명자의 Public Key는 $X_1 = 16$이다. 공격자는 자기가 아는 값 $a = 6$을 고르고, 자기 Public Key를 다음과 같이 정한다.

$$
\begin{aligned}
X_2^\prime &= g^a \times X_1^{-1} = 2^6 \times 16^{-1} \pmod{23} \\
16^{-1} &\equiv 13 \pmod{23} \qquad (16 \times 13 = 208 \equiv 1) \\
X_2^\prime &\equiv 64 \times 13 \equiv 18 \times 13 = 234 \equiv 4 \pmod{23}
\end{aligned}
$$

합친 Key는 $g^a$가 된다.

$$
X = X_1 \times X_2^\prime = 16 \times 4 = 64 \equiv 18 = 2^6 \pmod{23}
$$

공격자는 $a = 6$만으로 $X$에 대한 서명을 혼자 만든다.

$$
\begin{aligned}
k &= 3, \quad R = 2^3 = 8, \quad e = 8 \\
s &= 3 + 8 \times 6 = 51 \equiv 7 \pmod{11} \\
g^s &= 2^7 = 128 \equiv 13 \pmod{23} \\
R \times X^8 &= 8 \times 18^8 = 8 \times 2^{48} \equiv 8 \times 2^{4} = 128 \equiv 13 \pmod{23} \qquad (48 \equiv 4 \pmod{11})
\end{aligned}
$$

양쪽이 13으로 같으므로 통과한다.

- 이 예시는 Group이 작아서 $X_2^\prime$의 Discrete Logarithm($4 = 2^2$)이 바로 보인다. 실제 크기의 Group에서는 공격자도 $X_2^\prime$의 Private Key를 모른다. 그래도 합친 Key의 Private Key는 안다.

- 방어 1: 각자 자기 Private Key를 안다는 증명(Proof of Possession)을 내게 한다.

- 방어 2: MuSig처럼 Public Key마다 Hash로 정한 계수를 곱해서 더한다.

### BIP-340

[BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki): secp256k1과 SHA-256 위의 Schnorr Signature를 Byte 단위까지 정한 표준.

- Bitcoin은 [BIP-341](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki)(Taproot), [BIP-342](https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki)(Tapscript)와 함께 2021년 11월 블록 709,632에서 활성화했다. BIP-341의 Deployment 절이 `min_activation_height`를 709632로 정했고, 실제로 그 높이에서 활성화되었다고 적는다.

#### Encoding

- Public Key: 점 $P$의 x 좌표 32 Byte만 쓴다(X-only Public Key). y 좌표는 짝수인 쪽으로 정한다. 압축 Public Key 형식에서 앞의 `0x02`를 뗀 것과 같다.

- 서명: $R$의 x 좌표 32 Byte + $s$ 32 Byte = 64 Byte. $R$도 y 좌표가 짝수인 쪽으로 정한다.

- 비교: ECDSA 서명은 DER(Distinguished Encoding Rules) 형식이라 길이가 가변이고 최대 72 Byte, 압축 Public Key는 33 Byte다.

짝수 y 제약을 맞추는 방법:

- $P = d^\prime G$의 y가 홀수이면 $d = n - d^\prime$을 쓴다. $-P$는 x 좌표가 같고 y가 $p - y$이므로 짝수가 된다. Nonce도 같은 방식으로 부호를 반전한다.

- BIP-340: 이 제약은 안전성을 낮추지 않는다. X-only Public Key의 Discrete Logarithm을 빠르게 구하는 알고리즘이 있으면, 그 결과를 필요에 따라 부호 반전해서 일반 Public Key의 Discrete Logarithm도 구할 수 있기 때문이다.

#### Tagged Hash

용도마다 다른 Hash를 쓰기 위해 Tag를 붙인다.

$$
\mathrm{hash}_{\mathit{tag}}(x) = \mathrm{SHA256}\big(\mathrm{SHA256}(\mathit{tag}) \Vert \mathrm{SHA256}(\mathit{tag}) \Vert x\big)
$$

- Tag는 `BIP0340/challenge`, `BIP0340/aux`, `BIP0340/nonce` 세 가지다.

- 앞의 64 Byte는 고정값이고 SHA-256의 Block 크기도 64 Byte다. 구현은 이 Block을 처리한 상태를 초기값으로 미리 계산해 둘 수 있다.

- 목적: 같은 Hash 함수를 다른 Protocol에서 다른 의미로 쓸 때 입력이 겹치는 것을 막는다. BIP-340은 Nonce 생성 함수가 다른 Scheme에 복사되면 Nonce가 재사용되어 Private Key가 드러날 수 있다는 예를 든다.

#### Signing

입력: Private Key $sk$, Message $m$, 32 Byte 보조 난수 $a$.

$$
\begin{aligned}
d^\prime &= \mathrm{int}(sk) && \text{0이거나 } n \text{ 이상이면 실패} \\
P &= d^\prime G \\
d &= \begin{cases} d^\prime & P \text{의 y가 짝수} \\ n - d^\prime & P \text{의 y가 홀수} \end{cases} \\
t &= \mathrm{bytes}(d) \oplus \mathrm{hash}_{\text{BIP0340/aux}}(a) \\
\mathit{rand} &= \mathrm{hash}_{\text{BIP0340/nonce}}\big(t \Vert \mathrm{bytes}(P) \Vert m\big) \\
k^\prime &= \mathrm{int}(\mathit{rand}) \bmod n && \text{0이면 실패} \\
R &= k^\prime G \\
k &= \begin{cases} k^\prime & R \text{의 y가 짝수} \\ n - k^\prime & R \text{의 y가 홀수} \end{cases} \\
e &= \mathrm{int}\big(\mathrm{hash}_{\text{BIP0340/challenge}}(\mathrm{bytes}(R) \Vert \mathrm{bytes}(P) \Vert m)\big) \bmod n \\
\mathit{sig} &= \mathrm{bytes}(R) \Vert \mathrm{bytes}\big((k + ed) \bmod n\big)
\end{aligned}
$$

- $\mathrm{bytes}(P)$는 x 좌표 32 Byte다.

- Nonce는 Private Key, Public Key, Message, 보조 난수로 정한다.

- Synthetic Nonce: 보조 난수에 서명 시점의 새 난수를 넣은 경우. BIP-340이 권장하는 기본 방식이며 Fault Injection과 Side-Channel 공격에 대한 방어를 높인다.

- 결정적 Nonce: 보조 난수를 고정값(예: 32 Byte의 0)으로 둔 경우. 이때도 Nonce는 Message마다 달라진다.

- 정리: BIP-340 서명이 항상 결정적인 것은 아니다. 보조 난수를 어떻게 넣느냐에 따라 달라진다.

- 보조 난수의 품질은 Side-Channel을 제외한 안전성에는 영향을 주지 않는다.

$\mathrm{int}(\mathit{rand}) \bmod n$의 편향:

- mod 연산은 원래 편향을 만든다.

- secp256k1의 $n$은 $2^{256}$에 매우 가까워서 $1 - n / 2^{256} \approx 1.27 \times 2^{-128}$이다. BIP-340은 이 편향이 관측되지 않는다고 적는다.

- Lattice 공격의 대상이 되는 Nonce 편향과는 크기가 다른 문제다.

#### Verification

입력: Public Key $pk$(32 Byte), Message $m$, 서명 $\mathit{sig}$(64 Byte).

$$
\begin{aligned}
P &= \mathrm{lift\_x}\big(\mathrm{int}(pk)\big) && \text{x 좌표에서 y가 짝수인 점을 복원. 실패하면 거부} \\
r &= \mathrm{int}(\mathit{sig}[0:32]) && r \ge p \text{ 이면 거부} \\
s &= \mathrm{int}(\mathit{sig}[32:64]) && s \ge n \text{ 이면 거부} \\
e &= \mathrm{int}\big(\mathrm{hash}_{\text{BIP0340/challenge}}(\mathit{sig}[0:32] \Vert pk \Vert m)\big) \bmod n \\
R &= sG - eP
\end{aligned}
$$

$R$이 무한원점이거나, $R$의 y가 홀수이거나, $R$의 x 좌표가 $r$과 다르면 거부한다.

#### Example: BIP-340 Test Vector 0

[BIP-340 Test Vector](https://github.com/bitcoin/bips/blob/master/bip-0340/test-vectors.csv)의 첫 줄. 위 Signing 절차를 Python으로 구현해서 같은 값이 나오는 것을 확인했다.

```
secret key   = 0000000000000000000000000000000000000000000000000000000000000003
public key   = F9308A019258C31049344F85F89D5229B531C845836F99B08601F113BCE036F9
aux_rand     = 0000000000000000000000000000000000000000000000000000000000000000
message      = 0000000000000000000000000000000000000000000000000000000000000000
signature    = E907831F80848D1069A5371B402410364BDF1C5F8307B0084C55F1CE2DCA8215
               25F66A4A85EA8B71E482A74F382D2CE5EBEEE8FDB2172F477DF4900D310536C0
```

Public Key는 $3G$의 x 좌표이고, 서명의 앞 32 Byte가 $r$, 뒤 32 Byte가 $s$다.

#### Batch Verification

BIP-340 서명에는 $R$이 들어 있어서 검증식 $sG = R + eP$를 점들의 1차식으로 쓸 수 있다. 그래서 서명 $u$개를 한 번에 검증할 수 있다. 검증자가 무작위 계수 $a_i$($a_1 = 1$)를 골라 다음을 확인한다.

$$
\Big(\sum_{i=1}^{u} a_i s_i\Big) G = \sum_{i=1}^{u} a_i R_i + \sum_{i=1}^{u} (a_i e_i) P_i
$$

- 빠른 이유: 여러 점의 스칼라 곱의 합은 하나씩 계산하는 것보다 빠르게 계산하는 알고리즘이 있다.

- 무작위 계수가 필요한 이유: 없으면 서로 상쇄되도록 만든 잘못된 서명 두 개가 함께 통과할 수 있다.

- 보장: 모든 서명이 유효하면 항상 통과한다. 하나라도 유효하지 않으면 무시할 수 있는 확률로만 통과한다.

### MuSig2

MuSig2: [Nick, Ruffing, Seurin이 2021년에 발표한](https://eprint.iacr.org/2020/1261) Multisignature Scheme.

- [BIP-327](https://github.com/bitcoin/bips/blob/master/bip-0327.mediawiki)이 BIP-340과 호환되는 형태로 정한다.

- 결과는 합친 Public Key에 대한 보통의 BIP-340 서명이다.

- **MuSig2는 n-of-n이다.** Key 합치기에 참여한 모든 서명자가 서명에 참여해야 한다. BIP-327도 t-of-n Threshold Signature Scheme이 아니라고 명시한다.

- n명 중 t명만으로 서명하려면 FROST 같은 Threshold Signature Scheme이 필요하다([TSS 글]({% post_url Cryptography/2023-12-14-TSS %}) 참고).

#### Key Aggregation

Rogue-Key Attack을 막기 위해 Public Key마다 계수를 곱한다. 서명자는 $u$명이다.

$$
\begin{aligned}
L &= H_{\mathrm{agg}}(X_1 \Vert X_2 \Vert \cdots \Vert X_u) \\
a_i &= H_{\mathrm{coef}}(L \Vert X_i) \\
\tilde{X} &= a_1 X_1 + a_2 X_2 + \cdots + a_u X_u
\end{aligned}
$$

- $L$은 Public Key 목록 전체의 Hash다. $a_i$의 예외는 아래 MuSig2* 참고.

- $L$이 Public Key 목록 전체에 의존한다. 공격자가 자기 Key를 바꾸면 $L$이 바뀌고, Hash로 정하는 계수들이 함께 바뀐다.

- 그래서 상대의 Key를 상쇄하도록 자기 Key를 고를 수 없다.

- Key 합치기는 대화 없이 각자 계산한다.

MuSig2* 최적화(BIP-327이 채택):

- 목록에서 첫 Key와 다른 값으로 처음 나오는 Key(두 번째 서로 다른 Key)의 계수는 Hash 없이 1로 고정한다.

- 그 Key와 같은 값의 Key가 목록에 여러 번 나오면 그 Key들의 계수도 모두 1이다.

- 따라서 "Key를 바꾸면 모든 계수가 바뀐다"는 정확하지 않다. 바뀌는 것은 Hash로 정하는 계수들이다.

- 효과: 점 곱셈 하나를 줄인다. 안전성은 MuSig2 논문 부록에서 증명되어 있다.

#### Signing

서명자마다 Nonce를 두 개씩 쓴다. Broadcast Round는 두 번이다. Message가 필요한 계산과 필요 없는 계산을 구분해서 본다.

**Round 1 (Message 없이 가능).**

- NonceGen: 서명자 $i$가 $k_{i,1}$, $k_{i,2}$를 고른다(`secnonce`). $R_{i,1} = k_{i,1}G$, $R_{i,2} = k_{i,2}G$를 보낸다(`pubnonce`).

- NonceAgg: $R_1 = \sum_i R_{i,1}$, $R_2 = \sum_i R_{i,2}$를 계산한다(`aggnonce`).

**Session 값 (Message 필요. BIP-327의 `GetSessionValues`).**

$$
\begin{aligned}
b &= H_{\mathrm{non}}(R_1 \Vert R_2 \Vert \tilde{X} \Vert m) \\
R &= R_1 + bR_2 \\
e &= H_{\mathrm{sig}}(R \Vert \tilde{X} \Vert m)
\end{aligned}
$$

**Round 2.**

- Sign: 서명자 $i$가 $s_i = k_{i,1} + b\,k_{i,2} + e\,a_i x_i$를 보낸다.

- PartialSigAgg: $s = \sum_i s_i$. 서명은 $(R, s)$다.

검증식은 다음과 같고, BIP-340 검증을 통과한다.

$$
sG = R_1 + bR_2 + e\sum_i a_i X_i = R + e\tilde{X}
$$

- BIP-340의 짝수 y 처리 때문에 실제 절차에는 부호 반전이 더 들어간다.

- $b$와 $e$의 Hash 입력에 $m$이 있다. Round 1에 속하는 것은 Nonce 생성, 교환, 집계까지다.

#### Why Two Nonces

Nonce를 하나만 쓰고 $R_i$를 바로 주고받는 2-Round 방식은 안전하지 않다.

- 공격: 공격자가 여러 서명 Session을 동시에 열고, 정직한 서명자의 $R_i$를 본 뒤 자기 Nonce를 고른다. Wagner의 Generalized Birthday 알고리즘으로 서명을 위조할 수 있다.

- [Drijvers 등은 2019년에 이 문제로 당시의 2-Round Multisignature 증명들이 성립하지 않음을 보였다](https://eprint.iacr.org/2018/417).

- [Benhamouda 등은 2020년에 이 공격을 다항 시간으로 만드는 ROS 공격을 발표했다](https://eprint.iacr.org/2020/945).

해결 방식 비교:

- [MuSig](https://eprint.iacr.org/2018/068): $R_i$의 Hash를 먼저 Commit하는 Round를 하나 더 둔다. 3 Round.

- MuSig2: Nonce를 둘로 하고 $b$로 섞는다. $b$가 모든 서명자의 Nonce와 Message에 의존하므로, 공격자가 Nonce를 바꾸면 최종 $R$이 예측할 수 없게 바뀐다. 2 Round.

#### Nonce Handling

미리 해 둘 수 있는 부분:

- pubnonce 생성, 교환, 집계는 Message와 서명자 목록이 정해지기 전에 할 수 있다.

- Message가 정해지면 $b$, $R$, $e$를 계산하고 Round 2 하나로 서명한다.

- BIP-327: 이렇게 쓰면 Nonce를 더 오래 보관하게 되므로 재사용하지 않도록 더 주의해야 한다.

secnonce 재사용 금지:

- BIP-327: 같은 `secnonce`로 `Sign`을 두 번 실행하면 안 된다. 그렇게 나온 부분 서명들에서 Private Key를 추출하는 것이 가능하다.

- 식으로 보면 $s_i = k_{i,1} + b\,k_{i,2} + e\,a_i x_i$에서 $k_{i,1}$, $k_{i,2}$는 그대로이고 $b$, $e$만 바뀐 식이 쌓인다.

- Session 값이 완전히 같으면 같은 부분 서명이 다시 나올 뿐이다. 그래서 "항상 드러난다"가 아니라 "추출이 가능해진다"가 정확한 표현이다.

- 구현은 실수로 인한 재사용을 막기 위해 `Sign`이 읽은 `secnonce`를 0으로 덮어써서 지울 수 있다.

결정적 Nonce:

- 원칙: BIP-327의 `NonceGen`은 $k_{i,1}$, $k_{i,2}$를 Session 값에서 결정적으로 만들면 안 된다. 고품질 난수가 필요하다.

- 이유: 악의적인 공동 서명자가 자기 Nonce만 바꿔서 같은 Message로 Session을 다시 열면, 정직한 서명자는 같은 Nonce로 다른 $b$, $e$에 서명하게 된다.

- BIP-340도 Multisignature Scheme에서는 기본 서명 알고리즘의 Nonce 생성이나 다른 결정적 방식이 일반적으로 안전하지 않다고 명시한다.

- 예외: BIP-327은 `DeterministicSign`을 따로 정의한다.

  - 대상: Nonce를 마지막에 내는 서명자 한 명.

  - 조건: 다른 모든 서명자의 pubnonce를 먼저 받는다. 이를 합친 `aggothernonce`와 Message, 합친 Public Key가 Nonce를 만드는 Hash의 입력에 들어간다.

  - 다른 서명자가 Nonce를 바꾸면 이 서명자의 Nonce도 바뀐다.

  - 이 서명자는 `secnonce`를 보관하지 않는 Stateless 방식으로 동작한다.

상태 보관:

- 일반적으로 MuSig2 서명자는 Stateful이다. `secnonce`를 만든 뒤 다른 서명자의 pubnonce나 aggnonce를 받을 때까지 안전하게 보관해야 한다.

- 서명자 중 한 명은 Stateless가 될 수 있다. 다른 서명자의 pubnonce와 Session 값이 모두 정해진 뒤에 `NonceGen`, `NonceAgg`, `Sign`을 이어서 실행하는 경우다.

#### Security

- MuSig2는 [Algebraic One-More Discrete Logarithm(AOMDL) 가정 아래에서 안전성이 증명되었다](https://github.com/bitcoin/bips/blob/master/bip-0327.mediawiki). 단일 서명 Schnorr의 DL 가정보다 강하고 OMDL보다 약한 가정이다.

- Nonce 두 개짜리 변형(BIP-327이 채택): Random Oracle Model + Algebraic Group Model에서 증명.

- Nonce 네 개짜리 변형: Random Oracle Model만으로 증명.

## Security Model

### Guarantees

Schnorr Signature는 Random Oracle Model에서 DLP가 어렵다는 가정 아래 SUF-CMA 안전성을 가진다.

- Private Key를 모르는 공격자는 원하는 Message에 대한 서명을 얼마든지 받아 보더라도 새로운 유효한 서명을 만들 수 없다.

- "새로운 서명"에는 이미 받은 Message에 대한 다른 서명도 포함된다. 그래서 서명을 변형해서 다른 유효한 서명을 만드는 Malleability가 없다.

- 증명은 [Pointcheval과 Stern](https://www.di.ens.fr/~pointche/Documents/Papers/2000_joc.pdf)의 Forking Lemma를 쓴다.

### Assumptions

- DLP가 어렵다.

- Hash 함수가 Random Oracle처럼 동작한다.

- Nonce $k$가 서명마다 균등하고 예측할 수 없으며 재사용되지 않는다.

### Non-Guarantees

**Nonce가 잘못 만들어지면 Private Key가 위험해진다.** 이 성질은 ECDSA와 같다.

- 재사용: 같은 Key와 같은 $k$로 서로 다른 $e$에 서명하면 서명 두 개로 Private Key가 계산된다(Nonce Reuse 예시 참고).

- 편향: 편향의 크기와 형태, 모은 서명의 수에 따라 Private Key 복원으로 이어질 수 있다. 편향이 있으면 반드시 드러난다는 뜻은 아니다.

- BIP-340의 $\bmod n$ 편향(약 $1.27 \times 2^{-128}$)은 관측되지 않는 크기라서 여기에 해당하지 않는다.

**Multisignature의 안전성은 단일 서명의 안전성에서 따라 나오지 않는다.**

- SUF-CMA는 서명자가 한 명이라는 가정 위의 정의다.

- Key를 그대로 더하면 Rogue-Key Attack이, Nonce를 그대로 주고받으면 ROS 공격이 가능하다.

- MuSig2 같은 Protocol은 따로 증명되어야 하고, 다른 가정을 쓴다.

**서명은 Message가 무엇인지 보장하지 않는다.**

- 서명은 주어진 Byte 열을 Private Key 소유자가 승인했다는 것만 보인다.

- 서명자가 의도하지 않은 내용에 서명하게 만드는 공격은 서명 Scheme이 막지 못한다.

**양자 컴퓨터에 안전하지 않다.** Shor 알고리즘은 DLP를 다항 시간에 푼다. ECDSA와 EdDSA도 마찬가지다.

## Advantages and Limitations

### Advantages

- **안전성 증명이 단순하다.** DLP와 Random Oracle만으로 증명된다(Security Model 참고).

- **Malleability가 없다.** ECDSA의 $(r, n - s)$ 같은 변형이 없다.

- **선형이다.** Multisignature, Threshold Signature, Adaptor Signature를 만들 수 있다. 결과는 단일 서명과 구별되지 않는다(Linearity 참고).

- **Batch Verification이 효율적이다.** BIP-340의 $(R, s)$ 형식에서 여러 서명을 한 번에 검증한다.

- **크기가 고정이고 작다.** BIP-340에서 Public Key 32 Byte, 서명 64 Byte다.

ECDSA의 Batch Verification에 대한 정확한 표현:

- 불가능한 것은 아니다. 표준 ECDSA 서명 형식을 바꾸지 않고 Batch로 검증하는 연구가 있다([Karati와 Das, 2014](https://link.springer.com/chapter/10.1007/978-3-319-07536-5_26)).

- BIP-340의 설명: 표준화된 ECDSA 서명 형식은 추가 Witness 데이터 없이는 개별 검증보다 효율적으로 Batch 검증할 수 없다.

- 정리: 차이는 가능과 불가능이 아니라 효율적인 Batch 검증에 제약이 있느냐다.

### Limitations

**Nonce 관리에 의존한다.**

- 단일 서명: BIP-340처럼 Nonce를 Private Key, Message, 보조 난수에서 유도해서 난수 생성기 고장의 영향을 줄인다.

- MuSig2: `NonceGen`은 결정적 방식을 쓸 수 없고, 일반적으로 서명자가 `secnonce`를 보관해야 한다. 예외는 마지막 서명자 한 명의 `DeterministicSign`이다.

**다자간 서명에는 별도 Protocol이 필요하다.** 선형성만으로는 안전하지 않다. Rogue-Key Attack과 ROS 공격을 막는 장치가 필요하다.

**Public Key 복원이 안 된다.**

- ECDSA는 서명과 Message에서 Public Key 후보를 계산할 수 있다. $(r, s)$와 Message만으로는 후보가 여러 개 나온다.

- Ethereum은 후보 중 하나를 정하는 복구 정보를 서명에 함께 둔다. Legacy Transaction의 `v`, [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559) Transaction의 `signature_y_parity`다. 이 정보가 있어서 Transaction에 Public Key를 넣지 않는다.

- BIP-340: Public Key를 Hash 입력에 넣는 Key Prefixing 때문에 Public Key 복원을 쓸 수 없다.

### Trade-off

**secp256k1 위의 ECDSA 대 BIP-340 Schnorr.**

| 항목 | ECDSA (Bitcoin) | Schnorr (BIP-340) |
| --- | --- | --- |
| 서명 식 | $s = k^{-1}(z + rx)$ | $s = k + ex$ |
| 서명 크기 | DER, 가변, 최대 72 Byte | 64 Byte 고정 |
| Public Key 크기 | 33 Byte (압축) | 32 Byte (X-only) |
| 안전성 증명 | 더 강한 가정 필요 | ROM + DLP |
| Malleability | $(r, n - s)$ 변형 가능 | 없음 |
| Batch Verification | 표준 형식으로는 효율에 제약 | 효율적 |
| Key 합치기 | 복잡한 Protocol 필요 | 선형성으로 가능 |
| Public Key 복원 | 복구 정보가 있으면 가능 | 불가 |

**단일 서명의 Nonce 대 다자간 서명의 Nonce.**

- 단일 서명: Nonce를 Key와 Message에서 유도하는 것이 난수 생성기 고장에 대한 방어다.

- 다자간 서명: 다른 서명자가 Session을 조작할 수 있다. 자기 입력만으로 Nonce를 결정적으로 만들면 오히려 Nonce 재사용이 생긴다.

- 다자간에서 결정적 Nonce가 허용되는 경우: 다른 모든 서명자의 Nonce를 입력에 넣는 마지막 서명자(`DeterministicSign`).

## Use Cases

**Bitcoin Taproot.**

- BIP-341의 Taproot Output은 BIP-340 Public Key 하나를 담는다.

- 여러 명이 MuSig2로 합친 Key를 쓰면, [BIP-327](https://github.com/bitcoin/bips/blob/master/bip-0327.mediawiki)이 설명하듯 n-of-n을 `OP_CHECKSIGADD`로 구현하는 것보다 작고 검증 비용이 낮다. 관찰자는 단일 서명자의 Output과 구별할 수 없다.

- Script 조건은 Public Key에 Tweak으로 Commit되어 있다. 쓰는 경로에 따라 공개되는 범위가 다르다.

  - Key Path Spend: 서명 하나로 쓴다. Script는 공개되지 않는다.

  - Script Path Spend: 실제로 쓴 Script 하나와 Control Block(Internal Key, Merkle 경로)이 공개된다. 쓰지 않은 나머지 Script는 공개되지 않는다.

**EdDSA.**

- Twisted Edwards Curve 위의 Schnorr Signature 변형이다.

- Nonce를 Private Key와 Message의 Hash로 정하고, Hash 입력에 Public Key를 넣는다([EdDSA 글]({% post_url Cryptography/2026-10-10-EdDSA %}) 참고).

- Solana, Aptos, Sui의 기본 서명 방식인 Ed25519가 여기에 속한다.

**Threshold Signature.** FROST는 Schnorr Signature의 선형성과 Shamir Secret Sharing을 결합해서 t-of-n 서명을 만든다. 결과는 보통의 Schnorr 서명이다([TSS 글]({% post_url Cryptography/2023-12-14-TSS %}) 참고).

**Adaptor Signature.**

- 서명자가 Nonce $R$에 알려진 점 $T = tG$를 더해서 미완성 서명을 만든다.

- 완성된 서명이 공개되면 두 값의 차이로 $t$가 드러난다.

- [BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki): 이것으로 Script 없이 서로 다른 Transaction의 원자성을 보장하는 Atomic Swap과 Payment Channel을 만들 수 있다.

## Summary

- 서명: $R = kG$, $e = H(R \Vert X \Vert m)$, $s = k + ex$. 검증: $sG = R + eX$.

- 서명 식이 $x$에 대해 1차식이라서 서명을 합칠 수 있다. 조건은 모든 서명자가 합친 $R$과 $X$로 계산한 같은 $e$를 쓰는 것이다.

- Nonce 재사용: 같은 Key, 같은 $k$, 다른 $e$이면 $x = (s - s^\prime) / (e - e^\prime) \bmod n$.

- Key를 그대로 더하면 Rogue-Key Attack, Nonce를 그대로 주고받으면 ROS 공격이 가능하다. 그래서 MuSig2가 필요하다.

- BIP-340: X-only Public Key 32 Byte, 서명 64 Byte, Tagged Hash, 짝수 y, 보조 난수를 쓰는 Synthetic Nonce.

- MuSig2: n-of-n. Nonce 두 개와 $b$. Round 1(Nonce 생성, 교환, 집계)은 Message 없이 가능하고 $b$, $R$, $e$는 Message가 필요하다.

- MuSig2의 Nonce: `NonceGen`은 결정적 방식 금지, `secnonce` 재사용 금지. 예외는 마지막 서명자의 `DeterministicSign`.

- ECDSA와의 차이: 역원 없음, Malleability 없음, 효율적인 Batch 검증, Public Key 복원 불가.
