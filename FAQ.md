
## Registration
### I lost my license code -- How do I get it back?
We're currently in the process of transferring user info from LogHound. We'll have more info about this soon. Thanks for your patience. 


## General Questions

### How do I register FAQMaker

1. Click the *i* button to open the RapidWeaver Inspector. 
2. Click the *gear* tab (the tab on the top right of the info sidebar -- hexagon icon).
3. Select the Registration tab (selected by default).
4. Enter your registration code in the field.


### What are FAQs?
a FAQ is an abbreviation for Frequently Asked Questions

> See Also: [Wikipedia: FAQ](http://en.wikipedia.org/wiki/FAQ)

### What is FAQMaker?
FAQMaker is a plugin that allows you to easily create FAQs.

### What are Long & Short Questions?
FAQMaker has the concept of 'short' and 'long' questions. The "Short" question always appears at the top while the "Long" question appears near the answer. If you don't specify a "Long" question FAQMaker will assume the "Short" Question.


### What are the limitations of the "Free" version
The free version only let's you save 4 FAQ entries. Otherwise it's identical to a registered version. 


### I changed my page type to PHP and now preview is funny
FAQMaker works fine with a PHP file extension with one exception. During preview if you put answers on subpages and then click on the questions you will see HTML raw code. This is due to how RapidWeaver® renders handles preview. If you actually go and publish the FAQ to your website you'll see that it works fine. 
 
## Themes
### What are Themes?
Themes are simply CSS files that determine how the FAQ looks.  
 
### How do I include graphics or images with my theme?
If you want to include a graphic or image (say as a background or bullet) simply put the file in the same folder as the theme (~Library/Application Support/RapidWeaver/FAQMaker) and in the theme file reference it with the *file* special syntax. `file:`

Usually you want to put this in a comment so an example might be:


```
/*
file: mybackground.png
*/

body {
background: url(mybackground.png);
}
```


FAQMaker will find the file and include it in as a file to uplaod

 
 
### Can I add my own themes?
Sure! Themes are simply CSS files so you can use any tool you like to edit them (a text editor or a dedicated CSS editor like Coda or CSS Edit). To add you own themes simply create a file with a "_fm.css" at the end (such as mytheme_fm.css) the "_fm.css" tells FAQMaker that this is a theme file.

Put the files into the ~Library/Application Support/RapidWeaver/FAQMaker directory. restart RapidWeaver and you should see your theme in the list!
 
 
### What is the difference between the 'Web' theme and 'Print/PDF' theme
The 'Layout' theme is how it looks on a web browser. The 'Print/PDF' theme is how it looks in the PDF or printed.  
 
### Hey the theme is broken!
It's certainly possible that a theme is broken but another possibility is the theme doesn't place nice with "Answers" selection.

Take for instance the "Queen" theme -- This one hides the questions on top and only shows the 'body' of the FAQ (e.g. the questions followed by answers). If you use "Answers on Same Page as Questions" then it looks great. If, however, you use "Answers on their Own Page" nothing will show up! This is because the Queen theme only shows the answers but they are on their own page!

![theme screenshot](theme-screenshot.png)

In the event that you do find a theme that you think is broken in all settings of 'Answer' please email support with a link to the the URL that shows the problem along with a brief description.  
 
### I'd like to have the answers in alternating colors, how do I do this?

You can easily have the answers in alternating colors by applying some simple CSS. For instance

```
.FAQ-item .even {

background-color: #CCCCCC; 

}

.FAQ-item .odd {

background-color: #FFFFFF;

}
```

You probably want to adjust the colors to taste but this gives you an idea what is possible.  
 
### How do I change the font-size?
To change the sizes of fonts you add custom CSS to the page using the page inspector. Below are some snippits to get you started (of course you can change more than font size using this method. You should review the custom CSS information here for more details on how to specify various elements in a FAQmaker document.

Changing the 'Short question':

```
#FAQ-header .FAQ-question {
font-size:120%;
}
```

Changing the "Long question":

```
#FAQ-body .FAQ-question {
font-size:120%;
}
```

Changing the "Answer":

```
#FAQ-body .FAQ-answer {
font-size:120%;
}
```
 
 
## General Formatting Hints & Tips
### Is it possible to have questions in two columns?
Using some custom CSS it's possible to create 'two columns' of questions -- There are probably lots of ways to accomplish them but one simple example that should be a good starting point is the following custom CSS


```
                div#FAQ-header ul li.FAQ-odd {
                	min-width: 140px;
                	text-align: left;
                	max-width: 140px;
                	float: right;
                }

                div#FAQ-header ul li.FAQ-even {
                	min-width: 140px;
                	text-align: left;
                	max-width: 140px;
                	float: left;
                }

                div#FAQ-body {
                	clear: both;
                }
```


You'll want to customize this for your own theme but it should provide a reasonable starting point.

 
 
 
### What is *Back to Top*
*Back to Top* is text that appears near the answers that lets the user navigate easily back to the top level FAQ  
 
### How do I put it on its own line?
Insert the HTML directly. For Instance:

```
<br />  
```
 
 
## JS Kit

### What is JS-Kit
JS Kit is a free service that provides ratings and comments. FAQMaker has built in integration with JS Kit that allows you to easily add ratings or comments to your FAQ items.

> Note: JS Kit is not associated with Loghound in any way. Loghound software cannot guarantee the availability or pricing of JS Kit.  
 
### How do I manage the JS-Kit to deal with comment spam?
Go to the js-kit settings page to control settings
 
 
### How come the ratings & comments don't show up in preview?
JS-kit requires that the page be published before it will work.  
 
## New & Updated items

### What do 'New & Updated' items mean?
FAQMaker can automatically 'tag' your FAQ entires with either text or graphical elements. You can choose to add the element either before or after the question and you can determine how long it should stay.

![new items screenshot](new-items-screenshot.png)
  
 
### What is the difference between "Text" and "Graphic" Tags
Text Tags are just that, you can add styled (For instance red) text. Graphic Tags are graphical elements that are converted to either PNG, GIF or JPG and uploaded.  
 
### FAQMaker includes a number of choices for Output Format including JPG, GIF & PNG. Which one should I pick?
The choice of format in most cases is arbitrary. PNG Is overall the best choice but some browsers (cough cough IE cough ) don't support it well. GIF is well supported in all browsers but has limited colors and may look a little funny. JPG doesn't have the color artifacts but does have compression elements.

 
 
### I want to force an tag to (appear or not)
The tags appear or not depending on the created & modified dates compared with 'today'. If you would like to force a particular entry to have or not have a tag you can manually adjust the dates in the tableview

	 
 
### The graphical elements are positioned funny!
Adjust the graphics "Height" & "Offset" to get it to look correct
 
 
## Tool Tips
### How do I change the size of my tool tips?
The tool tips have a class name of 'tool-text' -- You can alter the look & feel, size, etc. with the following css code (this example makes the text larger but you can add whatever CSS you would like)

```
div.tool-text {
font-size: 150%;
}
```
 
 
## RSS Feeds
### What is RSS
RSS Stands for Really Simple Syndication. It's a XML file that many programs (including Safari) can read. Many folks use RSS feeds to organize multiple web sites they want to monitor.  
 
### What is the difference between 'by added' and 'By modified'
There are two differnt feeds available in FAQMaker.

The 'by added' feeds always puts the most recently added entries at the top.

The 'by modified' feed always puts the most recently modified feed.

It's really your choice if you wish to enable either one or both on your site. If your customers just want to see what's new then the 'by added' is probably most appropriate. If, however, you want to make sure you customers are aware of any changes the 'by modified' may work better.  
 
### What version of RSS does FAQMaker include?
FAQMaker uses the 'Atom' protocol. Almost all clients understand it but occasionally a very old tool will not.  
 
I'd like to have the RSS feeds go through FeedBurner to track them more carefully, how do I do it?
FAQMaker always stores the feeds.  The option in the GUI just controls if it's displayed or not.  To use FeedBurner you will need to give FeedBurner the URL to the feed and then create your own sidebar that points to the feedburner version  
 
## PDF Generation
### What is PDF?
PDF Stands for Portable Document Format. it was designed by Adobe as a standard way to share documents and preserve the formatting in a platform and operating system indepent manner. PDF Documents look the same on Mac, Windows, Linux, iPhone, etc.
 
 
Why should I include a PDF version?
A PDF version provides a nice way for your customer to keep an offline copy or print a copy for later use. For WIndows and Linux users they usually can't easily generate PDF files so it's convenient to provide it on the web site.

 
 
### The PDF doesn't look correct
The PDF will be styled depending on your setting of 'Print/PDF Theme'. You can create a custom theme to give it any look you want.  
 
### Why are the graphics in the PDF so fuzzy?
The Graphics are the same resolution as the screen version.  When printed on a printer they will appear fuzzy.  
 
### The pictures in the PDF look fuzzy
Any images in the PDF are printed at the same resolution as the they are on the screen. They will often look 'fuzzy' when printed out on paper.  
 
### My Background Images aren't showing up in the PDF
Background Images do not appear in the PDF.  
 
## Lightbox
### What is "Lightbox'
"Lightbox" is an effect where (normally) a picture expands to full size on top of the existing content. It's easier to see than explain, the picture below is lightboxed.

	 
 
### How does FAQMaker use Lightbox?
FAQMaker uses a version of LightBox called Smoothbox which allows you to load external web page. This lets the 'answers' appear above the questions without forcing the viewer to break focus.

 
 
### What is the 'Lightbox style'
There are three ways to have the answer appear in the lightbox.

 - Use Page Style: This makes the answer appear in a normal RW page style including menus, etc. The downside of this is that it will contain a lot of uncessary elements
 - Use page Style but Try to Simplify: This is similar to "Use Page Style" above but FAQMaker will try to simplify the layout. It's really theme dependent -- Some themes simplify nicely while others don't.
 - "Custom CSS" applies the theme CSS and also allows you to add some additional 'custom' CSS. In general this probably provides the best results.



 
 
### How do I remove the rounded corners on the 'lightbox'?
The following custom CSS added to your page should remove the rounded corners of the lightbox


```
#TB_window {
-moz-border-radius: 0px!important;
-webkit-border-radius: 0px!important;
}
```
