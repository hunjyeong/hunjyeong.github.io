---
title: "Hash Function and MAC"
date: 2023-12-14
categories: [Cryptography]
tags: [Cryptography, Hash Function, MAC, HMAC]
math: true
---

## What is Hash Function?

### Definition

Cryptographic Hash Function(암호학적 해시 함수): 임의 길이의 입력을 정해진 길이의 출력으로 바꾸는 함수.

- Key가 없다. 같은 입력에는 항상 같은 출력을 낸다.

- 출력을 Digest라고 부른다.

"암호학적"이 요구하는 세 성질(출력 길이 $n$ Bit, 이상적인 Hash 함수 기준의 공격 비용):

| 성질 | 내용 | 비용 |
| --- | --- | --- |
| Preimage Resistance | 출력 $h$가 주어졌을 때 $H(m) = h$인 $m$을 찾기 어렵다 | 약 $2^n$ |
| Second Preimage Resistance | 입력 $m_1$이 주어졌을 때 $H(m_1) = H(m_2)$인 다른 $m_2$를 찾기 어렵다 | 약 $2^n$ |
| Collision Resistance | $H(m_1) = H(m_2)$인 서로 다른 $m_1$, $m_2$를 아무것이나 찾기 어렵다 | 약 $2^{n/2}$ (Birthday Paradox) |

SHA-256의 보안 강도([NIST SP 800-107 Rev. 1](https://csrc.nist.gov/pubs/sp/800/107/r1/final)):

- Collision: 128 Bit

- Preimage: 256 Bit

- Second Preimage: 201~256 Bit. Merkle–Damgård 구조에서는 Message가 길수록 Second Preimage 비용이 내려가기 때문에 $2^n$으로 고정되지 않는다.

### What Hash Function Is Not

- 암호화가 아니다. Key가 없으므로 누구나 계산할 수 있고, 복호화라는 개념이 없다.

- 입력을 숨기지 않는다. 입력 후보가 적으면 후보마다 Hash를 계산해서 비교하면 된다. 비밀번호를 그냥 Hash해서 저장하면 안 되는 이유다([KDF 글]({% post_url Cryptography/2023-12-14-KDF %}) 참고).

- 출처를 보장하지 않는다. 공격자도 Hash를 다시 계산할 수 있다. 출처를 보장하려면 Key가 필요하고, 이것이 MAC이다.

## Why Hash Function and MAC?

Blockchain에서 Hash 함수가 쓰이는 곳:

- Block 연결: Block은 이전 Block Header의 Hash를 담는다. Bitcoin은 Block Header와 Transaction ID에 SHA-256을 두 번 적용한다.

- Address: 형식마다 Hash 대상이 다르다([Blockchain Wallet 글]({% post_url Blockchain/2023-12-14-Blockchain-Wallet %}) 참고).

  - Bitcoin P2PKH, P2WPKH: $\mathrm{RIPEMD160}\big(\mathrm{SHA256}(\text{Public Key})\big)$

  - Bitcoin P2WSH: Script의 SHA-256

  - Bitcoin P2TR: Hash가 아니라 Tweak한 Public Key의 x 좌표

  - Ethereum EOA: $\text{Keccak-256}(\text{Public Key})$의 마지막 20 Byte

- 서명: ECDSA는 Message가 아니라 Message의 Hash에 서명한다. 모든 서명이 그런 것은 아니다. Ed25519(PureEdDSA)는 Message 자체를 입력으로 받고 서명 과정 안에서 Hash한다.

- Ethereum의 Keccak-256:

  - Function Selector: 함수 Signature의 Hash 앞 4 Byte

  - Storage: 일반 상태 변수는 Slot 0부터 순서대로 놓인다. Keccak-256으로 위치를 계산하는 것은 Mapping과 동적 배열 같은 동적 타입이다.

  - Event: 첫 Topic은 Event Signature의 Hash다(`anonymous`로 선언한 Event는 예외. Signature Topic이 없다). indexed 인자는 고정 길이 값이면 Topic에 그대로 들어가고, `string`이나 `bytes` 같은 동적 타입이면 Hash가 들어간다.

MAC이 지갑에서 쓰이는 곳:

- BIP-32: HMAC-SHA512로 자식 Key를 파생한다.

- BIP-39: HMAC-SHA512 기반 PBKDF2로 Mnemonic에서 Seed를 만든다.

- Ethereum Keystore: 복호화 전에 MAC 값을 확인한다.

## SHA-256

### Structure

SHA-256: [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)에 정의된 SHA-2 계열의 Hash 함수. 구조는 Merkle–Damgård 방식이다.

1. Padding: 길이 $\ell$ Bit인 Message 뒤에 Bit `1`을 붙이고, $\ell + 1 + k \equiv 448 \pmod{512}$인 가장 작은 $k \ge 0$개의 `0`을 붙인다. 마지막 64 Bit에 $\ell$을 쓴다. 전체 길이는 512 Bit의 배수가 된다.

2. 512 Bit Block $M_1, \ldots, M_N$으로 나눈다.

3. 내부 상태는 32 Bit Word 8개, 즉 256 Bit다. 정해진 초기값에서 시작한다.

4. Block마다 Compression Function을 적용한다. Compression Function은 현재 상태와 Block 하나를 받아 새 상태를 낸다. 내부에서 64 Round를 돈다.

5. 마지막 상태가 그대로 출력이다.

$$
\begin{aligned}
h_0 &= IV \\
h_i &= \mathrm{Compress}(h_{i-1}, M_i) \qquad (i = 1, \ldots, N) \\
\mathrm{Digest} &= h_N
\end{aligned}
$$

#### Example: SHA-256 Test Value

```
SHA-256("abc") = ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

"abc"는 24 Bit이므로 Padding 뒤 Block 하나가 된다($\ell = 24$, $k = 423$). 마지막 64 Bit에 길이 24(`0x18`)가 들어간다.

### Length Extension

- 원인: SHA-256의 출력은 마지막 내부 상태 전체다.

- 결과: $H(m)$과 $m$의 길이만 알면, $m$을 몰라도 그 상태에서 Compression Function을 이어서 실행할 수 있다. 얻는 값은 $H(m \Vert \mathit{padding} \Vert m^\prime)$다. $m^\prime$은 공격자가 고른 추가 데이터다.

- 이름: Length Extension Attack.

적용 범위 주의:

- Merkle–Damgård 구조 전체가 아니라, 내부 상태를 전부 출력하는 함수에 해당한다. SHA-256, SHA-512, MD5, SHA-1이 그렇다.

- SHA-224, SHA-384, SHA-512/256처럼 내부 상태를 잘라서 출력하는 함수에는 같은 방법을 바로 적용할 수 없다. 출력에서 내부 상태 전체를 알 수 없기 때문이다.

성질 구분:

- Collision이나 Preimage와는 별개의 약점이다. Length Extension이 된다고 해서 Collision Resistance가 깨진 것은 아니다.

- 문제가 되는 것은 Hash 함수로 MAC을 잘못 만들 때다(Wrong Constructions 참고).

## Keccak-256 and SHA3-256

### Sponge Construction

SHA-3: NIST가 공모를 거쳐 고른 Keccak을 2015년 [FIPS 202](https://csrc.nist.gov/pubs/fips/202/final)로 표준화한 것. 구조는 Sponge 방식이다.

- 내부 상태는 1600 Bit다. Rate $r$과 Capacity $c$로 나눈다($r + c = 1600$).

- Absorbing: 입력을 $r$ Bit씩 상태의 앞부분에 XOR하고, 그때마다 Permutation $\text{Keccak-}f[1600]$(24 Round)을 적용한다.

- Squeezing: 상태의 앞 $r$ Bit를 출력으로 읽는다. 더 필요하면 Permutation을 다시 적용하고 읽는다.

256 Bit 출력의 경우:

- $c = 512$, $r = 1088$(136 Byte)

- 출력은 내부 상태의 일부다. Capacity 부분은 출력되지 않는다.

- 출력만으로 다음 상태를 복원할 수 없다. **Sponge 구조는 Length Extension Attack에 취약하지 않다.**

### Padding Difference

Ethereum의 Keccak-256과 표준 SHA3-256은 **같은 Permutation과 같은 Rate를 쓰고, Padding만 다르다.** NIST가 표준화 과정에서 SHA-3와 SHAKE를 구분하는 Domain Separation Bit를 Padding에 추가했기 때문이다.

| | Keccak-256 (Ethereum) | SHA3-256 (FIPS 202) |
| --- | --- | --- |
| Message 뒤에 붙는 Bit | 없음 | `01` |
| 이어지는 Padding | `pad10*1` | `pad10*1` |
| Byte 단위 입력에서 Padding 첫 Byte | `0x01` | `0x06` |
| Padding 마지막 Byte | `0x80`과 OR | `0x80`과 OR |
| Padding이 1 Byte뿐일 때 | `0x81` | `0x86` |

Padding이 다르므로 같은 입력에도 출력이 완전히 다르다.

#### Example: Same Input, Different Output

```
Keccak-256("") = c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470
SHA3-256("")   = a7ffc6f8bf1ed76651c14756a061d662f580ff4de43b49fa82d80a4b80f8434a

Keccak-256("abc") = 4e03657aea45a94fc7d47ba826c8d667c0d1e6e33a64a036ec44f58fa12d6c45
SHA3-256("abc")   = 3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532
```

Ethereum에서의 이름 주의:

- Ethereum은 FIPS 202가 확정되기 전에 Keccak을 채택했다.

- EVM의 Opcode `0x20`은 처음에 `SHA3`라는 이름이었지만 실제로는 Keccak-256을 계산한다. 지금은 `KECCAK256`으로 부른다. Solidity의 `keccak256`도 같다.

- 라이브러리에서 이름만 보고 `sha3_256`을 쓰면 Ethereum과 다른 값이 나온다.

- 위의 `Keccak-256("")` 값은 Ethereum에서 Code가 없는 Account의 Code Hash로 쓰인다.

#### Example: Function Selector

```
Keccak-256("transfer(address,uint256)")의 앞 4 Byte = a9059cbb
```

ERC-20 `transfer` 호출 Data는 `0xa9059cbb`로 시작한다.

## What is MAC?

### Definition

Message Authentication Code(MAC, 메시지 인증 코드): Key $K$와 Message $m$으로 Tag $t = \mathrm{MAC}(K, m)$을 만드는 함수. 같은 Key를 가진 쪽은 Tag를 다시 계산해서 비교한다.

보장하는 것:

- Integrity: Message가 바뀌지 않았다.

- Authenticity: Key를 가진 쪽이 만들었다.

안전성 정의: EUF-CMA(Existential Unforgeability under Chosen Message Attack)

- 공격자는 원하는 Message의 Tag를 받아 볼 수 있다.

- 그래도 받아 보지 않은 Message에 대한 유효한 Tag를 만들 수 없어야 한다.

- 범위: 계산 능력과 질의 횟수가 제한된(효율적인) 공격자의 위조 성공 확률이 무시할 수 있을 만큼 작다는 정의다. 무제한 질의와 무제한 계산을 허용하는 정보이론적 안전성이 아니다.

### MAC vs Digital Signature

| | MAC | Digital Signature |
| --- | --- | --- |
| Key | 양쪽이 같은 Key 공유 | Private Key로 서명, Public Key로 검증 |
| 검증할 수 있는 쪽 | Key를 가진 쪽만 | 누구나 |
| 부인 방지 | 없음. 검증자도 Tag를 만들 수 있다 | 있음 |
| 속도 | 빠름 | 느림 |

### Wrong Constructions

Hash 함수에 Key를 붙이는 단순한 방법은 안전하지 않을 수 있다.

**$H(K \Vert m)$은 Length Extension에 깨진다.** SHA-256처럼 내부 상태를 전부 출력하는 함수이면, 공격자는 $m$과 Tag만 보고 Key 없이 $m \Vert \mathit{padding} \Vert m^\prime$의 Tag를 만든다.

#### Example: Length Extension Forgery

```
Key = "0123456789abcdef"        16 Byte (ASCII). 공격자는 모른다. 재계산용으로 적어 둔 값
m   = "amount=100&to=alice"     19 Byte
Tag = SHA-256(Key || m) = 8c916ae440302161253d96254dc9e19ce4944c076b400a84bf5bd83f0cdae780

공격자가 아는 것: m, Tag, Key의 길이(16 Byte)

1. Key || m 의 길이 35 Byte에 맞는 Padding을 계산한다
   glue = 80 || 00 × 20 || 0000000000000118          (0x118 = 280 Bit = 35 Byte)
2. Tag를 SHA-256의 내부 상태로 놓고, "&to=mallory"를 이어서 처리한다
   (전체 길이는 64 + 11 Byte로 계산해서 마지막 Padding을 만든다)
   위조 Tag = 082e543e7765551ed42a7390f266a5b239f325cb591c8c666b0479ba91add5fe

확인: SHA-256(Key || m || glue || "&to=mallory")
     = 082e543e7765551ed42a7390f266a5b239f325cb591c8c666b0479ba91add5fe     일치
```

Padding 길이 확인: $35 + 1 + 20 + 8 = 64$ Byte로 Block 하나가 정확히 채워진다.

- 공격자는 Key를 모르는 채로 $m \Vert \mathit{glue} \Vert m^\prime$($m^\prime$ = `"&to=mallory"`)에 대한 유효한 Tag를 만들었다.

- Key 길이를 모르면 후보 길이마다 시도하면 된다.

- 위 값은 SHA-256 Compression Function을 Python으로 구현해서 직접 계산했다.

**$H(m \Vert K)$는 Key와 무관한 충돌에 약하다.**

- Merkle–Damgård 구조에서 Key는 맨 마지막에 처리된다. 길이가 같고 Block 경계까지의 내부 상태가 같은 $m_1$, $m_2$가 있으면, 뒤에 어떤 Key가 붙어도 Tag가 같다.

- 이런 충돌은 Key 없이 Offline으로 찾을 수 있다. 위조 비용이 Key 길이가 아니라 Hash의 충돌 비용 $2^{n/2}$ 수준으로 내려간다.

- 주의 1: 일반적인 Hash 함수에서 $H(m_1) = H(m_2)$이면 Tag가 같다는 명제는 성립하지 않는다. 최종 Digest의 충돌(Padding까지 처리한 값)과, Key를 붙이기 전 내부 상태의 충돌은 다른 것이다.

- 주의 2: Collision Resistance는 이 구성의 필요조건이지 충분조건이 아니다. Collision Resistance만으로 MAC의 안전성이 정해지지는 않는다.

**Sponge 구조와 KMAC.**

- SHA-3 같은 Sponge 구조에서는 Key를 앞에 두는 구성이 Length Extension에 깨지지 않는다.

- NIST가 정한 SHA-3용 MAC은 [KMAC](https://csrc.nist.gov/pubs/sp/800/185/final)이다.

- KMAC은 단순한 $\text{SHA3-256}(K \Vert m)$이 아니다. cSHAKE 위에 만든 별도의 구성이다.

  - Key를 `encode_string`으로 인코딩하고 `bytepad`로 Rate 길이까지 채운다.

  - 출력 길이를 `right_encode`로 입력 끝에 붙인다.

  - 함수 이름 `"KMAC"`과 Customization String으로 Domain Separation을 한다.

## HMAC

### Construction

HMAC: [RFC 2104](https://datatracker.ietf.org/doc/html/rfc2104)와 [FIPS 198-1](https://csrc.nist.gov/pubs/fips/198-1/final)에 정의된, Hash 함수로 MAC을 만드는 표준 방식.

$$
\mathrm{HMAC}(K, m) = H\Big((K_0 \oplus \mathit{opad}) \Vert H\big((K_0 \oplus \mathit{ipad}) \Vert m\big)\Big)
$$

- $B$: Hash 함수의 Block 크기(Byte). SHA-256은 64, SHA-512는 128이다.

- $K_0$: Key를 $B$ Byte로 맞춘 것. Key가 $B$보다 길면 먼저 Hash하고, 짧으면 뒤에 `0x00`을 붙인다.

- $\mathit{ipad}$: `0x36`을 $B$번 반복

- $\mathit{opad}$: `0x5c`를 $B$번 반복

- $\oplus$는 XOR, $\Vert$는 이어 붙이기다.

구조의 의미:

- Hash를 두 번 쓴다. 안쪽 Hash가 Message를 처리하고, 바깥쪽 Hash가 그 결과를 다시 Key와 묶는다.

- 공격자가 안쪽 Hash에 Length Extension을 해도 바깥쪽 Hash를 통과해야 하므로 Tag를 만들 수 없다.

안전성 증명([Bellare, 2006](https://eprint.iacr.org/2006/043)):

- NMAC(Key 두 개를 초기값 자리에 넣는 구성): Compression Function이 Pseudo-Random Function(PRF)이라는 가정으로 PRF임이 증명된다.

- HMAC(Key 하나에서 $\mathit{ipad}$, $\mathit{opad}$로 두 Key를 만드는 실제 구성): 위 가정에 더해, Key를 Message 입력 자리에 넣은 Compression Function이 Related-Key 공격 아래에서도 PRF라는 가정이 추가로 쓰인다.

- 공통점: Collision Resistance를 가정하지 않는다. 그래서 MD5나 SHA-1처럼 Collision이 발견된 Hash 함수로 만든 HMAC도 즉시 깨지지는 않는다. 다만 새 시스템에서 쓸 이유는 없다.

#### Example: RFC 4231 Test Case 2

```
Key  = "Jefe"
Data = "what do ya want for nothing?"

HMAC-SHA256 = 5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843
HMAC-SHA512 = 164b7a7bfcf819e2e395fbe73b56e0a387bd64222e831fd610270cd7ea250554
              9758bf75c05a994a6d034f65f8f0e6fdcaeab1a34d4a6b4b636e070a38bce737
```

[RFC 4231](https://datatracker.ietf.org/doc/html/rfc4231)의 값이다. 위 식대로 $\mathit{ipad}$와 $\mathit{opad}$를 직접 XOR해서 계산해도 같은 HMAC-SHA256 값이 나온다.

### HMAC-SHA512

HMAC-SHA512: SHA-512를 쓰는 HMAC. Block 크기 128 Byte, 출력 64 Byte.

지갑에서의 쓰임:

- BIP-32: Key를 `"Bitcoin seed"`, Data를 Seed로 하는 HMAC-SHA512의 출력 64 Byte $I$를 $I = I_L \Vert I_R$로 나눈다. 앞 32 Byte $I_L$이 Master Private Key, 뒤 32 Byte $I_R$이 Master Chain Code다. 자식 Key 파생도 Chain Code를 Key로 하는 HMAC-SHA512로 한다([HD Wallet 글]({% post_url Blockchain/2023-12-14-HD-Wallet %}) 참고).

- BIP-39: Mnemonic에서 Seed를 만드는 PBKDF2의 내부 함수가 HMAC-SHA512다. PBKDF2의 출력 64 Byte는 나누지 않고 전체가 Seed다.

- SLIP-10: Ed25519용 Master Key는 Key를 `"ed25519 seed"`로 바꾼 HMAC-SHA512로 만든다.

여기서 HMAC의 역할: 인증보다는 Key가 있는 PRF다. 출력이 Key를 모르는 쪽에게 무작위와 구별되지 않는다는 성질이 필요하다.

### Verification in Constant Time

- 문제: Tag를 앞 Byte부터 비교하다가 다른 Byte에서 바로 멈추면, 응답 시간으로 몇 번째 Byte까지 맞았는지 드러난다. 공격자는 Byte 하나씩 맞춰 가며 Tag를 만든다.

- 대책: Python의 `hmac.compare_digest`처럼 길이에만 의존하는 시간으로 비교하는 함수를 쓴다.

## Security Model

### Guarantees

- Hash 함수: 이상적인 경우 출력 $n$ Bit에 대해 Preimage와 Second Preimage는 약 $2^n$, Collision은 약 $2^{n/2}$의 비용이 든다. 실제 함수의 강도는 구조에 따라 다르다. SHA-256의 Second Preimage 강도는 Message 길이에 따라 201~256 Bit다.

- 근거의 성격: 수학적으로 증명된 것이 아니다. 공개된 분석으로 더 나은 공격이 발견되지 않았다는 데 기댄다.

- HMAC: Compression Function에 대한 PRF 가정(HMAC은 Related-Key 가정 포함) 아래에서 PRF이고, 따라서 EUF-CMA 안전한 MAC이다.

### Non-Guarantees

- **Hash 값은 입력을 숨기지 않는다.** 입력 후보가 적으면 전수 조사로 찾는다. 비밀번호, 짧은 PIN, 작은 범위의 금액은 Hash해도 드러난다.

- **MAC은 기밀성을 주지 않는다.** Message는 그대로 보인다. 기밀성이 필요하면 암호화를 함께 써야 한다([AES 글]({% post_url Cryptography/2023-12-14-AES %})의 AEAD 참고).

- **MAC은 Replay를 막지 않는다.** 이전 Message와 Tag를 그대로 다시 보내면 통과한다. Nonce나 순서 번호를 Message에 넣어야 한다.

- **Hash 알고리즘은 깨질 수 있다.** MD5와 SHA-1은 Collision이 실제로 만들어졌다. SHA-1은 [2017년 SHAttered](https://shattered.io/)로 같은 SHA-1 값을 가진 서로 다른 PDF 두 개가 공개되었다.

## Advantages and Limitations

### Advantages

- **빠르고 Key가 필요 없다.** Hash 함수는 누구나 계산할 수 있어서 공개 검증에 쓴다.

- **MAC은 서명보다 훨씬 빠르다.** 대칭 Key 연산만 쓴다.

- **HMAC은 Hash 함수의 약점에 덜 민감하다.** Length Extension이 통하지 않고, Collision Resistance에 의존하지 않는다.

### Limitations

- **MAC은 Key 공유가 필요하다.** Key를 안전하게 나누어야 하고, 검증자도 Tag를 만들 수 있으므로 제3자에게 증거가 되지 않는다.

- **Hash 함수 선택이 호환성을 결정한다.** Keccak-256과 SHA3-256처럼 이름이 비슷해도 출력이 다르다. Protocol이 정한 함수를 정확히 써야 한다.

### Trade-off

**SHA-256 대 Keccak-256/SHA3-256.**

| 항목 | SHA-256 | Keccak-256 / SHA3-256 |
| --- | --- | --- |
| 구조 | Merkle–Damgård | Sponge |
| 내부 상태 | 256 Bit | 1600 Bit |
| Block / Rate | 512 Bit | 1088 Bit |
| Length Extension | 취약 | 취약하지 않음 |
| Key를 앞에 붙이는 Keyed Hash | Length Extension으로 위조 가능 | Length Extension 없음. 표준 구성은 KMAC(cSHAKE 기반) |
| 하드웨어 가속 | 많은 CPU에 SHA 확장 명령 | 상대적으로 적음 |
| Blockchain | Bitcoin | Ethereum (Keccak-256) |

**HMAC 대 KMAC.**

- HMAC: SHA-2 계열에서 Length Extension을 막기 위해 Hash를 두 번 쓴다.

- KMAC: Sponge 구조라 Hash를 한 번만 쓴다. 대신 Key와 출력 길이의 인코딩, Domain Separation을 구성 안에 넣었다.

- HMAC-SHA3도 정의되어 있지만 SHA-3에는 HMAC의 이중 구조가 필요하지 않다.

## Use Cases

**Bitcoin.**

- Block Header와 Transaction ID: SHA-256 두 번.

- Address: P2PKH와 P2WPKH는 $\mathrm{RIPEMD160}\big(\mathrm{SHA256}(\text{Public Key})\big)$(HASH160), P2WSH는 Script의 SHA-256. P2TR은 Hash가 아니라 Tweak한 Public Key의 x 좌표를 쓴다.

- BIP-340: SHA-256에 Tag를 붙인 Tagged Hash로 Hash의 용도를 구분한다([Schnorr 글]({% post_url Cryptography/2023-12-14-Schnorr-Signature %}) 참고).

**Ethereum.**

- Keccak-256: Address, Function Selector, Transaction Hash, Event Signature의 Topic, Mapping과 동적 배열의 Storage 위치.

- SHA-256: Precompiled Contract(주소 `0x02`)로 제공된다.

**HD Wallet.** BIP-32와 SLIP-10은 HMAC-SHA512로 Master Key와 자식 Key를 파생한다. BIP-39는 PBKDF2-HMAC-SHA512로 Mnemonic에서 Seed를 만든다.

**Ethereum Keystore.**

- MAC 값: $\text{Keccak-256}(DK[16:32] \Vert \mathit{ciphertext})$. HMAC이 아니다.

- $DK[16:32]$는 파생한 Key $DK$의 17번째부터 32번째 Byte다. `dklen`이 32일 때는 뒤 16 Byte와 같지만, 명세는 `dklen`이 32보다 큰 것을 허용하므로 위치로 기억한다.

- Sponge 구조라 Length Extension 문제는 없다([Ethereum Keystore 글]({% post_url Blockchain/2023-12-14-Ethereum-Keystore %}) 참고).

## Summary

- Hash 함수의 세 성질: Preimage, Second Preimage, Collision Resistance. SHA-256은 Collision 128 Bit.

- SHA-256: Merkle–Damgård. 내부 상태를 전부 출력하므로 Length Extension이 된다. 상태를 잘라 출력하는 SHA-224, SHA-384는 해당하지 않는다.

- Keccak-256과 SHA3-256: 같은 Permutation, 다른 Padding(`0x01` 대 `0x06`). Ethereum은 Keccak-256.

- $H(K \Vert m)$은 Length Extension으로 위조된다. $H(m \Vert K)$는 Key와 무관한 내부 상태 충돌에 약하다.

- HMAC: $H\big((K_0 \oplus \mathit{opad}) \Vert H((K_0 \oplus \mathit{ipad}) \Vert m)\big)$. Collision Resistance를 가정하지 않는다.

- KMAC은 $\text{SHA3}(K \Vert m)$이 아니라 cSHAKE 기반의 별도 구성이다.

- 지갑: BIP-32는 HMAC-SHA512 출력을 둘로 나눈다. BIP-39는 PBKDF2 출력 64 Byte 전체가 Seed다. Keystore MAC은 $\text{Keccak-256}(DK[16:32] \Vert \mathit{ciphertext})$.
