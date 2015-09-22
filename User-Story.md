### EPIC _[Josh Waitzkin](http://www.imdb.com/title/tt0108065/) can study a brilliant game of chess so that he can learn to play chess better._

#### Bobby Fischer can move forward one move in the game so that Bobby can see how strategy advances.

  - Use the board array to create a board with the pieces in place for the beginning of the game.
  - Use CSS to create a 8X8 grid.
  - Use CSS to create icons of each piece.
  - Create a function to advance pieces to each step.
  - Create a clickable button (keyboard trigger?)
  - Create addEventListener to button to trigger the function to make next move.

_1. d4 Nf6_  
1a. 
```
board[4][3] = board[6][3];
board[6][3] = ' ';
console.log(board.join('\n'));
```
1b.
```
board[2][5] = board[0][6];
board[0][6] = ' ';
console.log(board.join('\n'));
```

_2. c4 e6_  
2a. 
```
board[4][2] = board[6][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[2][4] = board[1][4];
board[1][4] = ' ';
console.log(board.join('\n'));
```

_3. g3 d5_  
3a. 
```
board[5][6] = board[6][6];
board[6][6] = ' ';
console.log(board.join('\n'));
```
3b.
```
board[3][3] = board[1][3];
board[1][3] = ' ';
console.log(board.join('\n'));  
```

_4. Bg2 Be7_  
4a. 
```
board[6][6] = board[7][5];
board[7][5] = ' ';
console.log(board.join('\n'));
```

4b.
```
board[1][4] = board[0][5];
board[0][5] = ' ';
console.log(board.join('\n'));
```
## Continue from here.
_5. Nf3 O-O_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_6. O-O dxc4_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_7. Qc2 a6_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_8. Qxc4 b5_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_9. Qc2 Bb7_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_10. Bd2 Be4_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_11. Qc1 Bb7_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_12. Be3 Nd5_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_13. Nc3 Nd7_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_14. Rd1 Rc8_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_15. Nxd5 Bxd5_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_16. Ne1 c6_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_17. Nd3 Qb6  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_18. Qc3 b4 
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_19. Qd2 a5 
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```

_20. Rdc1_  
2a. 
```
board[][2] = board[4][2];
board[6][2] = ' ';
console.log(board.join('\n'));
```
2b.
```
board[1][4] = board[2][4];
board[1][4] = ' ';
console.log(board.join('\n'));  
```


* The next Anatoly Karpov can click another button so that the chess moves will go backward.