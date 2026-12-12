# fc-io/gpui-kit: the card-set-creator branch

This fork of [longbridge/gpui-kit](https://github.com/longbridge/gpui-kit)
exists for one app, [Card Set Creator](https://github.com/fc-io/mtg-ai-set-creator),
which takes `gpui-base` from here through `[patch.crates-io]` in its
`Cargo.toml`. It is not meant to go upstream, and `main` is left as GitHub
forked it: the work is on the branch **`card-set-creator`**, cut from the
upstream tag **`v0.7.3`** (the version on crates.io the app uses; the tag's
`crates/base` is identical to the published `gpui-base` 0.7.3).

## Why

In a text box (`TextareaState`), ⌘→/⌘← (End/Home elsewhere) go to the end
and start of the whole paragraph, even when it is soft-wrapped over several
rows; only the code editor stops where a line wraps. The app wants Zed's
behaviour in every text box: the first ⌘→ stops at the end of the row the
caret is drawn on (after the space the line wrapped at, with the caret drawn
on the upper row), and a second ⌘→ goes to the end of the line. gpui-base
already does exactly this for the code editor, so the fix is to stop
restricting it to the code editor.

## The change

One commit on top of `v0.7.3`, in `crates/base/src/input/base/state.rs`,
`start_of_line_at` and `end_of_line_at`:

```diff
-        if self.soft_wrap && self.is_code_editor() {
+        // card-set-creator: visual-line Home/End in textareas, like Zed
+        if self.soft_wrap {
```

Everything that uses these two follows: MoveHome/MoveEnd (⌘←/⌘→, Home/End,
⌃A/⌃E), SelectToStartOfLine/SelectToEndOfLine (⇧⌘←/⇧⌘→, ⇧Home/⇧End) and
DeleteToBeginningOfLine/DeleteToEndOfLine (⌘⌫, ⌘⌦, ⌃K). Single-line inputs
and the code editor are unchanged; text boxes without soft wrap too. The app
rebinds ⌃A/⌃E, ⌘⌫ and ⌘⌦ in its text boxes to whole lines, as Zed has them.

Plus this file.

## Moving to a newer upstream release

```sh
git remote add upstream https://github.com/longbridge/gpui-kit.git  # once
git fetch upstream --tags
git checkout card-set-creator
# Old app commits pin the current commit by `rev`: keep it reachable.
git tag card-set-creator-v0.7.3 && git push origin card-set-creator-v0.7.3
git rebase --onto vX.Y.Z v0.7.3      # the tag the branch is on now
# Check the two `if` lines still exist (or upstream fixed it: then the fork
# can go). Update the tag names above.
git push --force-with-lease origin card-set-creator
```

Then, in the app: bump `gpui-kit` in its `Cargo.toml`, set the `rev` in its
`[patch.crates-io]` to the new commit, run `cargo update -p gpui-base` and
`cargo tree -d | grep gpui-base` (it must print nothing: one gpui-base in the
tree), and run its tests (`crates/app/src/textarea_keys/tests.rs` covers
this change). The `gpui-base` version here must stay the one the other
gpui-kit crates from crates.io ask for, or the patch is ignored.

Every commit the app has pinned keeps a `card-set-creator-v<upstream tag>`
tag, so older app commits still build after the branch moves on.
