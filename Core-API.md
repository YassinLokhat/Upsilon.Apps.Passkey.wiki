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
This method serialize the given object to a string.
*	`T` can be any not null type.
*	`toSerialize` is the object to serialize.
*	The method returns a string which is a serialized version of the given object.

**Deserialize**
```csharp
T Deserialize<T>(string toDeserialize) where T : notnull;
```
This method deserialize the given string to the given type object.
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
*	The method returns a string which is hash of the `source` parameter.

**CheckSign**
```csharp
bool CheckSign(ref string source);
```
This method check the signature of a given string.
*	`source` is the string to check. The method will modify the string to remove the signature.
*	The method returns a string which is hash of the `source` parameter.

**Sign**
```csharp
void Sign(ref string source);
```
This method signs a string.
*	`source` is the string to sign. The method will modify the string to add the signature.

### Properties
**HashLength**
This property indicate the constant length of the hashes provided by `GetHash` and `GetSlowHash` methods.

### Implementation
Although the user can implement this interface according to his needs and preferences, this repository already has an implementation under the type `Upsilon.Apps.PassKey.Core.Utils.JsonSerializationCenter`. According to its name, this implementation uses json serialization.

