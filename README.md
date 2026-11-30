# Lab-Exercise---10---Diffie-Hellman-Key-Exchange-Algorithm
## Aim
To Implement Diffie Hellman Key Exchange Algorithm
## Procedure
1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.
2. Initialization: Agree on a large prime number (p) and a primitive root (g) modulo (p) (both are public values).
3. Key Exchange Process:
	• Each party selects a private key and calculates their public key using the formula (\(g^{\text{private key}} \bmod p\)).
	• Each party then shares their public key with the other.
4. Secret Key Computation:
	• Each party computes the shared secret key using the received public key and their own private key.
5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.
## Program
```
# Diffie-Hellman Key Exchange Algorithm

# Step 1: Publicly agreed values
P = 23  # Prime number
G = 5   # Primitive root

# Step 2: Alice selects her private key
a = 6

# Step 3: Bob selects his private key
b = 15

# Step 4: Calculate public keys
A = (G ** a) % P
B = (G ** b) % P

print("Alice's Public Key:", A)
print("Bob's Public Key:", B)

# Step 5: Exchange public keys

# Step 6: Calculate shared secret key
key_Alice = (B ** a) % P
key_Bob = (A ** b) % P

print("Alice's Shared Secret Key:", key_Alice)
print("Bob's Shared Secret Key:", key_Bob)

# Step 7: Verify the keys
if key_Alice == key_Bob:
    print("Key Exchange Successful!")
else:
    print("Key Exchange Failed!")
```

## Output
<img width="1917" height="891" alt="Screenshot 2026-11-30 122428" src="https://github.com/user-attachments/assets/697ae4bc-18a8-449c-a752-4b6c19442cb5" />
## Result
The program run successfully.
