#Encryption
Several encryption algorithms implemented in this project such as: AES, DES, AesThenHmac

#Usage
All usage examples you can find in test project [here](https://github.com/polischuk/Encryption/tree/master/Encryption.Tests/Algorithms)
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
### Simple encrypt and decrypt example 
```cs
var message = "Test";
var password = "IGwRDzLAr0BCQ6jvIGwRDzLAr0BCQ6jv";
var authKey = "IGwRDzLAr0BCQ6jvIGwRDzLAr0BCQ6jv";
var encryptByte = AesThenHmac.SimpleEncrypt(message, password, authKey);
var result = AesThenHmac.SimpleDecrypt(encryptByte, password, authKey);
```
### Simple encrypt and decrypt with password example
```cs
var message = "Test";
var password = "12345";
var encryptString = AesThenHmac.SimpleEncryptWithPassword(message, password);
var result = AesThenHmac.SimpleDecryptWithPassword(encryptString, password);
```