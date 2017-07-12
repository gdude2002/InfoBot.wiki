[[← Usage|usage]] | [Home](https://github.com/gdude2002/InfoBot/wiki) | [[Sections →|sections]]

---

# Commands

When you're working with the bot, you will exclusively be using the commands below. Please take note of the following points when doing so:

* Command arguments are split by spaces, but you can override this by including `"quotes"`. If you have an argument that includes spaces, `"you can surround it with quotes"` and the quoted part will become a single argument.
* Note that all commands must be prefixed. The default prefix is `!` (which may be changed on a per-server basis), but you can also mention the bot instead. [See here for an example of both](https://dl.dropboxusercontent.com/s/uo36gouq82gnizc/Discord_2017-07-01_14-54-06.png). 
    * You may optionally add a space after the prefix if you feel it fits your server better, but you don't need to add that in your configuration.
* In the command list below, optional arguments are surrounded with `[square brackets]`, while required arguments are surrounded with `<angle brackets>`.

## Using Gists for command arguments

For longer commands, you may find it easier to upload some of your arguments to [GitHub Gist](https://gist.github.com).

Note that you may only use one gist per command, and it must be the last argument. Each file in your gist is taken (in order) as a separate argument to the command. If you neglect to adhere to this, your request for a gist will end up in your command verbatim instead.

Note that this will use the truncated content of the files you upload - if the files are larger than 1 MiB, then only the
first MiB will be used - but Discord has a limit of 2,000 characters per message anyway, so you shouldn't hit that.

Here's how it works:

* Head over to [GitHub Gists](https://gist.github.com)
* Add a file for each argument you want, in order
* Click `Create Public Gist`
* You will be taken to a URL that looks like this: `https://gist.github.com/{username}/{gist ID}`
* Copy the gist ID and use it as the last argument in your command, in the form of `gist:{gist ID}`

For example, if you have a section named `Freeform Text` and you want to add to it, you might do the following:

* Create a [Gist like this](https://gist.github.com/gdude2002/426a27a7e0593e7564b14ad1df8d1d4b)
* Run the `section` command with your Gist: `!section gist:426a27a7e0593e7564b14ad1df8d1d4b`
* Run the `update` command

This will give you the following:

![](https://cdn.discordapp.com/attachments/201529692979855360/330426734484652045/unknown.png)

## Commands

### Available to everyone

* `help`: If you lose your way, you can find it using this command

### "Manage Server" server permission required

* `config [option] [value]`: View or change the configuration for the current server
    * Omit both arguments to get an overview of the server's settings
    * Give an option but omit the value to get information on that setting and what it does
* `create <section type> "<section name>"`: Create a new section - see the next wiki page for a list of supported types and how they work
* `footer "<section name>" "<data>"`: Set a section footer to be printed after the section content
    * To remove a footer, simply set it to `""`
* `header "<section name>" "<data>"`: Set a section header to be printed before the section content (but below the underlined heading)
    * To remove a header, simply set it to `""`
* `note-delete <note index>`: Delete a note
* `remove "<section name>"`: Remove a section by name
* `section "<section name>" <command> [data ...]`: Run a section-specific command - see the next wiki page for more info on this
* `setup <channel ID>`: Set which channel InfoBot should manage
* `setup-notes <channel ID>`: Set which channel InfoBot should store notes in
* `show`: Upload a text file containing both a copy of the rendered markdown that would be posted in the info channel, and a set of recreated commands that can be used to replicate it
* `swap "<section name>" "<section name>"`: Swap the position of two sections with each other.
* `update`: Recreate all the messages in the information channel, taking all changes into account.
* `update-notes`: Clear and repost all stored notes into the notes channel

### "Manage Messages" server permission required

* `close <note index>`: Mark a note as closed
* `note "<note text>"`: Create a note to be placed in the notes channel
* `note-edit "<note index>" "<text>"`: Edit the text of a note
    * The "Manage Server" server permission is required to edit notes posted by other users
* `resolve <note index>`: Mark a note as resolved
* `reopen <note index>`: Reopen a closed/resolved note

---

[[← Usage|usage]] | [Home](https://github.com/gdude2002/InfoBot/wiki) | [[Sections →|sections]]