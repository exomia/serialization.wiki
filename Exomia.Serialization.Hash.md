# <code>EHA</code>

exomia hash algorithm.
```csharp
public class Exomia.Serialization.Hash.EHA

```

## Constructors

<details><summary><code>.ctor</code> EHA(<code>Int64</code> seed)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Serialization.Hash#eha">Exomia.Serialization.Hash.EHA</a> class.</p><h3>Parameter:</h3><p><ul><li><code>seed</code> - The seed.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>Byte[]</code> ToBytes(<code>Stream</code> stream)</summary><h3>Summary:</h3><p>generates a hash from a given stream and returns it as a byte array.</p><h3>Parameter:</h3><p><ul><li><code>stream</code> - input.</li></ul></p><hr /></details>
<details><summary><code>Byte[]</code> ToBytes(<code>String</code> data)</summary><h3>Summary:</h3><p>generates a hash from given string data and returns it as a hex string.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - data.</li></ul></p><hr /></details>
<details><summary><code>Byte[]</code> ToBytes(<code>Byte[]</code> data)</summary><h3>Summary:</h3><p>generates a hash from given string data and returns it as a hex string.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - data.</li></ul></p><hr /></details>
<details><summary><code>String</code> ToString(<code>Stream</code> stream)</summary><h3>Summary:</h3><p>generates a hash from a given stream and returns it as a hex string.</p><h3>Parameter:</h3><p><ul><li><code>stream</code> - input.</li></ul></p><hr /></details>
<details><summary><code>String</code> ToString(<code>String</code> data)</summary><h3>Summary:</h3><p>generates a hash from given string data and returns it as a hex string.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - data.</li></ul></p><hr /></details>
<details><summary><code>String</code> ToString(<code>Byte[]</code> data)</summary><h3>Summary:</h3><p>generates a hash from given string data and returns it as a hex string.</p><h3>Parameter:</h3><p><ul><li><code>data</code> - data.</li></ul></p><hr /></details>

___
