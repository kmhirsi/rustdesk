# Design report: rustdesk-delamain-test

> [!CAUTION]
> **Failing: no working design system.** rustdesk-delamain-test: grade **F** (49 / 100).
> Capped at 49 (from 52) because of colours written by hand: 6% of 165 colour uses go through a token (155 hand-written colours).
> Failing: colours written by hand; lengths off the scale.
> - Replace the hand-written colours that match a token: #ffffff → ic_launcher_background, #dddddd → border, #24252b → canvasColor.
> - Declare spacing, radius and type-size steps as tokens next to the colours, from the inferred scales below.
> - Declare a space scale as tokens (the code mostly uses 2, 4, 5, 6, 8, 10, 12, 16 px) and snap the other values to it.

Generated 2026-12-24 at `6fe8bfa` by `delamain design`. The full spec is in `design-spec.json` next to this file. The sections below follow the UI view of the Delamain Web UI.

## Summary

|  |  |
| --- | --- |
| Kind | visual |
| Surfaces | Flutter (128), Android views (XML resources) (20), Web (CSS and markup) (11), UIKit (2) |
| Files read | 162 of 1012 (171 tests, docs, fixtures and other non-product files left out) |
| Design values found | 1416 |
| Tokens | 19 colour, 0 space, 0 radius, 0 size, 0 font |
| Distinct colours | 52 |
| Design docs | - |

## Sections

| Group | Section | State | Open |
| --- | --- | --- | --- |
| Identity | [Mark](#mark) | 🟡 Partly found | 1 gap |
| Identity | [Wordmark and lockups](#wordmark-and-lockups) | 🟡 Partly found | 1 gap |
| Foundations | [Colour](#colour) | ❌ Failing | 3 findings, 1 gap |
| Foundations | [Type](#type) | 🟡 Partly found | 1 gap |
| Foundations | [Space and shape](#space-and-shape) | ❌ Failing | 1 finding |
| Expression | [Components](#components) | 🟡 Partly found | 1 gap |
| Expression | [Motion and sound](#motion-and-sound) | ⬜ Not found | 1 gap |
| Expression | [Words](#words) | ⬜ Not found | 1 gap |
| Files | [Assets](#assets) | ✅ Complete | - |
| Exceptions | [Exceptions](#exceptions) | 🟡 Partly found | 1 gap |

## Checks

|  | Check | Weight | Score | Finding |
| --- | --- | --- | --- | --- |
| ✅ | The UI code can be read | 10 | 100 | Read Flutter, Android views (XML resources), Web (CSS and markup), UIKit. |
| ⚠️ | Design tokens are declared | 20 | 60 | 19 colour tokens, 0 spacing tokens, 0 radius tokens, 0 type-size tokens, 0 font tokens. |
| ❌ | Colours come from tokens | 25 | 6 | 6% of 165 colour uses go through a token (155 hand-written colours). |
| ⚠️ | The palette is small and distinct | 10 | 58 | 52 distinct colours after merging shades closer than ΔE 2.3; 5 near-duplicate token pairs. |
| ❌ | Spacing, radius and type sizes follow a scale | 10 | 34 | 0% of 730 lengths use a token; 235 hand-written lengths sit off the 4-step grid or the declared scale. |
| ✅ | No copy-pasted rules or components | 10 | 100 | 0 duplicates among 305 style rules and 3 components. |
| ✅ | Few inline styles | 5 | 86 | 2 inline style values. |
| ✅ | Light and dark themes | 5 | 100 | Theme switching found (flutter-dark); 0 colour tokens change per theme. |
| ✅ | Few font families | 5 | 100 | 3 font families named (WorkSans, monospace, Consolas). |

## Next steps

1. Replace the hand-written colours that match a token: #ffffff → ic_launcher_background, #dddddd → border, #24252b → canvasColor. _(up to +26)_
2. Declare spacing, radius and type-size steps as tokens next to the colours, from the inferred scales below. _(up to +9)_
3. Declare a space scale as tokens (the code mostly uses 2, 4, 5, 6, 8, 10, 12, 16 px) and snap the other values to it. _(up to +7)_
4. Merge near-identical tokens, starting with darkGray and hoverBorder. _(up to +5)_

## Mark

**🟡 Partly found.** The logo, icon and favicon files the product ships, read from the repo.

<img src="../../res/logo-header.svg" alt="res/logo-header.svg" height="48"> <img src="../../res/logo.svg" alt="res/logo.svg" height="48"> <img src="../../flutter/assets/icon.svg" alt="flutter/assets/icon.svg" height="48"> <img src="../../res/icon.png" alt="res/icon.png" height="48">

- `res/logo-header.svg`
- `res/logo.svg`
- `flutter/assets/icon.svg`
- `res/icon.png`

22 mark files found.

> [!NOTE]
> **Not found: rules for the mark.** The code holds the mark, not how to use it: clear space, smallest size, where it goes, what not to do.
>
> **Next step:** Write those rules into the design doc, next to the mark.

## Wordmark and lockups

**🟡 Partly found.** The product name, set in its own type, beside its mark.

**rustdesk**, from the Cargo.toml, set in WorkSans, the first font the code declares. Mark: `res/logo-header.svg`.

> [!NOTE]
> **Not found: lockups.** No mark beside the name, and no rules for how the two sit together, were found in the code.
>
> **Next step:** Draw the lockups the product uses (mark and name side by side, mark alone) and keep them as files next to the mark.

## Colour

**❌ Failing.** Every colour token, the colours used in the code grouped by how close they are, and how text sits on its surfaces.

> [!WARNING]
> **Needs work: design tokens are declared.** 19 colour tokens, 0 spacing tokens, 0 radius tokens, 0 type-size tokens, 0 font tokens.
>
> **Next step:** Declare spacing, radius and type-size steps as tokens next to the colours, from the inferred scales below.

> [!CAUTION]
> **Failing: colours come from tokens.** 6% of 165 colour uses go through a token (155 hand-written colours).
> - `flutter/android/app/src/main/res/drawable/floating_window.xml:3`: #ffffff (grey-50) ×23 → use ic_launcher_background
> - `src/ui/cm.css:29`: #808080 (grey-400) ×14
> - `flutter/lib/desktop/pages/desktop_home_page.dart:355`: #dddddd (grey-100) ×9 → use border (ΔE 5.2)
> - `src/ui/cm.css:238`: #000000 (grey-950) ×8
> - `flutter/lib/common.dart:487`: #24252b (grey-750) ×5 → use canvasColor (ΔE 2.1)
> - `flutter/lib/desktop/pages/desktop_setting_page.dart:1635`: #ffcc00 (yellow-150) ×4
>
> **Next step:** Replace the hand-written colours that match a token: #ffffff → ic_launcher_background, #dddddd → border, #24252b → canvasColor.

> [!WARNING]
> **Needs work: the palette is small and distinct.** 52 distinct colours after merging shades closer than ΔE 2.3; 5 near-duplicate token pairs.
> - `darkGray`: darkGray #949494 ≈ hoverBorder #999999 (ΔE 1.6)
> - `primary`: primary #0071ff ≈ sidebarColor #0c6af6 (ΔE 2.1)
> - `accent`: accent #0071ff ≈ sidebarColor #0c6af6 (ΔE 2.1)
> - `accent50`: accent50 #0071ff77 ≈ sidebarColor #0c6af6 (ΔE 2.1)
> - `accent80`: accent80 #0071ffaa ≈ sidebarColor #0c6af6 (ΔE 2.1)
>
> **Next step:** Merge near-identical tokens, starting with darkGray and hoverBorder.

### Tokens

| Token | Value | Uses | Declared in |
| --- | --- | --- | --- |
| `primary` | #0071ff | 10 | flutter/android/app/src/main/res/values/colors.xml:3 |
| `ic_launcher_background` | #ffffff | 0 | flutter/android/app/src/main/res/values/ic_launcher_background.xml:3 |
| `grayBg` | #efeff2 | 0 | flutter/lib/common.dart:252 |
| `accent` | #0071ff | 0 | flutter/lib/common.dart:253 |
| `accent50` | #0071ff77 | 0 | flutter/lib/common.dart:254 |
| `accent80` | #0071ffaa | 0 | flutter/lib/common.dart:255 |
| `canvasColor` | #212121 | 0 | flutter/lib/common.dart:256 |
| `border` | #cccccc | 0 | flutter/lib/common.dart:257 |
| `idColor` | #00b6f0 | 0 | flutter/lib/common.dart:258 |
| `darkGray` | #949494 | 0 | flutter/lib/common.dart:259 |
| `cmIdColor` | #21790b | 0 | flutter/lib/common.dart:260 |
| `button` | #2c8cff | 0 | flutter/lib/common.dart:262 |
| `hoverBorder` | #999999 | 0 | flutter/lib/common.dart:263 |
| `kColorWarn` | #f5853b | 0 | flutter/lib/consts.dart:302 |
| `borderColor` | #2f65ba | 0 | flutter/lib/desktop/pages/desktop_home_page.dart:36 |
| `_kImageBorderColor` | #caf702 | 0 | flutter/lib/desktop/widgets/kb_layout_type_chooser.dart:15 |
| `sidebarColor` | #0c6af6 | 0 | flutter/lib/desktop/widgets/titlebar_widget.dart:3 |
| `backgroundStartColor` | #0583ea | 0 | flutter/lib/desktop/widgets/titlebar_widget.dart:4 |
| `backgroundEndColor` | #0697ea | 0 | flutter/lib/desktop/widgets/titlebar_widget.dart:5 |

### Colours in use, grouped by how close they are

| Colour | Name | Uses | Hand-written | Members | Tokens |
| --- | --- | --- | --- | --- | --- |
| `#ffffff` | grey-50 | 24 | 23 | #ffffff | ic_launcher_background |
| `#808080` | grey-400 | 14 | 14 | #808080 |  |
| `#000000` | grey-950 | 11 | 11 | #000000 |  |
| `#dddddd` | grey-100 | 13 | 13 | #dddddd #d9d9d9 #e0e0e0 #e4e4e4 |  |
| `#0071ff` | indigo-400 | 7 | 2 | #0071ff #0c6af6 | primary, accent, accent50, accent80, sidebarColor |
| `#24252b` | grey-750 | 7 | 6 | #24252b #212121 | canvasColor |
| `#ffcc00` | yellow-150 | 4 | 4 | #ffcc00 |  |
| `#ff0000` | orange-350 | 5 | 5 | #ff0000 #f82600 |  |
| `#2c8cff` | indigo-350 | 3 | 2 | #2c8cff | button |
| `#32bea6` | teal-300 | 3 | 3 | #32bea6 |  |
| `#e04f5f` | red-350 | 3 | 3 | #e04f5f |  |
| `#e242bc` | pink-350 | 3 | 3 | #e242bc |  |
| `#f4727c` | red-300 | 3 | 3 | #f4727c |  |
| `#008000` | green-500 | 4 | 4 | #008000 #007f00 |  |
| `#0000ff` | indigo-550 | 2 | 2 | #0000ff |  |
| `#1a1a1a` | grey-800 | 4 | 4 | #1a1a1a #18191e |  |
| `#cccccc` | grey-150 | 4 | 3 | #cccccc #d2d2d2 #d1d1d1 | border |
| `#bbbbbb` | grey-200 | 4 | 4 | #bbbbbb #c0c0c0 |  |
| `#e5e5e5` | grey-100 | 3 | 3 | #e5e5e5 #ececec |  |
| `#0a9471` | teal-400 | 2 | 2 | #0a9471 |  |
| `#c6569d` | pink-400 | 2 | 2 | #c6569d |  |
| `#d0f7ed` | teal-50 | 2 | 2 | #d0f7ed |  |
| `#f7cde8` | pink-100 | 2 | 2 | #f7cde8 |  |
| `#57575a` | grey-550 | 3 | 3 | #57575a #555555 |  |
| `#f5853b` | amber-250 | 2 | 1 | #f5853b | kColorWarn |
| `#f4f5f6` | grey-50 | 7 | 6 | #f4f5f6 #eeeeee #fdeeeb #efeff2 #f7f7f7 | grayBg |
| `#888888` | grey-350 | 2 | 2 | #888888 |  |
| `#d74e4e` | orange-400 | 1 | 1 | #d74e4e |  |
| `#3f3f3f` | grey-650 | 2 | 2 | #3f3f3f #404040 |  |
| `#470f2d` | pink-700 | 1 | 1 | #470f2d |  |
| `#00b6f0` | blue-250 | 1 | 0 | #00b6f0 | idColor |
| `#949494` | grey-350 | 2 | 0 | #949494 #999999 | darkGray, hoverBorder |

### Tokens that are nearly the same colour

- `darkGray` #949494 and `hoverBorder` #999999
- `primary` #0071ff and `sidebarColor` #0c6af6
- `accent` #0071ff and `sidebarColor` #0c6af6
- `accent50` #0071ff77 and `sidebarColor` #0c6af6
- `accent80` #0071ffaa and `sidebarColor` #0c6af6

Themes: light and dark, 0 tokens set per theme.

| Marker | Files | Example |
| --- | --- | --- |
| flutter-dark | 8 | flutter/lib/common.dart |

> [!NOTE]
> **Not found: text and surface pairs.** No token pair of text on surface could be read, so contrast was not checked.
>
> **Next step:** Name the text and surface tokens by role (`--text`, `--surface`) so the pairs can be checked.

## Type

**🟡 Partly found.** The fonts the code declares and the type sizes it uses.

| Family | Uses | Declared | First seen |
| --- | --- | --- | --- |
| WorkSans | 3 | no | flutter/lib/common/widgets/overlay.dart:89 |
| monospace | 1 | no | flutter/lib/desktop/pages/desktop_setting_page.dart:3540 |
| Consolas | 1 | no | src/ui/common.css:148 |

### Type sizes, inferred from the code

| Size | Uses |
| --- | --- |
| 20 px | 5 |
| 18 px | 5 |
| 16 px | 19 |
| 15 px | 15 |
| 14 px | 18 |
| 13 px | 11 |
| 12 px | 36 |
| 11 px | 9 |

> [!NOTE]
> **Not found: type-size tokens.** 23 sizes are written by hand.
>
> **Next step:** Declare these sizes as tokens and use them.

## Space and shape

**❌ Failing.** The spacing and corner radii the code uses, as a scale.

> [!CAUTION]
> **Failing: spacing, radius and type sizes follow a scale.** 0% of 730 lengths use a token; 235 hand-written lengths sit off the 4-step grid or the declared scale.
> - `flutter/lib/common.dart:345`: space 3
> - `flutter/lib/common.dart:642`: space 10.0
> - `flutter/lib/common.dart:916`: space 30
> - `flutter/lib/common.dart:269`: radius 5
> - `flutter/lib/common.dart:289`: radius 5
> - `flutter/lib/common.dart:386`: radius 18.0
>
> **Next step:** Declare a space scale as tokens (the code mostly uses 2, 4, 5, 6, 8, 10, 12, 16 px) and snap the other values to it.

| Kind | Scale | From | Hand-written | Off scale | Most used |
| --- | --- | --- | --- | --- | --- |
| space | 2, 4, 5, 6, 8, 10, 12, 16 | inferred | 479 | 176 | 8×104 12×44 16×40 5×39 4×39 10×34 |
| radius | 2, 4, 5, 6, 8, 10, 15, 16 | inferred | 97 | 48 | 8×21 5×10 6×10 4×8 10×8 15×7 |
| type size | 11, 12, 13, 14, 15, 16, 18, 20 | inferred | 154 | 11 | 12×36 16×19 14×18 15×15 13×11 11×9 |

## Components

**🟡 Partly found.** The parts of the interface, read from the code.

1 android view, 187 Flutter widgets, 3 pages.

| Name | Kind | Where |
| --- | --- | --- |
| FloatingWindowService | android view | `flutter/android/app/src/main/kotlin/com/carriez/flutter_hbb/FloatingWindowService.kt:32` |
| CustomAlertDialog | Flutter widget | `flutter/lib/common.dart:1062` |
| AccessibilityListener | Flutter widget | `flutter/lib/common.dart:1476` |
| _CountDownButton | Flutter widget | `flutter/lib/common.dart:3566` |
| ComboBox | Flutter widget | `flutter/lib/common.dart:3728` |
| _Logo | Flutter widget | `flutter/lib/common.dart:3853` |
| AddressBook | Flutter widget | `flutter/lib/common/widgets/address_book.dart:28` |
| AddressBookTag | Flutter widget | `flutter/lib/common/widgets/address_book.dart:752` |
| AnimatedRotationWidget | Flutter widget | `flutter/lib/common/widgets/animated_rotation_widget.dart:4` |
| ApiServerWarning | Flutter widget | `flutter/lib/common/widgets/api_server_warning.dart:23` |
| AudioInput | Flutter widget | `flutter/lib/common/widgets/audio_input.dart:11` |
| AutocompletePeerTile | Flutter widget | `flutter/lib/common/widgets/autocomplete.dart:276` |
| ChatPage | Flutter widget | `flutter/lib/common/widgets/chat_page.dart:15` |
| PasswordStrengthIndicator | Flutter widget | `flutter/lib/common/widgets/custom_password.dart:72` |
| DialogTextField | Flutter widget | `flutter/lib/common/widgets/dialog.dart:504` |
| ValidationField | Flutter widget | `flutter/lib/common/widgets/dialog.dart:583` |
| DialogVerificationCodeField | Flutter widget | `flutter/lib/common/widgets/dialog.dart:728` |
| PasswordWidget | Flutter widget | `flutter/lib/common/widgets/dialog.dart:824` |
| KeyboardShortcutsPageBody | Flutter widget | `flutter/lib/common/widgets/keyboard_shortcuts/page_body.dart:48` |
| InfoTooltipIcon | Flutter widget | `flutter/lib/common/widgets/keyboard_shortcuts/page_body.dart:459` |
| _RecordingDialog | Flutter widget | `flutter/lib/common/widgets/keyboard_shortcuts/recording_dialog.dart:60` |
| _IconOP | Flutter widget | `flutter/lib/common/widgets/login.dart:61` |
| ButtonOP | Flutter widget | `flutter/lib/common/widgets/login.dart:91` |
| WidgetOP | Flutter widget | `flutter/lib/common/widgets/login.dart:253` |
| LoginWidgetOP | Flutter widget | `flutter/lib/common/widgets/login.dart:581` |
| LoginWidgetUserPass | Flutter widget | `flutter/lib/common/widgets/login.dart:632` |
| MyGroup | Flutter widget | `flutter/lib/common/widgets/my_group.dart:14` |
| OidcAuthStatus | Flutter widget | `flutter/lib/common/widgets/oidc_auth_status.dart:13` |
| _OidcAuthFallback | Flutter widget | `flutter/lib/common/widgets/oidc_auth_status.dart:52` |
| DraggableChatWindow | Flutter widget | `flutter/lib/common/widgets/overlay.dart:15` |
| CustomAppBar | Flutter widget | `flutter/lib/common/widgets/overlay.dart:155` |
| DraggableMobileActions | Flutter widget | `flutter/lib/common/widgets/overlay.dart:173` |
| Draggable | Flutter widget | `flutter/lib/common/widgets/overlay.dart:336` |
| IOSDraggable | Flutter widget | `flutter/lib/common/widgets/overlay.dart:455` |
| QualityMonitor | Flutter widget | `flutter/lib/common/widgets/overlay.dart:561` |
| BlockableOverlay | Flutter widget | `flutter/lib/common/widgets/overlay.dart:645` |
| _PeerCard | Flutter widget | `flutter/lib/common/widgets/peer_card.dart:29` |
| BasePeerCard | Flutter widget | `flutter/lib/common/widgets/peer_card.dart:540` |
| PeerTabPage | Flutter widget | `flutter/lib/common/widgets/peer_tab_page.dart:29` |
| PeerSearchBar | Flutter widget | `flutter/lib/common/widgets/peer_tab_page.dart:687` |
| PeerViewDropdown | Flutter widget | `flutter/lib/common/widgets/peer_tab_page.dart:797` |
| PeerSortDropdown | Flutter widget | `flutter/lib/common/widgets/peer_tab_page.dart:890` |
| RefreshWidget | Flutter widget | `flutter/lib/common/widgets/peer_tab_page.dart:967` |
| PullDownMenuEntryImpl | Flutter widget | `flutter/lib/common/widgets/peer_tab_page.dart:1058` |
| _PeersView | Flutter widget | `flutter/lib/common/widgets/peers_view.dart:70` |
| BasePeersView | Flutter widget | `flutter/lib/common/widgets/peers_view.dart:413` |
| RawKeyFocusScope | Flutter widget | `flutter/lib/common/widgets/remote_input.dart:16` |
| RawTouchGestureDetectorRegion | Flutter widget | `flutter/lib/common/widgets/remote_input.dart:61` |
| RawPointerMouseRegion | Flutter widget | `flutter/lib/common/widgets/remote_input.dart:595` |
| CameraRawPointerMouseRegion | Flutter widget | `flutter/lib/common/widgets/remote_input.dart:643` |
| ResizablePanelRow | Flutter widget | `flutter/lib/common/widgets/resizable_side_panel.dart:12` |
| ResizableSidePanel | Flutter widget | `flutter/lib/common/widgets/resizable_side_panel.dart:35` |
| TrackpadSpeedWidget | Flutter widget | `flutter/lib/common/widgets/setting_widgets.dart:279` |
| OnlineStatusWidget | Flutter widget | `flutter/lib/desktop/pages/connection_page.dart:24` |
| ConnectionPage | Flutter widget | `flutter/lib/desktop/pages/connection_page.dart:191` |
| DesktopHomePage | Flutter widget | `flutter/lib/desktop/pages/desktop_home_page.dart:29` |
| DesktopKeyboardShortcutsPage | Flutter widget | `flutter/lib/desktop/pages/desktop_keyboard_shortcuts_page.dart:26` |
| DesktopSettingPage | Flutter widget | `flutter/lib/desktop/pages/desktop_setting_page.dart:65` |
| _General | Flutter widget | `flutter/lib/desktop/pages/desktop_setting_page.dart:400` |
| _Safety | Flutter widget | `flutter/lib/desktop/pages/desktop_setting_page.dart:1050` |

_And 131 more, in design-spec.json._

> [!NOTE]
> **Not found: live specimens.** The parts are listed from the code. Drawing them live needs the app running, which the spec does not do.
>
> **Next step:** Add a story or a specimen page per component, so each can be seen on its own.

## Motion and sound

**⬜ Not found.** Durations, easings, keyframes and sound.

### Sound

No sound files. Most products have none; nothing to do.

> [!NOTE]
> **Not found: motion.** No transition, animation, keyframes or motion library was found.
>
> **Next step:** If the UI moves, declare its durations and easings as tokens first.

## Words

**⬜ Not found.** The words on buttons, headings and labels, and how they are cased.

> [!NOTE]
> **Not found: interface words.** No button, heading, label, placeholder or aria-label text was found in the code. The words may live in translation files.
>
> **Next step:** Keep the interface words in one place, and write down their voice and casing.

## Assets

**✅ Complete.** The files the interface draws on.

| Kind | Count | Examples |
| --- | --- | --- |
| vector | 59 | `flutter/assets/actions.svg`, `flutter/assets/actions_mobile.svg`, `flutter/assets/android.svg`, `flutter/assets/arrow.svg` |
| icon | 41 | `fastlane/metadata/android/en-US/images/icon.png`, `flutter/android/app/src/main/res/mipmap-hdpi/ic_launcher.png`, `flutter/android/app/src/main/res/mipmap-hdpi/ic_launcher_foreground.png`, `flutter/android/app/src/main/res/mipmap-hdpi/ic_launcher_round.png` |
| image | 25 | `fastlane/metadata/android/en-US/images/phoneScreenshots/1.png`, `fastlane/metadata/android/en-US/images/phoneScreenshots/2.png`, `fastlane/metadata/android/en-US/images/phoneScreenshots/3.png`, `fastlane/metadata/android/en-US/images/phoneScreenshots/4.png` |
| font | 6 | `flutter/assets/address_book.ttf`, `flutter/assets/device_group.ttf`, `flutter/assets/gestures.ttf`, `flutter/assets/more.ttf` |
| image set | 1 | `flutter/ios/Runner/Assets.xcassets/LaunchImage.imageset/Contents.json` |

## Exceptions

**🟡 Partly found.** Everything that goes around the system: hand-written values, off-scale lengths, inline styles.

### Colours written by hand

| Value | Uses | Nearest token | Where |
| --- | --- | --- | --- |
| `#ffffff` | 23 | `ic_launcher_background` (ΔE 0) | `flutter/android/app/src/main/res/drawable/floating_window.xml:3`, `flutter/lib/desktop/widgets/tabbar_widget.dart:1496` |
| `#808080` | 14 | - | `src/ui/cm.css:29`, `src/ui/cm.css:242` |
| `#dddddd` | 9 | `border` (ΔE 5.2) | `flutter/lib/desktop/pages/desktop_home_page.dart:355`, `flutter/lib/desktop/pages/desktop_home_page.dart:370` |
| `#000000` | 8 | - | `src/ui/cm.css:238`, `src/ui/common.css:207` |
| `#24252b` | 5 | `canvasColor` (ΔE 2.1) | `flutter/lib/common.dart:487`, `flutter/lib/common.dart:494` |
| `#ffcc00` | 4 | - | `flutter/lib/desktop/pages/desktop_setting_page.dart:1635`, `flutter/lib/desktop/pages/desktop_setting_page.dart:1687` |
| `#ff0000` | 4 | - | `src/ui/cm.css:173`, `src/ui/cm.css:254` |
| `#32bea6` | 3 | - | `flutter/lib/common.dart:1320`, `flutter/lib/desktop/pages/connection_page.dart:124` |
| `#e04f5f` | 3 | - | `flutter/lib/common.dart:1323`, `flutter/lib/desktop/pages/connection_page.dart:125` |
| `#e242bc` | 3 | - | `flutter/lib/desktop/pages/desktop_home_page.dart:633`, `flutter/lib/mobile/pages/server_page.dart:320` |
| `#f4727c` | 3 | - | `flutter/lib/desktop/pages/desktop_home_page.dart:634`, `flutter/lib/mobile/pages/server_page.dart:321` |
| `#008000` | 3 | `cmIdColor` (ΔE 2.4) | `src/ui/cm.css:67`, `src/ui/cm.css:150` |
| `#0000ff` | 2 | - | `flutter/android/app/src/main/kotlin/com/carriez/flutter_hbb/MainService.kt:831`, `src/ui/cm.css:67` |
| `#0071ff` | 2 | `primary` (ΔE 0) | `flutter/android/app/src/main/res/drawable/check_blue.xml:1`, `flutter/lib/desktop/pages/server_page.dart:466` |
| `#00000000` | 2 | - | `flutter/android/app/src/main/res/drawable/floating_window.xml:3`, `flutter/lib/desktop/widgets/tabbar_widget.dart:90` |
| `#1a1a1a` | 2 | `canvasColor` (ΔE 3) | `flutter/android/app/src/main/res/drawable/floating_window.xml:5`, `flutter/lib/desktop/widgets/tabbar_widget.dart:1483` |
| `#bbbbbb` | 2 | `border` (ΔE 5.3) | `flutter/lib/common.dart:172`, `src/ui/common.css:121` |
| `#e5e5e5` | 2 | `grayBg` (ΔE 3.1) | `flutter/lib/common.dart:174`, `flutter/lib/common.dart:186` |
| `#18191e` | 2 | `canvasColor` (ΔE 3.5) | `flutter/lib/common.dart:476`, `flutter/lib/common.dart:477` |
| `#2c8cff` | 2 | `button` (ΔE 0) | `flutter/lib/common.dart:1325`, `flutter/lib/desktop/pages/desktop_setting_page.dart:2715` |
| `#0a9471` | 2 | - | `flutter/lib/common/widgets/dialog.dart:167`, `flutter/lib/desktop/pages/desktop_home_page.dart:1080` |
| `#c6569d` | 2 | - | `flutter/lib/common/widgets/dialog.dart:168`, `flutter/lib/desktop/pages/desktop_home_page.dart:1081` |
| `#d0f7ed` | 2 | `grayBg` (ΔE 4.4) | `flutter/lib/common/widgets/dialog.dart:171`, `flutter/lib/desktop/pages/desktop_home_page.dart:1084` |
| `#f7cde8` | 2 | - | `flutter/lib/common/widgets/dialog.dart:172`, `flutter/lib/desktop/pages/desktop_home_page.dart:1085` |

_And 36 more, in design-spec.json._

### Lengths off the scale

- `flutter/lib/common.dart:345` `3` (space)
- `flutter/lib/common.dart:642` `10.0` (space)
- `flutter/lib/common.dart:916` `30` (space)
- `flutter/lib/common.dart:1040` `5` (space)
- `flutter/lib/common/widgets/address_book.dart:279` `10` (space)
- `flutter/lib/common/widgets/address_book.dart:792` `6.0` (space)
- `flutter/lib/common/widgets/autocomplete.dart:310` `5` (space)
- `flutter/lib/common/widgets/autocomplete.dart:310` `5` (space)
- `flutter/lib/common.dart:269` `5` (radius)
- `flutter/lib/common.dart:289` `5` (radius)
- `flutter/lib/common.dart:386` `18.0` (radius)
- `flutter/lib/common.dart:426` `18.0` (radius)

### Inline styles

- `src/ui/remote.html:33`
- `src/ui/remote.html:34`

### Tokens that do not add up

- `background` used 35×, never declared
- `titleLarge` used 22×, never declared
- `bodySmall` used 10×, never declared
- `error` used 7×, never declared
- `surfaceContainerHighest` used 4×, never declared
- `bodyMedium` used 3×, never declared
- `onSurfaceVariant` used 3×, never declared
- `white` used 2×, never declared
- `titleSmall` used 2×, never declared
- `transparent` used 1×, never declared
- `titleMedium` used 1×, never declared
- `headlineMedium` used 1×, never declared
- `ic_launcher_background` declared, never used (`flutter/android/app/src/main/res/values/ic_launcher_background.xml:3`)
- `grayBg` declared, never used (`flutter/lib/common.dart:252`)
- `accent` declared, never used (`flutter/lib/common.dart:253`)
- `accent50` declared, never used (`flutter/lib/common.dart:254`)
- `accent80` declared, never used (`flutter/lib/common.dart:255`)
- `canvasColor` declared, never used (`flutter/lib/common.dart:256`)
- `border` declared, never used (`flutter/lib/common.dart:257`)
- `idColor` declared, never used (`flutter/lib/common.dart:258`)
- `darkGray` declared, never used (`flutter/lib/common.dart:259`)
- `cmIdColor` declared, never used (`flutter/lib/common.dart:260`)
- `button` declared, never used (`flutter/lib/common.dart:262`)
- `hoverBorder` declared, never used (`flutter/lib/common.dart:263`)

> [!NOTE]
> **Not found: approved exceptions.** No list says which of these are meant.
>
> **Next step:** Fix the ones that are mistakes, and list the rest with a reason, so the next read can tell them apart.
