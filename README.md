# Open city

A city to walk, drive and get into trouble in, one district at a time.

**Nothing to play yet.** The project opens, the checks run and the first tasks are waiting.

**[Download the latest version for Windows](https://github.com/Insert-Fork/open-city/releases/download/latest-build/open-city-windows.zip).** It updates every time a change is accepted. For now it only shows a start screen. Windows may warn you that it doesn't know the app, because we don't sign our builds yet.

[What we're making](VISION.md) explains how the game should feel and look.

## First version

One district you can walk and drive through. In the first version you can:

- walk, run and look around
- get in and out of a car and drive it
- share the streets with traffic and people
- finish one short mission

## Point your agent at it

Paste this into Codex, Claude Code, Cursor or the coding agent you use:

```
Clone https://github.com/Insert-Fork/open-city and read AGENTS.md first. Suggest one or two open tasks from the Core milestone that nobody has taken, with a short plan, and wait for my answer. Then do the one I choose, run tools/check.sh, and help me try it before opening a pull request from my fork.
```

It will follow [AGENTS.md](AGENTS.md). You choose the task, you play the result and you answer for it.

## Work by hand

1. Install [Godot 4.7.2](https://godotengine.org/download/archive/4.7.2-stable/).
2. Fork this repo, clone your fork and open `project.godot`.
3. Choose a task and comment on it.
4. Run `bash tools/check.sh` before you open a pull request.

## Progress

- **[Core](https://github.com/Insert-Fork/open-city/issues?q=is%3Aissue+milestone%3ACore):** what the first version needs. We build all of it, with no vote.
- **[Community](https://github.com/Insert-Fork/open-city/issues?q=is%3Aissue+milestone%3ACommunity+sort%3Areactions-%2B1-desc):** what comes next. Add a 👍 to the ideas you want, and the most voted ones go first.
- **Mac and Linux:** each has its own milestone, for people who want to bring the game there.
- **[Milestones](https://github.com/Insert-Fork/open-city/milestones):** how far along we are.

## Looking for a lead

This game needs someone to decide what goes in, play it often and review what people send. If that's you, [say so here](https://github.com/Insert-Fork/.github/issues/2) and tell us what you'd build first.

Built in Godot. It should reuse the car handling from Formula racing. Neon city RPG can build on its streets and traffic.

Read [how to contribute](https://github.com/Insert-Fork/.github/blob/main/CONTRIBUTING.md) and the [AI policy](https://github.com/Insert-Fork/.github/blob/main/AI_POLICY.md). Code is under the [MIT license](LICENSE), and art and sound under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) unless a file says otherwise.
