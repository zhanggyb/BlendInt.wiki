## Basic classes in BlendInt:

### Object

Object is the base class of most classes in BlendInt. There is only
one member variable in Object: *reference_count_*, and the only
purpose of Object is to work with RefPtr<> to support
reference-counting shared smartpointer.

### AbstractForm

AbstractForm is the base class of forms which represent graphical
objects in 2D.

There's no position property in a form class, you could draw a form by
specifying the coordinate.

A typical form is icon.

### AbstractView

AbstractView is the base class of *views* -- the things that appear in
your app's interface. A view is a unit of your app that knows how to
draw itself, and how to sense that the user touch it by a mouse click,
ker press, etc.

There're different types of views in BlendInt:

- Windows
- Frames
- Widgets
- Nodes

#### AbstractWindow

AbstractWindow is a speical view in BlendInt, as its name hints, it's
a abstract class represents the window in your desktop.

You must define your sub class of AbstractWindow and use your favorite
window framework to create a window.

It must provide a OpenGL Context and dispatch HID events to it's sub
views.

#### AbstractFrame

Frame is used to divide the window (or GL context) into different
regions, hold and manage widgets inside and process the HID events get
from window.

A frame can only be added and removed in a window or another frame,
and use framebuffer object to render widgets into a texture in
general. This makes sure the widgets whithin the frame will be
rendered only when needed.

Frame can be focused. A focused frame has the high priority to accept
HID events from window and display on other frames.

A floating frame (e.g. a tooltip) always displays on top of regular
frames.

#### AbstractWidget

Abstract class of widgets -- a view with rich UI details: buttons,
slider, text edit etc.

#### AbstractNode

AbstractNode is a special view in BlendInt, it's used to provide a
Blender-like node -- which can only be added and removed in NodeView,
but it can hold other widgets.
