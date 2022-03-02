There comes a point where your server needs a verification system setup. This could be because your server was prone to automatic users mass-messaging.
We can do this by using the command `--reactrole`. This page, will teach you how to use reaction roles in **GoMod**.

---

Firstly, we should make sure that we have all the roles and permissions setup.
> In the future, we are hoping the GoMod can help with the creation of verified roles.

We are ready to progress. run `--reactrole` at a server you have Manage messages in.

Now, you should see this message:
```
GoMod: What channel is the message you're using in? (Do NOT mention the channel, instead use the name.
```

Of course, we do what the bot asks. Remember to NOT mention the channel you want to use, use the name instead (This is a bug we're looking forward to fix)!
For our case, I will use a channel called verify.
So, we will NOT use #verify, but just plain "verify".

> If you don't follow this (or the channel isn't found), the bot will give you this:
>
> ```
> GoMod: That channel doesn't exist, try again...
> ```
>
> The bot let's you try again and enter a valid channel.

---

If you input everything correctly, you should move to the next step:

```
GoMod: What is your message's ID? More on getting message IDs here. You can also say "create one" to make GoMod create a message for you.
```

This may seem scary at first, but there's nothing hard about getting a Message ID! Here are steps of getting a message ID.

If you're on Desktop:
>0. Enable developer tools if you haven't yet
1. Hover over a message
2. Click the three dotted icon, or "More"
3. Click Copy ID
Now the message ID is in your clipboard.
<img src="https://media.discordapp.net/attachments/940484143874207764/948186500703592499/unknown.png" alt="Step by step getting a message ID" width="500"/>

If you're on Mobile:
>0. Enable developer tools if you haven't yet
1. Long-click over a message
2. Scroll down and click Copy ID
Now the message ID is in your clipboard.
<img src="https://media.discordapp.net/attachments/940484143874207764/948189191643205683/Proyek_Baru_223_1C3CAC9.png?width=571&height=571" alt="SStep by step getting a message ID, mobile version" width="500"/>

---
If you're not into that blabber, you can simply say "create one". This will create an embed with your specified title and description.

Next, you should see this:
```
GoMod: What will be the emoji for your reaction?
```
This is self-explanatory. Send either an emoji or a custom emoji.

---
Last but not least, the role to be assigned:
```
GoMod: What role will be given to the user when they react? (Do NOT mention the role. Instead, use the name.)
```
This is the same as the first step. Say the name of the role that's BELOW GoMod's role that you want to assign. Remember to NOT mention the channel you want to use, use the name instead (This is a bug we're looking forward to fix)!

---
```
GoMod: Reaction role setup complete.
```

And viola! Your verification system is ready.

# Alternatives
Don't like simple reaction clicking? In the future, GoMod will have an advanced verification system where you ***ANSWER QUESTIONS*** to pass the verification. In the meantime, resort to reactions.