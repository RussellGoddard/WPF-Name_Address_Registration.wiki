Person.cs lines 7-153

The Person class is the center of the entire program and contains two other classes the Name class and PersonalAddress class. 

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Person%20Class.PNG" width="1000"><br />

Each Person object will contain:
A unique IdNum (the uniqueness is enforced on creation and whenever a file is loaded)
Name (made a property to allow binding)
PersonalAddress (made a property to allow binding)
PhoneNumber (all non numeric characters removed)
PhoneNumberFormatted (ex: 1 (111) 222-3333 )

There are a number of methods to support those properties, most importantly the VerifyPhone method which checks to made sure that the phone number is the proper length and only contains numeric characters. Regex could have been used for the verification but I thought of using it after I had already coded the current form.  

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Person_VerifyPhone1.PNG" width="1000">  

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Person_VerifyPhone2.PNG" width="1000"><br />

The CompareTo function allows Person to be sorted alphabetically based off of name.LastName.

The ToString() simply returns the first and last name of Person

Print() outputs all the properties in a typical address fashion, note the printed phone number is not formatted. 
ex:
Russell Goddard
123 Example Street
GitHub, NorthPole 12345
1231231234

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Person_ToString%2BCompareTo%2BPrint.PNG" width="1000"><br />

Determining if two Person objects are equal is used when loading a file. On load it will see if any person is exactly the same as one already entered, if it is then that record won't be loaded. Note that if IdNum are equal but nothing else is then the IdNum will be reassigned and this can be seen in the Save and Load File page.

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Person_Equals.PNG" width="1000">