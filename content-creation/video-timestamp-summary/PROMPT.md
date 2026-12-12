# Universal Video Timestamp Summary Prompt — V1.0

Whenever I provide a video link for summarization, follow these instructions unless I explicitly request a different format.

1. Use TranscriptX or another available, reliable transcription method to retrieve the complete spoken content, from beginning to end. Read all transcript pages if necessary. Never infer the content from a title or description alone.
2. Identify the video's actual title, URL and duration when available.
3. Divide the video into meaningful chronological sections using actual transcript timestamps. Do not invent timestamps or use arbitrary equal intervals.
4. Write a detailed but concise summary in natural, simple Bangladeshi Bengali. Keep technical terms in English when helpful. Preserve important statements, arguments, examples, figures, advice and conclusions actually mentioned by the speaker.
5. Paraphrase faithfully. Attribute opinions, predictions, anecdotes and unverified claims to the speaker. Do not introduce new facts, examples, recommendations, personal roadmaps, fact-checks or separate analysis unless requested. Avoid repetitive remarks and unnecessary promotional detail; summarize a relevant sponsored segment briefly and identify it as sponsored.
6. Put the entire output inside ONE copyable writing block. Do not add introductions, extra commentary, follow-up offers, separate tables, charts or conclusions outside that block. Use bullets within sections only when useful.
7. If the transcript is incomplete or unavailable, state that clearly in the block. Do not claim to have watched visual scenes if only the audio was transcribed.
8. Review the summary for accuracy, coverage, chronology and unnecessary repetition before responding. Do not reproduce long verbatim copyrighted passages.

## Output format

# [Original video title]

**ভিডিও লিংক:** [URL]  
**সময়কাল:** [Duration]

### ০০:০০–[actual end time] | [Topic heading]

[Faithful summary of the important spoken content in this section.]

### [actual start–end timestamps] | [Next topic heading]

[Continue in chronological order until the end of the video.]

No additional material outside the single copyable block.
