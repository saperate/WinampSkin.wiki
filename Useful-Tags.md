* [bitmap](Useful-Tags#bitmap)
* [container](Useful-Tags#container)
* [layout](Useful-Tags#layout)
* [button](Useful-Tags#button)
* [togglebutton](Useful-Tags#togglebutton)
* [slider](Useful-Tags#slider)
* [layer](Useful-Tags#layer)
* [animatedlayer](Useful-Tags#animatedlayer)


## Bitmap

Stores an image under a specific id, useful for multiple references. \
`<bitmap ` \
`id="play" ` Used to be referenced elsewhere \
`file="Play.png"  ` The file to be opened, from the root of the skin \
`w="389" h="126"` Width and height of the image, optional but should be added for clarity \
`/>` Self closing

## Container
Stores a window \
` <container` \
`id="main"` Used to be referenced elsewhere, main is special though\
`>` Needs a closing tag

## Layout
Stores a bunch of elements, think buttons, layouts, images \
`<layout \`
`id="normal"` Used to be referenced elsewhere \
`background="MainBackground.png"` Optional \
`>` Needs a closing tag