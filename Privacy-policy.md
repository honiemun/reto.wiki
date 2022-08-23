# 🔒 Reto Priavcy Policy
*Last updated on 2022-8-23*

## The data we collect

### Required

As an individual: To power the Karma, Profile and Leaderboard systems, Reto keeps a log of your User ID and a list of the Guilds (by ID) both you and the bot are in.

As a server (Guild) owner: To power the Best-Of message uploads, Reto keeps a log of certain channels, emoji and roles on your server that either the bot has created, or that you've allowed it to check for. It also stores your Guild's ID, and a list of the Members of your Guild.

### Optional

To make Post Leaderboards and Global Post Leaderboards work, Reto may store the contents of the messages that have been reacted to with any Reto-compatible emoji (Reactables).

### Retool

On Reto 2.0 (Retool), instead of storing your message contents (attachments, replies, etc...), Reto will keep track of an encrypted message ID it can reference back to the message you've sent.

## What we do with your data

Your data will never be sold to any third parties. All information Reto stores on the messages you have sent is encrypted.

Certain non-sensible data, like your Karma total, may be processed for statistical purposes or used in conjunction with other bots for promotional or cross-compatibility purposes (eg. exporting or importing Karma totals to/from another bot).

## Changes to the privacy policy

As Reto's features grow, we may update this privacy policy over time. We usually operate under a *move fast, break things* mindset, so the privacy policy may get changes without further notice - though we'll do our best to give a heads-up through the [Reto support server](https://discord.gg/PR8A88epzg) before the changes apply.

## Opt-out

By using Reto, you consent to the terms of this Privacy Policy. If you'd like to stop Reto tracking this data, remove the bot from your Guild.

To opt-out of Reto tracking your messages, use the command `?privacy mode off` (in v1). Your messages won't show up on Post Leaderboards - and may not be able to be pinned, either.

On Reto v1 (Reto Legacy), Global Servers are enabled by default - this means that, with a sufficient amount of votes, other users may see the messages you send in Post Leaderboards. On Reto v2 (Retool), Public Guilds are opt-in: you're asked in the `/setup` process if you'd like to set your server as public before finishing the guild setup. To opt-out of Reto showing messages publically, use the command `?privacy server off` (in v1).

## Delete my personal information

You can delete the data Reto stores about you using `?privacy delete` - note that this will remove all your Karma, messages and other progress you've made with the bot. You can also export it into .JSON files using `?privacy export`.