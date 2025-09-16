# The Road to vite

Ember initially put very much focus on the _authoring side_ of building Ember apps. That’s awesome and puts Ember in the lead for this, with other frameworks (slowly) catching up what Ember has taken granted for years (see Signals for example). On the flip side, Ember is stuck with its build system, that is quite antiquated and over 10 years old (Impressive engineering though, that all authoring advancements were made possible through that). That’s no suprise to Ember folks and looking into the RFC process, there are a lot of changes to address the situation. (Note: The RFC process is how Ember drives its evolution). The overall theme that appears in all of them is making implicit things explicit:

- 507: [https://rfcs.emberjs.com/id/0507-embroider-v2-package-format/](https://rfcs.emberjs.com/id/0507-embroider-v2-package-format/)
- 065: [https://rfcs.emberjs.com/id/0625-helper-managers/](https://rfcs.emberjs.com/id/0625-helper-managers/)
- 756: [https://rfcs.emberjs.com/id/0756-helper-default-manager/](https://rfcs.emberjs.com/id/0756-helper-default-manager/)
- (748: [Glimmer Component Signature](https://rfcs.emberjs.com/id/0748-glimmer-component-signature/))
- 779: [https://rfcs.emberjs.com/id/0779-first-class-component-templates/](https://rfcs.emberjs.com/id/0779-first-class-component-templates/)
- (800: [https://rfcs.emberjs.com/id/0800-ts-adoption-plan/](https://rfcs.emberjs.com/id/0800-ts-adoption-plan/))
- 977: [https://github.com/emberjs/rfcs/pull/977](https://github.com/emberjs/rfcs/pull/977)

The trajectory of Ember is clear:

- Improve the build system
- Modernize the underlying stack
- Become compatible with the broader JS ecosystem

Given the presence of talks at various conferences is keeping Ember users updated about the progress and educated of what’s coming and how to use it:

- [https://www.youtube.com/watch?v=iRpPb6xxhKA&list=PLN4SpDLOSVkRSMIpu4UiK1k4hZwHrwCOT&index=1&pp=iAQB](https://www.youtube.com/watch?v=iRpPb6xxhKA&list=PLN4SpDLOSVkRSMIpu4UiK1k4hZwHrwCOT&index=1&pp=iAQB)
- [https://www.youtube.com/watch?v=gPMzrQzryZI&pp=ygUMZW1iZXIgZXVyb3Bl](https://www.youtube.com/watch?v=gPMzrQzryZI&pp=ygUMZW1iZXIgZXVyb3Bl)
- [https://www.youtube.com/watch?v=aM0HQU_rPlU&list=PLD-8Z0-VnQIC125cnypVtK1HadmghlMpf&index=1&pp=iAQB](https://www.youtube.com/watch?v=aM0HQU_rPlU&list=PLD-8Z0-VnQIC125cnypVtK1HadmghlMpf&index=1&pp=iAQB)
- [https://www.youtube.com/watch?v=SCWpDNE0IaA&list=PLD-8Z0-VnQIB6dblBSFy4MCXWzggLIlW4&index=2&pp=iAQB](https://www.youtube.com/watch?v=SCWpDNE0IaA&list=PLD-8Z0-VnQIB6dblBSFy4MCXWzggLIlW4&index=2&pp=iAQB)
- [https://www.youtube.com/watch?v=6zy4nLHj83g&list=PLD-8Z0-VnQIB6dblBSFy4MCXWzggLIlW4&index=3&pp=iAQB](https://www.youtube.com/watch?v=6zy4nLHj83g&list=PLD-8Z0-VnQIB6dblBSFy4MCXWzggLIlW4&index=3&pp=iAQB)
- [https://www.youtube.com/watch?v=nWxu8yctZ_Q&list=PLD-8Z0-VnQICwCiPOxJEaguWYGPOBAIkz&index=3&pp=iAQB](https://www.youtube.com/watch?v=nWxu8yctZ_Q&list=PLD-8Z0-VnQICwCiPOxJEaguWYGPOBAIkz&index=3&pp=iAQB)
- [https://www.youtube.com/watch?v=jr9gtGfYrUs&list=PL4eq2DPpyBbljzNStMjnoDA0NZM61yCEq&index=1&pp=iAQB](https://www.youtube.com/watch?v=jr9gtGfYrUs&list=PL4eq2DPpyBbljzNStMjnoDA0NZM61yCEq&index=1&pp=iAQB)
- [https://www.youtube.com/watch?v=qlLWRCEDvPI&list=PL4eq2DPpyBbljzNStMjnoDA0NZM61yCEq&index=4&pp=iAQB](https://www.youtube.com/watch?v=qlLWRCEDvPI&list=PL4eq2DPpyBbljzNStMjnoDA0NZM61yCEq&index=4&pp=iAQB)
- [https://www.youtube.com/watch?v=Azta9CmwFeU&list=PLN4SpDLOSVkQ6nMGEQMt4xABHPaWCPnuL&index=1&pp=iAQB](https://www.youtube.com/watch?v=Azta9CmwFeU&list=PLN4SpDLOSVkQ6nMGEQMt4xABHPaWCPnuL&index=1&pp=iAQB) (Emberfest 2024)
- [https://www.youtube.com/watch?v=wfilOORJf_I&list=PLN4SpDLOSVkQ6nMGEQMt4xABHPaWCPnuL&index=2&pp=iAQB](https://www.youtube.com/watch?v=wfilOORJf_I&list=PLN4SpDLOSVkQ6nMGEQMt4xABHPaWCPnuL&index=2&pp=iAQB) (Emberfest 2024)
- [https://www.youtube.com/watch?v=IDUBmY5BMzM&list=PLN4SpDLOSVkQ6nMGEQMt4xABHPaWCPnuL&index=7&pp=iAQB](https://www.youtube.com/watch?v=IDUBmY5BMzM&list=PLN4SpDLOSVkQ6nMGEQMt4xABHPaWCPnuL&index=7&pp=iAQB) (Emberfest 2024)
- [https://www.youtube.com/watch?v=sIMP_hHdYP8&list=PLN4SpDLOSVkQ6nMGEQMt4xABHPaWCPnuL&index=21&pp=iAQB](https://www.youtube.com/watch?v=sIMP_hHdYP8&list=PLN4SpDLOSVkQ6nMGEQMt4xABHPaWCPnuL&index=21&pp=iAQB) (Emberfest 2024)
- [https://www.youtube.com/watch?v=Nh6S4cfehs0&t=63s&pp=ygUOdml0ZWNvbmYgZW1iZXI%3D](https://www.youtube.com/watch?v=Nh6S4cfehs0&t=63s&pp=ygUOdml0ZWNvbmYgZW1iZXI%3D)

That’s also were the money is flowing to. Ember isn’t financially backed by a big company, though some have made (big) financial investments over the past years to improve a functionality that leaped _them_ forward. So [Mainmatter](https://mainmatter.com/) stepped in and started to coordinate the evolution of the framework in collaboration with companies backing that initiative financially and the Ember community and core teams:

- [https://www.youtube.com/watch?v=QMUm6UOoNRs](https://www.youtube.com/watch?v=QMUm6UOoNRs)
- <https://mainmatter.com/blog/2023/06/09/securing-the-ecosystems-investment-in-emberjs/>
- [https://mainmatter.com/blog/2023/11/16/embroider-initiative-progress-update/](https://mainmatter.com/blog/2023/11/16/embroider-initiative-progress-update/)
- [https://mainmatter.com/blog/2024/05/29/embroider-update/](https://mainmatter.com/blog/2024/05/29/embroider-update/)
- [https://mainmatter.com/blog/2024/07/09/the-embroider-initiative-becomes-the-ember-initiative/](https://mainmatter.com/blog/2024/07/09/the-embroider-initiative-becomes-the-ember-initiative/)
- [https://mainmatter.com/blog/2024/07/16/embroider-update/](https://mainmatter.com/blog/2024/07/16/embroider-update/)
- [https://www.youtube.com/watch?v=-1GD3zQ38LQ](https://www.youtube.com/watch?v=-1GD3zQ38LQ)

### The Road to Vite

Part of the Embroider initiative is to actually inverse the build system of Ember. With Ember CLI and its antiquated subsystems (broccoli and AMD), the CLI itself is running the build. Whereas in modern build systems (vite/rollup/rolldown), you’d inject a plugin for a framework that does only handle the framework concerns. That’s actually the goal for Ember too, to provide a plugin for vite and as Chris Manson (Mainmatter Engineer working on the Embroider Initiative): “We aren’t going to open a RFC to make current stable embroider the default, we are going straight to vite”.

Nonetheless, Embroider has currently two _versions_ with multiple supported features, that pave the path towards vite. From there we can derieve three milestones. Each Milestones has some requirements and benefits and unlocks us a couple of things.

#### 1. Embroider Loose Mode

|              |                                                                                                                                |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| Requirements | Many, but minor caveats given our historic codebase                                                                            |
| Benefits     | - Faster load times for customers through code splitting                                                                       |
| Unlocks      | - The road towards Embroider strict mode                                                                                       |

The first iteration of Embroider lifts us into the Embroider world, to actually aim for Embroider strict mode.

#### 2. Embroider Strict Mode

|              |                                                                                                                                                           |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Requirements | - Embroider Loose Mode<br>    <br>- Strict components<br>    <br>- Strict helpers<br>    <br>- Strict modifiers                                           |
| Benefits     | - Even faster load times, through tree-shaking<br>    <br>- Better code organization to obey with the architectural design for our composite/constituents |
| Unlocks      | - Vite                                                                                                                                                    |

Guided by our updated architecture, this will be an iterative journey. For once this can happen locally (one constituent for example) in combination with automation through codemods (hey we have Isaac, the best man for this!). Killing many birds with one stone while doing this.

#### 3. Vite

|              |                                                                                                                                                                                                                                                                                                 |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Requirements | Embroider Strict Mode                                                                                                                                                                                                                                                                           |
| Benefits     | - Connecting with the broader JS ecosystem<br>    <br>- Explicity and visibility into our build system<br>    <br>- Saving Money<br>    <br>    - Increased developer productivity through less distractions<br>        <br>    - Faster CI time<br>        <br>    - Less CI compute resources |
| Unlocks      | - Much faster and precise debugging<br>    <br>- Almost instant rebuilds                                                                                                                                                                                                                        |

Apparently, not only Ember was becoming aware that JS tooling around build systems is currently at a tipping point. While most of this was written in JS itself (rollup, vite), the trend is to (re)write those systems in Rust and gain from immense speed boosts. The story is no different for vite and its underlying subsystems. Vite relies on rolldown, which receives a Rust rewrite as rollup. The underlying parser (oxc-parser) are part of the [oxc project](https://oxc.rs/).

[VoidZero](https://voidzero.dev/) is the company that has recently been formed to maintain the beforementioned projects and they have [raised $4.6 million in seed funding](https://voidzero.dev/posts/announcing-voidzero-inc) to work on the Next Generation Toolchain for JavaScript.

As boshen (creator of oxlint) [tweeted](https://x.com/boshen_c/status/1790406407264874875): Shopify’s CI when switched to vite and oxlint run 50% faster and consumed 35% less compute resources.
