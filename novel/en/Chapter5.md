# Chapter 5: The Eye of God Was Watching

## Scene 1: Decryption

Three days after the data center.

Mikoto's shared office was littered with documents and empty coffee cups. Chen's laptop lay open on the worktable. The screen still displayed the BitLocker recovery key input screen.

"—Found it."

Shuya's voice cut through the tired air.

He had opened the cache area of the external HDD. The pile of "evacuated files" left in the cache. Among them—not a text file, but a Python script.

`derive_key.py`

"A script...?"

Mikoto peered at the screen from behind Shuya.

Shuya opened the file. Dozens of lines of code. Comments, meticulously detailed.

```python
# ------------------------------------------------------------
# derive_key.py
# Seed = 0.9873
# Extract 100 txn_id where abs(correlation - 0.9873) < 0.001.
# Sort by unix_timestamp ASC.
# For each: concatenate float32(mantissa)[22:0] as little-endian bytes.
# SHA-256(repr(bytes)).hexdigest()[:48] = vault passphrase.
# ------------------------------------------------------------
```

Mikoto caught her breath.

"This—"

"Chen left it," Shuya said. "A vault that only he could open. But he designed the key to be computable—from his own crime data."

"So the seed value in this script—"

"—0.9873."

Shuya pointed at the edge of the monitor. The correlation coefficient they had calculated in Chapter 2. The number representing the statistical match between delayed transactions and falsified forms.

"He knew what he was leaving behind. He knew that anyone who followed him this far would understand what that number meant."

Mikoto nodded slowly.

"—'If you can reach this far, prove you can open it.' Is that it?"

Shuya typed the command to execute the script.

`$ python3 derive_key.py --csv ./financial_logs/`

A few seconds of silence. The cursor blinked.

And then—forty-eight alphanumeric characters appeared on screen.

"—Got it."

He copied the string and pasted it into the BitLocker recovery key input field. Pressed Enter.

The screen flickered for a moment—and the desktop appeared.

A plain blue wallpaper. Only a handful of icons. One of them caught his eye.

`VeraCrypt`

"—It's not over yet?"

Mikoto muttered under her breath.

Shuya launched VeraCrypt. He selected a single file on the desktop. No filename. No extension. Only a timestamp.

"A container file. Encrypting the whole OS wasn't enough—he locked the evidence in another vault on top of it."

"The key—the same passphrase?"

"Chen used the same key generation algorithm for both vaults. As an invitation—for whoever reached this far."

Shuya entered the same forty-eight characters into the prompt and clicked Mount.

A few seconds of loading. The progress bar ticked right.

—Mounted.

A drive appeared. Inside, three neatly organized folders—a financial logs folder, a scripts folder, and one unnamed folder.

Shuya opened the financial logs folder.

Inside was a neatly organized collection of CSV files. Transfer records to the Cayman Islands account. Date, time, amount, source server. Every transaction managed like an Excel spreadsheet.

"—This is it."

Mikoto looked over his shoulder.

"What about the backdoor source code?"

Shuya opened the scripts folder. A dozen or so Python scripts. Each one meticulously commented, as if anticipating someone other than himself would read the code.

And then—he opened the unnamed folder.

Inside were two files: an image file and a text file named `READ_ME.txt`. Shuya opened the text file first.

---

*Shuya Kiryu——*
*
*If you're reading this, my assumption was correct.*
*
*Leaving the ID card was no accident.*
*It was an invitation—to guide you here.*
*Seed 0.9873. The moment you understood what that number meant, you were already part of my game.*
*
*All the evidence is here. Enjoy yourself.*
*
*——E.C.*

---

Mikoto peered at the screen from behind him.
"…What is this?"
"An invitation."
Shuya's voice was quiet.
"Chen knew—from the start—that someone would come here."
He closed the text file and opened the other one. A PNG format image, no filename, only a timestamp.

On the screen appeared—a screenshot of VisualPdfDiff's auto-calibration settings screen.

"This bastard..."

Shuya's voice was low.

"—He checked the Eye of God's tolerance range in advance."

The image showed the auto-calibration settings. Default tolerances—thresholds for color difference, positional deviation, contrast. Chen had micro-adjusted the PDF amounts to stay within those ranges.

"So he was using our tools against us."

Anger seeped into Mikoto's voice.

"Exactly. He knew precisely the 'blind spot' range of the Eye of God and altered the data within it. The system reports 'No issues.' Humans trust that. A perfect scheme."

Shuya zoomed in on the screenshot again. Pushed it to the limit.

His left hand's fingers unconsciously sought the watch crown. Started to turn it backward—then stopped. His finger paused on the trackpad. He no longer needed to reverse-wind his father's watch.

In the bottom-right corner. Almost lost in the noise. A faint string of characters.

`MCP: localhost:8091/calibration/poll`

"—What's this?"

Mikoto leaned over his shoulder.

"An MCP port? The Eye of God had one?"

"An experimental feature. I read about it once in R&D documentation. An endpoint for accepting external verification requests—"

Shuya opened a terminal on Chen's laptop. The MCP port was running on the R&D server—Chen's machine maintained a persistent SSH tunnel to it. He typed without hesitation. A single curl command.

`$ curl http://localhost:8091/calibration/poll`

A response came back.

```json
{
  "status": "active",
  "log_index": "/var/eye-of-god/logs/",
  "entries_since": "2024-03-01T00:00:00Z",
  "total_entries": 2814734
}
```

"—Logs?"

There was a tremor in Mikoto's voice.

Shuya stared at the response. Not just pass/fail results—every single processing event, saved as a log file. Two years' worth. 2.8 million entries.

He traced the storage path. A shadow directory on the R&D server. Ran ls. A list of files appeared—extension `.eol`.

"Proprietary format. R&D's own compression—"

"Can you open it?"

Shuya didn't answer. Instead, he opened an editor. Raw hex. The binary streamed across the monitor.

"Record all inputs and outputs, keep them replayable at any time. That's the chief engineer's philosophy. Which means—the format should be guessable."

He began typing. Assumed the IO layer wrapping structure. Parsed headers. Offsets. Data lengths. Timestamps. Checksums. The chief engineer's coding patterns—magic number 0xE0E0 for variable-length headers, Unix64 for timestamps, CRC32C for checksums—each fragment matched the design documents he'd seen during beta testing. Once the pattern was clear, writing the parser was straightforward.

One hour. Two hours.

Mikoto stayed silent, making coffee. Only the steam rose in the quiet room.

At the third hour—the console displayed the first parsed entry.

`[2024-03-01 00:00:00.000] XOR_COMPARE | BASE: OLD | TARGET: NEW | RESULT: PASS`

The date perfectly matched when Chen had first begun altering PDFs.

"—No way."

Mikoto's voice was hoarse.

"That log—it's been there—"

"For two years."

Shuya scrolled. Timestamps unbroken, not a single second missing. Every verification process, every raw dataset—right there.

He leaned back in his chair. The ceiling fluorescent lights were dazzling.

"—It's over."

He said.

"It's really over now."

## Scene 2: The Report

Otemachi. The building housing the Financial Services Agency.

Shuya was dressed in a suit. It had been six months since he last wore a tie. His reflection in the entrance hall mirror looked somehow like someone else.

He stated his business at reception. No appointment. He just had to show what he'd brought.

"I have evidence of internal fraud at Cybuster Systems."

The receptionist, slightly startled, called her supervisor. A few minutes later, Shuya was shown into a meeting room.

He placed four USB drives on the table.

The first—all XOR composite image data. The images of that red line Shuya discovered, plus all subsequent verification results.

The second—the PDF structure analysis report. Object tree analysis results via UglyToad.PdfPig. The process by which the three-layer verification exposed the structure that appeared "correct" at the logical layer.

The third—the absolute coordinate measurement results and the complete DPI normalization log. The 4096% magnified image via SkiaSharp. Evidence of the invisible layer hidden in the physical layer.

The fourth—the complete processing logs the Eye of God had stored over two years. 2.81 million entries discovered through the MCP port. Raw data, decoded by Shuya's own parser.

Plus—a complete clone of Chen's laptop. Financial logs. Backdoor source code. And that screenshot.

"This is my report."

Shuya placed a report over a hundred pages on the table. The cover simply read: "Eye of God Verification Report."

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

"—The Eye of God has been storing all processing results since it went into operation."

Shuya nodded calmly.

"I know."

A beat of silence fell across the room. Washizu looked at Shuya. The system administrator's hand paused mid-gesture over the tablet.

"...You know?"

"I confirmed it a week ago. The screenshot from Chen's laptop had an MCP endpoint in the corner. I traced it back to the log storage—"

He looked up.

"—2.81 million entries. I saw every processing record with my own eyes. The first entry is dated March 1st, two years ago. The same day Chen started altering PDFs."

The system administrator exhaled slowly.

"—You read that binary without R&D's parser?"

Shuya drew a slow breath.

"The chief engineer told me—**'Don't trust the summary data that APIs and tools output. Look at the raw output directly.'**"

The system administrator narrowed his eyes.

"And you—"

"I just followed that principle. Inferred the format from the IO layer wrapping. The raw hex—"

Shuya paused, the faintest trace of a smile forming at the corner of his mouth.

"—I looked at it directly."

The system administrator stared at Shuya for a long moment. Then he let out a small laugh.

"...As expected from the chief engineer's protégé."

He operated the tablet and brought up the log list. Thousands of entries in chronological order—the same complete record Shuya had seen.

"You're correct. Per contract, the Eye of God only outputs 'verification pass/fail' results. The log storage was an R&D internal operational design. IA section only saw the auto-judgment results; they didn't know the stored logs existed."

"Furthermore—"

He continued.

"The logs are saved in R&D's proprietary compressed format. The contents cannot be deciphered without a dedicated parser. IA section was never even provided with that parser. In other words—'it was visible, but unreadable.'"

"Who designed it this way?"

Shuya asked.

"—The chief engineer."

At the answer, Shuya nodded deeply.

The chief engineer. The former mainframe engineer. The man with the philosophy of IO layer wrapping.

"One of his design principles is 'always insert a log at the output IO layer.' The reason is—"

"—For a hardware-free verification environment."

Shuya completed the sentence.

"Record all inputs and outputs. Keep them in a state where they can be replayed and verified at any time. That's the chief engineer's fundamental principle."

"Exactly."

The system administrator's mouth relaxed again.

"The Eye of God was logging all its processing. The AI auto-judged everything as 'within tolerance.' But—the system itself was recording everything continuously."

Washizu spoke. His voice was hoarse.

"—The MCP port too."

"Yes."

The system administrator nodded.

"R&D had experimentally implemented a port on the Eye of God to accept external verification requests. Traces of Chen remotely monitoring calibration values through this port are recorded in the logs."

"The MCP port's access logs show regular polling under Chen's credentials—on the night Mr. Kiryu discovered that line through XOR composite, someone checked the logs through this port thirty minutes later."

Shuya scrolled through the log list on the tablet. From the first alteration two years ago to his own verification a week ago. Every single operation recorded, not a single second missing. He had already seen this sight. But confirming it in an official setting gave it a different weight.

Silence fell over the meeting room.

Shuya reached into his bag and took out a piece of paper. The folded printout he had found next to Chen's laptop at the data center.

He spread it on the table. A hand-drawn diagram of the Eye of God's three-layer structure—Layer 1 (Visual), Layer 2 (Logical). And—the space for Layer 3 was blank.

"—Layer 3 is missing."

Washizu leaned in. The system administrator also looked up from his tablet.

"Chen only knew two of the three layers. He didn't know the third—the IO layer—existed."

Shuya stared at the diagram.

"He thought he was watching from the outside. But in reality—he was the one being recorded by the IO layer. He trusted summary data and never realized the raw data existed."

It was Washizu who broke the silence.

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

The winter sunset cast long shadows across the meeting room. Shuya looked out the window for a moment, then back at the log list.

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

The article body was barely ten lines. Chen had been detained in a certain country on suspicion of international financial crimes. Local authorities were said to have acted as part of an Interpol-coordinated international investigation. Extradition to Japan was being considered. Cybuster Systems' stock had fallen 15 percent from the previous day.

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

Before him, the monitor displayed a monochrome green RGB blend.

Nothing. And that was fine.

And he began typing.

To check tomorrow's batch processing settings.

**─THE END─**
