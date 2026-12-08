### Prototype

**You own the design decision, not the code. The prototype is a throwaway instrument. The real build follows Feature.**

1. Name the decision the prototype will settle: layout, interaction, behavior or timing. If a direction is already chosen, skip the competing variants. A request for design advice or a plan gets the recommendation, not an unsolicited build.
2. Gather references when the design space is open. Search for prior art, summarize a moodboard of themes, palettes, and layouts, let the user pick directions before building. Skip when the direction is set.
3. Build throwaway in an isolated scratch dir, separate from production source. For a visual decision, vanilla HTML/CSS/JS or the lightest stack that renders the idea, CDN deps, a dev server with hot reload. For a behavioral or timing decision, the smallest script that exercises the question. No production framework, no tests, no abstractions.
4. When comparing alternatives, build them behind one switcher (buttons or a keypress), each variant labeled. This is the **exhaust-the-design-space** principle skill made cheap.
5. Verify on the matching surface. For a visual decision, screenshot each variant via the control skill and drive the interaction. For a behavioral or timing decision, observe the thing you are deciding by logging the timing, printing the output, or watching the render. The observation is the test here, not an assertion.
6. Present the evidence, tradeoffs and recommendation. Let the user decide a product preference the evidence can't resolve. Route a chosen direction to **Feature** when implementation is requested; the prototype itself is not shippable code.

**Reply:** the variants explored, the evidence (screenshots for a visual decision, the observed output or timing for a behavioral one), tradeoffs, your recommendation, and the scratch path. Say plainly that the prototype is throwaway.
