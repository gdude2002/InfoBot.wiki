[[← Commands|commands]] | [Home](https://github.com/gdude2002/InfoBot/wiki)

---

# Sections

InfoBot makes use of sections to organise the content in your information channel. Sections consist of the following parts:

* Name - Used to refer to the section uniquely, and also to generate a header for that section
* Type - Defines the behaviour of the section, and how its data is displayed in the information channel
* Data - The stored data for the section

For example, if I created a bulleted list named `Bullets` and a numbered list named `Numbered`, and filled them with five items each, InfoBot would generate a set of messages that looks like this:

![](https://dl.dropboxusercontent.com/s/wg261rnralicq23/2017-07-01_15-06-05.png)

Note that there's only one message for the content of each section here - the behaviour of each section differs, but if there's more content than will fit in the message, multiple will be created.

## Section commands

Each section has its own set of commands for modification. You can access these using the `section` command as described on the previous wiki page - `section "<section name>" <command> [data ...]`. See each section below for more information on the commands they support.

## Section Types

### Freeform Text

This section allows you to simply add blocks of Markdown. Whatever you like. It's up to you! Each block of data must be less than 2000 characters long, though (the length of a Discord message).

**Types**: `text`

**Commands**

Indexes are simply numbers that refer to specific blocks, in order from first to last. Note that indexes start at `1`, not `0` (as some programmers may expect).

* `add "<section text>"`: Add a block of Markdown-formatted text to the section, to be displayed verbatim
* `remove <index>`: Remove a block of Markdown
* `swap <index> <index>`: Swap two blocks with each other.

### Frequently Asked Questions

This section allows you to add Q&A-style questions and answers to your information channel. The question and answer must be less than 2000 characters long (the length of a Discord message).

**Types**: `faq`

**Commands**

* `add "<question>" "<answer>"`: Add a question and its answer to the section. This will **not** overwrite an existing question, and will give an error instead.
* `remove "<question>"`: Remove a question from the section.
* `rename "<question>" "<new question>"`: Rename a question that you've previously added
* `set "<question>" "<answer>"`: Set a question to an answer, adding it if it doesn't exist and **overwriting the answer if it does**.
* `swap "<question>" "<question>"`: Swap the positions of two questions with each other

### Lists

List sections allow you to display lists with items in various different ways. For the sake of brevity and ease of reading, all list items must be shorter than 200 characters.

**Types**: `bulleted_list`, `numbered_list`

Each list type displays items in a different way, although both may be customized. The default templates are below:

* `bulleted_list`: `• {0}`
    * `{0}` will be replaced with the list item
* `numbered_list`: ``**`{0})`** {1}``
    * `{0}` will be replaced with index of the list item
    * `{1}` will be replaced with the list item

**Commands**

Indexes are simply numbers that refer to specific blocks, in order from first to last. Note that indexes start at `1`, not `0` (as some programmers may expect).

* `add "<item text>" "[item text ...]"`: Add list items
    * You may specify multiple items and they'll be added in the order you specify them
* `remove <index>`: Remove a list item
* `set <index> "<data>"`: Replace the data in a particular list item
* `swap <index> <index>`: Swap two list items with each other
* `template "[new template]"`
    * Omit a new template to retrieve the current one
    * Include a new template to use that to render items in the future - use the formats given above

### URL sections

The URL section allows you to specify the URL of a file containing Markdown. This allows you to, for example, refer to a file hosted on GitHub, which you can update directly before causing an info-channel update.

**Types**: `url`

The following rules are followed when figuring out how the Markdown should be displayed:

1. If your markdown contains two newlines (to denote a paragraph), the markdown is initially split into messages based on this.
2. Each of these split messages (aside from the last one) has a small piece of unicode added to add a blank line to the bottom of the message.
3. Each of these now-formatted messages is split at the `1998` character mark to produce a final list of messages to send to Discord.
    * This currently does not attempt to do this in a readable way by splitting at spaces. Consider this a last-resort safety, and don't rely on it for the display of your text, as it may change at a later date.

Please note that Discord splits onto the next line if there is a single newline in a message. Take note of this when you're designing your Markdown files, as many Markdown renderers do __not__ split onto the next line on a single newline character.

If it takes longer than 30 seconds to connect and retrieve the URL, the bot will time it out.

**Commands**

* `get`: Check what URL is set
* `set <url>`: Set the URL and check that it works

---

[[← Commands|commands]] | [Home](https://github.com/gdude2002/InfoBot/wiki)