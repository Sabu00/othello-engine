<h1 align="center"><img src="media/title.gif" width="100%" alt="OTHELLO AI, spelled out in letter B's that flip to W's"></h1>

<p align="center"><code>an Othello engine in C</code></p>

<p align="center">
  <img src="media/badges/c.svg" alt="C">
  <img src="media/badges/libraries.svg" alt="Libraries: none">
  <img src="media/badges/platforms.svg" alt="Runs on Windows and Linux">
</p>

<p align="center">
  <a href="#search"><code>[ search ]</code></a>
  <a href="#memory"><code>[ memory ]</code></a>
  <a href="#scoring"><code>[ scoring ]</code></a>
  <a href="#versions"><code>[ versions ]</code></a>
  <a href="#results"><code>[ results ]</code></a>
</p>

<p align="center">
  <img src="media/self-play.gif" width="620" alt="A terminal showing the AI playing a full game against itself on a board of U, B and W letters">
</p>
<p align="center"><b>The AI playing itself.</b> <code>B</code> is black, <code>W</code> is white and <code>U</code> is empty.</p>

This was the final lab for APS105, my C programming course at U of T. The original goal was just to make an AI that could beat the bottom 3 course models to get full marks. Once I had that working, I found it really entertaining and wanted to keep going to try and beat higher and higher models, so that's how the project evolved.

> [!NOTE]
> This was a course project, so the source code is private. I'm happy to walk through it in an interview.

## Search

First, the AI finds every legal move and ranks them by which is most likely to be the best. Corners go first, then edges, then the squares that are worth the most (see [Scoring](#scoring)), and moves that flip more discs get a small bonus.

Then it tries each move in that order, looks at how the opponent could reply, and scores the boards it ends up with. Each move is undone afterwards instead of making a new copy of the board, which saves space and computation.

### Pruning

<p align="center">
  <img src="media/pruning.gif" width="820" alt="A search tree filling in. Once a branch is worse than the best move so far, the rest of it is crossed out.">
</p>
<p align="center"><b>Once a branch is worse than the best move so far, the rest gets skipped.</b></p>

The AI (MAX) tries to maximize the score, and the opponent (MIN) tries to minimize it. The players take turns, so each level of the search tree alternates between MAX and MIN, and each new depth is a new board position.

Alpha-beta pruning keeps track of two numbers along the current path:

- **Alpha:** the best score MAX is already guaranteed. It starts at a very big negative number and updates on MAX's turns.
- **Beta:** the best score MIN is already guaranteed. It starts at a very big positive number and updates on MIN's turns.

Once alpha is bigger than or equal to beta, the rest of that branch gets cut off. One of the players already has a move earlier in the tree that is at least as good for them, so they would never let the game get there.

In the example above, the first move guarantees MAX a 5. In the second move, MIN can already force a 3, so MAX would never pick it and the other replies don't need to be checked.

### Going deeper

It starts by searching one move deep. Once that whole depth is done, it goes two moves deep, then three, and so on until its 1 second is up. Each new depth starts with the best move from the last one, which makes the pruning faster and lets it search deeper.

## Memory

Every new position gets saved in a transposition table. If the same position comes up again, the AI can reuse the saved score instead of working it out again.

To look positions up quickly, each one gets a hash key (this is called Zobrist hashing). Every tile on the board has one random 64-bit number for black and one for white. If a colour is on a tile, its number is XORed into the hash. There is also one number for whose turn it is.

This works because XOR is associative, commutative and self-inverse. Adding or removing a disc is just XORing that tile and colour's number with the hash, so a move only has to update the tiles that changed.

## Scoring

<p align="center">
  <img src="media/squares.png" width="620" alt="The board coloured by how good each square is. Corners are the best and the squares around them are the worst.">
</p>
<p align="center"><b>How good each square is</b></p>

When the search reaches its last move, it scores the board by comparing my discs with the opponent's on:

- **Disc difference:** how many discs each side has
- **Mobility:** how many moves each side can make next
- **Potential mobility:** empty squares next to the other side's discs, which could open up as moves later
- **Square values:** the total of the squares each side holds, from the board above
- **Corners:** how many each side has. They are very valuable because they can never be flipped
- **Stability:** an estimate of how many discs can never be flipped again

The weight of each one changes between the early, mid and end game, and I tuned them with testing. For example, the early game ignores disc difference, and the end game drops mobility and square values to focus on discs, corners and stability.

These were loosely based on Wikipedia's [Computer Othello](https://en.wikipedia.org/wiki/Computer_Othello) page.

## Versions

- **v1:** first version
- **v2:** makes and undoes moves instead of copying the board
- **v3:** starts each depth with the last depth's best move
- **v4:** adds hashing and saved positions
- **v5:** retuned scoring weights
- **Final:** adds bound flags and aspiration windows

The change that helped it search deeper the most was v4. Saving positions let it go multiple depths deeper than v3.

## Results

- Won every game against the course's baseline AI
- Beat all but 2 of the past submissions
- **Final** beat **v1** in 14 out of 20 games, with 1 second per move and random openings

## Takeaways

The hardest part was actually understanding why a change made the AI better or worse. I would add a feature that I thought would improve it, but it would actually just tank its performance, and I wouldn't know why.

For example, in v4 I tried capping the search depth at the number of moves left in the game. It made sense, since there is nothing to search past the end, but the AI seemed to play worse and I couldn't figure out why.

<p align="center"><sub>GIFs and visuals made with the help of Claude.</sub></p>
