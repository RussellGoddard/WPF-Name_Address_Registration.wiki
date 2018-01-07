These are things that I believe are important to point out but did not fit neatly into any other section.

IdNumber Class:
IdNum.cs, lines: 9-16

Used to keep track of all available ID Numbers

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Misc_IdNumber.PNG" width="1000">  

FixedSizeObservableColection Class:  

FixedSizeObservableCollection.cs, lines: 11-29

Used to only show the four most recent error messages

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Misc_FixedSizeObservable.PNG" width="1000">


Global Variables: 

Global.cs, lines: 12-51

Probably not the best idea letting my collection of every person be accessed and updated from everywhere trusting everything. The more I think about this though, I believe the way this would be done in a real environment would be to have this be a SQL database that the application would communicate with so how it is implemented is ok for its scope.

However putting all my stringplaceholders in one easy to find location made updating them very easy and quick.

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Misc_Globals.PNG" width="1000">

Class Extensions:

Extensions.cs, lines: 10-52

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Misc_ClassExtensions.PNG" width="1000">


Delete Record:

MainWindow.xaml.cs, lines: 953-982

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Misc_DeletePerson.PNG" width="1000">

Recall Person:

MainWindow.xaml.cs, lines: 466-514

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Misc_RecallPerson1.PNG" width="1000">  

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Misc_RecallPerson2.PNG" width="1000">  

Reset Form:

MainWindow.xaml.cs, lines: 928-950

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Misc_ResetForm.PNG" width="1000">  

On Load Events:

MainWindow.xaml.cs, lines: 110-133

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Misc_OnLoadEvents.PNG" width="1000">