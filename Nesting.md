## Introduction

Elements can nest other elements within them. This creates a new sandboxed layer for a layout engine to do its work.

![](https://raw.githubusercontent.com/gravitypersists/leaf/master/misc/wiki-images/layer-sketch.png)

The quintessential example of this is nesting is a element representing a Multiple Choice element (MC), which might have four options represented via Image elements (I)

![](https://raw.githubusercontent.com/gravitypersists/leaf/master/misc/wiki-images/nested-sketch.png)

This allows for greater reusability and composability of elements as they are relieved from knowing both about their parents and children in the rendering tree. With this paradigm, you do not need to make a Multiple Choice element capable of rendering text, images, math equations, videos, canvas/svg diagrams, etc. You just need to make a single element capable of rendering children, which are also renderable in the leaf framework. 

An entire tree representing a page might look something like this: 

![](https://raw.githubusercontent.com/gravitypersists/leaf/master/misc/wiki-images/tree-sketch.png)

## How to

Coming Soon.