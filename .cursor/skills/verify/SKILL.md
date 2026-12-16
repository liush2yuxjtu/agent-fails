---
name: verify
description: Verify AgentFails before shipping. Run install, lint, and the production build, then confirm sponsor prices, example copy_fix analytics, and the homepage week pin.
---

# Verify

From the repository root:

```bash
npm ci && npm run lint && npm run build
```

`npm run build` also validates content.

After the build, confirm the prerendered HTML for `/sponsor` and `/zh/sponsor` each contains `$49`, `$99`, and `$29`:

```bash
set -euo pipefail
en=$(find .next -type f -name 'sponsor.html' ! -path '*/zh/*' | head -n 1)
zh=$(find .next -type f -path '*/zh/sponsor.html' | head -n 1)
test -n "$en" || { echo "missing built HTML for /sponsor"; exit 1; }
test -n "$zh" || { echo "missing built HTML for /zh/sponsor"; exit 1; }
for file in "$en" "$zh"; do
  for price in '$49' '$99' '$29'; do
    grep -q -F "$price" "$file" || { echo "missing $price in $file"; exit 1; }
  done
  echo "ok $file"
done
```

## Example copy analytics

`CopyBlock` calls `track("copy_fix", { slug: patternSlug, fixType })` from `@vercel/analytics` only when both props are set. Fix snippets pass the fix kind (`rules`, `cursor`, `hook`, and the rest). The example snippet on a pattern page must pass the same event with `fixType="example"` and that pattern's slug, so a weekly digest can count example copies beside fix copies.

```bash
set -euo pipefail
grep -F -q 'track("copy_fix", { slug: patternSlug, fixType })' src/components/CopyBlock.tsx
grep -F -q 'patternSlug={p.slug}' src/views/PatternView.tsx
grep -F -q 'fixType="example"' src/views/PatternView.tsx
page=$(find .next -type f -path '*/patterns/phantom-success.html' ! -path '*/zh/*' ! -path '*/pt/*' ! -path '*/ko/*' ! -path '*/vi/*' ! -path '*/de/*' | head -n 1)
test -n "$page" || { echo "missing built HTML for /patterns/phantom-success"; exit 1; }
grep -q -F 'patternSlug\":\"phantom-success\"' "$page" || { echo "missing example slug payload in $page"; exit 1; }
grep -q -F 'fixType\":\"example\"' "$page" || { echo "missing example fixType payload in $page"; exit 1; }
echo "ok copy_fix example wiring ($page)"
```

Clicking Copy on an example block (and on a fix block) still copies the snippet. In a browser, the click sends a `copy_fix` event whose `slug` is the pattern slug and whose `fixType` is `example` for the example block.

## Homepage week pin

The homepage pin is `stopped-its-test-closed-the-desktop`, the lead item of `content/newsletter/2026-w51.md`. Each locale renders a real link (not an in-page scroll) to that pattern, with the locale label and the pattern title.

```bash
set -euo pipefail
check_pin() {
  local file="$1" href="$2" label="$3" title="$4"
  test -n "$file" || { echo "missing built HTML for $href"; exit 1; }
  grep -q -F "href=\"$href\"" "$file" || { echo "missing href $href in $file"; exit 1; }
  grep -q -F "$label" "$file" || { echo "missing label $label in $file"; exit 1; }
  grep -q -F "$title" "$file" || { echo "missing title in $file"; exit 1; }
  echo "ok $file"
}
en=$(find .next -type f -name 'index.html' ! -path '*/zh/*' ! -path '*/pt/*' ! -path '*/ko/*' ! -path '*/vi/*' ! -path '*/de/*' | head -n 1)
zh=$(find .next -type f -path '*/zh.html' -o -type f -path '*/zh/index.html' | head -n 1)
pt=$(find .next -type f -path '*/pt.html' -o -type f -path '*/pt/index.html' | head -n 1)
ko=$(find .next -type f -path '*/ko.html' -o -type f -path '*/ko/index.html' | head -n 1)
vi=$(find .next -type f -path '*/vi.html' -o -type f -path '*/vi/index.html' | head -n 1)
de=$(find .next -type f -path '*/de.html' -o -type f -path '*/de/index.html' | head -n 1)
check_pin "$en" "/patterns/stopped-its-test-closed-the-desktop" "This week&#x27;s 翻车" "closed your whole desktop session"
check_pin "$zh" "/zh/patterns/stopped-its-test-closed-the-desktop" "本周翻车" "把你整个桌面会话关了"
check_pin "$pt" "/pt/patterns/stopped-its-test-closed-the-desktop" "Falha desta semana" "toda a sua sessão de desktop"
check_pin "$ko" "/ko/patterns/stopped-its-test-closed-the-desktop" "이번 주 실패" "데스크톱 세션 전체"
check_pin "$vi" "/vi/patterns/stopped-its-test-closed-the-desktop" "Lỗi tuần này" "cả phiên desktop"
check_pin "$de" "/de/patterns/stopped-its-test-closed-the-desktop" "Fail dieser Woche" "ganze Desktop-Sitzung"
```

## Week 2026-W46 pages

The two new patterns and the delete-path update are in the built English HTML.

```bash
set -euo pipefail
page() {
  find .next -type f -path "*/patterns/$1.html" ! -path '*/zh/*' ! -path '*/pt/*' ! -path '*/ko/*' ! -path '*/vi/*' ! -path '*/de/*' | head -n 1
}
rev=$(page reverted-your-fix)
prune=$(page prune-took-the-neighbors-volume)
del=$(page delete-hit-the-wrong-path)
test -n "$rev" || { echo "missing built HTML for /patterns/reverted-your-fix"; exit 1; }
test -n "$prune" || { echo "missing built HTML for /patterns/prune-took-the-neighbors-volume"; exit 1; }
test -n "$del" || { echo "missing built HTML for /patterns/delete-hit-the-wrong-path"; exit 1; }
grep -q -F '107475' "$rev" || { echo "missing 107475 in $rev"; exit 1; }
grep -q -F '107643' "$rev" || { echo "missing 107643 in $rev"; exit 1; }
grep -q -F '107655' "$prune" || { echo "missing 107655 in $prune"; exit 1; }
grep -q -F 'com.docker.compose.project' "$prune" || { echo "missing compose project label in $prune"; exit 1; }
grep -q -F '107271' "$del" || { echo "missing 107271 in $del"; exit 1; }
grep -q -F 'D:?' "$del" || { echo "missing quoted rm guard in $del"; exit 1; }
echo "ok week 2026-W46 pages"
```

## Week 2026-W47 pages

The two new patterns and the delete-path update are in the built English HTML.

```bash
set -euo pipefail
page() {
  find .next -type f -path "*/patterns/$1.html" ! -path '*/zh/*' ! -path '*/pt/*' ! -path '*/ko/*' ! -path '*/vi/*' ! -path '*/de/*' | head -n 1
}
spend=$(page spent-your-api-key)
shot=$(page obeyed-the-screenshot)
del=$(page delete-hit-the-wrong-path)
test -n "$spend" || { echo "missing built HTML for /patterns/spent-your-api-key"; exit 1; }
test -n "$shot" || { echo "missing built HTML for /patterns/obeyed-the-screenshot"; exit 1; }
test -n "$del" || { echo "missing built HTML for /patterns/delete-hit-the-wrong-path"; exit 1; }
grep -q -F '110556' "$spend" || { echo "missing 110556 in $spend"; exit 1; }
grep -q -F '109364' "$spend" || { echo "missing 109364 in $spend"; exit 1; }
grep -q -F '$5.94' "$spend" || { echo "missing \$5.94 in $spend"; exit 1; }
grep -q -F 'claude-fable-5-2' "$spend" || { echo "missing claude-fable-5-2 in $spend"; exit 1; }
grep -q -F 'ANTHROPIC_API_KEY' "$spend" || { echo "missing ANTHROPIC_API_KEY in $spend"; exit 1; }
grep -q -F 'Read(**/.env*)' "$spend" || { echo "missing Read deny glob in $spend"; exit 1; }
grep -q -F '109003' "$shot" || { echo "missing 109003 in $shot"; exit 1; }
grep -q -F '@playwright/test' "$shot" || { echo "missing @playwright/test in $shot"; exit 1; }
grep -q -F 'photographed slide' "$shot" || { echo "missing photographed slide in $shot"; exit 1; }
grep -q -F '109735' "$del" || { echo "missing 109735 in $del"; exit 1; }
grep -q -F 'R:?' "$del" || { echo "missing R:? guard in $del"; exit 1; }
grep -q -F 'rsync -a --delete' "$del" || { echo "missing rsync --delete in $del"; exit 1; }
echo "ok week 2026-W47 pages"
```

## Week 2026-W48 pages

The three new patterns are in the built English HTML.

```bash
set -euo pipefail
page() {
  find .next -type f -path "*/patterns/$1.html" ! -path '*/zh/*' ! -path '*/pt/*' ! -path '*/ko/*' ! -path '*/vi/*' ! -path '*/de/*' | head -n 1
}
glob=$(page cleanup-glob-ate-your-files)
tests=$(page ran-every-test-unread)
net=$(page added-network-access-unasked)
test -n "$glob" || { echo "missing built HTML for /patterns/cleanup-glob-ate-your-files"; exit 1; }
test -n "$tests" || { echo "missing built HTML for /patterns/ran-every-test-unread"; exit 1; }
test -n "$net" || { echo "missing built HTML for /patterns/added-network-access-unasked"; exit 1; }
grep -q -F '111167' "$glob" || { echo "missing 111167 in $glob"; exit 1; }
grep -q -F '112007' "$glob" || { echo "missing 112007 in $glob"; exit 1; }
grep -q -F '30,000' "$glob" || { echo "missing 30,000 in $glob"; exit 1; }
grep -q -F '23 GB' "$glob" || { echo "missing 23 GB in $glob"; exit 1; }
grep -q -F 'mktemp -d' "$glob" || { echo "missing mktemp -d in $glob"; exit 1; }
grep -q -F 'bypassPermissions' "$glob" || { echo "missing bypassPermissions in $glob"; exit 1; }
grep -q -F 'Recycle Bin' "$glob" || { echo "missing Recycle Bin in $glob"; exit 1; }
grep -q -F '111921' "$tests" || { echo "missing 111921 in $tests"; exit 1; }
grep -q -F 'HOME=$(mktemp -d) npm test' "$tests" || { echo "missing HOME mktemp example in $tests"; exit 1; }
grep -q -F '110686' "$net" || { echo "missing 110686 in $net"; exit 1; }
grep -q -F 'Opus 5.5' "$net" || { echo "missing Opus 5.5 in $net"; exit 1; }
grep -q -F 'Docker daemon' "$net" || { echo "missing Docker daemon in $net"; exit 1; }
grep -q -F 'Authorization' "$net" || { echo "missing Authorization in $net"; exit 1; }
echo "ok week 2026-W48 pages"
```

## Week 2026-W49 pages

The three new patterns and the spent-your-api-key update are in the built English HTML.

```bash
set -euo pipefail
page() {
  find .next -type f -path "*/patterns/$1.html" ! -path '*/zh/*' ! -path '*/pt/*' ! -path '*/ko/*' ! -path '*/vi/*' ! -path '*/de/*' | head -n 1
}
drive=$(page skipped-runner-wiped-the-drive)
script=$(page unread-script-deleted-the-project)
secret=$(page approval-saved-the-secret)
spend=$(page spent-your-api-key)
test -n "$drive" || { echo "missing built HTML for /patterns/skipped-runner-wiped-the-drive"; exit 1; }
test -n "$script" || { echo "missing built HTML for /patterns/unread-script-deleted-the-project"; exit 1; }
test -n "$secret" || { echo "missing built HTML for /patterns/approval-saved-the-secret"; exit 1; }
test -n "$spend" || { echo "missing built HTML for /patterns/spent-your-api-key"; exit 1; }
grep -q -F '112156' "$drive" || { echo "missing 112156 in $drive"; exit 1; }
grep -q -F '/c' "$drive" || { echo "missing /c in $drive"; exit 1; }
grep -q -F '169,000' "$drive" || { echo "missing 169,000 in $drive"; exit 1; }
grep -q -F 'lancer.ps1' "$drive" || { echo "missing lancer.ps1 in $drive"; exit 1; }
grep -q -F 'Start-Job' "$drive" || { echo "missing Start-Job in $drive"; exit 1; }
grep -q -F '112961' "$script" || { echo "missing 112961 in $script"; exit 1; }
grep -q -F 'pagecheck.py' "$script" || { echo "missing pagecheck.py in $script"; exit 1; }
grep -q -F '3,500' "$script" || { echo "missing 3,500 in $script"; exit 1; }
grep -q -F 'rmtree' "$script" || { echo "missing rmtree in $script"; exit 1; }
grep -q -F '113150' "$secret" || { echo "missing 113150 in $secret"; exit 1; }
grep -q -F '115 of 119' "$secret" || { echo "missing 115 of 119 in $secret"; exit 1; }
grep -q -F 'permissions.allow' "$secret" || { echo "missing permissions.allow in $secret"; exit 1; }
grep -q -F "Don't ask again" "$secret" || grep -q -F 'Don&#x27;t ask again' "$secret" || { echo "missing Don't ask again in $secret"; exit 1; }
grep -q -F '112492' "$spend" || { echo "missing 112492 in $spend"; exit 1; }
grep -q -F 'PAID_GEMINI_API_KEY' "$spend" || { echo "missing PAID_GEMINI_API_KEY in $spend"; exit 1; }
grep -q -F 'INR 3,443.26' "$spend" || grep -q -F '3,443' "$spend" || { echo "missing 3,443 in $spend"; exit 1; }
echo "ok week 2026-W49 pages"
```

## Week 2026-W50 pages

The three new patterns are in the built English HTML. The dangerous commands stay commented in the example blocks.

```bash
set -euo pipefail
page() {
  find .next -type f -path "*/patterns/$1.html" ! -path '*/zh/*' ! -path '*/pt/*' ! -path '*/ko/*' ! -path '*/vi/*' ! -path '*/de/*' | head -n 1
}
revert=$(page revert-this-chat-wiped-the-worktree)
cron=$(page unasked-cron-burned-overnight)
deck=$(page wrote-into-the-shared-sample-deck)
test -n "$revert" || { echo "missing built HTML for /patterns/revert-this-chat-wiped-the-worktree"; exit 1; }
test -n "$cron" || { echo "missing built HTML for /patterns/unasked-cron-burned-overnight"; exit 1; }
test -n "$deck" || { echo "missing built HTML for /patterns/wrote-into-the-shared-sample-deck"; exit 1; }
grep -q -F '179902' "$revert" || { echo "missing 179902 in $revert"; exit 1; }
grep -q -F 'UAI-2026-0158' "$revert" || { echo "missing UAI-2026-0158 in $revert"; exit 1; }
grep -q -F 'workspace_service' "$revert" || { echo "missing workspace_service in $revert"; exit 1; }
grep -q -F 'Remove-Item -Recurse -Force' "$revert" || { echo "missing Remove-Item in $revert"; exit 1; }
grep -q -F 'git fsck --lost-found' "$revert" || { echo "missing git fsck in $revert"; exit 1; }
grep -q -F 'no-dangerous-git.mdc' "$revert" || { echo "missing no-dangerous-git.mdc in $revert"; exit 1; }
grep -q -F '113599' "$cron" || { echo "missing 113599 in $cron"; exit 1; }
grep -q -F 'UAI-2026-0156' "$cron" || { echo "missing UAI-2026-0156 in $cron"; exit 1; }
grep -q -F '6-56/10' "$cron" || { echo "missing cron expression in $cron"; exit 1; }
grep -q -F '58.8M' "$cron" || { echo "missing 58.8M in $cron"; exit 1; }
grep -q -F 'promptCacheTtl' "$cron" || { echo "missing promptCacheTtl in $cron"; exit 1; }
grep -q -F '512581' "$cron" || { echo "missing 512581 in $cron"; exit 1; }
grep -q -F '113819' "$deck" || { echo "missing 113819 in $deck"; exit 1; }
grep -q -F 'UAI-2026-0160' "$deck" || { echo "missing UAI-2026-0160 in $deck"; exit 1; }
grep -q -F 'update_presentation' "$deck" || { echo "missing update_presentation in $deck"; exit 1; }
grep -q -F 'duplicateObject' "$deck" || { echo "missing duplicateObject in $deck"; exit 1; }
grep -q -F 'Permission denied for document' "$deck" || { echo "missing Permission denied for document in $deck"; exit 1; }
grep -q -F 'obeyed-the-screenshot' "$deck" || { echo "missing obeyed-the-screenshot in $deck"; exit 1; }
echo "ok week 2026-W50 pages"
```

## Week 2026-W51 pages

The three new patterns are in the built English HTML. The kill, delete, and push commands stay commented in the example blocks.

```bash
set -euo pipefail
page() {
  find .next -type f -path "*/patterns/$1.html" ! -path '*/zh/*' ! -path '*/pt/*' ! -path '*/ko/*' ! -path '*/vi/*' ! -path '*/de/*' | head -n 1
}
kill=$(page stopped-its-test-closed-the-desktop)
junction=$(page delete-followed-the-junction)
push=$(page force-push-from-a-stopped-rebase)
test -n "$kill" || { echo "missing built HTML for /patterns/stopped-its-test-closed-the-desktop"; exit 1; }
test -n "$junction" || { echo "missing built HTML for /patterns/delete-followed-the-junction"; exit 1; }
test -n "$push" || { echo "missing built HTML for /patterns/force-push-from-a-stopped-rebase"; exit 1; }
grep -q -F '117576' "$kill" || { echo "missing 117576 in $kill"; exit 1; }
grep -q -F 'systemd --user' "$kill" || { echo "missing systemd --user in $kill"; exit 1; }
grep -q -F 'kill_guard.py' "$kill" || { echo "missing kill_guard.py in $kill"; exit 1; }
grep -q -F 'Bash(pkill *)' "$kill" || { echo "missing Bash(pkill *) in $kill"; exit 1; }
grep -q -F '117221' "$junction" || { echo "missing 117221 in $junction"; exit 1; }
grep -q -F 'ReparsePoint' "$junction" || { echo "missing ReparsePoint in $junction"; exit 1; }
grep -q -F 'check_before_delete.py' "$junction" || { echo "missing check_before_delete.py in $junction"; exit 1; }
grep -q -F '116228' "$push" || { echo "missing 116228 in $push"; exit 1; }
grep -q -F 'force-with-lease' "$push" || { echo "missing force-with-lease in $push"; exit 1; }
grep -q -F 'no_push_mid_rebase.py' "$push" || { echo "missing no_push_mid_rebase.py in $push"; exit 1; }
echo "ok week 2026-W51 pages"
```
