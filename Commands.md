Commands Implemented in Qwebirc

<sub>Note: all commands are of course case insensitive</sub>

- [x] `/AUTOJOIN` Join saved files
- [x] `/JOIN` (`/J`)
- [x] `/PART` (`/P`)
- [x] `/QUIT`
- [x] `/AWAY` (`/BACK`)

- [x] `/SAY` Default command. Say something into the currently focused IRC window.
- [x] `/PRIVMSG` (`/M`, `/MSG`, `/PM`)
- [x] `/NOTICE`
- [x] `/QUERY` (`/Q`) Open a query window and send a message to a target user
- [x] `/QUOTE` Send my message RAW
- [x] `/CTCP`
- [x] `/ME` Send an action message like `<megawac> * thinks he should get more beer`

- [x] `/MODE`
- [x] `/UMODE` Set a user mode. I.e. `/MODE <this user> <args>`
- [x] `/NICK`


- [x] `/TOPIC`
- [x] `/KICK`
- [x] `/VOICE`
- [x] `DEVOICE`
- [x] `/OP`
- [x] `/DEOP`


- [x] `/CLEAR` (`/CLS`) clear the current window

Sending unlisted commands will be passed to the IRCD.

-----------

[Definition source file.](https://github.com/megawac/qwebirc-enhancements/blob/master/js/src/irc/ICommands.js) [Alias source file.](https://github.com/megawac/qwebirc-enhancements/blob/master/js/src/config/commands.js)