[[&lt;- About|about]] | [Home](https://github.com/gdude2002/InfoBot/wiki) | [[Usage ->|usage]]

---

# How InfoBot Works

InfoBot uses a section-based model to represent your information channel. You create named sections and add data to them, and the bot uses the section names to generate headers for each section, with the section content placed below using multiple messages as necessary.

Each time a channel update is requested, InfoBot deletes **all** of the messages from the channel before recreating the entire content of it. This approach offers great flexibility, but it does mean that it may take a few moments to repopulate a large information channel.

To avoid spamming the information channel, the bot does not update the information channel automatically. This allows you to make various changes to your sections before updating your channel with all of those changes at once.

InfoBot is managed exclusively via a set of commands designed for server staff only.

---

[[&lt;- About|about]] | [Home](https://github.com/gdude2002/InfoBot/wiki) | [[Usage ->|usage]]