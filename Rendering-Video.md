There are 2 approaches to rendering video: the key frame approach and the callback approach.

## Rendering video with the key frame approach

I developed the following script to show one way to generate animation by setting key frames.
The script depends on a help module that I also wrote and which follows this code.

_anim1.py:_
~~~
import bpy
import helper

helper.setup()

# Create scene.
cube = bpy.data.objects['Cube']

# Make the animation 3 seconds.
scene = bpy.context.scene
scene.render.fps = 30
scene.frame_start = 1
scene.frame_end = 90

# Create first key frame.
cube.location = [-3, 0, 0]
cube.keyframe_insert(data_path="location", frame=1)
cube.location = [3, 0, 0]
cube.keyframe_insert(data_path="location", frame=90)

helper.render()
~~~

Here is the helper module.

_helper.py:_

~~~
import bpy
import subprocess

scene = bpy.context.scene

def setup():
        subprocess.run(["rm -f temp/*"], shell=True, check=True)

def render():
    scene.render.filepath = '//temp/'
    bpy.ops.render.render(animation=True)
    cmd = """
        ffmpeg  -f image2           \
                -pattern_type glob  \
                -framerate 30       \
                -i 'temp/*.png'     \
                -s 720x480          \
                -y                  \
                -pix_fmt yuv420p    \
                anim.mp4
    """
    subprocess.run([cmd], shell=True, check=True)
~~~

The argument `-pix_fmt yuv420p` is needed to produce video playable in OS X.
See the answer to [this question](https://apple.stackexchange.com/questions/166553/why-wont-video-from-ffmpeg-show-in-quicktime-imovie-or-quick-preview).

I created the following script to run _anim1.py_,
use _ffmpeg_ to convert the separate images to video,
and on success open the video for viewing.

_anim1.sh:_
~~~
rm -f anim.mp4
rm -f temp/*.png

export PYTHONPATH=.:$PYTHONPATH

/Applications/blender.app/Contents/MacOS/blender -b --python-exit-code 1 -P anim1.py

if [ $? -eq "0" ]; then
    open anim.mp4
fi
~~~

## Rendering video with the callback approach

As an alternative to creating keyframes,
I wrote the following to achieve the same result by
registering an animation frame event handler to be called
prior to the creation of each frame of animation.
The handler moves the cube a small amount for each frame.
I developed this code from
[Python Driven Animation](http://blenderscripting.blogspot.com/2012/09/python-driven-animaion.html),
which explains how to register a _frame_change_ event handler to move objects prior to the rendering of each frame.

~~~
import bpy
import helper

helper.setup()

cube = bpy.data.objects['Cube']
cube.location.x = -3

scene = bpy.data.scenes['Scene']

# Make the animation 3 seconds in duration.
scene.frame_end = scene.render.fps * 3

def my_handler(scene):
    # Move cube one unit in the positive X direction per second.
    cube.location.x = cube.location.x + 1 / scene.render.fps

bpy.app.handlers.frame_change_pre.append(my_handler)

helper.render()
~~~
