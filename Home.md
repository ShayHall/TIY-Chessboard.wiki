```
var board = [
  ['R','N','B','Q','K','B','N','R'],
  ['P','P','P','P','P','P','P','P'],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  [' ',' ',' ',' ',' ',' ',' ',' '],
  ['p','p','p','p','p','p','p','p'],
  ['r','n','b','q','k','b','n','r']];

console.log(board.join('\n') + '\n\n');

//Move King's Pawn forward 2

board[4][4] = board[6][4];
board[6][4] = ' ';
console.log(board.join('\n'));
```

Here is the output:

``` 
R,N,B,Q,K,B,N,R
P,P,P,P,P,P,P,P
 , , , , , , , 
 , , , , , , , 
 , , , , , , , 
 , , , , , , , 
p,p,p,p,p,p,p,p
r,n,b,q,k,b,n,r

R,N,B,Q,K,B,N,R
P,P,P,P,P,P,P,P
 , , , , , , , 
 , , , , , , , 
 , , , ,p, , , 
 , , , , , , , 
p,p,p,p, ,p,p,p
r,n,b,q,k,b,n,r
```


How is that example a Model of a chessboard?
In array `board` there are eight items that are each an array.  Each array has eight items that are all string values with 1 character, either a space or a letter that represents the pieces of the board.  This creates a virtual 8X8 grid.  The pieces are distinguished by first initial with black's pieces lowercase.
Moves are recorded by assigning a new value to the index positions of the arrays. When a piece is captured the piece that moves to that position is assigned that index and the other piece is not assigned a new position.

