# Challenge 3 - Lists (Easy)

Dot is at the airport. They accidentally spilled some coffee on their ticket. Help Dot figure out which seat belongs to them. Luckily for us, the seat arrangements are formatted as a nested list.

Hint - Because we are dealing with nested lists, we need to first choose the row and then the seat. Be careful about the indexing. In Python, rows start with 0. We can also use -1 to get the last element of the list.

Note: Our plane section contains three sections of seats in each row and three seats in each section. Here is what the values in the layout mean:

* e = empty seat
* o = occupied seat
* None = aisle (you can't sit here!)
* Capital letters = window seats 

***
* layout = [
*     ["O","e","e",None, "e","o","e",None, "o","o","E"], # row 1
*     ["O","o","e",None, "e","o","e",None, "e","o","E"], # row 2
*     ["O","o","o",None, "o","o","e",None, "o","e","O"], # row 3
*     ["E","o","e",None, "e","o","e",None, "o","e","E"], # row 4 
*     ["E","e","o",None, "e","e","e",None, "o","o","E"], # row 5
*     ["O","e","e",None, "e","e","e",None, "e","e","E"]  # row 6
* ]

***

Dot has two conditions for their sitting:

* It has to be window seat
* The next seat needs to be empty

***

## What is the correct answer?
1. [4][0]
2. [5][-1]
3. [4][1]
4. [3][-1]
5. [4][-1]

***

***

## Additional Challenge
### Stretch Question
Use python's pop() and insert() list functions to change Dot's seat from E to O.