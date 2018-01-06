MainWindow.xaml.cs, lines: 532-924

Quick note, I created three different methods to save a file (text string, binaryFormatter, xml) and created a way to load the binaryFormatter and xml versions. BinaryFormatter are saved as .stf and XML is .xtf extension.

To switch between what is used, currently you have to go to the buttonClick method (lines: 337-373) then comment and uncomment to change the selection.

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/ButtonRouting.PNG" width="1000">  

All three methods work in the same basic way though. They save a copy of our ObservableCollection<Person> and the "availableIdNum" variable of the IdNumber class.

The availableIdNum simply contains a list of numbers that are currently not used (usually due to deletions), that below the max ID#. Using the picture on the home page of the wiki as an example 3 would be stored because it is currently not used while 0, 1, 2, and 4 are.

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/WriteToXML.PNG" width="1000">

Load Information Here:

Load from XML:
<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/LoadFromXML1.PNG" width="1000">  

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/LoadFromXML2.PNG" width="1000">

Find any duplicated addresses and remove them:  

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/NotDuplicateAddr.PNG" width="1000">

Find the highest ID#:  

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/FindMax1.PNG" width="1000">

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/FindMax2.PNG" width="1000">
