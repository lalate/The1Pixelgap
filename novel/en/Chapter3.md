# Chapter 3: The Silent Network

## Scene 1: Arriving at Work

The morning after his PC was wiped. Shuya came to the office an hour earlier than usual. He had slept less than two hours, but his mind was strangely clear. It was more of a calm that bordered on resignation.

The moment he stepped through the office door, the receptionist averted her eyes. Shuya ignored the dissonance and headed for his desk.

"Kiryu."

It was Washizu's voice. He wasn't in his suit yet, his shirt sleeves rolled to the elbows. Freshly arrived, apparently. But his face, instead of its usual sleepy expression, was tight with wariness.

"Got a minute?"

It wasn't the kind of atmosphere you could decline. Shuya followed Washizu without taking off his coat.

In a corner of the reception area. Choosing a spot away from prying eyes, Washizu spoke in a low voice.

"What were you doing on your home PC?"

"—Why do you ask?"

"Security team contacted me. Your USB drive has a history of being connected to a company PC. And that USB was involved in heavy data transfer through an external network last night."

Shuya bit his lip. That night, he had saved the snapshots to the USB in the office. That connection history had remained in the security logs.

"That USB was connected to your home PC. And that home PC crashed for some reason early this morning—right?"

Washizu's voice carried barely contained irritation.

"What were you investigating? Tell me honestly."

For an instant, Shuya hesitated. The red line in the XOR composite. The query delay hack. The Cayman Islands account. The correlation coefficient of 0.9873.

But just as he was about to speak, Washizu said first:

"—Stop the investigation now. I've explained your suspicions away as nothing. Don't dig any deeper."

"Chief—"

"Kiryu. I'm saying this for your own good."

Washizu's eyes seemed genuinely worried for Shuya. But beneath them, Shuya could sense a struggle—the determination to protect the organization warring with a reluctance to look away from the truth.

The IA section only looks at auto-judgment pass/fail results. There's no way the chief engineer would be satisfied with that. Shuya thought it, but didn't say it.

Shuya said nothing.

## Scene 2: Suspension

That afternoon. Shuya was called to a conference room, facing Washizu and the HR director across the table. The sky outside was overcast. The conference room's fluorescent lights cast sterile white onto the tabletop.

"Mr. Kiryu. Effective today, you are suspended for two weeks."

The HR director spoke in a tone that sounded like he was reading from a document.

"Reason: violation of internal regulations—unauthorized removal of information. Any objection?"

Shuya slowly shook his head.

"...No."

"If you have no objection, please sign here. You are to remain at home for the next two weeks. Entry to company premises and access to internal systems are prohibited."

A pen was placed on the desk. The cheap plastic sound echoed in the quiet room.

Shuya signed the document. His hand writing his own name looked strangely like someone else's. Across the table, Washizu's fingers were pressed against the edge—the nails white at the tips. He was holding the table as if steadying himself. For an instant, Washizu's eyes wavered, as if he was about to say something—then he shut his mouth, swallowing the words.

As he was leaving the conference room, Washizu said in a low voice:

"...I don't know what you found. But organizations choose stability over truth. Remember that."

Without turning around, Shuya closed the door.

The hallway was dim. Sunlight from the opposite window cast rectangular patterns on the floor. Walking across them, Shuya thought.

He knows too. That something is wrong. And still, he chose organizational stability.

A memory from his previous job resurfaced like a flashback. Internal whistleblowing. Demotion. Back then too, the organization had chosen stability over truth.

But this time was different.

Shuya gripped the USB drive in his pocket. The hard feel transmitted to his fingertips.

This time, he wouldn't run.

He walked to the office entrance. The security guard at the front desk glanced up from his monitor. His eyes drifted to Shuya's coat pocket—the slight bulge of the USB drive. Shuya's steps faltered for a fraction of a second. The guard stared at him. Then, without a word, he nodded and looked back at his screen. Shuya pushed through the glass doors. Outside, the damp morning air hit his face. Only then did he realize he had been holding his breath.

## Scene 3: Offline Strategy Meeting

The afternoon of his first suspension day. In a booth at the back of a Shibuya coffee chain, Shuya and Mikoto sat facing each other. The shop was in a slow period, with only a handful of customers. Steam from the espresso machine rose behind the register.

"Suspended, huh. At this point it's almost refreshing."

Mikoto said, wrapping both hands around her coffee cup. She seemed to be smiling, but her eyes weren't.

"Yeah. Now I don't have to hold back."

Shuya opened a notebook PC—a machine Mikoto had prepared, configured to be fully offline. Wi-Fi and Bluetooth both disabled. A completely isolated environment.

"Where do we start?"

"Three-layer architecture."

Shuya opened a text editor on the notebook to use as a whiteboard. His fingers moved without hesitation.

"The Eye of God's verification architecture has three layers. Visual layer—pixel-level comparison via XOR composite. Logical layer—PDF internal structure analysis with PdfPig. Physical layer—DPI normalization and absolute coordinate measurement."

Mikoto set down her coffee cup.

"—So we found the anomaly in the visual layer. Next we solidify the evidence in the logical and physical layers."

Shuya looked up.

"This three-layer structure is based on the chief engineer in R&D's philosophy. Wrap the IO layers, separate each into independently verifiable units. In short—it's designed so you can isolate what happened in which layer. Whether it's a visual anomaly, actual data tampering, or coordinate system error. All provable separately."

Shuya took a breath and continued.

"And—the chief always said: **if you wrap and record the IO layer, you can replay the world anytime.** Which means this system is designed to save not just pass/fail results, but the entire process as logs."

Shuya paused briefly, then continued.

"He also said: **'Someday, the logs themselves will speak.'** At the time, I had no idea what he meant. Now—I think I'm starting to understand, just a little."

"Meaning—"

"If all three layers return the same answer, it's not a coincidence. It's absolute evidence."

Mikoto stared at Shuya's face for a few seconds, then relaxed her mouth slightly.

"—I like it. Let's do it."

She opened her own PC. The dry sound of keystrokes dissolved into the quiet café.

"Let's build an investigation framework. Define verification items for each layer and the expected results."

Outside the window, the Inokashira Line train passed. A momentary roar, then silence returned.

Shuya placed his fingers on the keyboard. In this offline environment, unmonitored by anyone, he felt like he could finally breathe properly for the first time.

## Scene 4: Mishima's Testimony

The night of his second suspension day. A private room in an izakaya in Shimbashi.

Shuya and Mikoto sat across from a man—Mishima, Mikoto's former colleague, now an engineer at a payment processing company. Late thirties. Slightly heavyset, with a friendly smile. But when the conversation turned to payment systems, his eyes sharpened.

"—Query delay, huh."

Mishima said, chewing on a skewer of grilled meat. The smell of fat rose with the steam.

"In our industry, it's practically an urban legend. 'There are hackers who skim fractions with delays.' But I've never heard of it actually being done."

"Theoretically it's possible."

Shuya said. He wasn't touching the beer, drinking oolong tea instead.

"IEEE 754 single-precision floating-point numbers have limited representable range. Especially in calculations with many decimal places like payments, rounding occurs frequently. If you can bias that rounding in a consistent direction—"

"—Over millions of transactions over a long period, it becomes hundreds of millions of dollars. I know."

Mishima set down the skewer and looked directly at Shuya.

"But there's one thing that bothers me. Planting a backdoor in payment middleware is possible. Disguising it as a normal diff during system migration is possible too. The problem is—"

"—What?"

"The people who could embed that backdoor are extremely limited. People who understand the entire codebase, know what to plant in which layer to avoid detection. And who are in a position to control the migration project's overall schedule."

Mishima picked up another skewer.

"Inside Cybuster Systems, the people with that level of authority and knowledge—there aren't many. As far as I know, maybe three."

"Can you give me names?"

Mishima hesitated for a moment, then traced letters on the table with his finger.

──E.C.

"Edward Chen. CFO of the Japan office. Ostensibly the driver of the system migration project. What he's doing behind the scenes... that's beyond my knowledge."

Mishima picked up another skewer, narrowing his eyes as if recalling something.

"...Come to think of it, he asked me a strange question once. 'Does the Eye of God only store verification results? Or does it retain the raw data from processing too?' He was oddly insistent about it. Asked me multiple times."

Shuya frowned slightly at the words. But for now, there was more important information. He filed the question away in a corner of his memory and steered the conversation back.

Mikoto spoke.

"That alone isn't enough to identify him."

"No. But if you track this man's movements, something might surface."

Mishima raised his beer mug.

"Well, this is all just rumor. I don't know anything. And I haven't told you anything."

The clink of glasses echoed in the private room.

## Scene 5: The Full Picture—Convergence of Three Layers

Late at night on the third day of suspension. The Shibuya shared office.

Shuya and Mikoto had lined up the verification results from three days of intensive analysis. Only the monitors' glow illuminated the dim room. Outside the window, late-night Shibuya. Neon signs flickered silently.

"—They match."

Mikoto said. Her voice carried equal measures of fatigue and excitement.

Shuya organized the results.

**【Visual Layer】**
The red line in the XOR composite exists only in the old system PDF, on a specific object (the fractional data in the amount field). Auto-calibration functioned correctly; the difference definitely exists. Physical grid measurements also align. No room for doubt.

**【Logical Layer】**
Analysis of the object tree extracted with UglyToad.PdfPig revealed a pattern: the numerical objects in the old PDF's amount field were consistently "rounded" at the third decimal place compared to the new PDF. But—this was critical—at the text structure level, it parses correctly as "$1,000,000.00." Which means any standard OCR or audit tool would return "No anomaly." This was the camouflage of distorted logic—false logic.

Shuya explained the mechanism to Mikoto.

"The PDF's text layer is correct. To a human reader, the amounts appear correct. OCR would also report 'No issues.' That's the logical layer's trap."

"Then where are the fake numbers?"

"—We look at the physical layer."

**【Physical Layer】**
After DPI normalization, the absolute coordinates of the relevant objects matched perfectly between old and new. Not a layout discrepancy.

Then—rendering with SkiaSharp, magnified to 4096% in absolute coordinates.

There it was.

Behind the text, an **"invisible layer."** The outline of fake numbers placed a mere one micrometer offset, appearing to overlap to the naked eye. The rendering engine had faithfully executed the drawing commands—a different set of values, almost transparent glyphs, embedded as a graze only in the old system's PDF.

Mikoto stared at the screen and whispered:

"—This is what you were talking about..."

"Yeah."

Shuya said.

"Data can lie. But—pixels cannot."

The three-layer structure had fully converged.

The full picture of the query delay hack was as follows:

A backdoor was embedded in specific Cybuster Systems payment server clusters, adding intentional latency to transaction processing. The floating-point rounding errors caused by that latency—trash in the third and fourth decimal places of currency calculations—were biased by the 3ms delay and automatically transferred to a Cayman Islands account.

Each individual fraction was less than $0.00001. A momentary time lag in payment queries running tens of thousands of times per second. Trash born in that gap, accumulated millions of times over. Hundreds of millions of dollars per year.

The PDF amount alterations were a secondary operation to make the forms "appear consistent" after the transfers. The form values, altered in increments of $0.00001 from the original amounts, were detected by the Eye of God's XOR composite but fell within the auto-judgment's allowable error range.

──If Shuya hadn't habitually checked the XOR composite mode that night.

──If he had ignored the chief engineer's words, "Don't trust APIs."

──If he hadn't had the obsession to push the magnification to 4096%.

This fraud would never have come to light.

Before closing the session, Shuya loaded a saved IO log into the replay tool. The screen flickered—and the log regenerated the XOR composite sequence frame by frame. The red line appeared at the same offset, the same intensity. The system had recorded the world as it was, and the world confirmed what it said.

Shuya leaned back in his chair. The ceiling fluorescent lights were dazzling. For the first time in three days, he exhaled deeply.

"This isn't the end."

He said.

"—It's just begun."

Mikoto raised her coffee cup. Steam swayed whitely in the monitor light.

"Good work. So—what's next?"

"Chase Chen."

Shuya opened a new text file. The filename was a single character.

"—'E'"

Beyond the window, the neon signs of late-night Shibuya flickered in the rain. The door had been open. The laptop had been waiting. It didn't feel like a breakthrough. It felt like an invitation.
