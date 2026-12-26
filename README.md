# Extending Neovim 101
With the new 0.13 Neovim version, netrw has been deprecated in favour of an extensible dir.lua plugin.
My only gripe is that dir.lua isn't a stripped-down version of netrw. It favours users making their own file manager.
All this without good documentation or good examples for newcomers.

Neovim's official docs and community guides assume you already speak a hybrid dialect of Vimscript history, Lua quirks, and editor architecture before you even start.

Runic Neovim documentation rant aside, this quick repo is meant to equip newcomers with the basics of the monstrous codebase that is Neovim.

## Hello World (Lua 101)
Strictly, you don't need to use Lua, but good luck with that.

To activate *any* Lua code, type `:lua <code here>`.

So, `:lua print("Hello, World!")` works fine and will print to the CLI.
And variables are *not* ephemeral between commands, meaning typing `:lua x = "Hello, World!"`, then `:lua print(x)`, works fine.

_Note: Pressing Tab will show tab completion._

So, you could, in theory, copy-paste an entire Lua plugin into `:lua <code>`, and it'll work until you close Neovim. But you might not want to do that.

Let's say you had this Lua file:
```lua
-- hello.lua
function print_hello(name)
    print("Hello, " .. name  .. "! Welcome to Lua")
end
```
and wanted to load it so you could use it in the `:lua` code without ever writing it manually or copy-pasting. To do that, we use `:source /path/to/hello.lua`.

Now, if you type `:lua print_h..` and tab-complete, you will see that function! Entering `:lua print_hello("World")` now works. This is nice when dipping your toes into Neovim Lua scripts.

But writing `:source ...` isn't exactly _that_ much better; automatically loading would be nice. And Neovim does provide 1,000 ways to do it, and 1 best way to do it.

Neovim, by default, will only load a _single_ user-provided Lua script: `init.lua` inside the config path. Run `:echo stdpath('config')` to see your config folder. Unless you're rocking some weird setup, `~/.config/nvim/init.lua` is where to create the entry script.

## Hello Neovim (Lua 102)
Remember when I said you could do `:lua x = "Hello, World!"`? In that case, we created a variable _then_ assigned the string. *However*, what if the variable already existed? And what if it was called `:lua tabstop = 2` or `:lua number = true` and Neovim would automatically adjust itself? And Neovim does, in fact, do that!

However, Neovim developers hid those options behind `:lua vim.opt.tabstop = 2` or `:lua vim.opt.number = true`, and hiding them is intentional. Otherwise, you could potentially do some things you might not have wanted, which is why `:lua x = "Hello, World!"` did nothing harmful.

_Note: I can already hear some Neovim nerds yelling "Errr, AcTUaLLy vim.opt... aren't variables!"_ Shut up. It doesn't matter.

So, let's create this `init.lua`:
```lua
-- ~/.config/nvim/init.lua
function print_hello(name)
    print("Hello, " .. name  .. "! Welcome to Lua")
end

vim.opt.tabstop = 2
vim.opt.number = true
vim.opt.relativenumber = true
```
Now you can use `:lua print_hello(...)` without copy-pasting or `:source`. And you've overwritten some default options.

What if you wanted to find the list of options? `:help vim.opt`? No, that would be a sane place to put them. Do `:help option-summary` to get a description for each option. If you don't like being slapped with a wall of text, a genuinely better option would be to window shop via `:lua vim.opt.`, then press Tab to see the autocompletion suggestions.

Being Neovim, there's also `:options` and `:help option-list`. -> _Did you know Neovim has an in-built spell-checker? Syntax highlighting and all._

## Hygiene (Lua 103)
Since I introduced you to how to declare a variable inside `:lua`, I've been imagining this Neovim nerd yelling at me, "UsE local".

So, here's the thing: *Lua defaults unqualified names to _G; local keeps them block-scoped so chunks don't silently overwrite shared keys.* No idea what that means or what that implies? That's okay, ignore the advice for now. We'll talk about it later.

Right now, you have a single file: `init.lua`, and inside there, you could, in theory, configure, install plugins, and extend basically everything just using `init.lua`. And some Neovim distributions do that! Kickstart is a notable one, even though they don't call themselves a distribution.

However, you might want to separate them into separate Lua files and execute those. But wait! Didn't I say Neovim only executes a single user-specified Lua file? How does that work? So, here's the escape hatch: *A Lua script can execute other Lua scripts.*

So, let's create `my_functions.lua` and `options.lua` anywhere on the computer.

I'm going to create `my_functions` inside my `~/.config/nvim/lua/` and `options` inside `~/Pictures/`.

```lua
-- ~/.config/nvim/lua/my_functions.lua
function print_hello(name)
    print("Hello, " .. name  .. "! Welcome to Lua")
end

-- ~/Pictures/options.lua
vim.opt.tabstop = 2
vim.opt.number = true
vim.opt.relativenumber = true
```

And then let `init.lua` execute those. Neovim being Neovim, there are a few ways to achieve that:
```lua
-- ~/.config/nvim/init.lua

require("my_functions")
dofile(vim.fs.normalize("~/Pictures/options.lua"))
```

`require(...)` is 99/100 times the one you're going to be using. However, Neovim is attaching its own logic into Lua, so you can write `require("my_functions")` cleanly even though the file is inside "~/.config/nvim/lua/my_functions.lua".

So, let me give you a quick rundown:
When Lua executes `require(...)`, Neovim says: "Hey, go look inside the `~/.config/nvim/lua` directory first". E.g., Lua has no concept of the `/lua` directory in the config folder; that's all Neovim.

As an example, a minimal config might be organized like this:

```lua
-- init.lua
require('core.keymaps')
require('core.options')
-- require('core.test') <- Trick: If you don't want a script to load, simply comment it out

require('plugins.plugins')
require('plugins.lsp')
require('plugins.undotree')
```
What's with the `.`? Simple answer: Windows does `\` for directories. Linux uses `/` for directories. Lua uses `.` to keep it neutral.

Essentially, it looks like this:
```bash
.
├── init.lua
└── lua
    ├── core
    │   ├── keymaps.lua
    │   ├── options.lua
    │   └── test.lua
    └── plugins
        ├── lsp.lua
        ├── plugins.lua
        └── undotree.lua
```

*Exercise 1:* Create a `kickstart.lua` inside /lua, which simply executes `print("Inside /lua!")`. Then make `init.lua` execute it.

It should look like this:
```bash
├── init.lua
└── lua
    └── kickstart.lua
```

*Exercise 2:* Go to [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim), click `init.lua`, and copy-paste the config into the created `kickstart.lua`.

This will work without problem. 

*Exercise 3:* Separate each section into individual .lua files and let your `init.lua` execute those.

E.g., inside `kickstart.lua`, you'll see there are different sections:

...
-- ============================================================
-- SECTION 3: PLUGIN MANAGER INTRO
-- vim.pack intro, build hooks
-- ============================================================
...

Then create `03_PLUGIN_MANAGER_INTRO.lua` in your /lua directory.

By the end, you should have it looking like this:

_Note: Remember to comment out require("kickstart")_

```
├── init.lua
└── lua
    ├── kickstart.lua
    ├── 01_OPTIONS.lua
    ...
    ├── 03_PLUGIN_MANAGER_INTRO.lua
    ...
    └── 10_OPTIONAL_EXAMPLES.lua
```

This will break. 

## Hygiene (Lua 104)
The very last section about lua before actually you can finally do some basic extensions.

Up until now, we've basically walked where the sun is always shining and unicorns walk the lands.
...

# Extending Neovim 201

To extend neovim, there's this very simple model we use: Input -> Do logic -> Output

## Hello Extension (Neovim/Lua 201)
So, let's try to create an extremely simple extension: When I do `:lua getToday()`, it should get the current timestamp, then paste it where the current cursor sits.

Input (`:lua getToday()`) -> Logic (`Get current date`) -> Output (`Insert date at cursor`)

Let's tackle each step individually.
*Input:* You're already an expert at this.

Create a `myToday.lua` with no `local` on the function:
```lua
function getToday()
    ...
end
```

And call it, either via `:source ...` or from your `init.lua`.

_Note: A good pattern to use is to use `:source` first to test it out. Once you're happy, make it concrete by calling it from `init.lua`._

*Logic:* Luckily for us, Lua ships with a pretty decent time library:
```lua
os.date()
```
A neat trick when using Lua in Neovim is to use `:lua print(...)` to see what gets spit out.

*Output:* Here, we actually have to touch Neovim's API. And that can quickly be asinine to use. For example, this is what we need:
```lua
vim.api.nvim_put("hello\nworld", "c", true, true)
```
Of course, I pulled this out of my ass.

But let's say you had no idea where to start. Where would a sane person start if one wanted to put text at the current cursor? `:help vim.api`? Or maybe `:help vim.api.nvim_`? No, of course not. It's `:help api-global` to get the list of general-purpose interfaces with Neovim. Then search "cursor" and find the correct one.

_Note: Neovim's docs are a genuine joy to use, but they require you to JUST know things beforehand._

So, let's put it all together:
```lua
function getToday()
    vim.api.nvim_put(os.date(), "c", true, true)
end
```

`:source` that bad boy, call it, and see the beauty.

Congratulations, you made it!

Now, you might wonder what `"c", true, true` does. To search what is does, you can do `:help vim.api.nvim_put` or atleast, that's how a sane person would search is up. The correct one, would be `:help nvim_put`

## Extending Neovim (202)
Typing `:lua getToday()` works and is perfectly valid for smaller utilities. It does feel hacky when a perfectly good CLI exists. So, let's try to get this logic:

When I type `:Today` into the CLI, it should get today's date and insert it at the current cursor.

Input (`:Today`) -> Logic (`Get current date`) -> Output (`Insert date at cursor`)

So, how to begin?

Let's try to search the docs. `:help api-global` is a good start. Then search for some keyword. Let's try "command".

I'm seeing `vim.api.nvim_create_user_command('TermHl', function()..`. That's a promising API. Let's try to see what it does: `:help nvim_create_user_command`.

```
nvim_create_user_command({name}, {cmd}, {opts})   *nvim_create_user_command()*
    Creates a global |user-commands| command.

    For Lua usage see |lua-guide-commands-create|.

    ...
```

Let's see the suggested Lua usage by moving my cursor to |lua-guide-commands-create| and pressing Ctrl-].

```
Creating user commands                           *lua-guide-commands-create*

User commands can be created via |nvim_create_user_command()|. This function
takes three mandatory arguments:
- a string that is the name of the command (which must start with an uppercase
  letter to distinguish it from builtin commands);
- a string containing Vim commands or a Lua function that is executed when the
  command is invoked;
...

Example:
>lua
    vim.api.nvim_create_user_command('Test', 'echo "It works!"')
    vim.cmd.Test()
    --> It works!
```

Bingo! Exactly what we need.
Though the docs contradict themselves by saying *three mandatory arguments* while showing a function that only takes 2. But okay...

Now we know the input should be:

```lua
local function getToday()
    vim.api.nvim_put(os.date(), "c", true, true)
end

vim.api.nvim_create_user_command('Today', getToday)
```

`:source` that bad boy, type `:Today`, and see the magic!
Notice we can no longer do `:lua getToday()` due to the `local`. This is considered good practice.

*Exercise 2.1:* Extend the script with a keymap with this logic:
Input (`normal mode: TD`) -> Logic (`Get current date`) -> Output (`Insert date at cursor`)

_hint: { opts } is `{ callback = vim.cmd.Today }`_

# Really Extending Neovim (301)
Technically, you'll learn nothing new in this section, but it will be the hardest section because of one key fact:

*Extending Neovim goes through its APIs, and its API is DAMN MASSIVE.*

I'm not joking. Go read `:help api`, and you'll see the length is 4,431 lines. And that's just *one* of the core APIs.

Luckily for you, we can apply the 80:20 rule: 80% of what you're actually going to use lies in only 20% of the API.

Here are the things you most likely will be using, ranked in terms of likely usage. _In my opinion._

| Rank | Help Command | The general direction it exposes |
| :--- | :--- | :--- |
| **1** | api-command | Turns any Lua function into a `:Command` like `:Today`. |
| **2** | api-autocmd | Runs code automatically on editor events. |
| **3** | api-global | Your catch-all search stop (`:help api-global`). Home to everyday helpers. |
| **4** | api-buffer | Core text manipulation: reading/writing lines. |
| **5** | api-window | Lets you read or move the cursor, and resize splits. |
| **6** | api-win_config | Creates, manipulates, and edits windows. |

## Putting some of it together (302)
Let's make this extension:

From visually selected text, when I type `<leader>cp` while in visual mode, open a new window on the right, while moving the cursor there too.

Let's decompose the problem and tackle each problem independently.

Input (`<leader>cp`, while in `visual mode`) -> Logic (`Get selected text`) -> Output (`Open a new window` on the `right`, and `put the cursor there too`)

*Input:* If you did Exercise 2.1, this should be recognizable.
So, here's the neat part: if you follow the docs as given, you will naturally reach `vim.api.nvim_set_keymap()`, but that's "essentially" deprecated now if you use Lua, in favour of `vim.keymap.set()`.

So, what's the difference? One lives in an API, and the other lives inside a Lua 🌟 _module_ 🌟

Jokes aside: APIs are the bedrock of Neovim and generally don't change. And the developers are helpful enough to create _modules_ (helper wrappers around `vim.api` with Lua), with this important note: *They are allowed to change.*

That said, which simply prints "hello", with the input

```lua
local function my_extension()
    print("Hello")
end

vim.keymap.set('x', '<leader>cp', my_extension)
```
