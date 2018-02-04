Name Class:  

Person.cs, lines: 155-224

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/Name%20Class.PNG" width="1000">  <br />

The name class contains the first and last name as well as a simple method that will verify that each name entered contains only characters (picture below). The GetHashCode() was overwritten to allow for an equality check.

<img src="https://raw.githubusercontent.com/RussellGoddard/WPF-Name_Address_Registration/master/Pictures/Name_Verify.PNG" width="1000"> <br />


PersonalAddress Class:  

Person.cs, lines: 226-413

<img src="https://github.com/RussellGoddard/WPF-Name_Address_Registration/blob/master/Pictures/PersonalAddress%20Class.PNG" width="1000"><br />

The PersonalAddress class is very similar to the Name class, it contains a subset of information of a person. The StateIndex is used to show the proper selection in the text_State combobox when a person is selected. One thing that should be noted is that all the information in this class is optional so there is no guarantee that it is there. This is demonstrated in the AddressFull property. The AddressFull property simply returns address and if there is anything in address2 it appends it with a space in between ("address" "address2").

<img src="https://raw.githubusercontent.com/RussellGoddard/WPF-Name_Address_Registration/master/Pictures/PersonalAddress_AddressFull.PNG" width="1000"><br />

The ZipFormat() method returns a zip code depending on if the user entered a five digit zip code or a nine digit zip code.  

<img src="https://raw.githubusercontent.com/RussellGoddard/WPF-Name_Address_Registration/master/Pictures/PersonalAddress_ZipFormat.PNG" width="1000"><br />

To verify that a zip code is entered properly I have to account for the various ways a user could possibly enter a valid zip code (USA only). The methods would be a five digit (#####), a nine digit: (#########) or a ten digit (#####-####), (##### ####). First the zip code must go through a regex test, the regex string was modified from the stack overflow link beside it, I changed it so that the hyphen was optional. If it passes the regex test, great easy the zip code can be saved.

If the entered zip code fails the regex test, then it must be tested to see how it fails and provide the feedback to the user. This is done through a switch statement based on the entered zip's length. If the length is 5, 9, or 10 it is then checked to see if every character is a digit. On case 10 one extra step must be added to remove the expected hyphen or space in the middle. 

If a non digit character is encountered then the numeric error is added, if the length is wrong then the length error is added. Only one error message will be added even if it fails on both accounts.

<img src="https://raw.githubusercontent.com/RussellGoddard/WPF-Name_Address_Registration/master/Pictures/PersonalAddress_verifyZip1.PNG" width="1000"><br />

<img src="https://raw.githubusercontent.com/RussellGoddard/WPF-Name_Address_Registration/master/Pictures/PersonalAddress_verifyZip2.PNG" width="1000"><br />
