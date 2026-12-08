PALTALK MIC TIMER 6.0
Created by SodaDaPimp
Copyright SodaDaPimp 2026
==============================================================

A mic timer and admin helper for Paltalk chat rooms.

## Screenshots

| | |
|---|---|
| **Start** | **Activity** |
| ![Start page](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_Start.jpg) | ![Activity page](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_Activity.jpg) |
| **Speakers** | **General** |
| ![Speakers page](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_Speakers.jpg) | ![General page](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_General.jpg) |
| **Timing** | **Commands** |
| ![Timing page](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_Timing.jpg) | ![Commands page](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_Commands.jpg) |
| **Debate** | **Admins (personal time limits)** |
| ![Debate page](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_Debate.jpg) | ![Admins page](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_Admins.jpg) |
| **Hot Seat in the room (Practice room)** | **Swing Meter in the room (Practice room)** |
| ![A Hot Seat with an audience question](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_HotSeat.jpg) | ![A Swing Meter from the first poll to the result](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_SwingMeter.jpg) |
| **Debate page: the Hot Seat's numbers** | **Debate page: !tag and the Q&A queue** |
| ![Hot Seat settings](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_HotSeatSettings.jpg) | ![Q&A queue settings](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_QASettings.jpg) |
| **Reuters and AP news in the room (Practice room; Hana is an admin, the cooldown is set to 3 minutes)** | **Commands page: the news switches and the cooldown** |
| ![Reuters and AP news answered in the room, with the cooldown](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_News.jpg) | ![The news card on Settings > Commands](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/Screenshot_NewsSettings.jpg) |

CONTENTS
  What is new in this update
  What it does
  What is new in 6.0
  What is new in 5.1
  What is new in 5.0
  What is new in 4.0
  What you need
  Quick start
  What happens during a turn
  The main window
  Settings, one by one
  Admin commands
  Extra chat commands
  Debate / Pair Mode
  Tools tab
  Troubleshooting


WHAT IS NEW IN THIS UPDATE
--------------------------------------------------------------

Added

  - Whose turn it is, and who is after them. Once the mic is
    free, the room is told in one message: "Ann, you're up -
    it's your turn to take the MIC! Bob is next in line." (only
    the first part when nobody else is waiting). It is said
    once per person, a moment after the mic is let go (so a
    speaker's lag isn't taken for letting go), also while Free
    mic is on - but not while a debate, a Hot Seat, a Swing
    Meter or a !pair decides who talks next. The words are
    "It's your turn" on Settings > Messages; empty them to
    switch it off. A settings file from before, where those
    words were still empty, takes them once.
  - Every command gets an answer in the room. A !stump typed
    with no Hot Seat on used to get none, and looked broken;
    now it says why: "no Hot Seat is on right now. !stump and
    !survived are the room's vote after each challenger's turn
    in a Hot Seat (an admin starts one with !hotseat @Host)."
    The same for !pro, !con, !undecided and !sway with no
    Swing Meter poll or debate on, !extend with no Hot Seat,
    !d with no jury out, the host or a debater voting in their
    own vote, and a command that is switched off - which now
    tells everybody so, not only admins ("!clock is switched
    off in this room."). Votes and bets are answered too, in
    one line for everybody of the last few seconds instead of
    one line each: "Votes counted: Eve, Fay and Gus.", "Jury
    votes counted: Ann." (never who voted what) and "Bets
    taken: Cat (1:50) and Dan (0:45)." A vote that closed in
    the meantime gets no such line - its result says it. The
    limits that stop a flood stay: one answer per person every
    20 seconds, a cooldown is told once, and the ignore list
    gets no answer at all.
  - The news: !reuters posts the newest Reuters stories on wars
    and on politics, and !apnews the newest AP stories, in one
    message: "REUTERS - LATEST ON WAR & POLITICS: WAR: Iran says
    four oil tankers hit mines in the Strait of Hormuz (17 min
    ago) | POLITICS: ...". !reuters war or !apnews politics
    gives only that kind. Each is posted only when somebody
    types it - never by itself. Then that command has a
    cooldown: everybody who isn't an admin waits 10 minutes
    (or 3, 5, 15, 30, 45 or 60 - Settings > Commands) before
    it can be used again, and whoever tries sooner is told
    once how long is left. Admins never wait, and an admin's
    use doesn't start the cooldown for everybody else (a tick
    box can change that). The stories come from Google News'
    public feeds of Reuters' world news and AP's stories
    (reuters.com and apnews.com turn programs away); markets
    and sport are left out. The news card of Settings >
    Commands has one switch for each: Off, On for admins only,
    or On for everybody in the room (the default). The news is
    read in the background, so the timer never waits on it.
  - Window size (Settings > General > This window): 100% (the
    default), 90%, 80%, 70% or 60%. The whole window shrinks
    together - the banner, the words and the buttons - so it
    takes up less of the screen. At 70% on a screen set to
    150%, the window is 1470 x 1267 instead of 2100 x 1811.
    Takes effect the next time the program starts.

Changed

  - !vibe is for admins only now. It changes everybody's mic
    time - one "!vibe heated" cut every turn by 30% - so, like
    !mode, it shouldn't be up to any one person in the room.
    Anybody else is told "only admins can use !vibe." A
    settings file from before this update, where !vibe was
    still open to everyone, switches to admins only once; to
    open it again, untick Admin only next to !vibe on Settings
    > Commands.
  - !define with several words works on the whole phrase.
    "!define @cracker rapper" came back with Wikipedia's
    "Cracker (British TV series)": the dictionary has no entry
    for the phrase, and Wikipedia's best match was about one of
    its words. Now an article is used for a phrase only when
    its title has the phrase's words ("electoral college",
    "Roe v Wade"); otherwise each word is defined in the one
    message: "cracker rapper - not in the dictionary as a
    phrase; word by word: cracker (noun): ... | rapper (noun):
    ..." !wiki still gives Wikipedia's best match.
  - !define posts only the definition. Some Wiktionary entries
    end with a piece of the page's styling, which was posted
    too ("a literary thief..mw-parser-output .defdate
    {font-size:smaller}"); it is left out now, and the same for
    the fact-check answers.
  - The title bar is the timer's own, so the whole title -
    "PALTALK MIC TIMER 6.0 Created by SodaDaPimp - Copyright
    SodaDaPimp 2026" - shows at every Window size, with
    minimize and close at its right. (Windows' own title bar
    wrote the title at the size of the screen's text and cut
    it off when the window was smaller.) Drag the window by
    its title bar as before.
  - The banner is the George Floyd mural: the whole picture
    across the full width of the window - sharp, never
    stretched and nothing cut off. Where the mural said "I CAN
    BREATHE NOW", "MAINSTREAM POLITICS / HOT TOPICS DEBATE CHAT
    CENTRAL" is sprayed on in graffiti: gold letters with a
    dark outline, a 3-D shadow and a few drips. "SAY OUR NAMES"
    at the top of the mural is painted out. The banner stands
    still now: the moving debate scene, its two timers and desk
    signs, the January 6 crowds and the news ticker are gone.
    It is taller than the old banner, so the window is too
    (1207 high at 100% with its title bar, 1811 at 150%);
    Window size, on Settings > General, makes the whole
    window smaller.
  - !ask answers whoever asked, in one short line: "Ann, your
    question is #2 in line." A question that isn't taken (too
    short, too long, all capitals, a link, or a second one from
    the same person) gets the reason: "Bob, your question
    wasn't taken - it needs at least 15 characters." The
    question itself still isn't posted.
  - !gong no longer posts one message per vote. The first vote
    is posted at once; the votes after it are named together, at
    most every 5 seconds ("Bob, Carol and Dee voted !gong - 2
    more !gong votes needed ..."), and the cut is posted at
    once. In a busy room that is about half as many posts, which
    is easier on a slow PC. The seconds are on Settings >
    Commands (!GONG); 0 = after every vote, the old way.
  - Settings > Commands has new rows for !reuters and !apnews -
    49 extra commands now.
  - README.md, COMMANDS.txt and HOW TO USE EVERY COMMAND.txt
    explain every command, and there are new pictures of every
    page with the new banner, of the news in the room and of
    the news settings.


WHAT IT DOES
--------------------------------------------------------------

PALTALK MIC TIMER 6.0 keeps a Paltalk voice room fair. It
watches who is on the mic, times each turn, warns people as time
runs out, and dots (restricts) anyone who goes over the limit.
It tells the room why, then takes the dot off a few seconds
later. It also shows the mic queue and lets your admins dot and
undot from the chat by typing !dot-nickname and !undot-nickname.

Dotting is Paltalk's Restrict option on a member's right-click
menu; Remove Restrictions undoes it. The timer uses both for
you.

  - Times whoever is on the mic and shows the mic queue.
  - Posts a time check, a final warning and a time's-up message
    in the room.
  - Dots people who go over the limit, explains why in the room,
    then removes the dot.
  - Keeps the mic queue in order and dots anyone who takes the
    mic out of turn, so the next person in line can talk.
  - Takes anybody it has dotted out of the mic queue on its own,
    so a dotted person never clogs up the line.
  - Runs full structured debates (Debate / Pair Mode): opening,
    rebuttal and closing rounds with ready-made presets, a 2v2
    tagteam mode, a chess-clock time-bank mode, a three-way
    Survivor Mode, !yield and prep time - on top of simple
    two-person pairing with !pair.
  - Lets the room pick the winner of every debate with !vote1 /
    !vote2, posts the live tally and keeps a leaderboard for
    each night.
  - Keeps Elo ratings and win streaks for the debaters: the
    audience vote records each result by itself (or an admin
    types !win), and anyone can look them up with !record,
    !top and !h2h.
  - Hype Points for everybody, earned by debating and voting
    and spent on sabotage during a debate turn: !shave (time
    off), !twist (a rule for the turn) and !ban (a banned
    word) - which the room can block with !shield. The room
    also scores each turn with !w / !l.
  - Crowd reactions (!fire / !cap) and quick lookups (!define /
    !wiki) for the room, and the latest news on war and politics
    from Reuters (!reuters) and AP (!apnews).
  - A Free mic switch turns the timer off for everyone: no time
    limit, no warnings, no dots. With it off, the mic queue is
    strict: only people in the queue may take the mic. Anyone
    who takes it without raising a hand first, or ahead of
    people who are still waiting, is dotted at once and told why
    in the room.
  - Lets admins dot and undot from the chat with !dot-nickname
    and !undot-nickname.
  - Posts a mic check if the person on the mic goes silent.
  - Can show a picture of your own (a GIF, PNG or JPG) in the
    top-right corner of the banner.
  - Puts the key words of its messages in bold with an emoji that
    fits (the emojis have an on/off switch), and checks that each
    line came out right in the room.
  - One small program. Nothing to install.


WHAT IS NEW IN 6.0
--------------------------------------------------------------

New and changed

  - A new look. Everything under the banner is black, with soft
    glowing words and outlined cards. The banner is the George
    Floyd mural: the whole picture across the full width of the
    window - sharp, never stretched and nothing cut off. Where
    the mural said "I CAN BREATHE NOW", "MAINSTREAM POLITICS /
    HOT TOPICS DEBATE CHAT CENTRAL" is sprayed on in graffiti:
    gold letters with a dark outline, a 3-D shadow and a few
    drips. "SAY OUR NAMES" at the top of the mural is painted
    out. The banner stands still. It is taller than the old
    one (the window is 1207 high at 100% with its title bar,
    1811 at 150%), and
    Window size (Settings > General) shrinks the whole window
    to 90, 80, 70 or 60%.
    Under it: the MIC QUEUE on the left, ON THE MIC in the
    middle, and a sidebar with a button for every page - Start,
    Activity, Speakers, each Settings page (General, Timing,
    Time's up, Admins, Messages, Commands, Debate) and Tools.
  - !reboot restarts the timer from the room - handy from your
    phone when you are away from the PC. It saves every setting,
    closes, opens again by itself and connects back to the same
    room. What the chat commands had set (!mode, !vibe, !grace,
    !topic, !auto-trim, !cooldown), the speaker stats and the
    speaker's time on the mic carry over. Settings > Commands has
    its on/off tick and the list of who may use it (empty = the
    admins).
  - The Top / Up / Down / Bottom / Remove buttons under the MIC
    QUEUE list use the same lettering as the sidebar.
  - A topic can clear itself. Minutes, hours or days at the end
    of !topic say how long it stays pinned - !topic Guns 30 min,
    !topic Guns 2 hours, !topic Guns 3 days - and when the time
    is up the timer posts "The pinned topic was cleared." A plain
    number or seconds is still each turn's time limit (!topic
    Guns 90); "2 min" now means how long the topic stays, not
    2-minute turns.
  - !topic no longer posts the topic each time somebody takes
    the mic (it spammed the room). It is posted again every 10
    minutes instead - 3 to 60 minutes, or only once, on
    Settings > Commands - and "!topic Guns every 15" sets it
    for one topic.
  - The topic is posted as "The Topic in the room is: Guns.
    Limit: 2 minutes." in place of "Topic: Guns. Limit: 2
    minutes." (only "The Topic in the room is" is bold).
  - New: the timed list from the room. !limit @name puts
    somebody on Settings > Admins, Personal time limits, with
    the room's limit; !change @name 5:00 sets their time; !add
    @name 60 and !subtract @name 60 give or take time, up to 1
    hour. !remove @name takes them off and !limit shows the
    list. Each change is saved and counts at once.
  - Clearer settings: every setting, message and command on the
    Settings pages was reworded to say plainly what it does. The
    three "seconds to let go / get back on" settings have their
    own names now (after time is up, after a lag or disconnect,
    in a debate), and !grace says it is the queue's no-show time.
    The three rules for taking the mic out of turn are together
    in one card on Settings > General, numbered 1 to 3. The queue
    upkeep (no-shows, taking dotted people out of the queue) is
    together on Settings > Timing. The two ways to make the
    messages stand out are together under "How the messages
    look", and the Commands page explains the commands that look
    alike (!pass/!bump, !freeze/!pause, !boost/!add,
    !mode/!vibe).
  - A Save button on every Settings page, General and Time's up
    included. Ticks, numbers and choices still save by
    themselves; Save writes everything at once, and the bar says
    when it was last saved. A change is no longer lost when
    Windows shuts down or signs out within a second of it, and a
    number box past its limits shows the number that was really
    saved once you click away.
  - "Who the crowd's !gong works on" on Settings > Commands -
    "Everybody, admins too" (the default) or "Everybody except
    admins". It replaces the old "!gong can target an admin too"
    tick and keeps whatever that tick was set to.
  - Only the most important words are bold now, and the rest of
    each message is plain: every nickname (a name's 's included -
    "tomhillbilly's mic"), the time warnings ("10 seconds left",
    "Time limit: 2 minutes 30 seconds", "dotted in 3 seconds",
    "the 2.5-minute limit"), the warnings ("time is up",
    "dotted", "wrap up"), "Nobody is on the mic", !gong, !encore,
    cooldown, and a short header at the start ("Topic pinned:",
    "Debate presets:"). The grace warning, the dot messages,
    !slap, !dot/!undot, Debate Mode and the pairings all look
    alike.
  - !topic: only "Topic pinned" is bold; the topic itself is
    posted exactly as it was typed.
  - A timer emoji after every time warning ("Time limit: 2
    minutes [timer]", "Paired: A and B, 60s [timer] each", "1
    minute 30 seconds [timer] left for Bob." - "left" stays
    plain - "the 2-minute limit [timer]"), a studio mic emoji
    after "next in line for the MIC" where it ends a sentence
    and a red dot after "dotted" ("Bob is next in line for the
    MIC [mic] Jumping The line gets you dotted [red dot]", "Bob
    was dotted [red dot] for going over the 2-minute limit
    [timer]"; not "couldn't be dotted"), a bell after "time is
    up" ("Bob, time is up [bell] Release the mic or you will be
    dotted [red dot] in 3 seconds.") and at the end of the final
    warning ("10 seconds [timer] left - please wrap up [bell]"),
    and a hook arrow in place of the period after "wait your
    turn" ("Bob was dotted [red dot] for taking the mic without
    being in the queue. Raise your hand and wait your turn
    [arrow]"). There is no period after an emoji the timer puts
    in, and eyes in front of "Nobody is on the mic to gong." and
    a target at the end of "... got slapped out of the room by
    Mod! [target]", and scissors in front of !cut in the timer's
    replies and in "Bob was [scissors] cut by Mod.", and a mic
    at the end of "Bob is not on the mic [mic]", and people
    right after "isn't in the room" ("Bob isn't in the room
    [people]"). Every other message the timer posts gets one
    emoji of its own that fits what it says: a green light on
    the Connected line and a wave on the Disconnected one, a
    tick when a dot or a cooldown comes off, a muted speaker
    after "no audio detected", a pushpin on a topic, pause and
    play on !freeze/!unfreeze, plus and minus on !boost/!trim, a
    ballot box on the !gong and !encore votes, crossed swords on
    a debate, a trophy when it is complete, a light bulb on a
    reply that shows how to type a command, a lock on "only
    admins can use", a warning sign when something couldn't be
    done, and so on. A message that already has an emoji gets no
    more, and a message you wrote yourself gets one only where
    it says something the timer knows. Like the bold letters,
    they are only there while they are on, and a line with an
    emoji is typed into the room's own text box like a bold one
    (the bot's hidden box would drop the emoji).
  - An on/off switch for the emojis on Settings > General: "Put
    emojis in the timer's messages" (on to start with). Switched
    off, the room sees no emoji at all in anything the timer
    posts - not even one typed into a message on Settings >
    Messages or into a !topic - every sentence keeps its period,
    and the bold words stay just the same. It takes effect with
    the next message.
  - The "next in line" message is now "Bob is next in line for
    the MIC. Jumping The line gets you dotted." A saved one still
    in the old default wording takes the new one; one you wrote
    yourself is kept.
  - Every announcement is ONE message, never several in a row, so
    the room isn't spammed. Paltalk refuses a message that is too
    long ("Something went wrong - Unexpected error (rc-2605)"),
    so it never reaches the room: one longer than 300 characters
    is cut short at a word, with "..." on the end. !presets is
    one short message too, with only the preset names bold.
  - The timer checks that the lines it types come out right in
    the room. Once in a while Paltalk sent a line with bold
    letters or emoji as a row of one symbol (a row of arrows, one
    for every letter) instead of the words. The timer reads the
    room's chat after each such line; if a row like that shows up
    under the timer's own name, as long as the line it just
    typed, and the real line doesn't follow, the line is sent
    once more in plain letters, and the next 2 minutes of lines
    go out in plain letters (10 minutes if it happens again soon
    after). A line is never sent again twice, never just because
    it wasn't seen in the chat, never for anybody else's message,
    and never more than 3 lines in 10 minutes.
  - An ignore list on Settings > Commands. The timer does
    nothing about any command typed by the people on it - no
    answer, no error - though they are still timed, dotted and
    queued like everybody else. Put @ in front of each nickname,
    one per line (@Big Mike), so a nickname with spaces in it is
    read whole; several on one line work too. A tick turns the
    list on and off without emptying it.
  - !factcheck always says what happened. When no fact-checker
    has published a verdict yet, it says so. When the lookup
    can't be done it says why: Google turned the key down (an
    admin can check it on Settings > Commands), Google is busy
    (try again in a minute), or Google couldn't be reached. A
    magnifying glass goes in front of every fact-check line.
  - The question now goes after an @, so a long one is read
    whole: !fc @is the earth flat, !search ap @moon landing,
    !define @filibuster, !wiki @Electoral College. Everything
    after the @ is the question - words like "compare" or "vs"
    in it are never mistaken for a way of asking - up to one
    message long (!define / !wiki: 250 letters). Without the
    @, the bot answers with the format (like "!factcheck needs
    @ in front of the question, like !fc @is the earth flat")
    and looks nothing up. !sites, !fc sites, !search sites,
    !fc stats, !fc reload and !fc img link need no @.
  - !factcheck (or !fc) does more, and never floods the room:
      !fc @question - three fact-checkers' verdicts side by
        side (1 to 6 - Settings > Commands), all in ONE message
      !fc compare @question - up to six, as many as fit
      !fc vs snopes politifact @question - two head to head
      !search ap @question - one fact-checker only, like
        !search reuters @election fraud, !search usatoday
        @vaccines or !search cnn @question (!fc --site ap
        @question works too; so does a web address: !search
        maldita.es @question)
      !fc img picture-link - a check of a picture
      !sites (or !fc sites) - the site shortcuts
      !fc stats / !fc reload - admins only: how many answers
        came from memory and from Google / forget them all
    Each person waits 30 seconds between fact-checks, and any
    two in the room are 3 seconds apart. Somebody who asks
    again too soon is told once how long is left ("you're on a
    !factcheck cooldown - you can use it again in 20
    seconds"); every try after that is ignored without a word,
    so nobody can flood the room (the Activity tab notes it).
    Admins don't wait. The same
    question asked again - in any word order - is answered at
    once from memory with [cached] on the end, without asking
    Google: a verdict for 24 hours, "nothing published yet"
    for an hour. They are kept in factcheck_cache.json, so they
    outlast closing the timer. All of it is set in the
    !FACTCHECK card of Settings > Commands: who can use it
    (admins only, the default, or everybody in the room, admins
    too), the waits, how many fact-checkers, how long answers
    are remembered and the site shortcuts (ap = apnews.com, one
    per line). It still needs the free Fact Check Tools key
    there.
  - !sites posts every fact-check site shortcut in one message
    (ap, reuters, usatoday, snopes, ...), so people know what
    they can use with !search ap @question. After it is posted
    it can't be posted again for 2 minutes - one cooldown for
    the whole room, so the long list isn't posted over and
    over. The first person who tries sooner is told why and
    how long is left ("the fact-check sites were posted 1
    minute ago (scroll up). To stop spam, !sites works once
    every 2 minutes - admins aren't affected, but everyone else
    is, so it won't answer anyone but admins until it can be
    used again in 1 minute"); after that it answers only
    admins until the cooldown is over. !fc sites
    and !search sites post the same list and share the
    cooldown. The !SITES card of Settings > Commands sets who
    can use it (everybody in the room, admins too, the
    default - or admins only), how long the cooldown is (in
    minutes and seconds; 0 and 0 = none), one cooldown for the
    room or one for each person, whether the first early try
    is told, and whether admins wait (by default they don't:
    an admin's !sites is posted at once and starts no
    cooldown - only a list posted by somebody who isn't an
    admin starts it, for everybody who isn't an admin).
  - Audience voting. In the closing minutes of every debate the
    room picks the winner with !vote1 or !vote2; the debaters
    can't vote. The timer posts the live tally, names the
    winner a minute after the debate ends, and keeps tonight's
    leaderboard: !scoreboard posts it (!scorebored works too).
    Every night's leaderboard is kept. An admin can also open a
    vote between any two people: !voting @Name1 @Name2.
  - The time bank is a real chess clock now (!timebank @A @B 5):
    each debater's clock runs only while they are on the mic,
    so they pass it back and forth as often as they like. At
    0:00 they are muted for the rest of the match.
  - !yield: the speaker hands the rest of their turn to the
    other side at once - "Alice yields! Bob, you're on the
    spot".
  - Survivor Mode (!survivor @A @B @C): three debaters, two
    rounds, then the room votes one off with !boot, and the
    last two debate for the win. Ties get 30-second pleas and a
    sudden-death vote; an admin can settle one with !tiebreak.
  - Courtroom Mode (!court @Plaintiff @Defendant [Topic]):
    opening statements, cross-examination turns, then the
    room is the jury - !guilty or !innocent, with every mic
    locked - and the verdict. A tied jury goes to the room's
    !fire minus !cap. A judge (!judge @Name) can stop the
    clock with !objection and rule !overruled or !sustained.
  - Room lines say who did what: "Alice had 10 seconds taken
    off by Mod - 1:55 left.", "Alice was cut by Mod.", "Alice:
    1 cap - 2 more for EARLY DOUBT (by Mod)".
  - !help lists every command the person may use (an admin
    gets every command there is), a few lines of them.
  - !bet reads a time like a clock, the way the room does:
    !bet 150 is 1:50, !bet 145 is 1:45 and !bet 300 is 3:00
    (!bet 1:50 and !bet 1.50 work too; one or two digits are
    seconds, like !bet 45, and !bet 150s is 150 seconds). The
    result shows every guess the same way, with how far off
    the winner was: "ZiP ZaP guessed closest to Zer0's 2:08
    (guessed 1:50, 18 seconds off)! Other guesses: SodaDaPimp
    1:45." A tie names everybody tied.
  - !help and !commands are now for admins only: anybody else
    is told "only admins can use !help" (now and then, never a
    flood) and nothing is listed. The judge of a court case
    still gets the judge's line from !adminhelp. Untick Admin
    only next to !help on Settings > Commands to open them to
    everyone again.
  - The Hot Seat (!hotseat @Host [topic], or !gauntlet): one
    host holds the mic for 10 minutes against every challenger
    who types !join, 1:30 each. After each turn the room votes
    !stump or !survived (a tie goes to the host). A called
    challenger who doesn't show is skipped, one who keeps
    talking after the time is dotted, and the end names the
    giant slayers. !tophotseat lists the best of them.
  - The Swing Meter (!swing @Pro @Con [topic]): the room votes
    !pro, !con or !undecided before the debate and again after
    it, and whoever moved the room more wins. During it the
    room can !sway A or !sway B. !topswing lists the TOP
    PERSUADERS. Both records show on !record.
  - The Audience Q&A queue: !ask your question puts it in line
    (the asker is told their place, or why it wasn't taken),
    and an admin posts the next one with !nextq, naming both
    debaters. !peekq, !delq 2 and !clearq look after the line.
    Short, long, all-capitals and link questions aren't taken.
  - !chess @A @B [minutes] [topic]: the chess-clock time bank
    with a topic. !team @A1 @A2 @B1 @B2 [topic] sets up a 2v2
    tagteam in one go, and !tag hands the rest of the turn to
    the speaker's partner. !stopchess and !stopteam call them
    off.
  - !help hotseat, !help swing, !help qa, !help chess and !help
    tagteam each post that mode's commands in one line.
  - !selftest (admin): a scratch copy of the timer plays every
    new mode against a pretend room and the room is told how
    many checks passed - nothing in the real room is touched.
  - !reuters and !apnews post the newest Reuters or AP stories
    on wars and on politics in one message - only when somebody
    types them, never by themselves (!reuters war or !apnews
    politics for one kind). After an answer, everybody who
    isn't an admin waits 10 minutes (3 to 60 - Settings >
    Commands) before that command works again; admins never
    wait, and their answers start no cooldown.
  - !gong names the votes after the first one together, at
    most every 5 seconds, instead of posting one message per
    vote.
  - Crowd reactions: while somebody is on the mic the room
    reacts with !fire and !cap - one vote each per person on
    the mic, and a fresh vote once they let go of the mic.
    After each vote the room sees how many more the next
    message needs; the messages come at 3, 6 and 10 ("3 users
    gave FIRE to @Alice", "ON FIRE", "UNSTOPPABLE"), and each
    turn ends with its recap: "Turn Recap for @Alice: 4 Fires
    | 1 Cap". Extras, each with its own tick: FIRE BONUS (+10
    seconds at 8 fires), MIC SHIELD (at 10 fires the crowd
    can't cut the speaker), CAP PENALTY (-10 seconds at 8
    caps) and RECEIPT CHECK (at 10 caps). At !cap's Tier 3,
    AUTO-DOT dots the speaker for 15 seconds ("AUTO-DOT:
    @Alice has been muted for 15s!") - never an admin or the
    debate's moderator. Admins can change the tiers from the
    room with !setfire and !setcap, and switch AUTO-DOT with
    !autodot on / !autodot off.
    Each has its own row on Settings > Commands, with an On box
    and an Admin only box (ticked = admins only, unticked =
    everyone), and its own settings higher up the page.
  - !define and !wiki post a quick definition or a short,
    neutral Wikipedia summary, so a debate doesn't stall over
    what a word means. After using either one, each person
    waits 2 minutes before using them again. The answer ends
    with a note like (Alice: !define / !wiki cooldown 2
    minutes), and somebody who tries sooner is told how long
    is left. The !DEFINE / !WIKI card of Settings > Commands
    sets who can use them (everybody in the room, admins too,
    the default - or admins only), the cooldown, the note and
    whether admins wait.
  - Elo ratings, Hype Points and sabotage. Every debater has
    an Elo rating (everybody starts at 1000) and a win streak;
    a one-on-one debate's audience vote records the result by
    itself, in the vote's own message, or an admin types !win
    @winner @loser. !record (or !stats), !top and !h2h look
    them up. Hype Points come from debating and voting and pay
    for sabotage on the speaker's turn - !shave, !twist and
    !ban word - which the room can block with !shield. The
    room scores each turn with !w / !l. !debate @A @B and
    !blitz @A @B start a three-round debate at once; !end
    finishes it and counts the vote, !cancel calls it off.
    Every number has its own box on Settings > Debate, and
    each command its own row on Settings > Commands.

Fixed

  - A debate turn's announcement ("[Opening] Big Mike - 3:00")
    put only the first word of a name with a space in bold. The
    whole name is bold now.
  - When the timer's Paltalk dropped out of the room and joined
    it again, the timer repeated old posts one after another
    ("Topic pinned ...", "Nobody is on the mic to gong."). On
    joining again, Paltalk can put the room's earlier chat back
    into the chat, and the timer took the old commands in it
    (!topic, !gong and the rest) for new ones. Now chat that
    Paltalk puts back is never acted on, and the Activity tab
    says so. Commands typed once the timer is back still work.
  - !factcheck posts came out broken. Google sometimes hands
    over a verdict as a scrap of web page cut off in the middle
    of a link (`Many of those who <a href="https://apnews`),
    and a long line was cut so its link went nowhere. Now the
    web page bits are taken out, and `&amp;`, `&#8217;` and the
    like become the letters they stand for. A verdict that was
    cut off is left out and the fact-checker's headline is said
    instead. Every fact-check is ONE message: the claim and the
    headline are shortened at a word as needed, so the link to
    the article is always there whole and works.
  - Chat commands - !topic above all - were sometimes not seen at
    all. The timer reads the room's chat text, and it guessed how
    that text was stored from its oldest lines. Once those were
    the timer's own bold-letter posts, the guess went wrong and
    the whole chat came back as one letter, so nothing anybody
    typed was noticed until those lines scrolled away. The text
    is now read the way Windows hands it over, with no guessing.
    Long topics with spaces and punctuation work (!topic what do
    you think about this? yes/no), up to 400 letters.
  - Paltalk refused long messages with "Unexpected error (rc
    2505)" when a letter style was on. Look-alike letters count
    double to Paltalk, and every letter of the line was swapped.
    Now only the START of each message is styled: the person's
    name ("Alice has the mic."), or a tag and the name after it
    ("[TIMER] Alice ..."), or else the first word or two ("You
    must have ..."). The rest is plain.
  - The bold start of every message. "Ask Paltalk to show the
    start of each message bold, bigger and red" never reached the
    room: Paltalk sends a line the moment the timer hands it
    over, as plain text, before any formatting could be put on
    it. That box is now "Make the start of every message, and
    every nickname in it, bold", and it uses the bold letters
    that do show - on every message the timer posts, command
    answers included, with no need to pick a letter style. Every
    nickname in a message is bold too, not only one at the start
    ("Ann voted !gong - 4 more !gong votes needed to cut
    SodaDaPimp off the mic",
    "Created By SodaDaPimp"). A message you were typing in the
    room is put back afterwards, and the window you were in comes
    back to the front. If the room can't be brought forward, the
    message still goes out in plain letters instead of not at
    all.
  - "!topic clear" (or off, unpin, remove) pinned a topic called
    "clear". It takes the topic down now, like !topic on its own.
  - Somebody dotted for going over the time was sometimes never
    undotted, though the timer posted "your dot has been
    removed" - mostly people with a hand up (in the Mic Queue).
    Paltalk's menu for them has extra lines in it, and the timer
    read the wrong line, so it thought the dot was already off
    or clicked the wrong entry. It now reads the menu's first
    entry (Restrict / Remove Restrictions) itself, wherever the
    other lines are.
  - The timer never gives up taking its own dot off while it is
    in the room. It keeps trying (every minute, then every 5
    minutes after half an hour) and says in the Activity tab when
    it needs a hand. It no longer posts "your dot has been
    removed" while the dot is still on.
  - A time's-up dot that Paltalk answered late (the timer thought
    it failed, but it went through) still comes off. An admin's
    own dot is still left alone.
  - Somebody who was dotted and then left the room was searched
    for again and again: the timer opened Paltalk's member search
    for them every minute for as long as it ran, and said it
    couldn't undot them each time. Now, once Paltalk says they
    left the chat room, or two looks in a row find nobody by that
    name, the timer stops looking. Their dot comes off the moment
    they are back: it sees them come into the room (Paltalk's
    "joined the chat room" line, or their name in the room's
    list, which it only reads - nothing is clicked or typed),
    type in the chat, raise a hand or take the mic. Closing the
    timer doesn't search for them either; their dot is written
    down and comes off when the timer next sees them.
  - The bar at the bottom of the Settings pages says "Not saved
    yet - press Save." in full (the old wording was cut off).
  - Every chat command was checked one by one, and everything
    that was found wrong was put right. The main points:
      - Nobody can make the timer act on somebody else's word by
        typing a line that looks like an admin's message, in a room
        whose chat puts each nickname on a line of its own.
      - Nicknames of more than one word are read in full wherever a
        command takes a name; times can be typed as 60 seconds, 2 min
        or 1:30; and a command that can't be understood is answered
        in the room instead of doing something else.
      - Two people who aren't admins need an admin's !accept before
        they are paired up (Settings > Debate turns that off).
      - !freeze, !boost, !dock, !cut, !snipe, !hold, !gong, !topic
        and !cooldown count time correctly in every case, and a
        debate's clock is paused and resumed correctly.
      - Connecting again starts clean, and saving your settings no
        longer undoes a !mode, !vibe or !grace.
      - The "!dot" tick only switches !dot and !undot, not every
        command.
      - The same person can't flood the room with commands.
      - The timer only ever types or clicks in the room it is
        connected to. If that room is closed it does nothing at
        all (it used to type in another Paltalk window), says so
        once in the Activity tab, and carries on by itself when
        the room is opened again.
      - It never presses Enter while another program is in front.
      - Time in which the room couldn't be read (longer than 15
        seconds) counts for nobody: nobody is dotted or taken out
        of the queue for it, and a debate's clock waits.
      - Connecting again no longer dots whoever is already
        talking for not being in the queue.
      - A pairing or a debate ends by itself when one of its
        people has been out of the room for a minute.
      - Numbers typed into config.json by hand are kept inside
        the same limits as in the window.
      - Raising your hand no longer gets anybody touched. The
        timer used to search for whoever joined the queue and open
        their right-click menu (the one with Restrict at the top),
        again every few seconds, to see whether they were already
        restricted. It took the mouse, it looked exactly like being
        dotted for joining the queue, and it misread the menu of
        everybody in the queue ("Mic Queue" was taken for "Remove
        Restrictions"), so it took them out of the queue. Now it
        never opens anybody's menu for a raised hand: only people
        the timer has dotted itself, while the dot is on, are taken
        out of the queue.
      - Dotting or undotting somebody who is in the queue clicks
        Restrict / Remove Restrictions again, not "Mic Queue".
      - "Somebody takes the mic without being in the queue" (Dot
        them / Leave them alone) now works every time. It used to be skipped whenever anybody
        else - even an admin sitting on a silent mic - was on the
        mic, because the talking-over switch took over. That
        switch now only covers people who are in the queue;
        somebody who never raised a hand is always handled by your
        choice.
      - The talking-over box on Settings > General was a double
        negative ("Don't dot people for grabbing the mic while
        somebody else is talking"), so unticking it to stop dots
        turned them ON. It now reads "Dot people who grab the mic
        while somebody else is talking": ticked = dotted, unticked
        (the default) = left alone, like every other box.
  - !pass typed by an admin who isn't speaking now says who moved
    the person up ("Boss moved Bo to the front of the line")
    instead of naming the speaker as if they had passed the mic.
  - !unpair (or !up) now clears a !team side that was set up for
    a tagteam that never started.
  - !pair @Name1 @Name2 @Name3 180 works: a third @name with no
    "mod" in front of it is the moderator. It used to be refused.
  - "Bob was dotted" and "Bob, your dot has been removed"
    sometimes never showed in the room, while the dot itself went
    on and came off. To dot or undot somebody the timer types
    their name into Paltalk's member search box, and the keyboard
    could still be there when the next line was typed into the
    room: the Enter went to the search box, the line stayed in
    the room's text box, and the next post replaced it. Now the
    timer checks that Paltalk really took each line (the box
    empties); if it didn't, it clicks the room's text box and
    presses Enter once more, and a line that still won't go is
    never called sent. "Your dot has been removed" also waits
    until 3 seconds after the timer's last line, so it never
    comes in one burst with "was dotted" and "next in line", and
    it is tried again if it couldn't be posted. The room is now
    told about every dot the timer takes off - also a dot left
    over from before a restart, or one from a dot try that said
    it failed but went through - but never about one that was
    already off.

Removed

  - The moving banner: the debate scene with its two timers and
    the NOW SPEAKING signs on the desks, the January 6 crowds at
    the Capitol, the painter and the news ticker. The banner is
    now the George Floyd mural (see New and changed).
  - Gemini. !factcheck only looks a claim up in Google's Fact
    Check Tools now: a verdict a real fact-checker (PolitiFact,
    Snopes, AP, ...) has published, with the link to it. The
    Gemini key box and the two !factcheck ticks are gone from
    Settings > Commands; the Fact Check Tools key box stays. A
    Gemini key left in an old config.json is ignored.
  - The Soundboard tab and every sound. The timer plays no sounds
    at all any more: no pop, beeps, bell, double ding, chime or
    buzzer, on your speakers or in the room. In a room where one
    person talks at a time, a sound could only reach the room by
    taking the mic from whoever was talking, so the sounds are
    gone - and with them the Settings > Sounds page (Sounds ON,
    the volume, the audio output for the room, which sound plays
    for which event), taking the mic to play a sound, your own
    .wav sounds and the sounds folder, the Tick-tock and Horse
    race caller sounds and Windows' race-caller voice, and the
    Tools buttons that were only there for them (Test the mic,
    Find the mic button, Teach it the mic button, Forget the
    taught spot). The bell and the other emoji in the room's
    messages are only pictures in the chat. Sound settings left
    in an old config.json are ignored, and a sounds folder left
    from an older version can be deleted.
  - The choice "Dot them, but keep timing" for somebody who takes
    the mic without being in the queue. A dotted person can't use
    the mic, so there was nothing left to time. The choice is now
    Dot them or Leave them alone; if your config.json still has
    the old choice, it is read as Dot them.
  - !rules is gone, with its "Room rules" box on Settings >
    Messages. Typing !rules in the room does nothing now.
  - The built-in poster in the top-right corner of the banner
    (the old graffiti artwork). The corner now shows just the
    banner, unless you choose a picture of your own on Settings >
    General. "Remove my picture" takes yours off again (it
    replaces "Use the built-in poster"), and "Show the poster in
    the banner" is now called "Show your own picture in the
    banner".

Tests: 964 automated tests pass.

WHAT IS NEW IN 5.1
--------------------------------------------------------------

These came out in the 5.0 download.

  - New: Debate / Pair Mode. A full, structured debate format on
    top of !pair - opening statements, rebuttal rounds and closing
    statements, with six ready-made presets (classic, rapid,
    crossex, chess, deepdive, tagteam) so you don't have to time
    anything by hand, plus a free-form custom timing option
    ("120/60/30"). Comes with its own commands: !challenge (send
    someone a direct debate invite), !team (set up a 2v2 tagteam
    match), !startpair, !next (and the short alias !n), !swap
    (flip turn order), !pause/!resume, !add/!sub, !prep (one-time
    prep time per side), !pairstatus, !presets, and the short
    aliases !p = !pair and !up = !unpair. It has its own Settings
    page (Settings > Debate) so it never mixes up General, Timing,
    Admins, Messages or Commands, and plain !pair / !pairme /
    !accept / !decline keep working exactly as they always did,
    with or without Debate Mode turned on. See "Debate / Pair
    Mode" below for the full write-up, or HOW TO USE EVERY
    COMMAND.txt for a plain-English walkthrough of every command
    in the program.
  - New: !pairme, !accept, !decline and !pairlock. Anyone (not
    just admins) can ask to be paired with someone using !pairme;
    the other person has two minutes to !accept or !decline.
    !pairlock keeps the same two people paired turn after turn
    instead of the pairing ending after one turn each.
  - New: restricted people are swept out of the Mic Queue
    automatically. If anyone sitting in the queue is already
    dotted/restricted - whether this timer dotted them, an admin
    did it by hand, or they were restricted before the timer even
    connected - they're quietly taken out of the queue on their
    own, since a restricted person can't legitimately be given the
    mic anyway. Nothing to type for this; it just watches. Turn it
    off on Settings > Timing ("Take dotted people out of the mic
    queue") if you ever want a restricted person to keep their
    place in line.
  - Fixed: that check now always gets its answer on the first
    look. Right after the queue changes (someone just raised their
    hand), the very first click to open the member search could
    occasionally land before Paltalk's window had fully taken
    focus and get lost, making the check silently wait for the
    next pass several seconds later. It now retries that one click
    partway through the wait instead of giving up.
  - Fixed: the restriction check can no longer slow anything else
    down. It now always runs dead last in the timer's internal
    checklist, after every real dot, undot and mic hand-off for
    that moment - so it only ever uses spare time, and it can never
    be the reason a real dot, undot, or taking/releasing the mic
    has to wait.
  - Fixed: !encore could go completely silent. Its vote window was
    only 5 seconds, tight enough that a vote typed a little late -
    normal chat lag, or people reacting to a turn just ending -
    missed it with no feedback at all. The window is now 15
    seconds, and a vote cast after it closes is told so in the
    room instead of nothing happening.
  - New: a plain-English command guide. HOW TO USE EVERY
    COMMAND.txt walks through every single command in the program
    - what it does, who can use it, and a ready-to-copy example -
    for anyone who finds COMMANDS.txt's quick-reference style a
    little too dense.
  - Changed: grabbing the mic while somebody else is talking is no
    longer, by itself, a reason to dot anybody - whether they were
    never in the queue, further back in line, or genuinely next in
    line with nobody ahead of them. They're just timed like
    everyone else from the moment they take the mic, and dotted
    only if they go over their own limit, the same as any other
    turn. Jumping the line or taking the mic without being queued
    is still dotted as before whenever the mic happens to be free.
    New switch for this on Settings > General ("Don't dot people
    for grabbing the mic while somebody else is talking") - on by
    default, so you can go back to the old, strict behaviour any
    time by unticking it.
  - Tests: 601 automated tests now pass (around 50 of them new,
    covering every Debate Mode preset, command and alias, plus the
    restricted-queue-removal feature), with no regressions
    anywhere else.

WHAT IS NEW IN 5.0
--------------------------------------------------------------

New in this release

  - New: !factcheck. Type !factcheck followed by @ and a
    question or claim and the bot looks it up in real, published
    fact-checks (Google's Fact Check Tools), then posts the
    verdict back in the room. It needs a free API key in the
    box on Settings > Commands. See COMMANDS.txt for the
    step-by-step setup.
  - Fixed: !gong could "get stuck" - votes against whoever was
    speaking could sit around and then wrongly land on the next
    person to take the mic once a 5th vote trickled in after the
    swap. Votes are now cleared the moment somebody new takes
    the mic, so a !gong vote only ever counts against the person
    it was actually cast on.
  - Fixed: !bet silently did nothing while an admin was the one
    talking (an internal lookup left admins out by default,
    the same way the timer leaves them out of auto-timing). !bet
    now works on an admin's turn too, the same as !cut and !gong
    already did.
  - Fixed: the same lookup bug also meant !pass, !boost, !dock
    and !clock could wrongly report "nobody is on the mic" while
    an admin (or someone with an untimed name colour) was
    actually speaking. All four now work correctly in that case.
  - Tests: 534 automated tests now pass (34 of them new, for
    !factcheck and these fixes), with no regressions anywhere
    else.

WHAT IS NEW IN 4.0
--------------------------------------------------------------

New in this release

  - Fixed: people dotted by mistake. Before somebody is dotted
    for taking the mic without being in the queue, the timer
    reads the room once more; if the person is already gone it
    was a misread and nobody is dotted. Every queue dot is
    logged with the queue and who was on the mic at that moment.
    If Paltalk's raised-hand flag can't be believed, nobody is
    dotted for not being in the queue until it can. A person who
    raised a hand while away starts a fresh turn.
  - Fixed: a dot that was not taken off. After every undot the
    timer looks at the person's menu again and undots again if
    the dot still shows. It clicks a row in Paltalk's member
    search only when it is that person's whole nickname, and
    leaves a dot an admin made by hand alone.
  - New: personal time limits (Settings > Admins): "BigMike =
    5:00" gives a person their own limit; the warning, bell, dot
    and messages follow it.
  - New: admins who are still timed: they can use !dot-name and
    !undot-name but are timed like everybody else.
  - New: the Dot list: people who stay dotted. The timer dots
    them the moment it sees them undotted, never takes the dot
    off, does not time or announce them, and works in Free mic
    too.
  - New: what to do with somebody who takes the mic without
    being in the queue (Settings > Time & queue): dot them,
    leave them alone (timed like everybody else), or dot them
    but keep timing.
  - New: bold text (Settings > General) and a graffiti banner
    and gritty window.
  - New: error_log.txt. Every problem the program catches and
    carries on from is written, with the time, to error_log.txt
    in the logs folder (Tools > Open logs folder). The same
    problem is written the first three times and then at the
    10th, 100th, 1000th time, so the file stays small. "Tools >
    Run diagnostics" lists the latest ones as well.
  - A missing or damaged config.json can't stop the program any
    more. A missing file is made at once; a damaged one is
    replaced with a fresh one and a copy is kept as
    config.json.damaged-DATE-TIME (the newest five). Admin names
    are saved as you change them and are still there after a
    restart.
  - A busy sound device can't freeze or crash the program. The
    Test and soundboard buttons play on a helper thread, a sound
    that can't play only shows a short message, and the problem
    goes to error_log.txt.
  - If Paltalk is closed, minimised or changes its window, the
    timer says so once, keeps running and says "Reading the room
    again" when Paltalk is back.
  - 500 automated tests, including one for each of the five
    checks (Admin name after a restart, Test Sound, hooking onto
    the room, the timer starting and stopping on the mic,
    Auto-Dot at 00:00).
  - Fixed: the MIC QUEUE now follows moves you make by hand in
    Paltalk. Before, Paltalk showed the new order after you
    moved somebody up, down, to the top or to the bottom, but
    the timer's list kept the old order. Now the timer looks at
    the Mic Queue on the screen every second or two and puts its
    own list in the same order, so its numbers are the same as
    Paltalk's. It reads the small queue number Paltalk draws in
    front of each nickname, because the rows can stay where they
    were for a moment after a move. Paltalk does not let other
    programs read the nicknames in the queue, so the timer
    learns what each nickname looks like; when two or more
    people are in the queue together from the start it uses
    Paltalk's member search once for each of them to learn that
    (you may see the mouse move for a second or two). Keep the
    Paltalk room window open and not covered by another window.
    If the order does not follow, run Tools > Run diagnostics
    and read the "Mic Queue" section (see Troubleshooting).
  - Move people up and down in the Mic Queue. Click a name in
    the MIC QUEUE list, then press Top, Up, Down, Bottom or
    Remove under the list. The timer does it for you through
    Paltalk's own right-click > Mic Queue menu.
  - The timer's queue follows every move. The person you send to
    the top is first in line and is never dotted for taking the
    mic first. Moving somebody from the bottom to #1 is the one
    way to put them first without waiting. Everybody else must
    wait their turn.
  - Remove takes somebody out of the queue. If they then take
    the mic they are dotted, because they are not in the queue.
  - Nobody can talk over a speaker any more. Somebody who takes
    the mic while another person is on it is dotted, even the
    person who is first in line. The dot comes off by itself and
    the room is told who was talking. The timer looks twice,
    half a second apart, so a normal hand-over never gets the
    next speaker dotted.
  - The strict queue rule was checked in every case: somebody
    who takes the mic without being in the queue, or ahead of
    people still waiting, is dotted, also while somebody else is
    talking. The person at #1 or a person you moved to #1 may
    take a free mic, admins are never dotted, and somebody who
    was already on the mic when you pressed Connect is never
    dotted for it.
  - Careful with Paltalk's menu: before the timer clicks
    anything in the Mic Queue menu it checks, from a picture of
    the screen, that it really is that menu. If it is not, it
    clicks nothing and tells you in the Activity tab. It never
    guesses between two people with the same name.
  - The buttons only switch on when they make sense, and the
    help text and tour in the program were brought up to date.
  - Good to know: the timer follows moves you make by hand in
    Paltalk's own Mic Queue from how the queue looks on the
    screen, so keep the Paltalk room window open and not covered
    by another window.
  - The queue work was covered by 439 automated tests, including
    a check of 300 random rooms against an independent copy of
    the queue rules.

Everything new in 4.0

  - An animated poster in the banner: a rounded poster card in
    the top-right corner of the banner plays a waving American
    flag at the GIF's own speed. Click it to skip ahead, or
    switch it off in Settings > General.
  - Your own picture: use a GIF, PNG or JPG as the banner
    poster. Press "Choose your own picture..." in Settings >
    General, or just drag a picture file onto the window. An
    animated GIF plays at its own speed. The card resizes to fit
    your picture, and "Use the built-in poster" puts the
    original back.
  - A gritty window: a brick wall with rusty steel panels, a
    control strip with a live TEST MODE / LIVE badge, a guide
    line that always says what to do next, hard-edged speaker
    cards, buttons and tabs, spray-yellow highlights, and the
    same careful spacing everywhere. It shrinks itself to fit
    small screens and high Windows scaling.
  - A Start tab for new users: five steps that tick themselves
    off, each with a button that does it for you, plus a short
    "How it works" and "Where do I find things?" guide.
  - Settings on six pages: General, Time & queue, Time's up,
    Admins, Messages and Sounds, each in cards with a plain
    explanation. Changes save as you make them; only the text
    boxes use the Save button at the bottom. Nothing is listed
    twice any more: the old "explain why", "say so", "grace
    period" and "read nickname colours" ticks are gone (leave a
    message empty to say nothing, set the grace to 0 for no
    grace, leave the colour list empty to skip colours). Your
    old config.json is converted automatically and keeps working
    the way it did.
  - Sounds go out on your real mic: with Take the mic ticked,
    every warning, bell and soundboard button takes the mic when
    it happens, plays into the room and lets go. Choose click,
    hold or automatic. A sound that is not enabled for the room
    never touches the mic.
  - A strict mic queue: only people in the queue may take the
    mic, one at a time. Anyone who takes it without raising a
    hand first, or while somebody else is talking, is dotted and
    the room is told why. A person who was already on the mic
    when you connected is never dotted for it. There is nothing
    to choose any more: the "No jumping the line" and "Only
    people in the queue" options are gone.
  - Free mic: one switch at the top of Settings > Time & queue
    turns the timer off for everyone: no time limit, no
    warnings, no dots.
  - Queue jumpers are dotted: the timer keeps the mic queue in
    order. Anyone who takes the mic ahead of people still
    waiting is dotted, and the room is told who is next. Admins
    are exempt, and a person who walks away from the front of
    the queue loses their turn after 2 minutes (adjustable). The
    Speakers tab has a new Jumped column.
  - Faster dots: the timer checks the room four times a second,
    a dot goes before anything else, and it no longer waits for
    an undot, a sound or the mic button. The Activity tab shows
    how long each dot took.
  - Shorter messages: every message the timer posts is one short
    line, and the extra thank-you sentence is gone. A message
    you wrote yourself is kept as you wrote it (minus that
    sentence).
  - Built to keep running: a problem inside the program no
    longer takes it down - it is written to crash.log and the
    timer carries on. Only one copy runs at a time, closing the
    window never leaves an invisible copy running, and the timer
    never holds your mic for more than a minute and a half at a
    time, however many sounds pile up.
  - Two new sounds for the final warning: "Tick-tock" (10 or 5
    seconds of a ticking clock that speeds up) and "Horse race
    caller" (hoofbeats, crowd and a spoken race call made with
    Windows' own voice). Pick them in Settings > Sounds or press
    them on the Soundboard.
  - Fewer surprises: a speaker who drops off the mic list while
    a sound plays keeps their timer, and the room is not told
    twice that someone has taken the mic.
  - No false "dot didn't work" warnings: the timer only warns
    when a person is still on the mic list several seconds after
    being dotted. If the dot worked and they left the list, you
    hear nothing. The red bar also clears itself.
  - Dark all the way: every scroll bar matches the window, the
    Speakers and queue tables stay clean and say what they are
    waiting for when they are empty, and the window keeps its
    layout when you drag it to a screen with different Windows
    scaling.
  - One name everywhere: the program, the window, the file
    properties and the exe are all called PALTALK MIC TIMER 4.0
    Created by SodaDaPimp.


WHAT YOU NEED
--------------------------------------------------------------

  - A Windows 10 or 11 PC.
  - The Paltalk desktop app, signed in and with your room open.
  - Admin or owner rights in the room. The timer dots people the
    same way you do (it right-clicks their name in Paltalk), so
    it needs your permissions.


QUICK START
--------------------------------------------------------------

The timer starts in TEST MODE. Nothing is dotted, posted or
clicked while it is on; the Activity tab only shows what the
timer would do. That makes it safe to look around first.

The program opens on the Start tab. It lists five steps, top to
bottom. Each step ticks itself off when it is done, the red one
is what to do next, and every step has a button that does it for
you or takes you to the right page. The line under the banner
always says what to do next, too.

  1. Open Paltalk and join your room as an admin.

  2. Put PALTALK MIC TIMER 6.0 Created by SodaDaPimp.exe in its
     own folder and double-click it. If Windows says "Windows
     protected your PC", click More info, then Run anyway.
     Windows shows this for every new program.

  3. In the timer, pick your room in the Room box at the top
     (click Refresh if it is missing), then click Connect. The
     timer posts one line in the room to say it is connected.
     The dot beside the room box turns green when it can read
     the room.

  4. Optional: change the time limit on Settings > Timing (the
     default is 2 minutes).

  5. Open Settings > Admins. Type your own nickname and your
     admins' nicknames, one per line, spelled exactly as Paltalk
     shows them. Press Save at the bottom of the window.

  6. Let someone take the mic and watch the Activity tab. With
     TEST MODE on it says things like "Would post: ..." and
     "Would dot ...".

  7. When you are happy, press Go live on the Start tab, or
     untick TEST MODE on Settings > General. The timer is now
     live.

  8. To stop, click Disconnect or close the window. It removes
     any dot it is still holding and posts that it has
     disconnected.

Want to practise without a real room? Choose "Practice room (no
Paltalk needed)" in the Room box and click Connect. A Practice
window opens: pick a pretend person and press "Take mic". Set
the time limit to 30 seconds to watch the whole cycle quickly.

The timer saves your settings in config.json and its logs in a
logs folder, both next to the .exe, which is why it should live
in its own folder. One more file, still_dotted.json, only
appears while the timer has a dot it could not take off yet, and
the timer deletes it once the dot is off.


WHAT HAPPENS DURING A TURN
--------------------------------------------------------------

This is the default behaviour with a 2-minute limit. Every time
and message below can be changed in Settings.

    0:00             : Someone takes the mic. Their timer
                       starts, and the room reads: "Sam has the
                       mic. Time limit: 2 minutes." If you set
                       "Announce a new speaker after" to a
                       number of seconds, the room is told after
                       that wait, which stops quick taps from
                       filling the chat.
    0:30, 1:00, 1:30 : A time check: "1 minute 30 seconds left
                       for Sam."
    1:50             : The final warning: "10 seconds left -
                       please wrap up."
    2:00             : Time is up. The room reads: "Sam, time is up. Release the mic
                       or you will be dotted in 5 seconds."
    2:05             : Still talking? The timer dots Sam and
                       tells the room why:
                       "Sam was dotted for going over the
                       2-minute limit. Raise your hand to get
                       back in line."
    2:10             : The dot comes off by itself and the room
                       reads: "Sam, your dot has been removed."
                       Sam can raise a hand to get back in the
                       queue.

  - Grace period set to 0? Sam is dotted at 2:00, the moment
    time is up, with no "time is up" message before it.
  - The timer never gives up on taking its own dot off. If
    Paltalk doesn't take it, the timer keeps trying (every
    minute, then every 5 minutes after half an hour) and only
    posts "your dot has been removed" once the dot is really
    off. The Activity tab says when you should undot somebody
    by hand. Somebody who left the room is not searched for while
    they are gone: the dot comes off as soon as they are back
    (they come into the room again, type in the chat, raise a
    hand or take the mic), and whoever is still dotted when the
    timer is closed is undotted when it next connects.
  - Admins and untimed colours are never timed or dotted. Their
    card turns grey and says "timer paused".
  - Out of turn: by default, somebody who takes the mic without
    being in the queue is dotted, and so is somebody in the
    queue who takes a free mic ahead of people still waiting.
    Somebody in the queue who takes the mic while another
    person is talking is just timed. Settings > General has
    these three rules, numbered 1 to 3 (see "The mic queue"
    below).
  - A short blip off the mic does not end a turn. If someone
    drops off and is back within a few seconds, their timer
    simply continues.
  - A dot given with !dot-name stays on until an admin types
    !undot-name.
  - Silent mic? If exactly one person is on the mic and nothing
    has been heard for 15 seconds, the timer posts "Sam, no
    audio detected - please check your mic."
  - When it connects and when it disconnects, the timer posts a
    one-line credit message: "<room> Mic Timer Connected.
    Created By SodaDaPimp" and "<room> Mic Timer Disconnected
    From The Room." (<room> is whatever is in the Room box). That
    is built in and cannot be switched off.


THE MAIN WINDOW
--------------------------------------------------------------

The window has the same layout all the time: the banner at the
top, a control strip with a guide line under it, then the MIC
QUEUE on the left, ON THE MIC in the middle, and on the right a
sidebar with a button for every page, with the page beside it.
Everything under the banner is black, with soft glowing words.

Top and left

    Banner and your picture    : The George Floyd mural with
                                 "Mainstream Politics Hot
                                 Topics Debate Chat Central"
                                 sprayed on it in graffiti -
                                 the whole picture across the
                                 window, standing still. There
                                 is no built-in poster: a
                                 picture of your own can go in
                                 the top-right corner (see
                                 "Using your own picture"
                                 below). An animated GIF plays
                                 at its own speed; click it to
                                 jump to its next picture.
    Room box, Refresh, Connect : Pick your Paltalk room and
                                 connect. The button becomes
                                 Disconnect while connected.
    Status dot and words       : Green = connected and reading
                                 the room. Amber or red =
                                 connected but it cannot read
                                 the room (see Troubleshooting).
                                 Grey = not connected.
    TEST MODE / LIVE badge     : The round badge at the right of
                                 the control strip. Amber TEST
                                 MODE = practice, nothing is
                                 really dotted or posted. Green
                                 LIVE = the timer is really
                                 acting. Click it to go to the
                                 switch on Settings > General.
    Guide line                 : The one line under the control
                                 strip that tells you the single
                                 next thing to do, for example
                                 "Pick your room above and press
                                 Connect". It turns amber or
                                 green when something needs
                                 attention or all is well.
    Red bar                    : A problem that needs your
                                 attention. Click it to dismiss
                                 it, or leave it - it clears by
                                 itself after about 25 seconds.
                                 Everything is also kept in the
                                 activity log.
    ON THE MIC                 : One card per person on the mic:
                                 their name, how long they have
                                 talked, and a progress bar.
                                 Green = within the limit. Amber
                                 = almost out of time. Red =
                                 over the limit or dotted. Grey
                                 = timer paused (an admin or an
                                 untimed colour). When nobody is
                                 on the mic it says so.
    Pink line                  : Appears under the cards while a
                                 dot is on and counts down to
                                 when it comes off.
    MIC QUEUE                  : Everyone with a hand up, in
                                 order, with how long they have
                                 waited. Click a name, then use
                                 the buttons under the list:
                                 Top, Up, Down, Bottom or Remove
                                 (see "Moving people in the mic
                                 queue" below).
    Bottom line                : A summary of the current setup:
                                 how many people are in the
                                 room, the limit, grace period
                                 and the dead air check.

The pages (one button each in the sidebar)

    Start      : The five-step checklist for new users, plus a
                 short "How it works" and a "Where do I find
                 things?" guide. Come back to it any time.
    Activity   : A colour-coded log of everything the timer sees
                 and does. Blue = mic events, purple = queue,
                 amber = warnings, pink = actions such as dots
                 and mic clicks, green = messages it posted, red
                 = problems. The same log is saved in the logs
                 folder, one file per day.
    Speakers   : Statistics since the timer started: turns
                 taken, total talk time, longest turn, and how
                 often each person was warned, dotted or jumped
                 the mic queue. Clear stats resets them.
    Settings   : Every option, on seven pages, each with its own
                 button: General, Timing, Time's up, Admins,
                 Messages, Commands and Debate. Explained one by
                 one below.
    Tools      : Four numbered cards that check the timer works
                 with your copy of Paltalk, and the buttons to
                 send us a report if something does not. See
                 Tools tab below.

Using your own picture

The top-right corner of the banner can show a picture of your
own: a GIF (animated or not), a PNG or a JPG (also called JPEG, the kind a phone
camera makes). An animated GIF plays at its own speed: each
frame stays up for exactly the time the GIF gives it, the same
as in a web browser, so a quick cartoon-style GIF animates
smoothly and a slow slideshow-style GIF (a picture every second
or more) slides gently from one picture to the next. A PNG or
JPG is one still picture. Tall, square and wide pictures all
fit. Only an extremely tall or wide one is trimmed a little at
the edges. The card makes itself bigger or smaller to fit your
picture.

  1. Open Settings > General, find the "This window" card and
     make sure Show your own picture in the banner is ticked.

  2. Press Choose your own picture... and pick a .gif, .png,
     .jpg or .jpeg file. (Quicker: drag a picture file from a
     folder and drop it onto the timer window.)

  3. That is it. The banner starts showing it right away, and
     the line under the button says "Using your own picture:
     <file name>".

  4. To take it off again, press Remove my picture.

  - The timer keeps its own copy of your picture as
    my_poster.gif, my_poster.png or my_poster.jpg next to the
    .exe (only one at a time), so you can move or delete the
    original. It remembers your choice the next time you start.
  - The timer looks at what is "inside" the file, not at its
    name, so a PNG that somebody named .jpg still works. Files
    can be up to 25 MB.
  - If the file cannot be used the timer tells you why in plain
    words and keeps the picture you had.
  - JPG: normal, progressive and grayscale JPGs work, and a
    phone photo that is stored sideways is turned the right way
    up automatically. Print-style CMYK JPGs and very rare kinds
    (arithmetic or 12-bit) are refused: re-save the picture as
    an ordinary JPG.
  - PNG: every kind works, including see-through ones (the
    see-through part shows the banner colour behind the card).
  - Big pictures (more than 30 megapixels) are refused; anything
    over 1600 pixels on its longest side is shrunk when it is
    loaded, because the card is small.
  - If your picture file goes missing or breaks, the corner is
    left empty and the timer writes a warning in Activity.
  - Speed: the timer follows the timing stored inside the GIF. A
    GIF that says 0 or 0.01 seconds per picture is shown at 0.1
    seconds, which is what web browsers do. If a GIF looks too
    fast or slow, it was made that way - re-save it at the speed
    you want in a GIF editor.
  - It only moves while the window is showing, and holds still
    if Windows is set not to show animations (Settings >
    Accessibility > Visual effects).


SETTINGS, ONE BY ONE
--------------------------------------------------------------

The Settings pages are on the left-hand sidebar: General,
Timing, Time's up, Admins, Messages, Commands and Debate. Each
setting appears in exactly one place.

Saving: ticks, numbers and choices save by themselves the moment
you change them. Typed text (the name lists, the personal time
limits, the colours, the messages, the API keys) and the
command boxes on the Commands page need the Save button. Every
Settings page has a Save bar at the bottom: press Save any time
and every setting on every page is written to config.json at
once. The bar says "Not saved yet - press Save" while
something still needs it, and "All settings saved at ..." once
it is done. Leaving a number box shows the number that was
really saved (a number past the limits is saved as the limit).
Closing the program, or Windows shutting down, saves everything
too. The +/- buttons next to a number change it by a fixed
step; you can also type a number.

General
~~~~~~~

  Free mic: turn the timer off for everyone   [default: Off]
      Ticked, the timer is off for everyone: no time limit, no
      warnings, no dots and no queue rules. The MIC QUEUE list
      still shows who is waiting, and admins can still type
      !dot-name and !undot-name. The badge at the top shows
      FREE MIC. Untick it to start timing again.

  TEST MODE (practice): nothing is really dotted, posted or clicked   [default: On]
      Leave it ticked until you have tried the timer. The
      Activity tab then only shows what it WOULD do. Untick it
      to go live. The Tools tab buttons and the queue buttons
      under the MIC QUEUE list ignore this switch on purpose and
      act for real.

  Put emojis in the timer's messages   [default: On]
      Ticked, the timer's messages in the room carry emojis: a
      timer after each time warning, a red dot after "dotted", a
      bell after "time is up", and one that fits on most other
      messages (the whole list is under "Bold the key words of
      every message" on Messages, below). Unticked, the room sees
      no emoji at all in anything the timer posts - not even one
      typed into a message on Settings > Messages or into a
      !topic - and every sentence keeps its period. The bold
      words stay either way. Takes effect with the next message.
      Emojis only show while "Bold the key words of every
      message" (Settings > Messages) is ticked.

Taking the mic out of turn. There are three different cases,
each with its own setting. Admins are never dotted for any of
them. Anybody who is left alone is still timed, and still dotted
if they go over their own time limit.

  1) Not in the queue at all (never raised a hand)
      One choice of two, used whether the mic was free or
      somebody else was on it:
        Dot them   [default]
            They are dotted the moment they take the mic, so they
            can't talk, and the room is told they weren't in the
            queue. The dot comes off by itself after "Take the dot
            off again after" (Settings > Time's up). To talk they
            raise their hand and wait their turn; taking the mic
            again without raising a hand gets them dotted again.
            (A dotted person can't use the mic, so nothing is
            timed for them while they are dotted.)
        Leave them alone - they are timed like everybody else
            Nobody is dotted for this. They may talk, and are
            timed, warned and dotted at their limit like
            everybody else. The Activity tab notes "NOT IN QUEUE
            ... Not dotted".

  2) Dot them for taking a free mic ahead of their turn   [default: On]
      Somebody in the queue takes the mic while nobody is
      talking, before the person whose turn it was. Ticked: they
      are dotted and the room is told who was next. Unticked:
      left alone.

  3) Dot people who grab the mic while somebody else is talking   [default: Off]
      Somebody in the queue takes the mic while somebody else
      (an admin too) is talking. Ticked: dotted at once, and the
      room is told who they talked over. Unticked: left alone.
      Somebody not in the queue at all is always handled by
      choice 1; this box only changes their message to say who
      they talked over.

This window:

  Window size   [default: 100%]
      100%, 90%, 80%, 70% or 60%: how big the whole window is -
      the banner, the words and the buttons shrink together.
      100% is the full size for your screen's scaling. Takes
      effect the next time the program starts.

  Keep this window on top of other windows   [default: Off]

  Bold text in this window (after a restart)   [default: Off]
      Draws every word in the timer's own window in bold. Takes
      effect the next time the program starts. (It does not
      change how the room sees the messages - see Messages.)

  Show your own picture in the banner   [default: On]
      Shows the picture you chose in the top-right corner of the
      banner. "Choose your own picture..." picks a .gif, .png or
      .jpg (or drag a picture onto the window); "Remove my
      picture" takes it off. There is no built-in poster, so with
      no picture chosen the corner just shows the banner.

  Open config.json (Advanced)
      Opens the settings file. Close the program before you
      edit it by hand.

Timing
~~~~~~

Nothing on this page does anything while Free mic is ticked.

Time limit:

  Mic time limit (seconds)   [default: 120]
      How long one turn may last. 120 = 2 minutes. The figure
      beside the box shows it as minutes:seconds. Settings >
      Admins can give one person a different limit.

  Final warning: seconds before time is up   [default: 10]
      Posts the final warning this many seconds before time is
      up. 0 = no final warning.

  Time check: post the time left every (seconds)   [default: 30]
      Posts how long is left ("1 minute left for Sam") this
      often. 0 = no time checks. A check that would land on top
      of the final warning is skipped.

  Wait before announcing a new speaker (seconds)   [default: 0]
      0 = post "Sam has the mic" at once. A few seconds means
      quick taps of the mic button aren't announced.

Lag or disconnect:

  Let somebody who lags or drops off keep their time   [default: On]
      Ticked: somebody whose connection lags or drops while on
      the mic keeps the time they had, if they get back on
      quickly. Unticked: they always start again from zero.

  Seconds to get back on after a lag or disconnect   [default: 10]
      How quickly they must be back on the mic to keep their
      time.

The mic queue. The timer keeps the queue in the order hands went
up, the same order as Paltalk's Mic Queue and the MIC QUEUE list
on the left. Only people in the queue may take the mic, one after
the other; what happens to somebody who goes out of turn is set
on Settings > General.

  Next in line must take a free mic within (seconds)   [default: 120]
      The no-show time. If the next person in line leaves a free
      mic alone this long, the mic opens to everybody. 0 = they
      never lose their turn. The room command !grace changes
      this until the timer reconnects.

  Take a no-show out of the queue (instead of skipping them)   [default: Off]
      Unticked: a no-show stays at the front and is just skipped
      this time. Ticked: they are taken out of the queue and
      must raise their hand again to get back in, at the back.

  Count down to a no-show's removal every (seconds)   [default: 5]
      Only while the box above is ticked: posts how long is left
      before the removal, this often. 0 = no countdown.

  Take dotted people out of the mic queue   [default: On]
      Anybody the timer has dotted (over their time, out of
      turn, the Dot list, an admin's !dot) is taken out of the
      queue while the dot is on. A dot put on by hand in Paltalk
      isn't seen.

Time's up
~~~~~~~~~

  Dot people who go over their time (auto-dot)   [default: On]
      Unticked, people who go over only get the warnings and
      "time is up": nobody is dotted for going over. (Taking the mic out
      of turn is set separately, on General.)

  Seconds to let go after time is up, before the dot   [default: 5]
      Once the room is told time is up, they have this long to
      let go. 0 = the dot comes the moment time is up.

  Take the dot off again after (seconds)   [default: 5]
      How long the timer's dot stays on after it says why - for
      going over and for taking the mic out of turn. A dot an
      admin gave with !dot-name stays until an admin takes it
      off.

  Post a mic check when the speaker goes silent   [default: On]
      Catches somebody who holds the mic but says nothing. The
      timer measures how loud the sound playing on this PC is;
      it records nothing. Only checks while exactly one person
      is on the mic.

  Seconds of silence before the mic check   [default: 15]

Admins
~~~~~~

Type one nickname per line, spelled exactly as Paltalk shows it,
then press Save.

  Admins   [default: Empty]
      Never timed or dotted, and may use every admin command.

  Let admins use !dot-name and !undot-name in the room   [default: On]
      Only for those two commands. Every other command has its
      own On box on the Commands page.

  Admins who are still timed   [default: Empty]
      May use every admin command, but are timed like everybody
      else. A name in both lists counts as a full admin.

  Personal time limits   [default: Empty]
      "BigMike = 5:00", "Sam = 90" or "Kim = 3 min". Their
      warnings, time's up and dot follow their own limit. Lines
      the timer can't read are listed in Activity and left out.
      From the room: !limit @name, !change @name 5:00, !add
      @name 60, !subtract @name 60 and !remove @name.

  Use the Dot list (keep everybody on it dotted)   [default: On]
      Whenever somebody on the Dot list tries the mic, raises a
      hand or types in the room without a dot, the timer dots
      them again at once. Unticked, the list is kept but not
      used. Works while Free mic is on too. An admin's
      !undot-name counts as a pardon until an admin dots them
      again or the timer restarts. Taking a name off the list
      doesn't remove a dot.

  Name colours with no time limit   [default: Empty]
      Colours separated by commas, like "orange, purple". Anybody
      whose nickname shows in one of them is never timed. It can
      tell apart: black, blue, green, orange, purple, red, pink,
      yellow.

Messages
~~~~~~~~

  Post the timer's messages in the room   [default: On]
      Unticked, the timer posts nothing in the room but still
      times people and dots. The Activity tab
      shows what it would have said.

How the messages look. Only the most important words are bold -
the speaker's name and the time warnings above all - and the rest
of each message is plain, so it is easy to read and never too
long for Paltalk, which refuses a message that is too long
("Something went wrong - Unexpected error (rc-2605)") so it never
reaches the room. Every announcement is ONE message, never
several in a row: one longer than 300 characters is cut short at
a word, with "..." on the end (the Activity tab says so).

  Bold the key words of every message (names, times, warnings)   [default: On]
      In every message the timer posts - announcements, warnings,
      dots, command answers, Debate Mode, the pairings, the
      Connected line - only these words are bold:
        - every person's nickname, whole, with its 's ("soda is
          the man for real 388383", "tomhillbilly's mic")
        - the time warnings, with a timer emoji after the time
          ("2 minutes [timer]", "60s [timer] each", "1 minute 30
          seconds [timer] left" - "left" stays plain): "10
          seconds left", "Time limit: 2 minutes 30 seconds",
          "dotted in 3 seconds", "the 2.5-minute limit", "180
          seconds each", a debate turn's "- 3:00". A time that
          only describes something ("~14 min") stays plain.
        - the warnings: "time is up", "Time limit:", "wrap up",
          "out of time", "dotted", "undotted", "next in line",
          "you're up", "slapped", "jumping", "no audio
          detected". Where
          "next in line" ends a sentence a studio mic emoji goes
          after it, and a red dot goes after "dotted" ("Bob is
          next in line for the MIC [mic] Jumping The line gets
          you dotted [red dot]", "Bob was dotted [red dot] for
          going over the limit", "you will be dotted [red dot] in
          3 seconds"), but not after a dot that didn't happen
          ("couldn't be dotted"). "time is up" and the final
          warning's "wrap up" get a bell, and "wait your turn"
          at the end of a sentence a hook arrow in place of the
          period. "Nobody is on the mic
          to gong." gets eyes in front, and a !slap message a
          target at the end. Every other message gets one emoji
          that fits what it says (a tick when a dot comes off, a
          pushpin on a topic, a light bulb on a reply that shows
          how to type a command, a warning sign when something
          couldn't be done, and so on); a message that already
          has an emoji gets no more.
        - !gong, !encore and cooldown
        - a short header at the very start ("Topic pinned:",
          "Debate presets:", "Recap:"), and in !presets the
          preset names
      Everything else stays plain, and so does a web link, so it
      still works. A !topic is posted exactly as it was typed:
      only "Topic pinned" is bold. Unticked, nothing is bold and
      there is no emoji, unless a Letter style is chosen below
      (then it is used on the same words). The emojis have their
      own switch: "Put emojis in the timer's messages" on
      Settings > General.
      They are Unicode look-alike letters, the only bold Paltalk
      passes on, so the timer types them into the room's own
      text box: the room comes to the front for a moment, any
      message you were typing there is put back afterwards, and
      the window you were in comes back. If the room can't be
      brought forward, the message still goes out, in plain
      letters, and the Activity tab says so.

  Letter style: None / Bold / Italics / Bold italics   [default: None]
      Swaps the letters (and, for Bold, the digits) of the key
      words of each message for Unicode look-alikes. With the bold
      box above ticked, None and Bold look the same, and Italics
      comes out as Bold italics. Paltalk
      Classic may not show these letters properly - untick the
      bold box and choose None if people there need to read the
      messages.

The messages themselves: the exact words the timer posts. Edit
them freely; an empty box means that message is never posted.
Press Save after changing any. Put these placeholders in a
message and the timer fills them in:

    {name}        : the person's nickname
    {left}        : seconds left, as a number
    {left_text}   : time left in words, e.g. 1 minute 30 seconds
    {limit}       : the limit as minutes:seconds, e.g. 2:00
    {limit_text}  : the limit as an adjective, e.g. 2-minute
    {limit_words} : the limit in words, e.g. 2 minutes
    {talked}      : how long the person talked
    {grace}       : the seconds to let go after time is up
    {undot_in}    : seconds until the dot comes off
    {admin}       : the admin who typed a command
    {action}      : dotted or undotted
    {next}        : the person next in line
    {next_text}   : "Bob is next in line." in It's your turn -
                    nothing when nobody else is waiting
    {speaker}     : the person who was talking

Each message on the page says when it is posted. The ones about
taking the mic out of turn are:

  - Dotted for not being in the queue: case 1 on General.
  - Dotted for jumping the line: case 2. {next} is who was next.
  - Dotted for talking over somebody: case 3 (and case 1 when
    the case 3 box is ticked). {speaker} is who was talking.

It's your turn is posted once the mic is free, to the first
person in line. {next} is who is after them.

Reset messages puts every message back to its original words.

Commands
~~~~~~~~

Each of the 49 extra commands has an On box and an Admin only
box (unticked = anybody in the room may use it). Press Save
after changing them. What each command does is under ADMIN
COMMANDS below.

  !CUT - its own part of the page:

  !cut works on admins too   [default: On]
      Unticked, !cut does nothing to anybody on the Admins
      list, the same as !dot-name.

  !COOLDOWN - its own part of the page:

  !cooldown: minutes when none is typed   [default: 5]
      What "!cooldown @name" gives with no number (1 to 1440).

  !cooldown: most minutes allowed   [default: 1440]
      The most anybody can give (1440 = a whole day).

  !cooldown dots them right away   [default: On]
      Unticked, they are only dotted if they are on the mic now
      or take it before the cooldown is over.

  Tell the room when a cooldown is over   [default: On]
      "Alice, your mic cooldown is over - your dot has been
      removed." Unticked, the dot just comes off.

  !cooldown works on admins too   [default: On]
      Unticked, !cooldown does nothing to anybody on the Admins
      list.

  !SLAP - its own part of the page:

  Tell the room when somebody is slapped   [default: On]
      The words are the "Somebody was slapped (!slap)" message
      on Settings > Messages. Unticked, nothing is posted.

  !slap works on admins too   [default: On]
      Unticked, !slap does nothing to anybody on the Admins
      list.

  !GONG - its own part of the page:

  !gong: votes needed to cut the speaker off   [default: 5]
      Different people typing !gong while the vote is open. The
      speaker is dotted, then undotted.

  !gong: seconds the vote stays open   [default: 10]
      Votes older than that don't count, and it starts over
      (3 to 120).

  !gong: post the vote count at most every (seconds)
      [default: 5] The first vote is posted at once; the ones
      after it are named together, at most this often: "Bob,
      Carol and Dee voted !gong - 2 more !gong votes needed to
      cut Alice off the mic." The cut is always posted at once.
      Fewer posts in a busy room, easier on a slow PC. 0 = after
      every vote, the old way (0 to 60).

  Who the crowd's !gong works on [default: Everybody, admins too]
      Everybody, admins too - or Everybody except admins. Chosen
      separately from the boxes of !cut, !cooldown and !slap,
      because anybody can vote with !gong.

  !ENCORE - its own part of the page:

  !encore: votes needed   [default: 3]
      Different people typing !encore after somebody's turn
      ends. Nobody can vote for themselves.

  !encore: extra seconds it gives   [default: 60]
      Added to that person's next turn (10 to 600).

  !encore: seconds to vote after a turn ends   [default: 15]
      After that it's too late (5 to 120).

  !TOPIC - its own part of the page:

  !topic: post the pinned topic again every (minutes)
      [default: 10] While a topic is pinned it is posted again
      this often. The - and + go through 3, 5, 10, 15, 20, 25,
      30, 35, 40, 45, 50 and 60; 0 = only once, when it is
      pinned. "!topic Guns every 15" sets it for one topic.
      Its words are the "Pinned topic" message on Messages.

  !topic: also post it each time somebody new takes the mic
      [default: Off] Ticked, the topic also follows "Somebody
      took the mic" every time - the old way, and a lot of
      posts when the mic is busy.

  !FIRE - its own part of the page:

  !fire Tier 1 - Early Hype (1-99)   [default: 3]
      How many !fire in one turn post:
        [fire] 3 users gave FIRE to @Alice

  !fire Tier 2 - Heavy Hype (1-99)   [default: 6]
      How many !fire in one turn post:
        [fire][fire] ON FIRE [fire][fire] @Alice is cooking
        with that point! (6+ Fires)

  !fire Tier 3 - Room Consensus / Blowout (1-99)  [default: 10]
      How many !fire in one turn post:
        [boom][fire][fire] UNSTOPPABLE [fire][fire][boom] The
        room is hyped for @Alice! (10+ Fires)
      Each tier must be higher than the one before it, or it
      is skipped. The room sees the real emojis. Each line
      says who voted: "(by Ann)", "(last vote: Ann)", "(6+
      Fires, last vote: Ann)". When the turn
      ends: "[chart] Turn Recap for @Alice: [fire] 8 Fires |
      [cap] 1 Cap" - the bigger count first.

  FIRE BONUS: extra seconds for the speaker   [default: On]
  FIRE BONUS: at this many !fire (1-99)   [default: 8]
  FIRE BONUS: seconds it gives (1-120)   [default: 10]
      At that many !fire in one turn the speaker gets that
      many seconds more:
        [timer][fire] FIRE BONUS: @Alice earned +10 seconds
        from crowd hype!
      Not for somebody who isn't timed, or a debate's turn.

  MIC SHIELD: the crowd can't cut the speaker   [default: On]
  MIC SHIELD: at this many !fire (1-99)   [default: 10]
      At that many !fire:
        [shield][fire] MIC SHIELD: @Alice locked in
        uninterrupted floor time!
      Until they let go of the mic, the crowd's !gong, the
      !cap Tier 3 dot and CAP PENALTY don't work on them. An
      admin's !cut and the time limit still do.

  !fire works on admins too   [default: On]
      Unticked, the room's !fire doesn't count while somebody
      on the Admins list is talking. The timer says so once a
      turn.

  !CAP - its own part of the page:

  !cap Tier 1 - Early Doubt (1-99)   [default: 3]
      How many !cap in one turn post:
        [cap] 3 users called CAP on @Alice

  !cap Tier 2 - Heavy Doubt (1-99)   [default: 6]
      How many !cap in one turn post:
        [cap][cap] MAJOR CAP [cap][cap] @Alice is getting
        checked on that point! (6+ Caps)

  !cap Tier 3 - Room Consensus / Blowout (1-99)   [default: 10]
      How many !cap in one turn post:
        [siren][cap][cap] CERTIFIED CAP [cap][cap][siren] The
        room isn't buying it from @Alice! (10+ Caps)
      and AUTO-DOT the speaker (below). Each tier must be
      higher than the one before it, or it is skipped (Tier 3
      at 1 = the first !cap is CERTIFIED CAP). The room sees
      the real emojis.

  AUTO-DOT: Tier 3 (CERTIFIED CAP) dots the speaker
                                                [default: On]
      After the CERTIFIED CAP line the speaker is dotted off
      the mic and the room is told:
        [red dot] AUTO-DOT: @Alice has been muted for 15s!
      Never somebody on the Admins list, a command admin or
      the debate's moderator - they get only the message.
      Unticked, Tier 3 is only the message. Admins can switch
      it from the room with !autodot on / !autodot off (saved
      here).

  AUTO-DOT: seconds dotted (0 = until undotted)   [default: 15]
      How long the AUTO-DOT stays before the timer takes the
      dot off (0 to 600). 0 = it stays until an admin undots
      them, and the room is told "AUTO-DOT: @Alice has been
      muted until an admin undots them!"

  CAP PENALTY: seconds off for the speaker   [default: On]
  CAP PENALTY: at this many !cap (1-99)   [default: 8]
  CAP PENALTY: seconds it takes off (1-120)   [default: 10]
      At that many !cap in one turn the speaker loses that
      many seconds:
        [timer][cap] CAP PENALTY: @Alice lost -10 seconds
        from room fact-check!
      Not for somebody who isn't timed, a debate's turn, or a
      speaker with the MIC SHIELD.

  RECEIPT CHECK: ask the speaker to back up the claim
                                                [default: On]
  RECEIPT CHECK: at this many !cap (1-99)   [default: 10]
      At that many !cap the room is told:
        [stop][cap] RECEIPT CHECK: @Alice must back up that
        claim before continuing!

  !cap works on admins too   [default: On]
      Unticked, the room's !cap doesn't count while somebody on
      the Admins list is talking. The timer says so once a
      turn.

  !define / !wiki - who can use them   [default: Everybody]
      Everybody in the room, admins too - or admins only (the
      Admins page and command admins). The same as the Admin
      only box of !define in the list of commands.

  !define / !wiki: seconds each person waits (cooldown)
                                                [default: 120]
      After !define or !wiki, that person waits this long
      before using either one again; trying sooner gets them
      told how long is left. 0 = no cooldown. "Say the
      cooldown at the end of the answer" is ticked by default;
      "admins don't wait" is unticked (everybody waits).

  !reuters / !apnews - on or off, and who
                                  [default: On, everybody]
      The news card: one switch for each - Off (it does
      nothing), On for admins only (the Admins page and command
      admins), or On for everybody in the room, admins too. The
      same as the On and Admin only boxes of !reuters and
      !apnews in the list of commands. The news is only ever
      posted when somebody types one of them - never by itself.

  !reuters / !apnews - the cooldown (minutes)   [default: 10]
      3, 5, 10, 15, 30, 45 or 60 minutes. After !reuters is
      answered, everybody who isn't an admin waits this long
      before !reuters can be used again (!apnews has its own
      cooldown, the same length). Whoever tries sooner is told
      once how long is left; trying again gets nothing. Admins
      (the Admins page and command admins) never wait.

  !reuters / !apnews: an admin's use doesn't start the cooldown
                                          [default: Ticked]
      Ticked, an admin's !reuters or !apnews is answered without
      starting a cooldown, so it never makes everybody else
      wait - only an answer to somebody who isn't an admin
      starts one. Unticked, an admin's answer starts the
      cooldown like anybody else's.

  !factcheck - Fact Check Tools key   [default: Empty]
      A free key from Google's Fact Check Tools. !factcheck
      needs it; nothing is sent anywhere without it.

  !factcheck - who can use it   [default: Admins only]
      Admins only (the Admins page and command admins), or
      everybody in the room, admins too. The same as the Admin
      only box of !factcheck in the list of commands. !fc stats
      and !fc reload are always for admins only.

  !factcheck: fact-checkers shown in one answer (1-6)
                                                  [default: 3]
      A plain !fc shows that many different fact-checkers'
      verdicts side by side - all in one message. The more
      there are, the shorter the claim and each verdict; any
      that still don't fit one message are left off the end
      (the link always stays).

  !factcheck: seconds one person waits   [default: 30]
  !factcheck: seconds between any two in the room
                                                  [default: 3]
      Somebody still on their own wait is told once how long
      is left, and ignored after that, so nobody can flood the
      room ("tell somebody once how long their wait has left",
      ticked by default; unticked, they are never told). One
      inside the room's 3 seconds is ignored without a word.
      0 = no wait. "Admins don't wait" is ticked by default.

  !factcheck: hours a verdict is remembered   [default: 24]
  !factcheck: minutes "nothing found" is remembered
                                                 [default: 60]
      The same question asked again is answered at once from
      memory, with [cached] on the end, without asking Google.
      0 = never remembered. "Keep remembered answers after the
      timer closes" (ticked by default) keeps them in
      factcheck_cache.json next to the program.

  !factcheck - site shortcuts   [default: 26 of them]
      One per line, like ap = apnews.com. Used by !search ap
      @question (or !fc --site ap @question) and !fc vs ap
      reuters @question. Press Save after changing them.

  !sites - who can use it   [default: Everybody]
      Everybody in the room, admins too, or admins only. The
      same as the Admin only box of !sites in the list of
      commands.

  !sites: cooldown - minutes            [default: 2]
  !sites: cooldown - plus seconds       [default: 0]
      After the fact-check site list is posted, it can't be
      posted again until the minutes plus the seconds have gone
      by: 2 and 30 = 2 minutes 30 seconds, 0 and 45 = 45
      seconds. 0 and 0 = no cooldown. "One
      cooldown for the whole room" is ticked by default
      (unticked, each person has their own). "Answer the
      first early try (why, and how long is left)" is ticked
      by default: only the first person who tries too soon is
      answered, then nobody until the cooldown is over
      (unticked, early tries are ignored without a word).
      "Admins don't wait" is ticked by default (an admin's
      !sites is posted at once and starts no cooldown).

  The snipe list   [default: Empty]
      Trusted regulars who may use !snipe.

  The ignore list   [default: On, and empty]
      The tick "Ignore every command typed by the people on the
      ignore list" turns it on and off. Put @ in front of each
      nickname, one per line (@Big Mike), so a nickname with
      spaces in it is read whole. The timer does nothing about
      their commands; they are still timed like everybody else.

  Let people restart the timer from the room with !reboot   [default: On]
  Who may use !reboot   [default: Empty]
      One nickname per line. Empty = everybody on the Admins page.

Debate
~~~~~~

  !pair: each person's time when none is typed (seconds)   [default: 180]
      "!pair name1 name2" with no number gives each this long.

  Two people who aren't admins need an admin's OK to pair up   [default: On]
      When neither is an admin (!pairme or !challenge, then
      !accept), an admin must type !accept too.

  Turn Debate Mode on   [default: On]
      Unticked, plain !pair and !pairme still work, but the
      Debate Mode commands and the !pair presets do nothing.

  Debate: protected start of opening/closing (seconds)   [default: 15]
      !next typed by the speaker is ignored this long into an
      Opening or Closing turn. An admin's !next always works.
      0 = off.

  Debate: each side's one-time !prep time (seconds)   [default: 45]
      0 = !prep is off.

  Debate: seconds to let go after a turn hits 0:00   [default: 3]
      Also when a time bank reaches 0:00.

  Time bank: each debater's total time (seconds)   [default: 300]
      For !timebank (or the timebank preset) with no time typed.

  Let the room vote on every debate (!vote1 / !vote2)
      [default: On] Unticked, nobody can vote and nothing about
      votes is posted; !scoreboard still shows the leaderboards.

  Voting: stays open after the debate ends (seconds)
      [default: 60] Then the winner is posted and the
      leaderboard updated.

  Voting: post the live tally at most every (seconds)
      [default: 30] Only when it changed. 0 = only when somebody
      types !tally.

  Leaderboard: a new night starts at (hour, 0-23)   [default: 6]
      So a debate night that goes past midnight stays one night.

  Post tonight's leaderboard in the room  (button)
  Start tonight's leaderboard over  (button)
      The earlier nights are kept either way.

  Court: each opening statement (seconds)   [default: 60]
  Court: each cross-exam turn (seconds)   [default: 30]
  Court: cross-exam rounds (1-10)   [default: 2]
      Each round is a turn for the plaintiff, then one for the
      defendant.
  Court: the jury's time to vote (seconds)   [default: 30]
  Court: cross-exam AUTO-DOT (seconds)   [default: 10]
      How long the speaker stays dotted when the room's !cap
      reaches Tier 3 during the cross-examination.
  Court: !sustained penalty when none is typed (s)
      [default: 10]
  Court: an objection dots the speaker until the ruling
      [default: On] The dot comes off with !overruled or
      !sustained, silently. Never an admin.

  Hot Seat: the host holds it for (seconds)   [default: 600]
  Hot Seat: each challenger's turn (seconds)   [default: 90]
  Hot Seat: the room's !stump vote (seconds)   [default: 10]
  Hot Seat: a called challenger must show within (s)
      [default: 10] Raising a hand or taking the mic counts.
  Swing Meter: each poll, before and after (seconds)
      [default: 30]
  Swing Meter: each turn (seconds)   [default: 180]
  Swing Meter: turns each debater gets   [default: 2]
  !ask: shortest question (characters)   [default: 15]
  !ask: longest question (characters)   [default: 140]
  !ask: questions that may wait at once   [default: 25]

  The audience vote records the debate's Elo result by itself
      [default: On] When the vote of a one-on-one debate
      closes, the winner's and loser's Elo change in the same
      message (a tie or no votes: unchanged). Unticked, only
      an admin's !win changes the Elo. Every voter gets the
      Hype Points below either way.
  Elo: everybody starts at   [default: 1000]
      Counts for people who aren't on the list yet.
  Elo: the most one result moves a rating (K)   [default: 32]
      The winner gains K times how unlikely the win was (at
      least 1); the loser loses the same.
  Elo: a loss never takes a rating below   [default: 100]
  Elo: the same two again within (minutes) is refused
      [default: 10] In case a result is typed twice. 0 = never
      refused. The audience vote is never refused.
  Elo: !top lists people with at least this many debates
      [default: 3]
  Hype Points: everybody starts with   [default: 0]
  Hype Points: a win gives   [default: 15]
  Hype Points: a loss gives   [default: 5]
  Hype Points: voting in a finished debate gives
      [default: 10] For every listener who voted (!vote1 /
      !vote2 or !w / !l), once the vote closes.

  Only one sabotage per debate turn   [default: On]
      A blocked one counts too. Unticked: one at a time.
  !shave: costs (Hype Points)   [default: 30]
  !shave: seconds it takes off the turn   [default: 15]
  !shave: refused with this many seconds left or fewer
      [default: 25]
  !shave: always leaves at least (seconds)   [default: 10]
  !twist: costs (Hype Points)   [default: 40]
  !ban: costs (Hype Points)   [default: 50]
  !foul: listeners needed to confirm a foul   [default: 3]
  !foul: votes a confirmed foul takes off   [default: 2]
      Once per turn, off the speaker's side when the debate's
      vote is counted.
  !shield: costs (Hype Points)   [default: 25]
  !shield: seconds the room has to block   [default: 5]

The presets and the debate commands are under DEBATE / PAIR MODE
below.


THE MIC QUEUE AND QUEUE JUMPERS
--------------------------------------------------------------

The MIC QUEUE list in the timer is numbered 1, 2, 3... in the
order hands went up, the same order as Paltalk's Mic Queue. Only
people in the queue may take the mic, one after the other. What
happens to somebody who takes it out of turn depends on which of
three cases it is, and each case has its own setting on
Settings > General:

  1) Not in the queue at all (never raised a hand): dotted by
     default, whether the mic was free or somebody was talking.
     The dot comes off by itself a few seconds later; to talk
     they raise their hand and wait their turn. The other choice
     is "Leave them alone".
  2) In the queue, but takes a free mic ahead of their turn:
     dotted by default, and the room is told who was next.
  3) In the queue, but grabs the mic while somebody else is
     talking: left alone by default (just timed). Tick the box
     to have them dotted and the room told who they talked over.

Whose turn it is: once the mic is free, the first person in line
is told so in the room, with who is after them - "Ann, you're up
- it's your turn to take the MIC! Bob is next in line." - once
per person, also while Free mic is on, but not during a debate
or a !pair (they decide who talks). When somebody takes the mic,
"Bob has the mic" and "Alice is next in line for the MIC" follow
as before (not while Free mic is on).

Admins are never dotted for any of them, and anybody left alone
is still timed and dotted if they go over their own limit. The
only way to the front without waiting is for you to move them
there with the Top or Up button (see "Moving people in the mic
queue" below), or with !bump or !pass.

  - The dot comes off after "Take the dot off again after"
    (Settings > Time's up). The person raises their hand again
    to go to the back of the line.
  - The Jumped column on the Speakers tab counts how often each
    person took the mic out of turn (ahead of the queue, without
    being in it, or over a speaker).
  - Somebody this timer has dotted (over the limit, for a jump,
    from the Dot list, or by an admin's !dot) who sits in the queue
    while the dot is on is taken out of it ("Take dotted people
    out of the mic queue", Settings > Timing, on by default). A dotted person can't be given the mic anyway, so
    they are not left clogging up the line. The timer goes by its
    own dots only: raising a hand never makes it open anybody's
    menu, so a dot an admin put on by hand in Paltalk isn't seen.
    Untick "Take dotted people out of the mic queue" if you ever
    want a dotted person to keep their place in line.
  - Nothing is dotted in TEST MODE or while Free mic is on.
  - Try it safely: open the Practice room. Raise hands for Alice
    and then BigMike (a few seconds apart), then press "Take
    mic" for Carmen_77. Untick TEST MODE first to see her really
    dotted; the transcript then shows the message naming who is
    next. With TEST MODE on, the Activity tab says "Would dot
    Carmen_77".

Moving people in the mic queue

You can reorder the queue, and take people out of it, from the
timer instead of in Paltalk. Click a name in the MIC QUEUE list,
then press one of the buttons under it:

    Top    : Moves them to the front of the line (#1).
    Up     : Moves them one place nearer the front.
    Down   : Moves them one place further back.
    Bottom : Moves them to the back of the line.
    Remove : Takes them out of the Mic Queue. The timer asks
             "Really take ... out of the Mic Queue in Paltalk?"
             first (the practice room does not ask). Paltalk
             takes them out of its queue; they raise their hand
             again to go to the back of the line. (If Paltalk
             keeps showing their hand for a while, the timer
             leaves them out of its own queue until the hand is
             down, for ten seconds at most.)

  - How it works: the timer finds the person by typing their
    nickname in Paltalk's member search, right-clicks them,
    opens Mic Queue in the menu and clicks the same entry you
    would click by hand ("Move up", "Move down", "Move to top",
    "Move to bottom" or "Remove from Mic Queue"). Paltalk hides
    these menus from other programs, so they are read from a
    picture of the screen. The sub-menu is only clicked if the
    picture shows exactly the five entries it expects, so a
    wrong menu can never take somebody out of the queue by
    accident. You must be allowed to move people in the Mic
    Queue (an admin or the owner), and the Paltalk room window
    must be open (the timer brings it to the front).
  - The timer's own queue follows. The queue rules go by the
    order of the queue, so when you move somebody the timer
    moves them too. Move somebody to the top and they may take
    the mic without being dotted; the person who used to be
    first is now behind them, and is dotted if they take the mic
    first. A hand that goes up later still goes to the back,
    behind everybody, also behind a person you moved to the
    bottom.
  - Top and Up are greyed out for the first person, Down and
    Bottom for the last. All five are greyed out until you are
    connected and have chosen somebody. The chosen name stays
    chosen when it moves, so you can press "Up" again and again.
  - Moves you make by hand in Paltalk are followed too. Say the
    timer has Sam at #1 and you move Jo to the top in Paltalk's
    own Mic Queue: Paltalk shows Jo first, and a second or two
    later so does the timer, so Jo may take the mic without
    being dotted and Sam is dotted if he takes it first. The
    timer looks at the Mic Queue on the screen every second or
    two. The small number in front of each nickname is Paltalk's
    real place in line, and the rows themselves can be drawn in
    a different order for a while after a move (for example
    after "Move to top" the numbers change at once while the
    rows stay where they were), so the timer reads those numbers
    from the screen and puts its list in that order; only if the
    numbers can't be read does it go by where the rows are
    drawn. Paltalk does not let other programs read the
    nicknames in it, so the timer learns what each nickname
    looks like (a small picture of the letters) and tells the
    rows apart that way. It learns a nickname when the person is
    alone in the queue, or when everybody else in the queue is
    already known, or, if two or more people are in the queue
    together from the start, by using Paltalk's member search
    once for each of them (it types the nickname, takes a
    picture of the one row that is left and closes the search
    again; you may see the mouse move for a second or two, like
    when it dots somebody). It never guesses: if it can't be
    sure whose row is whose, it leaves the order as it is. What
    the screen shows is the final word on the order. For all
    this the Paltalk room window must be open and not covered by
    another window. Nothing is clicked or moved for the moves
    themselves. (Paltalk also writes a line in the room chat for
    every move, "Sam moved Jo up in the Mic queue". On the
    Paltalk we tested those lines can't be read by other
    programs, but if they ever can, the timer uses them too;
    something a person types in the chat is never taken for
    one.)
  - They act for real, also in TEST MODE (like the Tools
    buttons), because moving somebody is something you chose to
    do. In the Practice room they only change the order inside
    the timer, and "Remove" lowers the pretend hand.
  - If a button says it didn't work, the Activity tab says why,
    in plain words: "the right-click menu didn't show up",
    "their right-click menu has no Mic Queue entry - are they
    still in the queue?", "that sub-menu doesn't look like
    Paltalk's Mic Queue menu", "2 people match 'Bob' - type the
    full nickname", and so on. When a menu could not be read, a
    picture of it is saved in the logs folder
    (menu_queue_...png): send it with your bug report. Nothing
    is clicked in a menu the timer does not recognise.
  - If the member search can't be used, the timer clicks the
    person by their place in the queue as shown on the screen,
    but only when the screen shows as many people as the timer
    has in its queue.

Who gets dotted, and who does not

Here is what happens in each situation with the settings as they
come (case numbers are the three cases on Settings > General).
If you want nobody dotted at all, tick Free mic at the top of
Settings > General: it turns the whole timer off.

  - Somebody who is not in the queue takes the mic (case 1)
      Dotted at once by default, even when nobody is talking and
      nobody is waiting. Just before the dot the timer reads the
      room once more: if the person has already gone, it was a
      misread of Paltalk's list and nobody is dotted. The room
      is told why. The Activity tab lists the queue and who was
      on the mic at that moment, so a dot can always be
      understood afterwards.

  - Paltalk's list of raised hands cannot be believed
      If Paltalk's own "asking for mic" flag says yes for
      everybody, the timer stops using it and nobody is dotted
      for not being in the queue until it is sorted out (the
      Activity tab says so, once). It tries the flag again after
      about 45 seconds.

  - Somebody on the Dot list
      Dotted whenever seen undotted, never undotted by the
      timer, never timed (see Settings > Admins).

  - #3 takes a free mic while #1 and #2 are still waiting
    (case 2)
      Dotted by default: they jumped the line. #1 is named as
      next.

  - The person at #1 takes the mic and nobody is talking
      Nothing. That is their turn.

  - Sam is talking and somebody from the queue takes the mic,
    whatever their place (case 3)
      Left alone by default: they are just timed. With the case
      3 box ticked they are dotted about half a second later and
      the room is told who was talking: "Bob was dotted for
      taking the mic while Sam was talking."

  - Sam is talking and somebody not in the queue takes the mic
      Case 1 decides: dotted by default. With the case 3 box
      ticked, the message also says who they talked over.

  - Sam finishes and #1 takes the mic a moment later, or in the
    same look at the room
      Nothing. The timer looks again half a second after
      somebody takes a mic over a speaker, and if the speaker
      has gone by then it was a hand-over.

  - Sam has run out of time and was dotted, then #1 takes the
    mic
      Nothing. Sam has been silenced, so #1 is not talking over
      him.

  - Somebody takes the mic while an admin (or you, the account
    that runs the timer) is talking
      The same as anybody talking: case 1 for somebody not in
      the queue, case 3 for somebody in it.

  - An admin takes the mic, or somebody whose name colour has no
    time limit
      Never dotted. The Activity tab notes it.

  - Somebody was already on the mic when you clicked Connect
      Never dotted for that, and two people who were both on the
      mic then do not get each other dotted.

  - #1 and #2 both take a mic in the very same moment, or two
    people raised their hands at the very same moment
      Nothing. Nobody can tell who was first.

  - Somebody was in the queue but gave up their place, and later
    takes the mic
      Case 1: they are not in the queue any more.

  - #1 leaves a free mic alone for 2 minutes
      #1 loses their turn at the front (the no-show time,
      Settings > Timing), so somebody who walked away cannot
      hold everybody else up.

  - The dot could not be done
      The timer tries again quickly, eight times, then says so
      in the Activity tab so you can dot them by hand.

  - A person is "in the queue" while their hand is up, and for a
    few seconds after they lower it, because Paltalk can drop
    the hand a moment before it shows them on the mic.
  - Fast: the timer looks at the room four times a second, and
    the dot goes first. A dot never waits for an undot. The
    Activity tab shows how long it took: "Sam was dotted 0.9s
    after taking the mic."
  - A name colour can only be read when exactly one person is on
    the mic, so the untimed-colour exemption cannot protect
    someone who takes the mic while another person is talking.
    Add trusted people to the Admins list (Settings > Admins).
  - Closing the timer, or choosing a different room, removes
    every dot it was holding.
  - Try it first with TEST MODE ticked and watch the Activity
    tab. In a room where Paltalk puts someone on the mic in the
    same second they raise a hand, the timer may not have seen
    the hand yet and will dot them. If that happens a lot, put
    those people on the Admins list or use Free mic.


ADMIN COMMANDS
--------------------------------------------------------------

People on the Admins list (and the "Admins who are still timed"
list) can type these in the room:

    !dot-nickname   : Dots that person.
    !undot-nickname : Removes the dot.

Example: !dot-BigMike

  - The command must be the whole message. A sentence that only
    mentions !dot is ignored.
  - A dot given by command stays until an admin removes it.
  - Admins cannot be dotted by command.
  - A person on the "Admins who are still timed" list can use
    both commands, but is timed like everybody else.
  - Anyone who is not on either list gets a short reply saying
    only admins can use the commands (at most one a minute for
    the same person). Leave the message "A non-admin typed a
    command" empty on Settings > Messages to switch that off.
  - The commands work in TEST MODE too, but only pretend:
    Activity shows what would have happened.

Admins (or the people on the reboot list, Settings > Commands) can
also type:

    !reboot : Restarts the timer: it saves every setting, closes,
              opens again by itself and connects back to the same
              room, with every setting just as it was. What the
              chat commands had set (!mode, !vibe, !grace, !topic,
              !auto-trim, !cooldown), the speaker stats and the
              speaker's time on the mic carry over. Type it on its
              own. Not obeyed in the first 15 seconds after the
              timer connects. Settings > Commands can turn it off.


EXTRA CHAT COMMANDS (Settings > Commands)
--------------------------------------------------------------

Forty-one more commands, each with its own row on Settings >
Commands: an On tick to turn that one command off without
touching the others, and an "Admin only" tick - untick it to
let everyone in the room use that command, not just admins.
The defaults are shown below. Every command gets an answer in
the room: somebody who may not use a command, types it wrong,
or types it when it can't be used (a !stump with no Hot Seat
on, a command that is switched off) gets a short answer saying
why, and votes and bets are answered in one line every few
seconds ("Votes counted: Eve, Fay and Gus."). Those answers are
limited, so nobody can make the timer flood the room: one
answer per person every 20 seconds; somebody who isn't an admin
can type 5 commands in 10 seconds, after that the timer ignores
them until it has been quiet for a moment; and !clock, !recap
and !pairstatus asked by people who aren't admins are answered
at most once every 5 seconds.

A name you give a command can have spaces or symbols in it,
exactly as Paltalk shows it, for example "!bump Digital
Gangster" or "!pair Digital Gangster Soda Da Pimp 45". The timer
matches it against everybody it knows - whoever is in the room,
on the mic, waiting in the queue, has spoken before or is in
your lists - longest name first. A name it doesn't know is read
as a single word, unless it is marked with @. With an @ in front
of each name there is never any doubt where one ends and the
next begins: "!pair @Digital Gangster @Soda Da Pimp 45".

Times can be typed as 90, 90 seconds, 90s, 2 min or 1:30. A
plain number is always seconds: 150 is 2:30, and 230 is 3:50.
(At the end of !topic, minutes, hours and days say how long the
topic stays pinned instead.)

Capitals don't matter. These two-word commands work joined, with
a dash or with a space: !autotrim, !auto-trim and !auto trim
are all the same, and so are !cool-down, !fact-check, !set fire,
!set cap, !auto-dot, !un-pair, !un-freeze, !start-pair,
!pair-status, !pair me, !pair-lock, !score board, !time bank,
!stop survivor, !tie break, !next phase, !end court, !admin help
and !reload twists. These other words work too: !subtract
(= !sub), !timed and !time limit (= !limit), !unlimit
(= !remove), !hype (= !fire), !votes (= !tally), !leaderboard
(= !scoreboard), !lb (= !top), !elo and !stats (= !record),
!head-to-head (= !h2h), !pts (= !points), !wikipedia (= !wiki),
!definition (= !define) and !not guilty (= !innocent). The
newer modes' too: !hot seat, !stop hotseat, !stop gauntlet,
!stop swing, !stop chess, !stop team, !top hotseat, !top swing,
!self test, !next q, !peek q and !clear q; !und (= !undecided)
and !survive (= !survived).

Whatever the commands set up is forgotten when you connect again
or disconnect: pairings, debates, the topic, !mode, !vibe,
!grace, !auto-trim, cooldowns, held spots and votes - and the
Q&A queue's questions and a Swing Meter's polls. A command
never changes your saved settings, except !setfire, !setcap,
!autodot and the timed list (!limit, !remove, !change, !add,
!subtract), which are saved like the Settings page.

Commands that look alike but aren't:

  - !pass and !bump both move somebody to the front of the line.
    !pass may be used by the person speaking; !bump is for
    admins.
  - !freeze stops every clock. A debate's !pause stops only the
    speaker's clock.
  - !boost and !dock add or take time on the turn on the mic
    now. !change, !add and !subtract change somebody's own limit
    on the timed list, for every turn. During a debate, !add and
    !sub with no name change the debate's turn.
  - !mode sets a whole time preset (limit, warning, time
    check). !vibe stretches or shrinks whatever limit is in use.
    "!mode chill" (a 10-minute limit) is not "!vibe chill" (30%
    longer).
  - !grace is the queue's no-show time: how long the next person
    may leave a free mic alone. It is not the seconds to let go
    after time is up (that is on Settings > Time's up).
  - !swap with two names swaps two places in the queue. !swap on
    its own, during a debate, changes which side goes first.

    !cut name [reason]            [Admin only]
    !cut 50
        Dots whoever you name at once (no reason given), or
        posts the reason and dots them 5 seconds later. They
        must be on the mic. !cut 50 takes that percentage (1-99)
        away from the time the current speaker has left.

    !pass name                    [Everyone]
        The person speaking (or an admin) moves somebody who is
        waiting in the mic queue to the front of the line, so
        they go next. It doesn't end the speaker's own turn.
        Works like !bump, but the speaker may use it too. During
        a debate, !pass with no name is !next.

    !freeze  /  !unfreeze         [Admin only]
        Pauses every running turn's clock (for applause, a mod
        announcement, ...), a debate's as well; !unfreeze starts
        them again from where they left off. Somebody who takes
        the mic while the timers are paused starts at the
        !unfreeze. (A debate's !pause stops only the speaker's
        clock.)

    !boost 15  /  !dock 15        [Admin only]
        Adds (!boost) or takes away (!dock) seconds from
        whoever is on the mic right now, on the spot. Leave out
        the number for the default of 15 seconds (1-120). In a
        debate it is !add and !sub instead.

    !limit @name  /  !limit @name off  /  !limit   [Admin only]
        Puts somebody on the timed list (Settings > Admins,
        Personal time limits) with the room's time limit, saved
        there. !limit @name off takes them off again; !limit on
        its own posts the whole list. Admins are never timed.
        Put @ in front of somebody who isn't in the room.

    !remove @name                 [Admin only]
        Takes that person off the timed list, saved there: they
        have the room's time limit again, for a turn on the mic
        now too. The same as !limit @name off; !unlimit @name
        works too.

    !change @name 5:00            [Admin only]
        Sets that person's own time limit to exactly the time
        typed: 10 seconds to 1 hour (300, 5:00, 90s, 2 min, 1
        hour). Puts them on the timed list if they aren't on it.
        It counts at once, for a turn on the mic too.

    !add @name 60  /  !subtract @name 60   [Admin only]
        Gives or takes 1 to 3600 seconds (1 hour) from that
        person's own limit. Not on the list yet: they start from
        the room's limit and are put on it. A limit is never
        more than 1 hour or under 10 seconds. !sub is !subtract.
        It counts at once, for a turn on the mic too. During a
        debate, !add 30 with no name changes the debate's turn.

    !clock                        [Everyone]
        Posts exactly how long is left for whoever is on the
        mic, or the average turn length so far if nobody is.
        During a debate: for whose turn it is.

    !mode debate|story|rapid|chill   [Admin only]
        Changes the mic limit, final warning and time-check
        interval all at once, until you connect again:
          debate = 3:00 limit, warn at 20s left, check every 30s
          story  = 5:00 limit, warn at 30s left, check every 60s
          rapid  = 1:00 limit, warn at 10s left, check every 15s
          chill  = 10:00 limit, warn at 60s left, check every 120s
        Clears any !vibe scaling and any !topic time limit still
        pinned from earlier (the topic itself stays), so the new
        mode actually takes effect. Not the same as !vibe chill.

    !grace 90                     [Admin only]
        Changes the queue's no-show time: how long the next
        person in line may leave a free mic alone before it
        opens to everyone else. Same number as "Next in line
        must take a free mic within" on Settings > Timing, but
        only until you connect again: 0 to 3600 seconds, 0 = no
        limit. Leave out the number to hear the current setting.
        Despite the name, it is not the seconds to let go after
        time is up.

    !bump name                    [Admin only]
        Moves somebody who is waiting to #1 in the mic queue -
        Paltalk's own queue and the timer's, like the Top button
        does. They must have their hand up.

    !swap name1 name2             [Admin only]
        Swaps two people's places in the timer's own queue
        (Paltalk's own queue isn't touched). Both must be
        waiting in the queue. During a debate, !swap with no
        names changes which side goes first instead.

    !hold  /  !back               [Everyone]
        Lets someone step out of the queue for a moment and
        reclaim their exact place later with !back.

    !snipe                        [Everyone]
        A trusted regular (the snipe list, Settings > Commands)
        who has their hand up jumps to the front once per
        connection for a quick turn of exactly 30 seconds.

    !pair name1 name2 [sec]       [Admin only]
        Two people take turns: whoever is speaking is cut at the
        limit (their own number, or a default from Settings >
        Debate) and the other is next. While paired, anybody
        else who takes the mic is dotted at once. !pair with no
        names, or !unpair, turns it off; it also clears itself
        once both have used up their time, unless !pairlock is
        on, and when one of them has been out of the room for a
        minute. Somebody who lets go early keeps what is left for
        their next turn. If one of the two is already talking,
        their pair time starts now.

    !pair name1 name2 mod name3 [sec]   [Admin only]
        Same as above, but brings in a THIRD person as moderator:
        they can take the mic any time, with no limit, and are
        never dotted for it. Built for two debaters and a
        moderator keeping things on track.

    !pairme name [sec]            [Everyone]
        Anyone - not just admins - can ask to be paired with
        someone. That person must type !accept or !decline; the
        request expires after two minutes if nobody answers. If
        neither of the two is an admin, an admin has to type
        !accept as well, because everybody else is kept off the
        mic while a pairing is active (Settings > Debate, "Two
        people who aren't admins need an admin's OK to pair up"
        [default: On]). Two people who aren't admins can't
        replace a pairing or a debate that is running.

    !accept  /  !decline          [Whoever got the request]
        Answers a !pairme or !challenge request sent to you (an
        admin's !accept or !decline answers for two people who
        have agreed and are waiting for an admin). The one who
        sent a request can type !decline to take it back.

    !pairlock on|off              [Admin only]
        Normally a pairing ends once both people have used up
        their time. Turning this on keeps the same two people
        paired turn after turn until !pair (with no names) or
        !unpair is used. Only while a pairing is active.

    !unpair                       [Admin only]
        Ends the current pairing (or debate) right now, and tells
        the room who ended it.

    !gong                         [Everyone]
        5 different people typing !gong within 10 seconds cuts
        whoever is currently on the mic. The room hears how many
        more votes are needed - the votes cast close together in
        one message, at most every 5 seconds. The number, the
        seconds and whether admins can be gonged are in the !GONG
        part of Settings > Commands.

    !encore                       [Everyone]
        3 different people typing !encore within 15 seconds of a
        turn ending gives that person 60 extra seconds the next
        time they are back on the mic. Nobody can vote for their
        own encore. Typed after that window closes, the room is
        told it's too late instead of nothing happening. All
        three numbers (votes, extra seconds, seconds to vote) are
        in the !ENCORE part of Settings > Commands.

    !vibe chill|hype|heated       [Admin only]
        Scales the mic limit relative to whatever !mode is
        currently active: chill = x1.3, hype = unchanged,
        heated = x0.7. Until you connect again. Also clears any
        !topic time limit still pinned from earlier, for the
        same reason as !mode. Admins only by default, because it
        changes everybody's mic time.

    !bet 1:50  /  !bet 150        [Everyone]
        Guess how long the current speaker will hold the mic,
        like a clock: !bet 150 (or !bet 1:50) is 1 minute 50
        seconds, !bet 300 is 3:00, !bet 45 is 45 seconds. When
        they finish, the closest guess is named with how far
        off it was, and the other guesses are listed. Nobody
        can bet on their own turn.

    !auto-trim on|off             [Admin only]
        While on, shortens every new turn by 20 seconds whenever
        8 or more people are waiting in the queue, and back to
        normal once the line is short again. Leave out on/off to
        just flip whatever it currently is.

    !cooldown @name 5             [Admin only]
    !cooldown remove @name
        Dots the named person right now and keeps them off the
        mic for this many minutes (1-1440; 5 if you give none;
        "2 hours" works too). The dot comes off by itself when
        the time is up; if it is taken off before that and they
        try the mic, they are dotted again. !cooldown remove
        @name ends it early and takes the dot off. The @ is
        needed. Its options (the minutes when none are typed,
        the most allowed, whether it dots at once, the "over"
        message, admins) are in the !COOLDOWN part of Settings
        > Commands.

    !topic text [sec] [how long] [every N]  [Admin only]
        Pins a topic. The room sees "Topic pinned: ..." at once,
        and the topic again every 10 minutes while it stays
        pinned (Settings > Commands, the !TOPIC part: 3, 5, 10,
        15 ... 50 or 60 minutes, or only once). It is not posted
        each time somebody takes the mic unless you tick that
        there. "every 15" at the end sets how often for that one
        topic: !topic Guns every 15 (every off = only once;
        !topic every 15 changes only that).
        It is posted as "The Topic in the room is: Guns.
        Limit: 2 minutes." - only "The Topic in the room is" is
        bold.
        The topic can be long (up to 400 letters) and have
        spaces, question marks and slashes in it:
        !topic is he going to prison today or tomorrow? yes/no
        How long it stays pinned: minutes, hours or days at the
        end (1 minute to 30 days) - !topic Guns 30 min,
        !topic Guns 2 hours, !topic Guns 3 days (also 30m, 2h,
        3d, "for 2 hours"). When that time is up the topic
        clears itself and the timer posts "The pinned topic was
        cleared." Without it, the topic stays until you clear it.
        Each turn's own time limit (10-1800 seconds): seconds,
        minutes and seconds, or a plain number of SECONDS from
        15 to 1800 that is a multiple of 5 - !topic Guns 90,
        !topic Guns 45 sec, !topic Guns 2:30. Careful: !topic
        Guns 230 gives 3:50 turns, not 2:30 - type 150 or 2:30
        for two and a half minutes. Both together: !topic Guns
        90 2 hours (1:30 turns, pinned for 2 hours).
        "!topic World War 2" is all topic; put it in quotes to be
        sure (!topic "Top 10" 90). !topic 120 or !topic 2 hours
        changes only that for the topic that is pinned. !topic
        with nothing after it (or !topic clear, off, unpin,
        remove) clears it now. A new connection starts with no
        topic pinned.

    !recap                        [Everyone]
        Posts how many turns there have been, the average
        length, who was cut fastest, and who earned the most
        encores.

    !slap name                    [Admin only]
        Bounces the named person from the room (Paltalk's own
        Bounce) and posts that they got slapped. Not a dot: they
        can come back unless you also ban them in Paltalk.
        Whether the room is told, and whether it works on
        admins, are in the !SLAP part of Settings > Commands.

    !factcheck @question  /  !fc @question   [Admin only]
        Looks a claim up in Google's Fact Check Tools and posts
        the verdicts real fact-checkers published, with a link
        - three side by side (up to 6), in one message. The
        question goes after an @ and is read whole, however
        long: !fc @is the earth flat. Also !fc compare
        @question, !fc vs snopes politifact @question, !fc img
        picture-link and !fc sites. Needs a free key (Settings
        > Commands). See COMMANDS.txt for the details.

    !search ap @question                     [Admin only]
        The same, on one fact-checker's site only: !search ap
        @moon landing, !search reuters @election fraud, !search
        usatoday @vaccines, !search cnn @question. Any site
        shortcut (!sites) or a web address. Shares !factcheck's
        switches and waits.

    !sites                                   [Everyone]
        Posts every fact-check site shortcut people can use
        with !search (ap, reuters, usatoday, ...) in one
        message. Then a 2-minute cooldown for the whole room:
        the first person who tries sooner is told why and how
        long is left, then nobody is answered until it's over.
        Admins have no cooldown. Set on the !SITES card of
        Settings > Commands.

    !fire  /  !cap                [Everyone]
        Crowd reactions. While somebody is on the mic - timed
        or not, in a debate too - react with !fire (or !hype)
        for a good point and !cap for nonsense. One vote each -
        a !fire or a !cap - for each person on the mic; it all
        starts over when the speaker lets go of the mic, for the
        next person or the same one again. After each vote the
        room sees how many more the next message needs, and who
        voted ("Alice: 1 fire - 2 more for EARLY HYPE (by
        Ann)"). The messages, at 3, 6
        and 10: "3 users gave FIRE to @Alice", "ON FIRE",
        "UNSTOPPABLE" for !fire; "3 users called CAP on
        @Alice", "MAJOR CAP", "CERTIFIED CAP" for !cap;
        CERTIFIED CAP also AUTO-DOTs the speaker: "AUTO-DOT:
        @Alice has been muted for 15s!", and the undot follows
        (never an admin or the debate's moderator; !autodot
        switches it). Extras: FIRE BONUS (+10 seconds at 8
        fires), MIC SHIELD (10 fires: the crowd's !gong and
        the cap dot can't cut them), CAP PENALTY (-10 seconds
        at 8 caps), RECEIPT CHECK (10 caps). When the turn
        ends: "Turn Recap for @Alice: 4 Fires | 1 Cap" (the
        bigger count first).
        A second vote gets "you already used !fire on @Alice
        this turn." Each has three numbers on Settings >
        Commands (1 to 99), one for each tier (3, 6, 10); !cap's
        Tier 3 is CERTIFIED CAP and the dot. The speaker can't
        react to their own turn,
        and debaters can't react at all. !fire and !cap each
        have their own On and Admin only boxes (Admin only
        ticked = only admins can use it; unticked = everyone in
        the room), and their own "works on admins too" box:
        untick it and that one doesn't count while an admin is
        talking.

    !setfire 3 6 10  /  !setcap 3 6 10   [Admin only]
        Sets !fire's (or !cap's) three tiers in one command,
        each number higher than the one before it (for !cap the
        third is the dot). One number sets Tier 1 and the other
        two at twice and three times it: !setcap 5 = 5 / 10 /
        15. Up to 99. Saved, the same as changing the numbers on
        Settings > Commands; !fire's and !cap's are separate, so
        !cap can be harder to reach. !setcap reset = 3 / 6 / 10.
        The room is told "[gear] [Bot] !cap tiers updated to:
        5 / 10 / 15 votes." Anything else gets "[warning]
        Usage: !setcap <tier1> [tier2] [tier3] (must be
        ascending, e.g., !setcap 3 6 10)".

    !autodot on  /  !autodot off  [Admin only]
        Switches AUTO-DOT - the dot at !cap's Tier 3 (CERTIFIED
        CAP) - on or off, for serious or formal rounds. Saved,
        the same as its tick on Settings > Commands. The room is
        told "[gear] [Bot] Auto-Dot on Max Cap is now ON (15s
        mute)." or "... is now OFF."; !autodot alone says which
        it is. Anything else gets "[warning] Usage: !autodot on
        / !autodot off".

    !help  /  !commands  [Admin only]
        Every command the person may use, a few lines of them -
        first the room's line:
          [clipboard] ROOM COMMANDS: !fire (Hype speaker) |
          !cap (Flag cap - 10+ caps = Auto-Dot) | !guilty /
          !innocent (Jury vote)
        then "MORE:" (!clock, !recap, !pass, !hold, !gong,
        !bet, !define, !record, !points, !w / !l, !shave,
        !twist, !ban, !shield, !reuters, !apnews... - whichever
        Settings > Commands
        has on and open to everyone) and, with Debate Mode on,
        "DEBATE:" (!challenge, !pairstatus, !vote1 / !vote2,
        !tally, !scoreboard, !join, !stump, !pro, !sway,
        !tag...). An admin also gets the judge's line and the
        admins' lines - every command there is.
        The number is !cap's Tier 3; with AUTO-DOT off it says
        "!cap (Flag cap/doubt)".

    !adminhelp  /  !help admin  [Admin only]
        Only the judge's line and the admins' lines:
          [scales] JUDGE: !objection (Pause clock) | !overruled
          (Resume) | !sustained [sec] (-Time penalty)
          [gear] ADMIN: !court @P @D [Topic] | !judge @User |
          !endcourt | !setcap <t1 t2 t3> | !autodot on/off |
          !dot-name / !undot-name | !cut ...
          [mic] ADMIN DEBATE: !presets | !timebank ...
        !help all is the same as an admin's !help. The judge of
        a court case may use it too and gets the judge's line.

    !help hotseat / swing / qa / chess / tagteam  [as !help]
        That mode's commands, in one line: "HOT SEAT: !hotseat
        @Host [topic] (admin) starts it | !join / !leave the
        line | !stump or !survived after each turn | ..."

    !define @word  /  !wiki @topic  [Everyone]
        The word or topic goes after an @: !define @filibuster,
        !wiki @Electoral College.
        !define posts a short definition from Wiktionary - or,
        for a name, a movement or a phrase the dictionary hasn't
        got, Wikipedia's summary. Several words are looked up
        as one phrase first; with no entry for it, Wikipedia is
        used only when the article's title has those words,
        otherwise each word is defined in the one message
        (!define @cracker rapper: "not in the dictionary as a
        phrase; word by word: cracker (noun): ... | rapper
        (noun): ..."). !wiki posts the first two
        sentences of Wikipedia's article, with its link. Free,
        no key needed; only the word or topic is sent, never who
        asked. Each person then waits 2 minutes before using
        either again. Tick Admin only (Settings > Commands) to
        keep it to the Admins list.

    !reuters  /  !reuters war  /  !reuters politics  [Everyone]
    !apnews  /  !apnews war  /  !apnews politics  [Everyone]
        The newest Reuters stories (!reuters) or AP stories
        (!apnews) on wars and politics, in one message:
        "REUTERS - LATEST ON WAR & POLITICS: WAR: ... (21 min
        ago) | POLITICS: ... (45 min ago)" (AP NEWS - ...), with
        the newest of each kind. !reuters war or !apnews politics
        gives only that kind. Then that command has a 10-minute
        cooldown for everybody who isn't an admin (3 to 60
        minutes on Settings > Commands); admins never wait, and
        their use starts no cooldown. Posted only when typed,
        never by itself. The news card of
        Settings > Commands switches each one Off, On for admins
        only, or On for everybody (the default).

    !ask question  [Everyone]
        A question for the speakers waits in line. The question
        itself isn't posted, so the room isn't flooded; whoever
        asked gets one short answer: "Ann, your question is #2
        in line. It goes to the speakers when an admin types
        !nextq." - or why it wasn't taken: "Bob, your question
        wasn't taken - it needs at least 15 characters." A @ in
        front is fine. 15 to 140 characters, one waiting
        question per person, 25 at most, no links and no
        all-capitals shouting (Settings > Debate). Every new
        question is answered; the same one sent again within 2
        minutes isn't answered twice, and the Activity tab shows
        every question.

    !nextq  /  !peekq  /  !delq 2  /  !clearq  [Admin only]
        !nextq posts the oldest question: "AUDIENCE QUESTION
        from Ann: Is the draft coming back? Alice and Bob, take
        it on. (2 more waiting)" - in a debate it names both
        sides, in the Hot Seat the host and whoever is up (the
        Hot Seat's host may use !nextq too). !peekq lists what
        is waiting, !delq takes one out by its number, !clearq
        empties the line. They share !ask's On box; the Admin
        only box is !ask's alone.

    !selftest  [Admin only]
        Checks the newer modes without touching the room: a
        scratch copy of the timer with a pretend room plays the
        Q&A queue, the Hot Seat, the Swing Meter, !chess, the
        four-name !team and !tag, then posts one line:
        "SELFTEST: 20 of 20 checks passed - ..." (or which
        ones failed).

Admins and the extra commands: !cut, !cooldown and !slap work on
an admin too unless you untick that command's own "works on
admins too" box (in its own part of Settings > Commands). !gong
has its own choice too: everybody, admins too, or everybody
except admins.

The Elo, Hype Points, sabotage and turn-vote commands (!win,
!record, !points, !grant, !w / !l, !shave, !twist, !ban,
!shield, !debate) are under DEBATE / PAIR MODE below.


DEBATE / PAIR MODE
--------------------------------------------------------------

A structured, multi-phase version of !pair for a real debate:
opening statements, rebuttal rounds and a closing statement,
with seven ready-made presets so you don't have to time anything
by hand, plus a tagteam (2v2) mode, a chess-clock time-bank
mode, a three-way Survivor Mode, audience voting with a nightly
leaderboard, one-time prep time per side, and short aliases. It
has its own settings page (Settings > Debate) with one tick that
switches all of it on or off. The debate commands have no On and
Admin only ticks of their own: who may use each one is shown
below. Plain !pair / !pairme / !accept / !decline work with or
without Debate Mode on, and a plain flat-seconds pairing ("!pair
name1 name2 45") still works while Debate Mode is on. With it
off, an admin who types a debate command is told so.

The Hot Seat, the Swing Meter, !chess, the four-name !team and
!tag belong to Debate Mode too; they are further down.

Starting a debate

    !pair name1 name2 preset          [Admin only]
    !pair name1 name2 120/60/30       [Admin only]
        Starts a structured debate instead of a plain
        flat-seconds pairing, using a preset name or your own
        custom timing (seconds per round, same for both sides - 2
        numbers = opening/closing, 3 = + a rebuttal round, 4 = +
        a second rebuttal round, up to 6). The debate begins once
        both have their hands up or are on the mic. Plain "!pair name1 name2 45" (a
        number, not a preset name) is completely unchanged.

    The seven built-in presets:

        classic   (the default, ~14 min total) Opening 3 min
                  each, Rebuttal 1: 2 min each, Rebuttal 2: 1 min
                  each, Closing 1 min each. Warns at 30s, 10s left.
        rapid     (~5 min total) Opening 1 min each, Rebuttal 1:
                  45s each, Rebuttal 2: 30s each, Closing 30s
                  each. Warns at 15s, 5s left.
        blitz     (~4.5 min total) Opening 1 min each,
                  Rebuttal 45s each, Closing 30s each. Warns at
                  15s, 5s left. !blitz @A @B starts it at once.
        crossex   (~12 min total) Opening 2 min each, then each
                  side gets 2 minutes to question the other
                  directly, then Closing 2 min each. The asker
                  holds the mic and the clock during their turn.
        timebank  (also typed chess; 5 min each unless a time
                  is typed) Each debater gets one bank of time
                  instead of rounds. Their clock runs only while
                  they are on the mic, so they pass it back and
                  forth as often as they like. Warns at 2m, 1m,
                  30s, 10s left in a bank. At 0:00 they get the
                  seconds to let go, then they are muted for the
                  rest of the match. It ends when both are out -
                  or when one is out and the other stays off the
                  mic for 20 seconds.
        deepdive  (~24 min total) Opening 5 min each, Rebuttal 1:
                  3 min each, Rebuttal 2: 2 min each, Closing 2
                  min each. Warns at 1m, 30s, 10s left.
        tagteam   (2v2, ~16 min total) Opening 2 min each (first
                  person from each team, then the second), then
                  Rebuttal and Closing split the same way, 1 min
                  each. Needs !team first (below).

    !presets                           [Admin only]
        Posts the preset names and their lengths in the room, in
        one message.

    !timebank name1 name2 [time]       [Admin only]
        Starts a time bank debate (the timebank preset above).
        5, 5 min, 300 or 4:30 is each debater's bank; nothing
        typed = Settings > Debate. "mod name" adds a moderator,
        as with !pair.

    !chess name1 name2 [time] [topic]  [Admin only]
        The same time bank, with a topic in the opening line:
        "DEBATE: Alice vs Bob [timebank, 5:00 each] - Topic:
        Gun laws." !stopchess (or !stop chess) calls it off.

    !challenge name [preset]           [Everyone]
        Sends someone a direct 1v1 debate challenge (classic
        preset if none is named); they have 45 seconds to
        !accept or !decline. Works the same way as !pairme, just
        for a structured debate instead of a plain pairing - an
        admin's !accept is needed too when neither is an admin.

    !team A name1 name2                [Admin only]
    !team B name1 name2                [Admin only]
        Sets one side's two members for a 2v2 tagteam debate. As
        soon as both sides are set, the match starts
        automatically.

    !team name1 name2 name3 name4 [topic]  [Admin only]
        All four at once: the first two against the last two,
        set up straight away. !stopteam calls it off (or clears
        a side set up with !team A / !team B).

    !tag             [The speaker or their partner, or an admin]
        In a running tagteam the partner takes over the rest of
        the turn: "TAG! Carol takes over from Alice - 1:10
        left. Take the mic." Once a turn. The winner is still
        the room's !vote1 / !vote2.

    !startpair                         [Admin only]
        Starts the debate right now instead of waiting for both
        sides to raise their hand (or be seen on the mic) first.

Running a debate

    !next                              [The active speaker, or an admin]
        Ends the current turn early and hands off to the other
        side. Short alias: !n. A bare !pass (no name) does the
        same thing during an active debate. The active speaker
        can use it on themselves too, except during a few
        "protected" seconds right at the start/end of a turn - an
        admin can always use it regardless. A time bank debate
        has no turns: once one debater is out of time, !next from
        the other (or an admin) ends the match.

    !yield                             [The active speaker]
        Hands the rest of your turn to the other side at once:
        "Alice yields! Bob, you're on the spot - the last 2:00 of
        the turn are yours." Their clock starts when they take
        the mic, then the debate goes on as planned. A turn can
        be yielded once - not with under 5 seconds left, not in
        prep time, and not in a time bank debate.

    !swap                              [Admin only, debate active]
        The side that goes second goes first, from the next
        round on. The round being spoken is finished as it was:
        nobody is interrupted, skipped or heard twice. Not in a
        time bank debate. (Outside a debate,
        "!swap name1 name2" is the different, plain queue-swap
        command above.)

    !pause  /  !resume                 [Admin only]
        Freezes or restarts the active speaker's clock (for a
        technical issue, applause, etc). If they let go of the
        mic meanwhile, their turn waits for them.

    !add 30  /  !sub 30                [Admin only]
        Adds or takes away 1 to 3600 seconds (1 hour) from the
        current turn; with no number 15. !subtract is !sub. In a
        time bank debate, !add 30 name gives that debater 30
        seconds (no name: whoever spoke last); time given to
        somebody who is out unmutes them. Anybody else's name:
        their own limit on the timed list (!add @name above).

    !prep                              [The active speaker, or an admin]
        Spends your side's one-time prep bank (45 seconds by
        default, 0 = off, Settings > Debate) before your turn
        properly starts. Each side gets this once per debate.

    !pairstatus                        [Everyone]
        Posts whose turn it is and how long they have left - or,
        outside a debate, the plain pairing if one is active.

    !unpair                            [Admin only]
        Ends the debate (or a plain pairing) right now.

    Short aliases: !p = !pair, !n = !next, !up = !unpair.

Audience voting and the leaderboard

    In the closing minutes of every debate the room picks the
    winner. Voting opens by itself when the Closing round starts
    (in a time bank debate: when the two banks have 2 minutes
    left between them) and stays open a minute after the debate
    ends. Then the winner is posted and goes on tonight's
    leaderboard. The debaters and the moderator can't vote.

    !vote1  /  !vote2                  [Everyone]
        One vote each; voting again changes it. !vote 1, !vote A
        or !vote and a debater's name work too.

    !tally                             [Everyone]
        Posts the votes so far ("LIVE VOTE: Alice 5, Bob 3").
        The timer also posts it by itself, at most every 30
        seconds and only when it changed.

    !scoreboard                        [Everyone]
        Posts tonight's top 5 (wins-losses). Also typed
        !scorebored, !leaderboard or !leaderbored. !scoreboard
        yesterday posts the night before; !scoreboard 2026-12-05
        a night by its date.

    !voting name1 name2 [time]         [Admin only]
        Opens a vote between any two people, by name. A time like
        2 min sets how long it stays open (15 seconds to 60
        minutes). Naming the two in the debate opens the
        debate's own vote.

    !vote open / close / cancel        [Admin only]
        Opens voting now (also for a plain !pair), closes it now
        and posts the winner, or throws this vote away.

    A night runs until 6 in the morning, so a debate night past
    midnight stays one night. Every night's leaderboard is kept
    in debate_leaderboard.json next to the program, one for each
    room. Settings > Debate has the voting tick, its numbers and
    buttons to post tonight's leaderboard or start it over.

Elo ratings and win streaks

    !win @winner @loser                [Admin only]
        Records a debate's result. Both ratings change by the
        Elo formula and the room sees it in one message:
          [trophy] MATCH RESULT: Alex def. Jordan | [chart]
          Elo: Alex 1016 (+16), Jordan 984 (-16)
        Everybody starts at 1000. The winner gains up to 32 -
        more for beating somebody rated higher, at least 1 -
        and the loser loses the same, but never goes below
        100. There are no draws. Win streaks are called out at
        3 (HEATING UP), 5 (UNSTOPPABLE) and 10 (DOMINATING);
        beating somebody on a streak of 3 or more says STREAK
        ENDED, and a loss puts a streak back to 0. A win gives
        15 Hype Points and a loss 5. Put @ in front of each
        name, or "quotes" around it, so names with spaces
        work: !win "The Truth 101" "Debater X". The first
        letters of a name are enough when only one name starts
        that way. The same two people again within 10 minutes
        is refused (typed twice?).

    The audience vote of a one-on-one debate records its
    result by itself, in the vote's own message:
      AUDIENCE VOTE: Alice wins, 4 to 1 over Bob! | [chart]
      Elo: Alice 1016 (+16), Bob 984 (-16) | [money] +10 Hype
      Points to 5 voters
    A tie, or a vote nobody voted in, leaves the Elo as it
    was. So !win is only needed for a debate without a vote,
    or when "The audience vote records the debate's Elo
    result by itself" is unticked on Settings > Debate.

    !undo                              [Admin only]
        Takes the last result back - a !win or an audience
        vote's - so both people are exactly as they were
        before it.

    !record [name]                     [Everyone]
        Somebody's rating, rank, wins-losses, win percent,
        streak and best streak, the !fire and !cap they got on
        their debate turns, and their Hype Points. No name:
        your own. Also typed !stats or !elo. With them, the Hot
        Seat ("HOT SEAT: 2 stumps in 5 tries, held it 1x
        (stumped 1 of 4)") and the Swing Meter ("SWING: 1 win in
        2 (best +25)").

    !top                               [Everyone]
        The 5 best-rated debaters who have at least 3 rated
        debates. Also typed !lb.

    !h2h @a @b                         [Everyone]
        How two people have done against each other, and who
        won their last one. One name: you against them.

    !tophotseat  /  !topswing          [Everyone]
        TOP GIANT SLAYERS: the most Hot Seat hosts stumped
        (also !topgauntlet). TOP PERSUADERS: the most Swing
        Meter wins. Five places each.

    The ratings are kept in debate_elo.json next to the
    program, one list for each room. On Settings > Commands
    the "win" row's Admin only box is for !win and !undo, and
    the "record" row's for !record, !top, !h2h, !tophotseat
    and !topswing.

Hype Points

    Everybody has Hype Points (starting at 0) to spend on
    sabotage. A debate win gives 15 and a loss 5, for taking
    part. Everybody who voted in a debate - !vote1 / !vote2 or
    !w / !l - gets 10 once its vote closes. Points never go
    below 0.

    !points [name]                     [Everyone]
        How many Hype Points somebody has. No name: your own.
        Also typed !pts.

    !grant @name 50                    [Admin only]
        Gives somebody Hype Points, or takes some away with a
        minus number (!grant @Bob -20):
          [money] HYPE POINTS: Mod gave Bob +50 - Bob has 50
          now.
        Anything that isn't a whole number is refused.

Sabotage

    During a debate turn the audience can spend Hype Points to
    make it harder for the speaker. The room is told first:
      [bomb] INCOMING SABOTAGE from Ann: TIME SHAVE (-15s)!
      Type !shield (25 pts) within 5 seconds to block!
    If nobody blocks it within 5 seconds, it lands
    (UNBLOCKED). The debaters can't sabotage, there is one
    sabotage per turn (a blocked one counts too), and the
    points are spent either way - unless the turn ends before
    it lands; then they go back.

    !shave                             [Everyone]
        30 points: takes 15 seconds off the speaker's turn. It
        never leaves fewer than 10 seconds, and is refused
        with 25 seconds or less left.

    !twist                             [Everyone]
        40 points: a random rule for the rest of the speaker's
        turn - QUESTIONS ONLY, NO I/ME/MY, 3 SENTENCES,
        ACTUALLY, STEELMAN, NO FILLER, RAPID RECEIPTS, YES/NO
        ONLY, ONE-SENTENCE CLOSE or DOUBLE STAKES (every !fire
        and !cap on the speaker counts twice). For your own
        twists, put them in twists.txt next to the program,
        one per line ({name} = the speaker; a line starting
        with # is skipped), then type !reloadtwists (Admin
        only) or connect again.

    !ban word                          [Everyone]
        50 points: the speaker can't say that word (3 letters
        or more) for the rest of the turn. If they do,
        listeners type !foul. When 3 different listeners have,
        FOUL CONFIRMED takes 2 votes off the speaker's side
        when the debate's audience vote is counted (once per
        turn).

    !shield                            [Everyone]
        25 points: blocks the sabotage that was just announced
        (BLOCKED - the sender's points stay spent). Anybody
        but the sender and the speaker's opponent may shield
        it; the speaker may shield themselves. Not the same as
        the MIC SHIELD of the !fire tiers.

    Every price and number here has its own box on Settings >
    Debate, and each command its own row on Settings >
    Commands.

Turn votes and quick debates

    !w  /  !l                          [Everyone but debaters]
        Scores the debate turn that is on: !w for a good one,
        !l for a bad one.
          [thumbs up] Ann gives Alice a W (1W / 0L this turn).
        Each listener's latest vote on a turn counts, and the
        next turn's line says how the last one did ("Alice's
        Opening: 3W / 1L."). When the debate's audience vote
        is counted, each side's W minus L (less its confirmed
        fouls) is added to its votes.

    !debate @A @B [180 120 60]         [Admin only]
        Starts a three-round debate (opening, rebuttal,
        closing) at once: 3:00, 2:00 and 1:00 each, or your
        own seconds (15 to 1800 each).

    !blitz @A @B                       [Admin only]
        The same with 1:00, 0:45 and 0:30 (the blitz preset).

    !end                               [Admin only]
        Finishes the debate now and counts its vote at once:
        the winner, the Elo and the voters' Hype Points in one
        message ("DEBATE ENDED by Mod. AUDIENCE VOTE: ...").

    !cancel                            [Admin only]
        Calls the debate off: no vote, no Elo.

Survivor Mode

    !survivor name1 name2 name3        [Admin only]
        Three debaters, one mic. In Round 1 and Round 2 each one
        speaks 1:30 in turn. Then the room has 45 seconds to vote
        one of them off with !boot, and nobody may take the mic
        while it votes. The last two debate a championship round,
        2:00 each, and the room picks the champion with !vote1 /
        !vote2. It starts once all three raise their hands, or
        when an admin types !startpair.

    !boot 1  /  !boot 2  /  !boot 3    [Everyone but the three]
        Votes that debater off (!boot name works too). Each
        person's latest vote counts. An admin's !next closes the
        vote at once.

    A tie: the tied debaters get 30 seconds each to plead their
    case, then a 20-second sudden-death vote between only them.
    Tied again: a coin flip.

    !tiebreak 1  /  !tiebreak name     [Admin only]
        Settles a tie at once: that one is out.

    !stopsurvivor                      [Admin only]
        Calls the match off.

    The one voted off is dotted for the rest of the match; the
    dot comes off when it ends. A debater who leaves the room
    forfeits: during the rounds the other two go straight to the
    championship, and in the championship the other one wins.

Courtroom Mode

    !court plaintiff defendant [topic]  [Admin only]
        Starts a court case at once:
          [scales] COURT IS IN SESSION [scales] | Plaintiff:
          @Alice vs. Defendant: @Bob | Case: Taxes - @Alice
          has 60s for Opening Statement!
        No topic = "General Dispute". The mic is theirs alone,
        like a debate: anybody else who takes it is dotted, and
        so is one of them out of turn. Each clock starts when
        they take the mic; a turn ends when they let go or the
        time runs out.
          1. Opening statements, 60 seconds each: the
             plaintiff, then the defendant ("Time! @Bob now has
             60s for Opening Statement!").
          2. Cross-examination, 30-second turns, two rounds:
             "Cross-Exam Round 1! @Alice has 30s for
             Rebuttal!", then "@Bob has 30s to respond!"; the
             defendant's last turn is the "Final Rebuttal!".
             The room's !cap reaching Tier 3 here (with AUTO-DOT
             on) dots the speaker for 10 seconds and skips the
             rest of the turn; the room is told "AUTO-UNDOT:
             @Alice's mute penalty has expired." when the dot
             comes off. In the openings it is only the message.
          3. The jury: every mic is locked and the room has 30
             seconds to vote.
          4. The verdict: "VERDICT: GUILTY (3-1) - @Alice wins
             the case!" or "VERDICT: INNOCENT (3-1) - @Bob wins
             the case!". A tied jury goes to the side the room's
             !fire minus !cap liked better over the case (a dead
             heat: the plaintiff): "TIE-BREAKER VERDICT: Jury
             tied (2-2), decided by room Fire/Cap score - @Bob
             wins!"
        A debater who leaves the room forfeits the case.

    !guilty  /  !innocent  [Everyone but the two and the judge]
        The jury's vote: !guilty for the plaintiff, !innocent
        (or !not guilty) for the defendant. While the jury is
        out, !p and !d work too. Each person's latest vote
        counts. The room is told whose votes were counted
        ("Jury votes counted: Eve and Fay."), never who voted
        what.

    !judge name  [Admin only]
        "JUDGE ASSIGNED: @Judy is now presiding over the
        court!" - for this case and the next ones. Never one of
        the two ("Active debaters cannot be assigned as
        Judge."). The judge is never timed or dotted and
        doesn't vote. !judge off: no judge.

    !objection  /  !pause  [The judge or an admin]
        Stops the clock: "OBJECTION! Clock paused at 34s by
        Judge @Judy!". The speaker is dotted until the ruling
        (Settings > Debate). Already paused: "The court clock
        is already paused."

    !overruled  /  !resume  [The judge or an admin]
        "OVERRULED! Clock resumed - @Alice has 34s remaining."
        The dot comes off. Not paused: "The court clock is not
        currently paused."

    !sustained [seconds]  [The judge or an admin]
        The clock goes on minus the penalty (10 seconds when
        none is typed): "SUSTAINED! -10s penalty to @Alice (24s
        remaining)." At 0 the turn is over. It works without
        an objection too.

    !nextphase  /  !next  [Admin, or the speaker for their turn]
        Ends the turn now; during the jury, the verdict now.

    !endcourt  /  !court end  [Admin only]
        Calls the case off: "COURT ADJOURNED: the case was
        called off by Boss."

    The times, the rounds and the objection's dot are on
    Settings > Debate. !pairstatus says where the case is.

Hot Seat

    !hotseat name [topic]   (or !gauntlet)   [Admin only]
        One host against every challenger, at once:
          HOT SEAT: Alice takes on every challenger for 10:00 -
          Topic: Taxes. Type !join to get in line: 1:30 each,
          then the room votes !stump or !survived.
        The mic belongs to the host and whoever is up; anybody
        else who takes it is dotted.

    !join  /  !leave                   [Everyone]
        Into the line, or out of it. When nobody is up you are
        called at once: "CHALLENGER #1: Bob vs Alice, 1:30.
        Bob, raise your hand or take the mic within 10
        seconds." Nobody shows in time: skipped. The host and
        anybody who has had a turn can't join. !leave during
        your own turn steps down.

    !stump  /  !survived               [Everyone but the two]
        After each turn: "TIME! Did Bob stump Alice? Vote !stump
        or !survived - 10 seconds." Each person's latest vote
        counts, and a tie goes to the host. The result and the
        next call are one message: "STUMPED! Bob stumped Alice,
        4 to 2. CHALLENGER #2: ..." A challenger still on the
        mic after the time (and the debate's seconds to let
        go) is dotted.

    !next  /  !extend [s]  /  !pause  /  !resume
                                       [The host or an admin]
        !next ends the turn now, closes the vote now, or skips
        a challenger who hasn't shown. !extend gives the
        challenger 30 more seconds (or the number typed; !add
        works too, !sub takes time away). !pause and !resume
        stop and restart every Hot Seat clock.

    !stophotseat  (or !stopgauntlet, !end, !unpair)
                                       [The host or an admin]
        Ends it now. The time running out ends it too - a turn
        that is on is finished first - and so does the host
        leaving the room. One message: "HOT SEAT OVER: Alice
        faced 5 challengers - stumped 2 times, survived 3.
        Giant slayers: Bob, Dee!" Every result goes on each
        person's !record.

Swing Meter

    !swing name1 name2 [topic]         [Admin only]
        The first argues PRO, the second CON. First the room is
        polled: "SWING METER: Gun laws. Alice argues PRO, Bob
        argues CON. Before they start, where do you stand? Vote
        !pro, !con or !undecided - 30 seconds." Then a debate
        of 3:00 turns, PRO first, two each (it starts when both
        raise a hand, or !startpair), opened by the first poll:
        "SWING BASELINE: 4 PRO, 2 CON, 1 undecided. DEBATE: ..."
        After the last turn the room is polled again, and the
        result is one message:
          SWING RESULT (Gun laws): PRO 40% -> 60%, CON 40% ->
          30%, undecided 20% -> 10% | Alice +20, Bob -10 | 2
          changed their minds | WINNER: Alice moved the room
          most!
        A swing is the change in PRO's share (for PRO) or CON's
        (for CON), in percentage points.

    !pro  /  !con  /  !undecided (!und)  [Everyone but the two]
        Your answer in either poll; your latest counts. Ten
        seconds before a poll closes the room hears how many
        have voted.

    !sway A  /  !sway B                [Everyone but the two]
        During the debate: who is moving you right now (or
        !sway @name). Each turn's line shows it: "[Round 2 -
        PRO] Alice - 3:00. Live sway: Alice 3, Bob 1."

    !end  /  !stopswing  (or !stop swing, !cancel)  [Admin only]
        !end moves it on now: the first poll closes, the debate
        ends (the last poll opens) or the last poll closes.
        !stopswing calls it off with no result.

    The Hot Seat's and the Swing Meter's times are on Settings >
    Debate.

Names with spaces or symbols in them should be marked with @ to
be read in full, for example:
    !pair @Digital Gangster @Soda Da Pimp classic
    !pair @Digital Gangster @Soda Da Pimp mod @Ref Erie 180
    !team A @Alice @Carol        then        !team B @Bob @Dana
    !team @Alice @Carol @Bob @Dana Taxes
    !hotseat @Digital Gangster Border security
    !swing @Digital Gangster @Big Mike Gun laws
    !survivor @Digital Gangster @Alice @Big Mike
    !court @Digital Gangster @Alice Pineapple on pizza
    !voting @Digital Gangster @Big Mike 2 min

For a plain-English walkthrough of every command above, see HOW
TO USE EVERY COMMAND.txt.


TOOLS TAB
--------------------------------------------------------------

Connect to your room first. These buttons check that the timer
works with your copy of Paltalk.

    Read the room now        : Reads Paltalk's member list once.
                               Activity then shows who is on the
                               mic and who has a hand up.
                               Nothing is changed in the room.
    Send                     : Posts the line in the box next to
                               it in the room right now. It
                               posts for real, even in TEST
                               MODE.
    Dot / Undot              : Really dots or undots the
                               nickname you typed, even in TEST
                               MODE. Try it on a friend. Keep
                               the Paltalk room window visible;
                               your mouse moves for a second or
                               two.
    Run diagnostics          : Saves a report of what this copy
                               of Paltalk shows the timer.
    Inspect Paltalk          : Right-clicks a name, opens the
                               member search and saves what
                               Paltalk showed (text and
                               pictures).
    Capture right-click menu : Right-click a nickname in Paltalk
                               within 10 seconds and it records
                               the menu.
    Show chat it can read    : Prints the last few chat lines
                               the timer can see in Activity.
    Open logs folder         : Opens the folder where the daily
                               logs and the reports above are
                               saved.


TROUBLESHOOTING
--------------------------------------------------------------

No Paltalk rooms found

Join the room in Paltalk first, then click Refresh. If Paltalk
was started as administrator, right-click the timer and choose
"Run as administrator" too.

Nothing shows under ON THE MIC, or the status dot is not green

Open Tools and click Read the room now. If it reports a problem,
click Run diagnostics.

Someone took the mic out of turn and was not dotted

  - Is TEST MODE ticked (Settings > General)? The Activity tab
    then says "Would dot ..." and nobody is really dotted.
  - Is Free mic ticked on Settings > General (the badge at the
    top says FREE MIC)? Then the timer is off and nobody is
    dotted. The first line in the Activity tab when the timer
    starts says whether the queue is being enforced.
  - Is the person on your Admins list, or an untimed name
    colour? Admins are never dotted. The Activity tab says "Not
    dotted: they are an admin or untimed". A name colour only
    counts when the person is alone on the mic.
  - Was the person already on the mic when you clicked Connect?
    They are never dotted for that.
  - Look in the Activity tab right after it happened. A line
    starting NOT IN QUEUE (took the mic without raising a hand)
    or QUEUE JUMP (was in the queue, but behind others) means
    the timer saw it and tried to dot. A line saying "can't tell
    who was first" means two people raised their hands at the
    same moment, or were already in the queue when you clicked
    Connect. A line saying "had already let a free mic go by"
    means the front of the line left a free mic alone longer
    than the no-show time on Settings > Timing. A line saying
    "Not dotted: taking the mic while somebody else is talking
    is just timed normally now" means somebody in the queue took
    the mic while somebody else was on it: case 3 on Settings >
    General, left alone unless that box is ticked. "Queue jump
    ... Not dotted" means case 2 is unticked; "NOT IN QUEUE ...
    Not dotted" means case 1 is set to "Leave them alone".
  - If you see no line at all, the timer did not see the person:
    check that the ON THE MIC list in the timer window shows
    them. If the MIC QUEUE list is empty while Paltalk's Mic
    Queue is not, run Tools > Run diagnostics while two people
    are in the queue, and include the file in your bug report.
  - If it says "Couldn't dot ...", the dot itself failed (see
    "It does not dot anyone" below). You must be an admin or the
    owner of the room.

Someone was dotted for taking the mic out of turn and should not have been

  - Check the Activity tab. The line starting "NOT IN QUEUE" or
    "QUEUE JUMP" says who was next in line. The person's hand
    must have been up before they took the mic: if Paltalk gave
    them the mic within a second of the hand going up, the timer
    may not have seen the hand yet.
  - The timer learns the queue by watching hands go up. People
    who were already in the queue when you clicked Connect count
    as equal: they are never judged against each other. It
    cannot know their real order.
  - Add trusted people to the Admins list (Settings > Admins).
    Admins are never dotted.
  - To switch the timer and the queue off for a while, tick Free
    mic at the top of Settings > General. To be more patient
    with someone at the front who is slow to take the mic, raise
    "Next in line must take a free mic within (seconds)" on
    Settings > Timing.
  - To take a dot off early, type !undot-nickname as an admin,
    or remove it by hand in Paltalk.

A button under the MIC QUEUE list did not work

  - Read the red line in the Activity tab ("Mic queue - Move up
    Sam: FAILED - ..."). It names the problem.
  - Make sure the Paltalk room window is open and that you are
    an admin or the owner, so Paltalk's right-click menu has Mic
    Queue in it. Try it by hand once: right-click somebody in
    the Mic Queue and look for "Mic Queue" in the menu.
  - "N people match 'Bob' - type the full nickname": the member
    search finds nicknames by the letters in them, so two people
    in the queue whose nicknames both contain the same letters
    ("Bob" and "Bobby") can't be told apart. Move one of them by
    hand in Paltalk instead.
  - If it says "doesn't look like Paltalk's Mic Queue menu" or
    "no Mic Queue entry", send the picture saved in the logs
    folder (menu_queue_...png) with your report. If your Windows
    screen scaling is unusual, the picture shows what the timer
    saw.
  - Moved somebody by hand in Paltalk and the MIC QUEUE list did
    not follow? Give it a second or two first: the screen has to
    show the new order twice before the timer believes it. Then
    check that the Paltalk room window is open and not covered
    by another window (the timer looks at the queue on the
    screen), and that the Mic Queue in Paltalk shows the same
    people as the timer's list. The Activity tab says "The timer
    can't tell Paltalk's mic queue order from the screen right
    now: ..." with the reason when it stays stuck, and "Learning
    what the nicknames in the Mic Queue look like" when it is
    using the member search to learn them. If it still does not
    follow, run Tools > Run diagnostics and read the "Mic Queue"
    section: "Queue on the screen" says whether the order was
    told by Paltalk's queue numbers or by where the rows are
    drawn, and lists the rows it found (with "closest known
    look" showing which learned nickname each row looks like)
    and whether each can be read ("ink" is the share of the
    picture that is letters; "not usable" means the row is
    covered or blank), "Nicknames the timer can tell apart" says
    how many it has learned, and "Last time the member search
    was used" says how that went. Send that file with your
    report. Also see "Moving people in the mic queue" above.

The timer notices people a few seconds late

  - Look in the Activity tab for "Paltalk is slow to answer:
    reading the room took ...s". It says how long Paltalk took
    to answer the timer, in seconds, split into the room list
    and the chat. Under 0.3 seconds each is normal.
  - Every dot's line ends with "[1.4s: window 0.1, find 0.6,
    menu 0.3, read 0.1, click 0.3]": the time in total and where
    it went. A big "find" means Paltalk's window is slow to
    describe itself; a big "menu" means its right-click menu is
    slow to open. Send me those lines if a dot is slow.
  - How long after the person grabbed the mic it was dotted is
    in the line "Sam was dotted 0.9s after taking the mic."
  - Paltalk itself can be the slow part: it may take a moment
    after somebody clicks the mic before its own list shows them
    on it, and a timer cannot know that. Close the other room
    windows you are not using and keep Paltalk's window open
    (not minimized).
  - The room is looked at four times a second
    ("poll_interval_ms" in config.json, 250). Lowering it
    further does not help when Paltalk takes longer than that to
    answer.

It does not dot anyone

  - Untick TEST MODE (Settings > General).
  - Make sure you are an admin or the owner of the room.
  - Keep the Paltalk room window visible on screen, not
    minimised.
  - Is the person on your Admins list? Admins are never dotted.
  - Open Tools > Inspect Paltalk and send the files it saves in
    the logs folder.

A dot did not come off

  - The timer keeps trying: a few quick tries, then every 20
    seconds, then once a minute, for up to 30 minutes. The
    Activity tab shows each try. After the 4th failed try it
    raises a red alert, "Couldn't remove ...'s dot yet - the
    timer keeps trying", and if it gives up after 30 minutes it
    says "please undot them by hand".
  - Keep the Paltalk room window visible and not covered by
    other windows: the timer needs the mouse for a second or
    two.
  - If the person left the room, the timer looks for them once a
    minute and takes the dot off if they come back.
  - You closed the timer, or it closed, while somebody was
    dotted. Closing the timer takes every dot off first. If one
    could not be taken off (or the program was killed), the
    timer remembers who it was in still_dotted.json and takes
    that dot off the next time you connect to the same room (and
    says so in the room, if the dot was still on). A note older
    than 12 hours is ignored.
  - To take a dot off right now, type !undot-nickname as an
    admin, use "Undot" on the Tools tab, or remove it by hand in
    Paltalk.

!dot or !undot is ignored

The person typing it must be on the Admins list, spelled exactly
as in Paltalk, and you must have clicked Save after changing the
list. The command must also be the whole message.

Things to know while it runs

  - Keep the Paltalk room window open and not covered by other
    windows. The timer right-clicks names in it to dot people.
  - When it dots or undots someone, your mouse moves by itself
    for a second or two. Let it finish.

The program closed by itself, or a window looks wrong

The timer catches unexpected problems and keeps running. It
writes each one, with the time, to crash.log in the logs folder
(Tools > Open logs folder). If it has to stop, it first shows a
box that says what failed and where (press Ctrl+C to copy the
box's text) and writes the same details to crash.log. The file
startup.log in the same folder lists every step of the latest
start, so when the program opens and closes at once, its last
line shows how far it got. (Keep mt_symbols.txt, which Build
EXE.bat writes next to the program, together with the .exe: it
lets the box name the function that failed.) If someone was
dotted at that moment, the timer takes their dot off the next
time you connect to that room (see "A dot did not come off"
above); to do it sooner, take it off by hand in Paltalk.
Problems the program caught and carried on from (Paltalk not
answering, a setting that couldn't be saved...) are written with the time to error_log.txt in the
same folder; open it first if something misbehaves. Please send
crash.log, startup.log and error_log.txt to SodaDaPimp.

A second copy does not open

Only one copy of the timer can run from the same folder, because
two copies would fight over the same room and dot people twice.
Starting it again just brings the running window to the front.
If you cannot see it, look for it in the taskbar. If the program
says it is already running but cannot find its window, open Task
Manager (Ctrl+Shift+Esc), end every PALTALK MIC TIMER entry and
start it again.

Building it yourself stops with "cannot find ... default-manifest.o"

This happens when the C++ compiler (MinGW) is installed in a
folder with a space in its name, for example C:\Users\Your
Name\... GCC passes the path of its default-manifest.o to the
linker without quotes, so the linker reads it as two files.
Build EXE.bat works around it by itself: it builds with a copy
of GCC's settings that leaves out that one step (the program's
own manifest is still built in). If it still fails on your PC,
install MinGW-w64 into a folder without a space (for example
C:\mingw64) and run Build EXE.bat again.

Still stuck

Open Tools, click Run diagnostics, and send the report plus the
newest file from the logs folder to SodaDaPimp.

--------------------------------------------------------------

PALTALK MIC TIMER 6.0 - created and coded in C++ by SodaDaPimp.
Copyright SodaDaPimp 2026.
This is an independent tool. It is not made by, endorsed by or
affiliated with Paltalk.
