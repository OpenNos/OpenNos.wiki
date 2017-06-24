## Architecture

The basic architecture of the Project is a 3 Layer Architecture Between the **PacketHandler** which actually handles the requests from the Client thru its Attribute Packet definition. This calls the specific **Logic** which passes data to the **DAL** or gets it from the **DAL**.

Specific **Logic** / functionality is handled by an Object which is bound to the client. This is an functional Layer and he should Handle all of the DAL calling.

The **DAL** is an interface implemented architecture known by the Gang of Four.