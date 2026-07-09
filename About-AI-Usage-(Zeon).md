I've been seeing this claim pop up more and more lately, so let's just address it head on: Arvor Linux is not built on AI-generated code. That accusation is false, and frankly it's a little frustrating to see repeated as if it were established fact, because it erases a lot of actual engineering work that goes into this project every single day.

I want to be clear about something first: I'm not against AI tools as a concept, and I'm not going to pretend the broader dev world doesn't use them. But "does this project use AI" and "is this project AI slop" are two completely different questions, and the accusation being thrown around conflates them. Arvor isn't a distro where code gets generated, glanced at, and merged. Every single piece of code that goes into these repositories passes through a deliberate, three-stage process before it's ever considered stable enough to reach a user's machine.

Here's exactly what that looks like.

Stage 1: Compile clean, in isolation

Before anything is trusted, it has to build. Every piece of code (even human code) gets compiled inside a clean, isolated VM specifically so we can catch hidden dependency issues, environment quirks, or compilation errors that might not show up on a dev machine that's already got half of Debian installed on it. A clean environment doesn't lie to you.

For anything I've personally written, there's an extra step before that: I compile it locally first, on my own machine, before it ever gets pushed to the VM for verification. That's not a formality. That's me making sure I'm not wasting the pipeline's time with something I already know is broken.

Stage 2: Push it, see what it can do

Once something compiles cleanly, it moves to a high-performance VM environment — 4-core CPU passthrough, 8GB of RAM, 128GB of storage. This stage isn't about stress-testing scarcity, it's about the opposite: giving the software every resource it could reasonably want, so we can evaluate what it actually does under good conditions. Does it behave the way it's supposed to? Does it hold up under real use, not just a quick smoke test? This is where we find out.

Stage 3: Make it survive with less

This is the stage that actually matters most to me, because it's the one that reflects what Arvor is supposed to be. After a piece of software proves itself in a generous environment, it has to go through the opposite gauntlet: a 2-core CPU, 4GB of RAM, 32GB of storage VM, deliberately built to simulate older or weaker hardware. If something can't run smoothly there, it doesn't ship — full stop. This isn't a bureaucratic checkbox. Arvor's entire philosophy is built around user-controlled, snapshot-based systems that don't demand cutting-edge hardware to feel usable. If the low-spec stage fails, the whole point of the project fails with it.

Why this matters

None of this is about being defensive for the sake of it. It's about the fact that this project represents a lot of hours, a lot of debugging sessions that went past midnight, and a lot of decisions that were made deliberately rather than generated. When people label something "AI slop" without knowing what actually happens behind the scenes, it flattens all of that into a lazy dismissal. I'd rather just show the process than argue about it.

So that's the pipeline, laid out plainly. Compile clean. Push it hard. Make it suffer on weak hardware. Three stages, no shortcuts, nothing merged on faith. If that's slow, so be it — I'd rather ship something that's actually been through the wringer than something that just looks finished.

That's the bottom line. Arvor Linux is built on real engineering, real testing, and a genuine effort to make something that works well on hardware that isn't top of the line. Call it what you want, but call it that.