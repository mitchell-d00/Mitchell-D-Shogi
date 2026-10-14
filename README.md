<p align="center"><img src="logo.svg" width="96" alt="Mitchell D Shogi logo"></p>

# Mitchell D Shogi 将棋

A complete game of shogi (Japanese chess) in a single HTML file. Every piece
shows its kanji with the English name underneath, so you can learn to read the
real pieces while you play. Play the computer at 35 levels from beginner to
title holder, play a friend on the same screen, or watch two computers play
each other. A 38-lesson tutorial takes you from how the pieces move to castles,
tsume problems and endgame races.

It is free, with no ads, purchases or sign-up, and because it is one HTML file
it also runs offline once saved.

## Play

Open `index.html` in any browser. There is nothing to install or build.

To put it online, turn on GitHub Pages for this repository (Settings → Pages →
deploy from the `main` branch, root folder). The game will be served at
`https://<your-username>.github.io/<repo-name>/`.

Settings, setup choices and tutorial progress are saved in the browser.

## What is in it

- **Full rules.** Drops from the piece stand (komadai), the promotion zone with
  promote-or-keep choice, forced promotion, two pawns on a file (nifu), pieces
  that could never move again, no pawn-drop mate (uchifuzume), check,
  checkmate, and loss when you have no legal move.
- **Japanese and English pieces.** Choose kanji with English names, single
  kanji, traditional two-kanji pieces (飛車, 角行…), or English. The
  opponent's pieces are upside down like real koma, or upright if you prefer.
  Promoted pieces are written in red. A piece guide shows every piece, its
  Japanese name and reading, and a movement diagram.
- **35 computer levels in 7 tiers.**

  | Tier | Levels | How it plays |
  | --- | --- | --- |
  | Beginner | 1–5 | Random moves, then one or two moves ahead with many mistakes |
  | Novice | 6–10 | Builds a simple castle, sees simple threats, starts using openings |
  | Club | 11–15 | Full king-safety judgement, three to four moves deep, few mistakes |
  | Amateur dan | 16–20 | No deliberate mistakes from level 17; pruned deeper search from level 19 |
  | Expert | 21–25 | 1.3 to 2.7 seconds a move |
  | Master | 26–30 | 3 to 6 seconds a move |
  | Title holder | 31–35 | 7.5 to 16 seconds a move; level 35 is the strongest |

- **Three modes.** You vs computer (as Sente, Gote or random), two players on
  one device, and computer vs computer with separate levels, a speed setting
  and pause.
- **Shogi clocks.** Byoyomi (10, 30 or 60 seconds a move), main time plus
  byoyomi (3 min + 10 s up to 60 min + 1 min), increment (3+2, 5+5, 10+10,
  15+10), sudden death, or a custom control with separate minutes for each side
  and a bonus as byoyomi, increment or delay. Beeps count down your last five
  seconds of byoyomi. The computer manages its own clock.
- **Official rules mode (Japan Shogi Association).**
  - Touch-move: once you pick up a piece that can move, or a piece from your
    hand, you must play it.
  - No take backs (matta), hints, evaluation bar or draw offers.
  - Fourfold repetition (sennichite) is a draw, but a player who gave check on
    every move of the repetition loses.
  - Running out of time always loses.
  - Entering king: a king in the enemy camp with ten other pieces there can
    declare a win under the 27-point rule (28 points for Sente).

  Casual mode keeps take backs, hints and draw offers.
- **Tutorial.** 38 lessons: the board and each piece; promotion, captured
  pieces and drops; nifu, pawn-drop mate, repetition and the entering king;
  opening moves and the Yagura, Mino and Anaguma castles; forks, the lance
  skewer and mating patterns; a three-move tsume, a brinkmate and breaking a
  Mino castle against the computer. The final exam is beating level 16 from
  the start.
- **Notation.** Western (P-7f) and Japanese (▲７六歩) move lists, or both;
  board coordinates in letters, kanji or both.
- **Your colours.** Light, dark or automatic theme. 8 board woods and 6 piece
  colour sets, plus colour pickers for any custom colours.
- **Tools.** Take back, hint arrow, flip board, draw offers, resign, step
  through earlier moves, an evaluation bar, and copy the game as a KIF record
  or the position as SFEN.

## Controls

Click a piece and then a square, or drag the piece. To drop, click a piece on
your stand and then a square, or drag it onto the board. Dots show legal moves.
When a move can promote, choose Promote or Keep.

| Action | Key |
| --- | --- |
| Step back or forward through moves | ← → |
| Cancel a selection or close a window | Escape |

## How the computer thinks

The engine is written from scratch in JavaScript and runs in a background
worker, so the page stays responsive while it thinks.

- **Rules engine:** a padded 11 × 13 mailbox board with incremental Zobrist
  hashing. Move generation matches the published perft counts from the
  starting position (30, 900, 25,470, 719,731) and the 593-move maximum
  position.
- **Search:** alpha-beta with iterative deepening and aspiration windows,
  principal variation search, a 2-million-entry transposition table,
  quiescence search over captures and promotions, null-move pruning, reverse
  futility pruning, razoring, futility and late-move pruning, logarithmic
  late-move reductions, check extensions, internal iterative deepening, killer
  moves, counter-moves and history heuristics. Repetitions reached by giving
  check are scored as losses for the checker, as the rules require.
- **Evaluation:** material with separate values for pieces in hand, piece
  placement measured by distance to each king (golds and silvers near their
  own king, attackers near the enemy king), king position by castle squares,
  king danger from nearby attackers, open squares and the opponent's pieces in
  hand, and mobility for rooks, bishops, dragons and horses.
- **Openings:** a book of standard lines including Yagura, Double Wing Attack,
  Bishop Exchange, Side Pawn Capture, Fourth File, Third File and Central
  Rook, and Ishida-style Ranging Rook.
- **Levels:** lower levels search shallower, consider fewer drops, and choose
  moves with controlled noise and occasional deliberate mistakes; higher
  levels use the full search with more thinking time.

In self-play testing (six games per pair, alternating Sente and Gote), each
tier beat the tier below: level 5 beat level 1 6–0, level 10 beat level 5 6–0,
level 15 beat level 10 4–2, and level 20 beat level 15 6–0. Above level 20 the
levels add thinking time; level 25 against level 20, with level 25 limited to
2.5 seconds a move, finished 2–3 with one draw, so the gain there is smaller.

## Files

- `index.html`: the whole game: markup, styles, engine, lessons and interface
- `logo.svg`: repository logo and page icon
- `LICENSE`: MIT licence

## License

MIT. See `LICENSE`.
