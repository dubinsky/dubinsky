# Keys

Each group directory has a `Keys` directory next to its repositories.
`Keys` is created by hand.
It is not a git checkout.
direnv reads the group `.envrc`, and an infra checkout reads its own `.envrc`.

Gradle reads `ORG_GRADLE_PROJECT_<property>` from the environment.
`signingKey` and `signingPassword` are those properties.
The Plugin Portal reads `GRADLE_PUBLISH_KEY` and `GRADLE_PUBLISH_SECRET`.

The names below are this machine.
Another machine uses the same roles and its own filenames.

| Role | File on this machine | Who reads it |
|---|---|---|
| Central username and password | `~/Podval/Keys/mavenCentralUsername` and `mavenCentralPassword` | The Podval `.envrc` and the OpenTorah `.envrc`, as `ORG_GRADLE_PROJECT_mavenCentralUsername` and `ORG_GRADLE_PROJECT_mavenCentralPassword`. The libraries that publish to Central use them. |
| Podval signing key | `~/Podval/Keys/gnupg.dub-podval-org.key` and `gnupg.dub-podval-org.password` | The Podval `.envrc`, as `ORG_GRADLE_PROJECT_signingKey` and `ORG_GRADLE_PROJECT_signingPassword`. Publications under `org.podval` use this key. |
| OpenTorah signing key | `~/OpenTorah/Keys/gnupg.dub-opentorah-org.key` and `gnupg.dub-opentorah-org.password` | The OpenTorah `.envrc`, as the same two signing properties. Publications under `org.opentorah` use this key. |
| Plugin Portal | `~/Podval/Keys/gradle.publish.key` and `gradle.publish.secret` | The Podval `.envrc`, as `GRADLE_PUBLISH_KEY` and `GRADLE_PUBLISH_SECRET`. `scalajs-gradle` publishes with these. |
| xAI model API | `~/Podval/Keys/xai.key` | The Podval `.envrc`, as `XAI_API_KEY`. This does not call the Cloud Agents API. |
| Cursor API key | `~/Podval/Keys/grok-build-api.key`, mode 600, not exported by `.envrc` | A desktop script that creates the Cloud Agent environment or starts an agent on it. At <https://grok.com/dashboard/api-keys>, create the **Cursor** key with the **Agents** permission and leave **Cursor CLI and SDK** off. A **Grok API** key calls the model API and does not call this. A key whose text starts with `grok_` cannot set Cloud Agent secrets. See [[Grok]]. Those API notes are the manual section "This machine, and an outside person". |
| rclone | `~/OpenTorah/Keys/rclone.conf` and `~/CognoMath/Keys/rclone.conf` | That group's `.envrc`, as `RCLONE_CONFIG`. |
| GCP key | `~/<Group>/Keys/terraform-<project>.json`, or `grok-bot-<project>.json` when the first file is absent | That group's `infra/.envrc`, as `GOOGLE_CREDENTIALS` and `GOOGLE_CLOUD_KEYFILE_JSON`. |
| Cloudflare token | `~/<Group>/Keys/<org>-cloudflare-api-token.txt`, or the `grok-bot-` file when the first is absent | That group's `infra/.envrc`, as `CLOUDFLARE_API_TOKEN`. |

The CognoMath `.envrc` sets the git email and rclone.
It does not load a Central token.

GitHub environment `publish` is a different store.
Its secrets and the workflows that are not on `master` yet are [[Grok]].
The manual sections are "Publish threat model" and "What a workflow pin does", and the procedure the agent runs is the
release skill in that repository.

`Keys` is outside the composite closure.
See [[Grok]].
The closure list is the manual's repository table.
