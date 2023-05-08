We added the get code function as we used this in another application. The other application had similar code to this script (different character ordering) and we then could email them a code to use to verify who they are in the other application by putting in their email address and the code we sent them. Basically its a simple matching. In the other application it would change their email into Base64 like this does and then matched it to the code we sent them.

To use this code or alter this script, just change the first number in the $Char lines starting at line 57.

* The lines read $char1 = $EmailAddress.Substring(2,1) 
* What this means is that it goes to the second character of the string and records 1 character (so it records the second character)
* Each line takes a different character and then the script combines them
* Then it converts the combined characters to a Base 64 version

Example = Someone@somplace.com / The script would take m,S,e,e and n to make mSeen and then convert it to Base 64 or bVNIZW4=