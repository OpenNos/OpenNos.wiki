#Extended Packet Definition#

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
