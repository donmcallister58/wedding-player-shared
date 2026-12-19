# Changelog

All notable changes to `wedding-player-shared`. Format follows [Keep a Changelog](https://keepachangelog.com/).

## Unreleased

### Settings > Playback simplification and ending labels (iOS 3.1.4 RC rework, wp314-rc-rework-code; Don approved 18 Dec 2026)

- `settings.crossfade.caption.short` "Overlaps Originals and imported files by %ds.", `settings.liveFadeConfirm.caption.short` "Confirm before Fade Out runs." and `settings.fadeOut.caption.short` "Applies to Fade Out, Next Track and song fades." (new): the three one-line captions on Settings > Playback (WP Design ruling 18 Dec 2026). No Apple Music claim.
- `settings.howFadesWork.row`, `settings.howFadesWork.title` "How fades work", and `settings.howFadesWork.crossfade` (`%d` = crossfade seconds), `settings.howFadesWork.duration`, `settings.howFadesWork.songEnds`, `settings.howFadesWork.songEnds.heading` "How each song ends" (new): the How fades work row at the bottom of the Playback card and the detail screen it pushes. The four-line footer below the card is removed.
- `settings.crossfade.toggle.caption`, `settings.crossfade.toggle.caption.noAppleMusic`, `settings.fadeOut.caption` and `settings.playback.footer` are no longer read by iOS. They stay until Android drops its use.
- `trim.ending.appleMusicCrossfadeHeld` "Plays to the end, or crossfades into the next song." (new): HOW THIS SONG ENDS is never hidden on the trim screen; a song matching held truth table row 4 (Apple Music into Apple Music, crossfade on) shows this line (WP Design Amendment 2, 18 Dec 2026).
- `ending.mayCrossfade` "May crossfade", `ending.mayCrossfade.a11y`, `ending.playsToEnd` "Plays to end" and `ending.playsToEnd.a11y` (new): Edit Tracks never leaves a row blank. Moment cards stay quiet for both.
- Android: same structure and strings; re-derive held row 4 from the Android engine before showing "May crossfade".
- VERSION unchanged (no tag on this branch; the 3.1.4 cycle pins by commit).

### Onboarding step line, VoiceOver value (iOS 3.1.4, wp314-w4-a11yfollow; WP Design greyscale check addendum 28 Nov 2026)

- `onboarding.stepper.a11y.value` (new): "Step %1$d of %2$d", the VoiceOver value of the Moments, Music, Wedding Day step line in the setup demo (for example "Step 2 of 3"). The label is the current act's name. Android: same value on its step line.
- VERSION unchanged (no tag on this branch; the 3.1.4 cycle pins by commit).

### Paywall review carousel (iOS 3.1.4, wp314-w4-carousel; Don yes 11 and 15 Dec 2026)

- `content/featured_reviews.json` (new): the six App Store reviews Don approved (WP Design spec 11 Dec, section 10 item 2), bundled and never fetched live. Each text is the full review or one contiguous passage, word for word; `cut` says where the app adds the display ellipses. `id`, `territory` and `createdDate` are for audit and are not shown. Only The Brownbill's `createdDate` carries seconds; the others are to the minute, from the ASC pull of 11 Dec 2026 16:06 UK.
- `rating.reviews.heading.a11y` "Reviews from the App Store" and `rating.card.source` "App Store" (new): the carousel's visible heading and the source line on each card.
- `rating.card.a11y` (new): "%1$d out of 5 stars. %2$@%3$@%4$@ By %5$@. App Store review." The joiner after the title (%3$@) is one space when the title already ends in `.`, `!`, `?` or `…` (trailing emoji ignored), otherwise a full stop and a space; the shown text (%4$@) gets a full stop when it has no end punctuation (WP Design ruling 15 Dec 2026, section 5).
- No pause or play strings: the paywall carousel is swipe only, nothing moves on its own (WP Design ruling 15 Dec 2026).
- Android: same file, same strings, a paged HorizontalPager with a 40 dp peek and dots, labelled "App Store" (Don yes 11 Dec 2026).
- VERSION unchanged (no tag on this branch; the 3.1.4 cycle pins by commit).

### Review ask, Option A (iOS 3.1.4, wp314-w3-reviewask; Don yes 11 Dec 2026)

- `review.banner`: now "Leave a review" (was "Love Wedding Player? Leave a review"). The banner no longer asks how the user feels.
- `rating.prompt.feedback`: now "Send feedback" (was "Something not right? Tell us first"). One neutral label for everyone, never a mood split.
- `postWedding.cta.review`: now "Write a review" (was "Leave a Review"). The button opens the App Store write-review page; it never calls the system rating prompt.
- `rating.feedback.noMail.title` "Email us at support@weddingplayer.app", `rating.feedback.noMail.body`, `rating.feedback.noMail.copy` "Copy address", `rating.feedback.noMail.ok` "OK" (new): the alert shown when Send feedback is tapped and the device has no Mail account, so the tap is never silent.
- iOS retires its rating pre-prompt sheet, so `rating.prompt.title`, `rating.prompt.body` and `rating.prompt.rate` are no longer read by iOS. They stay until Android drops its use. Android: never show a mood question before a review ask (WP Design spec section 9); re-derive the Play In-App Review trigger before taking these strings.
- VERSION unchanged (no tag on this branch; the 3.1.4 cycle pins by commit).

### Fade expectations (iOS 3.1.4, wp314-w2-fadeexp; Don yes 11 Dec 2026)

- `settings.crossfade.toggle.caption`: now says which songs overlap (Wedding Player Originals and imported files); `%d` is the crossfade length in seconds. `settings.crossfade.toggle.caption.noAppleMusic` (new): the iOS 17 and Mac Catalyst variant. WP Design spec 9.3 (11 Dec 2026) gives both keys the same sentence with no Apple Music claim, because an Apple Music song only crossfades when it was started a particular way.
- `settings.fadeOut.label`: now "Fade duration" (the slider sets fade in too). `settings.fadeOut.caption`: names everything the slider drives. `settings.playback.footer` (new): a song only fades at its end when its own Fade out switch is on.
- `trim.ending.*`, `trim.fadeIn.*`, `trim.fadeOut.*`, `trim.fadeDuration.footer` (new): the trim screen's "How this song ends" line and the renamed fade switches (copy that was hardcoded in iOS TrimEditSheet).
- `ending.*` and `moment.endings.*` (new): the per-song ending cue (Crossfades, Fades out, Stops at m:ss, Loops) and the moment warning line in Setup and Rehearsal.
- `momentInfo.crossfade` stays until Android drops its use (iOS no longer shows it).
- Android: re-derive the ending truth table from the Android engine before taking these strings; do not ship the iOS sentences on trust (WP Design spec section 7).
- VERSION unchanged (no tag on this branch; the 3.1.4 cycle pins by commit).

### Settings > Account plan clarity (iOS 3.1.4, wp314-acctplan; Don yes 3 Dec 2026)

- `settings.account.premium.badge`: now "PAID ONCE" (was "ACTIVE MEMBER"). Full Access is a one-off purchase, and two couples have asked to cancel a subscription they never had.
- `settings.account.premium.caption` (new): "No subscription, so nothing renews and there's nothing to cancel." Shown under the Full Access title. iOS and Android.
- `settings.account.venue.renews` "Renews on %@", `settings.account.venue.trialEnds` "Free month ends on %@. Renews after that unless you cancel.", `settings.account.venue.ends` "Ends on %@. It won't renew.", `settings.account.venue.familyShared` "Shared with you through Family Sharing." (new): the Pro caption, from StoreKit subscription status. `%@` is a long date in the user's locale ("4 January 2027"). iOS only (Play Billing gives no renewal date on the device).
- `settings.account.manage.title` "Manage Subscription", `settings.account.manage.caption` "Change your plan or cancel.", `settings.account.manage.a11yHint.ios` / `.android` (new): the Pro row that opens Apple's or Google Play's own subscription page.
- VERSION unchanged (no tag on this branch; the 3.1.4 cycle pins by commit).

### Paywall close button (iOS 3.1.3, paywall122)

- `paywall.dismiss.a11y`: now "Close" (was "Dismiss"), the VoiceOver label of the close (X) button. iOS reads it on the Full Access paywall and on the note from Don and Nic (TeamNoteView); Android picks up the same value from this file. Value change only, no new key, so VERSION stays 1.0.112 (Don 2026-10-31).

### Apple Music access prompt (iOS 3.1.2, U312-amauth)

- `preCeremony.warning.amNotAuthorized.detail.notDetermined` / `.detail.denied` (new): the Go Live readiness card's detail now matches the access state. Not yet asked: "Tap below and iOS will ask you to allow it." Denied: "Turn on Media & Apple Music for Wedding Player in Settings." The old `.detail` key stays for Android.
- `music.accessCard.title`, `.body.notDetermined.one` / `.other`, `.body.denied.one` / `.other`, `.allow`, `.openSettings` (new): main-screen card shown when the wedding holds Apple Music songs but this device has not been given access, for example after a reinstall or an iCloud restore. "Allow" asks iOS; "Open Settings" when access was turned off.

### Tutorials (iOS 3.1.2)

- `content/defaults.json` `tutorialsManifestURL`: `https://cdn.weddingplayer.app/tutorials/tutorials.json`. iOS and Android read this same address. Swift `SharedContent.Defaults.tutorialsManifestURL`, Kotlin `Defaults.tutorialsManifestUrl`.
- New strings: `tutorials.title`, `tutorials.helpCard`, `tutorials.offline`, `tutorials.footer`, `tutorials.episode`, `tutorials.watched`, `tutorials.close`, `tutorials.play.hint`.
- VERSION 1.0.110. Continues the 1.0.x sequence used for new keys.
- List strings for the design A screen (iOS 3.1.2): `tutorials.allEpisodes`, `tutorials.upNextEpisode`, `tutorials.watchAgainEpisode`, `tutorials.progress`. VERSION 1.0.111, still on the 1.0.x sequence used for new keys.
- `backups.restore.error.notEnoughSpace` (new, iOS 3.1.3 U313-icd2 review): "There isn't enough free space to open this backup. Free up about %@ and try again." `%@` is the amount to free, formatted for the user's locale (iOS ByteCountFormatter). Shown when a `.wpbackup` needs more free space than the device has, on every open route; a backup over the size cap still gets `backups.restore.error.tooLarge`. Copy approved by Don 2026-10-27. VERSION 1.0.112.
- `backups.versions.latest` (new, iOS 3.1.3 TF 121 B3, two lines per WP Design 31 Oct 2026): the label "Latest backup", shown under `backups.versions.none` on a wedding's history when it has no earlier versions. The second line is `backups.versions.latest.detail` "%1$@ on your %2$@" (an iPhone or iPad backup) or `backups.versions.latest.detail.android` "%@ on Android", with the first letter capitalised ("Today at 11:10 on your iPhone"). The row has one VoiceOver label: `backups.versions.latest.a11y` "Latest backup, %1$@, on your %2$@" or `backups.versions.latest.a11y.android` "Latest backup, %@, on Android". The time is the same relative time the status card uses (`backups.when.*`, for example "today at 11:10"); the device is iPhone or iPad, never the device's own name. "this" is only for a backup made on the device being viewed, and a backup's manifest cannot tell that, so it is never used. Android: same screen, same keys. VERSION stays 1.0.112 (no tag on the 3.1.3 cycle).

iOS 3.1.1 onboarding and paywall copy (approved by Don 2026-10-05).

### Localisation (`localisation/en.json`)
- `paywall.feature.playback.title`: now "Full tracks and Live Mode on the day" (was "Full Playback + Live Mode").
- `paywall.feature.sync.title`: now "iCloud backup and sync" (was "Back up and sync").
- `paywall.link.venue` and `settings.account.venue.title`: now "Wedding Player Pro" (was "Professional Licence").
- `live.goLive.locked`: now "Unlock Live Mode" (was "Unlock Features"). `preview.cta.unlock` keeps "Unlock Features".
- `personalisation.cta.continue`: now "Continue" (was "CONTINUE"), sentence case to match the onboarding buttons.
- `personalisation.cta.startAdding`: now "Start adding music" (was "START ADDING MUSIC"), the same button's last step.
- `paywall.appleIdScope` (new, iOS): "Unlocks on devices signed in to the Apple ID that buys it.", one line under the couple paywall's price.
- `settings.fadeOut.caption` (new): "How long a track ramps to silence on playback. Used when Fade out is on for a track, and by the Fade out button between moments." The approved caption from 8e94a13, which only reached a backup branch, so iOS 3.1.1 showed the raw key under Settings > Playback.
- `transport.fadeAndEnd`: now "Fade to End" (was "Fade & End"), matching "Fade to <moment>" and "Fading to End". `demo.tip.exit.playing.tip` names the button the same way.

- `onboarding.role.body`: now "Planning one wedding, or running them for a living? We'll set everything up around you." (was "Whether you're planning your own big day or helping run someone else's, …"). iOS 3.1.2 (Don 2026-10-09): a family member buying for someone else's wedding read "helping run someone else's" as the pro option.
- `onboarding.role.couple.title`: now "I'm planning a wedding" (was "I'm planning my own wedding"), same reason.
- `paywall.link.couple`: now "I'm just planning one wedding →" (was "I'm just planning my own wedding →"), matching the role picker.
- `backups.backUpNow.footer`: now "Wedding Player also backs up on its own: once a day, after an app update, when you leave the app after making changes, and before bigger deletes such as a moment or a whole wedding." (was "...after you edit, once a day, after an update, and before anything is deleted."). iOS 3.1.2 (Don 2026-10-12): only bigger deletes take a backup first, so "before anything is deleted" overclaimed.
- `backups.count.onlyDeleted`, `backups.detail.noDate`, `backups.detail.affected`, `backups.detail.deleted` (new): iOS 3.1.2 Backups list counts and detail grouping (U312-bkdetail).
- `backups.detail.changed` (new): "Changed since this backup", the header over the weddings that differ from now, listed first in a backup's detail screen. iOS 3.1.2 (U312-bkchanged, Don 2026-10-13).
- `backups.detail.uncopied.one` / `.other` (new): "N of your own music files weren't on the iPhone (or iPad) when this backup was made. Their tracks will show as not on this device.", under a wedding in a backup's detail screen and in its Restore as a Copy prompt when the backup holds fewer of its imported files than it has imported tracks. iOS 3.1.2 (U312-bkchanged addendum, Boss 2026-10-13).
- iOS 3.1.2 app and help copy pass (Don 2026-10-12, "yes to all"; source `research/WP_312_APP_SITE_MISMATCH_VALIDATION.md`):
  - The paid tier is "Full Access" in app UI: `paywall.eyebrow` "WEDDING PLAYER FULL ACCESS", `settings.account.premium.title` "Wedding Player Full Access", `settings.sync.locked.subtitle` and `settings.account.upgrade.couple.title` say "Wedding Player Full Access" (were "Premium").
  - `trial.nowPlaying.subtitle` "Previews play for 15 seconds until you unlock" (was "Playback limited to 15 seconds in Free Mode"); `trial.banner` "Previews only: tap to unlock" (was "Free Mode: Tap to unlock"); `onboarding.pro.demoComplete.unlockBlock.trialNote` "Set up free. Previews play for 15 seconds until you unlock."
  - `live.exit.message` "Go back to the main screen to edit and practise." (was "Return to rehearsal mode.").
  - `iPad.empty.addMusic` lists AIFF and drops "free" before Originals.
  - `getMusic.title.browse` (new): "Browse Originals", the Originals screen opened from the picker's Browse Originals button.
  - Removed unused keys: `live.rehearsalMode`, `downloads.tip.body`, `onboarding.demoComplete.unlockBlock.trialNote`.

### Help (`content/help-content.json`)
- iOS 3.1.2 copy pass (same source): new Getting Started item "What happens the first time I open Wedding Player?" (role, names and date, demo skip and Remove demo tracks); six default Moments counted per section; add-music steps match each app (Add Tracks / Edit Tracks, Add Local Files, Add Originals with Browse Originals, the Apple Music tabs, reorder and remove); Offline Readiness or the Ready to Go Live check as the download route; low battery listed as Critical; the Device Volume row; Open Apple Music opens your playlists (not the download arrow); Go Live gated on the checklist and volume, not warnings; the big button starts and fades each moment; no mute-switch advice; trim editor via Edit Tracks and the scissors; Android trim preview labels; "Main Screen" tip label; Exit Live Mode tip; Originals picker and Offline Readiness tips; the Browse tip typo.
- Android local file formats (U312-flachelp, tested on Android v3.1.1 2026-10-12): `add-music-android`, `getting-music-on-device-android` and `track-missing-android` list MP3, M4A, WAV, FLAC and OGG (Vorbis), all of which import and play. AIFF fails to import on Android, so `track-missing-android` says to convert it to M4A or WAV, and the old "FLAC and OGG are not currently supported" line is gone. iOS items unchanged.

### Narration audio (`setup/audio/`, `demo/audio/`)
- Re-voiced with Sulafat, same wording, filenames and formats: the nine setup clips (mono 128 kbps) and the four narrated demo tracks (stereo 192 kbps, voice re-laid over the original music at the original start times, same track lengths). Several setup clips run longer (setup-moments +5.3 s, setup-primer +3.0 s), so the iOS setup-pager cues are re-derived in the app. Android bundles its own copies in its app assets and is not changed here.
- Don's notes from the 3.1.1 (103) device listen: `setup-moments` says "Drinks Reception" (was "drink reception"). The entrance and signing narrated tracks add "and when the next moment appears, tap Start Signing The Register / Start The Couple Exit to continue through the ceremony", before the final Fade Out call to action. The exit track's last instruction is now "tap Fade to End to complete the ceremony, and tap Continue when you're ready to try out Wedding Player". The three changed demo tracks are re-mixed over the clean music master with a duck under every voice line, and the exit track's music is brought down 4.5 dB (it was the hottest master at -10.6 LUFS), so it now sits below the other narrated tracks (-16.2 LUFS integrated, was -12.2).
- Don's note from the 3.1.1 (105) device test: `role` now ends "such as a wedding planner, celebrant or anyone managing multiple weddings" (was "such as a wedding planner or celebrant"). Re-voiced with Sulafat, wording checked by transcription, level matched to the old clip (-17.9 vs -17.4 LUFS); 10.4 s -> 13.0 s. No cues depend on this clip.
- Don's note from the 3.1.1 (107) device test: `couple-personalisation` opened with an audible sigh (the 6 Oct take leaked its "reassure a nervous couple" direction and the leak trim cut 0.0 s) and read flat. Re-voiced with Sulafat in an upbeat direction, same wording (checked by transcription), clean first-word start, level matched to the old clip; 12.1 s -> 9.4 s. No cues depend on this clip.

### Help content (`content/help-content.json`)
- New iOS-only Troubleshooting item `bought-on-wrong-iphone`, "Bought on the wrong iPhone?": the unlock belongs to the buying Apple ID; Restore Purchases on a device signed in to it, otherwise contact support.

## v1.0.108 - 2026-09-30

### Help content (`content/help-content.json`)
- Go Live screen tip: corrected the spelling of "simplified".

## v1.0.89 - 2026-06-18

Review-prompt copy refresh, and a platform-leak fix in the rate button.

### Localisation (`localisation/en.json`)
- `rating.prompt.body`: now "If Wedding Player is earning its place in your day, a quick rating helps other couples find it" (was "Your feedback helps other couples find us").
- `rating.prompt.rate`: now "Rate Wedding Player" (was "Rate Us on the App Store"). Fixes an Android leak: the old string named the App Store, but Android sends users to the Play Store. The new label is platform-neutral; the rate action was already platform-correct (iOS SKStoreReviewController / App Store deep link, Android Play In-App Review).
- `rating.prompt.feedback`: now "Something not right? Tell us first" (was "Help, Feedback & Contact Us"). Note: this key is shared by the rating pre-prompt and the post-wedding review view.
- `rating.prompt.title` and `rating.prompt.notNow` unchanged.

## v1.0.88 - 2026-06-13

Strings for the personalised recommendation email: couples and pros can edit the canned recommendation email and save their own version per role.

### Localisation (`localisation/en.json`)
- Added `settings.share.email.personalise` (button), `settings.share.email.editor.title` / `.footer` / `.subject` / `.body` / `.save` / `.reset` / `.saved`, and `settings.share.email.editor.resetConfirm.title` / `.message`. Drives the new in-app editor where a saved message replaces the canned default when the recommendation email is created. Local per-device, role-aware (couple / pro stored independently).

## v1.0.87 - 2026-06-11

Wedding-day positioning sweep of help content, the verified Spotify answer, and the Ready to Go Live rename alignment.

### Help content (`content/help-content.json`)
- Wedding-day pivot: "ceremony music app" -> "wedding day music app"; Moments described as sections of the wedding day; retitled "How do I set up my wedding day moments?" and "How do I switch to Live Mode on the day?"; screen-tip groups now "Running the music on the day", "Personalising your wedding day", "Set the wedding date" (matches the Wedding Date setting). "Wedding Player Ceremony" Apple Music playlist name kept (literal product name).
- Spotify entry rewritten on verified facts: replaces the incorrect 30-second-previews claim with the real restrictions (no fades/blending, no offline, personal use only, stream-only DJ-partner precedent), Android route included, links weddingplayer.app/music/spotify.
- Renamed-feature alignment: "Pre-Ceremony Readiness check" -> "Ready to Go Live check" in title, body, and screen-tip screenName, matching the shipped sheet UI; "pre-flight check" -> "Ready to Go Live checks". Screen-tip ids unchanged.
- Em-dash cleanup: all 21 instances resolved to colons/commas per house style.

### Localisation (`localisation/en.json`)
- `downloads.readiness`: "CEREMONY READINESS" -> "WEDDING DAY READINESS" (Offline Readiness screen header).
- `trial.body`: em-dash resolved to a colon.

## v1.0.86 - 2026-06-09

New Pro subscription pricing (monthly + annual, 1-month free trial) plus the paywall and trial-info copy overhaul.

### Localisation (`localisation/en.json`)
- Pro paywall: added `paywall.pro.trial.headline` / `.subhead`, `paywall.pro.savings.badge` (annual-explicit), `paywall.pro.disclaimer`. `paywall.venue.title` "Professional Licence" -> "Pro Subscription".
- Trial-info sheet: tier card "FREE" -> "INCLUDED"; role-aware `trialInfo.title(.pro)` and `trialInfo.subtitle(.pro)`; unlock headers "FULL ACCESS" -> "ALL FEATURES" and the pro header -> "ALL PRO FEATURES"; new `trialInfo.cta.startTrial` ("Start my free month") and `trialInfo.cta.maybeLater`; reworded `trialInfo.pro.priceQualifier` / `trialInfo.pro.value`. The word "free" is reserved for the trial throughout.
- `live.goLive.locked` value set to "Unlock Features"; `settings.venueUpsell.subtitle` made trial-forward.

## v1.0.85 - 2026-06-09

Share Wedding Player screen: App Store / Website QR labels and a role-aware recommendation email.

### Localisation (`localisation/en.json`)
- Added Share-screen keys for the App Store / Website segmented toggle (`settings.share.platform.appStore`, `.website`, `.googlePlay`), the website caption (`settings.share.caption.website`), and per-target QR accessibility labels (`settings.share.qr.accessibility.appStore` / `.website` / `.googlePlay`).
- Added a role-aware recommendation email: `settings.share.email.couple.subject` / `.body` (a couple's personal recommendation) and `settings.share.email.pro.subject` / `.body` (a wedding professional's solution-to-a-problem note), plus `settings.share.emailRecommendation`. Reworded `settings.share.body`.
- The `.googlePlay` label and accessibility string are retained for the Android port, which keeps the App Store + Google Play layout (iOS uses App Store + Website to satisfy App Store Review guideline 2.3.10).

## v1.0.84 - 2026-06-08

Onboarding narration audio cleaned up: denoised, true-peak fixed, level-matched, folded to mono (the "A_gentle" pass).

### Audio (`setup/audio/`)
- The nine pure-voice onboarding clips (welcome, role, couple-personalisation, pro-intro, setup-primer, setup-moments, setup-music, setup-preview, completion) were reprocessed: folded to mono, 75 Hz high-pass, light broadband denoise (drops the room-tone floor by roughly 20 dB in the gaps), and EBU R128 normalisation to -16 LUFS with a -1.0 dBTP ceiling (fixes the true-peak overs). Word timing preserved (durations within 0.04 ms; a constant ~25 ms MP3-codec offset only, no drift), so the setup-pager cue constants are unchanged. Demo narrated tracks (voice over music) left untouched.

## v1.0.83 - 2026-06-08

"Building your ceremony" help card rebranded to "Building your Wedding Day".

### Help content (`content/help-content.json`)
- `main-player-setup` card: title "Building your ceremony" becomes "Building your Wedding Day", and all four "ceremony" mentions become "Wedding Day" (the main screen where you build your Wedding Day timeline; the moments of your Wedding Day; rehearse your full Wedding Day timeline). Also corrected "you're arranged" to "you've arranged".

## v1.0.82 - 2026-06-08

Splash subtitle sentence-cased so only the highlighted "Wedding Music" stands out.

### Strings (`localisation/en.json`)
- `onboarding.splash.subtitle`: "Your Wedding Music Deserves More Than Just a Playlist" becomes "Your Wedding Music deserves more than just a playlist" (only "Your" and the gold-highlighted "Wedding Music" stay capitalised).

## v1.0.81 - 2026-06-07

Pre-Go-Live readiness sheet: rename "Start the Ceremony" to "Go Live" and reframe the header around Go Live.

### Strings (`localisation/en.json`)
- `preCeremony.eyebrow.default`: "PRE-CEREMONY" becomes "PRE GO LIVE".
- `preCeremony.title.default`: "Ready for the ceremony?" becomes "Ready to Go Live?".
- `preCeremony.button.start`: "Start the Ceremony" becomes "Go Live".
- `preCeremony.checklist.intro`: "...then tap Start the Ceremony." becomes "...then tap Go Live.".
- `preCeremony.subtitle.complete`: "Tap Start the Ceremony when you're set." becomes "Tap Go Live when you're set.".

### Help (`content/help-content.json`)
- Pre-ceremony readiness help step and the "Before going Live" card now reference the "Go Live" button instead of "Start the Ceremony".

## v1.0.80 - 2026-06-07

Trial-info subtitle wording tweak.

### Strings (`localisation/en.json`)
- `trialInfo.subtitle`: second sentence "Upgrade to full access when you need all of the features." becomes "Upgrade to unlock all of the features."

## v1.0.79 - 2026-06-07

Track-preview unlock CTA copy refresh (consistency with the paywall/button rename).

### Strings (`localisation/en.json`)
- `preview.cta.unlock`: "Unlock Full Access" becomes "Unlock Features".

## v1.0.78 - 2026-06-07

Paywall ("Unlock Full Access" screen) copy refresh.

### Strings (`localisation/en.json`)
- `paywall.title`: "Unlock Full\nAccess" becomes "Unlock All\nFeatures".
- `paywall.feature.playback.title`: "Full Ceremony Playback" becomes "Full Playback".

## v1.0.77 - 2026-06-07

Trial-info ("Free and full access") copy refresh.

### Strings (`localisation/en.json`)
- `trialInfo.subtitle`: "Set up your ceremony now. Upgrade when you need full playback." becomes "You can use Wedding Player for free as below. Upgrade to full access when you need all of the features."
- `trialInfo.cta.unlock`: "Unlock full access" becomes "Unlock all features now".

## v1.0.76 - 2026-06-06

Re-recorded onboarding narration and demo narrated tracks, for iOS build 59.

### Onboarding audio (`setup/audio/`)
- Re-recorded narration clips: `welcome` (drops the spoken voice on/off line), `setup-primer` (the "three elements" intro reworded to hold the whole day, not just the ceremony), `setup-moments` (now references the evening), `setup-music`, `setup-preview`, `couple-personalisation`, and a shorter `completion`.
- Removed `pre-demo.mp3`: the pre-demo spoken intro was dropped from the onboarding flow and the clip is no longer played.

### Demo audio (`demo/audio/`)
- Re-recorded `a-thousand-tomorrows-narrated` and `as-we-sign-our-names-narrated` to shorten the musical intro before the instructional voice starts. The clean masters are unchanged; durations stay in step (114.83s and 91.95s), so the iOS per-track metadata needs no change.

### Localisation (`localisation/en.json`)
- `demo.tip.entrance.stopped.action`: "Tap the big play button above to start the track" becomes "Tap Start the Ceremony" (matches the demo's Start the Ceremony button).
- `demo.tip.entrance.stopped.tip`: cleared to "" to drop the duplicate "tap play to start" instruction, so the entrance card collapses to the explainer plus the single Start the Ceremony CTA.

## v1.0.75 - 2026-06-06

Demo "Couple Exit" track swap and the splash tagline rebrand, for iOS build 59.

### Demo audio (`demo/audio/`)
- Replace the demo's Couple Exit track. Adds `pop-strings-finale.mp3` (edited-clean, 87.5s), `pop-strings-finale-narrated.mp3` (the same edit with the instructional voice mixed in-place, same duration), and `pop-strings-finale-full.mp3` (the full 105.4s master). The demo plays the edited cut; when a couple or pro keeps the demo, iOS swaps in the full master and corrects the kept track's duration/peak/gain. The previous `from-this-day-on*.mp3` files remain for now (Android still references them until its parity bump).

### Localisation (`localisation/en.json`)
- Add `demo.track.pop-strings-finale.title` ("Pop Strings Finale") and `.artist` ("Wedding Player Demo"), siblings of the other demo-track keys.
- `onboarding.splash.subtitle`: "Your Ceremony Music Deserves More Than Just a Playlist" becomes "Your Wedding Music Deserves More Than Just a Playlist" (brand rebrand, applied across the app and the website).

### Demo manifest (`demo/manifest.json`)
- `demo_003` now points at `pop-strings-finale.mp3` with the new keys and the edited 87s duration (Android-facing; iOS reads track metadata from the app).

## v1.0.74 - 2026-06-05

Onboarding narration audio for the iOS narration release (build 58). Audio only: no change to localisation, help, palette, catalogue, or the demo manifest.

### Onboarding audio
- Add the full first-run narration set (welcome, role, couple-personalisation, pro-intro, pre-demo, completion) plus the re-recorded setup-pager clips, all consumed by iOS build 58.

## v1.0.73 - 2026-06-03

Narrated demo audio and setup-pager narration assets for the iOS narration release. Adds new audio files only: no change to localisation, help, palette, catalogue, or the demo manifest, so existing iOS and Android codegen inputs are byte-identical to v1.0.72.

### Demo audio (`demo/audio/`)
- Add narrated masters as siblings of the clean tracks: `a-thousand-tomorrows-narrated.mp3`, `as-we-sign-our-names-narrated.mp3`, `from-this-day-on-narrated.mp3`. Don's instructional voice mixed in-place over the music (same duration as the clean masters, within 0.2 dB loudness). iOS installs the narrated set for the demo and swaps each track back to clean when a couple or pro keeps the demo, so a kept ceremony never carries the narrator.

### Setup audio (`setup/audio/`, new)
- Add the four setup-pager narration clips: `setup-primer.mp3`, `setup-moments.mp3`, `setup-music.mp3`, `setup-preview.mp3`. Productionises the clips previously committed directly in the iOS app; iOS now rsyncs them from here at build time. Android inherits later.

## v1.0.66 - 2026-06-01

Catalogue-pipeline and CDN tooling polish. Scripts only: no change to any app-facing content, localisation, help, palette, or catalogue data, so iOS and Android codegen inputs are byte-identical to v1.0.65.

### Tooling (`scripts/`)
- `catalogue-pipeline/brief.py`: add closed-vocabulary catalogue facets (genre, moods, instrumentation) to StyleSpec and emit them into brief.json and the markdown brief. These drive the public /music page filters once a track is approved.
- `catalogue-pipeline/review.py`: write the new facet fields (genre, mood, instrumentation, tempo, vocal, dateAdded) onto approved catalogue rows, and capture hidden artist-search aliases into the website repo's private style-refs.json (never uploaded to the CDN, never shown).
- `catalogue-pipeline/intake.sh`, `generate-previews.sh`: lengthen audition preview clips from 15 seconds to 30 seconds; add `--force` to regenerate previews when the clip spec changes without the source MP3 changing.
- `sync-to-cdn.sh`: fire the weddingplayer-site Cloudflare Pages deploy hook (read from a gitignored `.deploy-hook` file) after a catalogue upload so the /music page rebuilds.
- `.gitignore`: ignore `.deploy-hook` so the deploy-hook URL can never be committed.

## v1.0.65 - 2026-05-26

Reword the demo Signing The Register tip card's looping instruction. Was "Looping is set within the Moment editor." which read as a reference to the Edit Moments management view; users actually toggle Loop Moment inside each moment's Edit Tracks screen. Now reads "Tap Edit Tracks on the moment to turn Loop Moment on." for concrete action-pointing.

### Localisation (`localisation/en.json`)
- `demo.tip.register.stopped.tip`: clarified looping path.

## v1.0.64 - 2026-05-26

Reword the demo "tap the big blue button" tip-card prompts to be colour-agnostic. The play button now tints with the active moment's colour, so calling it "blue" is stale across roughly half the moments. Affects iOS + Android demo flows.

### Localisation (`localisation/en.json`)
- `demo.tip.entrance.stopped.action`: "Tap the big blue button" to "Tap the big play button".
- `demo.tip.register.stopped.action`: same change.
- `demo.tip.exit.stopped.action`: same change.

## v1.0.63 - 2026-05-25

Reword the first step of the `where-to-find-music-breadcrumb` Help item to be more action-oriented (calls out the actual buttons) and less specific about the in-app layout (which can change). Was "Open any moment in setup mode and tap Get more music below the Add Tracks pills."; now "Tap Add or Edit Tracks on a moment and tap Get more music at the bottom of the screen."

### Content (`content/help-content.json`)
- `where-to-find-music-breadcrumb` step 1 reworded.
- `version` bumped 1.6 -> 1.7.

## v1.0.62 - 2026-05-25

Trim the `where-to-find-music-breadcrumb` Help item from three steps to two. The third step ("Each route has a Guide button that opens the full walkthrough at weddingplayer.app/music with screenshots and step-by-step instructions.") felt redundant: users following the breadcrumb to the Get-more-music sheet will see the per-section Guide pills directly, and don't need to be told about them in advance.

### Content (`content/help-content.json`)
- `where-to-find-music-breadcrumb` steps trimmed from 3 to 2.
- `version` bumped 1.5 -> 1.6.

## v1.0.61 - 2026-05-25

Collapse the `where-to-find-music` section to a single breadcrumb item now that the new in-app Get-more-music sheet (iOS commit `3480a61`, with per-section `/music/*` Guide pills shipped in #352) is the natural discovery surface for this content. Five long item walkthroughs (~50 lines of help-content) duplicated what the sheet plus the website music topic hub already cover better.

### Content (`content/help-content.json`)
- Removed: `buy-music-no-subscription`, `buy-music-itunes-store-ios`, `buy-music-amazon`, `buy-music-qobuz`, `buy-music-other-stores` (the five original Build 49 items).
- Added: single `where-to-find-music-breadcrumb` item titled "Where do I find more music?" pointing users at the in-app Get-more-music sheet plus the weddingplayer.app/music hub.
- `version` bumped 1.4 -> 1.5.

Help & Support stays focused on in-app mechanics; purchase walkthroughs live on the website where they can be updated without an app review cycle.

## v1.0.60 - 2026-05-25

Loop copy sweep after Build 55 #345/#229 enabled Loop on multi-track moments. Two help/demo strings still spoke about Loop as a single-track-only feature with track-level semantics. Now updated to reflect the moment-level reality and match the in-app toggle label "Loop Moment".

### Content (`content/help-content.json`)
- Playlist-editor screen tip `Loop track` -> `Loop Moment`: icon `edit` -> new `loop` token, context rewritten to describe the moment-level wrap behaviour (all tracks play in order, then wrap back to the first) with the red looping indicator on playback.
- `version` bumped 1.3 -> 1.4.

### Icons (`content/icons.json`)
- New `loop` token: iOS `repeat`, Android `Repeat`. Matches the in-app loop indicator SF Symbol on iOS.

### Localisation (`localisation/en.json`)
- `demo.tip.register.stopped.context`: dropped the "if you have a single track" caveat; now mentions Loop Moment + multi-track wrap behaviour.

## v1.0.59 - 2026-05-25

Help-content URL refresh after the weddingplayer.app music-hub revamp. The three remaining `weddingplayer.app/blog/how-to-add-music-to-wedding-player` references in `where-to-find-music` now point to dedicated music-hub sub-pages instead of the redirected hub overview, so couples land directly on the relevant content.

### Content (`content/help-content.json`)
- `buy-music-no-subscription` overview link: `/blog/how-to-add-music-to-wedding-player` -> `/music/individual-tracks`.
- `buy-music-itunes-store-ios` "if it doesn't appear" link: `/blog/how-to-add-music-to-wedding-player` -> `/music/apple-music` (closer topical match: the troubleshooting is about Apple Music Library sync, not buying).
- `buy-music-other-stores` walkthrough link: `/blog/how-to-add-music-to-wedding-player` -> `/music/individual-tracks`.
- `version` bumped 1.2 -> 1.3.

### Companion
- Carried alongside 080d61c (already on main, untagged before this release): Amazon UK MP3 URL replacement in `en.json`. Bundled into v1.0.59.

## v1.0.58 - 2026-05-24

Wedding Player Originals catalogue metadata expansion. Adds six new fields per track (`genre`, `mood`, `instrumentation`, `tempo`, `vocal`, `dateAdded`) and refreshes every track's `sourceHash` and `previewVersion` to the latest preview generation. Powers the filterable browse view on `weddingplayer.app/music`. iOS and Android consumers can pick this up at any time; the new fields are additive and platforms ignore unknown keys.

### Catalogue (`catalogue/catalogue.json`)
- 36+ tracks now carry: `genre` (Classical, Acoustic, Folk, Pop, etc.), `mood` (array, e.g. Romantic + Serene), `instrumentation` (Piano, Guitar, Mixed, etc.), `tempo` (Slow / Moderate / Fast), `vocal` (boolean), `dateAdded` (YYYY-MM-DD).
- Every `sourceHash` and `previewVersion` refreshed to the latest CDN preview generation (e.g. wp_002 v5 to v7).
- Net change: +433 lines, -74 lines.

### Companion
- `weddingplayer.app/music` page goes live with working filters once the website submodule is bumped to v1.0.58.

## v1.0.57 - 2026-05-24

New help section "Where to Find Music" covering DRM-free on-device track purchases for couples without an Apple Music subscription. Surfaces in iOS Help & Support, Android Help, and the website support page (after consumer submodule bumps).

### Content (`content/help-content.json`)
- `version` bumped 1.1 to 1.2.
- New section `where-to-find-music` with 5 items:
  - `buy-music-no-subscription` (both): "I don't have Apple Music. Where can I buy tracks?" Explains DRM-free, points to walkthrough.
  - `buy-music-itunes-store-ios` (ios): Buying on the built-in iTunes Store app.
  - `buy-music-amazon-mp3` (both): Buying on amazon.co.uk/music/MP3 via Safari/Chrome.
  - `buy-music-qobuz` (both): Buying via the native Qobuz app.
  - `buy-music-other-stores` (both): 7digital and file-format guidance (MP3/M4A both platforms, FLAC Android only).
- All items link to the full walkthrough at weddingplayer.app/blog/buy-drm-free-music-iphone-android.

### Companion deliverables (separate repos, not in this bump)
- New blog post `buy-drm-free-music-iphone-android.md` on the weddingplayer-site repo.
- Pointer added from existing post `how-to-add-your-own-music-files-to-wedding-player.md`.

## v1.0.43 — 2026-05-18

Trim editor help content for 2.1.4 (Build 50). New `?` button on the TrimEditSheet surfaces this content via `ScreenTipState.shared.show("trim-editor")`.

### Content (`content/help-content.json`)
- New `screenTips` entry `trim-editor` — five actions covering: set start/end points (sliders + mm:ss fields, auto-enable-fade-on-touch), fade in/out toggles (and where fade duration is set), preview buttons (From in-point / To out-point / Full trimmed clip, plus the AM-uses-main-player note), Reset Trim button (Build 50 #264), Save/Cancel persistence.

### Icons (`content/icons.json`)
- New `scissors` token — `ios: scissors` / `android: ContentCut`. Used by the new trim-editor screen tip; available for other surfaces that surface trim state.

### Not in this bump
- Hardcoded English strings from CHANGELOG #234, #236, #237, #240, #241 and the recent #257/#258/#260/#261/#262/#263/#264 still pending extraction to `localisation/en.json`. Logged for the next bump; functionality ships on iOS while strings stay inline.

## v1.0.35 — 2026-05-08

Last three "Aeroplane Mode" residues swept from `content/help-content.json`. The v1.0.27 sweep covered the body copy but left two screen-tip `context` fields and one `label` referring to the British spelling. Reads inconsistently with the system "Airplane Mode" label and the body text on the same screens.

### Content (`content/help-content.json`)
- Main Player tip — "Top of the screen shows whether **Airplane Mode** is on…" (was Aeroplane).
- Offline Readiness tip — `label` "Test in **Airplane** Mode" + matching `context` body (both were Aeroplane).

No `version` field bump on the JSON itself — the codegen pulls strings, not the file's `version`. Shared VERSION bumped 1.0.34 → 1.0.35 so platforms can pin a stable point.

## v1.0.34 — 2026-05-08

Telemetry contract correction — splash events renamed to match what both platforms actually send. No localisation, content, or codegen output changes.

### Docs (`docs/onboarding-events.md`)
- Renamed `splash_shown` → `splash_v2_shown`. Renamed `splash_skipped` → `splash_v2_skipped`. Both iOS and Android already send the `_v2` variants in code; the contract was the outlier.
- Updated the "First-run conversion" funnel to reference `splash_v2_shown`.
- Added a footnote explaining the `_v2` suffix: the V1 splash (gold ring + 8 confetti dots, light theme) shipped briefly on iOS Build 48 and was deleted in iOS commit `38dcda4` before any production telemetry accumulated. The suffix keeps a clean separation if a V3 design ever lands.

### Verification
- No code in either platform repo references the renamed events — the contract was previously documenting names that were never fired. Both platforms send `splash_v2_skipped` today; both will start sending `splash_v2_shown` in the same iOS / Android commits that bump this submodule pin.

## v1.0.33 — 2026-05-08

Folds the last three iOS hardcoded-copy overrides back into shared content so iOS and Android stay in sync.

### Localisation (`localisation/en.json`)
- `onboarding.personalise.body` — value updated to "Tell us who's getting married and roughly when. We'll personalise the walkthrough so it reads as your ceremony." (was the older "Just your names and roughly when…" stub which iOS had been overriding inline).
- `nowPlaying.finalTrack` — value updated from "FINAL TRACK" to "CEREMONY ENDS AFTER THIS". Reads the moment as well as the track context: when there is no further populated moment to advance to, this *is* the end of the ceremony's audio.
- `setupGuide.tips.body.prefix` / `setupGuide.tips.body.suffix` — new pair flanking an inline `?` SF Symbol in the SetupGuideCard tip-cards section.
- `setupGuide.darkMode.title` / `setupGuide.darkMode.body.prefix` / `setupGuide.darkMode.body.suffix` — new keys for the SetupGuideCard dark-mode section, with the body split around an inline settings-icon SF Symbol.

`setupGuide.tips.detail` is left in place but unused on iOS; Android can adopt the same prefix/suffix split when it picks up the SetupGuideCard.

### Verification
- `swiftc -parse` clean on regenerated `SharedContent.generated.swift`.
- iOS swap of remaining hardcoded strings to `String.shared("…")` lands in the same iOS commit that bumps the submodule pin.

## v1.0.31 — 2026-05-08

Onboarding redesign — content side. Adds the strings and the cross-platform telemetry contract for the new role-aware first-run flow shipping in iOS Build 48 (Phases 2–6) and the Android port.

### Localisation (`localisation/en.json`)
- `onboarding.splash.subtitle` — "Ceremony Music" (gold subtitle on the new animated splash).
- `onboarding.role.*` — six keys covering the role-gate header, body, and the two card titles + bodies (couple / wedding-professional).
- `onboarding.personalise.*` — eleven keys covering the new single-screen `CouplePersonalisationView` (header, body, section labels, name placeholders, date-mode toggle, CTA, footnote).
- `onboarding.pro.demoComplete.*` — nine keys covering the Wedding-Professional variant of the demo-complete view (header, body, two option rows with title/body, three CTAs).
- `demo.couple.partner1` / `partner2` — "Nicola" / "Alex" — canonical demo couple names so iOS auto-personalisation and Android auto-personalisation match.
- `paywall.link.couple` — "I'm just planning my own wedding →" — reciprocal cross-link added to `VenuePaywallView`.

All additions; no existing keys touched.

### Docs
- `docs/onboarding-events.md` — full TelemetryDeck contract for the new flow. Documents the canonical `UserRole` raw values (`couple`, `wedding_professional`), the demo-complete action raw values (`setup`, `replay`, `reset`, `keep_demo`), every event name + payload schema, the `source` values for paywall events, and the funnels worth building. **Both platforms must follow this verbatim** — TelemetryDeck aggregates by string match.

### Verification
- `swiftc -parse` clean on regenerated `SharedContent.generated.swift`.
- iOS Build 48 swap of hardcoded strings to `String.shared("…")` lands in the same iOS PR that bumps the submodule pin.

## v1.0.0 — 2026-05-03

Initial release. First cut of the shared-content repo, consumable from both iOS and Android via submodule + build-time codegen.

**Shipped in:** _pending iOS Phase 2 — will ship as part of iOS 2.1.2 (Build 46+) and Android 2.1.2_

### Catalogue
- 35-track manifest (`catalogue/catalogue.json`) mirrored from `cdn.weddingplayer.app/music/catalogue.json` as of 2026-05-03
- 35 preview clips (`catalogue/previews/wp_002.mp3` … `wp_036.mp3`) at 15s each
- Note: track numbering starts at `wp_002` — `wp_001` does not exist

### Demo
- 5 demo MP3s (`demo/audio/`) with kebab-case canonical filenames
- Demo manifest (`demo/manifest.json`) with id, filename, displayTitleKey, artistKey, durationSecs

### Defaults
- `content/defaults.json` schemaVersion 1
- 12-colour Ethereal Ceremony palette with light/dark adaptive hex pairs + tab variants
- `colourAutoSequence` for automatic colour assignment on new moments
- 6 default moments (Guests Arriving / Walking The Aisle / Signing The Register / The Couple Exit / Wedding Breakfast / Drinks Reception)
- 3 demo moments (subset, used in demo mode only)
- 2 segments (daytime, evening)
- IAP product id, CDN base URL, playback defaults (5s fade, 3s crossfade, autoAdvance true)
- Per-platform overrides scaffolded — none currently set

### Localisation
- `localisation/en.json` — stub corpus (~40 keys) covering app name, segments, colours, default + demo moment names, demo track titles/artists, paywall basics, onboarding page titles
- Full corpus (~150 keys) to be authored during iOS Phase 2a as views are refactored

### Scripts
- `scripts/codegen/generate-swift.sh` — emits `SharedContent.generated.swift` from defaults.json + en.json
- `scripts/codegen/generate-kotlin.sh` — emits `SharedContent.generated.kt` and optionally `strings.xml`; applies `platformOverrides.android`
- `scripts/generate-previews.sh` — copied from iOS repo. Regenerates 15s preview clips from Google Drive masters.
- `scripts/sync-to-cdn.sh` — placeholder; to be wired up post-launch

### Docs
- `README.md`, `CHANGELOG.md`, `VERSION`
- `docs/ADDING-A-TRACK.md`, `docs/CHANGING-A-DEFAULT.md`, `docs/ADDING-A-STRING.md`, `docs/ADDING-A-LANGUAGE.md`

### Verification
- `swiftc -parse` clean on generated Swift
- Generated Kotlin compiles structurally (full Kotlin compile happens during Android build wiring in Phase 3)
- Generated `strings.xml` is valid XML with Android resource-naming conventions (dotted/hyphenated keys → underscored)
