# Host checks (optional)

Part of the [harness specification](../SPEC.md#host-checks-optional).

A host check looks at one thing on the machine and says whether it is
clean or dirty. Has a service failed. Has the nightly backup stopped
arriving. Does this script of the operator's say something is wrong. The
pulse runs every configured check on its own clock, and a dirty one wakes
the agent with the check's name and its reason.

There are no checks unless the configuration names them. Each `[[checks]]`
table is one check of one kind under its own name. A kind can be used under
as many names as there are things to watch.

## The check contract

A check has a name and one operation, run. Run is given a deadline and
returns a result:

| Field | Meaning |
|---|---|
| Dirty | True when something is wrong |
| Reason | One line a person can read, given whether clean or dirty |
| State | What makes this the same fault as last time. Empty means the reason is the state. |

A check may also offer two optional things, used only when the
configuration is read: a short description of what it watches, and a
preflight that says whether it can work on this machine at all.

Three rules hold for every kind.

- A check that cannot look is dirty, with the state `broken`. Its program
  is missing, it ran out of time, or it said something unreadable. A check
  that cannot see is not a clean machine. One fixed state means it wakes
  once, whatever the wording of the error.
- A check cut short because the harness is stopping is not dirty. A wake
  filed about nothing would be waiting at the next start.
- A check never blocks the pulse for longer than the deadline it was given.

## From a dirty check to a wake

The pulse runs the checks one after another, each under its own deadline
and with its own guard against a crash inside the check. A dirty result
becomes one reason in a wake:

- Its key is `check:`, the check's name, `:`, and the state. When the
  check gave no state, the reason is used in its place, so the key is never
  left with an empty last part.
- Its text is `check `, the check's name, `: `, and the reason.

The same key wakes once, and again only after the pulse's repeat period. So
a fault that stays as it is does not wake the agent again that day, and one
whose state changes does. How often checks run, the repeat period, and what
a wake is are in [the pulse](pulse.md).

The state is therefore the part to design with care. It should stay the
same while the fault is the same and change when the fault changes.

## Reading the configuration

Each table is read in file order.

1. `name` is required. It goes into the wake key, so it is lowercase
   letters, digits, dash and underscore, starting with a letter or digit,
   and no longer than the name limit.
2. No two tables share a name. Two checks under one name would share a wake
   key, and one's fault would silence the other's for a day.
3. `kind` is required and must be a kind this build has.
4. The kind reads the table's other keys. A key it does not know, or a
   value of the wrong type, is refused.
5. The kind's preflight, if it has one, gives a warning and nothing more.
   The check is still built. It reports itself broken at every run, which
   is louder than not running.

The command's `doctor` subcommand lists every table with what it watches
and shows every fault, each on its own line. The `run` subcommand refuses
to start when any table cannot be built. A harness that starts with fewer
checks than the file names would be watching less than the operator thinks.

A separate build can add kinds of its own. A kind is a name and a way to
build a check from a table.

## The systemd kind

Dirty when a unit is in the failed state, or when the unit that an active
timer starts last ended in anything but success. The second is not covered
by the first. A one-shot job that a timer runs is inactive again once it
has finished, with its last run failed and nothing in the list of failed
units.

| Setting | Meaning |
|---|---|
| `ignore` | Whole unit names that are never reported. A name with no dot in it is refused, because it would match nothing while looking as if it did. |
| `user` | Ask the user's service manager and not the system's. |

Steps, each a call to `systemctl` (with `--user` when `user` is set):

1. List the failed units: `list-units --state=failed --plain --no-legend
   --no-pager`. The unit name is the first column. Older versions put a
   status dot in front, so a first field with no dot in it is skipped. Drop
   the ignored ones.
2. List the active timers: `list-units --type=timer --state=active --plain
   --no-legend --no-pager`. Drop the ignored ones. Only active timers
   count. One the operator stopped is not a job that is expected to have
   worked.
3. Ask which unit each timer starts: `show --property=Id --property=Unit --`
   and the timers. The answer is one block for each unit, in the order
   asked, with a blank line between. Drop empty and ignored units, and keep
   each unit once.
4. Ask how each of those units last ended: `show --property=Id
   --property=Result --` and the units. A result that is present and is not
   `success` is a failure. A unit kind with no result is not one.

`Id` is asked for in steps 3 and 4 so that a unit with no such property
still prints a block. The number of blocks must equal the number of units
asked about. If it does not, the answer was not understood and the check is
broken. Guessing which unit a value belongs to could call a failed run
clean.

Any call that exits with anything but zero makes the check broken. These
are all listings, which exit zero with nothing to list.

| Outcome | Reason | State |
|---|---|---|
| Nothing failed | That no units failed, and how many timers were checked | None |
| Something failed | The count, then each failed unit in name order, separated by a comma and a space. A timer's unit is given with how its run ended and which timer started it, for example `1 failed: backup.service (last run exit-code, started by backup.timer)`. | The failed unit names, sorted and joined by commas with no spaces |

A unit that is in the failed list and is also a timer's unit with a failed
last run is counted once, and is described the timer's way. When several
timers start one unit, the first of them in the listing is the one named.

Ignoring a timer stops its unit's last run being looked at. A unit that is
itself in the failed state is still reported unless it is on the list too.

The preflight warns when `systemctl` cannot be found.

## The file age kind

Dirty when the newest file matching a pattern is too old, or when nothing
matches. A nightly backup that stopped arriving is the usual case.

| Setting | Meaning |
|---|---|
| `glob` | Required. A file name pattern, defined below. A relative pattern is read from the directory the configuration file is in. A malformed pattern is refused when the configuration is read. |
| `max_age` | How old the newest file may be. |

The pattern is matched one path component at a time, and wildcards may be
used in directory components as well as the file name.

| In the pattern | Matches |
|---|---|
| `*` | Any run of characters within one path component, including none. It does match a name that starts with a dot. It never matches a path separator. |
| `?` | Any one character other than a path separator |
| `[abc]`, `[a-z]` | One character from the set or range |
| `[^abc]` | One character not in the set |
| `\` followed by a character | That character itself |
| `**` | The same as `*`. There is no recursive form. |

The check looks at every match that is a regular file and takes the newest
by modification time. A file dated ahead of the clock has age zero. A match
that disappeared between the listing and the look is skipped.

| What it finds | Result | State |
|---|---|---|
| The newest is within the limit | Clean, with its age in hours | None |
| A match could not be read, and no readable match is within the limit | Broken, with the error. The unreadable one may be last night's. | `broken` |
| The newest is older than the limit | Dirty, naming the file, its age and the limit | `stale` |
| Nothing matches, and the pattern's directory may not be listed | Broken. Not being allowed to look is the check failing. The directory is the pattern with its last component removed. This test is made only when that directory part has no wildcard in it. With one, the result is the next row. | `broken` |
| Nothing matches, or the directory is not there | Dirty | `missing` |

A directory that is not there counts as missing. A mount that has gone away is
the fault this check exists for.

The look runs apart from the pulse's own thread of work. A network mount
whose server went away blocks every read under it for good, and that is
exactly the fault being watched for. When the deadline passes the check
answers broken and leaves the look to finish in its own time. Only one look
runs at a time. While an earlier one is still stuck, each run answers
broken at once and does not start another.

## The command kind

Runs a program of the operator's and reads its exit code. This is how a
machine says something no built-in kind knows about.

| Setting | Meaning |
|---|---|
| `argv` | Required. The program and its arguments as a list. The first element is a path, read like every path in the configuration, or a bare name found on the search path. |
| `timeout` | How long the program may run. It cannot be longer than the pulse gives one check. |

| Exit | Result | Reason | State |
|---|---|---|---|
| 0 | Clean | The first line of standard output, if any | None |
| 1 | Dirty | The first line of standard output. When that is empty, a sentence saying the program exited 1 and printed nothing, with the program's name. | The second line of standard output. With none, the reason. |
| Anything else | Broken | The exit code and the first line of standard error | `broken` |
| Ran out of time | Broken | That it did not finish, and the limit | `broken` |
| Would not start | Broken | The error | `broken` |

A script should print a second line when its first line has a number in it
that moves. With `/ is 91% full` as the only line, 92 percent is a new
state and a new wake.

How the program is run:

- It is started directly from the list and never through a shell. Nothing
  in the configuration is parsed as a shell line.
- It gets the harness's own environment and no standard input.
- It runs in a process group of its own where the system has them. At the
  time limit the whole group is killed. A check script is often a wrapper
  round a network tool, and killing only the wrapper would leave a hung
  child behind at every run.
- Only the start of each output stream is kept. The rest is read and thrown
  away, so the program never blocks on a full pipe.
- If the program exits and leaves a child holding its output open, the
  harness waits a short grace and then takes the exit code it has.

Lines taken from a program go in front of the agent and into a wake key.
Control characters become spaces, invalid text is dropped, surrounding
whitespace is removed, and each line is cut at a fixed length with an
ellipsis added. Lengths are counted in characters, meaning Unicode code
points.

The preflight warns when the program cannot be found.

## When something is missing, slow or wrong

| What | What happens |
|---|---|
| A table cannot be built | `doctor` fails and names it. `run` refuses to start. |
| The check's program is not installed | A warning from `doctor`. The check runs and reports itself broken. |
| A check runs past the pulse's deadline | It answers broken. |
| A check crashes | The pulse's guard turns it into a broken result. The file age kind does the same for its own separate look. |
| The harness stops during a check | The check answers clean with a note that it did not finish. |
| The filesystem under a file age pattern hangs | Broken at the deadline, and broken at once on later runs until the stuck look returns. |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Name limit | 40 characters | Length of a check's name | first guess |
| Reason cut | 300 characters | A line taken from a program as a reason | first guess |
| State cut | 120 characters | A line taken from a program as a state | first guess |
| Output kept | 256 KiB | Each of a program's two output streams. A listing of a few hundred units is tens of kilobytes. | first guess |
| Pipe grace | 2 s | Wait for a child left holding a program's output | not recorded |
| Pulse's limit on one check | 30 s | The longest a command's `timeout` may be. Owned by [the pulse](pulse.md). | not recorded |
