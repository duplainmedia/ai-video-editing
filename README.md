# AI Video Editing

**Give your editing agent a creative brief and a way to work through the footage.** Start with a sports spot, a testimonial, an event recap, or a product promo.

[Open the editing prompt](editing-prompts/sports-promo.md) · [Copy the brief](templates/creative-brief.md) · [See a 30-second example](examples/open-gym.md)

## Start with one message

Copy this into an agent that can read GitHub. Replace the last two lines with your project.

```text
Read https://github.com/duplainmedia/ai-video-editing/blob/main/AGENTS.md
and follow its sports and promo workflow. Tell me which files and editing
tools you can access. Ask any essential questions together, then proceed.

Make a 30-second vertical promo that gets first-time players to try open gym.
My footage and logo are in the Open Gym folder in the current workspace.
```

**Working in a chat without GitHub access?** Paste the [full prompt](editing-prompts/sports-promo.md) and describe your project. If your editor can't access video, give it a transcript or shot log to build a paper edit.

Reading this repo gives an agent instructions. Rendering a video also requires access to your media and compatible editing tools. Keep footage, client briefs, and exports in a separate private workspace.

## Pick the starting point that fits your footage

| What you have | What to ask for |
| --- | --- |
| Interviews and game footage | “Build the story from the voices first. Show the play that backs up each claim.” |
| One great play and a crowd reaction | “Let us see the setup, the decision, and the result. Save the replay for the detail we missed.” |
| A product demo | “Show the problem, the adjustment, and the visible result in 15 seconds.” |
| Mostly candid moments | “Find a gesture or sound that ties the day together. Bring it back at the end.” |

All four approaches use the same [sports and promo workflow](editing-prompts/sports-promo.md). The [example](examples/open-gym.md) shows how two possible hooks lead to different edits.

## Before you post

Ask for the [delivery checklist](templates/handoff.md) with the edit. Check the actual export, confirm music and media rights, and review any items the agent couldn't verify.

## Help shape the next workflow

[Request an edit type or share feedback](https://github.com/duplainmedia/ai-video-editing/issues/new). Include your editing software, the kind of footage you have, and where the workflow got stuck. Keep client details private.

[Duplain Media](https://github.com/duplainmedia) · [MIT license](LICENSE)
