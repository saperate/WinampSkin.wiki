bitmap
	Stores an image under a specific id, useful for multiple references
		ex: <bitmap id="play" file="Play.png"  w="389" h="126"/>

container
	Stores a window
		ex: <container id="main">
	
layout
	Stores a bunch of elements, think buttons, layouts, images
		ex: <layout id="normal" background="MainBackground.png">
		
button
	Used to do a specific action when pressed
		ex: <button
				id="play" 	//Seems to be used when referenced by other components?
				x="80" y="200" 	//The position of the button
				action="STOP"	//What the button can do, see Button Actions below
				image="stop" 	//The button image when nothing is happening, defined with a bitmap
				hoverimage="stop.hover" 	//The button image when hovered by the mouse
				downimage="stop.down"		//The button image when pressed
				rectrgn="1"		//No idea what this does
			/>
//////////////////////	Button Actions
PLAY, 
STOP, 
PAUSE, 
SWITCH (switches layout) [needs to have param="layout_name"]
//////////////////////

togglebutton
	Like its cousin button, except it works like a minecraft lever. See Toggle Button Actions instead.
////////////////////// Toggle Button Actions
SHUFFLE,
REPEAT,
CROSSFADE
//////////////////////

slider
	Slides a value up & down
		ex: <slider
				id="seek"		//Seems to be used when referenced by other components?
				thumb="slider.seek"		//Reference to the bitmap
				hoverthumb="slider.seek.1"		//Reference to the bitmap
				downthumb="slider.seek.2"		//Reference to the bitmap
				action="seek"		//See Slider Actions
				x="" y=""		//Position of the slider
				w="no." h="no." //How long the slider is
			/>
////////////////////// Slider Actions
SEEK
//////////////////////

layer
	Basically an image
		ex: <layer
				id="layer1"		//Seems to be used when referenced by other components?
				image="layer.strip"		//Reference to the bitmap
				x="80" y="80"			
			/>

animatedlayer
	Instead of importing an image and making it static, this breaks up the image into multiple parts
	It then cycles it, making an animated image!
		ex: <AnimatedLayer
				x="80" y="80"	//Position of the animation
				image="anim.layer1"		//Reference to the bitmap
				w="25" h="50"			//Width and height of the FRAME, so if you had
										  a 12 frame animation with a canvas 120px by 120px
										  you would put 10px by 120px
										  You can reverse the order.
				autoplay="1"		//1 = play on loading, 0 = don't
				autoreplay="1"		//1 = loop, 0 = play once
				id="animated"		//Seems to be used when referenced by other components?
				speed="12"			//Speed in fps
			/>
			
			
Made with the help of this forum: 
https://geek.digit.in/community/threads/lesson-4-1-5-6-updated-make-your-own-skins-for-winamp-5.8577/