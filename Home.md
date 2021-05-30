Welcome to the go-tdd wiki!

I use this plugin in my own Golang Test Driven Development workflow.  

It is working well for me now.  I use vim-plug on most of my development machines and I use Packer on one.  It is working identically on both and for the moment I am more interested in using it than adding to or improving it.

So, unless there are any needs from you folk who have cloned it.  You'll likely notice a tapering off of commits here as I turn my attention to using it as opposed to developing it.  But, let me emphasize, I use this plugin every day.  Just now, I don't need it to do anything else. I am not aware of any bugs. I don't use Windows, I use Linux Mint Cinnamon on all my machines and VMs.  

My main interests at the moment are Golang and Lisp.  I have moved one of my Neovim  configs to Fennel, a lisp that compiles to Lua.  It is working great and Fennel/Lisp seems to be a much more pleasing language to work in than Vimscript, which I can only use for a single purpose.  Whereas Lisp is used in many courses and is a more interesting language and it shields me from both Vimscript and Lua.

========================================================================================================================================

Well!, So much for tapering off....
I took a quick look at go-vim's handling of 'go test' to see what go-tdd's deficiencies might be, and I do see some areas to think about.  The first was Go Example Functions, which can be both tests and documentation.  They are really neat little beasties.  

An Example function takes no arguments and always finishes with a print to STDOUT.  The Go Team have arranged to capture that STDOUt so that it might be compared to the contents of a go // xxxxxx comment in the function body just after the print statement that creates the STDOUT put.  If they match, the test passes, and if they don't it fails.  Neat.  Also they can be embedded in GoDocs and they are runnable there so that you will get a failure if they fall out of sync with your source code.

Unfortunately, the Go Team handles Example Functions differently than regular tests.  They do not provide the filename and line number of the test in go test's output as they do for tests.  Also, for tests they provide the test's failure message (ususally something like "Got: 101, Want: 100") right along with the other info from the failing test.  They do provide the info, but spread over the next four lines of got test output.  This makes it very difficult for most all go test parsers, which read and process go test output line by line, to handle gracefully, go-tdd included.  

I noticed that when I run go test from go-tdd, I get back one long string of newline separated JSON objects, which I then loop through one at a time in a for loop.  So I decided to loop through them all first, converting them to a slice of structs which I can then traverse with an indexed for loop, which gives me the ability to look ahead or back as far as I want.  That makes it trivial to gather the four parts of the Example Test's failure message from the 4 JSON lines I haven't really gotten to yet. No complicated logic or extra buffers required.  

Now, for the missing filename and line number.  I have now included a binary copy of ag, The Silver Searcher, in the plugin's /bin directory.  With it I can take the information the Go Team did provide us, the failing Example Test's name, and search for it in all the go files where it might reside.  The Silver Searcher is happy to provide us the missing filename and line number.  So now we have the info we need to treat our orphan child Example Tests as fully equal members of our test family.  Thus you should notice no particular difference in our presentation of Example Tests and regular tests, a very refreshing upgrade from how they are usually handled.


 Life is good .....
Dave 


