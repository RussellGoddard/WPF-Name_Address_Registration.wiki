MainWindow.xaml.cs, lines: 377-462

newPerson just creates with a new Person object and checks if first and last name aren't empty (validation of names are done in the Name class), and then calls pushPerson passing newPerson.

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/newPerson.PNG" width="1000">  

First a note, most of the variables have to go through some validation and if they fail a message is input into errorMessage. 

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/pushPerson1.PNG" width="1000">

If the Person object does not contain an error:
First it checks to see if there is an ID num selected (this should only happen if you are updating info)
If it finds an ID num it then updates the matching record.

Else it will assign a new ID num and add it to the ObservableCollection

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/pushPerson2.PNG" width="1000">