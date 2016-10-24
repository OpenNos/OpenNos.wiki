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

###[[PacketPropertyTypes|PacketPropertyTypes]]###

###ReturnPacket###
Only possible with PacketBase Property, adds '#' to the header of packet and includes it in the output.  
It's used for instance to create a receivable Dialog-Answer from the Client.  
Example: "#u_i^1^1^1^3".

```csharp 
[PacketIndex(0, IsReturnPacket=true)]
public UseSkillPacket UseSkillPacket{ get; set; }
```

###SerializeToEnd###
From PacketIndex 0 will be serialized normally until the property which sets [SerializeToEnd](#SerializeToEnd) to true.  
Example: "msg 1 1 1 1 This is a Message"   
PacketIndex(4, SerializeToEnd=true) would serialize "This is a Message",   
PacketIndex(4) would only serialize "This".

```csharp 
[PacketIndex(4, SerializeToEnd=true)]
public stringMessage { get; set; }
```

###PacketBase###
All this features are possible through the PacketDefintion which is a class deriving from PacketBase.

This is the most complex Packet possible because it contains:
- Generics
- ReturnPacket
- SerializeToEnd
- PacketIndex
- PacketHeader

Example: 

```csharp
namespace OpenNos.GameObject
{
    [PacketHeader("dlg")]
    public class DialogPacket<TAnswerYesPacket, TAnswerNoPacket> : PacketBase
        where TAnswerYesPacket : PacketBase
        where TAnswerNoPacket : PacketBase
    {

        // ReturnPacket example
        [PacketIndex(0, true)]
        public TAnswerYesPacket AnswerYesReturnPacket { get; set; }

        // ReturnPacket example
        [PacketIndex(1, true)]
        public TAnswerNoPacket AnswerNoReturnPacket { get; set; }

        // SerializeToEnd example
        [PacketIndex(2, SerializeToEnd = true)]
        public string DialogText { get; set; }
    }
}
```
