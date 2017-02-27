`import Gaffer`
`import GafferUI`

`script = Gaffer.ScriptNode()`

`node=Gaffer.Node( 'animation_alembic_test' )`
`script.addChild(node)`

`node['file'] = Gaffer.StringPlug()`
`node['file'].setValue('test.abc')`


`node['in'] = Gaffer.Plug()`
`node['out']= Gaffer.Plug( direction = Gaffer.Plug.Direction.Out )`

`with GafferUI.Window('test') as window:`
    `with GafferUI.SplitContainer( GafferUI.SplitContainer.Orientation.Horizontal):`
        `nodeGraph = GafferUI.NodeGraph( script )`
        `GafferUI.NodeEditor( script )`

`graph=nodeGraph.graphGadget()`
`graph.getLayout().layoutNodes(graph)`

`window._qtWidget().resize( 1200, 800 )`
`window.setVisible(True)`

`GafferUI.EventLoop.mainEventLoop().start()`