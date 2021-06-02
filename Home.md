# Welcome to the go-tdd wiki!

I use this plugin in my own Golang Test Driven Development workflow.  

## Recent developments

I have been using vim-plug for my Vim/Neovim configurations nearly since vim-plug came on the scene.  When I got started with vim-plug, the thing to do was to have it store your config and data together in one ~/.vim directory tree, with plugins in ~/.vim/plugged.  It worked well for me and I still do that to this day, except that now it is usually ~/.config/nvim because I pretty much only use Neovim these days.

I was aware that Neovim's standard directory structure now splits the plugins and configuration into two very different locations but I stuck with what I had always done because it still worked quite nicely and I liked that if I wanted to copy a Vim configuration all I had to do was rsync one directory and I knew I got everything I needed.

So in my private world, configs were always in ~/.config/nvim and that was just fine.  I have a number of repositories on github but until recently, they have always been private.  I had no interest in being publicly visible.  I have enjoyed the Red/Green/Yellow Bar TDD development experience with go-tdd enough that I thought I'd stick it out there and see if it might be useful to one or two others.  But I really didn't think it through as well as I should have.

I just recently noticed that many of my go-tdd tests had my habitual directory structures pretty much hard coded into them.  So there was basically no way most of the tests would pass immediately after cloning the repo, if you didn't have nearly the exact directory structure that I am in the habit of using.  So I can well imagine a happless potential go-tdd user cloning the repo and immediately noticing that many of the tests fail!  Oh my!

So this morning I set about decoupling the tests from these assumptions.  I would be embarrassed to share with you how many times the word "dave" occurred in paths in the _test.go files!  I think I am about done with that, but if I have missed anything, I'll fix it as I find them.

Well, this was supposed to be a learning and growing experience I guess.  My intention is to migrate to using Vim and Neovim's native package management facilities over the next month or so.  I have one of my virtual machines running Packer now. 

I should mention that I put a short video of me demoing go-tdd on YouTube and there is a link to it in the go-tdd README page. It is informative, but the audio is somewhat mushy.  I ordered a camera/microphone combo and the results are weak.  I have another on order and we'll see how that does.  I have no particular interest in becoming a YouTube publisher but felt a little demonstration of go-tdd might be helpful.

Another recent change is that I had gotten up to 6 or so command line arguments that were needed to fire off go-tdd from Vim, so I have switched to bundling them all up in a Vimscript map and marshaling them into one JSON string for the command line.  It just tidies things up some.

At any rate,

Life is good .....

Dave 


