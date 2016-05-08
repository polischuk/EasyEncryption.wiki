#EasyEncryption
Several encryption algorithms implemented in this project such as: AES, DES, AesThenHmac, MD5

#Usage
All usage examples you can find in test project [here](https://github.com/polischuk/EasyEncryption/tree/master/Encryption.Tests/Algorithms)
##DES
```cs
var encryptString = EasyEncryption.Framework.Algorithms.Des.Encrypt(text, key, iv);
var result = EasyEncryption.Framework.Algorithms.Des.Decrypt(encryptString, key, iv);
```
1. **text** - The text that you want to encrypt.
1. **key** - Symmetric key that is used for encryption and decryption.
1. **iv** - Initialization vector (IV) for the symmetric algorithm

##AES
```cs
var encryptString = EasyEncryption.Framework.Algorithms.Aes.Encrypt(text, key, iv);
var result = EasyEncryption.Framework.Algorithms.Aes.Decrypt(encryptString, key, iv);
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
var encryptByte = EasyEncryption.Framework.Algorithms.AesThenHmac.SimpleEncrypt(message, password, authKey);
var result = EasyEncryption.Framework.Algorithms.AesThenHmac.SimpleDecrypt(encryptByte, password, authKey);
```
### Simple encrypt and decrypt with password example
```cs
var message = "Test";
var password = "12345";
var encryptString = AesThenHmac.SimpleEncryptWithPassword(message, password);
var result = AesThenHmac.SimpleDecryptWithPassword(encryptString, password);
```
##MD5
Calculate md5 hash from string
```cs
 var md5 = EasyEncryption.Framework.Algorithms.MD5.CalculateMD5Hash(text);
```
Validate md5 
```cs
var md5Hash = "0cbc6611f5540bd0809a388dc95a615b";
var result = EasyEncryption.Framework.Algorithms.MD5.IsValidMD5(md5Hash);
```
