* [element](Useful-Tags#element)
* [bitmap](Useful-Tags#bitmap)
* [container](Useful-Tags#container)
* [layout](Useful-Tags#layout)
* [button](Useful-Tags#button)
* [togglebutton](Useful-Tags#togglebutton)
* [slider](Useful-Tags#slider)
* [layer](Useful-Tags#layer)
* [animatedlayer](Useful-Tags#animatedlayer)

## Element
Starts the process of naming, this is where the bitmaps are put.

## Bitmap

Stores an image under a specific id, useful for multiple references. \
`<bitmap ` \
`id="play" ` Used to be referenced elsewhere \
`file="Play.png"  ` The file to be opened, from the root of the skin \
`w="389" h="126"` Width and height of the image, optional but should be added for clarity \
`/>` Self closing

## Container
This is a window, every different window uses a different container \
` <container` \
`id="main"` Used to be referenced elsewhere, main is special though since that marks it as the centrepiece\
`>` Needs a closing tag

## Layout
Stores a bunch of elements, think buttons, layouts, images \
`<layout` \
`id="normal"` Used to be referenced elsewhere \
`background="MainBackground.png"` Optional \
`>` Needs a closing tag

## Button
Used to do a specific action when pressed \
`<button`\
				`id="play"` 	Used to be referenced elsewhere\
				`x="80" y="200"` 	The position of the button\
				`action="STOP"`	What the button can do, see [Button Actions](Actions#Button)\
				`image="stop"` 	The button image when nothing is happening, defined with a bitmap\
				`hoverimage="stop.hover"` 	The button image when hovered by the mouse\
				`downimage="stop.down"`		The button image when pressed\
				`rectrgn="1"`		No idea what this does\
`/>` Self closing

## Toggle Button
Like its cousin button, except it works like a minecraft lever.  See [Toggle Button Actions](Actions#Toggle-Button) instead.

## Slider
Slides a value up & down\
`<slider`\
				`id="seek"`		Used to be referenced elsewhere\
				`thumb="slider.seek"`		Reference to the bitmap\
				`hoverthumb="slider.seek.1"`		Reference to the bitmap\
				`downthumb="slider.seek.2"`		Reference to the bitmap\
				`action="seek"`		See [Slider Actions](Actions#slider)\
				`x="" y=""`		Position of the slider\
				`w="no." h="no."` How long the slider is\
			`/>`Self closing
## Layer
Basically an image
`<layer`\
				`id="layer1"`		Used to be referenced elsewhere\
				`image="layer.strip"`		Reference to the bitmap\
				`x="80" y="80"` Width and height of the image \
			`/>`Self closing

## AnimatedLayer
Instead of importing an image and making it static, this breaks up the image into multiple parts. It then cycles it, making an animated image!\
`<AnimatedLayer`\
				`x="80" y="80"`	Position of the animation\
				`image="anim.layer1"`		Reference to the bitmap\
				`w="25" h="50"`			Width and height of the FRAME, so if you had
										  a 12 frame animation with a canvas 120px by 120px
										  you would put 10px by 120px
										  You can reverse the order.\
				`autoplay="1"`	1 = play on loading, 0 = don't\
				`autoreplay="1"`		1 = loop, 0 = play once\
				`id="animated"`		Seems to be used when referenced by other components?\
				`speed="12"`			Speed in fps\
			`/>`Self closing