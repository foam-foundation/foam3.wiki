FLOW, the FOAM Live Object Workspace is an experimental cross between a paint program and a spreadsheet.
Rather than just creating static pictures or diagrams, the attributes of elements making up a picture can
be scripted with reactive formulas, just like with a spreadsheet cell. Thus stack images can be brought to life
to form animations, games, simulations or interactive infographics.

This video show the main paint-program / workspace features (developed in exactly one week):

https://drive.google.com/file/d/1YhGs1UPHUq39n0M5YIl_2XT9iocUjvuf/view?usp=sharing

This shows 2D and 3D Turtle graphics that I added after:

https://www.youtube.com/watch?v=4wO_RrftJTE

Workspace types:
1. 2D Canvas
2. Simple Spreadsheet - A conventional spreadsheet.
3. Calculator - Like a 1-dimensional spreadsheet that resembles a more conventional calculator but with the advantage that if you update a value, then all dependent values will also update.

Future workspace types could include things like a 3D world, databases, text documents, slide-shows, graphs, animation timelines, musical scores or any number of other types of containers.

To run flow, first clone the FOAM3 repository:

    $ git clone https://github.com/kgrgreer/foam3.git

Then start the NANOS server:

    $ ./tools/build.js -Jdemo

Then point your web browser to:

    http://localhost:8080/foam3/src/com/google/flow/index.html
