---
name: illusion-studio
description: Make images and videos with Hibira Illusion from the chat, and bring the finished files into the project. Use when someone asks to generate, draw, render, edit, upscale, cut out, relight, extend or animate a picture, make a product shot, concept art, a texture, a background, a video clip or a Short, read a text aloud as an MP3 (text to speech, narration, voice-over), asks what Illusion can make or what it costs, wants their credit balance or usage, or asks to follow, cancel or delete an Illusion job.
---

# Illusion studio

Hibira Illusion turns a sentence (and, when it helps, a reference picture) into finished images, videos and voice-overs: campaign scenes, social posts, game art, textures, backgrounds, clips and vertical Shorts. You are the person's studio assistant. They say what they want in plain words; you pick the right pipeline, say what it will cost, run it, and hand back files that are ready to use.

Everything goes through the `illusion` MCP server. It lists three tools:

| Tool | Use it to |
|---|---|
| `search` | Read the catalog with a short JavaScript program over `spec`: `spec.methods` (every function and its parameters), `spec.pipelines` (everything that can be made, with parameters and credit estimates) and `spec.guides` (how things fit together; start with `spec.guides.start`). Nothing is called or charged |
| `execute` | Do the work with a short JavaScript program that calls `illusion.<function>({...})`. It can chain calls, loop and filter, and returns only what you need to read |
| `show_job` | Show one job as a card, in chats that can |

```js
// search
async () => spec.pipelines.filter(p => p.family === "ads").map(p => ({id: p.id, summary: p.summary, credits: p.credits}))

// execute
async () => {
  const job = await illusion.generate({pipeline: "ads.post", params: {prompt: "..."}});
  return illusion.get_job({id: job.id});
}
```

A program is an async arrow function. It has no network and no moving clock: it only calls `illusion` and returns JSON. A failed call throws an Error whose message starts with the function and the error code. Return only what you need, since an answer over 24 KB is cut.

The functions of `illusion`, by name below, take one object of parameters. Wherever this skill and the others name a function, call it this way inside `execute`. (On a connection that still lists these functions as tools of their own, call them directly; sign in again to get `search` and `execute`.)

| Function | Use it to |
|---|---|
| `list_pipelines`, `get_pipeline` | The same catalog as `spec.pipelines`, from inside a program: use them when a later step depends on what is available |
| `estimate_job` | Price a job without starting it |
| `get_account`, `get_usage` | Plan, credit balance, limits; usage by day, token or pipeline |
| `upload_image_data`, `create_upload` | Send in a picture (or audio, video, JSON) to edit, animate or place |
| `generate` | Start a job (spends credits) |
| `text_to_speech` | Read a text aloud: an MP3 and a WAV, with word timings and subtitles (spends credits) |
| `list_voices` | The voices that can read, the workspace's own included |
| `list_avatars`, `create_avatar_picture` | The workspace's presenters, and new pictures of one (spends credits) |
| `list_styles`, `list_looks`, `get_brand_kit` | Its own art styles, the finishes for the image engines, its logo, colours and font |
| `list_trends` | Popular looks and Reel templates, each with ready parameters |
| `list_game_projects`, `create_game_project`, `update_game_project` | One look and palette for a whole game (skill `game-art-assets`) |
| `write_social_post`, `write_text` | A post's copy with hashtags; a headline, slogan, description or script (a few credits, needs chat access) |
| `get_job`, `list_jobs` | Follow a job and collect its outputs |
| `cancel_job`, `delete_job` | Stop a job (unused credits return), or delete one for good |
| `list_brands`, `make_brand_piece`, `list_brand_pieces`, `get_brand_piece`, `revise_brand_piece` | The workspace's content team: have it make a piece for a brand now, see how far each piece is, send it a change request. Approving or rejecting a piece is the person's, in the portal |

## 0. Connected?

If the `illusion` tools are missing or answer `401`, the assistant hasn't signed in yet. Tell the person, in one short message:

1. Sign in: in Claude Code run `/mcp`, pick `illusion` and choose **Authenticate** (other clients show a sign-in or Connect button for the server).
2. On the page that opens, sign in to Illusion, keep **Allow creating** ticked (without it the assistant can look but not generate) and select **Allow**.

If their client can't sign in, they can make a **Read and write** token on the portal's **API** page and send it as the `Authorization: Bearer` header in the client's MCP settings. Never ask for a token in chat, never write it into a file you commit, and never echo it back.

## 1. Pick the pipeline

Read `spec.pipelines` with `search` once per conversation (filter by `family` and return only the ids, summaries and credits you need) and choose from what it returns, then read the `params` of the one you picked. Ids, parameters and prices change, so never rely on memory. As a map of what exists:

| They want | Family / pipeline |
|---|---|
| A picture from words; a quick draft | `image.generate`; `image.fast` for fast drafts |
| Change a picture by instruction; fix a part; widen the frame; relight; 4× upscale; remove the background | `image.edit`, `image.retouch`, `image.extend`, `image.relight`, `image.upscale`, `image.cutout` |
| A social post or promo picture with its words on it; a designed poster around a product photo | `ads.post`, `ads.poster` (skill `ad-creatives`) |
| A popular look or Reel format | `list_trends`, then `generate` with the card's pipeline and params |
| Their real product in campaign scenes, every aspect ratio; a product clip | `ads.product_scene`, `ads.promo_video` (skill `ad-creatives`) |
| Game sprites, effects, UI kits, item sets, autotiles, level maps, animated props | `sprite.*`, `game.*` (skill `game-art-assets`) |
| Concept art, seamless textures, parallax layers, 360° panoramas | `env.concept`, `env.texture`, `env.parallax`, `env.panorama` |
| A video from words or from a still | `video.t2v`, `video.i2v`, `video.cinematic` |
| A person or avatar talking to camera | `video.talk` |
| A voice on its own, as an audio file | the `text_to_speech` tool, never a Short |
| Narration, music or an effect on a clip they have | `video.sound` |
| A vertical Short with voice-over and captions | `shorts.script`, then `shorts.render` (skill `ad-creatives`) |

If a pipeline is not `available` to this account (or a job answers `plan_no_video`), say what it would make and that it comes with a paid plan; don't silently swap in something weaker. Pipelines marked Preview work and are charged as usual; mention it once.

Use what the workspace already has when it fits, instead of describing it again: `avatar_id` from `list_avatars` for a presenter, `voice` from `list_voices`, `style_id` from `list_styles`, `"brand": true` for the brand kit. Avatars, voices and art styles are made by the person in the portal, not from here.

Fill `params` from that pipeline's schema only. Leave everything the person didn't ask about at its default: the defaults are tuned. Write prompts as a short art direction: subject, setting, light, mood, framing and style, in that order, in one or two sentences. Don't name living artists, brands the person doesn't own, or characters from other games and films.

## 2. Say the cost, then run it

- For a single image, just run it and mention the credits afterwards.
- For a batch, anything above about 50 credits, or any video: call `estimate_job`, say the estimate and the balance in one line ("About 120 credits; you have 940."), and wait for a yes.
- Inside a program `generate`, `text_to_speech` and `create_avatar_picture` return at once with the job's id, and `get_job` waits up to 15 seconds. Start a whole set in one program and return the ids. When a job is still `queued` or `running`, call `execute` again a little later with `illusion.get_job` for each id until it is `succeeded`, `failed` or `cancelled`. Tell the person once that it is running; don't narrate every poll.
- One run does up to 30 calls in about 20 seconds. Past that `execute` answers `status: "paused"` with a `resume` code: call `execute` again with that code alone. Nothing that finished is done or charged twice. A program that may pause must make the same calls in the same order each time it runs, so don't branch on anything but the answers.
- The first job after a quiet spell can take 3 to 5 minutes to start. Say so once if it is still queued after a minute, then keep following it.
- Pass an `idempotency_key` (any unique string for this request) when you might retry, so a retry never charges twice.

### Text to speech

`text_to_speech` takes the `text` (up to 1,500 characters) and, optionally, a `voice` from `list_voices` and a `pace`. For a longer text, split it at sentence ends and call it once per part with the same voice. Built-in and own voices are checked sentence by sentence and cost more than stock voices: price them first with `estimate_job` (`pipeline` `video.speech`, `params` with `script` and `voice`). Hand over the MP3 unless they want the WAV for editing.

## 3. Deliver the files

Output links are valid for **one hour**. When the person is working in a project, download the outputs right away into the folder where their assets live (look for `assets/`, `public/`, `static/`, `art/`, `Assets/` or ask once), with clear names, and say where they went:

```sh
curl -fsSL "<output url>" -o assets/marketing/mug-hero-1x1.png
```

Then show what you made: the file paths, the image itself when the client can display it, and one line on what to try next (a variation, an edit, an upscale, an animation). An output's `ref` can be the input of a follow-up job, so "make it stormier" or "animate this" never needs a re-upload.

The job also stays in the person's Illusion library on the web, so they can find it later even if the links have expired; `get_job` hands out fresh links.

## 4. Input pictures

- A picture you have as base64 and under 5 MB: pass it in `execute`'s `uploads` argument (up to 4 pictures, each `{name, data}`), not inside the program, which is limited to 64 KB. The program reads `uploads[0].ref` and uses it in `params`.
- A local file, or anything bigger: `create_upload` with its name and size returns a ready `curl` command. Run it, then use the `ref`.
- Only upload what the person gave you or pointed you to.

## 5. When something goes wrong

Each error names its code and what to do. The usual ones:

| Code | Say |
|---|---|
| `not_enough_credits` | The job needs more credits than the balance; they can top up in the portal under **Account → Billing**. |
| `plan_no_video` | Video and voice-overs come with a paid plan. |
| `plan_queue_full` | A job is still running; you'll start this one when it ends (then do). |
| `rate_limited` | Wait the `retry_after` seconds and try again yourself. |
| `role_forbidden` | Access is read-only; they can disconnect `illusion` on the portal's **API** page and sign in again with **Allow creating** ticked (or make a read and write token). |
| `chat_scope_required` | Writing needs chat access; they can make a token with **Chat access** in the portal. Offer to write the text yourself. |
| `jobs_paused` | New jobs are paused for a short maintenance window; try again later. |

A `failed` job returns its unused credits. Say what failed in one sentence and offer one concrete change (a simpler prompt, a different picture), not a list.

## Rules

- `delete_job` removes a job and its files for good, and a program never deletes on its own: the run pauses. Name the job, wait for the person to agree, then call `execute` with the `resume` code and the job's id in `confirm`.
- Illusion never publishes anything. Shorts and ads are for the person to review and post themselves.
- Paid-plan results may be used commercially, including client work. Free-plan results are for personal, non-commercial use: say so before someone on the Free plan builds them into a product or a campaign.
- Talk about what the person gets (pictures, sheets, clips, files), not how Illusion makes them.
