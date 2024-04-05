## Configure to your guild [ `/config` ]

> In order for birthday **roles** & **announcements** to work properly (or to your specifications), you must configure them.

### Role settings (REQUIRED)

- `/config roles`

1. `birthday_role` — The role user's get on their birthday (the role must be below the bot)
2. `admin_role` — The role that can access admin commands

---

### Channel settings (RECOMMENDED)

- `/config channels`

This command has two options:
1. `announcement_channel` — The channel that birthdays will be announced in (by default, will be your default guild channel)
2. `command_channels` — The channel(s) where user's can execute commands (by default, enabled in every channel). You can set more than one channel.

> To reset either the channel or role settings, you can run `/config channels reset commands` for example.

---

### Message settings (OPTIONAL)

- `/config messages`

1. `announcement` — The announcement message that appears on a user's birthday (use `{{user}}` to indicate the target user)

---

### General settings (OPTIONAL)

- `/config general`

1. `changeable` — **boolean** — If true, all users can edit their birthday at any time. If false, only admins can. (Set to **false** by default)

---

## View settings

- `/config view`

View your settings at any time:

<img src="https://i.gyazo.com/f645d4cca9380819b4bc74ba00dae03a.png" alt="/config view (example)" style="height:150px" />
