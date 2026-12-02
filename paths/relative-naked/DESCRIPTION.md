# Understanding Relative Paths (Simple Version)

## The Basic Idea

Think of your terminal like **standing in a room** in a building. That room is your **current working directory (cwd)**.

- **Absolute path** = giving full directions from the front door (starts with `/`). Works no matter where you stand.
- **Relative path** = giving directions *from where you're standing right now*. Changes based on your room.

## The Two Rules

1. **Relative path** = any path that **does NOT** start with `/`.
2. It's interpreted **starting from your current directory**.

## The `/tmp/a/b/my_file` Example

Your target file is always at `/tmp/a/b/my_file`. How you write the path depends on where you are:

| If your cwd is... | Relative path is... | Why |
|---|---|---|
| `/` | `tmp/a/b/my_file` | Start from root, walk down |
| `/tmp` | `a/b/my_file` | Start inside tmp |
| `/tmp/a/b/c` | `../my_file` | `..` = go up to parent, then find file |

## Key Insight: `cd` and running a program are separate

```
hacker@dojo:~$ cd /          ← change directory to root
hacker@dojo:/$ bin/echo Hello  ← run program using RELATIVE path (from /)
Hello
```

Since cwd is now `/`, the relative path `bin/echo` means `/bin/echo`.

## Your Task

**Step 1:** Change directory to `/`
```
cd /
```

**Step 2:** Run the challenge program using a **relative** path.

Hint: the relative path starts with **`c`**.

Since you're at `/`, and the program is at `/challenge/run`, the relative path from `/` is just:

```
challenge/run
```

## Full solution
```
cd /
challenge/run
```

That's it! From root, `challenge/run` *is* the relative path to `/challenge/run` — no leading slash needed. 🎉
