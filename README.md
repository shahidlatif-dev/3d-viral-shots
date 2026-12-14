# 3D Viral Shots

**Shahid Builds with AI · Video 005**

Turn an original idea into a narrated 3D Short in Claude Code. Plan the story, direct a continuous camera, check a few frames and render locally. The download includes the skill, a Three.js starter project, two timed examples, captions and 111 sound effects.

**[Download the skill from Releases](https://github.com/shahidlatif-dev/3d-viral-shots/releases/latest)**

Under **Assets**, choose the ZIP named **Viral 3D Shorts – Claude Code**. The automatic source archives contain this guide only. The skill download is free. Claude Code access and the tools below are separate.

## Install for one project

1. Extract the ZIP and make a new, empty project folder.
2. Copy the entire `skills/viral-3d-shorts` folder into `.claude/skills/` inside your project. Create those directories if needed.
3. Check that `.claude/skills/viral-3d-shorts/SKILL.md` exists. Start a fresh Claude Code session in the project root.
4. Paste this prompt and review the proposed changes before approving them.

~~~text
/viral-3d-shorts Read SETUP.md, check the dependencies and ask before installing anything. Copy the contents of assets/starter into the project root without overwriting files. Run npm install and the milk2 stills test. Show me the three pictures.
~~~

## Test before rendering

The starter needs Node.js 20+ and Chrome for the sample stills. For the full workflow see SETUP.md for FFmpeg, Python 3.10+, NumPy, Pillow, whisper.cpp and the base English model. From the folder containing package.json, run these commands if you prefer to test manually.

~~~sh
npm install
node src/render.mjs --story milk2 --stills 4,20,44
~~~

Look in `build/milk2/stills/` for three JPEGs. The sample includes timing data and needs no recording for this test.

## Try your first story

~~~text
/viral-3d-shorts Why do supermarkets play slow music? Make a vertical Short about a shopper who wants one loaf of bread but ends up with a full cart. Check the facts, then show me the script and camera plan before rendering. Keep her hands on the handle and the groceries in the cart as she crosses the parking lot.
~~~

Use your own idea and voice. Review stills before a full render, then check the finished video in `output/`. The example above is a prompt. The finished tutorial video is separate from the starter.

See NOTICE and assets/starter/sfx/CREDITS.txt in the skill folder for dependency and sound credits.
