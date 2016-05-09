#EasyEncryption
Several encryption algorithms implemented in this library such as: AES, DES, AesThenHmac, MD5, SHA1, SHA256
#Features
* [DES](#DES)
* [AES](#AES)
* [AESThenHmac](#AESThenHmac)
* [MD5](#MD5)
* [SHA](#SHA)

#Usage
All usage examples you can find in test project [here](https://github.com/polischuk/EasyEncryption/tree/master/Encryption.Tests/Algorithms)
##DES
```cs
var encryptString = EasyEncryption.Des.Encrypt(text, key, iv);
var result = EasyEncryption.Des.Decrypt(encryptString, key, iv);
```
1. **text** - The text that you want to encrypt.
1. **key** - Symmetric key that is used for encryption and decryption.
1. **iv** - Initialization vector (IV) for the symmetric algorithm

##AES
```cs
var encryptString = EasyEncryption.Aes.Encrypt(text, key, iv);
var result = EasyEncryption.Aes.Decrypt(encryptString, key, iv);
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
var encryptByte = EasyEncryption.AesThenHmac.SimpleEncrypt(message, password, authKey);
var result = EasyEncryption.AesThenHmac.SimpleDecrypt(encryptByte, password, authKey);
```
### Simple encrypt and decrypt with password example
```cs
var message = "Test";
var password = "12345";
var encryptString = EasyEncryption.AesThenHmac.SimpleEncryptWithPassword(message, password);
var result = EasyEncryption.AesThenHmac.SimpleDecryptWithPassword(encryptString, password);
```
##MD5
Calculate md5 hash from string
```cs
 var md5 = EasyEncryption.MD5.CalculateMD5Hash(text);
```
Validate md5 
```cs
var md5Hash = "0cbc6611f5540bd0809a388dc95a615b";
var result = EasyEncryption.MD5.IsValidMD5(md5Hash);
```
##SHA

###SHA1
```cs
var text = "My text";
var result = EasyEncryption.SHA.ComputeSHA1Hash(text);
```
###SHA256
```cs
var text = "My text";
var result = EasyEncryption.SHA.ComputeSHA256Hash(text);
```