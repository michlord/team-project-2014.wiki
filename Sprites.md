# Sprites

We have two classes to represent basic graphic object - sprite:
- Video::Render::Sprite
- Video::Render::AnimatedSprite (extends Video::Render::Sprite)

### Static sprites (Video::Render::Sprite)
Static sprites represent objects that will not change (in means of their appearance). They are 'constant". They consist of single frame.


### Animated sprites (Video:::Render::AnimatedSprite)
Animated sprites represents objcts which changes their appearance periodically - like an animation. They consist of multiple frames, each representing different state or phase of animation and each has it's own duration.

### Frame
Sprite's frame is single image that represents current state/phase of sprite. Static sprite has one frame, animated sprites can have more than one (and usually has).

Frame consist of:
- Duration - time that frame can be visible from it's load to the time, when next frame is loaded
- Time left - time from now that current frame should be visible until the change to next frame
- Texture segment - boundries for texture that specifies where on the texture is image for this frame.

### Interface for all sprites
- update(timeElapsed) - update's information about sprite based on the time that has passed since last update
- draw(Window) - draws sprite on window
- insertFrame(Frame) - adds frame to Sprite

Rest of API for them is pretty self-explainatory so i'll skip it.

### Difference between Sprite and AnimatedSprite

- update() - for Sprite it doesnt actually do anything, since there is only one frame and it doesnt need any updates. For AnimatedSprite it udpates time values for frames and if necessery, changes current frame to next in container.

- draw() - for Sprite it draws only frame, for AnimatedSprite it draws current frame.

- insertFrame() - for Sprite it replaces only frame with new one and for AnimatedSprite it adds new frame to list of all frames.


### Misuse
Any misuse is repported to logger to Engine error. All errors will be printed only ONCE (!) per invalid use of given object. Invalid use reported to logger:

- rendering without binded texture
- rendering with null windowHandle pointer
- rendering animated sprite with 0 frames inserted
- use at least once update() on Sprite to set it up.


### Animation
Animation class is container to group all animation sequances (AnimatedSprite objects) for given entity in one place. It allows you to set current sequence, set if it will be repeated after finishing, if it should change to another sequence or if it should execute specific funtion. Animation' example is also provided (see below).

### Example
There is an example made and added to CMake to test Sprite and AnimatedSprite classes in real-life environment. You can find it in **test/examples/sprite/** directory.