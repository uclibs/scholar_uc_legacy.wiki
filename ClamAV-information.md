The clamav gem seems to have problems with ClamAV 0.98.4 on the Mac.  Use the instructions below to force ClamAV 0.98.3.

1. `brew uninstall clamav` (this will uninstall your current clamav version if there is one)
1. `brew versions clamav` (this lists all of the clamav versions available)
1. `cd ``brew --prefix``` (this will put you in your homebrew directory.  Probably /usr/local)

4) git checkout a1a544c /usr/local/Library/Formula/clamav.rb
(based on the output of step #2, this will set you up to use 0.98.3)

5) brew install clamav
(brew should start to install clamav 0.98.3.  Send me any error you get)

6) clamscan --version
(verify you have 0.98.3)

7) freshclam
(get the virus databases)

8) clamscan <some file>
(do a test scan of a file just to make sure clamav works)

After all that, change to your curate_uc app directory and do a `gem install clamav` to make sure the gem installs properly.  Then try running the app and see if everything works.
