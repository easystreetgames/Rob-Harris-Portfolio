# mesh - Peer-to-Peer Mesh Networking

The `mesh` anim provides peer-to-peer communication between app instances using WebRTC with enhanced multi-peer mesh networking capabilities.

## Overview

MeshAnim enables real-time peer-to-peer communication with support for:
- **Single, Multi, and Full Mesh** connection modes
- **Broadcast messaging** to all connected peers
- **Multi-target messaging** to specific peer groups
- **Dynamic connection management** with configurable limits
- **State synchronization** for objects across peers
- **Backwards-compatible** with single-peer API

## Connection Modes

### single
Traditional one-to-one peer connection. One peer connects to exactly one other peer.

### multi
Hub-and-spoke model where one host connects to multiple peers, but peers don't connect to each other.

### mesh
Full mesh networking where all peers connect to each other, creating a fully distributed network.

## Basic Parameters

All mesh anims inherit [basic anim parameters](./core-anims.md#basic-anim-parameters) (wait, in, out, block, destroy, reset, make, set).

## Connection Setup Parameters

### peer (string)
Aliases: `peer`

The unique identifier for this peer in the network.

### target / to / connect (string)
Aliases: `target`, `to`, `connect`

The peer ID to connect to.

### host / server (boolean)
Aliases: `host`, `server`

If true, this peer acts as a host waiting for incoming connections. If false, acts as a member connecting to a host.

### signal / ws / websocket (string)
Aliases: `signal`, `ws`, `websocket`

WebSocket signaling server URL for WebRTC negotiation.

### web (boolean)
Aliases: `web`

Signal through the HTTP relay on the web host (`MESH_WEB_RELAY_URL`) unless `signal=` is given. The relay is polled every 1s, slowing to every 3s when quiet, until the page closes or `norelay` runs.

### norelay (boolean)
Aliases: `norelay` (property `dropRelay`)

Waits until this peer has an open data channel, then stops polling the HTTP relay (`MeshConnectionManager.dropSignaling()`) and finishes. Peers already connected keep working; nobody new can connect through this peer, and it can't reconnect without a reload. Use it on a member right after its `web` setup line. On a host it closes the room. Not for `mode='mesh'` members, which still need signaling to reach each other. No effect without `web`.

```
mesh(peer='peer2' host=false web room='balloons')
mesh(norelay)
```

### channel / ch / room (string)
Aliases: `channel`, `ch`, `room`

Channel name for grouping peers (default: 'default').

### mode (string)
Aliases: `mode`, `type`

Connection mode: 'single', 'multi', or 'mesh'.

### max / limit / connections (int)
Aliases: `max`, `limit`, `connections`

Maximum number of peer connections allowed (default: 10).

### auto (boolean)
Aliases: `auto`

Enable automatic connection management.

### discovery / discover (boolean)
Aliases: `discovery`, `discover`

Enable peer discovery features.

### fetch / autofetch (boolean)
Aliases: `fetch`, `autofetch`

Automatically fetch signaling URL from backend server.

### fetchurl / apiurl (string)
Aliases: `fetchurl`, `apiurl`

URL to fetch signaling server address from (default: 'http://localhost:3002/api/signaling-url').

## Messaging Parameters

### message / msg / send / data (string)
Aliases: `message`, `msg`, `send`, `data`

Message to send to a single peer (legacy single-peer mode).

### broadcast / all (string)
Aliases: `broadcast`, `all`

Message to broadcast to all connected peers.

### peers / targets (string)
Aliases: `peers`, `targets`

Comma-separated list of peer IDs to send message to (multi-target messaging).

## State Synchronization Parameters

### sync (string)
Aliases: `sync`

Object ID to synchronize across peers.

### props (string)
Aliases: `props`

Comma-separated list of property names to synchronize.

### owner (boolean)
Aliases: `owner`

Whether this peer owns the synchronized object and broadcasts updates (default: false).
- If `owner=true`: This peer broadcasts property changes to others
- If `owner=false`: This peer receives updates from the owner peer

## Setup Examples

### Basic Host Setup
```script
// Start as host with auto-fetch signaling URL
_( mesh(peer='host1' host mode='multi' max=10 discovery auto fetch) )
```

### Basic Member Connection
```script
// Connect to host as a member
_( mesh(peer='member1' target='host1' fetch) )

// With explicit fetch URL (custom backend server)
_( mesh(peer='member1' host=false fetch fetchUrl='http://192.168.0.179:3002/api/signaling-url') )
```

### Manual Signaling URL
```script
// Host with explicit signaling server
_( mesh(peer='host1' host signal='ws://192.168.1.100:3001' mode='mesh') )
```

### Full Mesh Setup
```script
// Create full mesh network where all peers connect to each other
_( mesh(peer='peer1' host mode='mesh' max=20 discovery auto) )
```

## Messaging Examples

### Single Peer Message (Legacy)
```script
// Send message to the connected peer
_( mesh(message='Hello single peer') )
_( mesh(msg='Hello again') )
```

### Broadcast to All Peers
```script
// Send message to all connected peers
_( mesh(broadcast='Hello everyone!') )
_( mesh(all='Important announcement') )
```

### Multi-Target Messaging
```script
// Send to specific peers only
_( mesh(peers='peer1,peer2,peer3' msg='Hello group') )
_( mesh(targets='host1,member2' msg='Private message') )
```

## State Synchronization Examples

### Synchronize Object Position (Owner)
```script
// This peer owns the ball and broadcasts position updates
Circle(id='ball' x=0 y=0 color='red'
  mesh(sync='ball' props='x,y' owner)
  move(dx=100 dy=50 inf)
)
```

### Synchronize Object Position (Receiver)
```script
// This peer receives position updates from the owner
Circle(id='ball' x=0 y=0 color='red'
  mesh(sync='ball' props='x,y')
)
```

### Synchronize Multiple Properties
```script
// Owner broadcasts position, rotation, and scale
Rect(id='player' x=100 y=100 rotation=0 scale=1
  mesh(sync='player' props='x,y,rotation,scale' owner)
  // ... animations that modify these properties
)
```

```script
// Receiver updates from owner's broadcasts
Rect(id='player' x=0 y=0 rotation=0 scale=1
  mesh(sync='player' props='x,y,rotation,scale')
)
```

## Dynamic Connection Management

### Switch Connection Mode
```script
// Start in single mode
_( mesh(peer='peer1' host mode='single') )

// Later switch to mesh mode
_( mesh(mode='mesh') )
```

### Update Connection Limit
```script
// Increase max connections at runtime
_( mesh(max=20) )
```

## Complete Workflow Examples

### Interactive Peer Setup with Buttons

This example shows a complete UI for setting up peer connections with buttons:

```script
Def(
  // Owner broadcasts ball updates
  _(id=ballOwner
    mesh(sync='ball' props='x,y,color' owner)
  )

  // Listener receives ball updates
  _(id=ballListener
    mesh(sync='ball')
  )

  // Host setup
  _(id=startHost
    mesh(peer='peer1' host fetch)
    make(in=ball.ready "ballOwner")
  )

  // Member setup
  _(id=startMember
    mesh(peer='peer2' host=false fetch)
    make(in=ball.ready "ballListener")
  )

  // Messages
  _(id=sendMsg1
    mesh(target='peer2' msg='Hello from peer1!')
  )

  _(id=sendMsg2
    mesh(target='peer1' msg='Hello from peer2!')
  )

  Circle(id=ball r=30 color=red y=400
    anim(out=ball.ready)
  )
)

// UI Buttons
Text(id=hostButton "HOST"
  make(in=click.hostButton "startHost" destroy)
)

Text(id=memberButton "MEMBER" y=100
  make(in=click.memberButton "startMember" destroy)
)

Text(id=msgButton1 "message" x=300
  make(in=click.msgButton1 "sendMsg1" reset)
)

Text(id=msgButton2 "message" y=100 x=300
  make(in=click.msgButton2 "sendMsg2" reset)
)
```

### Two-Player Game Setup

**Host (Player 1):**
```script
// Setup as host
_( mesh(peer='player1' host mode='single' fetch) )

// Create ball that owner controls
Circle(id='ball' x=0 y=0 radius=20 color='blue'
  mesh(sync='ball' props='x,y' owner)
  move(dx=100 dy=75 inf)
  fence(target='boundary' inside bounce)
)

Rect(id='boundary' w=400 h=300 stroke='black')

// Send game start message
_( mesh(wait=1000 msg='Game started!') )
```

**Member (Player 2):**
```script
// Connect to host
_( mesh(peer='player2' target='player1' fetch) )

// Create ball that receives position updates
Circle(id='ball' x=0 y=0 radius=20 color='blue'
  mesh(sync='ball' props='x,y')
)

Rect(id='boundary' w=400 h=300 stroke='black')
```

### Remote Code Execution via Mesh

Send ESG script commands through mesh messages to execute on remote peers:

```script
// Define message handler that creates text from incoming messages
Def(
  Text(id=meshMsg text=$mesh.message move(dy=-50 dur=9000 des))
)

// Send ESG script as message - will be executed on remote peer
Text(id=msgButton "Send Script"
  make(in=click.msgButton "sendRemoteScript" reset)
)

Def(
  _(id=sendRemoteScript
    mesh(target='peer2' msg='[ESG]Text("Hello from peer1!" move(dy=100 des))')
  )
)
```

### Query and Manipulate Remote Objects

```script
// Query remote object and apply animation
Def(
  _(id=remoteQuery
    mesh(target='peer1' msg='[ESG]?ball(lerp(dy=-100))')
  )
)

Text(id=queryButton "Animate Remote Ball"
  make(in=click.queryButton "remoteQuery" reset)
)
```

### Multi-Peer Chat Room

**Host:**
```script
// Create chat room host
_( mesh(peer='chatHost' host mode='multi' max=50 discovery) )

// Broadcast welcome message to all
_( mesh(wait=2000 broadcast='Welcome to the chat room!') )
```

**Members:**
```script
// Join chat room
_( mesh(peer='user1' target='chatHost') )

// Send message to specific users
_( mesh(peers='user2,user3' msg='Hey there!') )

// Broadcast to everyone
_( mesh(broadcast='Hello everyone!') )
```

### Full Mesh Network with Multiple Objects

```script
// Setup mesh network
_( mesh(peer='peer1' host mode='mesh' max=10 discovery auto fetch) )

// Sync multiple objects with different properties
Circle(id='cursor' x=0 y=0 radius=5
  mesh(sync='cursor' props='x,y' owner)
  // Track mouse or user input
)

Text(id='status' text='Ready' x=10 y=10
  mesh(sync='status' props='text' owner)
  // Update status text
)

Rect(id='selection' x=0 y=0 w=50 h=50 stroke='red'
  mesh(sync='selection' props='x,y,w,h' owner)
  // Selection box updates
)
```

## Integration with Backend

The mesh system can auto-fetch the signaling server URL from your backend:

```script
// Auto-fetch from default endpoint
_( mesh(peer='auto1' host fetch) )

// Custom fetch URL
_( mesh(peer='auto2' host fetch fetchurl='http://192.168.1.100:3002/api/signaling-url') )
```

Backend endpoint should return JSON:
```json
{
  "signalUrl": "ws://192.168.1.100:3001"
}
```

## Connection States

Monitor connection state programmatically (when using JavaScript API):

```javascript
const state = meshAnim.getConnectionState();
// Returns:
// {
//   mode: 'mesh',
//   maxConnections: 10,
//   currentConnections: 3,
//   connectedPeers: ['peer1', 'peer2', 'peer3'],
//   meshState: {...}
// }
```

## Special Message Formats

### ESG Script Execution
Messages starting with `[ESG]` are executed as ESG scripts on the receiving peer:

```script
// Execute remote text creation
mesh(target='peer2' msg='[ESG]Text("Hello!" move(dy=100 des))')

// Execute remote object query and animation
mesh(target='peer1' msg='[ESG]?ball(lerp(dy=-100))')
```

### Set Variable
Messages starting with `[set]` set variables on the receiving peer:

```script
// Set a variable on remote peer
mesh(target='peer2' msg='[set]playerName=Alice')

// Set multiple variables (space-separated)
mesh(target='peer2' msg='[set]score=100 level=5 lives=3')

// Set variable then use it remotely
mesh(target='peer2' msg='[set]greeting=Hello')
mesh(target='peer2' msg='[ESG]Text($greeting move(dy=100 des))')
```

### Trigger Event
Messages starting with `[event]` trigger events on the receiving peer:

```script
// Trigger an event on remote peer
mesh(target='peer2' msg='[event]gameStart')

// Trigger event that activates waiting animations
mesh(target='peer2' msg='[event]powerUp.collected')

// Example: Remote peer waiting for event
// On peer2:
Circle(id=powerEffect
  lerp(in='powerUp.collected' scale=3 dur=500 destroy)
)
```

### Sync Command
Messages starting with `[sync]` control state synchronization on the receiving peer:

```script
// Start syncing an object on remote peer
mesh(target='peer2' msg='[sync]ball:x,y,rotation')

// Stop syncing an object
mesh(target='peer2' msg='[sync]ball:stop')

// Sync multiple properties
mesh(target='peer2' msg='[sync]player:x,y,health,score')
```

### Variable Access
Access mesh-related variables in scripts:

```script
// Display incoming messages
Text(id=meshMsg text=$mesh.message move(dy=-50 dur=9000 des))
```

## Technical Details

### Architecture
- Uses WebRTC DataChannels for peer-to-peer communication
- Falls back to BroadcastChannel for same-browser communication
- WebSocket signaling server for WebRTC negotiation
- State synchronization runs at 60fps via StateSyncManager

### Message Priority
1. **Broadcast messages** (highest priority)
2. **Multi-peer targeted messages**
3. **Single peer messages** (legacy compatibility)
4. **Connection setup**

### Connection Manager
- Singleton MeshConnectionManager handles all peer connections
- Supports dynamic connection mode switching
- Automatic reconnection and connection maintenance
- Peer discovery via signaling server

### State Sync
- Tracks specified properties on GameObject instances
- Owner peers broadcast changes via mesh network
- Non-owner peers apply received updates
- Prefix-based property name filtering (e.g., 'sync_' prefix)
- Configurable update throttling and delta compression

## Limitations

- Maximum peers depend on connection mode and network capacity
- WebRTC requires signaling server for initial connection setup
- Browser compatibility: Modern browsers with WebRTC support
- NAT traversal may require STUN/TURN servers for some networks
- State sync performance depends on number of tracked properties and update frequency

## See Also

- `StateSyncManager` for state synchronization implementation
- `MeshConnectionManager` for connection management
- Backend signaling server setup in `/backend` directory
