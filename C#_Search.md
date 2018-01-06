MainWindow.xaml.cs, lines: 135-334

A lot of the search function was inspired by https://marlongrech.wordpress.com/2008/11/22/icollectionview-explained/ and I took, studied and then adapted it to my needs.

How the search function works is that it will search for any name that contains the given string and is not case sensitive. Depending on how you input it you can search first, last or both names, and will search as you type. 

The placeholder text I don't think explains it very well, but I was limited on space, but some examples I think illustrate it much better.

Examples:

"ab" will show every record whose first name contains 'ab'
" ab" will show every record whose last name that contains 'ab'
"a b" will show every every record whose first name contains 'a' AND whose last name contains 'b'

Basically it looks for the space, if there isn't one then it only looks for first names. If there is a space then everything after the space is a last name.


Search Event Handlers:

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/SearchEventHandler.PNG" width="1000">

SearchFilter:  

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/SearchFilter1.PNG" width="1000">  
<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/SearchFilter2.PNG" width="1000">

SplitByName:  

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/SearchSplitByName1.PNG" width="1000">  
<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/SearchSplitByName2.PNG" width="1000">