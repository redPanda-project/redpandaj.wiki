Data structure of the Garlic Message

### Encrypted Structure
* GMType (byte)
* destination (bytes of KademliaId)
* initial vector (32 bytes for AES encryption)
* public key (65 bytes of the public key for DH to obtain the AES secret key)
* length of the encrypted content (int -> x)
* encrypted content (x bytes)

### Decrypted Data Structure
* number of containing nested messages (int)
* nested messages (bytes parsed by each GMContent)