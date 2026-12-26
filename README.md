# Chess in the terminal (study copy of Gambit)

Chess in your terminal, alone or against a friend over SSH.

![Chess in the terminal](assets/chess.gif)

This is a study copy of **[Gambit](https://github.com/maaslalani/gambit)** by Maas Lalani, MIT licensed. I copied it to learn how a real terminal app in Go is built. All credit goes to the author.

```bash
go run .          # play on one computer
go run . serve    # start a server, then: ssh localhost -p 53531
```

## What I read it for

| Package | Lesson |
|---|---|
| `game/` | The Bubble Tea loop: model, update, view |
| `server/` | Rooms, players and spectators over SSH |
| `fen/`, `moves/` | Reading a position and listing legal moves |

What I tried afterwards: [YO](https://github.com/YashDhirajOza/YO), a tiny version control tool with Bubble Tea.

---

Copy kept by [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
