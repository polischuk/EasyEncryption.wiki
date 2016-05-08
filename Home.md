#Encryption
Several encryption algorithms implemented in this project such as: AES, DES, AesThenHmac

#Usage
All examples you can find [here](https://github.com/polischuk/Encryption/tree/master/Encryption.Tests/Algorithms)
##DES
```cs
var encryptString = Des.Encrypt(text, key, iv);
var result = Des.Decrypt(encryptString, key, iv);
```
1. **text** - The text that you want to encrypt.
1. **key** - Symmetric key that is used for encryption and decryption.
1. **iv** - Initialization vector (IV) for the symmetric algorithm

##AES
```cs
var encryptString = Aes.Encrypt(text, key, iv);
var result = Aes.Decrypt(encryptString, key, iv);
```
1. **text** - The text that you want to encrypt.
1. **key** - Symmetric key that is used for encryption and decryption.
1. **iv** - Initialization vector (IV) for the symmetric algorithm

##AESThenHmac
Simple encrypt Example 
```cs
var message = "Test";
var password = "IGwRDzLAr0BCQ6jvIGwRDzLAr0BCQ6jv";
var authKey = "IGwRDzLAr0BCQ6jvIGwRDzLAr0BCQ6jv";
var encryptByte = AesThenHmac.SimpleEncrypt(message, password, authKey);
var result = AesThenHmac.SimpleDecrypt(encryptByte, password, authKey);
```