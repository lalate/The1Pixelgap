# Chapter 5: The Eye of God Was Watching

## Scene 1: Decryption

Three days after the data center.

Mikoto's shared office was littered with documents and empty coffee cups. Chen's laptop lay open on the worktable. The screen still displayed the BitLocker recovery key input screen.

"—Found it."

Shuya's voice cut through the tired air.

He had opened the cache area of the external HDD. The pile of "evacuated files" discovered in Chapter 4. Among them, a text file with a name easy to overlook.

`recovery_key_backup.txt`

"—No way."

He opened the file. Forty-eight alphanumeric characters. The BitLocker recovery key.

"Left in the staging directory."

"So he encrypted it—but forgot to delete the temp file he used before executing?"

Mikoto peered at the screen from behind Shuya.

"Chen was cautious. But he wasn't perfect. So focused on building the great wall of encryption that he forgot to delete a single file at his feet."

"—He's only human."

Shuya typed the forty-eight characters and pressed Enter.

The screen flickered for a moment—and the desktop appeared.

A plain blue wallpaper. Only a handful of icons. A financial logs folder. A scripts folder. And one unnamed folder.

Shuya opened the financial logs folder.

Inside was a neatly organized collection of CSV files. Transfer records to the Cayman Islands account. Date, time, amount, source server. Every transaction managed like an Excel spreadsheet.

"—This is it."

Mikoto looked over his shoulder.

"What about the backdoor source code?"

Shuya opened the scripts folder. A dozen or so Python scripts. Each one meticulously commented, as if anticipating someone other than himself would read the code.

And then—he opened the unnamed folder.

Inside was a single image file.

PNG format. No filename, only a date timestamp. Shuya opened it.

On the screen appeared—a screenshot of VisualPdfDiff's auto-calibration settings screen.

"This bastard..."

Shuya's voice was low.

"—He checked the Eye of God's tolerance range in advance."

The image showed the auto-calibration settings. Default tolerances—thresholds for color difference, positional deviation, contrast. Chen had micro-adjusted the PDF amounts to stay within those ranges.

"So he was using our tools against us."

Anger seeped into Mikoto's voice.

"Exactly. He knew precisely the 'blind spot' range of the Eye of God and altered the data within it. The system reports 'No issues.' Humans trust that. A perfect scheme."

Shuya took his hands off the keyboard.

The monitor's glow lit his face. Three days of fatigue had finally settled on his shoulders.

"—But it's over."

He said.

"It's over now."

## Scene 2: The Report

Otemachi. The building housing the Financial Services Agency.

Shuya was dressed in a suit. It had been six months since he last wore a tie. His reflection in the entrance hall mirror looked somehow like someone else.

He stated his business at reception. No appointment. He just had to show what he'd brought.

"I have evidence of internal fraud at Cybuster Systems."

The receptionist, slightly startled, called her supervisor. A few minutes later, Shuya was shown into a meeting room.

He placed three USB drives on the table.

The first—all XOR composite image data. The images of that red line Shuya discovered, plus all subsequent verification results.

The second—the PDF structure analysis report. Object tree analysis results via UglyToad.PdfPig. The process by which the three-layer verification exposed the structure that appeared "correct" at the logical layer.

The third—the absolute coordinate measurement results and the complete DPI normalization log. The 4096% magnified image via SkiaSharp. Evidence of the invisible layer hidden in the physical layer.

Plus—a complete clone of Chen's laptop. Financial logs. Backdoor source code. And that screenshot.

"This is my report."

Shuya placed a nearly hundred-page report on the table. The cover simply read: "Eye of God Verification Report."

In the meeting room were two officials from the Financial Services Agency and one detective from the Tokyo Metropolitan Police's Cyber Crime Division.

One of the officials picked up a USB drive, examined it for a moment, and said:

"—You've done well. Remarkable that you got this far."

Shuya nodded briefly.

He felt nothing special at the words. He'd just done what needed to be done.

Outside, the November sunlight was brighter than expected.

## Scene 3: The Eye of God's Log

One week after the report.

Shuya was called to a meeting room at Digital Forensics Corp. Across from him sat Washizu. And the system administrator from R&D—the engineer who had worked alongside the chief engineer for years, operating the Eye of God.

The air in the room was heavy with silence and tension.

"Mr. Kiryu. There's something we need to tell you."

The system administrator spoke.

"The Eye of God has been storing all processing results since it went into operation."

Shuya needed a few seconds to process the meaning of those words.

"—All of them?"

"Yes. All XOR composite images. All auto-calibration measurements. All data extracted by the object inspector. Everything saved as logs with processing timestamps."

He brought up a log list on a tablet. Thousands of entries, arranged neatly in chronological order.

The first entry dated back to approximately two years before Shuya joined the company. It perfectly coincided with when Chen had begun altering PDFs.

"Why... why did no one notice until now?"

Shuya's voice trembled slightly.

The system administrator answered quietly.

"Per contract, the Eye of God only outputs 'verification pass/fail' results. The log storage was an R&D internal operational design. IA section only saw 'the auto-judgment results'; they didn't know the stored logs existed."

"Furthermore—"

The system administrator continued, manipulating the tablet.

"The logs are saved in R&D's proprietary compressed format. The contents cannot be deciphered without a dedicated parser. IA section was never even provided with that parser. In other words—'it was visible, but unreadable.'"

"Who designed it this way?"

"—The chief engineer."

Shuya caught his breath.

The chief engineer. The former mainframe engineer. The man with the philosophy of IO layer wrapping.

"One of his design principles is 'always insert a log at the output IO layer.' The reason is—"

"—For a hardware-free verification environment."

Shuya completed the sentence.

"Record all inputs and outputs. Keep them in a state where they can be replayed and verified at any time. That's the chief engineer's fundamental principle."

"Exactly."

The system administrator's mouth relaxed slightly.

"The Eye of God was logging all its processing. The AI auto-judged everything as 'within tolerance.' But—the system itself was recording everything continuously."

Washizu spoke. His voice was hoarse.

"—The MCP port too."

"Yes."

The system administrator nodded.

"R&D had experimentally implemented a port on the Eye of God to accept external verification requests. Traces of Chen remotely monitoring calibration values through this port are recorded in the logs."

Silence fell over the meeting room.

It was Washizu who broke it.

"—The suspension was to protect you."

Shuya looked up. Washizu's gaze was fixed outside the meeting room window, on the distant skyline.

"Security team had the USB trail. If I hadn't made it a suspension, it would've been termination, or worse. So I made it 'my order' to stop the investigation. I told you to stop because I wanted to keep you from going deeper."

"Chief..."

"But you didn't stop. And in the end—that was the right call."

For the first time, Washizu looked directly into Shuya's eyes. Deep in his gaze, Shuya discovered something he'd never seen before—a shade of trust toward the young verifier he had tried to keep at arm's length.

"After the suspension, I secretly submitted a report documenting the timeline of your investigation. That I had stopped you, that you continued anyway—everything. If you had failed, I was prepared to take responsibility."

Shuya couldn't speak. The man who had said in that conference room in Chapter 3 that "organizations choose stability over truth" had, at the very last moment—chosen truth over the organization.

"Thank you."

That was all he could finally get out.

The atmosphere in the room shifted slightly. Shuya turned his gaze back to the tablet, scrolling through the log list. From the first alteration two years ago to his own verification a week ago. Every single operation recorded, not a single second missing.

Chen thought he had fooled the Eye of God. That if he kept within the auto-judgment threshold, no one would notice.

But the Eye of God was watching.

Deep in the logs that were never reported to anyone. Silently, it recorded everything.

"—The AI didn't tell us."

Shuya murmured to himself.

"But it was watching."

Outside the window, the setting sun was beginning to paint the business district red.

## Scene 4: The Newspaper

Several days later.

Shuya's apartment. Seven in the morning.

He woke before his alarm. Winter morning light streamed through the gap in the curtains. He got out of bed and made coffee in the kitchen. The steam from the drip rose white in the cold air.

He unfolded the newspaper on the table. A small article in the business section.

It read:

**"Cybuster Systems Sues Former CFO—Payment Fraud"**

The article body was barely ten lines. Chen had been detained in a certain country on suspicion of international financial crimes. Extradition to Japan was being considered. Cybuster Systems' stock had fallen 15 percent from the previous day.

Shuya took a sip of coffee. Bitterness spread slowly across his tongue.

A smaller article than he'd expected. All that he'd been through—that night's 4096% magnification. The silence of the data center. The three-layer framework in the late-night coffee chain. The unbroken chain of tension—all packed into a ten-line article.

He felt a little empty.

But that was fine, he thought. What he'd done wasn't meant to make headlines. He'd just done the right thing.

Outside the window, a commuter train passed.

Another day was beginning.

## Scene 5: Return to Routine

Three days after the suspension was lifted.

The Digital Forensics Corp. office was wrapped in late-night silence. The clock had passed 11 PM. Half the fluorescent lights were off; only the glow of monitors dimly illuminated the room.

Shuya sat at his desk.

In front of him, three monitors. A log viewer on the left. The Eye of God's main screen in the center. XOR composite mode on the right.

Batch processing was running tonight as well. Hundreds of PDFs were automatically queued and processed one by one. Auto-Screening displayed "No Issues" for every file.

Shuya moved the mouse.

The cursor hovered over the XOR composite mode icon. Click.

The screen switched.

—It was completely black.

Nothing. No discrepancy, no dissonance. Just perfect black, filling the entire screen.

It was proof that nothing was wrong. Evidence that every PDF perfectly matched between old and new.

He stared at that black screen for a while.

Then his smartphone vibrated.

A call from Mikoto.

"—Hello."

`'Yo. Still alive?'`

"...Barely."

`'You heading home today?'`

"Just a bit more."

`'Yeah? ...Hey, Shuya.'`

"What?"

`'Find me the next interesting case.'`

Shuya's mouth relaxed slightly.

"—Yeah."

A few seconds of silence without hanging up.

`'Good night.'`

"Yeah. Good night."

The call ended. He placed the phone on his desk and looked at the monitor again.

A completely black screen.

Nothing out of the ordinary. And that was fine.

But he was aware that something inside him had changed slightly.

His sensitivity to dissonance. The nose for the tiny gaps between the surface of data and what lay beneath. That sense was different from before.

He closed XOR composite mode with the mouse. The screen returned to the standard monitoring view.

And he began typing.

To check tomorrow's batch processing settings.

**─THE END─**
