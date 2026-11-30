---
layout: post
title: "Naruto shadow clones invisible on iPad Safari"
date: 2026-11-04 21:45:00 +08:00
categories: blog
---

> 🤖 AI disclaimer: this post was written by Claude Opus 5.5 and Gemini 4 Neon.

[naruto-gesture-detection][repo] detects a hand sign in the browser and plays a Naruto shadow clone effect over the webcam feed. The effect comes from Nasha Wanich's [naruto-shadow-clone-jutsu][original-effect]. The same code works on Windows and Android, yet on Safari on my [iPad Air (5th generation)][ipad-air-5] running [iPadOS 27.0.1][ipados-27-0-1], the clones never showed up.

It turned out to be [WebKit bug 221542][webkit-bug], which has been open since 2021: Apple's WebKit ignores [`globalCompositeOperation`][mdn-gco] whenever the source passed to [`drawImage`][mdn-drawimage] is a [video][mdn-video]. The [fix][fix-commit] swaps the order of two draw calls.

Here is how the work split. I found the symptom, added a diagnostics panel with AI help, noticed that the test button and the real trigger behaved differently, directed the work, and tested the result on the iPad. [Claude Opus 5.5][opus-5-5] in [Claude Code][claude-code] traced the code, read the WebKit and MediaPipe source, ran the probes, and wrote the emulation, the fix, and the test.

The first half of this post is about the bug. The second half is about AI, because the way this got solved has bothered me more than the bug did.

## The symptom

On the iPad, here is what happens:

- Training works fine, and the confidence score reaches 100%.
- The status says the clone sequence is active, and the badge icon glows yellow.
- The blue hand-landmark dots disappear.
- Neither the clones nor the smoke appear, and the camera view looks completely normal.
- The "Test clone effect" button in the [Diagnostics panel][diagnostics-commit], though, does show smoke and blue person figures.

## Why iPad-only bugs are expensive

When something works on Windows and Android and only breaks on an iPad, you know it is a platform-specific bug, except you can't debug it the usual way from a Windows PC. Inspecting a page on an iPad requires running [Web Inspector][webkit-inspector] from Safari on a connected Mac. I couldn't do that from my Windows PC, so I had no console or element view for what was happening on the iPad. Playwright's WebKit on Windows can't reproduce this bug either, for reasons I'll get into below. On top of that, nothing threw an error. The app's diagnostics panel records uncaught errors and rejected promises, and all 193 entries in the log below are at info level. All I had to go on was what I could see on the iPad and what the app logged. Bugs that only show up on iPad are expensive to solve because they usually end up in low-level rendering engine behavior you didn't write.

Tracking this down the traditional way takes a lot of background:

- Reading browser engine code, or at least knowing where to look, which here means WebKit's canvas code.
- Knowing that iPad browsers share an engine. Safari, Chrome, Firefox, and Brave on iPad normally all run on WebKit because [App Review guideline 2.5.6][apple-2-5-6] tells browsers to use it. If you miss that, seeing the same failure in a second browser can trick you into thinking the engine isn't the problem.
- Having the right search terms. The search Claude ran later uses `drawImage`, `globalCompositeOperation`, and `source-in`. You only know words like that after you have narrowed down the cause, and from my experience, describing what you see on screen in Google won't turn up a WebKit bug report.

There are regional exceptions to the engine rule. Apple lets browsers [in the EU][apple-eu] use another engine on iPadOS 18 and later, and its [rules for Japan][apple-jp] allow it on iOS 26.2 and later, though they name only iOS for distribution. Still, [Open Web Advocacy said in January 2026][owa-japan] that no browser vendor had shipped a competing engine, and I haven't found any report of a public release since then.

## The log shows no errors

Here is what a diagnostics log from Safari (`ipad-diagnostics-2026-10-08.json`) recorded on a real trigger:

```text
clone readiness {"assetsReady":true,"segmentationEnabled":true,"maskReady":true,"active":false}
clone started {"testMode":false}
canvas render-state {"stage":"clone-effect"}
canvas first-clones-rendered {"width":640,"height":480,"testMode":false}
canvas clone-render-skipped {"reason":"expired","elapsed":4624}
```

All the assets loaded, the mask was there, the render ran for its 4.6 seconds, and nothing logged an error. The draw calls ran, yet their output never showed up on screen.

The user agent in the log says `Macintosh ... Version/26.5 Safari`. Because [Safari on iPad sends a Mac user agent by default][webkit-safari-13], the log alone can't tell an iPad apart from a Mac. I captured this log minutes after my [diagnostics commit][diagnostics-commit], on an older OS than the 27.0.1 test I ran later.

## Test button vs real trigger

Even though the test button and the real trigger share the drawing code, the test button worked and the real trigger didn't. I noticed that on the iPad and told Claude.

Claude traced the difference to the person layer, which sits on top of everything so the real person stands in front of the clones. On a real trigger, the app [builds that layer][old-person-layer] from the [segmentation mask][mp-selfie] and the camera video. The test button [paints its own see-through figure][old-test-figure] instead. That meant the button passed only because it skipped the broken step, which is a bit annoying considering I added it to debug this.

## The smoke clue

The smoke images don't use the mask at all, yet they vanished too. Because the person layer is the only thing drawn after the smoke, the working theory became that the person layer was turning into an opaque full frame on iOS.

If you draw an opaque copy of the live video over the clones, it sits right on top of the real video and looks like nothing happened. That also explains the missing blue dots: the effect had started, and landmarks aren't drawn while it runs.

Here is [the old code][old-person-layer]:

```ts
ctx.drawImage(mask, 0, 0, width, height);
ctx.globalCompositeOperation = "source-in";
ctx.drawImage(video, 0, 0, width, height);
```

For that to come out opaque, either the mask itself was opaque, or Safari was ignoring [`source-in`][mdn-gco-values] for the video.

## The wrong theory: MediaPipe

The mask was the first suspect. [MediaPipe's bundle][mediapipe-bundle] has an iOS-only branch where `useCpuInference` defaults to true when [`navigator.platform`][mdn-platform] is an iPad or iPhone, or when the [user agent][mdn-ua] contains `Mac` and the device has touch. That looked like the answer, since it is a real difference between iPad and everything else.

Claude measured it with a probe that read the actual mask pixels with that branch turned off and on, in both Chromium and real WebKit on Windows, including a spoofed iPad platform and a Mac user agent with touch. Every variant produced a correct mask, with corner alpha 0 and similar coverage. It was a plausible theory that turned out to be wrong, and measuring it only took minutes.

## The WebKit source

That left the video. (The links in this section point to WebKit commit [`74fe159`][webkit-commit], which was `main` when I checked them.)

Inside [`CanvasRenderingContext2DBase.cpp`][wk-video-draw], the Apple-only ([`USE(CG)`][wk-use-cg]) branch of `drawImage` for video calls:

```cpp
c->drawNativeImage(*image, normalizedDstRect, normalizedSrcRect);
```

It doesn't pass any paint options, so [`drawNativeImage`][wk-draw-native] gets its empty default. In [`RasterDrawingOptions.h`][wk-raster-default], that default is [`CompositeOperator::SourceOver`][wk-source-over], and [`GraphicsContextCG.cpp`][wk-cg-blend] applies whatever mode is in those options. By comparison, the [`ImageBitmap`][mdn-imagebitmap] path [does pass `state().globalComposite`][wk-bitmap-composite].

Camera video needed its own check because it comes from a [`MediaStream`][mdn-mediastream] player. [`MediaPlayerPrivateMediaStreamAVFObjC`][wk-ms-header] has no `nativeImageForCurrentTime`, so it gets the [base class's null][wk-base-native]. From there, `drawImage` falls through to [`paintCurrentFrameInContext`][wk-paint-fallback], and the [player's version][wk-ms-paint] calls `drawNativeImage` with default options too. Both routes end up at `SourceOver`.

## The search and the bug report

Once the suspects were clear, Claude ran this search:

```text
Safari canvas drawImage video ignores globalCompositeOperation source-in WebKit bug
```

The top result was [WebKit bug 221542][webkit-bug], titled "globalCompositeOperation has not effect on drawing a video to a canvas" (the typo is in the original title). It dates from February 2021 and its status is still NEW. A patch got review approval, though it never landed, and [a commenter reproduced the bug on Safari 16.1][webkit-bug-c7] in October 2022.

## Reproducing it without a Mac

Nothing in this work ran on Apple's renderer, so this part is an emulation of the bug. [Playwright's WebKit][playwright-webkit] on Windows doesn't compile the `USE(CG)` code, which means it can't show the bug. Linux WebKit in Docker has the same limit, so Claude skipped Docker, and running macOS in a container wasn't an option.

Instead, Claude patched Chromium to behave the way the WebKit source says Safari behaves. [The patch][test-patch] wraps `drawImage` and forces [`source-over`][mdn-gco-values] whenever the source is a video:

```ts
CanvasRenderingContext2D.prototype.drawImage = function (...args) {
  if (!(args[0] instanceof HTMLVideoElement)) return drawImage.apply(this, args);
  const operation = this.globalCompositeOperation;
  this.globalCompositeOperation = "source-over";
  drawImage.apply(this, args);
  this.globalCompositeOperation = operation;
};
```

With that in place, the real `CloneEffect` ran with a real MediaPipe mask and real smoke images. Because the camera input was a drawn test figure, the mask came out rough.

| Render | Opaque canvas | Result |
|---|---|---|
| Normal browser, old code | 28.1% | Clones and smoke |
| Safari behavior, old code | 100% | Plain video, same as the iPad |
| Safari behavior, fixed code | 28.1% | Clones and smoke |

![Emulated Safari, old drawing order: plain frame only, no clones or smoke.](/assets/images/2026-11-04-naruto-clones-invisible-on-ipad-safari-before.webp){:class="_75_percent_width"}

*Chromium patched to act like Safari with the old drawing order: only the plain frame shows up. Both images come from the emulation using the drawn test figure instead of a real iPad, which is why they look rough.*

![Emulated Safari, fixed drawing order: clones and smoke behind the drawn figure.](/assets/images/2026-11-04-naruto-clones-invisible-on-ipad-safari-after.webp){:class="_75_percent_width"}

*The same patch with the fixed drawing order: clones and smoke appear behind the figure.*

## The fix

The idea is to never draw the video under a composite mode. [The fix][compose-person-layer] draws the video normally first and masks it afterward with [`destination-in`][mdn-gco-values]. Because the mask is a bitmap, WebKit handles it properly:

```ts
ctx.drawImage(video, 0, 0, width, height);
ctx.globalCompositeOperation = "destination-in";
ctx.drawImage(mask, 0, 0, width, height);
```

The pixels should come out the same in any browser, since either order multiplies the video by the mask alpha.

The fix also logs [`personCoverage`][person-coverage], the opaque share of the person layer, because seeing "no errors" told me nothing here.

## The regression test

[`tests/e2e/clone-compositing.spec.ts`][test-file] keeps the patch in the repo so anyone with [Playwright][playwright] can run it on any OS:

```sh
bun run build && bunx playwright test clone-compositing
```

Claude wrote this test before making the fix. On the old drawing order it failed, getting a background alpha of 255 when it expected 0. On the new order, it passes.

## Confirmation on the iPad

Because the emulation came from reading source code, a real device still had to confirm the fix. First came a LAN dev server with a self-signed certificate, which my devices couldn't open. After that, the fix went onto a branch so [Cloudflare Pages][cloudflare-pages] would build it with an HTTPS URL, and I tested it on the iPad. Both the clones and the smoke appeared. Later iPad logs show `personCoverage` between 21% and 42% of the frame across four real triggers, whereas an opaque full frame would read 100%.

Going by the source, I expect macOS Safari along with iPad Chrome and Firefox to be affected too, though I haven't tested any of them.

## The cost without AI

Claude came back with a likely cause and a fix about 19 minutes after my first message, and I confirmed it on my iPad about 45 minutes after that message. I had added the diagnostics panel on 8 October to chase this down, so the bug had been sitting unsolved for almost a month.

Without AI, I might not have resolved it at all. Five years ago, I would have needed to hire an experienced web developer who knew the Apple ecosystem and enough WebKit to go digging into the engine.

I give the credit for this to Opus 5.5 specifically. Even without being able to run Apple's renderer, it found the bug by reading the source code and left behind a test that runs on any OS. Seeing a model do that was really inspiring for me.

That lowered the barrier to entry for me. I personally didn't know how to do this work, and it used to be very expensive, yet I was able to direct it from a Windows PC and check the result on my own iPad. Opus 5.5 taught me as well: when I asked how it found the bug, it wrote the whole diagnosis down for me.

In [April 2025][april-post], I wrote that AI replaces work where examples are readily available online, and this bug fits that. Both WebKit's source and the bug report had been public for years. I didn't have the background to find them and connect them, and Opus 5.5 handled that.

(In [September][september-post], I also wrote that I feel we are over-adopting AI. AI helped me a lot on this bug, and I still need to work out how those two things fit together.)

## The waves of AI I have seen

- [GPT-4o][gpt-4o] felt like a big jump to me because of its image capabilities. By [April 2025][april-post], I was using it to generate cover pages for reports.
- [o1][o1] could think and reason through complex questions.
- [Deep research][deep-research] connected models to a huge amount of data from the internet. In that same April post, I had almost built a workflow around Gemini's version, though I don't find it very useful nowadays.
- Before [tool calling][tool-calling], [MCP][mcp], and [agent skills][agent-skills], AI was just plain chat.

Voice input is another one. I can dictate a prompt instead of typing it: a [speech recognition][speech-recognition] model turns my voice into text, and the AI can still follow that text even when it comes out garbled. In this project, "Stryker" came out as "STRYLER", and Claude still followed it. It doesn't always work, though: "Cloudflare" came out as "Cloud", and Claude copied that word straight into the first draft of this post.

## Years of experience

We still need experienced front-end and back-end developers. At the same time, now that a model can read WebKit's source for someone like me, I'm less sure what years of experience are worth. This bothers me a lot, and it comes back every time a new wave arrives.

I keep asking myself what knowledge holds its value and what experienced developers should do now, and I don't have a general answer. I only know what still mattered on this one bug, and what I'd ask an AI for next time.

## Using AI on a bug like this

Nothing I did needed WebKit knowledge. Claude had no iPad, so spotting the disappearing blue dots and the test button that still worked both came from me using the app on the real device. My first message about the bug was messy, yet it worked because it named the device and the OS version and spelled out what showed up and what didn't.

Having evidence before I asked helped too. The diagnostics log showed the render running with no errors, which moved the search from "did it draw?" to "why can't I see it?". Even though its test button hid the bug, the panel was worth adding.

Knowing my own setup mattered as well. When the LAN dev server failed on my devices, I knew a pushed branch would get an HTTPS URL from Cloudflare Pages, so I asked for that and got the fix onto the iPad. Until the clones appeared there, the emulation was only a theory from reading source code.

When an AI gives me a cause, I want to know what it measured. The MediaPipe branch looked like the answer right up until a probe of real mask pixels ruled it out. I want links to the source too. I don't understand WebKit's internals, yet I can open a link to `drawNativeImage` and check that the line says what Claude said, and the next reader or agent can check this post the same way. That is as far as I can go myself, so an AI's answer still needs a second check from a real person who has the right knowledge.

Asking how it got there is worth doing as well. The diagnosis it wrote for me explains why my test button passed and where the Apple-only code path lives.

I also ask for tests that follow the real path and measure the output. My diagnostics button passed because it skipped the broken step, and "no errors" didn't mean the effect worked. A number like `personCoverage` shows the problem directly, since anything near 100% means the person layer is covering the clones and smoke. I asked for the Chromium patch and its context to go into the repo too, so anyone with Playwright can reproduce this. The test failed on the old drawing order first, and it will fail for anyone who brings that order back.

[repo]: https://github.com/Nocodile-AI/naruto-gesture-detection
[original-effect]: https://github.com/nasha-wanich/naruto-shadow-clone-jutsu
[ipad-air-5]: https://support.apple.com/en-us/111887
[ipados-27-0-1]: https://support.apple.com/en-us/100100
[webkit-bug]: https://bugs.webkit.org/show_bug.cgi?id=221542
[webkit-bug-c7]: https://bugs.webkit.org/show_bug.cgi?id=221542#c7
[mdn-gco]: https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/globalCompositeOperation
[mdn-gco-values]: https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/globalCompositeOperation#value
[mdn-drawimage]: https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/drawImage
[mdn-video]: https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement
[mdn-platform]: https://developer.mozilla.org/en-US/docs/Web/API/Navigator/platform
[mdn-ua]: https://developer.mozilla.org/en-US/docs/Web/API/Navigator/userAgent
[mdn-imagebitmap]: https://developer.mozilla.org/en-US/docs/Web/API/ImageBitmap
[mdn-mediastream]: https://developer.mozilla.org/en-US/docs/Web/API/MediaStream
[fix-commit]: https://github.com/Nocodile-AI/naruto-gesture-detection/commit/b443c3e95538658ba9a2a0b6b5a7bc3901913106
[diagnostics-commit]: https://github.com/Nocodile-AI/naruto-gesture-detection/commit/12b0043e0d6f838d98fad0c61e32acf1a7e98619
[old-person-layer]: https://github.com/Nocodile-AI/naruto-gesture-detection/blob/12b0043e0d6f838d98fad0c61e32acf1a7e98619/src/clone-effect.ts#L325-L327
[old-test-figure]: https://github.com/Nocodile-AI/naruto-gesture-detection/blob/12b0043e0d6f838d98fad0c61e32acf1a7e98619/src/clone-effect.ts#L318-L323
[compose-person-layer]: https://github.com/Nocodile-AI/naruto-gesture-detection/blob/b443c3e95538658ba9a2a0b6b5a7bc3901913106/src/clone-effect.ts#L74-L89
[person-coverage]: https://github.com/Nocodile-AI/naruto-gesture-detection/blob/b443c3e95538658ba9a2a0b6b5a7bc3901913106/src/clone-effect.ts#L394-L403
[test-file]: https://github.com/Nocodile-AI/naruto-gesture-detection/blob/b443c3e95538658ba9a2a0b6b5a7bc3901913106/tests/e2e/clone-compositing.spec.ts
[test-patch]: https://github.com/Nocodile-AI/naruto-gesture-detection/blob/b443c3e95538658ba9a2a0b6b5a7bc3901913106/tests/e2e/clone-compositing.spec.ts#L17-L33
[opus-5-5]: https://www.anthropic.com/news/claude-opus-5-5
[claude-code]: https://www.anthropic.com/claude-code
[apple-2-5-6]: https://developer.apple.com/app-store/review/guidelines/#2.5.6
[apple-eu]: https://developer.apple.com/support/alternative-browser-engines/
[apple-jp]: https://developer.apple.com/support/alternative-browser-engines-jp/
[owa-japan]: https://open-web-advocacy.org/blog/how_apples_key_tactic_could_prevent_japans_smartphone_act_from_improving_browser_competition/
[webkit-safari-13]: https://webkit.org/blog/9674/new-webkit-features-in-safari-13/
[webkit-inspector]: https://webkit.org/web-inspector/enabling-web-inspector/
[mp-selfie]: https://github.com/google-ai-edge/mediapipe/blob/master/docs/solutions/selfie_segmentation.md
[mediapipe-bundle]: https://cdn.jsdelivr.net/npm/@mediapipe/selfie_segmentation@0.1.1675465747/selfie_segmentation.js
[webkit-commit]: https://github.com/WebKit/WebKit/commit/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7
[wk-video-draw]: https://github.com/WebKit/WebKit/blob/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7/Source/WebCore/html/canvas/CanvasRenderingContext2DBase.cpp#L2264-L2265
[wk-use-cg]: https://github.com/WebKit/WebKit/blob/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7/Source/WebCore/html/canvas/CanvasRenderingContext2DBase.cpp#L2262
[wk-draw-native]: https://github.com/WebKit/WebKit/blob/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7/Source/WebCore/platform/graphics/GraphicsContext.h#L263
[wk-raster-default]: https://github.com/WebKit/WebKit/blob/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7/Source/WebCore/platform/graphics/RasterDrawingOptions.h#L121
[wk-source-over]: https://github.com/WebKit/WebKit/blob/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7/Source/WebCore/platform/graphics/GraphicsTypes.h#L43
[wk-cg-blend]: https://github.com/WebKit/WebKit/blob/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7/Source/WebCore/platform/graphics/cg/GraphicsContextCG.cpp#L489
[wk-bitmap-composite]: https://github.com/WebKit/WebKit/blob/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7/Source/WebCore/html/canvas/CanvasRenderingContext2DBase.cpp#L2323
[wk-ms-header]: https://github.com/WebKit/WebKit/blob/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7/Source/WebCore/platform/graphics/avfoundation/objc/MediaPlayerPrivateMediaStreamAVFObjC.h
[wk-base-native]: https://github.com/WebKit/WebKit/blob/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7/Source/WebCore/platform/graphics/MediaPlayerPrivate.h#L212
[wk-paint-fallback]: https://github.com/WebKit/WebKit/blob/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7/Source/WebCore/html/canvas/CanvasRenderingContext2DBase.cpp#L2276
[wk-ms-paint]: https://github.com/WebKit/WebKit/blob/74fe1595a60a6d9e3df91a87aa6d3f5acb4c9cc7/Source/WebCore/platform/graphics/avfoundation/objc/MediaPlayerPrivateMediaStreamAVFObjC.mm#L1125-L1147
[cloudflare-pages]: https://developers.cloudflare.com/pages/
[playwright]: https://playwright.dev/
[playwright-webkit]: https://playwright.dev/docs/browsers
[april-post]: {% post_url 2025-04-11-Some-thoughts-about-AI %}
[september-post]: {% post_url 2026-09-26-ai-is-going-to-replace-most-work-but-should-it-right-now %}
[gpt-4o]: https://openai.com/index/hello-gpt-4o/
[o1]: https://openai.com/index/learning-to-reason-with-llms/
[deep-research]: https://openai.com/index/introducing-deep-research/
[tool-calling]: https://developers.openai.com/api/docs/guides/function-calling
[mcp]: https://www.anthropic.com/news/model-context-protocol
[agent-skills]: https://agentskills.io/
[speech-recognition]: https://en.wikipedia.org/wiki/Speech_recognition
