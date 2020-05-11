Data structure of the Garlic Message. Note that a GarlicMessage is a Flaschenpost such that the destination is already known from the Flaschenpost.

### Encrypted Structure
* GMType (byte)
* initial vector (32 bytes for AES encryption)
* public key (65 bytes of the public key for DH to obtain the AES secret key)
* length of the encrypted content (int -> x)
* encrypted content (x bytes)
* signature (bytes with dynamic length)

### Decrypted Data Structure
* number of containing nested messages (int)
* nested messages (number of bytes followed by the bytes of each GMContent)