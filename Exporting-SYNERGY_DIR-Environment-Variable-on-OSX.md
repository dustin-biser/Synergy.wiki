1) Open a terminal prompt

2) Type **sudo vi /etc/launchd.conf** (note: this file might not yet exist)

3) Put the following contents into the file *launchd.conf*

    setenv SYNERGY_DIR <path_to_dir>

where _\<path_to_dir\>_ should be expanded to the location path of where Synergy is installed.

4) Restart your mac

5) Check that the *SYNERGY_DIR* environment variable was successfully set by opening up Terminal and typing **export**.  You should see a list of environment variables containing *SYNERGY_DIR*.