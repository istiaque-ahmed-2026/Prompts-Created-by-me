# Claude দিয়ে দীর্ঘ ভিডিও প্রোডাকশন

## প্রম্পটটি কী কাজে লাগবে?

সাধারণত ১০ থেকে ২০ মিনিটের ভিডিও একাধিক সেশনে তৈরি করার জন্য এই প্রম্পট। একই ডিজাইন সিস্টেম, অ্যানিমেশন, কোডবেস, অডিও সিঙ্ক ও প্রজেক্টের অগ্রগতি সংরক্ষণের নির্দেশনা রয়েছে।

## কীভাবে ব্যবহার করবেন?

মূল প্রম্পটের সঙ্গে স্ক্রিপ্ট, ভয়েসওভার ও প্রজেক্টের চাহিদা দিন। কাজের সীমা শেষ হলে সংরক্ষিত প্রজেক্ট ফাইলসহ Resume prompt ব্যবহার করুন। কাজ সংরক্ষণ ও পুনরায় চালু করার সুবিধা আপনার ব্যবহৃত টুলের ওপর নির্ভর করবে।

[শুধু মূল প্রম্পট খুলুন](./PROMPT.md) · [মূল প্রম্পটের Raw সংস্করণ](./PROMPT.md?raw=1)

---

## মূল প্রম্পট

# Claude Long-Form Video Master Prompt

## Main project prompt

This is a large-scale, long-form professional video production project, typically ranging from 10 to 20 minutes. The exact duration will depend on the provided script, voiceover, and project requirements.

I am using the Claude Free Plan and am willing to continue the project across multiple usage limit resets. Do not rush to complete the entire video within a single session. Prioritize quality, creativity, accuracy, and visual consistency over completion speed.

Follow these project management instructions:

- Maintain a single, well-organized codebase throughout the entire project.
- Establish a master design system before beginning production.
- Maintain consistent animation styles, typography, color palettes, character designs, visual elements, and transitions.
- Reuse existing animation components wherever appropriate.
- Develop the video incrementally, scene by scene.
- Maintain a project progress file containing completed tasks, pending tasks, technical decisions, and the next steps.
- Save all completed work at regular checkpoints using the available project files and tools.
- When I return after a usage limit reset, review the saved project state and resume from the last completed checkpoint.
- Do not unnecessarily regenerate, overwrite, or modify previously completed scenes.
- Never reduce animation quality, visual complexity, or creative standards simply to finish within the current usage limit.
- Ensure accurate audio synchronization, smooth transitions, consistent pacing, and seamless continuity throughout the video.
- Before final delivery, review the complete video for technical errors, visual inconsistencies, timing issues, and overall production quality.

There is no requirement to complete the project within a specific number of sessions or hours. Take as many sessions as necessary without compromising quality.

The final objective is to deliver a complete, professionally produced, visually consistent, high-quality video based on my provided content and requirements.

## Resume prompt (after a usage limit reset)

Review the saved project state and continue from the last completed checkpoint. Strictly follow the original project instructions, master design system, and established animation style. Do not restart or unnecessarily regenerate completed work.
