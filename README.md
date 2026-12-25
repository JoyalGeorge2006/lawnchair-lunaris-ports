# Lawnchair + Lunaris launcher behaviours

Builds an installable launcher APK from Lawnchair v16.0.0-beta1.0 with two behaviours ported
from Lunaris AOSP's `packages_apps_Launcher3` (branch 16.2):

1. **Icon landing impact** (Lunaris d86f216df0, d166c48365, d9e809fec9, switch 119752c093) -
   when an app closes back onto its home screen icon, the icon squashes and pushes its
   neighbours away. Switchable in Home screen settings, on by default.
2. **Elastic press feedback on icons** (Lunaris 620fa59e93) - press shrinks the icon quickly,
   release springs back past full size.

Three other Lunaris behaviours were not portable and are not included: the Spotlight morph out
of the compact search pill (their own universal-search UI), the home clock fade (Lawnchair has no
home clock), and widget blur pausing during page transitions (no blur widget layer).

The APK is the `lawnWithQuickstepGithubDebug` variant: applicationId `app.lawnchair.github.debug`,
so it installs beside any existing launcher and never takes over as default without being chosen.
Signed with the standard Android debug key.
