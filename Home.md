Hello there!

RedmineCLI is console interface to Redmine.
If you dont need to open web-browser every time when you wanna take a look at your issues list or to read some issue description, your efficiency will be multiplied.
So, just try it out.

First of all, install it:

    gem install redmine_cli

You can immediatly run it via `redmine`:

```bash
~ $ redmine
!!!
Looks like your config file is corrupted or it was just created.
Please, use `redmine conf init`
!!!

Commands:
  redmine --version, -v   # print the version
  redmine conf ...        # Works with config file. See "redmine conf help"
  redmine help [COMMAND]  # Describe available commands or one specific command
  redmine issue ...       # Works with issues. See "redmine issue help"
  redmine user ...        # Works with users. See "redmine user help"

```

Hm... We should to configure utility, shouldn't we?
Just use `redmine conf init` and then use help of `redmine help`.

I hope you will enjoy it.