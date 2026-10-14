# Companion tools

VN Shelf can start other programs with a game and close them again when it closes. Typical uses
are a text hooker, an OCR popup dictionary, or an upscaler.

## Setting up
1. **Settings → Companion tools → + Add a tool.**
2. Give it a name and choose its program (`.exe`, `.bat`, `.cmd` or a shortcut).
3. Optionally:
   - **Options:** command-line arguments. `{gameExe}`, `{gameDir}` and `{title}` are replaced with
     the game's program, folder and title.
   - **Start after N seconds:** useful for tools that attach to the game once its window exists.
   - **Close it when the game closes** (on by default). The tool and anything it started are
     closed.
   - **Start with every game:** for tools you always want.
4. **Save.**

Then, on each game's page under **Start with this game**, tick the tools that game should use.

Tools are set **per PC**, because they're installed in different places on each machine.

## Examples
| Tool | Suggested setup |
|---|---|
| LunaHook / LunaTranslator | Start after 5–10 s, then attach to the game from the tool. |
| Textractor | Start after 5 s. Attach to the game process from Textractor. |
| meikipop | Start with every game; leave "close with the game" off if you also use it elsewhere. |
| Magpie | Start after a few seconds, then scale the game window with Magpie's hotkey. |

## Notes
- If a tool fails to start, the game still runs, and a message says which tool failed.
- Tools that you set to keep running (close-with-game off) are left open when the game closes.
