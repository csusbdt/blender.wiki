To run an external file from the Blender Python console:

~~~
filename = "/full/path/to/myscript.py"
exec(compile(open(filename).read(), filename, 'exec'))
~~~

This was taken from [Tips and Tricks](https://docs.blender.org/api/blender_python_api_2_59_2/info_tips_and_tricks.html).

Example

~~~
filename = 'C:\\Users\\csusb\\Desktop\\blender\\shelf\\shelf3.py'
exec(compile(open(filename).read(), filename, 'exec'))
~~~
