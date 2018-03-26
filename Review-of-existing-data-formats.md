We need to define a data format for floWeaver that can represent flow data of many kinds. It should not be specific to a particular domain: it should fit as well with describing flows of steel through a steelworks as with the relationship between agricultural land grades and their output.

## Existing Sankey diagram formats

- e!Sankey
- SankeyMatic
- Circular Sankey
- d3-sankey format
- d3-sankey-diagram format
- Unpublished "Captain Sankey" format
- ...?

### e!Sankey

[e!Sankey](https://www.ifu.com/en/e-sankey/) is commercial software for drawing Sankey diagrams.

TODO: how does it structure saved data?

### SankeyMatic

[SankeyMatic](http://sankeymatic.com/) is an online tool for drawing Sankey diagrams based the [d3 Sankey library](https://bost.ocks.org/mike/sankey/). It uses a simple text-based format that can be easily generated in Excel by combining columns:

```
A [8] C
B [4] C
```

Colours and opacity can be customised, for example to set individual flow colours and opacity:
```
A [8] C #DD0000.9
B [4] C #00CC00.4
D [4] C
```
and to set node colours, and optionally the colour of adjoining flows:
```
:C #990099 >>
A [8] C
B [4] C
C [6] D
C [6] E
```

### Circular Sankey

[Circular Sankey](http://www.visualisation.industrialecology.uni-freiburg.de/frmHome.aspx) is a web-based tool for creating Sankey diagrams. It reads data in a text-based format with a sheet for nodes and a sheet for links.

Nodes:
```
[name] [color] [orientation] [width] [height] [x_position] [y_position]
[A] [(0,191,255)] [270] [40.00] [35.31] [98] [242]
[B] [(0,191,255)] [0] [40.00] [82.40] [320] [68]
```

Links:
```
[source] [value] [flow color] [ab] [target]
[A]  [15]  [(0,191,255)] [ab] [B]
```
where
- `a` is: 'C': Cubic Bezier ...
- `b` is: 'n': no arrow, '1': arrow type 1, '2': arrow type 2, ... 

The same columns can also be read from an Excel workbook with two sheets.

### d3-sankey format

[d3-sankey](https://github.com/d3/d3-sankey) is the original d3 Sankey diagram plugin. It expects data in JSON format with a list of nodes and a list of links.

The nodes must be objects but they have no required properties -- the user can choose whether to identify them by their numeric index, an id, or another property.

The links must be objects with the properties:
- link.source - the link's source node
- link.target - the link's target node
- link.value - the link's numeric value

The Sankey plugin assigns these properties:
* *node*.sourceLinks - the array of outgoing [links](#sankey_links) which have this node as their source
* *node*.targetLinks - the array of incoming [links](#sankey_links) which have this node as their target
* *node*.value - the node’s value; the sum of *link*.value for the node’s incoming [links](#sankey_links)
* *node*.index - the node’s zero-based index within the array of nodes
* *node*.depth - the node’s zero-based graph depth, derived from the graph topology
* *node*.height - the node’s zero-based graph height, derived from the graph topology
* *node*.x0 - the node’s minimum horizontal position, derived from *node*.depth
* *node*.x1 - the node’s maximum horizontal position (*node*.x0 + [*sankey*.nodeWidth](#sankey_nodeWidth))
* *node*.y0 - the node’s minimum vertical position
* *node*.y1 - the node’s maximum vertical position (*node*.y1 - *node*.y0 is proportional to *node*.value)
* *link*.y0 - the link’s vertical starting position (at source node)
* *link*.y1 - the link’s vertical end position (at target node)
* *link*.width - the link’s width (proportional to *link*.value)
* *link*.index - the zero-based index of *link* within the array of links

### d3-sankey-diagram format

[d3-sankey-diagram](https://github.com/ricklupton/d3-sankey-diagram) is another d3-based Sankey diagram plugin that is used by default within floWeaver. It adds some extra features over the original d3-sankey plugin that make its data model a bit more complicated.


## Existing flow data formats

- STAN
- ...?