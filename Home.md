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