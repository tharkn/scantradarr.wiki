## Library and queue

The library shows your series, their volumes and chapters, and which are translated. Select files and add them to the
queue: they are translated under **Activity**, one at a time unless you raise *Files at the same time* in Settings (see below). Stopping a file keeps the pages already done, and a
stopped translation picks up where it was.

**Files at the same time** (Settings, General, from 1 to 4; `parallel` in `config.yaml`) lets the queue translate several files
together, each in its own process. It doesn't make a file cheaper: every file uses your Claude plan and the graphics
memory, so the plan limit comes sooner, and with a small graphics card what has no room left there is done on the
processor, more slowly. Start with 1. Stopping a
file stops only that one; when the plan limit is reached, no new file starts, and the schedule's daily number of files
counts the ones running.

Drawing a file again has a worker of its own: it starts at once, also while translations fill all the *Files at the same
time*, and one file is drawn again at a time. If something else is running, it draws on the processor instead of the
graphics card, so it is slower.

A file that is already in the right language is hardlinked, not translated. The library itself is never changed.

Sound effects drawn as part of the art are left as they are. To translate one anyway, untick **Leave in English** on
its line in [Review](Review-and-corrections).

At the limit of your Claude plan, the queue pauses and tries again by itself. After an error that would affect every
file, such as an expired Claude sign-in, it pauses until you resume it.

## Redrawing pages

After an update that changes the lettering, on the series page choose the brush button on a file, **Redraw all**, or select some
translated files and choose **Redraw**. Their pages
are lettered again from the original with the saved translation and your corrections. Claude is not used, so this also
runs while the queue waits for your plan limit.

Redrawing a file checks again which lines don't fit, so those and the lines left in English are back on the
[To check](Review-and-corrections) list, even if you had marked them **It's fine**. Glossary checks are not touched.

On the command line: `python translate.py --redraw`, with the same file and `-o` as for the translation.

## Automatic translation

Off by default. Turned on in Settings, on the **Schedule** page, it translates by itself every day between two times, up to a number of files a day, and
takes one file of each series in turn. You choose the series on their pages, or take all of them and turn some off.

- What you add to the queue yourself goes first, and doesn't count. Nor do files already in the right language.
- Every other file uses your Claude plan. At its limit, the queue waits and tries again until the end time.
- After the end time no new file starts, but the current one is finished.
- A file that failed is not tried again until you ask. One you stop is left alone until the next day.
- Files that changed in the last 10 minutes wait: they may still be being copied.

The times are those of the server: in a container, set `TZ`, for example `TZ=Europe/Paris`.
