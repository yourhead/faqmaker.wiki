Creating custom themes is fairly easy in FAQMaker if you understand CSS. They are really just CSS files with a little bit of extra support for uploading additional support files. 

Here is the CSS structure of a FAQMaker page.


![css diagram](css-diagram.png)


### Optional Components

For the optional sidebar elements CSS is very straitforward with the xml files for the RSS feeds having 3 classes

 - ‘faq-rss-link’
 - ‘blog-rss-link’
 - ‘faq-rss-link-updated’ or ‘faq-rss-link-created’ (as appropriate)

The ‘PDF’ link has a class of ‘faq-pdf-link’

For the optional JS-Kit components (ratings & comments) the entire thing is wrapped with a class of ‘js-kit’ while the comments are wrapped with a class of ‘js-kit-comments’ and the ratings are wrapped with a class of ‘js-kit-ratings’




The basic FAQMaker structure is one of two ways depending on where you tell it to store the answers.



If you select "Answers on Same Page as Questions" then it lays it out exactly as is shown above -- First the a short version of the question then the long version of the questions followed immedietly by the answer


```
Question 1
Question 2
...
Long Question 1
Answer 1

Long Question 2
Answer 2
...
```


If you select any other answer location then FAQMaker will put the questions on the first page and the questions/answers on subpages.

Main Page (without #faq-header) 

```
Question 1
Question 2
...
```



Subpages (without #faq-body) -- There are multiple subpages

```
Long Question 1
Answer 1
...
```


You can use any of the themes built into FAQMaker as a starting point for making a custom theme. To enable a custom theme in FAQMaker just give it a name that ends in "_fm.css" and put the file in ~/Library/Application Support/RapidWeaver/FAQMaker (if the FAQMaker folder doesn't exist then create it)

Let's examine the 'default' theme line by line as a tutorial


```
/*
Default theme for FAQMaker

file: pdf.png

*/
```


This first section is a comment. There is also a 'file' directive -- FAQMaker will see this and look for a file called 'pdf.png' and upload it with the CSS File if you use this theme (in this case pdf.png is a small graphical image that goes next to the PDF


```
.faq-pdf-link {
margin-left: -10px;
padding-left: 25px;
background-position: left;
background-repeat: no-repeat;
background-image: url(pdf.png);
}


.faq-item-header {
padding-bottom: .5em;
padding-top: .5em;
height: 1em;
font-size: medium;
list-style-type: none;
}
#faq-header .faq-question {
margin-left: 5em;
}

#faq-header .faq-question a {
text-decoration: none;
}
```


This next section defines that the 'pdf' link should have the small graphical icon next to it. Headers should have no list styles and have some extra padding. The quesetions should have a 5 em margin and not to decorate (underline) links




```
.faq-item {
list-style-type: none;
}

.faq-item .faq-question {
border-left-width: 0px;
border-bottom-width: 0px;
border-right-width: 0px;
border-top-width: 0px;
border-style: none;
}
#faq-body .faq-question {
padding-top: .5em;
margin-top: 1em;
list-style-type: none;
font-weight: bold;
}



#faq-body .faq-answer {
padding-top: .5em;
padding-bottom: .5em;
border-bottom-style: solid;
border-bottom-width: 1px;
}

.faq-answer {
padding-top: 0px;
margin-top: 0px;
}

.faq-item .faq-item-header {
margin-top: 1em;
}
```



This next section defines how the answers should look. They shouldn't have a list appearance and answers should have a 'bottom bar' underneath them (a separator)



```
.js-kit {
margin-top: 2em;
}
```




Finally if there if comments or ratings are enabled give them a little spacing from the answer.


```
*:target {
border: 2px solid red;
-moz-border-radius: 5px;
-webkit-border-radius: 5px;     
}
```


This last one is interesting. Basically it will draw a solid red border around the active 'target'. This is what provides a highlite function when you click on a question link. Note that in this example (and most of the supplied themes) I use rounded corners for FIrefox & Safari using the not-strict border radius. This looks nice (in my opinion) and degrades well in IE.


That's it! Go forward and create a custom theme, if you have one you'd like to share send it to me (via support) and perhaps I'll include it in future versions of FAQMaker!

