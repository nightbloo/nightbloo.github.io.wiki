# Custom CSS
As part of Dub X you can link to css to change how dubtrack looks. Most people don't want to deal with css to pull it off so we took the time to make it easy!

`https://nb3x.nl/chooser.php`

For the nightblue3 dubtrack room we made a custom css style that we feel you will enjoy.

If you only use the base css that you get from `https://nb3x.nl/chooser.php` then you should end up with something that looks like this.
![What the base css looks like](http://i.imgur.com/3oQ69d4.jpg)
We have the chat split ever so slightly, we think you will like it.

### How Too
You will need Dub X or another extension that will allow you to set custom css.
To do so with Dub X all you need to do is open the Dub X settings, click on Custom CSS, then enter the url of the css you want to use.
![How too set Custom CSS](http://i.imgur.com/5ppx838.gif)

If you need help with understanding how to add each part of settings take a look at this [wikipedia page](https://en.wikipedia.org/wiki/Query_string).

### Settings
Now we want people to pick how they want it to look so currently we have a few things you can do.
You can set the chat to be to the left or the right, the video to the left, right, or in the middle.
You can also say how big you want the video to appear.

Here is a look at what I like to use.
![What I like ](http://i.imgur.com/1DrIeaq.jpg)
`https://nb3x.nl/chooser.php?video=middle&chat=right&vidwidth=40vw&vidheight=40vh`

With the chooser.php there are a few things you can do with it at this time.

#### Chat Location
You can add to the url `chat=LOCATION`. There can be two locations Left and Right.

`chat=left`
![Chat Left](http://i.imgur.com/qSVsgEI.jpg)
`chat=right`
![Chat Right](http://i.imgur.com/kQp3BvK.jpg)

#### Video Location
You can add to the url `video=LOCATION`. There can be three locations Left, Right, Center.

`video=left`
![Video Left](http://i.imgur.com/F2WETGT.jpg)
`video=right`
![Video Right](http://i.imgur.com/iacmCbD.jpg)
`video=center`
![Video Center](http://i.imgur.com/ZS1gUNa.jpg)

#### Video Size
You can add to the url `vidwidth=SIZE` and `vidheight=SIZE` you can enter any [css size units](http://www.w3schools.com/cssref/css_units.asp).

You can end up with some thing looking like this.
![What a cool thing you can do with sizes](http://i.imgur.com/NlfDHUQ.jpg)
`https://nb3x.nl/chooser.php?chat=left&video=right&vidwidth=60vw&vidheight=60vh` is the code to pull that off.