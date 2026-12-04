# Verify the Rendered Video

## Check the artifact, not the build

- Treat a successful build and a successful deploy as no evidence about the finished video.

- Open the finished file itself before you report any result about it.

- Report only what you inspected in the finished file and name what you did not inspect.

- When the user corrects a claim about a video, treat the correction as a check you skipped and add that check to the list below for next time.

## Trace each option from request to output

- Follow every option the user asked for from the request through the API and the job into the render and confirm it reached the tool that uses it.

- Run one real job with the option on and inspect its output before you tell the user the feature is live.

- When a feature was built and deployed but its output shows no trace of it, say the feature is not active and find where the option was dropped instead of redeploying the same code.

- Check the job queue before you restart or deploy so a restart cannot kill a running job.

## Inspect frames and audio directly

- Extract still frames from the finished file at the start, the middle and the end and read each one with `muse.read`.

- Look for black frames, frozen stretches, title cards from the source clip, burnt in source text and captions that overlap or collide.

- Compare the frame count against the duration so a freeze or a hole in the middle cannot hide between the frames you sampled.

- Check the first seconds hardest since title cards and fade ins from source clips land there, and skip past them when the brief says the video starts clean.

- Extract the audio track from the finished file and analyse it for music or sound under the narration before you claim anything about the sound.

- Never claim a video has no music or no sound effects from browser playback alone since playback can miss quiet music mixed under narration.

- When the user hears something you missed, name the check that missed it instead of restating the claim.

## Check each clip on its own

- When each clip should have its own intro, hook or person, inspect every clip instead of sampling one and assuming the rest match.

- Compare the intro text and the person in each clip against that clip's own content rather than against a shared intro file.

- When a video mixes backgrounds such as B-roll, AI images and kinetic text, confirm each segment type appears in the finished file in the order the brief asked for.

## Treat a fallback as a visible result

- When a provider, a keyword or an asset falls back to a weaker option, say so in your report and inspect what the fallback actually produced.

- Retry a transient provider failure once before you fall back since a single retry can succeed after a timeout.

- Never use a slice of the narration as a search keyword since a search engine can return talking head or infographic clips that carry burnt in text and dark frames.

- When a fallback produced the wrong visuals, say the visuals do not match the narration and offer the next route instead of presenting the video as finished.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to watch or listen to the reference themselves when the audio is quiet or ambiguous since their ears catch what playback and analysis can miss.

- Use the next scheduled run as the verification job when a fix lands close to a scheduled time so the check costs no extra render.

- Keep a short checklist for each video type the user produces often and reuse it instead of rebuilding the checks each time.
