#PacketFactory#
Our implementation of PacketFactory is concept of easy and fast packet management, we wanted to avoid directly working on strings.  
It allows us to Deserialize from [PacketDefiniton](Basic Packet-Definition) to a string and Serialize from a [PacketDefiniton](Basic Packet-Definition) to a String.   

For custom usage of [PacketDefiniton](Basic Packet-Definition) see the [ExtendedPacketDefiniton](Extended Packet-Definition) page.

PacketFactory should always be used through PacketDefinition and all primitive string operations should be avoided.  
Example of usage:  
  
##Working with PacketFactory##

###Deserialization (String -> PacketBase)###
```csharp
// some packet
string walkPacket = "walk 3 115 1 11";
// deserialization
WalkPacket DeserializedWalkPacket = PacketFactory.Deserialize<WalkPacket>(walkPacket);
```

###Serialization (PacketBase -> String)###
```csharp
// serialization
string serializedWalkPacket = PacketFactory.Serialize(DeserializedWalkPacket);
```

###Handler Injection###

PacketFactory also has option to inject PacketDefinition directly to Handler implementation. Based on the PacketHeader of the given PacketDefinition, we're able to unique identify the arriving packet. Working with string is OBSOLETE!
```csharp
public void Walk(WalkPacket packet)   
{   
   //do something   
   MovePacket movePacket = new MovePacket(x,y,..);   
   Session.SendPacket(movePacket);   
}
```