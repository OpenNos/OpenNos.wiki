## PacketHandler

### Usage
A PacketHandler is a Method-library which has Methods for specified client commands.

For instance:
```csharp
[Packet("Char_NEW")]
public string CreateCharacter(string packet, int sessionId) { return String.Empty; }
```
This Method will be triggered when a Packet with the Header "Char_NEW" is received. The given parameters will be passed to the Method.

### Instantiation

After a new PacketHandler has been created thru inheritance, it needs to passed to the NetworkManager, it instantiates a PacketHandler for each connected client.