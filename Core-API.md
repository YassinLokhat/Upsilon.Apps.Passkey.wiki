This section will cover all the API in detail.

# Upsilon.Apps.PassKey.Core.Interfaces namespace

This namespace groups the essentials of the API.
It contains some utilities interfaces (such as the serialization center or the cryptography center) and all the models used to represent the user's data.

## Upsilon.Apps.PassKey.Core.Interfaces.ISerializationCenter
This interface only specifies how objects are serialized and deserialized, mainly for a storage purpose.

### Methods
**Serialize**
```csharp
string Serialize<T>(T toSerialize) where T : notnull;
```
This method serializes the given object to a string.
*	`T` can be any not null type.
*	`toSerialize` is the object to serialize.
*	The method returns a string which is a serialized version of the given object.

**Deserialize**
```csharp
T Deserialize<T>(string toDeserialize) where T : notnull;
```
This method deserializes the given string to the given type object.
*	`T` can be any not null type.
*	`toDeserialize` is the serialized version to deserialize.
*	The method returns the deserialized object.

### Implementation
Although the user can implement this interface according to his needs and preferences, this repository already has an implementation under the type `Upsilon.Apps.PassKey.Core.Utils.JsonSerializationCenter`. According to its name, this implementation uses json serialization.


## Upsilon.Apps.PassKey.Core.Interfaces.ICryptographyCenter
This interface specifies all cryptographic methods such as the hashing algotithm, a symmetric encryption algotithm and an asymmetric encryption algotithm.

### Methods
**GetHash**
```csharp
string GetHash(string source);
```
This method returns a fast and length constant string hash of the given string.
*	`source` is the string to hash.
*	The method returns a string which is hash of the `source` parameter.

**GetSlowHash**
```csharp
string GetSlowHash(string source);
```
This method returns a slow and length constant string hash of the given string.
*	`source` is the string to hash.
*	The method returns a string which is hash of the `source` parameter.

**Sign**
```csharp
void Sign(ref string source);
```
This method signs a string.
*	`source` is the string to sign. The method will modify the string to add the signature.

**CheckSign**
```csharp
bool CheckSign(ref string source);
```
This method checks the signature of a given string.
*	`source` is the string to check. The method will modify the string to remove the signature.
*	The method returns `true` if the string is correctly signed, `false` otherwise.

**EncryptSymmetrically**
```csharp
string EncryptSymmetrically(string source, string[] passwords);
```
This method encrypts symmetrically a string with a set of passekeys in an onion structure.
*	`source` is the string to encrypt.
*	`passwords` is the set of passkeys used to encrypt the source.
*	The method returns the encrypted string.

**DecryptSymmetrically**
```csharp
string DecryptSymmetrically(string source, string[] passwords);
```
This method decrypts symmetrically a string with a set of passekeys in an onion structure.
*	`source` is the string to decrypt.
*	`passwords` is the set of passkeys used to decrypt the source.
*	The method returns the decrypted string.

Note that the implementation of this method should be able to detect :
*	A source corruption by throwing a `Upsilon.Apps.PassKey.Core.Utils.CorruptedSourceException`
*	A wrong password at any level of the onion structure encryption by throwing a `Upsilon.Apps.PassKey.Core.Utils.WrongPasswordException`

**GenerateRandomKeys**
```csharp
void GenerateRandomKeys(out string publicKey, out string privateKey);
```
This method generates a random public key and private key pair for the asymmetric encryption algorithm.
*	`publicKey` is the public key generated.
*	`privateKey` is the private key generated.

**EncryptAsymmetrically**
```csharp
string EncryptAsymmetrically(string source, string key);
```
This method encrypts asymmetrically a string with a public key.
*	`source` is the string to encrypt.
*	`key` is the public key used to encrypt the source.
*	The method returns the encrypted string.

**DecryptAsymmetrically**
```csharp
string DecryptAsymmetrically(string source, string key);
```
This method decrypts asymmetrically a string with a private key.
*	`source` is the string to decrypt.
*	`key` is the private key used to decrypt the source.
*	The method returns the decrypted string.

Note that the implementation of this method should be able to detect :
*	A source corruption by throwing a `Upsilon.Apps.PassKey.Core.Utils.CorruptedSourceException`
*	A wrong password by throwing a `Upsilon.Apps.PassKey.Core.Utils.WrongPasswordException`

### Properties
**HashLength**
```csharp
int HashLength { get; }
```
This property indicate the constant length of the hashes provided by `GetHash` and `GetSlowHash` methods.

### Implementation
Although the user can implement this interface according to his needs and preferences, this repository already has an implementation under the type `Upsilon.Apps.PassKey.Core.Utils.CryptographyCenter`. This implementation uses a mix of MD5 and SHA1 for the hash, AES for the symmetric encryption and RSA for the asymmetric encryption.

## Upsilon.Apps.PassKey.Core.Interfaces.IPasswordFactory
This interface specifies how random passwords are generated and how to check if a password has been leaked.

### Methods
**GeneratePassword**
```csharp
string GeneratePassword(int length,
   bool includeUpperCaseAlphabeticChars = true,
   bool includeLowerCaseAlphabeticChars = true,
   bool includeNumericChars = true,
   bool includeSpecialChars = true,
   string excludedChars = "",
   bool onlySafePasswords = true);
```
This method generates a random password.
*	`length` is the length of the password to generate.
*	`includeUpperCaseAlphabeticChars` tells if the upper alphabetic characters will used to build the password.
*	`includeLowerCaseAlphabeticChars` tells if the lower alphabetic characters will used to build the password.
*	`includeNumericChars` tells if the digit characters will used to build the password.
*	`includeSpecialChars` tells if the special characters will used to build the password.
*	`excludedChars` is the set of characters to exclude when building the password.
*	`onlySafePasswords` ensures that the generated password has not been already leaked.
*	The method returns a random password.

**GeneratePassword**
```csharp
string GeneratePassword(int length,
   string alphabet,
   bool onlySafePasswords = true);
```
This method generates a random password using the given alphabet.
*	`length` is the length of the password to generate.
*	`alphabet` is the set of characters to exclude when building the password.
*	`onlySafePasswords` ensures that the generated password has not been already leaked.
*	The method returns a random password.

**PasswordLeaked**
```csharp
bool PasswordLeaked(string password);
```
This method checks if the password has been leaked.
*	`password` is the password to check.
*	The method returns `true` if the password has been leaked, `false` otherwise.

### Properties
**Alphabetic**
```csharp
string Alphabetic { get; }
```
This property indicate the alphabetic characters used to generate a password.

**Numeric**
```csharp
string Numeric { get; }
```
This property indicate the digit characters used to generate a password.

**SpecialChars**
```csharp
string SpecialChars { get; }
```
This property indicate the special characters used to generate a password.

### Implementation
Although the user can implement this interface according to his needs and preferences, this repository already has an implementation under the type `Upsilon.Apps.PassKey.Core.Utils.IPasswordFactory`. This implementation uses `ABCDEFGHIJKLMNOPQRSTUVWXYZ` as alphabetic characters, `0123456789` as digit characters and `~!@#$%^&*()_-+={[}]\|'";:,<.>/?` as special characters. It also uses the [`';--have i been pwned?`](https://haveibeenpwned.com) API to checks if a password leaked or not.


