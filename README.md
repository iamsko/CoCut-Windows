# CoCut

![CoCut · Two editors. One timeline.](images/cocut.svg)

CoCut lets you edit video with someone else in real time. Trim a scene while your collaborator adjusts the music. You both see the changes as they happen, and **Undo** only reverses your own edits.

<p align="center">
  <a href="https://github.com/iamsko/CoCut-Windows/releases/latest/download/CoCut.exe"><img src="images/download.svg" width="290" alt="Download CoCut for Windows"></a><br>
  <sub>Windows x64 &nbsp; · &nbsp; Single EXE &nbsp; · &nbsp; <a href="https://github.com/iamsko/CoCut-Windows/releases/latest">Release notes</a></sub>
</p>

## Your first edit

Select **Learn → Open demo** to practice on a finished timeline, or drop a video onto Home. In **Focus**, move the playhead to the cut you want and click **Split**. Press **Space** to watch the result. **Undo** takes you back one step.

Choose **Find tools** and type what you want to do. Try *subtitles* for captions, *speed* to stretch a clip, or *voiceover* to create narration. You can switch back to **Editing** or your custom layout from the workspace picker.

![The Focus workspace with media at left, preview at right, and the timeline below](images/focus.png)

- **Cut the scene.** Arrange clips across tracks, trim the pauses, and preview the sequence.
- **Shape the sound.** Balance dialogue, music, and effects while you watch the edit.
- **Finish the picture.** Match colors between shots, add titles and captions, then export your video.

<details>
<summary>Find a project or try the demo</summary>

**Projects** lets you search by name or folder. Pin a project to keep it handy after a restart. **Learn** has four short guides and a practice timeline.

![Learn with a demo timeline and quick guides](images/home.png)

Start with **Smooth (1/8)** below the preview. Pause the video to see fine detail. You can choose a sharper setting in the same menu. Export quality stays the same.

</details>

## Edit together

Both editors need **the same version of CoCut**. Save **CoCut.exe** in a folder you can write to and open it. No installer is needed.

1. **Host** — Save the project. Click **Share**, choose **can edit** or **can only watch**, and select **Remember this project on this PC**. Click **Create & copy link** and send the link privately.
2. **Guest** — Save your work. Click **Share → Receive**, paste the full invite, select **Remember this invite on this PC**, and click **Join project**.
3. **Finish for the day** — Save your edits. The host can select **Pause sharing** and close CoCut.

### Pick up where you left off

The host opens the same saved project, chooses who can edit, then clicks **Share → Resume sharing**. The guest chooses **Share → Receive → Reconnect**. Keep both computers online during the session.

Anyone with the link can join while the project is being shared. Choose **Stop & revoke link** to retire it permanently.

## Connect an AI agent

Open a project and choose **Agents** in the top toolbar. Enable **Let AI agents use this window** only for trusted agents, then select **OK**. Reopen **Agents** and choose **Copy read-only config** to inspect a project or **Copy editor config** to allow changes. Add the entry to your agent's MCP settings and reconnect.

For manual setup, choose **stdio** and use the full path to **CoCut.exe** as the command. Enter **mcp** as the first argument. Add **--read-only** as a separate argument to limit this connection to inspection. Ask the agent to run **project_inspect** and confirm the project name before making edits.

If the agent runs elsewhere, it needs an authorized way to run that command on the editor PC under the same Windows account. For an existing SSH connection, choose **ssh** as the command and pass **-T**, your configured host, the remote CoCut path, **mcp** and **--read-only** as separate arguments. Keep the control port private. It doesn't accept HTTP requests.

## Stay up to date

CoCut checks at launch and hourly. Select **Updates** at the bottom left of Home. You can also use **Help → About CoCut → Check for updates**. Save and close your project, finish any exports and disconnect agents using the same executable before restarting.

[Report an issue](https://github.com/iamsko/CoCut-Windows/issues/new) · [All releases](https://github.com/iamsko/CoCut-Windows/releases)
