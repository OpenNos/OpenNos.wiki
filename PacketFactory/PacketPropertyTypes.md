###PacketPropertyType###
Property in PacketDefinition is one of the basics of our logic, as often we need to use lists of items and amount of them.
 - Nullable\<T> 
  - Means that sub-packet can equal to -1 and if it does its considered null.
```csharp
[PacketIndex(17)]
public Nullable<byte> FairyMovement { get; set; }
```
 - PacketBase  
   - Serialization and Deserialization of sub-packets just by splitting it by space or '^' eg. "walk _**3 115 1 11**_" -> 3 -> short 115 -> short 1 -> short 11 -> short. PacketBase type is used with ReturnPackets 
```csharp
[PacketIndex(15)]
public bool IsSitting { get; set; }
```
 - List\<PacketBase>  
   - Serialization and Deserialization of sub-packet list to simple list of specified type: "equip 5 0 _**0.4903.5.0.0 2.340.0.0.0**_"  
   - 0.4903.5.0.0 2.340.0.0.0 -> List<EquipSubPacket>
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
 - List\<T>  
   - Serialization and Deserialization of sub-packet list separated by spaces. Example: "in 1 ImACharacter - 1 80 116 0 2 1 0 3 0 _**-1.12.1.8.-1.-1.-1.-1.-1**_" -> List<int?>, if everything in list is -1 then List is null.
```csharp
[PacketIndex(12)]
public List<int?> Equipments { get; set; }
```