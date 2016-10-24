###PacketPropertyType###
Property in PacketDefinition is one of the basics of our logic, as often we need to use lists of items and amount of them.
 - Nullable\<T> 
  - Means that sub-packet can equal to -1 and if it does its considered null.
```csharp
[PacketIndex(17)]
public Nullable<byte> FairyMovement { get; set; }
```
 - PacketBase  
   - Serialization and Deserialization of sub-packets just by splitting it by space or '^' eg. "walk 1 2 3 4" -> "1 2 3 4" its used with ReturnPacket.  
```csharp
[PacketIndex(15)]
public bool IsSitting { get; set; }
```
 - List\<PacketBase>  
   - Serialization and Deserialization of sub-packet list to simple list of specified type like: 1.2.3.4.5.6.7.8.9.10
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
   - Serialization and Deserialization of sub-packet list separated by spaces. Example: "equip 5 0 0.4903.5.0.0" -> "0.4903.5.0.0"
```csharp
[PacketIndex(12)]
public List<int?> Equipments { get; set; }
```