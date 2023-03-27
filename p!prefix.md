Type : [Constraint Command](./Commands#constraint-commands)<br>
Level : [Member](./Commands#member)<br>
DM : Allowed

---

## Parameter

`Prefix [Required]` : Prefix to be set. It can't be white spaces, length doesn't matter.

- Example : `p!prefix !`, `p!prefix m`

## Description

Bot's default prefix is `p!`. You have to write `p!` as prefix to make bot recognize your message as command. For example, just calling `fs` won't notice the bot. You have to write `p!` in front of `fs`, being `p!fs`. But writing `p!` may be little bit tedious, especially in mobile devices. In this case, you can assign your own custom prefix.<br><br>

<div align="center">

https://user-images.githubusercontent.com/49793724/227847898-e9206c40-972b-4cd3-8f04-2900def4b29f.mp4


Example of setting custom prefix

</div>

In above example, even though you write `.` as prefix, bot doesn't recognize you until you set your custom prefix as `.`. Keep in mind that this command sets your own prefix. You can't change other users' prefix. You can always use `p!` as prefix even though you have custom prefix already.