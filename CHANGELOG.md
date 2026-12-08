# Changelog

## [2.13.4](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.13.3...agilekit-v2.13.4) (2026-12-08)


### Miscellaneous

* **deps:** bump next from 16.4.0 to 16.4.6 ([#449](https://github.com/spokvulcan/poker-planning/issues/449)) ([16934da](https://github.com/spokvulcan/poker-planning/commit/16934dad8af8a9e5879faaab4b40f6fe389b5c0c))
* **deps:** refresh the lockfile ([#448](https://github.com/spokvulcan/poker-planning/issues/448)) ([116e185](https://github.com/spokvulcan/poker-planning/commit/116e1850b6b5b3c3d7be09634a31cbf0a98b0007))
* **deps:** refresh the lockfile ([#452](https://github.com/spokvulcan/poker-planning/issues/452)) ([7111082](https://github.com/spokvulcan/poker-planning/commit/71110824ff5ead451df4c1f812bb78ad8a6115cf))
* **deps:** refresh the lockfile ([#453](https://github.com/spokvulcan/poker-planning/issues/453)) ([180e8a8](https://github.com/spokvulcan/poker-planning/commit/180e8a8b214953420419532154728c640514510f))
* **deps:** refresh the lockfile ([#454](https://github.com/spokvulcan/poker-planning/issues/454)) ([8460d5b](https://github.com/spokvulcan/poker-planning/commit/8460d5b986947836f5df83980c589b15289f2a3a))

## [2.13.3](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.13.2...agilekit-v2.13.3) (2026-10-28)


### Miscellaneous

* **deps:** bump next from 16.4.0 to 16.4.3 ([#444](https://github.com/spokvulcan/poker-planning/issues/444)) ([d2b920f](https://github.com/spokvulcan/poker-planning/commit/d2b920f8042a26bdf16a20748096ab189f18db25))
* **deps:** bump zod and shadcn ([#443](https://github.com/spokvulcan/poker-planning/issues/443)) ([c2480ed](https://github.com/spokvulcan/poker-planning/commit/c2480edb84444c3f3e1cd5d45f51cb021cb9e87a))
* **deps:** refresh the lockfile ([#439](https://github.com/spokvulcan/poker-planning/issues/439)) ([26e4358](https://github.com/spokvulcan/poker-planning/commit/26e43580bf4bd6a2a3a412006f5004eaf99f3a00))
* **deps:** refresh the lockfile ([#442](https://github.com/spokvulcan/poker-planning/issues/442)) ([0a83c9e](https://github.com/spokvulcan/poker-planning/commit/0a83c9efdd855a0b1a9b04bbf03c861a12eb8724))

## [2.13.2](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.13.1...agilekit-v2.13.2) (2026-10-18)


### Bug Fixes

* a poker room neither stores nor accepts the retro's stopwatch ([#435](https://github.com/spokvulcan/poker-planning/issues/435)) ([bcc872a](https://github.com/spokvulcan/poker-planning/commit/bcc872a35af3f5e72d98d5966e65c3edc8cbe32e))
* **auth:** a session the browser can't fetch stays unknown, so an outage sends nobody to sign in ([#438](https://github.com/spokvulcan/poker-planning/issues/438)) ([8645ffc](https://github.com/spokvulcan/poker-planning/commit/8645ffcdf38c63b918d1667425efb74dc448841f))
* **dashboard:** dashboard pages render when Convex is slow or unreachable, and Sign in returns to the page ([#436](https://github.com/spokvulcan/poker-planning/issues/436)) ([21e9ee6](https://github.com/spokvulcan/poker-planning/commit/21e9ee6f25c0cc48a63b5905bf6c8f7d1c4dfa91))
* time-to-consensus is what the timer showed at the reveal that reached consensus ([#434](https://github.com/spokvulcan/poker-planning/issues/434)) ([0e2e069](https://github.com/spokvulcan/poker-planning/commit/0e2e069ff5e34281393f9ab148655bfe4dd5573c))


### Miscellaneous

* drop the round record's durationMs and its one-off migration ([#437](https://github.com/spokvulcan/poker-planning/issues/437)) ([af181c0](https://github.com/spokvulcan/poker-planning/commit/af181c0c30ba84603163de9d49c2c24fa9052d4c))

## [2.13.1](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.13.0...agilekit-v2.13.1) (2026-10-12)


### Bug Fixes

* **account:** deleting an account deletes its sign-in on every device ([#431](https://github.com/spokvulcan/poker-planning/issues/431)) ([7b1bb17](https://github.com/spokvulcan/poker-planning/commit/7b1bb17e22146715621827b6f88e274c29139019))
* delete week-old webhook events a batch at a time, so no backlog outgrows a transaction ([#428](https://github.com/spokvulcan/poker-planning/issues/428)) ([57e5a72](https://github.com/spokvulcan/poker-planning/commit/57e5a729e60fcd67b503774c1907c245ea8f9964))
* **room:** the auto-reveal switch sets what it showed instead of flipping the stored value ([f64aa65](https://github.com/spokvulcan/poker-planning/commit/f64aa658527ebd7bb719bdbeb7ce96cdfb5e786c))
* **room:** the auto-reveal switch sets what it showed instead of flipping the stored value ([feae714](https://github.com/spokvulcan/poker-planning/commit/feae714ec956d96853202145eb0d84c6af152f3f))

## [2.13.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.12.0...agilekit-v2.13.0) (2026-10-12)


### Features

* a custom deck of numbers averages, and the deck reads a creator's pick once ([f27c2fa](https://github.com/spokvulcan/poker-planning/commit/f27c2fa8d6eec5254eb6b0ace431daa828d8ca8b))
* a timer that runs itself, with a shared sand timer and session time ([#426](https://github.com/spokvulcan/poker-planning/issues/426)) ([736d0e4](https://github.com/spokvulcan/poker-planning/commit/736d0e47696f954453c3a5bdc03639d5e02f894a))
* **room:** the room hands the account menu its seat, and Leave gets a control ([a2a3271](https://github.com/spokvulcan/poker-planning/commit/a2a3271ee7be198228f14b2514604f7235e01eeb))


### Bug Fixes

* **account:** keep a sign-in return path only if it still names a page here once read ([76dd6ce](https://github.com/spokvulcan/poker-planning/commit/76dd6ceec3b102597f6c9ac3eaa6dc94f204465b))
* **account:** one list of what a viewer is offered, and a safe way back from sign-in ([3381b98](https://github.com/spokvulcan/poker-planning/commit/3381b9854a45b26c749e21a8e3d3be9ffea64a2c))
* **deck:** a card reads as a number only when it is one, and alignment steps go by number ([1eb501d](https://github.com/spokvulcan/poker-planning/commit/1eb501d24e20208b5661207f92442e74697cf993))
* **deck:** two cards of the same number are the same card ([1ddb5c1](https://github.com/spokvulcan/poker-planning/commit/1ddb5c12166f9ac1326f22be5edd4952f7310f8e))
* give a settled estimate one path to its tracker ([5576b91](https://github.com/spokvulcan/poker-planning/commit/5576b911165b6a2eab2b5a77db5719edda622c90))
* hold New Round after the reveal so a double-click can't wipe the results ([#423](https://github.com/spokvulcan/poker-planning/issues/423)) ([7198385](https://github.com/spokvulcan/poker-planning/commit/7198385648b8c97016c78707a613749aed473c12))
* keep a refused sticky edit's words, and test the boards at their seams with shared stand-ins ([da22793](https://github.com/spokvulcan/poker-planning/commit/da227932062e3b565de72968720148823aff89ca))
* pages render when Convex is slow or unreachable ([#425](https://github.com/spokvulcan/poker-planning/issues/425)) ([012b9df](https://github.com/spokvulcan/poker-planning/commit/012b9dfee0fed3b47783f76b19a3314ca34ae260))
* **retro:** judge a stack by every sticky it groups ([0d9ebc8](https://github.com/spokvulcan/poker-planning/commit/0d9ebc83b61a7917732698311eef8401573efce3))
* **retro:** let the walk say where the discussion stands, and keep its place through a detour ([b26538c](https://github.com/spokvulcan/poker-planning/commit/b26538c7a4d7f585a132f834c2057ec66bd431de))
* say what the agreement chart plots, with one shell for every dashboard panel ([52a5664](https://github.com/spokvulcan/poker-planning/commit/52a5664269a86e2686a8924bc2aca882b2731342))


### Documentation

* keep the 11 October architecture review, and point CLAUDE.md at the viewer ([fe351a7](https://github.com/spokvulcan/poker-planning/commit/fe351a735ab856ef0e60338a081d765448a58a61))


### Code Refactoring

* **auth:** one viewer that pages ask, and read as through useCallerQuery ([55f12e1](https://github.com/spokvulcan/poker-planning/commit/55f12e1b77607cac97afb8fcceb7fda7c0352d52))
* carry out the 11 October architecture review ([719cbdf](https://github.com/spokvulcan/poker-planning/commit/719cbdfa066f5c276eacab038ac1510d450fd130))
* carry out the branch review's standards findings ([b79473a](https://github.com/spokvulcan/poker-planning/commit/b79473ace915cd9a9ba1d2242e68ad3eb2522cee))
* close the permission guard's second door, and hold room reads to room access ([f51ec2e](https://github.com/spokvulcan/poker-planning/commit/f51ec2e5aad78139999e13a28a45ff23efc58e28))
* give the Jira adapter one way to act as a connection, with an in-memory Jira behind it ([7287fb4](https://github.com/spokvulcan/poker-planning/commit/7287fb4c7fa7987fc6ab5e11d6c1dce299fb1d55))
* let the board chrome own its controls and docked panels ([1b9311d](https://github.com/spokvulcan/poker-planning/commit/1b9311d3f808a952c0cc48b2e0a1aaff6f7db2f1))
* let the whiteboard own the view: fit, zoom, centre, bring into view ([0e8d857](https://github.com/spokvulcan/poker-planning/commit/0e8d857764d49dda74b1653843426b5b39e74a95))


### Tests

* **e2e:** find the auto-reveal switch by its label ([695f120](https://github.com/spokvulcan/poker-planning/commit/695f120cf9f8e991f1054f8a19bf66845a6a44e5))
* **retro:** the board offers no stack for a drop that would group a face-down sticky ([25d3078](https://github.com/spokvulcan/poker-planning/commit/25d307806b867c8b0df9a5077084de8ec59e6f4a))

## [2.12.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.11.0...agilekit-v2.12.0) (2026-10-11)


### Features

* a golden spiral logo, and a blog post on its math ([#419](https://github.com/spokvulcan/poker-planning/issues/419)) ([e2d8181](https://github.com/spokvulcan/poker-planning/commit/e2d8181b2b8b46eb2ab35d8f3b059adbb683a4c5))
* show the latest blog posts on the homepage ([#422](https://github.com/spokvulcan/poker-planning/issues/422)) ([eb5c48d](https://github.com/spokvulcan/poker-planning/commit/eb5c48d3595ace25f0157c109b2510641b187852))


### Blog

* describe AgileKit's decks correctly in the Fibonacci post ([#420](https://github.com/spokvulcan/poker-planning/issues/420)) ([189912b](https://github.com/spokvulcan/poker-planning/commit/189912bd511bbcf1913ed52a722981d010e9a384))

## [2.11.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.10.4...agilekit-v2.11.0) (2026-10-11)


### Features

* ⌘K command menu, and a 404 page that searches with it ([#411](https://github.com/spokvulcan/poker-planning/issues/411)) ([9e7c9d3](https://github.com/spokvulcan/poker-planning/commit/9e7c9d3d186961c2c6ea8d2022c3057d84335365))
* quick-start create pages for planning poker and retros ([#415](https://github.com/spokvulcan/poker-planning/issues/415)) ([eacf981](https://github.com/spokvulcan/poker-planning/commit/eacf981246f305584239b535ffa017eb727701d0))


### Bug Fixes

* give the homepage GitHub button a solid background ([#410](https://github.com/spokvulcan/poker-planning/issues/410)) ([b57287c](https://github.com/spokvulcan/poker-planning/commit/b57287c40b4983b9e9762599f61a4a436b59e1c8))
* move the navbar menu beside the logo ([#416](https://github.com/spokvulcan/poker-planning/issues/416)) ([3bfe88c](https://github.com/spokvulcan/poker-planning/commit/3bfe88cd623d84e0ad4f98b551a8093acc126032))
* show the user menu on the first paint ([#412](https://github.com/spokvulcan/poker-planning/issues/412)) ([9e1da61](https://github.com/spokvulcan/poker-planning/commit/9e1da613c884b0ce6b81d303099950c5481fdb13))
* the board paints already fitted on first load ([#409](https://github.com/spokvulcan/poker-planning/issues/409)) ([f4edaaf](https://github.com/spokvulcan/poker-planning/commit/f4edaafb30b84da2673162000f83129534fd1ac9))
* the home page no longer scrolls sideways at tablet widths ([#418](https://github.com/spokvulcan/poker-planning/issues/418)) ([8c7a7fe](https://github.com/spokvulcan/poker-planning/commit/8c7a7fe6eec9ee9098344e073cab5edd9b3a84f6))
* the homepage previews show the whole board ([#413](https://github.com/spokvulcan/poker-planning/issues/413)) ([2f97629](https://github.com/spokvulcan/poker-planning/commit/2f976291b94e96070097876fdd60707b9c38f560))


### Documentation

* a push to main deploys Convex with the Vercel build ([#408](https://github.com/spokvulcan/poker-planning/issues/408)) ([17c9c29](https://github.com/spokvulcan/poker-planning/commit/17c9c294e5be38c36e792a949f50748836afca78))
* presence worker runbook, design tokens doc and a shorter CLAUDE.md ([#405](https://github.com/spokvulcan/poker-planning/issues/405)) ([3b018af](https://github.com/spokvulcan/poker-planning/commit/3b018af6d39e75f7743b5d5c50108f74233cbcea))


### Miscellaneous

* **deps:** bump brace-expansion from 5.0.9 to 5.0.12 ([#402](https://github.com/spokvulcan/poker-planning/issues/402)) ([cb8a859](https://github.com/spokvulcan/poker-planning/commit/cb8a85963b78e3c47aad2b4e4eb28758e5d72ff2))
* **deps:** bump fast-uri from 3.1.7 to 3.1.8 ([#400](https://github.com/spokvulcan/poker-planning/issues/400)) ([4bfe857](https://github.com/spokvulcan/poker-planning/commit/4bfe8576442323152b9c914633a7e39592071d41))
* **deps:** bump postcss-selector-parser from 7.1.4 to 7.1.6 ([#401](https://github.com/spokvulcan/poker-planning/issues/401)) ([cc56dc4](https://github.com/spokvulcan/poker-planning/commit/cc56dc4d40750db29d21b3c7ac274a23ae84f908))
* **deps:** refresh the lockfile ([#407](https://github.com/spokvulcan/poker-planning/issues/407)) ([dea31de](https://github.com/spokvulcan/poker-planning/commit/dea31ded595a09420f8aae1ffd1a671ff90730d9))
* give each worktree its own stack, and run e2e in CI ([#417](https://github.com/spokvulcan/poker-planning/issues/417)) ([037f9f6](https://github.com/spokvulcan/poker-planning/commit/037f9f6655d7a22b96b709c3aa3810d4b652d942))
* lint the backend's mechanical standards and hold the generated API to its modules ([#414](https://github.com/spokvulcan/poker-planning/issues/414)) ([030bd43](https://github.com/spokvulcan/poker-planning/commit/030bd43a23085aed0eedfdce007d7d7bba14c0d0))


### Code Refactoring

* carry out the October 2026 architecture review ([#406](https://github.com/spokvulcan/poker-planning/issues/406)) ([7f92e62](https://github.com/spokvulcan/poker-planning/commit/7f92e62d262b3e1c77940b8b198c86f915df0da9))


### CI/CD

* refresh the lockfile weekly and check PR titles ([#404](https://github.com/spokvulcan/poker-planning/issues/404)) ([e528998](https://github.com/spokvulcan/poker-planning/commit/e528998b96285808fdc607eba85cf7442820990a))

## [2.10.4](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.10.3...agilekit-v2.10.4) (2026-10-10)


### Bug Fixes

* Delete on several players asks to remove all of them ([#356](https://github.com/spokvulcan/poker-planning/issues/356)) ([f373fc5](https://github.com/spokvulcan/poker-planning/commit/f373fc56baee4ae48391b79f977a6a2e18fafe36))
* **deps:** stop presence's disconnect watchdog from spinning ([#394](https://github.com/spokvulcan/poker-planning/issues/394)) ([37b35ef](https://github.com/spokvulcan/poker-planning/commit/37b35ef6afa612c1bf9b66b7ac7091ce1545a05a))


### Documentation

* bring authentication.md up to date with the guards and guest sign-in ([#355](https://github.com/spokvulcan/poker-planning/issues/355)) ([b2ae93e](https://github.com/spokvulcan/poker-planning/commit/b2ae93e0f6224895a2e779f38a57ab68bff36dd2))
* keep the October architecture review in the repo ([#358](https://github.com/spokvulcan/poker-planning/issues/358)) ([665a13f](https://github.com/spokvulcan/poker-planning/commit/665a13f621ab42f1339d71afab2454d422b8b2d9))


### Miscellaneous

* **deps:** bump @modelcontextprotocol/sdk from 1.30.0 to 1.32.1 ([#395](https://github.com/spokvulcan/poker-planning/issues/395)) ([523b8ae](https://github.com/spokvulcan/poker-planning/commit/523b8aeda18d97142b436e8b3f227013315dd49c))
* **deps:** bump next from 16.3.4 to 16.4.0 ([#399](https://github.com/spokvulcan/poker-planning/issues/399)) ([7d4e61b](https://github.com/spokvulcan/poker-planning/commit/7d4e61b25c53e9c508e4d2ecf30263329c3c558e))
* **deps:** bump proxy-addr from 2.0.7 to 2.0.8 ([#396](https://github.com/spokvulcan/poker-planning/issues/396)) ([470cd74](https://github.com/spokvulcan/poker-planning/commit/470cd74eb9e09a94e6d5953c633a2fba71285707))
* **deps:** bump sharp from 0.35.4 to 0.35.5 ([#397](https://github.com/spokvulcan/poker-planning/issues/397)) ([35f868f](https://github.com/spokvulcan/poker-planning/commit/35f868fcd394c3c6d546913218b8ecf3db4ba17b))
* **deps:** bump source-map-js from 1.2.1 to 1.2.2 ([#398](https://github.com/spokvulcan/poker-planning/issues/398)) ([4a8d65d](https://github.com/spokvulcan/poker-planning/commit/4a8d65dd633da1eba3a90149680651136d133875))

## [2.10.3](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.10.2...agilekit-v2.10.3) (2026-09-29)


### Bug Fixes

* every guest sign-in waits for Convex before its first write ([#353](https://github.com/spokvulcan/poker-planning/issues/353)) ([a16facf](https://github.com/spokvulcan/poker-planning/commit/a16facf9f342b9dc2f9787ba1a05814638f0c747))
* let go of a deleted account's timers in rooms it had already left ([#352](https://github.com/spokvulcan/poker-planning/issues/352)) ([a5e57a7](https://github.com/spokvulcan/poker-planning/commit/a5e57a7e371cfe45ad5408667627f2452571695c)), closes [#348](https://github.com/spokvulcan/poker-planning/issues/348)


### Documentation

* shorten the README and correct what had gone stale ([f39750a](https://github.com/spokvulcan/poker-planning/commit/f39750a14df03fcac5d840b546651fcb7d6d95b4))


### Miscellaneous

* **deps:** bump ip-address from 10.3.1 to 10.7.2 ([#351](https://github.com/spokvulcan/poker-planning/issues/351)) ([cbcecf9](https://github.com/spokvulcan/poker-planning/commit/cbcecf97734c2f9175683c384c690bc7dcec29a4))
* **deps:** bump undici from 7.29.0 to 7.30.0 ([#350](https://github.com/spokvulcan/poker-planning/issues/350)) ([ebe0ecc](https://github.com/spokvulcan/poker-planning/commit/ebe0eccc83bbeff40225ce008abd6c5b41abc1eb))


### CI/CD

* review pull requests with Anthropic's code-review plugin ([#354](https://github.com/spokvulcan/poker-planning/issues/354)) ([ecb21c9](https://github.com/spokvulcan/poker-planning/commit/ecb21c93687d4d75137c1a0363ba2e7395022b3f))

## [2.10.2](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.10.1...agilekit-v2.10.2) (2026-09-27)


### Bug Fixes

* backfill the owner role for owners an account merge left without it ([#345](https://github.com/spokvulcan/poker-planning/issues/345)) ([7acd132](https://github.com/spokvulcan/poker-planning/commit/7acd132695a8015fd08ed1a16d237059566ac1ba))
* disconnect Jira when an account is deleted ([#343](https://github.com/spokvulcan/poker-planning/issues/343)) ([90f9dfd](https://github.com/spokvulcan/poker-planning/commit/90f9dfdc12048c9ffa8bd9fe99e65064948ad35f))
* give a vote back when stacking two topics the same person voted for ([712d645](https://github.com/spokvulcan/poker-planning/commit/712d645f7a746c65b68d577023bfead63fbe4f4c))
* hand a deleted owner's poker rooms to the next member ([712d645](https://github.com/spokvulcan/poker-planning/commit/712d645f7a746c65b68d577023bfead63fbe4f4c))
* keep a guest's retro votes when they sign in to an account that voted too ([712d645](https://github.com/spokvulcan/poker-planning/commit/712d645f7a746c65b68d577023bfead63fbe4f4c))
* keep the owner role when a guest merges into a permanent account ([#341](https://github.com/spokvulcan/poker-planning/issues/341)) ([8f64697](https://github.com/spokvulcan/poker-planning/commit/8f646970e2c3b40bc7dec93a2d6986f4bc9e10c3))
* never overwrite a shared text field while someone is typing in it ([712d645](https://github.com/spokvulcan/poker-planning/commit/712d645f7a746c65b68d577023bfead63fbe4f4c))
* re-fit the poker board only when people join or leave ([712d645](https://github.com/spokvulcan/poker-planning/commit/712d645f7a746c65b68d577023bfead63fbe4f4c))
* refuse another room's issue when creating a note or starting a vote ([#342](https://github.com/spokvulcan/poker-planning/issues/342)) ([89adecd](https://github.com/spokvulcan/poker-planning/commit/89adecdacacbce6f988d37216a138a272ccf7db8))
* save every node of a multi-node drag, and retro arrow-key nudges ([712d645](https://github.com/spokvulcan/poker-planning/commit/712d645f7a746c65b68d577023bfead63fbe4f4c))
* show Room Not Found for a deleted room ([712d645](https://github.com/spokvulcan/poker-planning/commit/712d645f7a746c65b68d577023bfead63fbe4f4c))


### Code Refactoring

* give rooms, retros, accounts and the canvas one module per concern ([712d645](https://github.com/spokvulcan/poker-planning/commit/712d645f7a746c65b68d577023bfead63fbe4f4c))

## [2.10.1](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.10.0...agilekit-v2.10.1) (2026-09-24)


### Bug Fixes

* **retro:** say names are hidden, not that stickies are anonymous ([#337](https://github.com/spokvulcan/poker-planning/issues/337)) ([9747823](https://github.com/spokvulcan/poker-planning/commit/97478239fdf6ecef1de068942d317894fa02ac77))
* **retro:** stop a revealed sticky covering the one written under it ([#339](https://github.com/spokvulcan/poker-planning/issues/339)) ([cf462b9](https://github.com/spokvulcan/poker-planning/commit/cf462b9d22e1d12dec72eabf7aa9ce54385b9e06))
* **room:** mark the active theme button only after mount ([#338](https://github.com/spokvulcan/poker-planning/issues/338)) ([892df15](https://github.com/spokvulcan/poker-planning/commit/892df159bb52eaf7f91d2fbad2299066423ef221))
* stop notes overwriting typing, clear presence on delete, name tables in db calls ([#340](https://github.com/spokvulcan/poker-planning/issues/340)) ([0a709a5](https://github.com/spokvulcan/poker-planning/commit/0a709a56417933cef98ef600f12c5826ecd9d5f3))


### Blog

* announce retros on the homepage and in a launch post ([#335](https://github.com/spokvulcan/poker-planning/issues/335)) ([4f5beb6](https://github.com/spokvulcan/poker-planning/commit/4f5beb64c29d670b1760513bbab1173bfadbf7ec))

## [2.10.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.9.7...agilekit-v2.10.0) (2026-09-24)


### Features

* retention flag, narrow release ([#305](https://github.com/spokvulcan/poker-planning/issues/305)) ([e1cdd6c](https://github.com/spokvulcan/poker-planning/commit/e1cdd6c1ca36775c2b1d8defd9cafa435aac7b1f))
* retention flag, widen release and backfill migration ([#304](https://github.com/spokvulcan/poker-planning/issues/304)) ([136aec4](https://github.com/spokvulcan/poker-planning/commit/136aec43355dd867fc4b827f3ac93e9ebd9e3425))
* **retro:** action item reminders ([#298](https://github.com/spokvulcan/poker-planning/issues/298)) ([#322](https://github.com/spokvulcan/poker-planning/issues/322)) ([7395866](https://github.com/spokvulcan/poker-planning/commit/739586691a410fbba97ab1b9e8ef36419dde6e51))
* **retro:** action items and carryover ([#296](https://github.com/spokvulcan/poker-planning/issues/296)) ([#320](https://github.com/spokvulcan/poker-planning/issues/320)) ([1414eca](https://github.com/spokvulcan/poker-planning/commit/1414ecac9a9d7eccc31d9f3c60b14d94a6686e99))
* **retro:** anonymous attribution — edit keys and the ratchet ([#292](https://github.com/spokvulcan/poker-planning/issues/292)) ([#315](https://github.com/spokvulcan/poker-planning/issues/315)) ([2ce1bf5](https://github.com/spokvulcan/poker-planning/commit/2ce1bf5a7f51cdd09a0b6d0f3bb950591a2fe23a))
* **retro:** cards on the board — write, move, silhouettes, reveal, the hand ([#291](https://github.com/spokvulcan/poker-planning/issues/291)) ([#314](https://github.com/spokvulcan/poker-planning/issues/314)) ([f70f75f](https://github.com/spokvulcan/poker-planning/commit/f70f75f1f4edab73fdcf605b5e318cd91554e446))
* **retro:** clusters — form, membership, rename, merge, dissolve, tidy and the label chip ([#293](https://github.com/spokvulcan/poker-planning/issues/293)) ([#316](https://github.com/spokvulcan/poker-planning/issues/316)) ([ea98f29](https://github.com/spokvulcan/poker-planning/commit/ea98f29c12d6147aaa531270e28cc42e8f71c987))
* **retro:** create a teamless retro and open its board at collect ([#310](https://github.com/spokvulcan/poker-planning/issues/310)) ([fd281ee](https://github.com/spokvulcan/poker-planning/commit/fd281ee094552247b6bc67e36ab4d36ab76bc60d))
* **retro:** dots and the tally ([#294](https://github.com/spokvulcan/poker-planning/issues/294)) ([#318](https://github.com/spokvulcan/poker-planning/issues/318)) ([9828379](https://github.com/spokvulcan/poker-planning/commit/9828379ba5280d5bc288cd84fbba2c3fe06d59cd))
* **retro:** email channel, opt-out, unsubscribe and the nudge ([#297](https://github.com/spokvulcan/poker-planning/issues/297)) ([#321](https://github.com/spokvulcan/poker-planning/issues/321)) ([82b824b](https://github.com/spokvulcan/poker-planning/commit/82b824bc515dbb3fb18f29e63f0c92d9162e849e))
* **retro:** features, metadata, about, privacy drafts and the claims register ([#300](https://github.com/spokvulcan/poker-planning/issues/300)) ([#327](https://github.com/spokvulcan/poker-planning/issues/327)) ([2f5cd91](https://github.com/spokvulcan/poker-planning/commit/2f5cd911a0ed7aa4b26502f17f86485ab5ed34e4))
* **retro:** history row, team count line and the copy-register test ([#299](https://github.com/spokvulcan/poker-planning/issues/299)) ([#324](https://github.com/spokvulcan/poker-planning/issues/324)) ([5a7a125](https://github.com/spokvulcan/poker-planning/commit/5a7a1256d2ccfa3edbbc6f00973d9395d8a8adec))
* **retro:** homepage — two ceremonies, one toolkit ([#300](https://github.com/spokvulcan/poker-planning/issues/300)) ([#326](https://github.com/spokvulcan/poker-planning/issues/326)) ([41b3742](https://github.com/spokvulcan/poker-planning/commit/41b37428ea305f46a20412158ee39572bb92f215))
* **retro:** Markdown and JSON exports, delete account ([#299](https://github.com/spokvulcan/poker-planning/issues/299)) ([#325](https://github.com/spokvulcan/poker-planning/issues/325)) ([fe6b49b](https://github.com/spokvulcan/poker-planning/commit/fe6b49b9b33604beed223ff3e891c7fda701dea7))
* **retro:** prefactor room access guard and permission decision keyed by ceremony ([#306](https://github.com/spokvulcan/poker-planning/issues/306)) ([f06e4fb](https://github.com/spokvulcan/poker-planning/commit/f06e4fbf2497446230d31afd1289cff87efa851a))
* **retro:** rebuild the retro as a whiteboard like the poker room ([#332](https://github.com/spokvulcan/poker-planning/issues/332)) ([78b5eff](https://github.com/spokvulcan/poker-planning/commit/78b5eff6390f5cd4872752c7793d30361c50e433))
* **retro:** semantic zoom, proximity hulls and the phone's chrome ([#293](https://github.com/spokvulcan/poker-planning/issues/293)) ([#317](https://github.com/spokvulcan/poker-planning/issues/317)) ([964efb4](https://github.com/spokvulcan/poker-planning/commit/964efb4b0f9ca05650185c71e9305ef1763388af))
* **retro:** settings dialog, retro settings mutations and the pre-stamp format editor ([#290](https://github.com/spokvulcan/poker-planning/issues/290)) ([#313](https://github.com/spokvulcan/poker-planning/issues/313)) ([7702cde](https://github.com/spokvulcan/poker-planning/commit/7702cde1093ecda6c572d2e9680344043191cb5c))
* **retro:** stages — advance, in-place reveal toggle, timebox, readiness, roster, own view ([#290](https://github.com/spokvulcan/poker-planning/issues/290)) ([#312](https://github.com/spokvulcan/poker-planning/issues/312)) ([a0fc264](https://github.com/spokvulcan/poker-planning/commit/a0fc26421568394cd59a9c218e3b82c5e723315f))
* **retro:** team retro — defaults copy, adoption, claim, delete, listings ([#311](https://github.com/spokvulcan/poker-planning/issues/311)) ([e5cb213](https://github.com/spokvulcan/poker-planning/commit/e5cb213c16036a8d4c984690ac3dfc326a11feed))
* **retro:** teams — schema, requireTeamRole, reader guard's Team half, team mutations and cascade ([#307](https://github.com/spokvulcan/poker-planning/issues/307)) ([d24e954](https://github.com/spokvulcan/poker-planning/commit/d24e954729c0d0ef2e105ccb8d8692275842a616))
* **retro:** teams — team page, join route, sidebar, /dashboard/retros, retro-defaults panel ([#309](https://github.com/spokvulcan/poker-planning/issues/309)) ([fd02ce1](https://github.com/spokvulcan/poker-planning/commit/fd02ce14ad6a43b907b3d38cc87ecbaa5ca2be6e))
* **retro:** the discussion walk, raise and late cards ([#295](https://github.com/spokvulcan/poker-planning/issues/295)) ([#319](https://github.com/spokvulcan/poker-planning/issues/319)) ([25e201f](https://github.com/spokvulcan/poker-planning/commit/25e201f9ce7a9c73a0d59a154541c35f351bf8d2))


### Bug Fixes

* **retro:** clear the floating navbar on the team and join pages ([461bcfd](https://github.com/spokvulcan/poker-planning/commit/461bcfdea7761e5e9ebc57d1bda1f4eb44545ecb))
* **seo:** serve blog posts as pages, fix canonicals and share cards ([#331](https://github.com/spokvulcan/poker-planning/issues/331)) ([c01eb61](https://github.com/spokvulcan/poker-planning/commit/c01eb614fa46272c5c2c64cf93abd950839057cb))


### Documentation

* team retrospective research, wayfinder map, and the decisions worked off it ([#273](https://github.com/spokvulcan/poker-planning/issues/273)) ([9d26255](https://github.com/spokvulcan/poker-planning/commit/9d2625579085ff88086b312d66ea0758b7e14129))


### Miscellaneous

* **deps:** bump hono from 4.13.1 to 4.13.7 ([#328](https://github.com/spokvulcan/poker-planning/issues/328)) ([b93df99](https://github.com/spokvulcan/poker-planning/commit/b93df990952ea0375a486b7fda7fa9ba459f8944))
* **deps:** bump sharp from 0.35.3 to 0.35.4 ([#329](https://github.com/spokvulcan/poker-planning/issues/329)) ([62ad019](https://github.com/spokvulcan/poker-planning/commit/62ad019e1c0890d9884a877e9ce3b82685f80a2e))
* **deps:** upgrade all dependencies to latest ([#303](https://github.com/spokvulcan/poker-planning/issues/303)) ([ccd7ff0](https://github.com/spokvulcan/poker-planning/commit/ccd7ff0c23685e3b621dd1b04d4365417a52f929))
* **retro:** drop the team retro's legacy fields and one-off migrations ([#333](https://github.com/spokvulcan/poker-planning/issues/333)) ([8781083](https://github.com/spokvulcan/poker-planning/commit/878108381c26cab586bf76d3acd3decf2cdc48ab))

## [2.9.7](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.9.6...agilekit-v2.9.7) (2026-08-18)


### Bug Fixes

* changelog timeline and duplicate consent banner in the demo iframe ([#251](https://github.com/spokvulcan/poker-planning/issues/251)) ([c1ad074](https://github.com/spokvulcan/poker-planning/commit/c1ad074de8f88ae1d932c2a95f45793d39d99c69))

## [2.9.6](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.9.5...agilekit-v2.9.6) (2026-08-17)


### Code Refactoring

* deepen architecture — activity ownership, round lifecycle, integration seam, analytics snapshot ([#249](https://github.com/spokvulcan/poker-planning/issues/249)) ([e69985e](https://github.com/spokvulcan/poker-planning/commit/e69985ecf55babe7f3c961796b2eee96655f92dd))

## [2.9.5](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.9.4...agilekit-v2.9.5) (2026-08-11)


### Miscellaneous

* **deps:** bump brace-expansion from 5.0.8 to 5.0.9 ([#245](https://github.com/spokvulcan/poker-planning/issues/245)) ([ff4510a](https://github.com/spokvulcan/poker-planning/commit/ff4510a3b710bfbec14987f44210995fff3db99d))
* **deps:** bump fast-uri from 3.1.4 to 3.1.5 ([#244](https://github.com/spokvulcan/poker-planning/issues/244)) ([544abea](https://github.com/spokvulcan/poker-planning/commit/544abeaa6216de24b253de2076701181e5661f4f))
* **deps:** bump hono from 4.12.32 to 4.13.1 ([#248](https://github.com/spokvulcan/poker-planning/issues/248)) ([383c409](https://github.com/spokvulcan/poker-planning/commit/383c409153a203301f1cee2285db8914cdaf3304))

## [2.9.4](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.9.3...agilekit-v2.9.4) (2026-08-03)


### Bug Fixes

* **deps:** patch all advisories and upgrade dependencies to latest ([#240](https://github.com/spokvulcan/poker-planning/issues/240)) ([376c687](https://github.com/spokvulcan/poker-planning/commit/376c68726487e3e22a739c43b4246a9eb9981252))
* **security:** security audit — 12 fixes (webhook auth, authz gaps, XSS, injection, headers) ([#242](https://github.com/spokvulcan/poker-planning/issues/242)) ([9340be5](https://github.com/spokvulcan/poker-planning/commit/9340be5104471b7a0b8e2cf0a2203dfc4b5e47e2))


### Code Refactoring

* architecture deepening — 12 candidates from the architecture review ([#243](https://github.com/spokvulcan/poker-planning/issues/243)) ([c7cb83d](https://github.com/spokvulcan/poker-planning/commit/c7cb83db690f7d96c78f716635adb170bc37bb80))

## [2.9.3](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.9.2...agilekit-v2.9.3) (2026-07-04)


### Code Refactoring

* **canvas:** extract pure buildCanvasNodes module from the canvas hook ([#233](https://github.com/spokvulcan/poker-planning/issues/233)) ([ff603e9](https://github.com/spokvulcan/poker-planning/commit/ff603e98df871f47639c827a741a26546a2f63f0)), closes [#229](https://github.com/spokvulcan/poker-planning/issues/229)
* **canvas:** extract pure buildCanvasNodes module from the canvas hook ([#233](https://github.com/spokvulcan/poker-planning/issues/233)) ([6039064](https://github.com/spokvulcan/poker-planning/commit/60390643b10af42a8062b1e94594de19e5859fe1)), closes [#229](https://github.com/spokvulcan/poker-planning/issues/229)

## [2.9.2](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.9.1...agilekit-v2.9.2) (2026-07-04)


### Bug Fixes

* **canvas:** make phaseOf the load-bearing phase seam for the live client ([75ab4fb](https://github.com/spokvulcan/poker-planning/commit/75ab4fb4c36a89898d4dbcdfa0753a788d971957))


### Miscellaneous

* **deps:** upgrade all dependencies to latest ([e844b80](https://github.com/spokvulcan/poker-planning/commit/e844b80788640cf458d29da708a7a51a5c4a0777))


### Code Refactoring

* **canvas:** extract shared pure canvas-layout module ([197efbe](https://github.com/spokvulcan/poker-planning/commit/197efbee41f2a9745b130339a3e009e29e286c99)), closes [#228](https://github.com/spokvulcan/poker-planning/issues/228)
* **round:** relocate Phase/phaseOf to shared pure module convex/phase.ts ([085c7e1](https://github.com/spokvulcan/poker-planning/commit/085c7e17a97d1af7e367ad73dc39752885b73eac))


### Tests

* **e2e:** fix webServer cold-start deadlock in Playwright config ([ab99708](https://github.com/spokvulcan/poker-planning/commit/ab9970820c0c8b0d93073ea49121b69079b53a83))

## [2.9.1](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.9.0...agilekit-v2.9.1) (2026-07-04)


### Miscellaneous

* **deps-dev:** bump vite from 7.3.3 to 8.0.16 ([#221](https://github.com/spokvulcan/poker-planning/issues/221)) ([2390fba](https://github.com/spokvulcan/poker-planning/commit/2390fba1095bd97f29eb8312e64b8337b07f9407))
* **deps:** bump hono from 4.12.22 to 4.12.26 ([#223](https://github.com/spokvulcan/poker-planning/issues/223)) ([63d18a1](https://github.com/spokvulcan/poker-planning/commit/63d18a11b7b4d87449747c499739b7c81fd5d116))
* **deps:** bump undici from 7.25.0 to 7.28.0 ([#224](https://github.com/spokvulcan/poker-planning/issues/224)) ([c6a0d6b](https://github.com/spokvulcan/poker-planning/commit/c6a0d6b109ad2d3adf784b7b6a39987727bcac9b))

## [2.9.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.8.0...agilekit-v2.9.0) (2026-05-24)


### Features

* **permissions:** single-source denial copy via resolved decisions ([#211](https://github.com/spokvulcan/poker-planning/issues/211)) ([861aee7](https://github.com/spokvulcan/poker-planning/commit/861aee729b9acb2ba47bc64ec4f2143f32da4243))


### Bug Fixes

* **voting-round:** keep the auto-reveal countdown correct across roster and spectator changes ([#209](https://github.com/spokvulcan/poker-planning/issues/209)) ([1799036](https://github.com/spokvulcan/poker-planning/commit/1799036e2ab1da756a61e6c8b23ede4660b09a82))


### Miscellaneous

* add Convex agent AI files and guidelines ([ae6263e](https://github.com/spokvulcan/poker-planning/commit/ae6263e2792f6a0b436f2662c932e6d73cc8f93d))


### Code Refactoring

* **canvas:** own action wiring in frozen-identity modules ([#215](https://github.com/spokvulcan/poker-planning/issues/215)) ([f88e976](https://github.com/spokvulcan/poker-planning/commit/f88e97620bc9e04471a4c03c90526aa298a7fc23))
* **canvas:** single resolved-decision contract for player removal ([#213](https://github.com/spokvulcan/poker-planning/issues/213)) ([#216](https://github.com/spokvulcan/poker-planning/issues/216)) ([d7d924d](https://github.com/spokvulcan/poker-planning/commit/d7d924d420898cd07219bc9d461f1d0508ab41cb))
* **convex:** resolve no-filter-in-query warnings and type canvas node data ([#218](https://github.com/spokvulcan/poker-planning/issues/218)) ([8d41e94](https://github.com/spokvulcan/poker-planning/commit/8d41e94a1ddcb7b410fbe3f8d5bf20306158bdb7))
* **demo:** drop deprecated isDemoRoom/isBot fields (deploy 2) ([#207](https://github.com/spokvulcan/poker-planning/issues/207)) ([1847d14](https://github.com/spokvulcan/poker-planning/commit/1847d14ae2f919c7feaa51cf4ceb7621ca112e7c)), closes [#204](https://github.com/spokvulcan/poker-planning/issues/204)
* **demo:** route the demo signal through the provider seam; drop the isDemoMode prop-drill ([#214](https://github.com/spokvulcan/poker-planning/issues/214)) ([#217](https://github.com/spokvulcan/poker-planning/issues/217)) ([d95f36c](https://github.com/spokvulcan/poker-planning/commit/d95f36ca128e69a9e2a61cd1e2ddc8c3ca4fc3ad))

## [2.8.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.7.8...agilekit-v2.8.0) (2026-05-23)


### Features

* **demo:** make the Demo a fully client-side simulation (zero Convex) ([#206](https://github.com/spokvulcan/poker-planning/issues/206)) ([f21e112](https://github.com/spokvulcan/poker-planning/commit/f21e1125e36e51636d17896b144f7b1907b646c1))


### Bug Fixes

* **deps:** update security-critical dependencies for advisories ([d5d332a](https://github.com/spokvulcan/poker-planning/commit/d5d332a4666ea184d02b76df996bf9274a37aab1))
* **room:** keep removed users out of auto-join and gate creation on auth load ([aae3c00](https://github.com/spokvulcan/poker-planning/commit/aae3c00ebfe7c604c525ce051c1e5999c6302ff3))
* **room:** prevent infinite render loop in canvas and harden Escape ([d252585](https://github.com/spokvulcan/poker-planning/commit/d252585edfc5b626e472384df19678ec8de3c7ae))


### Documentation

* add product and design system documentation ([cd8ce50](https://github.com/spokvulcan/poker-planning/commit/cd8ce5016852778c3d24b94d7863fcbf0049be20))
* capture client-side Demo simulation decision ([#205](https://github.com/spokvulcan/poker-planning/issues/205)) ([09f5284](https://github.com/spokvulcan/poker-planning/commit/09f52847e1a4b7dddfbdf765694015e51bedb84a)), closes [#204](https://github.com/spokvulcan/poker-planning/issues/204)


### Miscellaneous

* **deps:** upgrade dependencies to latest ([#203](https://github.com/spokvulcan/poker-planning/issues/203)) ([588d206](https://github.com/spokvulcan/poker-planning/commit/588d206ad96a74f6fa6536b4d3930b18588ce331))
* ignore Claude Code local worktrees ([442d79d](https://github.com/spokvulcan/poker-planning/commit/442d79d97c8b710e60a1944cac8c58f3e4357ce0))


### Code Refactoring

* consolidate authorization into one pure permission decision module ([#198](https://github.com/spokvulcan/poker-planning/issues/198)) ([18c5a5c](https://github.com/spokvulcan/poker-planning/commit/18c5a5cd62e5393ada3b10e6c038ef78b5847398))
* **voting:** consolidate the voting round into one module ([#202](https://github.com/spokvulcan/poker-planning/issues/202)) ([cf2f65d](https://github.com/spokvulcan/poker-planning/commit/cf2f65d8d069963540f55283b5e636e818b6b59c))


### Tests

* **e2e:** repair Playwright suite for guest auto-join model ([1b951bd](https://github.com/spokvulcan/poker-planning/commit/1b951bd19074a90b2e447117dfed0ed4dae8d27e))

## [2.7.8](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.7.7...agilekit-v2.7.8) (2026-04-14)


### Miscellaneous

* **deps:** bump @hono/node-server from 1.19.10 to 1.19.13 ([#184](https://github.com/spokvulcan/poker-planning/issues/184)) ([6f56ef4](https://github.com/spokvulcan/poker-planning/commit/6f56ef49c2528ef0a749f8a3f95d1c2ede5be9b8))
* **deps:** bump hono from 4.12.7 to 4.12.12 ([#185](https://github.com/spokvulcan/poker-planning/issues/185)) ([0336601](https://github.com/spokvulcan/poker-planning/commit/033660192ea30a1cfa3c63b77dba616a2e3c6564))
* **deps:** bump next from 16.1.7 to 16.2.3 ([#186](https://github.com/spokvulcan/poker-planning/issues/186)) ([95e05f2](https://github.com/spokvulcan/poker-planning/commit/95e05f20fc0a2f544ceb76f142468d97b318c4e9))
* **deps:** bump vite from 7.3.1 to 7.3.2 ([#183](https://github.com/spokvulcan/poker-planning/issues/183)) ([f2c6562](https://github.com/spokvulcan/poker-planning/commit/f2c65622a6d6ff4933b5b348a7aeb60c367741e9))

## [2.7.7](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.7.6...agilekit-v2.7.7) (2026-04-04)


### Miscellaneous

* **deps:** bump defu from 6.1.4 to 6.1.6 ([#182](https://github.com/spokvulcan/poker-planning/issues/182)) ([af67cce](https://github.com/spokvulcan/poker-planning/commit/af67cce47fb2f470aa97408bdf97e907a652b054))
* **deps:** bump lodash from 4.17.23 to 4.18.1 ([#180](https://github.com/spokvulcan/poker-planning/issues/180)) ([a356263](https://github.com/spokvulcan/poker-planning/commit/a35626388856cbdce978e32bf2901188c21c5d9c))

## [2.7.6](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.7.5...agilekit-v2.7.6) (2026-04-01)


### Miscellaneous

* **deps:** bump brace-expansion ([#178](https://github.com/spokvulcan/poker-planning/issues/178)) ([958d2a5](https://github.com/spokvulcan/poker-planning/commit/958d2a5e2b7a64ebcc003983c3853c023505276c))
* **deps:** bump picomatch ([#177](https://github.com/spokvulcan/poker-planning/issues/177)) ([c5a5943](https://github.com/spokvulcan/poker-planning/commit/c5a5943727276e19b7ddf89df65b5886d688dbb9))
* **deps:** bump yaml from 2.8.2 to 2.8.3 ([#176](https://github.com/spokvulcan/poker-planning/issues/176)) ([70d1925](https://github.com/spokvulcan/poker-planning/commit/70d192525eecba499784f8eb7fc94ac5afea465f))

## [2.7.5](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.7.4...agilekit-v2.7.5) (2026-03-26)


### Miscellaneous

* **deps-dev:** bump flatted from 3.3.3 to 3.4.2 ([#173](https://github.com/spokvulcan/poker-planning/issues/173)) ([45ff435](https://github.com/spokvulcan/poker-planning/commit/45ff435c76c3f2b079c36b9ab9dbecffe8dfb0ef))
* **deps:** bump kysely from 0.28.12 to 0.28.14 ([#172](https://github.com/spokvulcan/poker-planning/issues/172)) ([594eddb](https://github.com/spokvulcan/poker-planning/commit/594eddb5245525eec620df5cb64a8ab8473e24fd))
* **deps:** bump picomatch ([#174](https://github.com/spokvulcan/poker-planning/issues/174)) ([3a161fd](https://github.com/spokvulcan/poker-planning/commit/3a161fda2617bbdb143d00b2d1820db90cbf1f9e))

## [2.7.4](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.7.3...agilekit-v2.7.4) (2026-03-18)


### Bug Fixes

* hide integrations section in demo mode to prevent auth error ([4b4e563](https://github.com/spokvulcan/poker-planning/commit/4b4e5638141fe7818a39ce03b386c1bab738535b))

## [2.7.3](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.7.2...agilekit-v2.7.3) (2026-03-18)


### Miscellaneous

* **deps:** bump kysely from 0.28.10 to 0.28.12 ([#169](https://github.com/spokvulcan/poker-planning/issues/169)) ([899a756](https://github.com/spokvulcan/poker-planning/commit/899a756d3e99e1abf5c4895c120093aa42d4cc73))
* **deps:** bump next from 16.1.6 to 16.1.7 ([#168](https://github.com/spokvulcan/poker-planning/issues/168)) ([077bfc7](https://github.com/spokvulcan/poker-planning/commit/077bfc7eb4077c32b24e6734fec2541b194d1a11))
* update GitHub URLs from INQTR to spokvulcan ([393e178](https://github.com/spokvulcan/poker-planning/commit/393e17810b25333abc8232c1d3043b7e0a14d483))

## [2.7.2](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.7.1...agilekit-v2.7.2) (2026-03-12)


### Miscellaneous

* **deps:** bump hono from 4.12.5 to 4.12.7 ([#166](https://github.com/spokvulcan/poker-planning/issues/166)) ([73cc560](https://github.com/spokvulcan/poker-planning/commit/73cc560b87e7bf0d3c56744d190600c9bae3182a))

## [2.7.1](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.7.0...agilekit-v2.7.1) (2026-03-07)


### Miscellaneous

* **deps:** bump @hono/node-server from 1.19.9 to 1.19.10 ([#163](https://github.com/spokvulcan/poker-planning/issues/163)) ([9eb4488](https://github.com/spokvulcan/poker-planning/commit/9eb44887efd959cf3f2813ab537e6679bce9b657))
* **deps:** bump express-rate-limit from 8.2.1 to 8.3.0 ([#164](https://github.com/spokvulcan/poker-planning/issues/164)) ([9d653ef](https://github.com/spokvulcan/poker-planning/commit/9d653efd30cd74cd078fe8d33f1ecd464eb92af6))
* **deps:** bump hono from 4.12.2 to 4.12.5 ([#162](https://github.com/spokvulcan/poker-planning/issues/162)) ([a632895](https://github.com/spokvulcan/poker-planning/commit/a6328959ec02ba0e60e68a0d8842025d5f37ff14))

## [2.7.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.6.0...agilekit-v2.7.0) (2026-02-27)


### Features

* add info tooltip icons to dashboard widget headers ([fc96af9](https://github.com/spokvulcan/poker-planning/commit/fc96af9926fe9d5e4d693867ea375a07011d0070))
* enhance analytics and dashboard components ([276f7d1](https://github.com/spokvulcan/poker-planning/commit/276f7d17cb4ef2ebb645a2dcfe48a0c1ba83945e))
* prepare site for Paddle domain approval ([#161](https://github.com/spokvulcan/poker-planning/issues/161)) ([c9ec303](https://github.com/spokvulcan/poker-planning/commit/c9ec303577054150a56d47f2d62cdc22a0fe5fe9))


### Bug Fixes

* redirect Jira authorize errors to dashboard settings with toast ([c926d6e](https://github.com/spokvulcan/poker-planning/commit/c926d6e0c4e01d730e12c5fef46d224ae4c5862c))
* remove unused import and escape apostrophe in SessionHistory ([b104184](https://github.com/spokvulcan/poker-planning/commit/b104184df680cb137713e86b1a2df291eebd10ad))
* update dashboard dark theme to match shadcn v4 ([98a3735](https://github.com/spokvulcan/poker-planning/commit/98a3735371f01e0f474bdfcab7879cd502b270a4))

## [2.6.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.5.0...agilekit-v2.6.0) (2026-02-27)


### Features

* add Jira Cloud integration (Epic 6) ([#158](https://github.com/spokvulcan/poker-planning/issues/158)) ([18e8549](https://github.com/spokvulcan/poker-planning/commit/18e854979721625e5a79af46ab9c0320f03dcfff))


### Miscellaneous

* **deps:** bump rollup from 4.56.0 to 4.59.0 ([#156](https://github.com/spokvulcan/poker-planning/issues/156)) ([d53c19a](https://github.com/spokvulcan/poker-planning/commit/d53c19afe17c26d78ed0b5f1f28b6629009911f2))

## [2.5.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.4.0...agilekit-v2.5.0) (2026-02-26)


### Features

* add animated feature cards to features page ([b2e4b3f](https://github.com/spokvulcan/poker-planning/commit/b2e4b3f9a967c444e0dc36e27305b33dcce1c49c))


### Documentation

* Pro tier implementation plan and specs ([#155](https://github.com/spokvulcan/poker-planning/issues/155)) ([621b65d](https://github.com/spokvulcan/poker-planning/commit/621b65dd776e46451136187251ac4fcda7ba3201))


### Miscellaneous

* **deps:** bump hono from 4.12.0 to 4.12.2 ([#154](https://github.com/spokvulcan/poker-planning/issues/154)) ([eb0719b](https://github.com/spokvulcan/poker-planning/commit/eb0719b7866876ebc79623ffa75ac4f0e4cf2f84))
* **deps:** bump minimatch ([#152](https://github.com/spokvulcan/poker-planning/issues/152)) ([b57fc11](https://github.com/spokvulcan/poker-planning/commit/b57fc118bd65c07dfc10c27499f000c2f7af00a0))

## [2.4.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.3.1...agilekit-v2.4.0) (2026-02-24)


### Features

* add room permissions and ownership system ([#150](https://github.com/spokvulcan/poker-planning/issues/150)) ([b758a82](https://github.com/spokvulcan/poker-planning/commit/b758a8227c121ba8bf1463b722752febfa5f70e2))

## [2.3.1](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.3.0...agilekit-v2.3.1) (2026-02-24)


### Bug Fixes

* enforce auth and room membership on all mutations ([#148](https://github.com/spokvulcan/poker-planning/issues/148)) ([9a3a890](https://github.com/spokvulcan/poker-planning/commit/9a3a89028d13471bee1a47f12e8ee32a978a990e))

## [2.3.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.2.0...agilekit-v2.3.0) (2026-02-23)


### Features

* add permanent accounts (Google OAuth + email magic link) ([#146](https://github.com/spokvulcan/poker-planning/issues/146)) ([17eff9c](https://github.com/spokvulcan/poker-planning/commit/17eff9c140ba1f82cf9a543667303b79372a870b))

## [2.2.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.1.2...agilekit-v2.2.0) (2026-02-23)


### Features

* early access dashboard for session insights ([#137](https://github.com/spokvulcan/poker-planning/issues/137)) ([e2f963e](https://github.com/spokvulcan/poker-planning/commit/e2f963e1914ad4401254927934f245070476fbc5))


### Miscellaneous

* **deps:** bump ajv ([#145](https://github.com/spokvulcan/poker-planning/issues/145)) ([a782df6](https://github.com/spokvulcan/poker-planning/commit/a782df646cfa577dfc7090cebe35c6a93752ba85))
* **deps:** bump hono from 4.11.7 to 4.12.0 ([#143](https://github.com/spokvulcan/poker-planning/issues/143)) ([6a2f861](https://github.com/spokvulcan/poker-planning/commit/6a2f8611aec6b6faf92facd194d0b3c4d4e2c11b))

## [2.1.2](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.1.1...agilekit-v2.1.2) (2026-02-19)


### Miscellaneous

* **deps:** bump @isaacs/brace-expansion from 5.0.0 to 5.0.1 ([#138](https://github.com/spokvulcan/poker-planning/issues/138)) ([7c71eb3](https://github.com/spokvulcan/poker-planning/commit/7c71eb3dc343b6b8cbab26dad306f239d04a344d))
* **deps:** bump @modelcontextprotocol/sdk from 1.25.2 to 1.26.0 ([#140](https://github.com/spokvulcan/poker-planning/issues/140)) ([cdc0297](https://github.com/spokvulcan/poker-planning/commit/cdc02977b8296cc2af4a5b86a23fcbc1a2baefb2))
* **deps:** bump qs from 6.14.1 to 6.14.2 ([#141](https://github.com/spokvulcan/poker-planning/issues/141)) ([05cb8ba](https://github.com/spokvulcan/poker-planning/commit/05cb8ba7e825c15001b6aa9912ce9f759133d296))

## [2.1.1](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.1.0...agilekit-v2.1.1) (2026-01-28)


### Bug Fixes

* navbar layout stability and page spacing improvements ([#136](https://github.com/spokvulcan/poker-planning/issues/136)) ([05ddeca](https://github.com/spokvulcan/poker-planning/commit/05ddeca3df612c7b22468599a7d294c0574bdae6))


### Documentation

* add agile estimation techniques comparison article ([#131](https://github.com/spokvulcan/poker-planning/issues/131)) ([ef6620a](https://github.com/spokvulcan/poker-planning/commit/ef6620a11a05231891ca8e228af312bfa8e9621b))


### Miscellaneous

* **deps:** bump hono from 4.11.4 to 4.11.7 ([#130](https://github.com/spokvulcan/poker-planning/issues/130)) ([83946bd](https://github.com/spokvulcan/poker-planning/commit/83946bd204091de8ab1dd0dd7d9b8b33c684c1bb))
* **deps:** bump next from 16.1.4 to 16.1.6 ([#134](https://github.com/spokvulcan/poker-planning/issues/134)) ([1f8c5b4](https://github.com/spokvulcan/poker-planning/commit/1f8c5b48fae28d6c87ce81d8110dfe8dc5595885))


### Code Refactoring

* **auth:** use useConvexAuth and remove roomUser state ([#135](https://github.com/spokvulcan/poker-planning/issues/135)) ([8cd329b](https://github.com/spokvulcan/poker-planning/commit/8cd329b5165fa86ecf8a2eb8204aa9849a08f98b))

## [2.1.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v2.0.0...agilekit-v2.1.0) (2026-01-26)


### Features

* improve demo experience with guided tour and light mode support ([#129](https://github.com/spokvulcan/poker-planning/issues/129)) ([29a6ef7](https://github.com/spokvulcan/poker-planning/commit/29a6ef738fe818102f84a427d3bfdc58a1f15e28))


### Documentation

* update Terms and Privacy pages for Paddle verification ([#127](https://github.com/spokvulcan/poker-planning/issues/127)) ([332da5f](https://github.com/spokvulcan/poker-planning/commit/332da5f2b4d3e97affa117aba72c3925870440e7))

## [2.0.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v1.1.1...agilekit-v2.0.0) (2026-01-25)


### ⚠ BREAKING CHANGES

* users table schema changed, requires migration

### Features

* add real-time user presence with avatar indicators ([#124](https://github.com/spokvulcan/poker-planning/issues/124)) ([dbcb9fe](https://github.com/spokvulcan/poker-planning/commit/dbcb9fedac5fb38094963f60fe84606c58bf7568))
* auto-detect Vercel preview URLs for site config ([7de6f11](https://github.com/spokvulcan/poker-planning/commit/7de6f118e82dd70d34d1e4cf4e70a1b2fad4c50b))
* implement BetterAuth with anonymous sessions and improve spectator mode ([#122](https://github.com/spokvulcan/poker-planning/issues/122)) ([10764d4](https://github.com/spokvulcan/poker-planning/commit/10764d48607fef80573e56bfbacf193dfe68484f))


### Bug Fixes

* allow Vercel preview URLs in BetterAuth trusted origins ([70f971d](https://github.com/spokvulcan/poker-planning/commit/70f971db67bb96a42a6528dd315b2b3ce8a58d56))


### Code Refactoring

* generate voting cards client-side instead of storing in DB ([#125](https://github.com/spokvulcan/poker-planning/issues/125)) ([647eb2f](https://github.com/spokvulcan/poker-planning/commit/647eb2f38e429f4f3c09a8fc5ff89b9bbaac622c))
* remove unused schema elements ([#126](https://github.com/spokvulcan/poker-planning/issues/126)) ([bd01461](https://github.com/spokvulcan/poker-planning/commit/bd014614adc4560fa9e495c736103b4c2df67b8c))

## [1.1.1](https://github.com/spokvulcan/poker-planning/compare/agilekit-v1.1.0...agilekit-v1.1.1) (2026-01-24)


### Bug Fixes

* improve ResultsNode distribution bar visibility in dark mode ([e144fee](https://github.com/spokvulcan/poker-planning/commit/e144fee770197fce3dc5c75e61e5fb0af8c8e053))

## [1.1.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v1.0.0...agilekit-v1.1.0) (2026-01-24)


### Features

* add changelog page and version badge to hero ([#120](https://github.com/spokvulcan/poker-planning/issues/120)) ([abaf31d](https://github.com/spokvulcan/poker-planning/commit/abaf31d60ce56f131ee79c79fd35d81fcf76189e))
* replace sticky header with floating navbar design ([#119](https://github.com/spokvulcan/poker-planning/issues/119)) ([783331e](https://github.com/spokvulcan/poker-planning/commit/783331e9e77ab382d4477645d49175b1be46907d))


### Miscellaneous

* remove bootstrap config after first release ([6371ac2](https://github.com/spokvulcan/poker-planning/commit/6371ac205aafa675c059e25b46bc7ccdc5c774a9))

## [1.0.0](https://github.com/spokvulcan/poker-planning/compare/agilekit-v1.0.0...agilekit-v1.0.0) (2026-01-24)


### Features

* account management ([1321400](https://github.com/spokvulcan/poker-planning/commit/1321400a89db4cd43bf758c767a9ab305b58418a))
* account menu ([035e7d4](https://github.com/spokvulcan/poker-planning/commit/035e7d43be65b37c87c67678b75e5b8266d2dad2))
* add About page and create reusable Header component ([7eb2f5a](https://github.com/spokvulcan/poker-planning/commit/7eb2f5a5ec182b620a8d184ecd90114107d3c2a1))
* add Agreement calculation and remove useless info ([0fe3444](https://github.com/spokvulcan/poker-planning/commit/0fe34442c7fb264bbd6f16694da7c5abd2c3df1c))
* add apollo client ([385b8f9](https://github.com/spokvulcan/poker-planning/commit/385b8f982dc397f986b3e2e7d8e031e160e648fa))
* add auto-complete voting with countdown ([#88](https://github.com/spokvulcan/poker-planning/issues/88)) ([f102b92](https://github.com/spokvulcan/poker-planning/commit/f102b923af89cc33d7e4dc511d60ee0ae809f813))
* add base PageLayout and Header components ([0560c1a](https://github.com/spokvulcan/poker-planning/commit/0560c1ab0b6ef4d55ae4e1a974d61817986e8ecb))
* add buttons for table control ([522555c](https://github.com/spokvulcan/poker-planning/commit/522555c8af4031d339659bd55e9b65c8e1282ad3))
* add convenience script to start development servers ([f7d8db4](https://github.com/spokvulcan/poker-planning/commit/f7d8db46b1dd336f2906bad6ee4a427381e053e8))
* add CreateUserDialog ([4cecc52](https://github.com/spokvulcan/poker-planning/commit/4cecc52221a5beb109ac4e73cfcdf68c511593fc))
* add dedicated room creation page with voting scale selection ([#105](https://github.com/spokvulcan/poker-planning/issues/105)) ([858e88f](https://github.com/spokvulcan/poker-planning/commit/858e88fdcda39b4fc77146b60c761c636189c326))
* add empty theme and cleanup project ([60313b9](https://github.com/spokvulcan/poker-planning/commit/60313b93373a5159805044d412363eee0f933229))
* add GitHub Actions CI workflow ([#70](https://github.com/spokvulcan/poker-planning/issues/70)) ([d715cb0](https://github.com/spokvulcan/poker-planning/commit/d715cb0c89117cb25d18ba3ee105f41444e3156e))
* add google analytics ([55a8cd3](https://github.com/spokvulcan/poker-planning/commit/55a8cd3f7ff4e06c734b7b9066a7497bba0cdad4))
* add Google Analytics 4 with production-only loading ([#101](https://github.com/spokvulcan/poker-planning/issues/101)) ([aff8985](https://github.com/spokvulcan/poker-planning/commit/aff89853661bdd6a95141d22afff92eff2628ec3))
* add in memory storage and create_room and create_user mutations ([01e24b9](https://github.com/spokvulcan/poker-planning/commit/01e24b90a5edc9a0b5280c99ccefbe05e36fcf83))
* add issues panel with vote statistics and CSV export ([#106](https://github.com/spokvulcan/poker-planning/issues/106)) ([c8918f3](https://github.com/spokvulcan/poker-planning/commit/c8918f386641edb8d9fd56eb70515126cd5d70ff))
* add link to home page in header ([db26903](https://github.com/spokvulcan/poker-planning/commit/db269037d1b66fc84088d6c52e2e0142ab066320))
* add MDX blog with overreacted.io-style implementation ([#102](https://github.com/spokvulcan/poker-planning/issues/102)) ([35fca94](https://github.com/spokvulcan/poker-planning/commit/35fca947c3b62578a0f42dbd684c77d5015a066a))
* add mobile-optimized navigation for room page ([#100](https://github.com/spokvulcan/poker-planning/issues/100)) ([78267f8](https://github.com/spokvulcan/poker-planning/commit/78267f87351ede0053a95664f52ec906d09b5b69))
* add modern About page with dynamic GitHub stats ([#73](https://github.com/spokvulcan/poker-planning/issues/73)) ([61fc4b0](https://github.com/spokvulcan/poker-planning/commit/61fc4b0bda874823990a4d3a57b815a4f7e7d655))
* add mui ([b049149](https://github.com/spokvulcan/poker-planning/commit/b049149b9d4efefbfe6c47375c5dc884325e4e81))
* add mutations show_cards and reset_game ([8ce446c](https://github.com/spokvulcan/poker-planning/commit/8ce446cb846159dad35d370a8dc9e2223081b4e9))
* add navigation menu to header with active state highlighting ([d9091c0](https://github.com/spokvulcan/poker-planning/commit/d9091c0f404cd30ee57b519f50b93bf83597eb73))
* add note nodes with selection feedback and delete protection ([#109](https://github.com/spokvulcan/poker-planning/issues/109)) ([fcca0b8](https://github.com/spokvulcan/poker-planning/commit/fcca0b83ef288c04a48d38dbc396dc698495719f))
* add press enter handler for username TextField and add some error toasts ([a4b8f1b](https://github.com/spokvulcan/poker-planning/commit/a4b8f1b3b5b4fb49f4636b4cdc54e6795c8792b2))
* add Privacy Policy and Terms of Service pages ([4c52f63](https://github.com/spokvulcan/poker-planning/commit/4c52f638f2553b0cd9f8bf54de7f4126482788cb))
* add React Compiler and code formatting updates ([4e07ffe](https://github.com/spokvulcan/poker-planning/commit/4e07ffec6aab03c31c18d3020cd661807f3184c5))
* add react-router-dom and RoomPage ([30db106](https://github.com/spokvulcan/poker-planning/commit/30db106293dd4cec80c363613e6558673f4a2988))
* add room settings panel with user management ([#90](https://github.com/spokvulcan/poker-planning/issues/90)) ([fe9c79c](https://github.com/spokvulcan/poker-planning/commit/fe9c79cc81b56e994ba556492dbe751d95dfad4e))
* add settings for server ([7984684](https://github.com/spokvulcan/poker-planning/commit/79846845addd32ad5741c47cfdb9e9fb66fa6618))
* add story points vs hours blog article and footnote citations ([#104](https://github.com/spokvulcan/poker-planning/issues/104)) ([4bc27a0](https://github.com/spokvulcan/poker-planning/commit/4bc27a0cac73f7750f7bad3b04a847e12f3680eb))
* add Terms of Service and Privacy Policy pages ([#74](https://github.com/spokvulcan/poker-planning/issues/74)) ([b8f4ee8](https://github.com/spokvulcan/poker-planning/commit/b8f4ee88e91f88d6612832f9ce40980c056d412b))
* add theme mode toggle ([ed956ee](https://github.com/spokvulcan/poker-planning/commit/ed956ee186e2cadc31f9dfaee7c15e52c45710fa))
* add tooltip for user avatars ([239ad47](https://github.com/spokvulcan/poker-planning/commit/239ad4774c120885c6b72522c095550d49f01518))
* add useKeyboardControls hook ([8e1c30c](https://github.com/spokvulcan/poker-planning/commit/8e1c30ce8fbd478bb1e3dd1dc1751ce19f5d7cc2))
* auth provider for persist user state in localstorage ([8c4a8dd](https://github.com/spokvulcan/poker-planning/commit/8c4a8dd855da8eba6310c5768ae35125f78ee831))
* basic Card styles ([885eb74](https://github.com/spokvulcan/poker-planning/commit/885eb7491940f48d5c66391a3aa0668d9ade8f29))
* Canvas Room redesign with enhanced UI and advanced voting analytics ([#75](https://github.com/spokvulcan/poker-planning/issues/75)) ([7bc26f3](https://github.com/spokvulcan/poker-planning/commit/7bc26f30d691c74d13fda2de25e8098e6d7bbbb2))
* create base home page ([2ed76ae](https://github.com/spokvulcan/poker-planning/commit/2ed76ae40d63e2b1fbcb4aad02f7837ff483716b))
* dark theme for new home page ([9422071](https://github.com/spokvulcan/poker-planning/commit/9422071a45d3d864c4fea61d9c19d21c41a573b3))
* display users list in room ([064fdc5](https://github.com/spokvulcan/poker-planning/commit/064fdc518cbb984995f21c97cf23871583ee3a1d))
* edit user ([f2c114c](https://github.com/spokvulcan/poker-planning/commit/f2c114cc374957d0c3a3d0d46a6a19392c1bffd4))
* enhance demo room functionality with new voting mechanics ([c59d9a9](https://github.com/spokvulcan/poker-planning/commit/c59d9a9e5fb769d629a7d7c30fcb4d2c836c0f74))
* enhance homepage with new AppPreview and Testimonials components ([2e3d5ca](https://github.com/spokvulcan/poker-planning/commit/2e3d5caebe4dbfb77180f049536e5f45dd3c1796))
* enhance UI component management and integrate new features ([a6e5bde](https://github.com/spokvulcan/poker-planning/commit/a6e5bde6b1e2c4c086fa4ba08b2f63553a319f47))
* error notification if some response contains error from server ([7c28054](https://github.com/spokvulcan/poker-planning/commit/7c28054090104ec0e838e104bba9725437adc3c4))
* fix and improve NotFoundPage ([92051d3](https://github.com/spokvulcan/poker-planning/commit/92051d3d7f16a760eac4b1e2fdd7231e646cfc25))
* footer ([20e674c](https://github.com/spokvulcan/poker-planning/commit/20e674cf1e2ea854b804f2ae019d3183592b821a))
* handle state when game over and some styles improvement ([152fdca](https://github.com/spokvulcan/poker-planning/commit/152fdca9c0f568cfbafaaf4459b745c30220a775))
* handle state when game over and some styles improvement ([252257a](https://github.com/spokvulcan/poker-planning/commit/252257a72f86b056f595e44f44285884899be45b))
* header for room and made some small nice improvements ([91ab5bb](https://github.com/spokvulcan/poker-planning/commit/91ab5bb4c9d94f0dbcec895c11b07a6013402b47))
* hide selected cards ([81c906f](https://github.com/spokvulcan/poker-planning/commit/81c906f98ce4011ec903f1206cdf22a7b55c9d36))
* implement comprehensive SEO optimization ([3248f0a](https://github.com/spokvulcan/poker-planning/commit/3248f0a5470f9aad4ea199afaa2e2bb9ac463e10))
* implement demo room functionality with automated bot voting ([fce71e1](https://github.com/spokvulcan/poker-planning/commit/fce71e1b42ad08d7374343813646c764a69e17f5))
* implement invite link copied to clipboard and small improvements ([3d27112](https://github.com/spokvulcan/poker-planning/commit/3d27112c6c28ec3c74413432d122c108d8415fac))
* implement voting timer with real-time synchronization ([0749732](https://github.com/spokvulcan/poker-planning/commit/07497322c972a420c120000764c40995658b6bab))
* improve NotFoundPage ([ce69175](https://github.com/spokvulcan/poker-planning/commit/ce69175eae6cfbdd0e35d7afdbf91a18ab635e00))
* integrate @vercel/speed-insights for performance monitoring ([0183086](https://github.com/spokvulcan/poker-planning/commit/01830867610b9780b9624563c1d6bf70a990417c))
* integrate Playwright for end-to-end testing and enhance UI accessibility ([c440a61](https://github.com/spokvulcan/poker-planning/commit/c440a61feba49d8aa69876ab54bc3431d0877ef5))
* introduce OODA loop agents for decision-making process ([5cbcc14](https://github.com/spokvulcan/poker-planning/commit/5cbcc142098773546de4ca1250a9298ab0d516d6))
* introduce semantic design tokens for dark mode ([#94](https://github.com/spokvulcan/poker-planning/issues/94)) ([8d9adfb](https://github.com/spokvulcan/poker-planning/commit/8d9adfb826a7feea098feffb48c381e9daddf4df))
* join_room mutation and small refactor ([e395324](https://github.com/spokvulcan/poker-planning/commit/e39532402bbf8183d3f7eee9b237461744964fda))
* Keyboard controls ([dce0371](https://github.com/spokvulcan/poker-planning/commit/dce0371b1186ed3b125d6afd9010336241da9494))
* make the nextjs and convex a main implementation ([fb1d5b5](https://github.com/spokvulcan/poker-planning/commit/fb1d5b54ed189d5d62e7f275758aaf833bd99e77))
* migrate more components to shadcn ([f6a65b1](https://github.com/spokvulcan/poker-planning/commit/f6a65b126ce2426490c62332534004ef614c003c))
* migration to the next js and convex ([ac45778](https://github.com/spokvulcan/poker-planning/commit/ac457788b776b7a1d72ddffd290ac5f6c2c44afb))
* move ConfirmationDialog to shadcn ui ([62e0c1a](https://github.com/spokvulcan/poker-planning/commit/62e0c1aa7b0601266ef0892c28548f5fdb4ae644))
* move to shadcn a few components ([2108b74](https://github.com/spokvulcan/poker-planning/commit/2108b7424f5c816efb82aee7844d79736da67679))
* new home page design ([3ef071f](https://github.com/spokvulcan/poker-planning/commit/3ef071f2443e1860b6e02abbd9f26b6002ecb1ee))
* new home page design ([8baa4f6](https://github.com/spokvulcan/poker-planning/commit/8baa4f697bb541333b3b8fbd354c34d2e9e589e0))
* optimize Convex database schema and fix N+1 query issues ([61e50e3](https://github.com/spokvulcan/poker-planning/commit/61e50e3b0d21bc77bbf22e166649ef2d620750ff))
* overhaul About page with new layout and core values emphasis ([f0152b3](https://github.com/spokvulcan/poker-planning/commit/f0152b3af3446413ebd34093388510623236e91a))
* pick card ([2723ac0](https://github.com/spokvulcan/poker-planning/commit/2723ac0ddfe8b8d4cfb299aa5bd353b0d97d5c61))
* port Features page from React to Next.js ([e855775](https://github.com/spokvulcan/poker-planning/commit/e855775c455f89ca6c3dcdadd6a38fce1947258f))
* query user_rooms ([5d2097e](https://github.com/spokvulcan/poker-planning/commit/5d2097ebace9185a8cb743396281797bd9b2adcf))
* redesign homepage for improved dark theme aesthetics ([#91](https://github.com/spokvulcan/poker-planning/issues/91)) ([aaa5557](https://github.com/spokvulcan/poker-planning/commit/aaa5557216c83a2989bf95f2a2f6ea81fef4b951))
* Redesign homepage sections with modern UI ([#71](https://github.com/spokvulcan/poker-planning/issues/71)) ([421a979](https://github.com/spokvulcan/poker-planning/commit/421a9797c9df80d99775129cc77ae97d22b2d3db))
* remove user from room via player node selection and delete key ([#110](https://github.com/spokvulcan/poker-planning/issues/110)) ([665827b](https://github.com/spokvulcan/poker-planning/commit/665827b7ac208b049b9e12be9a88ec47734b66e4))
* rename call to action button and update og:image ([921fc1d](https://github.com/spokvulcan/poker-planning/commit/921fc1d12d5e4bb557ba43d2efa5ac98c6fb7162))
* revamp features page with enhanced UI and new feature descriptions ([0e3a1aa](https://github.com/spokvulcan/poker-planning/commit/0e3a1aa99f2d111f0f94aab26f3bfb06e31ef794))
* Room and Player components ([0243051](https://github.com/spokvulcan/poker-planning/commit/0243051dcc38eff205d6488721230731ea463b18))
* **seo:** optimize homepage for search engine visibility ([#98](https://github.com/spokvulcan/poker-planning/issues/98)) ([d93f428](https://github.com/spokvulcan/poker-planning/commit/d93f428667d7f5f7811f61e41aacfe849a1e6dad))
* setup graphql-codegen and add cors middleware ([d4253dc](https://github.com/spokvulcan/poker-planning/commit/d4253dc034fd2f0c783d9d6ed8ec995b44fdc46e))
* setup server ([3c52040](https://github.com/spokvulcan/poker-planning/commit/3c520407fcb6a09d2fe8309a2b4d85ab465af591))
* setup web client ([a5e5e1e](https://github.com/spokvulcan/poker-planning/commit/a5e5e1e5150261950bd01cc29e69c8a253a0c81a))
* setup web server and base graphql schema ([b4041e3](https://github.com/spokvulcan/poker-planning/commit/b4041e36c56f6eaada670d6e6a932929fb011a70))
* setup ws conention for subscription room ([5c3afe0](https://github.com/spokvulcan/poker-planning/commit/5c3afe0bd2d7a772b4371e972da38338be0439ca))
* simplify PlayerNode to card-centric design with emoji vote status ([#95](https://github.com/spokvulcan/poker-planning/issues/95)) ([121e4e6](https://github.com/spokvulcan/poker-planning/commit/121e4e63015324be796f4e659e0d9e028b998bd5))
* simplify ResultsNode to match TimerNode design ([#99](https://github.com/spokvulcan/poker-planning/issues/99)) ([a4f5d75](https://github.com/spokvulcan/poker-planning/commit/a4f5d75b2cbc36f57049cc45fafaf182df99ea2e))
* start new game confirmation ([07ca823](https://github.com/spokvulcan/poker-planning/commit/07ca823d6b0a5a3b129cf0bdd71021f9ba5dd2a6))
* start new game confirmation ([939542a](https://github.com/spokvulcan/poker-planning/commit/939542a744350d6ac8c1b2d5b39c8fe54243bab4))
* subscription room add filter by  room id ([a77ef99](https://github.com/spokvulcan/poker-planning/commit/a77ef99a0d0e65b9ab0cbd1d0e4c673633bb59cb))
* Table component ([1db0cc0](https://github.com/spokvulcan/poker-planning/commit/1db0cc0355f092a8b7f30a2aad49a1efc2cdf011))
* table control ([114d9ac](https://github.com/spokvulcan/poker-planning/commit/114d9ac6bd7032247e0f4b76ec072ce64ae1319d))
* **table:** place players around and make table responsive ([476a85b](https://github.com/spokvulcan/poker-planning/commit/476a85b3075aa9bf1521f5f365bd2611102c8a00))
* try simple broker ([fc7fcfb](https://github.com/spokvulcan/poker-planning/commit/fc7fcfb407f4c6cd7417865e1bc7a38268329cfa))
* update home page text ([8dfee8b](https://github.com/spokvulcan/poker-planning/commit/8dfee8bde8d5b9f49f160ccd632e78e9723bbe26))
* update logo and theme colors ([99059c9](https://github.com/spokvulcan/poker-planning/commit/99059c985430fc9bc1e7cbaa0fc0ddd05e3bb4c6))
* update README file ([1086d5d](https://github.com/spokvulcan/poker-planning/commit/1086d5d06c36c908f2a1d97eef5ad1dea57be6c8))
* update spec.yaml for clien ([f2b43bb](https://github.com/spokvulcan/poker-planning/commit/f2b43bb39060c969f83db8917e533132295b4fbf))
* update tests inside CreateUserDialog and EditUserDialog components ([28c7fe4](https://github.com/spokvulcan/poker-planning/commit/28c7fe4d4a99fbdf63cbcf04c0f40787e6afd554))
* user form and createUserMutation ([af068f2](https://github.com/spokvulcan/poker-planning/commit/af068f26b2665efe1abf29d482e11aa6b13f165c))
* user logout ([3f26369](https://github.com/spokvulcan/poker-planning/commit/3f26369911c73c05d938299a3941ff83a5adeaa3))
* vote distribution chart ([b69a28c](https://github.com/spokvulcan/poker-planning/commit/b69a28c3a43325ff1113ce1a2102981166fa050e))
* We stand with Ukraine ([2f3683b](https://github.com/spokvulcan/poker-planning/commit/2f3683bcf6ada7292303820ad6e18604d90c9c41))
* **wip:** new home page and move to tailwindcss ([a1c84bf](https://github.com/spokvulcan/poker-planning/commit/a1c84bfce92cc2287709d8ff282479dd10a5d5c1))


### Bug Fixes

* adjust component order in HomeContent ([2d5983f](https://github.com/spokvulcan/poker-planning/commit/2d5983f6246574edfe6678d8341de00836f829ad))
* adjust padding in AppPreview component for improved layout consistency ([48286b4](https://github.com/spokvulcan/poker-planning/commit/48286b4d5484e15db5248ea1968ad2640449da80))
* constrain Node.js version to avoid v23 compatibility issues ([#76](https://github.com/spokvulcan/poker-planning/issues/76)) ([ffc5c36](https://github.com/spokvulcan/poker-planning/commit/ffc5c3670dcad777b3f6ba699266503ebfe38d9e))
* env vars on production ([dd72bc0](https://github.com/spokvulcan/poker-planning/commit/dd72bc036591d0633b3edf40e34775bfaf80c8dd))
* env vars on production ([238095e](https://github.com/spokvulcan/poker-planning/commit/238095ec07ae745fa08369a67b81208360ed2ac7))
* footer styles ([6e66a5a](https://github.com/spokvulcan/poker-planning/commit/6e66a5a7e2fe7a390362c96efaa116e2efe3825c))
* improve join room form UX and password manager compatibility ([6d90bf6](https://github.com/spokvulcan/poker-planning/commit/6d90bf6b8691bcc29298243491e4c5f80233a0d7))
* move auto-reveal to server-side scheduler to prevent OCC conflicts ([#113](https://github.com/spokvulcan/poker-planning/issues/113)) ([44b8caa](https://github.com/spokvulcan/poker-planning/commit/44b8caa32d3a6710913710bbdb2b0354bf6105ff))
* remove blog opengraph-image to resolve 5xx errors ([#114](https://github.com/spokvulcan/poker-planning/issues/114)) ([91ab0d1](https://github.com/spokvulcan/poker-planning/commit/91ab0d1d7fe8a2bccf40d36d31ab628bb25b80b4))
* remove cors settings ([0fdbbde](https://github.com/spokvulcan/poker-planning/commit/0fdbbdee0a5b97f4f8b44da369d971ce763577d4))
* resolve TypeScript and ESLint errors ([1c35c5e](https://github.com/spokvulcan/poker-planning/commit/1c35c5ebe02088d92b4b009f010862ec2c90754e))
* scrolls on home page ([8ab3156](https://github.com/spokvulcan/poker-planning/commit/8ab3156e7023292a7c0b41f0eb13b12b9a0023f3))
* spacing on sides of table ([0aa4cd3](https://github.com/spokvulcan/poker-planning/commit/0aa4cd3fa11edb07628bdca0435c84c95ce3fbe7))


### Performance Improvements

* optimize room canvas callbacks with refs pattern ([#112](https://github.com/spokvulcan/poker-planning/issues/112)) ([c033e45](https://github.com/spokvulcan/poker-planning/commit/c033e457721c7afaa592a7ed6943d9a10e3bbf9c))


### Documentation

* improve CLAUDE.md with architecture patterns and testing guidance ([682d1db](https://github.com/spokvulcan/poker-planning/commit/682d1db6f65a72e46bafd36feeae48fa6f883a39))
* optimize README for SEO and GitHub discoverability ([#97](https://github.com/spokvulcan/poker-planning/issues/97)) ([7603d92](https://github.com/spokvulcan/poker-planning/commit/7603d9264902769504d3b01c857c017bb8b4bf8a))
* update README to remove CI badge and enhance clarity ([b1c0d9f](https://github.com/spokvulcan/poker-planning/commit/b1c0d9f0fe0cd8287325faafa76c804e8a6aec98))


### Miscellaneous

* add catchall_document to spec.yaml ([900b10b](https://github.com/spokvulcan/poker-planning/commit/900b10b6c2e964654f0637dfe640999f843ebf79))
* add emoji ([d8a7176](https://github.com/spokvulcan/poker-planning/commit/d8a717636d9364a391699249426a25790955581d))
* add emoji ([f3778cc](https://github.com/spokvulcan/poker-planning/commit/f3778cc4f4bd25cdae15eeb027a8fb7ca62d1c5a))
* add more emoji to README.md ([820d083](https://github.com/spokvulcan/poker-planning/commit/820d08351ca293223d6a00125080a2871dbcddca))
* add new allowed origin and update spec.yaml ([e964e5e](https://github.com/spokvulcan/poker-planning/commit/e964e5ee1cf3d9d0115d1cfbdd82d323cf702aae))
* add react emoji ([c4f540c](https://github.com/spokvulcan/poker-planning/commit/c4f540c6ace3a6dfb90baf88ed9ac028d360c244))
* add README.md with project description and Getting Started ([8b170ed](https://github.com/spokvulcan/poker-planning/commit/8b170ed01e017fd182daeddc020c33040ae5b6ca))
* add todo section to readme ([c6b05ed](https://github.com/spokvulcan/poker-planning/commit/c6b05ed6811307c575c66cce0d6af3aaa212821e))
* add ts emoji ([a1eb092](https://github.com/spokvulcan/poker-planning/commit/a1eb092c3e7e7a4c6520ab2d66bf76f77e7ba9a0))
* and env var GOOGLE_ANALYTICS_ID and  inject Google Analytics script only in production ([10c00c8](https://github.com/spokvulcan/poker-planning/commit/10c00c8077147d99d7705c1cc29580d6f495c308))
* bump client dependencies ([b2e393d](https://github.com/spokvulcan/poker-planning/commit/b2e393d2aec00615ffb4d4f0e9f5ba6a6441f22b))
* bump server dependencies ([a3bf084](https://github.com/spokvulcan/poker-planning/commit/a3bf084e271bdf751e30b1d7de2d915faac2bc4a))
* cleanup ([f8ea1f9](https://github.com/spokvulcan/poker-planning/commit/f8ea1f929598b57947273466f0455f7d97531850))
* create CODE_OF_CONDUCT.md ([6b87fa5](https://github.com/spokvulcan/poker-planning/commit/6b87fa5fb90ec4f104b19b6ae8f639238f5b6545))
* delete old implementation ([927deaf](https://github.com/spokvulcan/poker-planning/commit/927deaf86af43445ca99bd749645de0fe90240f6))
* **deps-dev:** bump vite from 6.2.2 to 6.2.4 in /client ([#59](https://github.com/spokvulcan/poker-planning/issues/59)) ([c35dd23](https://github.com/spokvulcan/poker-planning/commit/c35dd231ca1fcdebbcfdaa2ed80e3592c3310177))
* **deps:** bump @modelcontextprotocol/sdk from 1.25.1 to 1.25.2 ([#103](https://github.com/spokvulcan/poker-planning/issues/103)) ([b153148](https://github.com/spokvulcan/poker-planning/commit/b153148967a49c33125a645a836fd500f0577821))
* **deps:** bump diff from 8.0.2 to 8.0.3 ([#111](https://github.com/spokvulcan/poker-planning/issues/111)) ([b9449f6](https://github.com/spokvulcan/poker-planning/commit/b9449f69fc645df7732967a683cf57f44598de55))
* **deps:** bump hono from 4.11.3 to 4.11.4 ([#108](https://github.com/spokvulcan/poker-planning/issues/108)) ([e7a3c5f](https://github.com/spokvulcan/poker-planning/commit/e7a3c5fee4b81e6e396d1d7de33c75354c7bd719))
* **deps:** bump lodash from 4.17.21 to 4.17.23 ([#115](https://github.com/spokvulcan/poker-planning/issues/115)) ([aa7ae01](https://github.com/spokvulcan/poker-planning/commit/aa7ae016f7c338ec1bda01932b0a13f45304f417))
* **deps:** bump qs from 6.14.0 to 6.14.1 ([#92](https://github.com/spokvulcan/poker-planning/issues/92)) ([505d3d8](https://github.com/spokvulcan/poker-planning/commit/505d3d8e107a7ec46ad70383e53efb6b57404245))
* **deps:** update client dependencies ([3e3a757](https://github.com/spokvulcan/poker-planning/commit/3e3a757027f213b52903f981c85fcab7b8778972))
* drop engines requirements ([5d1a65b](https://github.com/spokvulcan/poker-planning/commit/5d1a65b323fe54cc9361e9d00047ab151420d2f0))
* fix clippy warnings ([21a9fde](https://github.com/spokvulcan/poker-planning/commit/21a9fde5b9633f28ac7e020ec25ef8c14394ee5e))
* fix eslint and eslint errors ([eb66605](https://github.com/spokvulcan/poker-planning/commit/eb66605f746b36fb13808b40605f969a23906052))
* improve Deck styles ([aebeadd](https://github.com/spokvulcan/poker-planning/commit/aebeadd6ae74b5a48a21ba6cab7a3f55346d7f59))
* issue templates ([4cae3bc](https://github.com/spokvulcan/poker-planning/commit/4cae3bc4eb9930197373293ee3937aaf96d08180))
* issue templates ([62a546a](https://github.com/spokvulcan/poker-planning/commit/62a546a7f706f89953bbe08c383945eeaf37669e))
* license ([d6b5fd9](https://github.com/spokvulcan/poker-planning/commit/d6b5fd9daa3d1540ef4a5a8424f9ef4070552ea5))
* license ([c7f9078](https://github.com/spokvulcan/poker-planning/commit/c7f9078885074b0f3a899f0c0818d42ea83b6d26))
* make picking card more smooth and not depends on internet connection 🏃‍♂️ ([4e1755e](https://github.com/spokvulcan/poker-planning/commit/4e1755ebc1581d7a265199c526cad07a3091867c))
* move fron cra to vite and bump dependencies ([408b220](https://github.com/spokvulcan/poker-planning/commit/408b2208911eb210420f3c358755e6a56e00515f))
* move homepage components inside components folder ([ae56b81](https://github.com/spokvulcan/poker-planning/commit/ae56b81070324f8d7009b493cc41b3b92db18de3))
* move to tanstack/react-router ([09f3d8d](https://github.com/spokvulcan/poker-planning/commit/09f3d8dc7027d540dd0baa2801584012bc8bdf18))
* rebrand from PokerPlanning.org to AgileKit ([#86](https://github.com/spokvulcan/poker-planning/issues/86)) ([f37c12a](https://github.com/spokvulcan/poker-planning/commit/f37c12ae40ccbf006b35d464c280fc6bd31ee778))
* remove all mui dependencies ([afe24b1](https://github.com/spokvulcan/poker-planning/commit/afe24b1c2e6342d4554dab0aaacf4954dce47881))
* remove deprecated agent and configuration files ([e361c78](https://github.com/spokvulcan/poker-planning/commit/e361c784671429b5aa3d6df90d8589eca2184ec1))
* remove old home page ([5104c44](https://github.com/spokvulcan/poker-planning/commit/5104c44bbf4f0af9f37b1ef55da19d5a5fa9fa6e))
* remove tsc from build script ([4ed4c34](https://github.com/spokvulcan/poker-planning/commit/4ed4c340e7f76e2550614cc0d09bd8fde8edea4d))
* remove unnecessary prop form Deck ([3887ff4](https://github.com/spokvulcan/poker-planning/commit/3887ff43e2776d31df8c669a30e89238474be258))
* remove unused prop form ApplicationSettings ([de840ed](https://github.com/spokvulcan/poker-planning/commit/de840ed4e16492482e3144574ff926396944a99e))
* set exact engines versions ([2d41f20](https://github.com/spokvulcan/poker-planning/commit/2d41f20c99f3b4dcf4860081c5babdee5d4a08d9))
* setup claude-code-spec-workflow ([c8ae958](https://github.com/spokvulcan/poker-planning/commit/c8ae958a14c56546285c1dd1ff55cc6def49806e))
* setup proxy for local development environment ([3da7f80](https://github.com/spokvulcan/poker-planning/commit/3da7f80ff9eaae5bf932f93bd83b5c1ceaee2357))
* specify a Node.js version ([e851350](https://github.com/spokvulcan/poker-planning/commit/e8513505f363299e687841e8d38994b20a8b2b6f))
* **spec:** update app deploy config ([bbe5624](https://github.com/spokvulcan/poker-planning/commit/bbe5624602b7b145fdc4c4b54635c51597430b81))
* split domain to separate modules ([b641f6e](https://github.com/spokvulcan/poker-planning/commit/b641f6eeba750f389acc7db73a1a140d333f5e25))
* test sub agents ([27599c7](https://github.com/spokvulcan/poker-planning/commit/27599c7baa5192f734fc630a0ebdc528594d8b11))
* update client  README file ([2eccc22](https://github.com/spokvulcan/poker-planning/commit/2eccc22d02e8fe1494d82451567cac4fa1ec3ffe))
* update dependencies ([fcee277](https://github.com/spokvulcan/poker-planning/commit/fcee2773ab2c650fc32ab7019422682cb0851a70))
* update dependencies ([03b6e5d](https://github.com/spokvulcan/poker-planning/commit/03b6e5d51acb0ec80691d11d29e63b21ab91695a))
* update dependencies ([2ad2a03](https://github.com/spokvulcan/poker-planning/commit/2ad2a03e68215c23c68e4aa19e35e35e441f8ba6))
* update dependencies and node version compatibility ([e35ce01](https://github.com/spokvulcan/poker-planning/commit/e35ce01e0c04f1b211b3bc1bbb6be1727ccfed6c))
* update dependencies and TypeScript configuration ([f03a608](https://github.com/spokvulcan/poker-planning/commit/f03a608cd06d74d68bd8b2c15acbcfedcd5355a1))
* update ESLint and TypeScript configurations ([32fd9f5](https://github.com/spokvulcan/poker-planning/commit/32fd9f59ad7c17bc3574b964fb5438f9c0578d15))
* update image description ([68b0c20](https://github.com/spokvulcan/poker-planning/commit/68b0c2007ec6c2f9e209b3a61124a6a45469e338))
* update logo and add new icon ([ffa06ea](https://github.com/spokvulcan/poker-planning/commit/ffa06eaa5079567bd95e915b2d388ad336670c11))
* update package lock ([fd3de82](https://github.com/spokvulcan/poker-planning/commit/fd3de8208ed26d04165fb37056d78363189f45c5))
* update project configuration and dependencies ([b7ece6c](https://github.com/spokvulcan/poker-planning/commit/b7ece6cd8ce29f7717092670d7ead8152c3bca6e))
* update readme ([09dd851](https://github.com/spokvulcan/poker-planning/commit/09dd851255979f9eab62da2fb05a0ae4ba193948))
* update readme file ([8aeeade](https://github.com/spokvulcan/poker-planning/commit/8aeeade659820138b1dd117191e2df8f37acd1bd))
* update readme file ([a57a1f8](https://github.com/spokvulcan/poker-planning/commit/a57a1f8e9169a63822d09b71f123ba9ffe662c7b))
* update readme file ([43bf838](https://github.com/spokvulcan/poker-planning/commit/43bf8381051a29d17c23fadf1ef09b78fc02c2a6))
* update README.md ([32008e8](https://github.com/spokvulcan/poker-planning/commit/32008e8c805b3fde5fbcbe560b0450cf0cb2e953))
* update README.md ([f42af00](https://github.com/spokvulcan/poker-planning/commit/f42af0001bbced055428e3412c718cbba2880c92))
* update repository references from ModPhoenix to INQTR ([7538a7d](https://github.com/spokvulcan/poker-planning/commit/7538a7da878b9171708b9cc21d534ec981084190))
* update server dependencies ([7afdd82](https://github.com/spokvulcan/poker-planning/commit/7afdd82c9eede567600ebc004789b86015ee903a))
* update shadcn components ([82dcf59](https://github.com/spokvulcan/poker-planning/commit/82dcf594de373d06b614ecd856ff91c80bed57a9))
* update spec and Dockerfile ([811e5aa](https://github.com/spokvulcan/poker-planning/commit/811e5aa3f4bad9487f7db6c74b211f37398643b9))
* update TypeScript version to 5.9.2 and clean up StoryNode component formatting ([3f52ce3](https://github.com/spokvulcan/poker-planning/commit/3f52ce3633d94e62c7f620e228f1d8244cb6c93d))
* upgraded version of node in nvmrc ([#58](https://github.com/spokvulcan/poker-planning/issues/58)) ([0938fa4](https://github.com/spokvulcan/poker-planning/commit/0938fa48a19dd507762cc5118b593b1d71ccc2ed))
* use chadcn toast ([8b32b0a](https://github.com/spokvulcan/poker-planning/commit/8b32b0ad00ad3dd0fa5edd7fbfc4c818e588eb6c))
* use defaultNotFoundComponent ([bfc19d8](https://github.com/spokvulcan/poker-planning/commit/bfc19d87a561bc9d274546ed72985145883aca4c))


### Code Refactoring

* enhance e2e testing framework and home page interactions ([17e7898](https://github.com/spokvulcan/poker-planning/commit/17e789839e26a991b8bff2f1e375a6f2130f978a))
* optimize player positioning and code cleanup ([509606d](https://github.com/spokvulcan/poker-planning/commit/509606d5277b0d8213617a5300f9939345f3d242))
* remove classic room variant, make canvas room the default ([57a4fd3](https://github.com/spokvulcan/poker-planning/commit/57a4fd3434038a7724762b075edad1e89f6ebb20))


### Tests

* Add comprehensive e2e test coverage for redesigned homepage ([#72](https://github.com/spokvulcan/poker-planning/issues/72)) ([a7431a4](https://github.com/spokvulcan/poker-planning/commit/a7431a433d313706dfec74e450cd04ba6a39ee78))
* add comprehensive e2e tests for home page ([5d5d996](https://github.com/spokvulcan/poker-planning/commit/5d5d996283bc12cf3701b9b6b70d04a3a424bc12))
* estimation session with 3 users ([5158a22](https://github.com/spokvulcan/poker-planning/commit/5158a22bbdb929376b8031751e06da1c9f41c996))
* fix home page test and cleanup ([9e9d36f](https://github.com/spokvulcan/poker-planning/commit/9e9d36f444d34e95d50864f6b6cde4a854ccb761))
* implement comprehensive e2e tests for room creation ([a0a8c51](https://github.com/spokvulcan/poker-planning/commit/a0a8c51b433f651c70751ef875da310aa1f9bfab))
* install playwright ([2f3d1db](https://github.com/spokvulcan/poker-planning/commit/2f3d1dba5947a49dc85130d53dff77a9c5807b96))
* room account menu and improve AccountMenu accessibility ([a4ca753](https://github.com/spokvulcan/poker-planning/commit/a4ca753044d7c13a470211193bc1d3afbaba81fc))
* should allow joining room after logout ([2558a96](https://github.com/spokvulcan/poker-planning/commit/2558a961f45c93c851ae36dfd2e6e6cca4bc4f2b))
* **update:** multiple users to join a room and estimate a task ([feb53b8](https://github.com/spokvulcan/poker-planning/commit/feb53b8456498f6358afeb01e9c311ef8db5e36f))


### CI/CD

* add release-please for automated releases ([#116](https://github.com/spokvulcan/poker-planning/issues/116)) ([a196aa6](https://github.com/spokvulcan/poker-planning/commit/a196aa66279e1763c9474ee0b409b351ba705bc5))


### Blog

* add article on why planning poker uses Fibonacci sequence ([#107](https://github.com/spokvulcan/poker-planning/issues/107)) ([8dec274](https://github.com/spokvulcan/poker-planning/commit/8dec2741db254039c2237a3c3919acc86563b1be))
