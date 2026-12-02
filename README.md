# EX-NO-12-ELGAMAL-ALGORITHM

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
#include <stdio.h>

long long power(long long a, long long b, long long p)
{
    long long result = 1;
    a = a % p;

    while (b > 0)
    {
        if (b % 2 == 1)
            result = (result * a) % p;

        a = (a * a) % p;
        b = b / 2;
    }

    return result;
}

long long modInverse(long long a, long long p)
{
    for (long long i = 1; i < p; i++)
    {
        if ((a * i) % p == 1)
            return i;
    }
    return -1;
}

int main()
{
    long long p, g, x, y, m, k;
    long long c1, c2, s, decrypted;

    printf("Enter a large prime number (p): ");
    scanf("%lld", &p);

    printf("Enter a generator (g): ");
    scanf("%lld", &g);

    printf("Enter Alice's private key: ");
    scanf("%lld", &x);

    y = power(g, x, p);

    printf("Alice's public key: %lld\n", y);

    printf("Enter the message to encrypt (as a number): ");
    scanf("%lld", &m);

    printf("Enter a random number k: ");
    scanf("%lld", &k);

    c1 = power(g, k, p);

    c2 = ((m % p) * power(y, k, p)) % p;

    printf("Encrypted message (c1, c2): (%lld, %lld)\n", c1, c2);

    s = power(c1, x, p);

    decrypted = (c2 * modInverse(s, p)) % p;

    printf("Decrypted message: %lld\n", decrypted);

    return 0;
}


## Output:

<img width="1917" height="830" alt="image" src="https://github.com/user-attachments/assets/9f779595-6f06-4423-af26-18fb24af0772" />

## Result:
The program is executed successfully.
