# EX-NO-12-ELGAMAL-ALGORITHM
## Name: HARISHBALA . J
## Reg no: 212224223002
## Date: 03.12.2026

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:
   - Select a large prime \( p \) and a primitive root \( g \) modulo \( p \) (these are public values).
   - The receiver chooses a private key \( x \) (a random integer), and computes the corresponding public key \( y = g^x \mod p \).

3. Key Generation:
   - The public key is \( (p, g, y) \), and the private key is \( x \).

4. Encryption:
   - The sender picks a random integer \( k \), computes \( c_1 = g^k \mod p \), and \( c_2 = m \times y^k \mod p \), where \( m \) is the message.
   - The ciphertext is the pair \( (c_1, c_2) \).

5. Decryption:
   - The receiver computes \( s = c_1^x \mod p \), and then calculates the plaintext message \( m = c_2 \times s^{-1} \mod p \), where \( s^{-1} \) is the modular inverse of \( s \).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
```c
#include <stdio.h>

// Modular exponentiation: (base^exp) % mod
long long int mod_exp(long long int base, long long int exp, long long int mod) {
    long long int result = 1;
    base = base % mod;
    while (exp > 0) {
        if (exp % 2 == 1)
            result = (result * base) % mod;
        exp = exp >> 1;
        base = (base * base) % mod;
    }
    return result;
}

// Modular multiplicative inverse using Fermat's Little Theorem: s^(p-2) % p
long long int mod_inverse(long long int s, long long int p) {
    return mod_exp(s, p - 2, p);
}

int main() {
    long long int p, g, x, y, k, m, c1, c2, s, s_inv, decrypted_m;

    // 1. Key Generation
    printf("Enter a large prime number (p): ");
    scanf("%lld", &p);

    printf("Enter a primitive root modulo p (g): ");
    scanf("%lld", &g);

    printf("Enter receiver's private key (x): ");
    scanf("%lld", &x);

    y = mod_exp(g, x, p);
    printf("Public Key (p, g, y): (%lld, %lld, %lld)\n\n", p, g, y);

    // 2. Encryption
    printf("Enter the message to encrypt (m < p): ");
    scanf("%lld", &m);

    printf("Enter sender's random integer (k): ");
    scanf("%lld", &k);

    c1 = mod_exp(g, k, p);
    c2 = (m * mod_exp(y, k, p)) % p;
    printf("Encrypted Ciphertext (c1, c2): (%lld, %lld)\n\n", c1, c2);

    // 3. Decryption
    s = mod_exp(c1, x, p);
    s_inv = mod_inverse(s, p);
    decrypted_m = (c2 * s_inv) % p;

    printf("Shared secret (s): %lld\n", s);
    printf("Decrypted Message (m): %lld\n", decrypted_m);

    return 0;
}
```

## Output:

<img width="1046" height="575" alt="image" src="https://github.com/user-attachments/assets/44b44357-9812-4329-b203-0da4d2b2c44d" />


## Result:
The program is executed successfully.
