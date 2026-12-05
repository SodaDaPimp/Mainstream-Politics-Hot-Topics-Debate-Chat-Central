PALTALK MIC TIMER 6.0
Created by SodaDaPimp
Copyright SodaDaPimp 2026
==============================================================

A mic timer and admin helper for Paltalk chat rooms.

## Screenshots

| | |
|---|---|
| ![Screenshot](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/My%20Snapshot.jpg) | ![Screenshot](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/My%20Snapshot_1.jpg) |
| ![Screenshot](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/My%20Snapshot_10.jpg) | ![Screenshot](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/My%20Snapshot_11.jpg) |
| ![Screenshot](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/My%20Snapshot_2.jpg) | ![Screenshot](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/My%20Snapshot_3.jpg) |
| ![Screenshot](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/My%20Snapshot_4.jpg) | ![Screenshot](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/My%20Snapshot_5.jpg) |
| ![Screenshot](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/My%20Snapshot_6.jpg) | ![Screenshot](https://raw.githubusercontent.com/SodaDaPimp/Mainstream-Politics-Hot-Topics-Debate-Chat-Central/refs/heads/main/My%20Snapshot_7.jpg) |

CONTENTS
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
  Sounds
  Tools tab
  Troubleshooting


WHAT IT DOES
--------------------------------------------------------------

PALTALK MIC TIMER 6.0 keeps a Paltalk voice room fair. It
watches who is on the mic, times each turn, warns people as time
runs out, and dots (restricts) anyone who goes over the limit.
It tells the room why, then takes the dot off a few seconds
later. It also shows the mic queue, plays sound effects (a bell
when time is up, and more), and lets your admins dot and undot
from the chat by typing !dot-nickname and !undot-nickname.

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
    tagteam mode, a chess-clock time-bank mode, and prep time -
    on top of simple two-person pairing with !pair.
  - A Free mic switch turns the timer off for everyone: no time
    limit, no warnings, no dots. With it off, the mic queue is
    strict: only people in the queue may take the mic. Anyone
    who takes it without raising a hand first, or ahead of
    people who are still waiting, is dotted at once and told why
    in the room.
  - Lets admins dot and undot from the chat with !dot-nickname
    and !undot-nickname.
  - Posts a mic check if the person on the mic goes silent.
  - Shows an animated poster card in the banner. Use the
    built-in waving-flag poster, your own picture (a GIF, PNG or
    JPG), or switch it off.
  - Plays sounds on your speakers and, if you set it up, into
    the room. It can even click Paltalk's mic button for you to
    do that.
  - One small program. Nothing to install.


WHAT IS NEW IN 6.0
--------------------------------------------------------------

New in this release

  - Fixed: chat commands - !topic above all - were sometimes not
    seen at all. The timer reads the room's chat text, and it
    guessed how that text was stored from its oldest lines. Once
    those were the timer's own bold-letter posts, the guess went
    wrong and the whole chat came back as one letter, so nothing
    anybody typed was noticed until those lines scrolled away.
    The text is now read the way Windows hands it over, with no
    guessing. Long topics with spaces and punctuation work
    (!topic what do you think about this? yes/no), up to 400
    letters.
  - Fixed: Paltalk refused long messages with "Unexpected error
    (rc 2505)" - !rules above all - when a letter style was on.
    Look-alike letters count double to Paltalk, and every letter
    of the line was swapped. Now only the START of each message
    is styled: the person's name ("Alice has the mic."), or a
    tag and the name after it ("[TIMER] Alice ..."), or else the
    first word or two ("You must have ..."). The rest is plain.
  - Fixed: the bold start of every message. "Ask Paltalk to show
    the start of each message bold, bigger and red" never reached
    the room: Paltalk sends a line the moment the timer hands it
    over, as plain text, before any formatting could be put on
    it. That box is now "Make the start of every message, and
    every nickname in it, bold", and it uses the bold letters
    that do show - on every message the timer posts, command
    answers included, with no need to pick a letter style. Every
    nickname in a message is bold too, not only one at the start
    ("4 more !gong votes needed to cut SodaDaPimp off the mic",
    "Created By SodaDaPimp"). A message you were typing in the room
    is put back afterwards, and the window you were in comes
    back to the front. If the room can't be brought forward, the
    message still goes out in plain letters instead of not at all.
  - Fixed: "!topic clear" (or off, unpin, remove) pinned a topic
    called "clear". It takes the topic down now, like !topic on
    its own.
  - New: !reboot restarts the timer from the room - handy from
    your phone when you are away from the PC. It saves every
    setting, closes, opens again by itself and connects back to
    the same room. What the chat commands had set (!mode, !vibe,
    !grace, !topic, !auto-trim, !cooldown), the speaker stats and
    the speaker's time on the mic carry over. Settings > Commands
    has its on/off tick and the list of who may use it (empty =
    the admins).
  - The Top / Up / Down / Bottom / Remove buttons under the MIC
    QUEUE list use the same lettering as the sidebar.
  - Fixed: somebody dotted for going over the time was sometimes
    never undotted, though the timer posted "your dot has been
    removed" - mostly people with a hand up (in the Mic Queue).
    Paltalk's menu for them has extra lines in it, and the timer
    read the wrong line, so it thought the dot was already off or
    clicked the wrong entry. It now reads the menu's first entry
    (Restrict / Remove Restrictions) itself, wherever the other
    lines are.
  - The timer never gives up taking its own dot off while it is
    in the room. It keeps trying (every minute, then every 5
    minutes after half an hour) and says in the Activity tab when
    it needs a hand. It no longer posts "your dot has been
    removed" while the dot is still on.
  - A time's-up dot that Paltalk answered late (the timer thought
    it failed, but it went through) still comes off. An admin's
    own dot is still left alone.
  - Somebody who left the room while their dot was waiting to
    come off gets it taken off as soon as they type in the chat
    again.
  - The bar at the bottom of the Settings pages says "Not saved
    yet - press Save." in full (the old wording was cut off).
  - New: a topic can clear itself. Minutes, hours or days at the
    end of !topic say how long it stays pinned - !topic Guns 30
    min, !topic Guns 2 hours, !topic Guns 3 days - and when the
    time is up the timer posts "The pinned topic was cleared."
    A plain number or seconds is still each turn's time limit
    (!topic Guns 90); "2 min" now means how long the topic
    stays, not 2-minute turns.
  - !rules: an admin who asks again only waits 3 seconds (everybody
    else still 8), and a !rules that is held back says so in the
    Activity tab instead of doing nothing.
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
    alike (!pass/!bump, !freeze/!pause, !boost/!add, !mode/!vibe).
  - Removed: the choice "Dot them, but keep timing" for somebody
    who takes the mic without being in the queue. A dotted person
    can't use the mic, so there was nothing left to time. The
    choice is now Dot them or Leave them alone; if your
    config.json still has the old choice, it is read as Dot them.
  - A Save button on every Settings page, General and Time's up
    included. Ticks, numbers and choices still save by
    themselves; Save writes everything at once, and the bar
    says when it was last saved. A change is no longer lost when
    Windows shuts down or signs out within a second of it, and a
    number box past its limits shows the number that was really
    saved once you click away.
  - Fixed: every chat command was checked one by one, and everything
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
  - New: "Who the crowd's !gong works on" on Settings > Commands -
    "Everybody, admins too" (the default) or "Everybody except
    admins". It replaces the old "!gong can target an admin too"
    tick and keeps whatever that tick was set to.
  - !pass typed by an admin who isn't speaking now says who moved
    the person up ("Boss moved Bo to the front of the line") instead
    of naming the speaker as if they had passed the mic.
  - !unpair (or !up) now clears a !team side that was set up for a
    tagteam that never started.
  - Only the most important words are bold now, and the rest of
    each message is plain: every nickname (a name's 's included -
    "tomhillbilly's mic"), the time warnings ("10 seconds left",
    "Time limit: 2 minutes 30 seconds", "dotted in 3 seconds",
    "the 2.5-minute limit"), the warnings ("time is up",
    "dotted", "wrap up"), !gong, !encore, cooldown, and a short
    header at the start ("Topic pinned:", "Debate presets:").
    The grace warning, the dot messages, !slap, !dot/!undot,
    Debate Mode and the pairings all look alike.
  - !topic: only "Topic pinned" is bold; the topic itself is
    posted exactly as it was typed.
  - New: a timer emoji after every time warning ("Time limit:
    2 minutes [timer]", "Paired: A and B, 60s [timer] each",
    "1 minute 30 seconds [timer] left for Bob." - "left" stays
    plain - "the 2-minute limit [timer]"),
    a studio mic emoji after "next in line for the MIC" where it
    ends a sentence and a red dot after "dotted" ("Bob is next in
    line for the MIC [mic] Jumping The line gets you dotted [red
    dot]", "Bob was dotted [red dot] for going over the 2-minute
    limit [timer]"; not "couldn't be dotted"), a bell after "time
    is up" ("Bob, time is up [bell] Release the mic or you will
    be dotted [red dot] in 3 seconds.") and at the end of the
    final warning ("10 seconds [timer] left - please wrap up
    [bell]"). There is no period after an emoji the timer puts
    in, and
    eyes in front of "Nobody is on the mic to gong." and a
    target at the end of "... got slapped out of the room by
    Mod! [target]", and scissors in front of !cut in the timer's
    replies and in "Bob was [scissors] cut by Mod.", and a mic
    at the end of "Bob is not on the mic [mic]", and people in
    front of "isn't in the room" ("Bob [people] isn't in the
    room."). Every other message the timer posts gets one emoji
    of its own that fits what it says: a green light on the
    Connected line and a wave on the Disconnected one, a tick
    when a dot or a cooldown comes off, a muted speaker after "no
    audio detected", a pushpin on a topic, pause and play on
    !freeze/!unfreeze, plus and minus on !boost/!trim, a ballot
    box on the !gong and !encore votes, crossed swords on a
    debate, a trophy when it is complete, a light bulb on a reply
    that shows how to type a command, a lock on "only admins can
    use", a warning sign when something couldn't be done, and so
    on. A message that already has an emoji gets no more, and a
    message you wrote yourself gets one only where it says
    something the timer knows. Like the bold letters, they are
    only there while they are on, and a line with an emoji is
    typed into the room's own text box like a bold one (the
    bot's hidden box would drop the emoji).
  - The "next in line" message is now "Bob is next in line for
    the MIC. Jumping The line gets you dotted." A saved one still
    in the old default wording takes the new one; one you wrote
    yourself is kept.
  - Every announcement is ONE message, never several in a row,
    so the room isn't spammed. Paltalk refuses a message that is
    too long ("Something went wrong - Unexpected error
    (rc-2605)"), so it never reaches the room: one longer than
    300 characters is cut short at a word, with "..." on the end.
    !presets is one short message too, with only the preset
    names bold.
  - !rules is gone, with its "Room rules" box on Settings >
    Messages. Typing !rules in the room does nothing now.
  - !pair @Name1 @Name2 @Name3 180 works: a third @name with no
    "mod" in front of it is the moderator. It used to be refused.
  - Fixed: "Bob was dotted" and "Bob, your dot has been removed"
    sometimes never showed in the room, while the dot itself went
    on and came off. To dot or undot somebody the timer types
    their name into Paltalk's member search box, and the keyboard
    could still be there when the next line was typed into the
    room: the Enter went to the search box, the line stayed in the
    room's text box, and the next post replaced it. Now the timer
    checks that Paltalk really took each line (the box empties);
    if it didn't, it clicks the room's text box and presses Enter
    once more, and a line that still won't go is never called
    sent. "Your dot has been removed" also waits until 3 seconds
    after the timer's last line, so it never comes in one burst
    with "was dotted" and "next in line", and it is tried again if
    it couldn't be posted. The room is now told about every dot
    the timer takes off - also a dot left over from before a
    restart, or one from a dot try that said it failed but went
    through - but never about one that was already off.
  - Tests: 771 automated tests pass.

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

  - New: !factcheck. Type !factcheck followed by a question or
    claim and the bot checks it against real, published
    fact-checkers (Google's Fact Check Tools) and/or Google's
    Gemini AI (with live Search turned on), then posts the
    answer back in the room. Each source has its own free API
    key box and its own On/off tick on Settings > Commands - the
    boxes now show grey hint text ("Put your Gemini API key
    here", "Put your Google Fact Check Tools API key here") so
    it is obvious what goes where. See COMMANDS.txt for full
    step-by-step setup instructions for both keys.
  - New: !factcheck never just gives up on a free Gemini key.
    If Gemini's live-search quota is used up (common on a
    brand-new key with no billing account linked - no card is
    required to use the bot at all), it automatically retries
    the same question without live search, answering from
    Gemini's own knowledge instead and saying so in the reply.
    If Gemini's model is simply busy for a moment ("high
    demand" / HTTP 503), it waits a couple of seconds and tries
    once more before giving up. If Gemini still can't answer
    after that, it falls back to Fact Check Tools as a last
    resort instead of showing Gemini's raw error.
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

The timer saves your settings in config.json, its logs in a logs
folder and your own sounds in a sounds folder. All three are
created next to the .exe, which is why it should live in its own
folder. A fourth file, still_dotted.json, only appears while the
timer has a dot it could not take off yet, and the timer deletes
it once the dot is off.


WHAT HAPPENS DURING A TURN
--------------------------------------------------------------

This is the default behaviour with a 2-minute limit. Every time
and message below can be changed in Settings.

    0:00             : Someone takes the mic. Their timer
                       starts, and the room reads: "Sam has the
                       mic. Time limit: 2 minutes." (You hear a
                       soft pop.) If you set "Announce a new
                       speaker after" to a number of seconds,
                       the room hears it after that wait, which
                       stops quick taps from filling the chat.
    0:30, 1:00, 1:30 : A time check: "1 minute 30 seconds left
                       for Sam."
    1:50             : The final warning: "10 seconds left -
                       please wrap up." (Three quick beeps.)
    2:00             : Time is up. The bell rings. The room
                       reads: "Sam, time is up. Release the mic
                       or you will be dotted in 5 seconds."
    2:05             : Still talking? The timer dots Sam, plays
                       a double ding, and tells the room why:
                       "Sam was dotted for going over the
                       2-minute limit. Raise your hand to get
                       back in line."
    2:10             : The dot comes off by itself and the room
                       reads: "Sam, your dot has been removed."
                       (A chime.) Sam can raise a hand to get
                       back in the queue.

  - Grace period set to 0? The bell and the dot both happen at
    2:00, with no warning message in between.
  - The timer never gives up on taking its own dot off. If
    Paltalk doesn't take it, the timer keeps trying (every
    minute, then every 5 minutes after half an hour) and only
    posts "your dot has been removed" once the dot is really
    off. The Activity tab says when you should undot somebody
    by hand. Somebody who left the room has the dot taken off as
    soon as they type in the chat again, and whoever is still
    dotted when the timer is closed is undotted when it next
    connects.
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
    audio detected - please check your mic." and plays a buzzer.
  - When it connects and when it disconnects, the timer posts a
    one-line credit message: "<room> Mic Timer Connected.
    Created By SodaDaPimp" and "<room> Mic Timer Disconnected
    From The Room." (<room> is whatever is in the Room box). That
    is built in and cannot be switched off.


THE MAIN WINDOW
--------------------------------------------------------------

The window has the same layout all the time: a banner at the
top, a control strip with a guide line under it, the speakers on
the left and six tabs on the right. The brick wall behind
everything is only decoration.

Top and left

    Banner and poster          : The graffiti banner
                                 ("Mainstream Politics Hot
                                 Topics Debate Chat Central",
                                 sprayed on a brick wall under a
                                 strip of caution tape), and in
                                 the top right a little animated
                                 poster card. The built-in
                                 poster is a waving American
                                 flag that plays at its own
                                 speed; an animated GIF of your
                                 own does too. Click it to jump
                                 to the next picture. You can
                                 switch it off or use your own
                                 picture (see "Using your own
                                 picture" below).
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

The six tabs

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
    Soundboard : Buttons for every built-in sound and every .wav
                 file in your sounds folder. See Sounds below.
    Settings   : Every option, on six pages: General, Time &
                 queue, Time's up, Admins, Messages and Sounds.
                 Explained one by one below.
    Tools      : Five numbered cards that check the timer works
                 with your copy of Paltalk, and the buttons to
                 send us a report if something does not. See
                 Tools tab below.

Using your own picture

The banner poster can be a picture of your own: a GIF (animated
or not), a PNG or a JPG (also called JPEG, the kind a phone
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
     make sure Show the poster in the banner is ticked.

  2. Press Choose your own picture... and pick a .gif, .png,
     .jpg or .jpeg file. (Quicker: drag a picture file from a
     folder and drop it onto the timer window.)

  3. That is it. The banner starts showing it right away, and
     the line under the button says "Using your own picture:
     <file name>".

  4. To go back, press Use the built-in poster.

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
  - If your picture file goes missing or breaks, the timer falls
    back to the built-in poster and writes a warning in
    Activity.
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

  Keep this window on top of other windows   [default: Off]

  Bold text in this window (after a restart)   [default: Off]
      Draws every word in the timer's own window in bold. Takes
      effect the next time the program starts. (It does not
      change how the room sees the messages - see Messages.)

  Show the poster in the banner   [default: On]
      Shows the poster in the top-right corner of the banner.
      "Choose your own picture..." picks a .gif, .png or .jpg
      (or drag a picture onto the window); "Use the built-in
      poster" goes back to the one that comes with the program.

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
      Posts the final warning and plays its sound this many
      seconds before time is up. 0 = no final warning.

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
      Unticked, people who go over only get the warning and the
      bell: nobody is dotted for going over. (Taking the mic out
      of turn is set separately, on General.)

  Seconds to let go after time is up, before the dot   [default: 5]
      The bell rings when time is up, then they have this long
      to let go. 0 = the dot comes the moment time is up.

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
      warning, bell and dot follow their own limit. Lines the
      timer can't read are listed in Activity and left out.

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
      times people, rings the bell and dots. The Activity tab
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
          warning's "wrap up" get a bell. "Nobody is on the mic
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
      (then it is used on the same words).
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
    {speaker}     : the person who was talking

Each message on the page says when it is posted. The ones about
taking the mic out of turn are:

  - Dotted for not being in the queue: case 1 on General.
  - Dotted for jumping the line: case 2. {next} is who was next.
  - Dotted for talking over somebody: case 3 (and case 1 when
    the case 3 box is ticked). {speaker} is who was talking.

Reset messages puts every message back to its original words.

Commands
~~~~~~~~

Each of the 24 extra commands has an On box and an Admin only
box (unticked = anybody in the room may use it). Press Save
after changing them. What each command does is under ADMIN
COMMANDS below.

  !cut, !cooldown and !slap work on admins too   [default: On]
      Unticked, those three do nothing to anybody on the Admins
      list, the same as !dot-name.

  Who the crowd's !gong works on   [default: Everybody, admins too]
      Everybody, admins too - or Everybody except admins. Chosen
      separately from the box above, because anybody can vote
      with !gong.

  !gong: votes needed to cut the speaker off   [default: 5]
      Different people typing !gong within 10 seconds.

  !encore: votes needed for 60 extra seconds   [default: 3]
      Different people typing !encore within 15 seconds after a
      turn ends.

  !factcheck: look for a published fact-check first   [default: On]
  !factcheck: ask Gemini when no fact-check is published   [default: On]
      Each has its own free API key box. Either key alone is
      enough.

  The snipe list   [default: Empty]
      Trusted regulars who may use !snipe.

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

The presets and the debate commands are under DEBATE / PAIR MODE
below.

Sounds
~~~~~~

There is no Sounds page in the window any more. The sounds still
play, and are set in config.json (Open config.json on General):
sounds_enabled, sound_volume, room_sound_device, sounds_take_mic
and sound_cues. What the settings below do is unchanged.

Sounds card:

  Sounds ON   [default: On]
      Untick to silence everything: the timer's sounds and the
      soundboard.

  Volume (0 - 100)   [default: 80]
      How loud the sounds are.

  Send the room's sound through   [default: Same as my speakers]
      Which audio output carries the sounds meant for the room.
      Leave it alone unless you use a virtual audio cable. See
      Sounds below.

Take the mic to play sounds card:

These settings let the timer click Paltalk's mic button so the
room really hears your sounds. How it works and how to set it up
is explained in full under "Playing sounds on your mic" below.

  Take the mic automatically to play sounds into the room   [default: Off]
      The timer clicks Paltalk's mic button, plays the sound
      into the room, then lets go. Only sounds whose Room (mic)
      box is ticked in Settings > Sounds use it. It never clicks
      anything in TEST MODE.

  Play each sound the moment it happens   [default: On]
      Ticked: each sound takes the mic as it happens, even while
      someone is talking. Unticked: the timer only takes the mic
      when nobody is on it, so the room hears the sounds at the
      end of a turn.

  How should the timer press Paltalk's mic button?   [default: Automatic]
      Click once to talk, click again to let go (Lock Mic), Hold
      the button down while the sound plays (Push To Talk), or
      Automatic (hold a Push To Talk button, click a Lock Mic
      button).

  Delay before the sound starts (milliseconds)   [default: 1200]
      How long to wait after clicking the mic before the sound
      starts. Raise it if the very start of a sound is cut off.

  Give up on a sound if the mic stays busy (seconds)   [default: 12]
      How long a sound may wait for its turn on the mic before
      it is skipped.

Which sound plays for which event card:

One row per event. Speakers = you hear it on this PC. Room (mic)
= the room hears it. Pick which sound plays with the Sound
button and press Test to hear it.

    Someone takes the mic          : Default sound: Pop;
                                     Speakers: Yes; Room (mic):
                                     No
    Final warning (time almost up) : Default sound: Heads-up
                                     beeps; Speakers: Yes; Room
                                     (mic): Yes
    Time's up (limit reached)      : Default sound: Bell;
                                     Speakers: Yes; Room (mic):
                                     Yes
    Someone gets red-dotted        : Default sound: Double ding;
                                     Speakers: Yes; Room (mic):
                                     Yes
    Dot removed                    : Default sound: Chime;
                                     Speakers: Yes; Room (mic):
                                     No
    Dead air (mic open, no sound)  : Default sound: Buzzer;
                                     Speakers: Yes; Room (mic):
                                     No

The built-in sounds are Bell, Double ding, Chime, Heads-up
beeps, Fanfare, Air horn, Buzzer, Pop, Tick-tock 10 sec,
Tick-tock 5 sec and Horse race caller. The program makes them
itself; there is nothing to download. You can also pick any .wav
file from your sounds folder.

Tick-tock and the horse race caller

Both are made for the Final warning (the last seconds before the
limit), but you can give them to any event. Open Settings >
Sounds, press the Sound button on the "Final warning" row and
choose one. Press Test to hear it. They are also on the
Soundboard tab.

  - Tick-tock 10 sec / 5 sec: a wall clock ticking and tocking,
    speeding up toward the end. It lasts 10 (or 5) seconds, so
    match it to "Final warning: seconds before time is up" in
    Settings > Timing: with the default of 10 seconds, the
    clock finishes just as time is up. It is an original ticking
    sound, not a recording of any TV show.
  - Horse race caller: a bugle, galloping hooves that speed up,
    a crowd that builds, a bell at the wire, and an announcer
    shouting "They're turning for home! Down the stretch they
    come!" over the top. It lasts about 10 seconds.
  - Where the announcer's voice comes from: Windows reads the
    race call aloud with its own built-in text-to-speech voice.
    The timer asks for it once, in the background (a few
    seconds), the first time you use the Horse race caller, and
    saves it in your sounds folder as "Race caller voice
    only.wav". After that it is instant. It is a computer voice,
    not a real person.
  - Want a real announcer? Record or download your own race call
    (a plain .wav, up to 30 seconds) and save it in the sounds
    folder with exactly that name, "Race caller voice only.wav",
    replacing the one Windows made. The Horse race caller then
    uses your recording. Press Reload sounds on the Soundboard
    tab.
  - If Windows cannot make the voice, Activity says why once,
    and the Horse race caller plays without the voice (the
    hoofbeats, crowd and bell are still there). Reload sounds
    tries again.
  - In the room: tick Room (mic) for the event, as for any sound
    (see Settings > Sounds). The race lasts about 10 seconds, so
    the timer holds your mic that long when "Take the mic" is
    on.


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
    the dot goes first. A dot never waits for an undot, for a
    sound that is playing, or for the mic button you are
    holding. The Activity tab shows how long it took: "Sam was
    dotted 0.9s after taking the mic."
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

Twenty-four more commands, each with its own row on Settings >
Commands: an On tick to turn that one command off without
touching the others, and an "Admin only" tick - untick it to
let everyone in the room use that command, not just admins.
The defaults are shown below. Somebody who may not use a
command, or types it wrong, gets a short answer in the room.
Those answers are limited, so nobody can make the timer flood
the room: somebody who isn't an admin can type 5 commands in
10 seconds, after that the timer ignores them until it has been
quiet for a moment; and !clock, !recap and !pairstatus asked by
people who aren't admins are answered at most once every 5
seconds.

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
topic stays pinned instead.) These spellings work too: !autotrim, !auto trim, !cool-down,
!fact-check, !un-pair, !un-freeze, !start-pair, !pair-status,
!pair me, !pair-lock.

Whatever the commands set up is forgotten when you connect again
or disconnect: pairings, debates, the topic, !mode, !vibe,
!grace, !auto-trim, cooldowns, held spots and votes. A command
never changes your saved settings.

Commands that look alike but aren't:

  - !pass and !bump both move somebody to the front of the line.
    !pass may be used by the person speaking; !bump is for
    admins.
  - !freeze stops every clock. A debate's !pause stops only the
    speaker's clock.
  - !boost and !dock add or take time on a normal turn. During a
    debate use !add and !sub.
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
        have agreed and are waiting for an admin).

    !pairlock on|off              [Admin only]
        Normally a pairing ends once both people have used up
        their time. Turning this on keeps the same two people
        paired turn after turn until !pair (with no names) or
        !unpair is used. Only while a pairing is active.

    !unpair                       [Admin only]
        Ends the current pairing (or debate) right now, and tells
        the room who ended it.

    !gong                         [Everyone]
        5 different people (change the number on Settings >
        Commands) typing !gong within 10 seconds cuts whoever is
        currently on the mic. The room hears how many more votes
        are needed. Whether admins can be gonged is chosen on
        Settings > Commands ("Who the crowd's !gong works on").

    !encore                       [Everyone]
        3 different people (change the number on Settings >
        Commands) typing !encore within 15 seconds of a turn
        ending gives that person 60 extra seconds the next time
        they are back on the mic. Nobody can vote for their own
        encore. Typed after that window
        closes, the room is told it's too late instead of nothing
        happening.

    !vibe chill|hype|heated       [Everyone]
        Scales the mic limit relative to whatever !mode is
        currently active: chill = x1.3, hype = unchanged,
        heated = x0.7. Until you connect again. Also clears any
        !topic time limit still pinned from earlier, for the
        same reason as !mode.

    !bet 45                       [Everyone]
        Guess how many seconds the current speaker will hold
        the mic; the closest guess is named when they finish.
        Nobody can bet on their own turn.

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
        needed.

    !topic text [sec] [how long]  [Admin only]
        Pins a topic that is posted with every new speaker.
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

    !factcheck question           [Admin only]
        Looks a claim up in Google's Fact Check Tools, and asks
        Google's Gemini AI when nothing has been published yet.
        Needs at least one of two free keys (Settings >
        Commands). See COMMANDS.txt for the details.

Admins and the extra commands: !cut, !cooldown and !slap work on
an admin too unless you untick "!cut, !cooldown and !slap work
on admins too" (Settings > Commands). !gong has its own choice
just below it: everybody, admins too, or everybody except
admins.


DEBATE / PAIR MODE
--------------------------------------------------------------

A structured, multi-phase version of !pair for a real debate:
opening statements, rebuttal rounds and a closing statement, with
six ready-made presets so you don't have to time anything by
hand, plus a tagteam (2v2) mode, a chess-clock time-bank mode,
one-time prep time per side, and short aliases. It has its own
settings page (Settings > Debate) with one tick that switches
all of it on or off. The debate commands have no On and Admin
only ticks of their own: who may use each one is shown below.
Plain !pair / !pairme / !accept / !decline work with or without
Debate Mode on, and a plain flat-seconds pairing ("!pair name1
name2 45") still works while Debate Mode is on. With it off, an
admin who types a debate command is told so.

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

    The six built-in presets:

        classic   (the default, ~14 min total) Opening 3 min
                  each, Rebuttal 1: 2 min each, Rebuttal 2: 1 min
                  each, Closing 1 min each. Warns at 30s, 10s left.
        rapid     (~5 min total) Opening 1 min each, Rebuttal 1:
                  45s each, Rebuttal 2: 30s each, Closing 30s
                  each. Warns at 15s, 5s left.
        crossex   (~12 min total) Opening 2 min each, then each
                  side gets 2 minutes to question the other
                  directly, then Closing 2 min each. The asker
                  holds the mic and the clock during their turn.
        chess     (10 min total) Each side gets a 5-minute time
                  bank for unlimited back-and-forth; !next passes
                  the clock to the other side. Warns at 2m, 1m,
                  30s, 10s left in the bank. Ends the moment a
                  side's turn comes up with nothing left in their
                  bank.
        deepdive  (~24 min total) Opening 5 min each, Rebuttal 1:
                  3 min each, Rebuttal 2: 2 min each, Closing 2
                  min each. Warns at 1m, 30s, 10s left.
        tagteam   (2v2, ~16 min total) Opening 2 min each (first
                  person from each team, then the second), then
                  Rebuttal and Closing split the same way, 1 min
                  each. Needs !team first (below).

    !presets                           [Admin only]
        Posts the list above (names and timing) in the room, in
        three messages.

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
        admin can always use it regardless.

    !swap                              [Admin only, debate active]
        The side that goes second goes first, from the next
        round on. The round being spoken is finished as it was:
        nobody is interrupted, skipped or heard twice. Not in a
        chess debate. (Outside a debate,
        "!swap name1 name2" is the different, plain queue-swap
        command above.)

    !pause  /  !resume                 [Admin only]
        Freezes or restarts the active speaker's clock (for a
        technical issue, applause, etc). If they let go of the
        mic meanwhile, their turn waits for them.

    !add 30  /  !sub 30                [Admin only]
        Adds or takes away 1 to 600 seconds from the current turn
        (or the current chess-mode time bank); with no number 15.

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

Names with spaces or symbols in them should be marked with @ to
be read in full, for example:
    !pair @Digital Gangster @Soda Da Pimp classic
    !pair @Digital Gangster @Soda Da Pimp mod @Ref Erie 180
    !team A @Alice @Carol        then        !team B @Bob @Dana

For a plain-English walkthrough of every command above, see HOW
TO USE EVERY COMMAND.txt.


SOUNDS
--------------------------------------------------------------

What you hear and what the room hears

You always hear the sounds on your own speakers. The room only
hears a sound if it reaches Paltalk's microphone. There are
three ways to do that, from easiest to best:

    A. Speakers            : What you do: Leave "Send the room's
                             sound through" on "Same as my
                             speakers" and tick Room (mic) for
                             the events you want.; The catch:
                             The room only hears it if your
                             microphone picks it up, so use
                             speakers, not headphones. The sound
                             quality is poor.
    B. Virtual audio cable : What you do: Install a free cable
                             such as VB-CABLE (vb-audio.com).
                             Settings > Sounds: choose "CABLE
                             Input". In Paltalk's audio settings
                             set the microphone to "CABLE
                             Output". So the room still hears
                             you, open Windows Sound settings >
                             Recording > your real microphone >
                             Properties > Listen > tick "Listen
                             to this device" and play it through
                             "CABLE Input".; The catch: A
                             one-time setup and a PC restart
                             after installing the cable. The
                             sound is clean.
    C. Take the mic        : What you do: Add the "Take the mic
                             to play sounds" card (Settings >
                             Sounds) to A or B so the timer also
                             holds Paltalk's mic while the sound
                             plays.; The catch: It handles
                             "pressing the mic" only. The sound
                             still has to reach Paltalk's
                             microphone through A or B.

Nothing is ever sent into the room while TEST MODE is on. You
still hear the sound on your speakers.

Playing sounds on your mic

Paltalk only sends sound while you hold the mic. With Take the
mic ticked (Settings > Sounds), every sound whose Room (mic) box
is ticked in Settings > Sounds, plus soundboard buttons with
Room (mic) ticked, goes into the room like this:

  1. The timer presses Paltalk's mic button (your mouse moves,
     as when it dots someone).

  2. After a short delay (Settings: "Delay before the sound
     starts") it plays the sound into the room.

  3. It lets go of the mic and checks that you are really off
     it.

A sound whose Room (mic) box is unticked never touches the mic.
It plays on your speakers if Speakers is ticked, and nothing
plays at all if both boxes are unticked or "Sounds ON" is
unticked.

When it takes the mic

The setting Play each sound the moment it happens (Settings >
Sounds) decides this.

    If ticked (default) : Each sound takes the mic as it
                          happens: the final warning at 10
                          seconds left, the bell at time's up,
                          the double ding when someone is
                          dotted. This happens even while the
                          speaker is still talking. Whether
                          Paltalk lets the room hear you over
                          them is Paltalk's rule, not the
                          timer's. If the mic list never shows
                          you, the timer plays the sound anyway
                          and says so in Activity.
    If unticked         : The timer only takes the mic when
                          nobody is on it. The final warning is
                          skipped (the speaker is still talking)
                          and the bell and double ding wait
                          until the speaker has been dotted, so
                          the room hears them just after the
                          dot. Your own speakers always ring at
                          once.

Click, hold or automatic?

Paltalk's mic button comes in two kinds. This is how the timer
presses each one:

    Push To Talk : You talk only while the button is held. The
                   timer holds the left mouse button on it while
                   the sound plays, then lets go. Keep your hand
                   off the mouse for those few seconds. If the
                   pointer leaves the button, Paltalk stops
                   sending. The timer never holds it longer than
                   30 seconds and lets go if you disconnect or
                   close it.
    Lock Mic     : One click opens the mic and keeps it open.
                   The timer clicks it to start. To let go it
                   clicks again; if the mic is still open it
                   taps the Ctrl key (Paltalk's way to release a
                   locked mic) and tries once more. If it is
                   still open it tells you in Activity so you
                   can click it yourself.

The little arrow beside Paltalk's mic button switches Paltalk
between Push To Talk and Lock Mic. Choose Automatic if you are
not sure: the timer works out which one your room shows. Push To
Talk is the more dependable, because letting go is just
releasing the mouse button.

Good to know

  - It does nothing until you tick it, and nothing in TEST MODE.
    In test mode Activity says "Would take the mic to play the
    ... sound".
  - If clicking the mic does not put you on the mic list, the
    timer clicks only once, writes a warning in Activity and
    stops trying for 30 seconds.
  - A dot needs the mouse, so it waits until a held Push To Talk
    button has been let go (a second or two). An admin's !dot
    command in the chat lets go early instead.
  - With auto-dot off the speaker keeps the mic, so with "Play
    each sound the moment it happens" unticked the room's bell
    waits and is dropped after the "give up" seconds.
  - Paltalk is not built to be clicked by other programs. The
    mic button is found by its class, its name, or its place
    beside the chat box. If a Paltalk update moves things
    around, use Tools > Teach it the mic button.

The Soundboard tab and your own sounds

  - Every built-in sound and every .wav file in the sounds
    folder is a button. Click one to play it.
  - Tick My speakers and/or Room (mic) to choose where a click
    plays. STOP cuts off every sound that is playing.
  - To add your own: click Open sounds folder, copy in plain
    .wav files (up to 30 seconds each), then click Reload
    sounds. Each file becomes a button.
  - To use one for a timer event, pick it in Settings > Sounds.
  - If a file cannot be used, Activity says why and the built-in
    sound plays instead.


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
    Test the mic             : Grabs Paltalk's mic button, plays
                               the time-up sound into the room
                               and lets go. Do it while nobody
                               is talking.
    Find the mic button      : Lists the buttons it can see
                               beside the chat box and which one
                               it would click.
    Teach it the mic button  : If it cannot find the button:
                               press this, then hold the mouse
                               still over Paltalk's mic button
                               for 2 seconds. It remembers the
                               spot, measured from the window's
                               bottom-right corner, so resizing
                               Paltalk is fine.
    Forget the taught spot   : Goes back to finding the mic
                               button by itself.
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
    other windows, and do not leave the mic button held down:
    the timer needs the mouse for a second or two.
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

I hear no sounds

  - Settings > Sounds: "Sounds ON" is ticked and the volume is
    above 0.
  - Settings > Sounds: Speakers is ticked for that event. Click
    Test.
  - Check your Windows volume and that the right speakers are
    the Windows default.

The room does not hear the sounds

  - Settings > Sounds: tick Room (mic) for that event.
  - Untick TEST MODE. Nothing goes into the room in test mode.
  - Set up the audio path (way A or B under Sounds), and either
    be sending your microphone in Paltalk or tick Take the mic.

Take the mic does not click the mic

  - Untick TEST MODE. While it is on, Activity only says "Would
    take the mic ...".
  - Settings > Sounds: Room (mic) must be ticked for that event,
    and Sounds ON must be ticked.
  - If sounds only play at the end of a turn, tick "Play each
    sound the moment it happens". Activity says "Skipped the ...
    sound on the mic - the mic was busy" when a sound had to be
    dropped.
  - Pick the mic style that matches your Paltalk (click, hold or
    automatic).
  - Keep the Paltalk room window visible, not minimised.
  - Tools > Find the mic button. If it says none found, click
    Teach it the mic button and hold the mouse still over
    Paltalk's mic button for 2 seconds.
  - Tools > Test the mic (when the mic is free) shows in
    Activity exactly which step failed.

The horse race caller has no voice

  - The voice is made the first time the sound is used, in the
    background. Wait a few seconds and play it again. Activity
    says "The horse race caller's voice is ready" when it is.
  - If Activity says "Couldn't make the horse race caller's
    voice", it gives the reason (for example Windows has no
    speech voice installed, or PowerShell is blocked on your
    PC). Fix that and press Reload sounds on the Soundboard tab
    to try again.
  - You can always put your own recording in the sounds folder
    as "Race caller voice only.wav".

My .wav file is not in the list

Put it in the sounds folder and click Reload sounds on the
Soundboard tab. Use plain .wav files up to 30 seconds.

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
answering, a sound that wouldn't play, a setting that couldn't
be saved...) are written with the time to error_log.txt in the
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
