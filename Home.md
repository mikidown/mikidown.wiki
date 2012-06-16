Welcome to the mikidown wiki!

[[Markdown Syntax]]

Question: How do you create links between pages? The markdown syntax `[text](pagename)` doesn't work.
(edit) Without this linking the app is not really useful - no more so than a basic text editor anyway. I thought this was inspired by zim? Page linking should be the first thing added after markdown capability. Oh well ...

Answer: Sorry, didn't notice your comments here (cheers, after 5 months, you are still with us ^_^). Next time, you could submit an issue, and I will get notifications.

I have done some quick coding to add the cross-link function, now you can use the following syntax to link other page.

`[text](node/pagename)` or `[text](/node/pagename)`

However, `[text](node/pagename/)` will not work