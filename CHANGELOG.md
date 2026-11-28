
# 2026-11-28

- Add new config variable `$mergeNotificationsIntoOneLine` which has to be used together with `$mergeNotificationsIntoOne`. The single line contains only the final status line

# 2026-11-19

- Update filters
- Support multiple scheduled task using systemd
- Support .duplicacy directory not within repository directory
- Add "quiet mode": new config variable $doNotWriteToStdout

# 2019.12.10

- :exclamation: **BREAKING CHANGE** Update telegram notification code to send content-type json, to be in sync with the latest backend. Please update, otherwise you will no longer receive notifications to telegram.

# 2018.04.09
- Improved the filters file with more (better?) regex from [NiJoao](https://github.com/NiJoao).


# 2018.01.31

- There is no need to do anything to powershell. Just running the .bat file to create the Scheduled Task is enough.
