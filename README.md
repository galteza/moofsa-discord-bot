# MOOFSA Discord Bot

## Project Objective

I created a Discord bot for the Nagoya University Filipino Students Association (NUFSA) server to streamline admin tasks and automate member management.

The following are the main features/cogs currently available:

1. **Welcome Greeter (`welcome_greeter.py`)**: Sets up the initial "front door" verification message (e.g., clicking the cow reaction to access the server).
2. **Batch Assigner (`batch_assigner.py`)**: Manages a "choose your batch" reaction role message and automatically transitions graduated years to the alumni role annually.
3. **Team Builder (`team_builder.py`)**: Automatically builds role-assignment messages in the `#teams` channel for new committees or event teams.
4. **Poll Maker (`poll_maker.py`)**: Creates quick polls in any channel using custom prompts and options.

*(Other cogs like `instagram_updater.py`, `event_reminder.py`, and `birthday_greeter.py` are currently left as WIP/scrapped.)*

## How to Setup a Team in Discord

1. **Instantiate Server Role:** Go to Server Settings and create a role for the team (`<TEAM TITLE>`). Remember the exact spelling, spacing, and punctuation (e.g., straight `'` vs. curly `’` apostrophes).
2. **Create Team Category:** Create a private category, go to **Edit Category > Permissions**, click **Add members or roles**, and add the new role.
3. **Send React Message:** Go to the `#teams` channel and run:

   ```text
   !setup_team "<TEAM TITLE>" "<insert team description here>"
   ```

## Admin Tips

* **Be careful with one-time commands!** Running `!setup_welcome` or `!setup_batches` more than once will reset all previously saved data.
* **Keeping the Server Clean:** After an event ends, untick the role from the category's permissions to hide it from members instead of deleting the channels or unassigning everyone. You can move old channels into a yearly admin-only archive category (e.g., `'25 NUFSA`).

## Thoughts

Left a lot of the extra cogs as WIP since I didn't have much time to finish them up, and all NUFSA really needs the bot for tbh is the role-assigning feature anyway! Good enough for now, and anyone is welcome to modify the code in the future. Ganbare\~\~
