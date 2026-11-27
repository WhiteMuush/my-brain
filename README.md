# My-Brain

Obsidian vault of quick documentation: Docker, Kubernetes, Terraform, Ansible and security.

Each note says how to do it, nothing more.

## Install on Linux

1. **Install Git and Obsidian**:

   ```bash
   sudo apt install -y git flatpak
   flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
   flatpak install -y flathub md.obsidian.Obsidian
   ```

   - Without Flatpak, get the `.deb` package or the AppImage from the Obsidian website.

2. **Clone the repository**:

   ```bash
   git clone https://github.com/WhiteMuush/my-brain.git ~/my-brain
   ```

3. **Open the vault**: in Obsidian, choose **Open folder as vault**, then `~/my-brain`.

4. **Enable the frozen graph**: **Settings**, **Community plugins**, **Turn on**, then tick **Frozen Graph**.

   - The plugin is already in the repository: nothing to download.
   - Obsidian enables no plugin on its own after a clone, on purpose.

5. **Start from the My-Brain note**, or open the graph view.

The `readability` reading style is active as soon as the vault opens.

No sync is provided: the clone stays local.

## Structure

- `My-Brain.md` lists the themes.
- One folder per theme, with a note of the same name that lists its notes.
- Each note starts with `Theme: [[Parent]]`.
- A note's name starts with the name of its theme.

## Note format

- **One sentence per line**, a blank line between steps.
- **Keywords in bold** to catch the eye.
- **Colored callouts** with a fixed meaning:
  - `[!TIP]` green: the solution.
  - `[!WARNING]` orange: a trap.
  - `[!CAUTION]` red: a dangerous action.
  - `[!IMPORTANT]` purple: the rule to remember.
