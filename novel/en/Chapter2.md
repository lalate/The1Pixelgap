# Chapter 2: The Demon of Floating Point

## Scene 1: Analysis at Home

Three days had passed since that night.

Shuya sat facing his notebook PC in his six-tatami studio apartment. An old reinforced-concrete building in the Tokyo suburbs. Through the wall, the faint sound of his neighbor's television leaked in. He put on earphones, shutting out the noise.

On his desk lay the USB drive from that night. Three coffee cups stacked in the same spot. His third all-nighter.

The Eye of God's auto-detection results still insisted "No difference." No matter how many times he re-ran Auto-Screening, it evaluated that line as "Within allowable error range." The judgment that it didn't exceed the threshold was mechanically correct.

But the line existed.

Shuya minimized the Eye of God viewer and launched a hex dump tool instead. He opened the raw binaries of the old and new PDFs side by side. Strings of human-unreadable characters lined up in two windows.

Before diving into the raw bytes, he stopped. He had to rule out the simplest explanation first: rendering engine differences. Crystal Reports and DevExpress—the two frameworks didn't render PDFs identically. Font hinting, anti-aliasing, sub-pixel positioning—any of these could produce a trace that looked like a tamper. He spent two hours cross-referencing technical documentation, comparing rendering algorithms. Each source confirmed the same conclusion: a library bug would produce scattered micro-differences across the entire page, not a single isolated byte in a single object. This wasn't engine drift.

He focused on the cross-reference table. An index of the PDF's internal structure. He scrolled through the old PDF's table, comparing it visually against the same positions in the new one.

An hour passed. His eyes blurred. He glanced at his wrist without thinking—his father's mechanical watch showed 1:47 AM. The second hand swept forward, unhurried. He rolled his shoulders and went back to the screen.

On the office's 23-inch monitor, the anomaly had been unmistakable—a raw, visceral presence. Here on his laptop screen, the same data looked almost ordinary. The smaller display muted the difference. He zoomed in. Out. Adjusted the gamma. It was still there—but smaller, quieter. He began to doubt what he had seen in the office.

Two hours. His neck ached.

And then—at the end of the third hour, he found it.

A specific entry in the cross-reference table. Object number 2048. Between the old and new PDFs, the referenced byte offset was off by a single byte. The object that entry pointed to was the fractional data in the form's "amount field."

Shuya traced the offset. He extracted the raw data of Object 2048 and displayed it in hex. Old and new, side by side.

The difference was a single digit in the third decimal place.

Old PDF: 0A 03 E8 3F
New PDF: 0A 03 E9 3F

—No, wait. The third byte was subtly different. Old PDF was `E8`, new PDF was `E9`. A difference of just one bit in the trailing digit of an IEEE 754 single-precision floating-point number—the least significant bit of the mantissa.

A rounding error from fractional processing had been embedded here.

Shuya straightened his back and covered his face with both hands. Nerves flickered behind his eyes. A feeling of excitement and exhaustion mixed together.

"...This isn't coincidence."

His voice faded into the room's damp air.

His first thought was Washizu. The man had the access, the authority to plant something in the middleware. Shuya's former job had taught him that middle managers always protected themselves first. He pulled up what limited access logs he could reach remotely. Washizu's credentials showed nothing unusual. Clean. Either he was uninvolved, or he was far better at covering his tracks than Shuya could verify tonight. He filed the question away and looked at the numbers again.

He reached for his smartphone, opened a notes app, and scribbled down numbers.

Delay: **3 milliseconds**.
Per-transaction fraction: **$0.00001** (one hundred-thousandth of a cent).
Transaction frequency: tens of thousands per second.

A delay that should have been buried forever as "a microscopic network blink." But the $0.00001 fraction that these 3 milliseconds produced was being scraped daily from millions of transactions and pooled into some account somewhere.

Shuya opened a calculator app. 0.00001 × 3,000,000 (estimated daily transactions) × 365 days.

Approximately **$1,095**. Per year.

No—that was per settlement server. Cybuster Systems handled the payment infrastructure for at least five major Japanese financial institutions. Multiple servers. The multiplier effect of latency.

The scale was different. Hundreds of millions of dollars.

He dropped his pen on the desk. The plastic rolled with a sharp clatter. Beyond the window, the sky was beginning to lighten. Cold morning light seeped through the gap in the curtains.

Shuya stood up and began brewing fresh coffee in the kitchen. His hands trembled faintly as he set the filter in the dripper. The sound of hot water running through the filter was the only thing echoing in the room.

He inhaled the bitter aroma of coffee and thought.

Who, why, had planted this backdoor? The three-millisecond delay. The single-bit alteration. And—to hide it, had they even tampered with the PDF forms?

It was to deceive the eyes of the verifier. An alteration kept inside the threshold of auto-judgment. If Shuya hadn't checked XOR composite mode that night—it would have gone unnoticed forever.

"...Better call Mikoto."

He picked up his phone and opened his contacts.

## Scene 2: Analysis Session with Mikoto

Weekend afternoon. On the fourth floor of a Shibuya mixed-use building, Mikoto's monthly shared office was wrapped in a silence unimaginable from the street's bustle outside. The Keio Inokashira Line train passed by the window. A momentary roar, then silence returned.

Shuya and Mikoto stood before a whiteboard. The board was densely covered with formulas and diagrams in Shuya's handwriting. IEEE 754 single-precision floating-point bit structure. The relevant cross-reference table entry. A mapping table of altered locations and accounts.

Mikoto folded her arms, staring at the board. Jeans and a casual knit. Her serious mode attire.

"So—"

Mikoto began.

"You're saying they collect **$0.00001** generated by a **3-millisecond** delay, millions of times over?"

"Yes."

Shuya set down the whiteboard marker.

"A momentary time lag in payment queries running tens of thousands of times per second. In that gap, floating-point rounding errors occur. IEEE 754 single-precision floating-point numbers have limited representable digits. Especially in calculations with many decimal places, like currency, trailing-bit rounding happens frequently."

"The middleware uses a pool of worker threads," Shuya added, drawing a diagram on the board. "A 3ms delay re-routes the query to a different thread. Each thread's FPU carries slightly different rounding residues from prior operations. The delay doesn't create the error—it biases which thread handles it, and with it, the direction of the truncation."

"And they delay queries intentionally to create timing where rounding is more likely to occur."

"Exactly. Normal network latency is randomly distributed. But if a backdoor inserts a uniform 3ms delay under specific conditions, it can bias the direction of rounding errors."

Mikoto approached the board and traced Shuya's formulas with her finger.

"—Siphon the fractions to your own account. Each one is trash, but millions of transactions a year add up to hundreds of millions of dollars. Clever. No, disturbingly clever."

She turned and looked at Shuya.

"So where do you think the backdoor was planted?"

"Cybuster Systems' payment middleware. Likely disguised as a normal diff during the system migration."

"Evidence?"

"None yet. I'll build it."

Mikoto nodded and opened her notebook PC. The dry clatter of keys echoed through the room.

"I can introduce you to a former colleague who knows the internal structure of payment networks. He might be able to advise on how to verify the backdoor."

"I'd appreciate that."

Shuya returned to the whiteboard and picked up the marker. He added a new formula—pseudo-code to reproduce floating-point error propagation in concrete terms.

Mikoto spoke while looking at her screen.

"This is about how 0.1 can't be represented exactly in IEEE 754 single-precision, right?"

"Right. Decimal 0.1 becomes a repeating decimal in binary. So—"

"—So repeated operations accumulate error. And that accumulation gets biased in a specific direction by the controllable 3ms delay."

Mikoto finished his sentence. Her fingers danced across the keyboard. A short Python script appeared on the screen.

"Let's run a simulation. How much error 3ms of delay produces over ten thousand transactions."

Shuya peered at the screen from behind her. The monitor's light cast a pale blue glow on both their faces.

"—There it is."

Mikoto's voice fell quietly into the room. The screen showed that even with just ten thousand transactions, a statistically significant bias in error had emerged.

"Theoretically confirmed. Hypothesis proven."

Shuya said.

"Next—evidence."

The chief engineer's words echoed in the back of his mind—**if you wrap and record the IO layer, you can replay it anytime.** Then the evidence too must be sleeping somewhere in the records of some layer. That was how the chief engineer designed it. The logs had to be somewhere.

## Scene 3: Evidence

Four more days later. Late at night at home, Shuya was glued to his notebook screen.

Based on information from Mikoto's former colleague—Mishima—he was analyzing the log format of Cybuster Systems' payment servers. In the corner of his desktop, an R&D server system monitor was still open. syslogd, crond, sshd, mcp_server (port 8091)—among the list of processes, mcp_server was the only one unfamiliar to Shuya, but he assumed it was some service R&D was developing and thought nothing more of it. On the surface, "normal transaction delay logs." But extracted under specific conditions, a pattern emerged: 3ms delays inserted at regular intervals.

Shuya created a correlation table of the pattern against the PDF alteration points. Thousands of rows of data in an Excel sheet.

Left column: Transaction ID.
Middle column: Delay present/absent.
Right column: Corresponding PDF form fractional value.

The volume of data was enough to blur his focus. But he kept scrolling. One hour. Two.

At first, the correlation was weak. 0.512. Barely above noise. He adjusted the time window—0.487. Worse. He changed the extraction threshold—0.531. Each number sat squarely in the range of ordinary network jitter. He sat back, staring at the ceiling. He had been wrong. A long shot that had missed. For a long moment, his hand hovered over the mouse, ready to close the sheet.

But he didn't.

He had been filtering by absolute delay. What if the backdoor only triggered on specific transaction types—high-value transfers, cross-border settlements? He refactored the extraction. Ran it again.

And then—2:17 AM.

The correlation coefficient appeared on screen.

**0.9873**

Shuya stopped breathing.

0.9873. Near-perfect correlation. The transactions with injected delays and the form entries with altered fractions matched statistically. The probability of this number appearing by chance was astronomically low.

"—There it is."

He whispered. His voice trembled.

All the pieces had fallen into place. The existence of the query delay hack. The method of execution. The cover-up. And—a Cayman Islands account emerging as the beneficiary of the alteration.

Shuya moved his mouse to take a screenshot.

At that instant—

The cursor stopped moving.

The screen froze solid. Only the clock's second hand kept moving in the OS taskbar. But nothing could be clicked. No keyboard response.

A cold chill ran down Shuya's spine.

"—No way."

Five seconds later, the screen switched to a blue screen. White text lined up against an inorganic background.

`CRITICAL_PROCESS_DIED`
`STOP: 0x000000EF`

He pressed and held the power button. Nothing happened. The keyboard LEDs went out, one by one.

Reboot. Manufacturer logo. Windows loading—

"—Ah."

A voiceless sound escaped from the back of his throat.

The storage wasn't recognized. On the BIOS screen, the SSD displayed "Not Detected."

He tried rebooting several times. Same result. The SSD was physically silent.

Remote wipe. MDM wipe function—under the company's BYOD policy, Shuya's personal PC had verification tool certificates and an MDM client installed. It had been remotely triggered, functioning as a backdoor.

Shuya sat motionless, both hands on the keyboard. His fingertips were cold. No—his entire body was cold. It took several seconds to register that the screen before him was pure black, showing nothing.

All the data was gone. A week's worth of analysis results. Screenshots. The correlation table. The hex dump comparison data.

On his desk, only that USB drive remained—the three snapshots he had brought from the office that first night.

## Scene 4: Falling Behind

3:00 AM. Shuya held his phone to his ear, sitting on the edge of his bed. The notebook PC had become a paperweight, left closed on the desk. He hadn't turned on the room light. Only the streetlamp filtering through the curtain gap dimly illuminated the room.

"—So they got everything?"

Mikoto's voice came through the receiver. Her attempt to stay calm only underscored the gravity of the situation.

"Yeah. MDM wipe. The entire SSD was wiped remotely. Irrecoverable."

"Backups?"

"...None."

Silence. Shuya mulled over the meaning of his own words.

He had refused to trust external storage or cloud backups for data confidentiality. This was the result.

"The USB?"

"Safe. Only the first night's snapshots remain. But that's it. The correlation table, the hex dump, the simulation results—all gone."

"Shuya. Listen to me."

Mikoto's tone had changed. Her serious voice.

"That means they know what we're doing. And fast. It's been less than two hours since you finished the correlation table."

Shuya said nothing.

"Which means—we're being monitored. Your home network, your PC contents. Your connection, your ISP—they've identified everything."

"...I know."

"What now?"

Shuya looked out the window. Streetlight glow wet the asphalt. Rain had begun to fall without him noticing.

"Start over from scratch. But offline this time."

"Where?"

"Not sure yet. Can I use your shared office?"

"Fine. But one condition."

"What?"

"Don't do this alone. I'm in this now. We see it through to the end."

Shuya paused, then said:

"—Deal."

After hanging up, he sat in the dark for a while. His left hand moved unconsciously, turning the watch crown backward. Free-spinning. The feel of gears with no resistance. The time his father's keepsake marked would never return. He did it three times, then lowered his hand. He rubbed his cold palms against his thighs. The sound of rain tapped against the window glass.

Monitored. His home, his PC, his connection.

But on the flip side—it was proof he was on the right track. No one would bother striking at a pointless investigation.

---

He thought about thresholds.

Pass or fail. Zero or one. The human mind craved that clarity. The AI's verdict of "Pass" was a dispensation—it let the organization sleep soundly, let people stop thinking. But there was no line between normal and abnormal. Only an arbitrary agreement called the "allowable error range," thin as ice.

Chen had slipped hundreds of millions of dollars into that gap. The AI hadn't failed to notice—it had been ordered to look away, following a tolerance someone had preset.

The system answered like never before. But behind each condensed answer, raw IO records—2.81 million of them in the Eye of God alone—stacked like unexamined corpses. That was the weight of the truth that people had chosen not to see.

Some feared AI would one day dominate humanity. The real danger was the opposite: that AI would remain faithfully obedient to human complacency, painting over the world's distortions as "allowable error," while beneath the painted-over pixels, cracks spread beyond repair.

The screen before him showed perfect black. The XOR composite's verdict of "No difference." But in that dark abyss, the next single pixel might already be baring its teeth.

And there was no guarantee the next person to notice it would be another obsessive like him.
