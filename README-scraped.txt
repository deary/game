Source scraped from https://me.edgeone.dev/ on 2026-12-05 (UTC).
Files: index.html (hall) + 20 static game pages, all served as plain HTTP 200.
Not included (server-side, cannot be scraped): EdgeOne Edge Functions
  POST /api/move      {board, difficulty}   -> AI move for 五子棋 (gomoku.html)
  POST /api/xiangqi   {board, ...}          -> AI move for 中国象棋 (xiangqi.html)
  POST /api/score     {stageReached, ...}   -> leaderboard/rank for 雷霆战机 (plane.html)
Those must be reimplemented (e.g. alpha-beta minimax, as the page itself advertises).
