# Apathy SMP Mircs

This is used to help manage the Apathy RP SMP. It uses docker to run a multi network server and then deploys it to an oracle server with GitHub actions.

# For developers

Make all changes for config in /config. Make and commit files and folders if necessary.

When testing locally and making changes to /config, make sure to ran a bash or bat file to sync changes to source code.

## Example

```
@echo off
echo Copying local configs to data folder...
xcopy /s /y /i "configs\survival" "data\survival\plugins"
xcopy /s /y /i "configs\survival" "data\survival-2\plugins"
xcopy /s /y /i "configs\proxy" "data\proxy\plugins"

echo Done! Server is updating/starting.
pause
```

# Branching

All new features or issues should have a separate branch.

https://medium.com/@abhay.pixolo/naming-conventions-for-git-branches-a-cheatsheet-8549feca2534

# Committing

Make sure the commit message explain what the code does and what you are trying to achieve.

https://www.conventionalcommits.org/en/v1.0.0/

# setup

Once you have cloned repository. run `docker compose up -d`. After all files are created, go to `data/survival/config/paper-global.yml` and get secret from `data/proxy/forwarding.secret` and then paste in secret and enable velocity. Do the same for each backend server.

## Example

```
velocity:
enabled: true
online-mode: true
secret: 'dsadqwe23eqdwadq1'
```

## To push changes

After that run test.bat or test.bash depending on operating system and run:

`compose up -d --force-recreate`

# Warning

All commits should follow this guide or it will automatically get rejected.

# 🧩 Adding Plugins via GitHub Actions

To add a new plugin without manually editing `docker-compose.yml`:

1. Go to the **Actions** tab in GitHub.
2. Select **Add Plugin to Network** from the left sidebar.
3. Click **Run workflow** (top right).
4. Change workflow from to plugin-staging or another (non main or release-please) branch – you could first create a new branch and then run the workflow.
5. Choose the target group and enter the plugin entry, then click **Run workflow**.
6. Then make a pull request detailing the plugins added.

You may need to first **fork the repository**, run the **workflow on that repository** and then do a **pull request** if you don't have permission for this repository. 

Make sure the plugin supports `1.21.11` for **Survival 1 & 2** or `26.3` for **Survival 3** (or both `1.21.11` and `26.3` for **Survival 1, 2 & 3** if adding to `x-spiget-resources`). 

Don't forget to also add the plugins `dependencies` if required. 

---

### 📋 Target Options & Formatting Examples

<!-- prettier-ignore -->
| Target Group | Description | Example Format |
| :--- | :--- | :--- |
| **`x-modrinth-projects`** | Modrinth plugins for Survival 1 and 2 | `paper:luckperms`<br>`paper:chunky` |
| **`x-survival-3-modrinth-projects`** | Modrinth plugins for Survival 3 only | `paper:worldedit` <br> `paper:1u6JkXh5`|
| **`x-plugins`** | Direct `.jar` download URLs for Survival 1 and 2 | `https://github.com/EssentialsX/Essentials/releases/download/2.22.0/EssentialsX-2.22.0.jar` |
| **`x-survival-3-plugins`** | Direct `.jar` download URLs for Survival 3 only | `https://ci.citizensnpcs.co/job/.../Citizens.jar` |
| **`x-spiget-resources`** | Numeric SpigotMC Resource IDs for Survival 1, 2 and 3 | `19254` |

### Plugin Source Priority

Use sources in this order whenever possible:

1. **Spigot ID** (preferred) – the number at the end of the SpigotMC resource URL.
2. **Modrinth slug** – the final segment of the Modrinth URL (or project ID).
3. **Direct `.jar` URL** (fallback) – only when the plugin is not available via Spigot or Modrinth.

#### Examples

- **Spigot ID:**
  - `https://www.spigotmc.org/resources/viaversion.19254/` → `19254`
  - `https://www.spigotmc.org/resources/customdeathmessages-cdm.69605/` → `69605`
- **Modrinth slug:**
  - `https://modrinth.com/plugin/worldedit` → `worldedit` (use `paper:worldedit` in the workflow)
  - `https://modrinth.com/plugin/tab-bridge` → `tab-bridge` (use `paper:tab-bridge` in the workflow)
