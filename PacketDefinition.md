#PacketDefiniton#
PackedDefinition is serialization template class which derives from PacketBase.  
PacketDefinition consists of:  

###PacketHeader###
The PacketHeader is always set as Attribute of the PacketDefinition, it is neccessary to unique identify the packet for triggering PacketHandler methods or serializing packets.

```csharp 
[PacketHeader("walk")]
public class WalkPacket : PacketBase
```

###PacketIndex###
Indicates the index of the serialized Property in the string **excluding the PacketHeader**.  
Example: WalkPacket "walk 22 10 1 2"  PacketIndex 0 is x (22), PacketIndex 1 is y (10).  

```csharp 
[PacketIndex(0)]
public short XCoordinate { get; set; }

[PacketIndex(1)]
public short YCoordinate { get; set; }
```

##PacketPropertyType##
Property in PacketDefinition is one of the basics of our logic, as often we need to use lists of items and amount of them.

###Number Value (T)###
Depending on the size of the value, we can use Byte, Short, Int32, Int64 as Property type for Packet-Definition. 
Byte: 0-255 (NON NULLABLE)
Byte?: -1-255 (NULLABLE)
```csharp
[PacketIndex(3)]
public byte Speed { get; set; }
```

###Number Value (T)###
Depending on the size of the value, we can use Byte, Short, Int32, Int64 as Property type for Packet-Definition. 
Byte: 0-255 (NON NULLABLE)
Byte?: -1-255 (NULLABLE)
```csharp
[PacketIndex(3)]
public byte Speed { get; set; }
```

###Enum###
To specify of which type a Packet is, we use Enum. After defining it in the Domain project, we can simple use it. It must derive from a number type (byte, short, int). It will be serialized to it's number value and not to it's string value.
```csharp
[PacketIndex(1)]
public CharacterOptionType CharacterOption { get; set; }
```

###PacketBase###
   - Serialization and Deserialization of sub-packets just by splitting it by space or '^'. PacketBase can be used with the ReturnPackets flag which is defined in the ExtendedPacketDefinition.
   - Example: "packetheader 1 2 3 4 _**3 115 1 11**_ -1 2 1", this is an example packet where the part _**3 115 1 11**_ is a PacketBase value on index 4.
```csharp
[PacketIndex(4)]
public WalkPacket Walk { get; set; }
```

###Boolean###
If a Value can only be 0 or 1, we use a boolean in PacketDefinition.
```csharp
[PacketIndex(3)]
public bool IsAdmin { get; set; }
```

###List\<PacketBase>###
   - Serialization and Deserialization of sub-packet list to simple list of specified type: "equip 5 0 _**0.4903.5.0.0 2.340.0.0.0 3.340.0.0.0 4.340.0.0.0 5.340.0.0.0 6.340.0.0.0 7.340.0.0.0**_"  
   - Example: "0.4903.5.0.0 2.340.0.0.0 3.340.0.0.0 4.340.0.0.0 5.340.0.0.0 6.340.0.0.0 7.340.0.0.0" -> List\<EquipSubPacket>
```csharp
[PacketIndex(2)]
public List<EquipSubPacket> EquipEntries { get; set; }
```
where EquipSubPacket is:
```csharp
[PacketHeader("sub_equipment")]
public class EquipSubPacket : PacketBase
{
// Properties
}
```
###List\<T>###
   - Serialization and Deserialization of sub-packet list separated by spaces. Example: "in 1 Character - 1 80 116 0 2 1 0 3 0 _**-1.12.1.8.-1.-1.-1.-1.-1**_" -> List\<short?>, if anything in the list can be -1 the generic list type must be a nullable.
```csharp
[PacketIndex(12)]
public List<short?> CharacterEquipment { get; set; }
```

###PacketBase###
All this features are possible through the PacketDefintion which is a class deriving from PacketBase.
If you want to know something about ReturnPacket, SerializeToEnd or Generics, take a look at the Extended Packet-Definitions.

###[[Extended PacketDefinition|ExtendedPacketDefinition]]###