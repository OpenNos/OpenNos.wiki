#PacketDefiniton#
PackedDefinition is serialization template class which derives from PacketBase.  
PacketDefinition consists of:  

##PacketIndex##
Indicates the index of the serialized Property in the string **excluding the PacketHeader**.  
Example: WalkPacket "walk 22 10 1 2"  PacketIndex 0 is x (22), PacketIndex 1 is y (10).  

##ReturnPacket##
Only possible with PacketBase Property, adds '#' or '^' to the header and includes it in the output.  
Example: "#u_i^1^1^1^3".

##SerializeToEnd##
From PacketIndex 0 will be serialized normally until the property which sets this SerializeToEnd to true.  
Example: "msg 1 1 1 1 This is a Message" PacketIndex(4, SerializeToEnd=true) would serialize "This is a Message", PacketIndex(4) would only serialize "This".

