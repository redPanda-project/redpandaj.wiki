A Flaschenpost dooes not support encryption. The encryption is done by the transported message which is often a [[Garlic Message|garlicMessage]].

### Decrypted Data Structure
* GMType (byte)
* destination (bytes of KademliaId)
* id (int)
* timestamp (long)
* length of content (int)
* content (bytes)