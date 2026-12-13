<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/cocut-dark.svg">
    <img alt="CoCut" src="images/cocut.svg" width="214">
  </picture>
</p>

<p align="center">Edit video on your own or work on the same timeline with a friend in real time.</p>

<p align="center">
  <a href="https://github.com/iamsko/CoCut-Windows/releases/latest/download/CoCut.exe"><img src="images/download.svg" alt="Download CoCut for Windows" width="248"></a><br>
  <sub>Windows x64 &nbsp; · &nbsp; No installer &nbsp; · &nbsp; <a href="https://github.com/iamsko/CoCut-Windows/releases/latest">Release notes</a></sub>
</p>

![North Atlantic open in CoCut, with four coastal shots and a music track on the timeline](images/focus.png)

## Make your first cut

Open **CoCut.exe** and drop a video onto the Home screen. To try a finished timeline first, choose **Learn → Open demo**.

Move the playhead to the frame you want and click **Split**. Press **Space** to play through the cut. When you're ready to save a video, choose **Export**.

## Edit with a friend

You can trim a shot while your friend adjusts the music. You both see the changes as they happen. **Undo** reverses only your own edits.

Use the same version of CoCut on both PCs.

1. **Send an invite.** Save the project and open **Share**. Choose **can edit** or **can only watch**, then select **Create & copy link**.
2. **Join the project.** On the other PC, open **Share → Receive**, paste the link and select **Join project**.

![The Share window in CoCut, showing the choice between editing and watching](images/sharing.png)

Keep the link private. Anyone with it can join while you're sharing. **Stop & revoke link** retires it permanently.

## Quick answers

<details>
<summary><strong>Can we reconnect without a new link?</strong></summary>

Yes. When you first connect, the host selects **Remember this project on this PC** and the guest selects **Remember this invite on this PC**. At the end of the session, save your work and choose **Pause sharing**.

Next time, the host opens the saved project and selects **Share → Resume sharing**. The guest selects **Share → Receive → Reconnect**.

</details>

<details>
<summary><strong>Where are the demo and editing guides?</strong></summary>

Select **Learn** on the left of Home. While editing, use **Find tools** to search for a task such as adding subtitles or recording a voiceover.

![The Learn screen with the demo and four short guides](images/home.png)

</details>

<details>
<summary><strong>How do I make playback smoother?</strong></summary>

Choose **Smooth (1/8)** below the preview. This only changes playback quality. Your export keeps its original resolution.

</details>

<details>
<summary><strong>How do I connect an AI agent?</strong></summary>

Open **Agents** in the editor, enable **Let AI agents use this window** and click **OK**. Reopen **Agents** and choose **Copy editor config** to allow edits or **Copy read-only config** for inspection. Add the entry to your agent's MCP settings and reconnect.

For manual setup, choose **stdio**, use the full path to **CoCut.exe** as the command and pass **mcp** as the argument. Add **--read-only** to restrict access to inspection.

A remote agent needs permission to run the command on the editor PC under the same Windows account. With an existing SSH connection, use **ssh** with **-T**, the host name, the remote app path and **mcp** as separate arguments. Keep the local control port private.

</details>

<details>
<summary><strong>How do I update CoCut?</strong></summary>

CoCut checks when it opens and every hour after that. Save and close your project, finish any exports and disconnect agents using the app. Choose **Home → Updates → Update & restart**.

</details>

---

[Report an issue](https://github.com/iamsko/CoCut-Windows/issues/new) · [All releases](https://github.com/iamsko/CoCut-Windows/releases)
