# Understanding `~` (Tilde) — Simple Version

## What is `~`?

`~` is **bash shorthand for your home directory**: `/home/hacker`.

When bash sees `~` at the **start of a word** (where a path would go), it expands it to `/home/hacker` before running the command.

```
echo LOOK: ~        →  LOOK: /home/hacker
cd ~                →  goes to /home/hacker
cd ~/asdf           →  goes to /home/hacker/asdf
```

**Key rules:**
- Only the **leading** `~` expands. `~/~` becomes `/home/hacker/~` (the second one stays literal).
- After expansion, you get an **absolute path**.
- `cd` with no argument → goes home.

## Your Task — Three Constraints

The flag gets written to whatever file you pass as an argument. Your argument must be:

1. **An absolute path** ✅
2. **Inside your home directory** (`/home/hacker/...`) ✅
3. **Three characters or fewer *before* expansion** ✅

## The Trick

Constraint 3 is the puzzle. How do you write an absolute path pointing inside `/home/hacker` in **≤ 3 characters**?

Answer: **`~/x`** — that's exactly 3 characters!

- Before expansion: `~/x` (3 chars ✅)
- After expansion: `/home/hacker/x` (absolute ✅, inside home ✅)

## Solution

```
/challenge/run ~/x
```

## Why it works

| Constraint | Check |
|---|---|
| Absolute path | After `~` expands → `/home/hacker/x` ✅ |
| Inside home dir | `/home/hacker/x` is in `/home/hacker` ✅ |
| ≤ 3 chars pre-expansion | `~/x` = 3 characters ✅ |

The flag will be written to `/home/hacker/x`, and you can `cat ~/x` to read it. 🎉
