```

import Gaffer
import GafferUI

# gaffer needs a script context
script = Gaffer.ScriptNode()

# create some nodes
node=Gaffer.Node( 'animation_alembic_test' )
node['file'] = Gaffer.StringPlug()
node['file'].setValue( 'test.abc' )
node['out']= Gaffer.Plug( direction = Gaffer.Plug.Direction.Out )
script.addChild( node )

node=Gaffer.Node( 'camera_alembic_test' )
node['file'] = Gaffer.StringPlug()
node['file'].setValue( 'camera.abc' )
node['out']= Gaffer.Plug( direction = Gaffer.Plug.Direction.Out )
script.addChild( node )

# create a node to connect other nodes to
node=Gaffer.Node( 'mayaScene' )
for n in range(2):
    node['in%d' % n] = Gaffer.Plug()
script.addChild( node )

# connect nodes
script['mayaScene']['in0'].setInput( script['animation_alembic_test']['out'] )
script['mayaScene']['in1'].setInput( script['camera_alembic_test']['out'] )

# now we create the window and all the UI
with GafferUI.Window('test') as window:
    with GafferUI.SplitContainer( GafferUI.SplitContainer.Orientation.Horizontal ):
        nodeGraph = GafferUI.NodeGraph( script )
        GafferUI.NodeEditor( script )

graph=nodeGraph.graphGadget()
graph.getLayout().layoutNodes( graph )

window._qtWidget().resize( 1200, 800 )
window.setVisible( True )

GafferUI.EventLoop.mainEventLoop().start()

```