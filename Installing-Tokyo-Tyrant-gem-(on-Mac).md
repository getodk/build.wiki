One problem that seems to have become an issue since primary development is installing the Tokyo Tyrant gem -- specifically, getting the native extensions to build. Here's a fix which works on macOS Sierra:

1. Be really sure you've built and installed both Tokyo Cabinet and Tokyo Tyrant. `sudo make install` will by default put things in `/usr/local`, which is great.
2. Given the above, what you'll want to do is install the Tyrant gem separately from the main Bundle install, and give it the appropriate flags:

    gem install ruby-tokyotyrant -v 0.5.1 -- --with-libtokyotyrant-include=/usr/local/include --with-libtokyotyrant-lib=/usr/local/lib

