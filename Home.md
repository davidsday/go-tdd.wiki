# Welcome to the go-tdd wiki!

I use this plugin in my own Golang Test Driven Development workflow.  

It is working well for me now.  I use vim-plug on most of my development machines and I use Packer on one.  It is working identically on both and for the moment I am more interested in using it than adding to or improving it.

So, unless there are any needs from you folk who have cloned it.  You'll likely notice a tapering off of commits here as I turn my attention to using it as opposed to developing it.  But, let me emphasize, I use this plugin every day.  Just now, I don't need it to do anything else. I am not aware of any bugs. I don't use Windows, I use Linux Mint Cinnamon on all my machines and VMs.  

My main interests at the moment are Golang and Lisp.  I have moved one of my Neovim  configs to Fennel, a lisp that compiles to Lua.  It is working great and Fennel/Lisp seems to be a much more pleasing language to work in than Vimscript, which I can only use for a single purpose.  Whereas Lisp is used in many courses and is a more interesting language and it shields me from both Vimscript and Lua.

[Short go-tdd overview ](https://youtu.be/diRxrora2oc)

***


Well!, So much for tapering off....
I took a quick look at vim-go's handling of 'go test' to see what go-tdd's deficiencies might be, and I do see some areas to think about.  The first was Go Example Functions, which can be both tests and documentation.  They are really neat little beasties.  

An Example function takes no arguments and always finishes with a print to STDOUT.  The Go Team have arranged to capture that STDOUT so that it might be compared to the contents of a go // xxxxxx comment in the function body just after the print statement that creates the STDOUT put.  If they match, the test passes, and if they don't it fails.  Neat.  Also they can be embedded in GoDocs and they are runnable there so that you will get a failure if they fall out of sync with your source code.

Unfortunately, the Go Team handles Example Functions differently than regular tests.  They do not provide the filename and line number of the test in go test's output as they do for tests.  Also, for tests they provide the test's failure message (usually something like "Got: 101, Want: 100") right along with the other info from the failing test.  They do provide the info, but spread over the next four lines of got test output.  This makes it very difficult for most all go test parsers, which read and process go test output line by line, to handle gracefully, go-tdd included.  

The first few iterations of go-tdd also read go test's STDOUT one line at a time, in a for loop, thus making it difficult to look back or ahead arbitrary numbers of lines.  So I decided to loop through them all first, converting them to a slice of structs which I can then traverse with an indexed for loop, which gives me the ability to look ahead or back as far as I want.  That makes it trivial to gather the four parts of the Example Test's failure message from the 4 JSON lines I haven't really gotten to yet. No complicated logic or extra buffers required.  

Now, for the missing filename and line number.  I added a binary copy of ag, The Silver Searcher, in the plugin's /bin directory.  With it I can take the information the Go Team did provide us, the failing Example Test's name, and search for it in all the go files where it might reside.  The Silver Searcher is happy to provide us the missing filename and line number.  So now we have the info we need to treat our orphan child Example Tests as fully equal members of our test family.  Thus you should notice no particular difference in our presentation of Example Tests and regular tests, a refreshing upgrade from how they are usually handled.

***

I also looked at a couple other ways go-tdd compares and contrasts with vim-go's testing by looking at how go-tdd handles vim-go's testing data directories.  go-tdd does basically two things when looked at from a high level perspective.  It runs go test -v -json -cover and processes the STDOUT and STDERR it receives in reply.  go-tdd processes STDERR messages first.

I elected to  capture these messages and display them in a Yellow bar.  If they are too long to be shown on the one line Yellow bar, I capture the entire message in StdErr.txt in the directory of the current package and I display a truncated yellow bar message with a trailer that says [See packagedir/StdErr.txt].  The programmer can view the entire StdErr.txt by pressing '<LocalLeader>'e, and Vim will load that file into a buffer for perusal.

This approach has the virtue of working well for all STDERR messages.  It promises to also work for any future STDERR messages that the Go Team may add in the future.  

vim-go tries to fit these very non standard messages into the same framework it uses for normal tests, sometimes not as effectively as I would like.

Go-tdd is quite a bit more informative than vim-go.  It parses the JSON output from go test and decides how to present the results. If all tests pass, it issues a Green Bar, if all tests run successfully (no panics or other issues) but at least one test fails, it issues a Red Bar.  If any tests are skipped, even if all the others passed, go-tdd issues a Yellow Bar.  We won't celebrate with a Green Bar unless 100% of the tests passed.

On the other hand, vim-go was doing a noticeably better job handling multi-line error messages.  vim-go loads the second line of a multi-line error message into its own quick-fix list entry.  I was completely ignoring the second line of multi-line failure messages.  I have fixed that now.  

I append that second line to the first, so they both appear on the same line, which can wrap if necessary. I add a vertical bar '|' between each segment of the multi-line message so the user gets a visual clue that the message has separate parts.  

So the two presentations are now the same in function, but slightly different in appearance.

***

Another difference between vim-go and go-tdd is in vim-go's accommodation of output from older Golang versions.  vim-go has been around for a long time now, and has kept the compatibility with the two or three older versions of Golang that don't quite follow today's output format.  I wrote go-tdd this year, with Go 1.16 and I at the moment have no reason to concern myself with backwards compatibility.

***

vim-go has a portion of its testing directory structure which is devoted to testing its testing ability.  I have looked at go-tdd's handling
of the tests, examples, and code snippets in that directory tree and I am pleased.  There is one test's results I don't yet understand.  vim-go is reporting a panic, but go-tdd reports success in a Green Bar.  I see no output from STDERR, and nothing in go test's output 
that would even hint at a panic.  It might be that vim-go sets a timer and panics when the timer goes off.  I have to investigate further...

Well!  That's exactly what was going on.  vim-go has a global variable for setting a timeout, which gets passed to go test, which calls panic() if that timeout is exceeded. vim-go's timeout defaults to 10s.  go test's default timeout is 10m, so go-tdd was not seeing go test's self inflicted panic. I decided here to defer to vim-go's much larger experience base and, in this case, do things vim-go's way.  So go-tdd now has a Vim global, g:go_test_timeout, which also defaults to 10s, like vim-go's does.  It is user modifiable and lives in go-tdd/plugin/go-tdd_local.vim with the rest of the user settable go-ttd configuration variables.  go-tdd passes that var on the command line to go test and also receives a panic from go test at 10 seconds just like vim-go does.

So, I think we are more or less back to where I ended the first paragraph or so above - Happy with go-tdd's performance, but willing to improve as seems appropriate and confident we are not missing anything of obvious importance in the go-tdd vs vim-go contrast and compare.

I probably should reiterate that I LIKE vim-go, use it EVERY DAY, and cannot imagine programming in Golang without it.  But I missed my Red/Green/Yellow Bars and in order to get them back, needed my own go test parser.  

I suppose an old Vimscript hand could have torn into vim-go's guts and accomplished the same, but I have no interest in becoming an old Vimscript hand, and with the separate parser written in Golang, I can simply and fairly transparently add go-tdd to vim-go and not have any dependencies on vim-go at all.  I had not mentioned it before, but go-tdd got its start as a Vimscript and actually evolved to the point of being roughly equivalent to the go-tdd you see today in that form.  Since I knew little about Vimscript, I did not know how to do testing in it, and so made heavy use of logging as my main quality control mechanism.  I even "borrowed" some functions from vim-go's autoload directories to facilitate things, but then vim-go would change and I would have to spend hours debugging and fixing. It was a nightmare.  

My first iteration of go-tdd in Golang was more or less a direct translation of Vimscript to Golang, at least as direct a translation as possible between these two pretty different environments.  So once I had that working, it needed some very heavy refactoring to make it more testable and to get the Cyclomatic Complexity down to a reasonable level.  Now vim-go and go-tdd live very harmoniously beside each other.

Just a word on logging vs TDD.  Generally speaking, earlier in my programming life, I subscribed to the log EVERYTHING philosophy. And that served me well at the time.  I find now though that TDD and low Cyclomatic Complexity with high percentages of test coverage is vastly superior.  In a comprehensive test suite, a Red Bar pretty much screams at you in which function your bug resides.  If your Cyclomatic complexity is low, that function is small and easily debugged. go-tdd will tell you exactly the filename and line number of the test that failed. Opening the QuickFix list with \<Leader\>q takes you straight there.  \<LocalLeader\>a takes you to the Alternate file. If a new person joins your team, each function has executable documentation demonstrating how to use that function.



Life is good .....

Dave 


