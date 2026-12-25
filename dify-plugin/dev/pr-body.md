# Plugin Submission

## Plugin information

- **Author**: useapi
- **Plugin name**: muse_useapi
- **Version**: 0.1.1
- **Source repository**: https://github.com/useapi/muse-api/tree/main/dify-plugin
- **Contact**: support@useapi.net

## Submission type

- [ ] New plugin
- [x] Version update

## What changed

Muse now makes videos of up to 30 seconds in one request. The length is said in the prompt, so no parameter changes. The plugin's texts still said "about 10 seconds", so an agent never asked for a longer video.

- **Generate video**: the tool description, the prompt help and the description for the agent say up to 30 seconds and how to ask for it ("Make one 30-second video"), in English, Simplified Chinese, Japanese and Brazilian Portuguese.
- The plugin description, README, localized READMEs and changelog say the same, with the weekly usage of a 10-second and a 30-second video and current Muse plan prices.

No breaking changes: the plugin id, the 13 tools with their parameters and output variables, the credentials, `network.domains` and the dependencies are unchanged. The only code change is the version in the User-Agent header.

useapi.net is not affiliated with Meta; this is stated in the plugin description, README and PRIVACY.md. The plugin itself is free. It requires external services, disclosed in the description and README: a useapi.net subscription ($15/month) and the user's own Muse account at muse.ai (the free plan works).

## Risk level

- [ ] Low risk
- [x] Medium risk
- [ ] High risk

Same as 0.1.0. Medium: the plugin sends user content (prompts, chat messages and uploaded images, videos and audio) to an external service, performs write actions there (generations and chat turns that use the user's weekly Muse allowance, uploads, answers to the agent's permission requests), and downloads the generated files. Every request, downloads included, goes to one fixed HTTPS API, `api.useapi.net`, declared in `manifest.yaml` `network.domains`.

## Required checks

- [x] I have read and followed the [Marketplace submission requirements](https://github.com/langgenius/dify-plugins/blob/main/docs/plugin-submission-requirements.md).
- [x] I have read and comply with the Plugin Developer Agreement.
- [x] I tested this plugin on Dify Community Edition and Dify Cloud, or documented any limitation below.
- [x] The package contains only files needed at runtime.
- [x] The package does not contain secrets, local credentials, `.env` files, `.git` directories, virtual environments, caches, logs, or IDE files.
- [x] The package does not contain executables or bundled binaries, or I explained why they are required below.
- [x] The plugin README includes setup steps, usage instructions, required APIs or credentials, connection requirements, and the source repository link.
- [x] The plugin includes `PRIVACY.md` or a hosted privacy policy, and `manifest.yaml` references it.
- [x] All user-facing text is primarily in English, with any localized README files following the [i18n guidance](https://docs.dify.ai/en/develop-plugin/features-and-specs/plugin-types/multilingual-readme).

## Security and privacy notes

- Network: every call goes only to `https://api.useapi.net/v1/muse`, the one domain in `manifest.yaml` `network.domains`. Only inert types (images, video, audio, PDF, plain text and Markdown) are attached as they are; HTML is attached as plain text (.html.txt) and SVG or unknown types as opaque .bin files. Finished files are downloaded from the same API (`GET /assets/{assetId}`), which streams them from the user's Muse account; the plugin never fetches from another host and does not follow redirects. The `useapi.net` and `muse.ai` hits in the static scan are links inside error messages (the setup docs, and muse.ai where the user signs in to clear an account check), not requests.
- File upload: image, video and audio parameters accept a Dify file the user selected. It is sent to the API as the raw body of the upload endpoint (JPEG, PNG, WebP, MP4, MOV, WebM, MP3, WAV, M4A, OGG, up to 50 MB). The upload tool can instead pass a public https URL, which the API downloads. No filesystem access.
- Credentials: the useapi.net token is a `secret-input` and is sent only in the `Authorization` header to `api.useapi.net`. Error messages never include it (the "token" in error strings is the word, plus a link to the setup page). The Muse account password is never handled by the plugin: accounts are added at useapi.net.
- Agent permission requests: the Muse agent asks before some actions, such as sharing information with a website. The plugin never answers on its own: "Answer a Muse permission request" sends only the decision the user or the Dify agent gives, and its description tells the agent to ask the user first.
- The "payment" and "charged" matches in the financial check, if any, are the 402 Payment Required error message and the subscription price disclosure. The plugin performs no payments or transfers.
- Every request has a timeout (60 s; 90 s for the live account read; 120 to 150 s for job submission and chat messages; 300 s for uploads and downloads). Waits are capped at 420 s, under Dify's 600 s plugin limit: long jobs return a job id and the user checks it with "Get job status".
- The plugin stores nothing; see PRIVACY.md.

## Local validation

```
python -m pytest                                    # 200 passed: every tool with a mocked HTTP layer, SDK loading of all YAML and tool classes, i18n completeness, agent safety
ruff check .                                        # All checks passed
dify plugin package ./dify-plugin                   # plugin packaged successfully
python3 validator/validate-difypkg.py <pkg>         # dify-marketplace-toolkit: 0 blocking failures (review warnings explained in Security and privacy notes)
python3 validator/test-plugin-install.py -d <dir>   # Plugin test result: success
```

## Reviewer notes

The package replaces 0.1.0 in the directory, so only the latest version stays. The manifest declares `tags` (videos, image).

No migration needed: existing workflows and agents keep working.

Limitation: 0.1.0 was tested on Dify Cloud on 2026-11-26. 0.1.1 changes texts only and was checked with the local suite, the toolkit validators and the install test. It was not run on Dify Cloud or on a self-hosted Community Edition instance. 30-second videos were made with the same API request the plugin sends (`POST /jobs/video`) on 2026-12-24.
