# How tags work

River uses tags to order and group windows on an output. Superficially tags
appear similar to workspaces of other compositors, like Sway, but they are
indeed completely different things.

Tags are not separate containers holding windows, just mere properties of
windows and outputs. Every window and every output has 32 tags, which can either
be **on** or **off** (it comes at no surprise then, that tags are stored as
32-bit unsigned integers used as bitfields).

To determine which windows should be currently displayed on an output, river
loops through all windows and checks if any of its active tags match an active
tag of the output. If there is a match, the window will be displayed (in other
words, river performs and AND operation on the output tags and window tags and
checks if the result is greater than zero).

This system was chosen because it allows both windows and outputs to have
multiple active tags simultaniously, which is what makes tags vastly more
powerful than the workspaces of other compositors.

```
Example:
    Output: 000100110

    Window: 100000000 <- no matching tags, will not be displayed
    Window: 000110000 <- one matching tag, will be displayed
    Window: 000000111 <- multiple matching tags, will be displayed
```

River allows you to either *set* or *toggle* the tags of windowss and outputs.

Setting tags is straight forward: You just provide the information "on or off" for every tag, encoded as a 32-bit unsigned integer. River will then just overwrite the tags of the window or output.

Toggling is slightly more complicated: Again you provide a 32-bit unsigned integer as above, but here for every active tag river will toggle the matching tag of the window or output.


## Example use case

Imagine you are working on some project. You have your editor on tag 1, a terminal where you compile the project on tag 2 and documentation on tag 3.

While you are writing code, you are on tag 1. If you quickly want to reference the documentation, you can toggle tag 3 to have both editor and the docs side-by-side. Now you want to compile, so you toggle tag 3 again to get rid of your browser and switch to tag 2. You compile but notice you have an error. You toggle tag 1 and now have your editor and your terminal with your compiler error side-by-side, allowing you to quickly find the bug. Compiling succeeds, so you toggle tag 2 and only your editor remains on the screen.