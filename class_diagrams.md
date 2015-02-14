
## Basic classes in BlendInt:

### Inheritance

![Inheritance of basic classes](http://yuml.me/diagram/plain/class/[Object]^-[AbstractForm],[Object]^-[AbstractView],[AbstractView]^-[AbstractWidget],[AbstractView]^-[AbstractFrame],[AbstractView]^-[AbstractWindow],[AbstractView]^-[AbstractNode])

### Object

![Object class](http://yuml.me/diagram/plain/class/[Object|-reference_count_:size_t=0|+reference_count();+Logout()])

### AbstractForm

![AbstractForm class](http://yuml.me/diagram/plain/class/[AbstractForm|-size_|+Resize();+size();+Draw();#PerformSizeUpdate();#set_size()])

### AbstractView

#### AbstractFrame

#### AbstractWidget

#### AbstractWindow

#### AbstractNode