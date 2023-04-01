This page will provide details on all network related commands present in a default machine instance. These commands allow the user to interact with other machines without having to resort to a [Lua Shell](placeholder) to do so. The network is meant primarily to be interacted with through standard user scripts and the [Machine API](placeholder), but these commands exist for the purpose of faster prototyping of standard functionality and as templates for custom user commands.

> Network ids take the format 'network/machine', where 'network' represents the id of the network the machine connects to, and 'machine' refers to the local network id of the machine on that network you are attempting to reach.

### Network
Usage: network
Description: This command enumerates the machine present on this machines current network, returning a list of their ids.

### Ping
Usage: ping [id]
Description: This command sends a packet to the specified machine using the 'ping' protocol, the machine will send a response packet prompting the printing of 'Pong!' if it is correctly configured to do so.

### Send
Usage: send [recipient_id] [port] [payload..]
Description: This command sends packet to the recipient given in the first argument at the port also specified and with the payload given. The payload is made up of all arguments past the first two.