# Chapter 1: One Pixel Gap

## Scene 1: Silent Night Watch

It was past ten in the evening.

On the sixteenth floor of an Otemachi office building, the Verification Department of Digital Forensics Inc. had fallen into a silence that made the daytime bustle seem like a lie. The low hum of the air conditioning accumulated from the ceiling; several fluorescent lights had passed their automatic shutoff time, leaving the back half of the floor submerged in dim shadow.

KIRYU Shuya sat at his desk, facing two twenty-three-inch monitors. On the left screen, a list of verification reports. On the right, the "Eye of God"—the company's in-house document integrity verification system—displayed its viewer. Both screens showed the quiet calm appropriate for a mild overtime session.

Steam rose from his coffee cup, faintly distorting the monitor's light. The bitter aroma of dark roast brushed his nostrils. His left ring finger, resting on the keyboard, unconsciously tapped the Ctrl key twice. A habit from zoom operations. The empty viewer screen doubled in magnification.

"...No issues, huh."

He didn't need to confirm out loud. The verification reports, climbing steadily upward, neatly lined up the results of the Eye of God's automatic screening—Auto-Screening—which had background-scanned all files. The consolidated financial statements of listed company Group Y, reissued following the system migration from Crystal Reports to DevExpress. The comparison verification of old and new PDFs had returned "No action required" for every single file.

The fluorescent ballast ticked with a faint electronic noise. There was no other sound. The entire office was as quiet as if it were holding its breath.

Shuya gripped the mouse with his right hand and checked the viewer settings. The automatic judgment threshold was at default. The visual layer's XOR composite mode—bitwise XOR of comparison pixels, highlighting mismatches—was enabled by default. This was a setting he had changed himself. The chief engineer in R&D had said it: "Don't trust the summary data that APIs and tools output. Look at the raw output directly." Following that advice, Shuya always kept XOR composite as his default.

The screen was pure black. The green monochrome RGB blend indicating perfect matches had never needed to be toggled. Today's work was ending without incident.

Shuya took a sip of coffee. It was already lukewarm. The office silence wrapped around him. This routine was his everyday. Nothing being wrong was the greatest proof of all.

The radiant heat from the monitors faintly warmed his face. A comfortable temperature. He glanced at the mechanical watch on his left wrist. A SEIKO, his father's keepsake—thirty years at an audit firm, never missed a discrepancy, he used to say. The time read 10:15 PM.

"...Two more files, then I'll call it a night."

Shuya hit Ctrl+Tab to shift focus to the verification report. Auto-Screening showed the last two files as "No action required." At the edge of the screen, he idly watched the progress bar reach one hundred percent. Beside the progress bar, the R&D server's storage usage was displayed—`/var/eye-of-god/logs/` —a cluster of files with an unfamiliar `.eol` extension eating up capacity. But Shuya's attention had already moved to the verification results.

The relief of routine loosened his shoulders. Nothing unusual today. That was the best outcome.

He pressed Ctrl+Shift+X—at some point, checking XOR composite mode had become a conditioned reflex. The viewer screen flickered for an instant.

Across the pitch-black screen ran an extremely faint line of neon green.

Shuya's fingers stopped on the keyboard.

For a moment, he doubted his eyes. He blinked twice. But the line did not disappear. He unconsciously reached out his right hand and wiped the monitor surface with his index finger. Only the dry sensation of the LCD panel remained. The line continued to glow in the same position, slipping past beneath his finger.

A dead pixel? A physical display failure—that was his first thought. He dragged the viewer window to the left monitor. A thin sheen of sweat formed on his palm as it gripped the mouse. On the left monitor too, the line appeared at the same coordinates.

An application issue, then? He closed the Eye of God viewer and restarted it. The splash screen appeared, and after a few seconds the viewer loaded. Open PDF. Open Target PDF. Execute comparison.

The line was still there.

Same position. Same length. Same luminance.

Neither a monitor failure nor an application bug. This line existed in the data itself. XOR composite mode returns pure black only when two images match perfectly. Even a single bit of difference makes that pixel glow. This neon luminescence was the rigorous proof that a "difference" existed somewhere.

The auto-judgment reported "No difference. Within allowable error range." Auto-Screening still displayed "No action required."

But the screen was definitely glowing, thinly.

Shuya gripped the mouse with his right hand and clicked the area with the line. The viewer displayed coordinates. X=1024.0014, Y=768.0000—the corner of the amount field. The instant he confirmed the position, his finger was already hitting Ctrl++.

200 percent. The line thickened slightly.

400 percent. It was clearly not anti-aliasing blur. A straight line. It had a sharp edge at the pixel level.

800 percent. Most of the screen dissolved into a mosaic of pixels, but the line alone held its shape.

"...That's wrong."

The words escaped him. It happened when the third Ctrl++ pushed the magnification to 4096 percent. The monitor's pale blue light illuminated his face. In that light, a single straight line emerged like a bared fang.

Shuya switched to RGB blend mode. Against a green background—the color indicating matches—a single red line rose sharply into view. RGB blend displays differences that exist only on the Base side in red. Which meant this line did not exist in the new PDF; it existed only in the old one.

He unconsciously raised his left hand and pinched the watch crown between thumb and forefinger. Turned it backward. A faint sensation of spinning freely—reverse winding does nothing on a mechanical watch. But he couldn't stop his fingers. A keepsake from his father. His fingers still sought the futility of reverse-winding a watch that had only ever marked the truth. The cold touch of metal reached his fingertips. Beneath his skin, as if responding to the slow pulse of blood, his heartbeat quickened.

Not a monitor failure. Not an application bug. The world itself—the data itself—was distorted.

A line existing only in the old system's PDF, born of the migration process. Twenty-six pixels long, skirting the edge of the amount field. The auto-judgment had evaluated it as "Within allowable error range."

But Shuya's eyes said otherwise.

## Scene 2: Raising the Magnification

Shuya pushed the magnification further. Each time his finger hit Ctrl++, SkiaSharp's tile rendering updated the display. At the corner of the screen, coordinates and current magnification overlaid in white text. 8192 percent. 16384 percent. Then the limit: 25600 percent—two hundred and fifty-six times.

The red line was there. Clearly, sharply, present. Twenty-six pixels long. Exactly one pixel wide. It skimmed the edge of the numeral "3" in the amount field.

It was not anti-aliasing bleed. Not incidental artifacts from rendering engine differences. The shape was such that no one could have drawn it except deliberately, with intent.

Shuya overlaid the physical grid. Micrometer-precision grid lines traced across the screen. He confirmed numerically that the auto-calibration was functioning correctly. The DPI scaling factor was calculated accurately to the fourth decimal place.

The line's displacement from the integer grid was exactly one micrometer in absolute coordinates—a deviation no auto-threshold would flag.

He leaned back in his chair. The monitor's radiant heat faintly touched his face. The temperature that had felt comfortable moments ago was now unpleasant. His fingers resting on the keyboard trembled slightly.

He didn't want to acknowledge it.

But the visual layer had captured it. That one-pixel gap. The gap that auto-judgment had evaluated as "No problem"—his naked eye had caught it.

Shuya took three snapshots. The XOR composite image. A capture with the physical grid overlaid. The auto-calibration log screen.

## Scene 3: Confirmation and Denial

11:30 PM. Shuya picked up his phone. He stared at the name "WASHIZU Keigo" on the screen for a few seconds, then pressed the call button. After three rings, a sleepy voice answered.

"...Yes."

"Chief, it's Kiryu. I was checking the batch verification results at the office."

"Ah, Group Y's migration verification. No issues, right? The report can wait until tomorrow—go home."

"No, in the XOR composite—"

"The AI says no issues, doesn't it?"

Washizu's voice was tinged with irritation. Shuya pressed on.

"The auto-judgment shows 'Within allowable error range.' But when I check RGB blend, I can see a one-pixel-wide straight line that exists only on the Base side. Auto-calibration is normal. The physical grid confirms the difference exists."

A deep sigh came through the phone.

"Kiryu. Your own R&D department developed that verification system, didn't they? The developers say there's no problem. The AI says there's no problem. And I can't delay the delivery schedule over a 'suspicious line' you found alone in the middle of the night."

"But—"

"Submit the report by the end of this week. That's all."

The call ended abruptly. The dry electronic tone of the disconnected line echoed emptily through the dark office.

Shuya placed his phone on the desk. He stared at the screen until it automatically turned off.

He pulled a USB drive from his drawer. The snapshot image file. The auto-calibration log. The physical grid measurement data. He copied the three files to the USB. The progress bar advanced impersonally to the right.

After confirming the backup was complete, he put the USB in his pocket. Then he drained the last of the lukewarm coffee from his cup.

It was bitter. Completely cold.

## Scene 4: Reunion with Mikoto

Past midnight. A late-night café on a side street one block from the Otemachi intersection. Shuya and one other customer were the only ones inside. Background jazz piano faintly vibrated the air.

KUGAYAMA Mikoto, sitting across from him, stared at the snapshots displayed on her notebook screen without touching her coffee. She was a freelance data analyst in her mid-thirties. They had met through a former colleague. Seemingly casual, but sharp underneath. That was Shuya's assessment.

"...This is XOR composite, right?"

Mikoto finally spoke. Her finger traced the red line on the screen.

"Yes. I confirmed it in RGB blend too. It exists only on the Base side."

"And the auto-judgment?"

"Within allowable error range. No problem."

Mikoto looked up from the display and met Shuya's eyes. There was a glint of amusement in her gaze.

"So the AI 'didn't notice,' huh."

"The system captured it. The AI just made an evaluation."

"And that 'just' is always the problem."

She took a sip of coffee, then called up the UglyToad.PdfPig analysis results. The object inspector displayed the PDF's internal vector coordinates.

"Doesn't seem like a font metric error either. Not a hinting difference. For a rendering engine artifact, the line position is... too intentional."

"You think so?"

"Yeah. That 'sense of wrongness' of yours—I like it. It's something AI doesn't have."

Mikoto said it in a light tone. But her eyes weren't smiling.

"You should look into it more seriously. This kind of deviation looks intentional."

Shuya didn't answer. Instead, he rolled the USB drive across the table with his fingertip. The friction between plastic and table surface transmitted as a faint vibration to his finger.

Ten minutes to one AM. Outside the window, a salaryman who had missed the last train was trying to hail a taxi. An everyday scene. But inside Shuya, something had already begun to move.

## Scene 5: The Way Home

On the Metropolitan Expressway. Shuya gripped the steering wheel, watching the succession of streetlights flow past. Wiper streaks traced arcs across the windshield. The faint smell of rain that had fallen during the day rose from the asphalt, carried into the car by the air conditioning.

Mikoto's words echoed in his mind.

*"It's something AI doesn't have."*

Memories of his previous job surfaced and faded intermittently, like the streetlights reflecting on the windshield. The system audit division of a megabank. The white-collar fraud he had discovered. The internal whistleblowing. The organization's willful blindness. The demotion. Back then too, he had been the only one who saw the anomaly.

"It's nothing"—that's what they told him then.

But this time was different.

The Eye of God had definitely captured the difference. XOR composite had illuminated the one-pixel gap. Auto-calibration was accurate. The physical grid had proven, in micrometer units, that the line truly existed.

The AI "didn't notice." But it "hadn't failed to see."

The system's log recorded everything.

Shuya pressed the accelerator. Each time the tires passed over a joint in the expressway, a low vibration traveled from the steering wheel to his palms. He could feel that vibration turning into a faint determination.

Investigate. Alone.

Even if the organization denied it, the system's log recorded the truth. And finding it was, for now, something only he could do.

On the night expressway, his car continued east.
