## API

## Props

Property|Description|Type|Default
-|-|-|-
nodes|Collection of nodes|`Array`|`[{id: 1, x: 140, y: 270, name: 'Start', type: 'start'}, {id: 2, x: 540, y: 270, name: 'End', type: 'end'}]`
connections|Collection of connections|`Array`|`[{source: {id: 1, position: 'right'}, destination: {id: 2, position: 'left'}, id: 1, type: 'pass',          }]`
width|Width of canvas|`String` \| `Number`|`800`
height|Height of canvas|`String` \| `Number`|`600`
locale|Display language, available values: `'en'`, `'zh'`|`String`|`'en'`
readonly|Read-only|`Boolean`|false
editnode|Display language|`(node) => void`|-
editconnection|Display language|`(connection) => void`|-
save|Display language|`(nodes, connections) => void`|-

### Properties.Node

Property|Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Type|Default
-|-|-|-
id|ID|`Number`|`+new Date()`
x|Horizontal position of node|`Number`|-
y|Vertical position of node|`Number`|-
type|Type of node|`String`|`'operation'`
width|Width of node|`Number`|`120`
height|Height of node|`Number`|`60`
render|Custom render function|`Function`|Function of create standard shapes(ellipsis, rectangle)

### Properties.Connection

Property|Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Type|Default
-|-|-|-
id|ID|`Number`|`+new Date()`
source|Source of connection|`Object`|-
destination|Destination of connection|`Object`|-
type|Type of connection|`String`|`pass`

### Properties.Connection.Source & Properties.Connection.Destination

Property|Description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Type|Default
-|-|-|-
id|Node id|`Object`|-
position|Starting/Ending position of node|`Object`|-