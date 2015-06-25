This is a custom Sidebar



var lineSize:Number = 150;										//	slider line size
var lineColor:uint =0x000000; 									//	slider line color
var radius:Number = 8;											//	ball radius
var ballColor:uint =0xff0000; 									//	ball color
var arrows:Boolean = true; 										//	show arrows?

var contentToShow:ContentToShow = new ContentToShow()			//	content to show

var slider:Control = new Control(lineSize,lineColor,radius,ballColor,contentToShow,arrows)
addChild(slider)
slider.x = 160
slider.y = 100