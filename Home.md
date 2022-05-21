# Welcome to the zettelkasten.nvim wiki!

Since some built-in Vim functionality is not that commonly known this wiki will include life hacks that will increase your understanding of Vim built-ins and also make things easier for you to navigate your notes using zettelkasten.nvim.

## `:help ltag`

> Jump to tag [name] and add the matching tags to a location list for the current window. [tagsrch.txt]

You can use this command to list notes that use a particular tag.

![ltag](https://user-images.githubusercontent.com/932717/156255350-a159afd6-93c2-467f-a581-101474e455d6.gif)

## `:help zettelkasten-[I`

You can use this mapping to list all the notes that refer to the note ID under the cursor.

![I](https://user-images.githubusercontent.com/932717/156255381-36c39d7c-4916-4edc-b059-2f539f1b62a8.gif)

## `:help keywordprg`

> Program to use for the |K| command. [options.txt]

This option is used along side `:help :ZkHover` command. zettelkasten.nvim automatically sets `keywordprg` option for the markdown buffer if it has not been set before. Once it's set, you can press `K` over a note ID and can see its title. If you want to preview the note in the `:help preview-window`, then you can customize this option to `setlocal keywordprg=:ZkHover\ -preview`.

![zlhover](https://user-images.githubusercontent.com/932717/156255399-613694f9-6f78-414c-8e5b-7f65dc3f8c81.gif)

## Browse Notes

By default, zettelkasten.nvim uses a date based ID system. This allows you to maintain the same ID while changing the title of your note as you please. Since the file names are just IDs, it's hard to see what they are about. This is where the browser comes in. Run `:ZkBrowse` or `edit zk://browser` and you'll see your notes along with their titles. In here, you can use `K` to also preview the notes or use tags to jump to them or list other tags.

![zkbrowse](https://user-images.githubusercontent.com/932717/156257113-e2a5fe94-1b70-4904-bff8-5d669c95b7af.gif)

## Preview Images on macOS

Put this in your `markdown.lua` file to preview an image file on macOS.

```lua
if vim.fn.executable("qlmanage") == 1 then
    vim.api.nvim_buf_set_keymap(
        0,
        "n",
        "<leader>p",
        ':call jobstart(["qlmanage", "-p", expand("<cfile>")], {"cwd": expand("%:h")})<CR>',
        { noremap = true, silent = true, nowait = true }
    )
end
```

![preview](https://user-images.githubusercontent.com/932717/156478763-fd89cfbb-6b63-4e29-9580-d38ae67a10ea.gif)

## Insert Table of Contents to a Note

This snippet is directly taken from the [documentation](https://github.com/Furkanzmc/zettelkasten.nvim/blob/master/doc/zettelkasten.txt). Add the following code to your `markdown.lua` file:

```lua
vim.api.nvim_buf_add_user_command(0, "ZkInsertTOC", function(opts)
    vim.api.nvim_buf_set_lines(
        vim.api.nvim_get_current_buf(),
        opts.line1,
        opts.line2,
        true,
        require("zettelkasten").get_toc(opts.args)
    )
end, {
    nargs = 1,
    range = true,
})
```

![zkinserttoc](https://user-images.githubusercontent.com/932717/157366742-94ceac73-093a-4e96-950c-78a9685b69c7.gif)

## Generate Tags Using Universal Tags

Credit goes to [Edwin Wenink](https://www.edwinwenink.xyz/posts/43-notes_tagging/#installing-and-configuring-ctags).

```lua
if vim.fn.executable("ctags") == 1 then
    vim.api.nvim_buf_add_user_command(
        0,
        "MdZkUpdateTags",
        "!ctags -R --langdef=markdowntags --languages=markdowntags --langmap=markdowntags:.md --kinddef-markdowntags=t,tag,tags --mline-regex-markdowntags='/(^|[[:space:]])\\#(\\w\\S*)/\\2/t/{mgroup=1}' .",
        {
            range = false,
        }
    )
end
```

## View Note Outline Using TagBar

Install [TagBar](https://github.com/preservim/tagbar) and while viewing your note, run `:TagBar` to view the outline of your note.

<img width="1060" alt="Screen Shot 2022-05-21 at 16 05 45" src="https://user-images.githubusercontent.com/932717/169667395-7c06a95c-fd5e-4208-a93c-3bf6ab71ded2.png">
