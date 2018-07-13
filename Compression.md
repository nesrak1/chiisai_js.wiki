## Chiisai and compression

In the js13kgames competition, files are contained inside of a zip file. Deflate is the only real supported zip compression method, so using PPMd would prevent most people from even opening the zip in the first place (unless they used 7-Zip or something, but PPMd is cheating anyway.) Because of this, using self extracting methods like se-pngs or regpack wouldn't really work out and end up making the file size bigger. The only thing we can really do is work with deflate.

## Build order

The best way to get a small size is to use this workflow:

**Use a [shader compressor](https://github.com/laurentlb/Shader_Minifier) or manually replace the names of the variables.**

Copy your shaders into separate files then run shader minifier like this for each one:

`shader_minifier vertex.glsl -o v.js --format js`

You'll get the variables for the constants and the compressed shader itself. Make sure to replace the names in resourceMeta with the names of the replaced variables. For example, if you see `var_AVERTEXCOLOR = "n"` then replace `aVertexColor` with `n` in resourceMeta.

**Combine your js files together. Prevents you from having to make extra closure files.**

Sometimes it is easier to keep all of your code in the same file (of course not stats.js) to prevent from having to copy into a temporary file to concatenate everything together every time you build. You can also create externs or exports but that can overcomplicate things.

**Run [Closure Compiler](http://closure-compiler.appspot.com/) with `ADVANCED_OPTIMIZATIONS` on the engine file.**

If on the command line, use `java -jar ccnew.jar --compilation_level ADVANCED_OPTIMIZATIONS --language_in="ECMASCRIPT6" --language_out="ECMASCRIPT6" --js engine_small.js --js_output_file ee.js`. You can remove `"use strict";` from the top.

**Run [RegPack](https://siorki.github.io/regPack.html) with WebGL on the context var then take the preprocessed version.**

This is probably very inefficient considering it also tries to RegPack which takes a long time even though we won't use it. Someone could probably make a modification to it or another program entirely.

Anyway, make sure the setting is "Assume global variable `varname` is `WebGL canvas context`", where varname is the name of the variable that closure set where it says `varname=document.getElementById("c").getContext("webgl2");` RegPack will then shorten the names of gl calls and constants (except that it fails to correctly OR two constants together so check for the gl.clear call to make sure it doesn't have `gl.DEPTH_BUFFER_BIT`. The correct code is `b.clear(16640);`)

**Move the WebGL renaming code after the context is created.**

RegPack assumes the canvas variable is global but this depends on the fact that gl has to be set when the variable is defined. Since the context is created in setup, you'll have to look for a line of code at the beginning like this: `for(e in b)b[e[0]+[e[7]]+[e[13]]]=b[e];` and move it past the code in the above paragraph that calls `getContext`.

**Add into a zip and compress with advzip -4 flag set.**

Just run this command (i flag really doesn't matter):

`advzip in.zip -i 10 -4 -a out.js`

If you need to automate, you can download [Closure Compiler](https://developers.google.com/closure/compiler/) and [RegPack](https://github.com/Siorki/RegPack/archive/master.zip) for batch use.

## Precalculated matrices

If you end up using any matrix math like multiplying, you can use http://algebrite.org/ to simplify the matrices. For example, here's the code I used the generate the transform function (which is now replaced with lookAtFps):

```glsl
L=[[1,0,0,0],[0,1,0,0],[0,0,1,0],[x,y,z,1]]
M=dot([[w,f,0,0],[-f,w,0,0],[0,0,1,0],[0,0,0,1]],L)
N=dot([[c,0,-d,0],[0,1,0,0],[d,0,c,0],[0,0,0,1]],M)
O=dot([[1,0,0,0],[0,a,b,0],[0,-b,a,0],[0,0,0,1]],N)
O
```
(where w = e but e is taken as exp(1) in algebrite)

This is a much better solution than using for loops (which are inefficient) or tons upon tons of matrix multiplying (which actually doesn't compress very well despite having duplicate information you think would compress good).