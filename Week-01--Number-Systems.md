## Number Systems
![Table representing binary, hex, and decimal, numbers](https://miro.medium.com/max/1400/1*8j6O7L1gWQOqHyTUIEcEIA.png)

There are multiple number systems used throughout the world today, the most notable is decimal, which is also known as Base 10 and it represent numbers using 10 digits. Binary (Base10) is also well known and uses two digits- 1 and 2- to represent any number. When building a number system using decimals there are three simple rules
* add 1 to the left number and make the right number 0
* continue to count upward and when you reach the last number once again, increase the last digit on the left by 1
* when all numbers have been used on the left and the right make both numbers zero and once again add a 1 to the left 

that is how 19 becomes 20 and how 29 becomes 30. 

When it comes to reading numbers the right number stands for what it is and the left number is how many times the right number is. Binary is only two numbers but do to positional notation the order the numbers are arranged change the meaning of the number, you can apply binary the same way you do decimal, and hexadecimal as well.

## Hexadecimal Notation
_Hexadecimal_ uses numbers 1-9 and and letters A-F, a single digit in hex can be represented by 4 binary digits. Once you get to 10 you start using the characters from the alphabet, so 10 would be A and 11 would be B so on and so on. Characters in hex do not matter if some of capitalized they mean the same thing. To convert hex to  to binary just change every hex character to its binary counter part. Similarly, to convert binary to hex split them into multiple groups of 4 and convert it from there.


## Signed and Unsigned Numbers???
### The whole page

Signed numbers can be negative and positive while unsigned numbers can only be positive and cannot be negative. _Computer word_ is a component of data with a specific length that a cpu can process at once. They go on a scale from least significant(the right side) to the most significant (the left side). With unsigned encoding every number has its own unique representation. With two's complement encoding (most used to represent signed integers) the most important bit is negative. In turn, all negative numbers will have 1 in the most important bit. In order to convert a number with w-bits with more than it you would add 0's to the left, fill any extra bits with 0's. Sign extensions can be used to convert two's complements to a word. 
![](https://miro.medium.com/max/875/1*3K3tmUWwebLAvVEP-HuocA.png)