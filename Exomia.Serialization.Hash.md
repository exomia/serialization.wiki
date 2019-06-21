## `EHA`

exomia hash algorithm.
```csharp
public class Exomia.Serialization.Hash.EHA

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | EHA(`Int64` seed) | Initializes a new instance of the [Exomia.Serialization.Hash.EHA](Exomia.Serialization.Hash#eha) class. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Byte[]` | ToBytes(`Stream` stream) | generates a hash from a given stream and returns it as a byte array. | 
| `Byte[]` | ToBytes(`String` data) | generates a hash from a given stream and returns it as a byte array. | 
| `Byte[]` | ToBytes(`Byte[]` data) | generates a hash from a given stream and returns it as a byte array. | 
| `String` | ToString(`Stream` stream) | generates a hash from a given stream and returns it as a hex string. | 
| `String` | ToString(`String` data) | generates a hash from a given stream and returns it as a hex string. | 
| `String` | ToString(`Byte[]` data) | generates a hash from a given stream and returns it as a hex string. | 


