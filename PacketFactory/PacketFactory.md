#PacketFactory#
Our implementation of PacketFactory is concept of easy and fast packet management, we wanted to avoid directly working on strings.  
It allows us to Deserialize from [PacketDefiniton](PacketDefinition) to a string and Serialize from a PacketDefinition to a String.   

PacketFactory should always be used through PacketDefinition and all primitive string operations should be avoided.  
Example of usage:  
  
Deserialization/Serialization:

    // some packet
    string walkPacket = "walk 3 115 1 11";
    // deserialization
    WalkPacket DeserializedWalkPacket = PacketFactory.Deserialize<WalkPacket>(walkPacket);
    // serialization
    string serializedWalkPacket = PacketFactory.Serialize(DeserializedWalkPacket);

PacketFactory also has option to inject PacketDefinition directly to Handler implementation.  
Injection:

    public void Walk(WalkPacket packet)   
    {   
      //do something   
      MovePacket movePacket = new MovePacket(x,y,..);   
      Session.SendPacket(movePacket);   
    }
