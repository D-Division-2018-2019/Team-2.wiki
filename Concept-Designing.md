# Problem Definition:

There is a need of a cylindrical drawing robot that creates styles and patterns on cylindrical objects like flower vase, bottle, glass, etc. which has a variety of designs like circular, zig-zag, symmetrical patterns and designs with precision, which must be easy to use and has a battery of 12 Volts to work in power cuts. It is to be prepared in a span of 3 months, within the budget of Rs.3000 and should not occupy area more than 1 sq.ft. , which has a user interface for selection of the design on the curved surfaces like sphere, cone and cylinders, which is held by the robot with proper cushioning.

# Black box diagram:

![black box](https://user-images.githubusercontent.com/42511598/45215207-63091180-b2ba-11e8-9f6e-f478afa298a8.PNG)
    Fig 1. Black box diagram

# Use case diagram:

![use case new](https://user-images.githubusercontent.com/42511598/45250667-92b92780-b355-11e8-92e8-fb02f49650df.PNG)
    Fig 2. Use case diagram

#  Use cases identified:
* Turn on/off
* Hold object and drawing tool
* Read user input
* Draw pattern


## Use case:Turn on/off
Steps|User actions|Robot actions|
-----|------------|-------------|
1|Turn on the device||
2||Supply power to all the electronic components|
3|Turn off the device||
4||Cut power supply from all the electronic components|

## Use case:Hold/Display
Steps|User actions|Robot actions|
-----|------------|-------------|
1||Indication for insertion of cylindrical object|
2|Load cylindrical object||
3||Accept cylindrical object|
4||Indication for insertion of drawing tool |
5|Load drawing tool||
6||Accept drawing tool|

## Use case:Read user input
Steps|User actions|Robot actions|
-----|------------|-------------|
1||Indicate ready for drawing|
2||Indicate to enter choice of design|
3|Enter pattern/design choice||
4||Read pattern choice|
5||Send pattern data to drawing section|


## Use case:Draw
Steps|User actions|Robot actions|
-----|------------|-------------|
1||Draw on the cylindrical object|
2||Notify completion of drawing|
3|Unload the designed cylindrical object||


# Glass box diagram:

![glass box colour](https://user-images.githubusercontent.com/42511598/45250649-132b5880-b355-11e8-9c81-621f1ae92e9c.PNG)
    Fig 3. Glass box diagram

## Morphological Chart:
|Functions| Mean 1 | Mean 2 | Mean 3 | Mean 4 |
|---------|--------|--------|--------|--------|
| Source of power | Battery ![](http://www.thebatteryguys.co.uk/37-home_default/everstart-53518.jpg)| Electricity ![](https://overnightessay.com/blog/wp-content/uploads/overnightessay.com/2009/02/essay-on-electricity.png)| Solar cell ![](https://www.xump.com/images/products/OWI-Solar-Cell-Battery-150A.jpg)| |
| Data input | Keypad ![](http://images.bit-tech.net/content_images/2010/04/microsoft-sidewinder-x4-keyboard-review/featured_double.jpg)| Voice                                                 ![](https://thumbs.dreamstime.com/t/speech-recognition-line-icon-voice-control-security-vector-graphics-linear-pattern-white-background-eps-95216258.jpg)| Joystick ![](http://ecx.images-amazon.com/images/I/41NDJwerHRL._AA160_.jpg)| Gesture ![](http://www.havlena.net/wp-content/uploads/unlock-150x150.png)|
|Indicatiion | Visual display ![](http://3.imimg.com/data3/RN/QY/GLADMIN-95424/led-display-board-125x125.jpg)| Sound ![](https://www.spreadshirt.com/image-server/v1/designs/12567840,width=178,height=178/speaker-emoticon.png)| Buzzer ![](http://cdn1.bigcommerce.com/server800/a8995/products/239/images/478/piezoBuzzer__66101.1343425273.168.168.jpg?c=2)| |
|Drawing tool| Ink ![](http://www.razorbladeproducts.com/xcart/files/images/tattoo/INK-FUT-1_sm.jpg)| Pencil ![](http://web.tradekorea.com/product/695/894695_02/Colored%20Pencil-4.jpg)| Paint ![](http://images.freeimages.com/images/premium/large-thumbs/3273/32735948-watercolor-and-paint-brush.jpg)| Wax colours ![](http://www.freeimages.co.uk/galleries/home/playroom/thumbs/colorful_wax_crayons.jpg)|
| Movement of object | Step rotation ![](https://images-na.ssl-images-amazon.com/images/I/51w6kNobNCL._AC_UL160_SR160,160_.jpg)| Uniform rotation ![](https://d177fuk0fo5wn3.cloudfront.net/images/thumbnails/180/170/detailed/2/custon_motor_200w_3000_RPM.jpg?t=1467090857)| Static | |
|Holding object | Rubber grip ![](https://images-na.ssl-images-amazon.com/images/I/61ZFRpOR9KL._AC_UL160_SR160,160_.jpg)| Cushion hold ![](http://planetecouture.com/1540-medium_default/pin-cushion-on-suction-cup.jpg)| Metallic hold ![](https://www.thorlabs.com/images/hotspots/overlay/Lens_Holders_Cylindrical_Standard_HS.png)| Suction hold ![](http://img.banggood.com/thumb/grid/upload/2014/09/SKU143846%20(5).JPG)|
| Movement of drawing tool| Step rotation ![](https://images-na.ssl-images-amazon.com/images/I/51w6kNobNCL._AC_UL160_SR160,160_.jpg)| Uniform rotation ![](https://d177fuk0fo5wn3.cloudfront.net/images/thumbnails/180/170/detailed/2/custon_motor_200w_3000_RPM.jpg?t=1467090857)| Static | |


# Concept Designs

## Design model 1:
!![picsart_09-08-01 06 53](https://user-images.githubusercontent.com/42511598/45262005-214ba880-b42b-11e8-9df0-0b175296b9ba.jpg)
* Cushion hold for the cylindrical object
* Cylindrical object moves in uniform rotation and is placed horizontally
* Drawing tool moves in step rotation
* Works on battery as well as electricity
* Drawing tool can be replaced

## Design model 2:
![picsart_09-07-11 24 22](https://user-images.githubusercontent.com/42635556/45249515-216e7a00-b33f-11e8-999d-9b33bdc3e0c9.jpg)
* Rubber grip hold for the cylindrical object
* Cylindrical object moves in uniform rotation and is placed vertically
* Drawing tool moves in up and down sliding motion
* Works on battery as well as electricity
* Drawing tool can be replaced



## Design model 3:
  
![picsart_09-09-12 12 29](https://user-images.githubusercontent.com/42511598/45262035-f6158900-b42b-11e8-9500-2fb54d5d8e3b.jpg)
!
* Suction hold for the cylindrical object
* Cylindrical object moves in uniform rotation and is placed horizontally
* Drawing tool is static
* Pores present on the drawing tool sprays ink/paint on the cylindrical object
* Works on battery as well as electricity
* Drawing tool cannot be replaced

##  Design model 4:
!
![picsart_09-08-01 16 13](https://user-images.githubusercontent.com/42511598/45262081-a1bed900-b42c-11e8-970e-00b37aeea689.jpg)
!

* Metallic hold for the cylindrical object
* Cylindrical object is placed vertically and moves up and down
* Drawing tool moves in sliding motion 
* The whole drawing arm rotates uniformly
* Works on battery/electricity as well as solar energy
* Drawing tool can be replaced
