You will be accessing your Github repositories and CS lab computers for this course *frequently*. It will save you a lot of time to setup your SSH keys to avoid having to enter a username and password each time.

<sub><sup>:key:</sup> SSH "passwordless login" uses public key authentication instead of passwords.</sub>

## Authorize CS Labs on GitHub

You should first authorize our CS lab computers to access your Github repositories. 

1. Log into one of the CS lab computers using your CS account. See the [[Guides: Using CS Lab Computers]] for help if you are unsure how to do this step.

2. Follow the Github [Generating a New SSH Key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) guide for Linux. A couple notes before you start:

  - When prompted for a passphrase for your key, you can press Enter without entering anything. It is more secure to enter a passphrase, but less convenient. See the [Working with SSH Key Passphrases](https://help.github.com/articles/working-with-ssh-key-passphrases/) guide from Github for more information.

  - Do <strong>NOT</strong> forget to complete the [Add the SSH Key to Github](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) step at the very end!

3. Follow the Github [Testing Your SSH Connection](https://help.github.com/articles/testing-your-ssh-connection/) guide from a CS lab computer to make sure everything is setup properly.

At this point, you should be able to run the homework and project scripts from the CS lab computers.

## Authorize Your System on GitHub

I recommend you follow the same process above on your own local laptop or computer system. The GitHub guides linked above have steps for Mac, Windows, and Linux systems. 

Once you complete this process, you should be able to clone, pull, and push your Github repositories in Eclipse.

## Authorize Your System on CS Labs

Pending

---------

These steps look complicated, but they can be summarized as:

1. Generate SSH keys on your local system. 
  1. Authorize your local system to access the CS lab computers.
  2. Authorize your local system to access your Github repositories.

2. Generate SSH keys on the CS lab systems.
  1. Authorize the CS lab systems to access other CS lab systems.
  2. Authorize the CS lab systems to access your Github repositories.

If you run into any issues, stop by the [CS Tutoring Center](http://tutoringcenter.cs.usfca.edu/) or [office hours](https://calendar.google.com/calendar/embed?title=CS%20212%20Fall%202016&showTitle=0&showPrint=0&showCalendars=0&mode=WEEK&height=600&wkst=1&bgcolor=%23ffffff&src=cs.usfca.edu_3gh6b2i2l34rsh6mbcos8qrapg%40group.calendar.google.com&color=%231B887A&src=cs.usfca.edu_m4pfugives9824svmqi94vuchk%40group.calendar.google.com&color=%231B887A&src=t3nb1kgg6f7p6fgnspitfqnir84jn43v%40import.calendar.google.com&color=%231B887A&src=cs.usfca.edu_tp0ff9slj7vauhfvv9nhb62dpc%40group.calendar.google.com&color=%23333333&ctz=America%2FLos_Angeles) for help or post on [Piazza](https://piazza.com/usfca/fall2016/cs212/home). We'll help you out, and once you are setup you do not need to change it for the entire semester.

## Initial Setup

You will be accessing three systems in this guide:

1. :octocat: **Github:** You will authorize both your own system and the CS lab systems to use passwordless login over SSH in your Github profile. Login to <https://github.com> and open up the [SSH and GPG keys](https://github.com/settings/keys) settings page.

2. :school: **CS Labs:** You will generate SSH keys on the CS lab systems so they can access your Github repositories without a username and password. You need to SSH into a lab computer to do this (any lab computer will do). 

  In case you have forgotten how to do this, you can follow the [CS Tutoring Center](http://tutoringcenter.cs.usfca.edu/resources/logging-in-remotely.html) guide on logging in remotely. The TAs and CS Tutors can help you as well.

3. :computer: **Your System:** You will generate SSH keys on your system as well. If you are on Mac or Linux, open a Terminal window. If you are using Windows instead, follow these steps for [public keys for SSH authentication](https://the.earth.li/~sgtatham/putty/0.67/htmldoc/Chapter8.html#pubkey) in Putty instead.

Once you are logged into all of these systems, you can follow the steps below.

## Generate SSH Keys

You need to generate SSH keys on both :computer: **your system** and on a :school: **CS lab computer**. The steps are roughly the same:

1. First, [check for existing SSH keys](https://help.github.com/articles/checking-for-existing-ssh-keys/). If you have keys already, skip the next step.

  Please note that if you have a `github_rsa` and `github_rsa.pub` keys (or similar), you still need to generate new ones. Those keys are used by the GitHub Desktop app only.

2. If you do not have any keys, [generate a new SSH key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/). You will need the output of the `*.pub` key you create on both systems later.

  :star: I recommend you do **NOT** set a passphrase when you generate your SSH keys. Just hit `ENTER` when prompted for a passphrase when you are creating your keys.

## Authorize Your System on CS Labs

In a Terminal window on :computer: your system (Mac or Linux), change to the directory with your SSH keys. Make sure your public key is listed there. You *should* be able to use these commands:

```
cd ~/.ssh/
ls
```

Next, you need to let `stargate.cs.usfca.edu` know your public key is authorized. You do this by copying the contents of your public key to the `authorized_keys` file in the `.ssh` directory. You *should* be able to use these commands to do this in one step:

```
cat [keyname].pub | ssh [username]@stargate.cs.usfca.edu "cat >> ~/.ssh/authorized_keys"
```

Replace `[username]` with your CS username and `[keyname]` with the name of your public key. This is usually `id_rsa.pub` but the exact name depends on how you generated your keys. Here is an example:

![](https://usf-cs212-2016.github.io/images/example-system-to-lab-keys.png)

To test your setup, try to SSH into stargate without your password.

## Authorize Stargate on CS Labs

The steps above will let you login to `stargate.cs.usfca.edu` remotely from your system, but then you need to login from stargate to a lab computer as well. 

To start, SSH in to `stargate.cs.usfca.edu` and then SSH into any :school: CS lab computer. If you are not asked for a password when you SSH into a CS lab computer, you can skip these steps.

On a :school: CS lab computer, copy the contents of your `*.pub` key into the `authorized_keys` file on its own line. Since this is a copy between two local files, you *should* be able to use this command:

```
cd ~/.ssh/
cat id_rsa.pub >> authorized_keys
```

Here is an example of that output, for a pre-existing key:

![](https://usf-cs212-2016.github.io/images/example-lab-computer-keys.png)

Now, after you login to stargate without a password, you should be able to SSH into a lab computer without a password as well.

## Authorize Your System on Github

Now, you should authorize :computer: your system on :octocat: Github. You will need to copy the contents of your public key as a "New SSH Key" at <https://github.com/settings/keys> on Github. 

An easy way to copy the contents of your public key is to run the following command in a Terminal window:

```
cat ~/.ssh/id_rsa.pub
```

Replace `id_rsa.pub` with the name of your public key if it is different. Then, you can select the output with your mouse and copy/paste it into Github. Here is what the Github entry looks like:

![](https://usf-cs212-2016.github.io/images/github-ssh-key-entry.png)

You can follow [these steps](https://help.github.com/articles/testing-your-ssh-connection/) to test that you are able to SSH from :computer: your system to :octocat: Github without any issues.

## Authorize CS Labs on Github

You also need to repeat the above steps to authorize the :school: CS lab computers to access your Github repositories as well. The steps are exactly the same, except you are copying the `id_rsa.pub` (or other public key file) that is on `stargate.cs.usfca.edu` instead of the one that is on your system.

