# SNbt
Parsing SNbt is similar to parsing Text.\
The SNbtSerializer class contains all serializers for all versions.
 - V1_7
 - V1_8
 - V1_12
 - V1_13
 - V1_14

## Serializing
To serialize Nbt to SNbt you can use the ``serialize`` or ``trySerialize`` methods.
````java
SNbtSerializer.v1_14.serialize(nbtTag); //Can throw a SNbtSerializeException if the tag could not be parsed
SNbtSerializer.v1_14.trySerialize(nbtTag); //Returns null if the tag could not be parsed
````

## Deserializing
To deserialize SNbt to Nbt you can use the ``deserialize`` or ``tryDeserialize`` methods.
````java
SNbtSerializer.v1_14.deserialize(snbt); //Can throw a SNbtDeserializeException if the snbt could not be parsed
SNbtSerializer.v1_14.tryDeserialize(snbt); //Returns null if the snbt could not be parsed
````

## Custom serializers
To create a custom serializer you have to implement the ``ISNbtSerializer`` and ``ISNbtDeserializer`` interfaces.\
After you have implemented the interfaces you can create a new ``SNbtSerializer``.
````java
SNbtSerializer serializer = new SNbtSerializer(() -> new CustomSNbtSerializer(), () -> new CustomSNbtDeserializer());
String snbt = serializer.serialize(nbtTag);
````