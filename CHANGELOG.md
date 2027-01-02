<!-- markdownlint-disable-file MD034 MD012 MD024 -->

# CHANGELOG

## \[unreleased\]

### Features

- *release*: Automate merging of version bump pull requests

- *github_emojis*: Add clear cache option for emoji management

- *cli*: Add verbosity flag support for enhanced logging control

- *cli*: Add verbosity flag for enhanced configuration control

- *tests*: Add insta snapshots for md2html tests

- *tests*: Add snapshots for md2html with links, images, and tables

- *cli*: Add shell completion support for bash, zsh, fish, powershell, elvish, and nushell

- *server*: Improve logging for server run address with TLS support

- *config*: Add public_root caching for optimized path lookups

- *request*: Enhance markdown rendering based on Accept header

- *server*: Add HSTS header middleware for TLS-enabled responses

- *justfile*: Update shell setting and improve version release command

- *emojis*: Make emojis_init function public and update test setup

- *api*: Refactor API service registration and add tests for file endpoints

- *lock-file*: Update

- *cli*: Add carapace_spec_clap support for completion scripts

- *parser*: Add percent-encoding support for TOC links and update tests

- *request*: Implement async file opening and improve index handling

- Add a dependencies for gen shell completion

- *cli*: Add --no-tls flag to disable TLS

- *ci*: Configure attestation permissions for publish jobs

- Allow pr ci build

- *error*: Add NetIo and Serde variants to AppError

- *parser*: Support escaped github emojis

- *emojis*: Create parent directory if missing

- *logger*: Include HTTP method in log format

- *tls*: Canonicalize certificate and key paths

- *request*: Support both TEXT_HTML and TEXT_HTML_UTF_8 for md


### Bug Fixes

- Reset to main

- *dist*: Remove duplicate target platform entry

- *release*: Add missing confirm and script directives for version release

- *release*: Remove unnecessary --squash option from PR merge command

- *release*: Add --squash option to PR merge command

- *release*: Remove unnecessary --auto option from PR merge command

- *release*: Change merge command to use --auto option

- *cli*: Clarify default config file path description

- *parser*: Remove unused mutable variable in md2html function

- *tests*: Add argument support for nextest and all-features-test commands

- *justfile*: Add coverage group and refine version argument pattern

- *config*: Improve default configuration loading and simplify test fixture setup

- *tasks*: Migrate from cargo to vscode-just for task management

- *parser*: Allow unused mutable variable for compatibility with non-github_emojis feature

- *auto-merge*: Update regex pattern for taiki-e/install-action PRs to v2.75.x

- *cofg*: Improve warning message for missing config file

- *request*: Handle non-existent request paths with 404 response

- *cli*: Add value hints for file and directory paths in argument parsing

- *cli*: Improve Nushell completion script generation and error handling

- *tests*: Correct conditional compilation for path traversal tests on Windows

- *tests*: Update path traversal tests to include NOT_FOUND status

- *deps*: Update windows-sys to version 0.60.2 and rustls-webpki to version 0.103.12

- *build*: Include additional git files for change detection

- *auto-merge*: Update regex to match all versions of taiki-e/install-action

- *request*: Correct HTML title escaping in markdown rendering test

- *test*: Ignore not work test

- *justfile*: Update shell setting to use PowerShell and correct version update command

- *gitattributes*: Add linguist-generated flag for CHANGELOG.md

- Copilot Preview

- *tests*: Fuck why has 3 `test_accept_markdown`

- Remove unuse dir

- Remove unuse test

- *justfile*: Fix deprecate warn

- *deps*: Update rust crate actix-files to 0.7.0 (#332)

- *deps*: Update rust crate actix-ip-filter to 0.4.0 (#340)

- Https://github.com/Paul-16098/my-http-server/actions/runs/33091825838/job/98586453249#step:10:31

- Fuck merge

- Why?

- *ci*: Push workflow-generated commits to correct ref

- Fuck

- Allow Generate changelog continue on error

- *deps*: Update rust crate constant_time_eq to 0.6.0 (#347)

- *deps*: Update rust crate utoipa to v6 (#364)

- Update yanked crate

- *deps*: Update webpki-roots to 1.0.11

- *rustls-webpki*: Address RUSTSEC-2026-0382

- *deps*: RUSTSEC-2026-0386

- Fixup! ci(changelog): add workflow_call and update push branches

- *deps*: Update cookie to 0.18.3

- *deps*: RUSTSEC-2026-0592

- *deps*: Update rust crate actix-web-httpauth to 0.9.0 (#445)

### <details><summary>Deps</summary>


- Update taiki-e/install-action action to v2.73.0 (#179)

- Update actions/github-script action to v9 (#182)

- Update rand package to version 0.9.3

- Update taiki-e/install-action action to v2.75.3 (#180)

- Update taiki-e/install-action action to v2.75.5 (#183)

- Update rust crate rustls to v0.23.38 (#185)

- Update taiki-e/install-action action to v2.75.9 (#184)

- Update actions-rust-lang/setup-rust-toolchain action to v1.16.0 (#186)

- Add cargo-llvm-cov to installation in justfile and workflow

- Update taiki-e/install-action action to v2.75.12 (#187)

- Update taiki-e/install-action action to v2.75.13 (#188)

- Update taiki-e/install-action action to v2.75.14 (#189)

- Update rust crate clap to v4.6.1 (#190)

- Update taiki-e/install-action action to v2.75.15 (#191)

- Update taiki-e/install-action action to v2.75.16 (#194)

- Update taiki-e/install-action action to v2.75.17 (#195)

- Update taiki-e/install-action action to v2.75.18 (#196)

- Bump actix-http in the cargo group across 1 directory (#197)

- Bump rustls-webpki from 0.103.12 to 0.103.13 in the cargo group across 1 directory (#199)

- Update taiki-e/install-action action to v2.75.19 (#200)

- Update taiki-e/install-action action to v2.75.20 (#201)

- Update rust crate rustls to v0.23.39 (#198)

- Update taiki-e/install-action action to v2.75.21 (#202)

- Update rust crate rustls-pki-types to v1.14.1 (#203)

- Update taiki-e/install-action action to v2.75.22 (#204)

- Update taiki-e/install-action action to v2.75.23 (#206)

- Update rust crate clap_complete to v4.6.3 (#205)

- Update taiki-e/install-action action to v2.75.24 (#207)

- Update taiki-e/install-action action to v2.75.25 (#209)

- Update rust crate rustls to v0.23.40 (#208)

- Update taiki-e/install-action action to v2.75.26 (#210)

- Update taiki-e/install-action action to v2.75.27 (#211)

- Update taiki-e/install-action action to v2.75.28 (#212)

- Update taiki-e/install-action action to v2.75.29 (#213)

- Update taiki-e/install-action action to v2.75.30 (#214)

- Update taiki-e/install-action action version in auto-merge workflow

- Update rust crate utoipa to v5.5.0 (#216)

- Update taiki-e/install-action action version to v2.77.0 in auto-merge workflow

- Update taiki-e/install-action action to v2.77.0 (#215)

- Update taiki-e/install-action action to v2.77.1 (#217)

- Update taiki-e/install-action action to v2.77.2 (#218)

- Update actions-rust-lang/setup-rust-toolchain action to v1.16.1 (#219)

- Update taiki-e/install-action action to v2.77.3 (#220)

- Update rust crate clap_complete to v4.6.4 (#221)

- Update taiki-e/install-action action to v2.77.4 (#222)

- Update taiki-e/install-action action to v2.77.5 (#223)

- Update taiki-e/install-action action to v2.77.6 (#225)

- Update rust crate clap_complete to v4.6.5 (#224)

- Update taiki-e/install-action action to v2.77.7 (#226)

- Update rust crate config to v0.15.23 (#228)

- Update taiki-e/install-action action version in auto-merge workflow

- Update taiki-e/install-action action to v2.78.1 (#227)

- Update taiki-e/install-action action to v2.78.2 (#229)

- Update rust crate handlebars to v6.4.1 (#230)

- Update taiki-e/install-action action to v2.79.0 (#231)

- Update taiki-e/install-action action to v2.79.1 (#232)

- Update codecov/codecov-action action to v6.0.1 (#233)

- Update taiki-e/install-action action to v2.79.2 (#234)

- Update taiki-e/install-action action to v2.79.3 (#235)

- Update rust crate serde_json to v1.0.150 (#236)

- Update taiki-e/install-action action to v2.79.7 (#237)

- Update rust crate log to v0.4.30 (#238)

- Update taiki-e/install-action action to v2.79.8 (#239)

- Update taiki-e/install-action action to v2.79.9 (#240)

- Update taiki-e/install-action action to v2.79.10 (#241)

- Update taiki-e/install-action action to v2.79.11 (#242)

- Update taiki-e/install-action action to v2.79.12 (#243)

- Update taiki-e/install-action action to v2.79.13 (#244)

- Update taiki-e/install-action action to v2.79.14 (#245)

- Update taiki-e/install-action action to v2.79.15 (#246)

- Update taiki-e/install-action action to v2.80.0 (#247)

- Update rust crate log to v0.4.31 (#249)

- Update taiki-e/install-action action to v2.81.3 (#248)

- Update taiki-e/install-action action to v2.81.4 (#251)

- Update rust crate log to v0.4.32 (#250)

- Update taiki-e/install-action action to v2.81.6 (#252)

- Update taiki-e/install-action action to v2.81.7 (#253)

- Update codecov/codecov-action action to v7 (#255)

- Update taiki-e/install-action action to v2.81.8 (#256)

- Update taiki-e/install-action action to v2.81.9 (#257)

- Update taiki-e/install-action action to v2.81.10 (#258)

- Update rust crate insta to v1.48.0 (#259)

- Update taiki-e/install-action action to v2.81.11 (#260)

- Update rust crate config to v0.15.24 (#261)

- Update actions/checkout action to v7 (#263)

- Update taiki-e/install-action action to v2.82.0 (#262)

- Update taiki-e/install-action action to v2.82.1 (#264)

- Update rust crate log to v0.4.33 (#265)

- Update taiki-e/install-action action to v2.82.2 (#266)

- Update rust crate actix-web to v4.14.0 (#267)

- Update rust crate rustls to v0.23.41 (#268)

- Update taiki-e/install-action action to v2.82.3 (#270)

- Update rust crate handlebars to v6.4.2 (#269)

- Update taiki-e/install-action action to v2.82.4 (#272)

- Update actions-rust-lang/setup-rust-toolchain action to v1.17.0 (#273)

- Update rust crate env_logger to v0.11.11 (#271)

- Update taiki-e/install-action action to v2.82.5 (#275)

- Update rust crate config to v0.15.25 (#274)

- Update taiki-e/install-action action to v2.82.6 (#276)

- Update taiki-e/install-action action to v2.82.7 (#279)

- Update rust crate clap_complete to v4.6.6 (#278)

- Update rust crate rustls-pki-types to v1.15.0 (#277)

- Update rust crate clap_complete to v4.6.7 (#280)

- Update taiki-e/install-action action to v2.82.8 (#283)

- Update taiki-e/install-action action to v2.82.9 (#285)

- Update taiki-e/install-action action to v2.82.10 (#287)

- Update taiki-e/install-action action to v2.82.11 (#288)

- Update taiki-e/install-action action to v2.83.0 (#289)

- Update taiki-e/install-action action to v2.83.1 (#290)

- Update taiki-e/install-action action to v2.83.2 (#292)

- Update rust crate handlebars to v6.4.3 (#291)

- Update rust crate rustls to v0.23.42 (#293)

- Update rust crate clap to v4.6.2 (#294)

- Update taiki-e/install-action action to v2.83.3 (#295)

- Update taiki-e/install-action action to v2.83.4 (#297)

- Update rust crate serde to v1.0.229 (#298)

- Update rust crate thiserror to v2.0.19 (#299)

- Update rust crate serde_json to v1.0.151 (#300)

- Update taiki-e/install-action action to v2.84.0 (#302)

- Update rust crate clap to v4.6.4 (#301)

- Update taiki-e/install-action action to v2.84.1 (#303)

- Update rust crate rustls-pki-types to v1.15.1 (#304)

- Update taiki-e/install-action action to v2.85.0 (#305)

- Update rust crate clap_complete_nushell to v4.6.1 (#296)

- Update dependency github-markdown-css to v5.9.0 (#282)

- Update dependency github-markdown-css to v5.9.0

- Update taiki-e/install-action action to v2.85.1 (#306)

- Update taiki-e/install-action action to v2.85.2 (#307)

- Update rust crate clap_complete to v4.6.8 (#308)

- Update taiki-e/install-action action to v2.85.3 (#309)

- Update taiki-e/install-action action to v2.85.4 (#311)

- Update rust crate rustls to v0.23.43 (#310)

- Update taiki-e/install-action action to v2.85.5 (#312)

- Update rust crate clap to v4.6.5 (#313)

- Update taiki-e/install-action action to v2.85.6 (#314)

- Update taiki-e/install-action action to v2.85.7 (#315)

- Update taiki-e/install-action action to v2.85.8 (#316)

- Update rust crate carapace_spec_clap to v1.2.2 (#317)

- Update rust crate clap_complete to v4.6.9 (#318)

- Update taiki-e/install-action action to v2.85.9 (#319)

- Update rust crate clap to v4.6.6 (#320)

- Update taiki-e/install-action action to v2.85.10 (#321)

- Update rust crate ureq to v3.4.0 (#323)

- Update rust crate thiserror to v2.0.20 (#322)

- Update taiki-e/install-action action to v2.85.11 (#325)

- Update rust crate actix-web to v4.14.1 (#324)

- Update rust crate clap_complete_nushell to v4.6.2 (#326)

- Update rust crate handlebars to v6.4.4 (#327)

- Update taiki-e/install-action action to v2.85.12 (#328)

- Update taiki-e/install-action action to v2.85.13 (#329)

- Update rust crate carapace_spec_clap to v1.2.3 (#330)

- Update taiki-e/install-action action to v2.86.1 (#331)

- Update taiki-e/install-action action to v2.86.2 (#333)

- Update taiki-e/install-action action to v2.86.3 (#334)

- Update taiki-e/install-action action to v2.86.5 (#336)

- Update rust crate log to v0.4.34 (#337)

- Update rust crate actix-web to v4.15.0 (#338)

- Update actions/checkout action to v7 (#341)

- Update rust crate ureq to v3.4.1 (#348)

- Update taiki-e/install-action action to v2.87.7 (#339)

- Update rust crate rustls to v0.23.44 (#350)

- Update actions-rust-lang/setup-rust-toolchain action to v2 (#352)

- Update taiki-e/install-action action to v2.87.10 (#351)

- Update rust crate markdown-ppp to v2.12.0 (#349)

- Update rust crate ureq to v3.4.2 (#354)

- Update rust crate clap to v4.6.7 (#355)

- Update rust crate rustls to v0.23.45 (#357)

- Update codecov/codecov-action action to v7.1.0 (#358)

- Update taiki-e/install-action action to v2.87.13 (#353)

- Update rust crate actix-web-httpauth to v0.8.3 (#359)

- Update codecov/codecov-action action to v7.1.1 (#360)

- Update rust crate config to v0.15.26 (#363)

- Update rust crate thiserror to v2.0.21 (#365)

- Update taiki-e/install-action action to v2.87.21 (#362)

- Update taiki-e/install-action action to v2.87.22 (#368)

- Update rust crate insta to v1.49.0 (#369)

- Update rust crate constant_time_eq to v0.6.1 (#367)

- Update taiki-e/install-action action to v2.87.26 (#370)

- Update rust crate config to v0.15.27 (#366)

- Update rust crate serde_json to v1.0.154 (#372)

- Update rust crate actix-web to v4.16.0 (#373)

- Update rust crate rustls to v0.23.46 (#374)

- Update rust crate actix-web to v4.17.0 (#380)

- Add regex crate

- Update rust crate actix-files to v0.7.1 (#381)

- Update rust crate actix-files to v0.7.2 (#382)

- Update rust crate ureq to v3.5.0 (#384)

- Update rust crate actix-web to v4.18.1 (#383)

- Update taiki-e/install-action action to v2.87.32 (#371)

- Update taiki-e/install-action action to v2.88.1 (#388)

- Update rust crate actix-files to v0.7.3 (#390)

- Update actions-rust-lang/setup-rust-toolchain action to v2.0.1 (#392)

- Update rust crate log to v0.4.35 (#389)

- Update rust crate ureq to v3.5.1 (#393)

- Update rust crate actix-files to v0.7.4 (#399)

- Update rust crate actix-web to v4.18.2 (#400)

- Update rust-lang/crates-io-auth-action action to v1.0.6 (#404)

- Update rust crate actix-web to v4.19.0 (#406)

- Update rust crate rustls-pki-types to v1.16.0 (#407)

- Update rust crate ureq to v3.5.2 (#409)

- Update rust crate clap to v4.6.8 (#410)

- Update rust crate actix-files to v0.7.5 (#411)

- Update rust crate regex to v1.13.2 (#413)

- Update rust crate nest_struct to v0.5.6 (#412)

- Update actix-http to 3.22.0

- Update rust crate actix-web to v4.20.0 (#419)

- Update rust crate env_logger to v0.11.12 (#418)

- Update rust crate clap to v4.6.9 (#417)

- Update rust crate clap to v4.6.10 (#420)

- Update rust crate constant_time_eq to v0.6.2 (#421)

- Update rust crate rustls to v0.23.47 (#425)

- Update rust crate rustls to v0.23.48 (#426)

- Update rust crate actix-files to v0.7.6 (#427)

- Update rust crate actix-web to v4.21.0 (#428)

- Update rust crate ureq to v3.6.0 (#430)

- Update rust crate serde_json to v1.0.156 (#431)

- Update rust crate serde_json to v1.0.157 (#432)

- Replace simple_test_case with rstest

- Update rust crate actix-web to v4.22.0 (#433)

- Update rust crate serde to v1.0.230 (#434)

- Update rust crate env_logger to v0.11.13 (#435)

- Update rust crate actix-files to v0.7.7 (#436)

- Update rust crate actix-files to v0.7.8 (#437)

- Update rust crate actix-web to v4.23.0 (#438)

- Update rust crate actix-web to v4.23.1 (#439)

- Update actions-rust-lang/setup-rust-toolchain action to v2.0.2 (#440)

- Update rust crate actix-web to v4.24.0 (#441)

- Update rust crate actix-web to v4.24.2 (#443)

- Update rust crate actix-files to v0.7.10 (#442)

- Update rust crate rustls to v0.23.49 (#444)

- Update rust crate thiserror to v2.0.22 (#446)

- Update codecov/codecov-action action to v7.2.0 (#448)

- Update rust crate actix-web to v4.25.0 (#450)

- Update rust crate actix-files to v0.7.11 (#449)

- Update rust crate actix-web to v4.25.1 (#452)

- Update rust crate actix-web to v4.25.2

</details>

### Other

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'main' into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'main' into dev

- Merge remote-tracking branch 'origin/main' into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'main' into dev

- Merge 99ea4ae365336609953ff4050efe6770bd9b83b3 into 31027406cfd883340e6bd4186ab3cd0b0d0b28a3

- Merge 7777d902ba8fa5b1e13687d1e7c0494c4a8f8038 into 31027406cfd883340e6bd4186ab3cd0b0d0b28a3

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Fuck changelog

- Merge branch 'main' into dev

- Merge 44955971b4cdebbecd948c25a1e168247d56b0f4 into cc57db7c9cc29bcf7daaf7a0d3137401f29a2279

- Merge branch 'main' into dev

- Merge 0b82cd511721d47083aa49a51e208ab193aec2f6 into 6ae4e9dc819250f0af0bcc7950259f4f2da6977d

- Merge d0a595c21d70726544a479129f9bd77f0adbfbf4 into 6ae4e9dc819250f0af0bcc7950259f4f2da6977d

- Merge a5437fc4a58baecf3f136d1a4c1392d04bbcb072 into 6ae4e9dc819250f0af0bcc7950259f4f2da6977d

- Merge 71b43ce44d357985196d50a3b4eee66fa125830a into 6ae4e9dc819250f0af0bcc7950259f4f2da6977d

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Harden changelog workflow against shell injection in ref handling (#361)<br><br>* Initial plan<br><br>* Fix CodeQL shell injection risk in changelog workflow<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com><br><br>---------<br><br>Co-authored-by: copilot-swe-agent\[bot] <198982749+Copilot@users.noreply.github.com><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'main' into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'main' into dev

- Merge branch 'main' into dev

- Merge 22616a7ae4228f32d5449286ea40367b92eb4606 into 1934a1e5636fb2d71adc77b50352a8c586b8bad4

- Merge 722d2b461f9dc1bb6535d851cc625933ef9bee8e into 1934a1e5636fb2d71adc77b50352a8c586b8bad4

- Merge branch 'main' into dev

- Merge d1ca4476d1365edfa2238673e3ff7bca1b098a65 into 94020b381a44faff564e3af3645511285ee037a7

- Merge branch 'main' into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Revert "refactor(templating): improve context value parsing"<br><br>This reverts commit 95e712bb98b069df4cee8525d4f00a39eb826ce5.

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge 2364020e036ebf18c9975c2d0d75c710e0c939bb into 757b0f111b82dc02f3adb36acae4e5b87184a105


### Refactor

- *tests*: Update insta snapshots for md2html tests and remove obsolete files

- *tests*: Reorganize test configuration and improve markdown parsing tests

- *config*: Simplify global config initialization and remove redundant public path canonicalization

- *tests*: Improve test setup and utilize build-fs-tree for test files

- *main*: Use crate to handle timing-safe string comparison

- *release*: Remove automatic squash merge behavior

- *ci*: Change changelog generation to PR merge triggers

- *default config*: Fmt

- *dep*: Remove unused dep

- *cli*: Replace clap_complete with clap_completion_flag

- Move version info to a dedicated module

- Move module

- *config*: Simplify XDG path resolution

- *emojis_init*: Update return type to AppResult

- *emojis_init*: Use trace logs for emoji identification

- *error*: Make NetIo mapping conditional on github_emojis

- *emojis*: Improve logging and path handling in emojis_init

- *parser*: Add clippy hints and cfg attributes

- *version*: Update display format and build metadata

- *version*: Replace Into with From for String conversion

- *emojis_init*: Change emojis json logging to trace

- *server*: Move server info log after binding

- *request*: Reorganize actix_web imports

- *request*: Improve markdown rendering and TOC logic

- *test*: Use header constants in test requests

- *emojis*: Use char::from_u32 instead of std::char::from_u32

- *templating*: Improve context value parsing

- *test*: Use rstest

- Update imports and doc comments

- *build.rs*: Remove redundant comments


### Performance

- *api*: Wrap HttpResponse in Box for canonical path


### Styling

- *config*: Clarify cli config file layer comment


### Testing

- *toc*: Add tests for TOC generation with files and empty directory

- *support*: Use GITHUB_TOKEN for emoji initialization

- *emojis*: Add emoji rendering tests

- *request*: Add test_accept_html

- *api*: Unwrap build_fs_tree results


### Miscellaneous Tasks

- *workflow*: Add permissions section to cargo-push workflow

- *justfile*: Update dependencies and fix argument patterns

- *workflow*: Update cargo-binstall tools in test workflow

- *env*: Add sample environment file with GitHub token example

- *justfile*: Remove redundant dependency installation steps and improve release confirmation message

- *doc*: Delete Copilot instructions and VSCode tasks configuration

- *tests*: Remove integration and main test modules, update test setup functions

- *parser*: Remove debug trace logging for AST in md2html function

- *request*: Replace debug logging with trace for TOC generation

- *tests*: Update markdown test cases for better readability and add TOC test

- *workflow*: Remove unused httpyac test job and associated files

- *dist*: Use dist 0.32.0

- *push*: Add trusted publishing

- *docker*: Add ci to push docker image to ghcr.io

- Remove unuse dir

- Schedule changelog generation for Saturday

- Update changelog commit configuration

- Pin ref to commit hash

- Change auto-merge PR schedule and triggers

- *config*: Comment out rust-lld linker

- *ci*: Reformat test workflow yaml

- *config*: Update rust-version to 1.88.0

- *pre-commit*: Change fmt hook language to system

- *cargo-dist*: Upgrade to version 0.34.0

- *changelog*: Add workflow_call and update push branches

- Pin GitHub Action versions

- *build*: Update rust-version to 1.89

- *test*: Reformat workflow indentation and add pull_request

- *changelog*: Comment out pull_request_target trigger

- *pre-commit*: Add local test hook

- *changelog*: Add newline at end of file


## \[4.1.7\] - 2026-04-05

### Features

- *tests*: Add nextest support for running tests

- *release*: Add automated version bump script in justfile


### Other

- Merge pull request #168 from Paul-16098/dev<br><br>chore(release): bump version to 4.1.7


### Miscellaneous Tasks

- *bump*: Remove automated version bump script

- *workflow*: Remove permissions for contents in cargo-push job


## \[4.1.6\] - 2026-04-05

### Features

- *config*: Enhance configuration caching and XDG path initialization

- *docs*: 更新架構與資料流文檔，增強配置流程與初始化序列說明

- *tests*: 添加 Codecov 结果上传步骤并更新 nextest 配置

- *workflows*: Add cargo-push workflow and integrate with release process

- *workflow*: Add auto-merge PR workflow with checks and conditions

- *workflow*: Add scheduled trigger for auto-merge PR workflow

- *tests*: Migrate from cargo-make to just for test and coverage tasks


### Bug Fixes

- *changelog*: Escape brackets in contributor username

- *request*: Simplify URL handling in main_req function

- *request*: Handle root path correctly and improve error logging

- *tests*: Add debug logging for coverage and test tasks

- *workflow*: Update toml-action version to specific commit

- *request*: Improve error logging for path resolution failures

- *request*: Improve error logging for path resolution failures

- *request*: Improve error handling for path traversal attacks

- Delete lcov.info

- *security*: Enhance path traversal protection and update test assertions

- *tests*: 修复 nextest 命令中的参数格式，确保正确使用 --profile

- *tests*: 更新 Codecov 测试结果上传步骤，修复文件参数和报告类型

- *tests*: 更新 Codecov 上传的测试结果文件路径至 ./target/nextest/ci/junit.xml

- *deps*: Update rust crate wax to 0.7.0 (#94)

- *server*: Improve logging and handle TLS configuration errors

- *workflow*: Add conditional check before committing changelog updates

- Fix for code scanning alert no. 36: Workflow does not contain permissions

- *workflow*: Allow skipped checks in auto-merge condition

- *workflow*: Simplify check verification logic for PR merges

- *workflow*: Update PR filter pattern for renovate\[bot] to match specific version

- *changelog*: Escape brackets in commit messages for proper rendering

- *cli*: Update public path argument parsing to remove redundant flag

- *request*: Percent-decode request path to handle encoded filesystem names

### <details><summary>Deps</summary>


- Update taiki-e/install-action action to v2.67.13 (#87)

- Update rust crate thiserror to v2.0.18 (#89)

- Update rust crate rustls-pki-types to v1.14.0 (#88)

- Update taiki-e/install-action action to v2.67.14 (#91)

- Update taiki-e/install-action action to v2.67.19 (#93)

- Bump bytes in the cargo group across 1 directory (#95)

- Update rust crate clap to v4.5.56 (#92)

- Update rust crate actix-files to v0.6.10 \[security] (#99)

- Update taiki-e/install-action action to v2.67.20 (#96)

- Update rust crate clap to v4.5.57 (#97)

- Update rust crate time to v0.3.47 \[security] (#100)

- Update rust crate ureq to v3.2.0 (#101)

- Update taiki-e/install-action action to v2.67.22 (#102)

- Update taiki-e/install-action action to v2.67.26 (#103)

- Update rust crate tempfile to v3.25.0 (#105)

- Update rust crate clap to v4.5.58 (#106)

- Update rust crate env_logger to v0.11.9 (#107)

- Update rust crate clap to v4.5.59 (#108)

- Update taiki-e/install-action action to v2.68.0 (#104)

- Update rust crate actix-web to v4.13.0 (#110)

- Update taiki-e/install-action action to v2.68.6 (#109)

- Update rust crate clap to v4.5.60 (#111)

- Update rust crate tempfile to v3.26.0 (#113)

- Update rust crate rustls to v0.23.37 (#114)

- Update taiki-e/install-action action to v2.68.12 (#112)

- Update taiki-e/install-action action to v2.68.13 (#115)

- Update taiki-e/install-action action to v2.68.14 (#116)

- Update taiki-e/install-action action to v2.68.15 (#117)

- Update actions-rust-lang/setup-rust-toolchain action to v1.15.3 (#118)

- Update taiki-e/install-action action to v2.68.16 (#119)

- Update actions/github-script action to v8 (#120)

- Update taiki-e/install-action action to v2.68.17 (#121)

- Update taiki-e/install-action action to v2.68.18 (#122)

- Update taiki-e/install-action action to v2.68.19 (#123)

- Update taiki-e/install-action action to v2.68.20 (#125)

- Update taiki-e/install-action action to v2.68.21 (#126)

- Update taiki-e/install-action action to v2.68.22 (#127)

- Update taiki-e/install-action action to v2.68.23 (#128)

- Update taiki-e/install-action action to v2.68.25 (#129)

- Update taiki-e/install-action action to v2.68.26 (#130)

- Update rust crate tempfile to v3.27.0 (#131)

- Update taiki-e/install-action action to v2.68.27 (#133)

- Update rust crate clap to v4.6.0 (#134)

- Update rust crate config to v0.15.21 (#132)

- Update taiki-e/install-action action to v2.68.28 (#135)

- Update taiki-e/install-action action to v2.68.29 (#136)

- Update actions-rust-lang/setup-rust-toolchain action to v1.15.4 (#137)

- Update taiki-e/install-action action to v2.68.31 (#138)

- Update taiki-e/install-action action to v2.68.32 (#139)

- Update taiki-e/install-action action to v2.68.33 (#140)

- Update taiki-e/install-action action to v2.68.34 (#141)

- Update taiki-e/install-action action to v2.68.35 (#142)

- Bump rustls-webpki in the cargo group across 1 directory (#144)

- Update codecov/codecov-action action to v5.5.3 (#145)

- Update taiki-e/install-action action to v2.68.36 (#146)

- Update rust crate config to v0.15.22 (#143)

- Update taiki-e/install-action action to v2.69.2 (#147)

- Update taiki-e/install-action action to v2.69.3 (#148)

- Update taiki-e/install-action action to v2.69.4 (#149)

- Update taiki-e/install-action action to v2.69.5 (#150)

- Update rust crate ureq to v3.2.1 (#151)

- Update taiki-e/install-action action to v2.69.6 (#153)

- Update rust crate ureq to v3.3.0 (#152)

- Update taiki-e/install-action action to v2.69.7 (#154)

- Update rust crate env_logger to v0.11.10 (#155)

- Update taiki-e/install-action action to v2.69.8 (#156)

- Update taiki-e/install-action action to v2.69.9 (#157)

- Update taiki-e/install-action action to v2.69.10 (#158)

- Update taiki-e/install-action action to v2.69.11 (#161)

- Update codecov/codecov-action action to v6 (#160)

- Update taiki-e/install-action action to v2.69.12 (#162)

- Update taiki-e/install-action action to v2.69.13 (#163)

- Update taiki-e/install-action action to v2.69.14 (#164)

- Update rust crate markdown-ppp to v2.9.2 (#166)

- Update taiki-e/install-action action to v2.71.1 (#165)

</details>

### Other

- Merge pull request #86 from Paul-16098/renovate/taiki-e-install-action-2.x<br><br>chore(deps): update taiki-e/install-action action to v2.66.4

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branches 'dev' and 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge pull request #167 from Paul-16098/dev<br><br>chore(release): bump version to 4.1.6


### Refactor

- *tests*: Consolidate test setup into reusable support module


### Documentation

- *copilot-instructions*: Update project overview and architecture details


### Styling

- Use tab


### Testing

- *security*: Add debug output for path traversal test response

- *security*: Add response body output for path traversal test

- *security*: Add response body output for path traversal test


### Miscellaneous Tasks

- *gitignore*: Exclude Cargo.lock from being ignored

- *workflows*: Remove branch filters from push event in test workflow

- *workflows*: Remove scheduled trigger from Docker publish workflow

- *docs*: Remove outdated documentation files including developer guide, IP filter implementation summary, key functions, performance cache, request flow, and XDG config example

- *docker*: Remove Docker-related files including Dockerfile, .dockerignore, and docker-compose.yml

- *workflows*: Update changelog generation and back-merge process

- *workflows*: Remove Docker publish workflow and update test conditions

- *workflows*: Update push command in changelog generation workflow

- Update changelog

- *changelog*: Update changelog template for better formatting and links

- Update changelog

- *changelog*: Update header formatting and bullet style for contributors

- Update changelog

- Update changelog

- *gitattributes*: Add merge strategy for CHANGELOG.md

- Update changelog

- Update changelog

- *changelog*: Update commit message format for changelog updates

- *workflow*: Add branches to trigger changelog generation

- *Makefile*: Add --locked flag to cargo install command

- *changelog*: Skip changelog updates for specific commit message

- *changelog*: Add GITHUB_TOKEN environment variable for changelog generation

- *workflow*: Update trigger to only activate on version tag pushes

- *workflow*: Add cron schedule for changelog generation

- *workflow*: Remove comment from cron schedule

- *request*: Remove unused import for process exit

- *rust*: Simplify caching by enabling all crates caching

- *renovate*: 添加 minimumReleaseAge 配置

- *changelog*: Enhance changelog formatting for dependency groups

- *api*: Update swagger-ui dependencies to version 5.31.0

- *vscode*: Update extensions and settings for improved development experience

- *tests*: Comment out clippy lint allows in test module

- *ci*: Update cargo-dist version to 0.31.0

- *workflows*: Remove deprecated Docker publish workflow

- *pre-commit*: Add configuration for Rust formatting hook

- *workflow*: Remove unused docker-test job from test.yml

- Update PR title pattern for renovate\[bot] to v2.69

- *dist*: Reorder target platforms in configuration

- *workflow*: Update tool configuration for cargo-binstall in test.yml

- *tests*: Allow clippy warnings for unwrap and expect in test module


## \[4.1.5\] - 2026-01-14

### Features

- *tests*: Reorganize Makefile tasks for better coverage reporting and add lcov output

- *vscode*: Add extensions.json for recommended VSCode extensions

- *tests*: Add coverage report generation and commit step

- *tests*: Add git push step for coverage report submission

- *vscode*: Update settings to exclude lcov.info file

- *workflows*: Update actions versions and add caching for cargo dependencies

- *config*: Add no_xdg parameter to new_layered and init_global methods

- *tests*: Update config in integration tests to specify template path

- *tests*: Add --no-fail-fast option to nextest command

- *coverage*: Update test workflow to run coverage and upload reports to Codecov

- *tests*: Enhance test coverage and refactor test cases for CLI and configuration

- *tests*: Enhance test configuration initialization for consistency and security


### Bug Fixes

- *tests*: Clean up XDG config files in test environment to prevent CI interference

- *integration*: Remove unnecessary blank line in with_cwd_lock function

- *integration*: Add error handling for writing emojis.json in with_cwd_lock function

- *tests*: Remove unnecessary blank lines and add git configuration for coverage commits

- *request*: Deny access to .gitignore and return 404

- *request*: Deny access to sensitive files including .gitignore, cofg.yaml, and Cargo.toml

- *request*: Deny access to restricted files and improve test assertions

- *request*: Improve logging for access to restricted files

- *cov*: Remove unnecessary '--open' flag from HTML report command

### <details><summary>Deps</summary>


- Update taiki-e/install-action action to v2.66.2 (#82)

- Update docker/metadata-action action to v5.10.0 (#78)

- Update actions/cache action to v5 (#80)

- Update docker/build-push-action action to v6.18.0 (#76)

- Update sigstore/cosign-installer action to v4 (#81)

- Update docker/login-action action to v3.6.0 (#77)

- Update taiki-e/install-action action to v2.66.3 (#84)

</details>

### Other

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Initial plan

- Create comprehensive test infrastructure for my-http-server<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Fix remaining test failures and ensure all tests pass<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Fix integration test hangs by initializing config before service creation<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Fix test race condition by using Once for global initialization<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Merge branch 'dev' into copilot/add-test-coverage

- Merge pull request #83 from Paul-16098/copilot/add-test-coverage<br><br>Add comprehensive test infrastructure (61 tests across 4 modules)

- Merge pull request #85 from Paul-16098/dev<br><br>chore(release): bump version to 4.1.5


### Refactor

- *makefile*: Rename tasks for coverage and update task definitions

- *test*: Remove all test files for parser, request, security, templating, and test module


### Testing

- *main*: Add comprehensive tests for versioning, security, and request handling

- *integration, parser, request, security*: Improve test coverage and stability with sequential request handling and enhanced config initialization

- *md2html*: Update assertion to check full HTML output for basic markdown


### Miscellaneous Tasks

- *code-changes*: Update code structure for improved readability and maintainability

- *workflows*: Update action versions in Security and test workflows


## \[4.1.4\] - 2026-01-12

### Bug Fixes

- *version*: Update package version to 4.1.2 and format settings.json

- *workflows*: Update changelog workflow references and inputs

- *changelog*: Enhance commit message formatting with contributor info


### Other

- Merge branch 'main' into dev

- Bump version to 4.1.3

- Merge pull request #73 from Paul-16098/dev<br><br>v4.1.2

- Merge branch 'main' of https://github.com/Paul-16098/my-http-server into dev

- *release*: Bump version to 4.1.3

- Merge pull request #74 from Paul-16098/dev<br><br>chore(release): bump version to 4.1.4

- Update .github/workflows/release-tag-and-backmerge.yml<br><br>Co-authored-by: Copilot <175728472+Copilot@users.noreply.github.com>

- Merge pull request #75 from Paul-16098/dev<br><br>v4.1.4


## \[4.1.2\] - 2026-01-12

### Features

- *changelog*: Add configuration for generating changelog and CI workflow


### Bug Fixes

- *renovate*: Correct ignorePaths formatting in renovate.json

- *renovate*: Update ignorePaths formatting in renovate.json

- *changelog*: Remove unnecessary verbosity from changelog generation args

- *changelog*: Simplify first contribution message in changelog template

- *changelog*: Update changelog generation to use OUTPUT environment variable

- *changelog*: Update changelog generation to use git-cliff directly

### <details><summary>Deps</summary>


- Update taiki-e/install-action action to v2.66.1 (#72)

</details>

### Other

- Merge pull request #66 from Paul-16098/renovate/taiki-e-install-action-2.x<br><br>chore(deps): update taiki-e/install-action action to v2.66.0

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev


### Refactor

- *api*: Reorganize API documentation and Swagger UI files


### Styling

- *html-t.hbs*: Format HTML structure for improved readability


### Miscellaneous Tasks

- *workflow*: Remove obsolete Build&release workflow file


## \[4.1.1\] - 2026-01-10

### Features

- Feat(workflow): add GitHub Attestations and cargo-auditable support; update permissions in release.yml<br>fix(package): enable license sidecar in Wix installer and update description in Cargo.toml<br>chore(dist): enable GitHub Attestations and cargo-auditable in dist-workspace.toml

- *workflow*: Add rust-cache action and update pr-run-mode in dist workspace


### Bug Fixes

- *version*: Update my-http-server version to 4.1.1

- *description*: Update description in Cargo.toml and main.wxs for clarity


### Other

- Merge remote-tracking branch 'origin/main' into dev

- Merge pull request #67 from Paul-16098:dev<br><br>Add GitHub Attestations and update my-http-server version


### Miscellaneous Tasks

- Try use cargo-dist


## \[4.1.0\] - 2026-01-09

### Features

- Feat(api): add file retrieval endpoint with validation and IP filtering<br>chore(config): update IP filtering configuration structure<br>fix(swagger): update Swagger UI dependencies to latest version

- *api*: Enhance file metadata and directory listing endpoints with security and performance notes

- *api*: Add PathType enum and refactor ExistsResponse handling

- *workflow*: Enable manual trigger for security audit workflow

- *error*: Add CliError variant to AppError for better CLI error handling

- *api*: Refactor configuration and build server to support optional API feature

- *tests*: Update test job to use cargo-all-features for comprehensive testing

- *tests*: Replace cargo binstall with install-action for cargo-all-features

- *workflow*: Add workflow_run trigger for release-tag-and-backmerge

- Update version to 4.1.0 and enhance API documentation

- *build*: Add function to download GitHub emojis if not present

- Comment out emojis.json copy and add conditional compilation for emoji download

- Update CI workflow to use cargo-make for testing and add Makefile for task management

- Add install-dep task to Makefile for cargo-all-features installation

- *cli*: Enhance CLI argument parsing with layered configuration and precedence

- *config*: Add XDG config directory support and update configuration precedence

- *config*: Add support for custom 404 error page and HTML template paths with XDG configuration


### Bug Fixes

- *config*: Replace logging error with println in config loading

- *build*: Simplify error handling for GitHub emojis download

- *license*: Update copyright year from 2025 to 2026

- *meta*: Update stylesheet link to use CDN for consistency and reliability

- *request*: Improve Markdown rendering logic and enhance error handling

- *workflow*: Uncomment conditional for test-with-httpyac job

- *workflow*: Update Docker Buildx action to version 3

### <details><summary>Deps</summary>


- Update rust crate actix-files to v0.6.9 (#48)

- Update taiki-e/install-action action to v2.62.59 (#47)

- Update rust toolchain setup action to v1.15.2

- Update rust crate rustls-pki-types to v1.13.1 (#50)

- Update taiki-e/install-action action to v2.62.63 (#51)

- Update rust crate log to v0.4.29 (#52)

- Update rust crate markdown-ppp to v2.8.0 (#53)

- Update taiki-e/install-action action to v2.62.66 (#54)

- Update rust crate markdown-ppp to v2.8.1 (#55)

- Update taiki-e/install-action action to v2.63.1

- Update rust crate rustls to v0.23.36

- Update rust crate clap to v4.5.54 (#62)

- Update rust crate rustls-pki-types to v1.13.2 (#58)

- Update rust crate serde_json to v1.0.149 (#59)

- Update rust crate tempfile to v3.24.0 (#60)

- Update taiki-e/install-action action to v2.65.15 (#57)

- Update rust crate handlebars to v6.4.0 (#61)

</details>

### Other

- Checkpoint from VS Code for coding agent session

- Add file-related API endpoints<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Refactor validation functions and improve data structures<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Remove temporary test file

- Fix minor formatting issues<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Merge pull request #43 from Paul-16098/copilot/parliamentary-pig<br><br>Add file operations API endpoints (info, list, exists)

- Merge pull request #45 from Paul-16098/renovate/taiki-e-install-action-2.x<br><br>chore(deps): update taiki-e/install-action action to v2.62.57

- Merge pull request #46 from Paul-16098:refactor(github-emojis)<br><br>refactor: update dependencies and improve emoji handling logic

- Merge pull request #49 from Paul-16098/renovate/actix-web-4.x-lockfile<br><br>chore(deps): update rust crate actix-web to v4.12.1

- Merge pull request #56 from Paul-16098:renovate/taiki-e-install-action-2.x<br><br>chore(deps): update taiki-e/install-action action to v2.63.1

- Merge pull request #63 from Paul-16098/renovate/rustls-0.x-lockfile<br><br>chore(deps): update rust crate rustls to v0.23.36

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Pin docker/setup-buildx-action to commit hash (#65)<br><br>* Initial plan<br><br>* fix(workflow): pin docker/setup-buildx-action to commit hash for security<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com><br><br>---------<br><br>Co-authored-by: copilot-swe-agent\[bot] <198982749+Copilot@users.noreply.github.com><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Merge pull request #64 from Paul-16098/release-5.0.0<br><br>release-5.0.0


### Refactor

- *build*: Extract warning logging to a separate function for better readability

- Update dependencies and improve emoji handling logic

- Enhance GitHub emoji handling with token authorization and update .env configuration

- Update documentation and configuration for improved clarity and structure

- Update GitHub token handling in emojis initialization

- 增强配置和错误处理，添加 Clippy lint 规则，改进 API 错误响应

- 移除不必要的配置常量，简化集成测试中的 Cofg 实例化

- 重构工作流，移除不必要的测试步骤并调整作业名称

- 修改工作流名称为 test


### Documentation

- 更新文档


### Miscellaneous Tasks

- *docs*: 更新文档以反映最新的 AI 编码代理指引和配置映射

- 删除旧的 CI/CD 工作流文件，整合构建与测试流程

- 更新 AI 编码代理指南，调整请求流和配置选项，添加 TLS 支持说明

- *ci*: Update test workflow to use dynamic port and remove unnecessary comments


## \[4.0.0\] - 2025-11-21

### Features

- Implement HTML and TOC caching with LRU strategy for improved performance

- Add emojis.json to Dockerfile for enhanced functionality

- 更新 copilot 指南以增強架構與路由邏輯的描述；修正 Markdown 渲染函數以返回結果狀態；新增 .gitignore 以排除快取目錄

- 更新 copilot 指南，新增配置示例與安全性建議；修正測試任務描述與內容類型

- 更新 Cargo.toml 和 Cargo.lock，新增 tempfile 依賴；調整 cofg.yaml 格式；重構 config.rs 和 markdown.rs 測試；移除不必要的測試檔案

- 重构多个模块以简化代码，移除冗余逻辑并优化性能

- *parser*: Simplify Markdown rendering and remove HTML caching

- *tests*: Add comprehensive integration, request, security, and templating tests

- *ci*: Add artifact path setting and verification for release process

- *errors*: Implement Responder and ResponseError for AppError with status mapping

- *tests*: Add with_cwd_lock helper to prevent CWD race conditions in integration tests

- *cli*: Add root_dir argument for execution context and update config loading logic

- *api*: Integrate Swagger UI and OpenAPI documentation support

- *docker*: Add swagger-ui.html and LICENSE.txt to Docker image


### Bug Fixes

- *deps*: Update rust crate actix-governor to 0.10.0

- Update linker configuration in config.toml to resolve PDB LNK1318 issue

- Disable test-with-httpyac job to allow failed runs

- 移除 httpyac 安裝步驟，並更新測試命令以使用 npx

- 注釋掉測試工作流中的條件判斷以避免失敗

- Fix(errors): improve error response body handling and simplify status code logic<br>fix(tests): update assertion for TOC test to check for non-empty result

- *ci*: Fix Unpinned tag for a non-immutable Action in workflow

### <details><summary>Deps</summary>


- Update rust crate rustls to v0.23.34

- Update rust crate clap to v4.5.50 (#30)

- Update rust crate rustls-pki-types to v1.13.0 (#33)

- Update rust crate clap to v4.5.51 (#34)

- Update rust crate rustls to v0.23.35 (#35)

- Update docker/dockerfile docker tag to v1.20 (#37)

- Update rust crate config to v0.15.19 (#36)

- Update rust crate clap to v4.5.52 (#39)

- Update rust crate actix-web to v4.12.0 (#38)

- Update dependencies in Cargo.lock

- Update actions/checkout action to v6 (#41)

- Update rust crate clap to v4.5.53 (#40)

</details>

### Other

- 新增主分支合併至開發分支的工作流程，處理合併衝突並推送更新

- Merge pull request #28 from Paul-16098/main<br><br>chore: back-merge v3.2.0 into dev

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Merge pull request #29 from Paul-16098/renovate/actix-governor-0.x<br><br>fix(deps): update rust crate actix-governor to 0.10.0

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Potential fix for code scanning alert no. 1: Workflow does not contain permissions<br><br>Co-authored-by: Copilot Autofix powered by AI <62310815+github-advanced-security\[bot]@users.noreply.github.com>

- Implement code changes to enhance functionality and improve performance

- Merge pull request #32 from Paul-16098:renovate/rustls-0.x-lockfile<br><br>chore(deps): update rust crate rustls to v0.23.34

- 👷 ci(test-with-httpyac): add for act

- Enable conditional job execution in cli.yml

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- V4.0.0


### Refactor

- Optimize Dockerfile by adding cargo-chef for improved build efficiency

- Update Dockerfile to use cargo-chef for improved build efficiency and enhance .dockerignore for better context management

- *request,parser,tests,build*: Unify root routing into main_req; add TOC renderer; expose server_error; bump deps


### Documentation

- Add why use ring

- 更新 AI 開發速覽文檔，精簡內容並調整格式


### Styling

- *README,copilot-instructions*: Update


### Testing

- Add body test

- Update assertion for ip_filter_config_structure to use assert! macro

- Update version to v3.2.0 in footer links across HTML files

- *cli*: Add root_dir initialization in argument tests


### Miscellaneous Tasks

- Add build step to Docker workflow for improved CI process

- *release*: Attest build provenance

- Update package version to 4.0.0


## \[3.2.0\] - 2025-10-11

### Other

- Merge pull request #24 from Paul-16098/main<br><br>chore: back-merge v3.1.0 into dev

- 使用 TOML 讀取器替換從 Cargo.toml 提取版本的自定義腳本

- 新增 actix-web-httpauth 依賴並更新 TLS 錯誤處理

- 新增 HTTP 基本認證功能，更新配置結構以支持用戶名和密碼驗證

- 新增常數時間比較函數以增強密碼驗證安全性，並優化用戶名驗證邏輯

- 優化 Option<&str> 的常數時間比較邏輯，簡化 None 情況的處理，提升代碼可讀性

- 修改未授權錯誤訊息，統一用戶名和密碼的提示內容

- Merge pull request #25 from Paul-16098/feat/add-http-base-auth

- Initial plan

- Add IP filter functionality using actix-ip-filter<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Add IP filter documentation and update README<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Add comprehensive IP filter implementation summary<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- 更新 IP 過濾器設定，新增配置範例及文件說明

- Merge pull request #26 from Paul-16098/copilot/add-ip-filter-functionality<br><br>Add IP filter functionality using actix-ip-filter

- 新增 actix-governor 套件，更新配置以支援速率限制功能，並調整 IP 過濾器設定

- V3.2.0

- 修正 TLS 設定邏輯中的導入，合併 PrivatePkcs8KeyDer 至 rustls::pki_types 模組，並簡化錯誤處理邏輯以增強可讀性

- Merge pull request #27 from Paul-16098/release-3.2.0<br><br>v3.2.0


### Documentation

- Consolidate and enhance documentation across multiple files


## \[3.1.0\] - 2025-10-10

### Features

- *templating*: Migrate to Handlebars engine (add html-t.hbs, remove legacy template); refactor templating engine and registration

- *markdown*: Align md->HTML pipeline with new Handlebars-based templating

- *config*: Expose templating options and defaults; wire CLI flags to config


### Bug Fixes

- Add missing DOCTYPE declaration in HTML template and remove debug log in parser

### <details><summary>Deps</summary>


- Update Cargo.toml and lockfile for Handlebars and related changes

</details>

### Other

- Merge pull request #17 from Paul-16098/release-3.0.3

- Initial plan

- Add TLS support with rustls<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Add TLS documentation and .gitignore rules for certificates<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Update Docker and README with TLS/HTTPS usage examples<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Fix cross-compilation by switching to ring crypto backend<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Refactor TLS configuration loading and update tests for clarity

- *docker*: Update image build to align with new templating defaults

- Merge pull request #22 from Paul-16098/feature/use-handlebars<br><br>feat(templating): migrate to Handlebars and align pipeline, config, tests, and docs

- Merge branch 'dev' into copilot/add-tls-support

- Fix TLS CLI logic and improve key selection clarity<br><br>- Only enable TLS when both cert and key are provided via CLI<br>- Change from pop() to into_iter().next() for first key selection<br>- Add tests for partial CLI arguments (cert-only, key-only)<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Merge branch 'copilot/add-tls-support' of https://github.com/Paul-16098/my-http-server into copilot/add-tls-support

- 更新依賴版本並調整格式

- 簡化伺服器啟動日誌，根據 TLS 設定顯示 HTTP 或 HTTPS 協議

- Merge pull request #21 from Paul-16098/copilot/add-tls-support<br><br>Add TLS/HTTPS support with rustls

- 更新工作流程配置，為推送事件添加分支條件

- V3.1.0

- Merge pull request #23 from Paul-16098:release-3.1.0<br><br>v3.1.0


### Refactor

- *core*: Adjust main flow and error types for Handlebars rendering path


### Documentation

- Document Handlebars migration and template usage; refine Copilot instructions

- 更新 Copilot 指示檔，增加維護與更新條件說明


### Testing

- *templating*: Update parser and templating tests for Handlebars; add request route test; refresh fixtures

- Remove unused common test helpers after templating refactor


### Miscellaneous Tasks

- Reorganize Dockerfile and update meta file paths; add new HTML templates and test files

- Add testing job with httpyac to GitHub Actions workflow

- Remove binary build step and run cargo in background for testing

- Update httpyac test command to remove --bail option

- Add wait step for server readiness in httpyac testing job

- Add cargo build step before running the server in GitHub Actions workflow

- Update .dockerignore and Dockerfile for improved build context and meta inclusion


## \[3.0.3\] - 2025-10-07

### Features

- 新增模板和配置，更新 Dockerfile 和 docker-compose.yml

- 更新 Dockerfile，新增非根用戶創建；更新配置文件以支持忽略特定目錄

- 更新配置文件，升級 config 依賴至 0.15.18，移除 TOC 生成選項

- 更新 Markdown TOC 生成邏輯，新增結構化輸出；重構請求處理以支持動態 TOC

- 更新 copilot 說明文件，調整內容結構與語言，增強可讀性與清晰度

- 更新 README.md，調整內容結構與語言，增強可讀性與清晰度

- *toc*: Add directory TOC rendering path and integrate with templating


### Bug Fixes

- If no env `VERSION` build will fail

- *request*: Improve error handling for non-file and non-directory requests

- *request*: Enhance error handling for path resolution in Markdown rendering

- *docker*: Add missing COPY command for docker directory in Dockerfile

### <details><summary>Deps</summary>


- Update docker/dockerfile docker tag to v1.19

- Update actions/checkout action to v5

- Update actions/github-script action to v8

</details>

### Other

- Merge pull request #14 from Paul-16098/release-3.0.2<br><br>release: 3.0.2

- Merge remote-tracking branch 'origin/main' into dev

- Merge pull request #15 from Paul-16098/renovate/docker-dockerfile-1.x<br><br>chore(deps): update docker/dockerfile docker tag to v1.19

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Adjust build script for config module changes

- Merge pull request #16 from Paul-16098:feature/add-dir-toc<br><br>feat(toc): add directory TOC + cofg refactor

- Merge pull request #18 from Paul-16098/release-3.0.3<br><br>chore: back-merge release 3.0.3 into dev

- Merge pull request #19 from Paul-16098/renovate/actions-checkout-5.x<br><br>chore(deps): update actions/checkout action to v5

- Merge pull request #20 from Paul-16098/renovate/actions-github-script-8.x


### Refactor

- 移除不再使用的配置文件並更新 docker-compose 路徑

- *cofg*: Replace cofg.rs with config.rs and update module wiring

- Refactor(cli): update Args conversion to use TryFrom for better error handling<br>refactor(mod): change build_config_from_cli to return AppResult for error propagation<br>fix(error): rename error variant from _Other to Other for consistency<br>fix(request): improve path handling with better error logging in main_req<br>test(cli): update tests to reflect changes in Args conversion logic


### Documentation

- Update README and Copilot instructions


### Testing

- Test my pgp key

- Update tests for config refactor and directory TOC


### Miscellaneous Tasks

- Remove dependabot config (moved to Renovate)

- Auto-tag on main merge and open maindev back-merge PR; close releasedev PRs


## \[3.0.2\] - 2025-09-29

### Features

- *http*: Add per-request HttpRequest cached helpers and integrate in main; add tests

- *docs*: Add internal architecture, flow, performance, config mapping docs and WHY comments


### Bug Fixes

- 修正發佈工序中的簽名檔案匹配模式，從遞迴匹配改為單層匹配

- 更新發佈工序以支援多層次簽名檔案匹配

- 更新 GPG 簽名步驟以支援遞迴列出釋出檔案和簽名檔案

- 在 GPG 簽名步驟中新增列出檔案的指令

- 簡化 GPG 簽名步驟，移除多餘的檔案搜尋與簽名邏輯

- 在發佈工序中新增對 .asc 檔案的支援

- Fix: 更新 markdown-ppp 版本至 2.1.1 並移除 Git 來源，改為使用註冊表<br>feat: 新增 Dependabot 配置以自動更新依賴

### <details><summary>Deps</summary>


- Update docker/dockerfile docker tag to v1.18

- Update rust docker tag to v1.90.0

- Update actions/checkout action to v5

</details>

### Other

- Back-merge release 3.0.1 into dev

- Merge pull request #7 from Paul-16098/feature/http-request-caching<br><br>feat(http): add per-request HttpRequest cached helpers; integrate in main; add tests

- Merge pull request #8 from Paul-16098/feature/docs-internal-architecture<br><br>feat(docs): internal architecture & rendering flow documentation

- Add renovate.json

- Merge pull request #9 from Paul-16098/renovate/configure<br><br>chore: Configure Renovate

- Merge pull request #10 from Paul-16098/renovate/docker-dockerfile-1.x<br><br>chore(deps): update docker/dockerfile docker tag to v1.18

- Merge pull request #11 from Paul-16098/renovate/rust-1.x<br><br>chore(deps): update rust docker tag to v1.90.0

- Merge pull request #13 from Paul-16098/renovate/actions-checkout-5.x<br><br>chore(deps): update actions/checkout action to v5


### Refactor

- 更新 GPG 簽名流程，移除不必要的條件檢查並整合發佈工序


### Miscellaneous Tasks

- *release*: Use gpg --detach-sign (remove armor) for artifacts


## \[3.0.1\] - 2025-09-19

### Features

- Add clap for command line argument parsing and enhance configuration management

- Enhance configuration handling and add CLI tests

- Add clap for command line argument parsing and enhance configuration management

- Enhance configuration handling and add CLI tests


### Bug Fixes

- Update configuration handling in init function and markdown parser

- Update markdown-ppp source to point to the correct Git repository

- Update configuration handling in init function and markdown parser

- Update markdown-ppp source to point to the correct Git repository


### Other

- Merge pull request #3 from Paul-16098/release-3.0.0<br><br>release-3.0.0: version bump and dependency alignment

- Initial plan

- Implement GPG signing for release artifacts<br><br>Co-authored-by: Paul-16098 <127955132+Paul-16098@users.noreply.github.com>

- Merge pull request #6 from Paul-16098/copilot/fix-5

- Merge pull request #4 from Paul-16098:feat/clap<br><br>Add CLI argument parsing and enhance configuration management

- Merge branch 'dev' of https://github.com/Paul-16098/my-http-server into dev

- Bump version to 3.0.1

- Release 3.0.1 into main


### Refactor

- Rename set_context to set_context_value for clarity and update usage in parser

- Rename set_context to set_context_value for clarity and update usage in parser


### Documentation

- *README*: Add missing Docker and Docker-test badges

- 更新 AI 開發速覽，調整內容以增強專案架構與路由的清晰度

- *README*: Add missing Docker and Docker-test badges

- 更新 AI 開發速覽，調整內容以增強專案架構與路由的清晰度


## \[3.0.0\] - 2025-09-17

### Features

- Add callback 404

- *config*: 新增 Cofg 結構及其 YAML 配置檔案

- Feat(docs): 更新 README.md 以更清楚地說明功能與安裝步驟，移除不必要的說明<br>refactor(main): 精簡檔案處理邏輯，移除不再使用的 _public 目錄相關程式碼

- Feat(cofg): add more cofg<br>docs(README): update<br>test(cofg): add cofg test

- Add templating

- Add templating cofg

- *templating*: Add hot-reload

- *make_toc*: Add make toc

- *cofg*: 更改格式

- Feat(toc): 增加目錄生成的擴展名選項，並更新生成邏輯<br>refactor(cli): 移除不必要的 sccache 配置步驟<br>docs: 更新 README.md，添加 CI/CD 狀態徽章

- 更新依賴版本，新增錯誤處理，重構配置加載邏輯

- *tests*: 新增 parser 與 templating 模組的測試案例

- 新增 cfg_aliases 和 ctrlc 依賴，重構伺服器啟動邏輯，改進監視器循環

- 更新 md2html 函數以接受模板數據列表，改進上下文設置邏輯

- 新增 Dockerfile 和 .dockerignore，支持容器化部署


### Bug Fixes

- Failed to resolve: could not find `windows` in `os`

- Unresolved imports `std::os::unix::fs::symlink_dir`, `std::os::unix::fs::symlink_file`

- Expected a type, found a trait

- Missing generics for trait `Fn`

- Failed to resolve: use of unresolved module or unlinked crate `io`

- Fix:

- *watcher_loop*: Input watch path is neither a file nor a directory.

- If templating_value none unwrap  value: invalid type: unit value, expected a map for key `templating_value`

- *make_toc*: 百分比編碼使url無效

- *tests*: 修正模板上下文處理布林值同義詞的測試案例

- *docker*: Try fix bug

- Fix bug

- Fix bug

- Standardize formatting in docker-publish.yml and add binary section in Cargo.toml

- Update HTML template structure and remove unused configuration

- Improve formatting of HTML template in Dockerfile

- Update docker-publish.yml to use latest action versions and remove tag publishing

- *main*: Improve error handling for filename parsing and enhance debug messages


### Other

- 1.0.0

- .

- .

- Logging request

- *logger*: 可读性優化

- Merge pull request #1 from Paul-16098:feat/templating<br><br>feat(templating): add templating

- *parser*: 重構 `parser::md2html`

- Make_toc

- Update Rust and Debian base images in Dockerfile

- Add docker-publish.yml

- *server*: Refactor routing to handlers (index + catch-all), improve percent-decoded URL logging, and simplify startup; keep legacy batch ops available behind helpers

- Merge pull request #2 from Paul-16098:feature/docker-compose-dockerfile-improvements<br><br>Improve Docker/Compose, add default templates, refactor server routing

- *3.0.0*: Bump version and align dependencies; minor config tweak


### Documentation

- *gitignore*: Edit

- *readme*: Update Docker/Compose guide, meta volume caveat, and env var injection example (SITE_NAME)


### Testing

- 新增模板上下文解析測試，改進配置加載邏輯


### Miscellaneous Tasks

- Style

- Chore(percent-encoding): 2.3.1 => 2.3.2<br>feat(auto-reload): add auto reload

- *Security audit*: Fix permissions error

- Ci(extra-files): add default 404 page and html-t.templating<br>bump: 2.0.0

- Ci(extra-files): add default 404 page and html-t.templating<br>bump: 2.0.0

- *docker*: Speed up build, fix BuildKit cache COPY, add healthcheck and default templates; widen VOLUME to include meta

- *compose*: Correct cofg path under docker/, drop obsolete version field, keep volumes for public/meta

- *config*: Container default bind 0.0.0.0:8080 and sample templating.value; keep watch/hot_reload enabled

- *templates*: Add default html-t.templating and 404.html for local/dev and container volume overrides

- Update dependencies, remove unused packages, and rename markdown functions for clarity


### Revert

- 78810d8ab72816c6ae50d15662ad3bbd5eab19aa

- 68cc969a7fb8d1e78da3000b9a14b3d5fb3d632e


