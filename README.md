# describe-a-voice

**Describe a voice in words. Get a voice that belongs to nobody. Make it say anything, offline, for free.**

Everything is in this one README: the method, every command and the full script.
Follow it yourself, or give it to an AI assistant (Claude, ChatGPT, Gemini...) and let it guide you.

- Invents a new voice from a text description: no recording needed
- Keeps the same voice from one text to the next
- Makes several voices talk to each other, with moods
- Listens to its own work and flags the lines that sound wrong
- 10 languages: Chinese, English, French, German, Italian, Japanese, Korean, Portuguese, Russian, Spanish

It uses [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) to speak and [Whisper](https://huggingface.co/openai/whisper-large-v3-turbo) to check.

## Hear an example

<a href="https://mraurevo.com/#ada-alan"><img src="example.webp" width="860" alt="Ada, a pink screen, and Alan, an old blue TV, talk to each other with subtitles. Click to hear them."></a>

Ada and Alan present the apps in my videos. **[Watch the scene with sound](https://mraurevo.com/#ada-alan)** (35 seconds), or just listen: [English](https://mraurevo.com/audio/ada-alan-en.mp3) · [French](https://mraurevo.com/audio/ada-alan-fr.mp3)

- **Alan** was invented from a description, as in step 4: about 30, deep, full of energy. He is nobody.
- **Ada** started from a public domain (CC0) recording instead, kept as in [Using your own voice](#using-your-own-voice).

Both speak with the same model as this guide, Qwen3-TTS, through my own video tools. This is how the end of their scene is written in the format of step 6:

```text
ada 0.3 : That's your browser, Alan.
alan 0.25 : No way. I have three tabs open.
ada 0.45 : Three hundred.
alan 0.3 : It's for research.
ada 0.5 : Forty of them are barbecue recipes.
alan 0.5 : Delicious research.
```

The script gives you the voices. The drawings and the moving mouths are not part of it.

---

## Give this to your AI

Copy this message, fill in the three lines, and attach this README (or paste all of it).

```text
Read the attached README completely, then help me create a synthetic voice on my computer by following it.

The voice I want: [for example: woman, about 30, clear and warm, quick dry humour]
Language and accent: [for example: English, General American]
What it must say: [paste your text, or "write a 15 second test"]

I am not a developer. Do the work yourself if you can run commands on my computer.
If you cannot, give me one command at a time and wait for my result before the next one.
```

### Rules for the AI

1. **Check before installing.** Look at the graphics card, its driver and the free disk space. If the computer does not meet the requirements below, say so and stop. Ask where to install.
2. **Copy `voice.py` exactly** from the end of this README. Do not rewrite it from memory or "improve" it before it has worked once.
3. **You cannot judge a voice.** You only read what Whisper heard. After `design`, give the files to the person and wait for their choice. Never choose for them.
4. **Short test first.** Two or three lines, listened to and approved, before any long text. Include the names and foreign words of the real text: that is where voices fail.
5. **Never invent the voice again.** Once chosen, it is `keep`, then only `say`. Running `design` again gives a different person.
6. **Report every line marked `LISTEN`.** Do not hide it, and do not claim that the result sounds good.
7. **No cloning without consent.** See [Rights and respect](#rights-and-respect).

---

## What you need

| | |
|---|---|
| Graphics card | NVIDIA. Tested on an RTX 4060 with 8 GB. Less than 8 GB: not tested |
| NVIDIA driver | 580 or newer (`nvidia-smi` shows it) |
| Free disk space | About 20 GB: 3.5 GB of programs, 10.6 GB of models, and room for the installation |
| System | Tested on Windows 11. The Linux commands are given but not tested |
| Python | 3.12 or 3.13. Tested with 3.13 |
| Speed | On that RTX 4060, loading included: about 40 seconds to invent two voices, and about 40 seconds for a 12-second dialogue with two takes of each line. Without the [fast mode](#fast-mode): 1 min 30 and 3 minutes. Longer texts are more efficient |

No NVIDIA card? The script tries the processor, but that is not tested and will be very slow. Mac and AMD are not covered here.

## 1. Install the programs

**Windows (PowerShell).** Choose a folder on a disk with enough space.

```powershell
winget install --id Python.Python.3.13 -e
winget install --id Gyan.FFmpeg -e
```

Close PowerShell and open it again, so that it finds the new programs. Then:

```powershell
mkdir describe-a-voice
cd describe-a-voice
py -3.13 -m venv .venv
.venv\Scripts\python -m pip install torch==2.9.1 torchaudio==2.9.1 --index-url https://download.pytorch.org/whl/cu130
.venv\Scripts\python -m pip install qwen-tts==0.1.1 num2words soundfile
```

**Linux (Debian, Ubuntu).**

```bash
sudo apt install python3-venv ffmpeg sox
mkdir describe-a-voice && cd describe-a-voice
python3 -m venv .venv
.venv/bin/python -m pip install torch==2.9.1 torchaudio==2.9.1 --index-url https://download.pytorch.org/whl/cu130
.venv/bin/python -m pip install qwen-tts==0.1.1 num2words soundfile
```

Expect about 2 GB of downloads. From here on, Linux users replace `.venv\Scripts\` with `.venv/bin/`.

## 2. Download the models

```powershell
.venv\Scripts\hf download Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign --local-dir models/Qwen3-TTS-12Hz-1.7B-VoiceDesign
.venv\Scripts\hf download Qwen/Qwen3-TTS-12Hz-1.7B-Base --local-dir models/Qwen3-TTS-12Hz-1.7B-Base
.venv\Scripts\hf download openai/whisper-large-v3-turbo --local-dir models/whisper-large-v3-turbo
```

| Model | Size | Job |
|---|---|---|
| VoiceDesign | 4.5 GB | Invents a voice from a description |
| Base | 4.5 GB | Makes a kept voice say new text |
| Whisper turbo | 1.6 GB | Writes down what it hears, to catch mistakes |

If a download stops, run the same command again. Once everything is there, no internet is needed.

## 3. Create the script

Copy the code at [the end of this page](#the-script-voicepy) into a file named `voice.py`, in the `describe-a-voice` folder. Then:

```powershell
.venv\Scripts\python voice.py check
```

It must end with `READY`.

## 4. Invent the voice

Create `casting.json`. The descriptions are always **in English**, even for another language.

```json
{
 "language": "English",
 "text": "Hello. So, this is my voice. I did not exist a minute ago, and I already have opinions. Frankly, I think we are going to get along.",
 "voices": {
  "A": "Female, about 30 years old, clear medium-pitched voice, warm and quick, a smile in the voice. Native speaker of General American English. Speaks spontaneously to a friend, natural rhythm and breathing, not reading a text, not an announcer.",
  "B": "Male, about 30 years old, medium-low energetic voice, friendly and direct, lively intonation. Native speaker of General American English. Clearly masculine, chest voice. Speaks spontaneously to a friend, natural rhythm and breathing, not reading a text, not an announcer."
 }
}
```

```powershell
.venv\Scripts\python voice.py design casting.json --tries 2
```

Listen to every file in `auditions`. The same description gives a different person on each try, so more tries means more choice. For other people, run it again with another `--seed`, for example `--seed 3000`: files with the same name are replaced.

### Writing a good description

Go in this order: **sex, age, pitch, energy, character, accent, way of speaking.**

| Part | Examples |
|---|---|
| Pitch | `deep baritone`, `medium-low`, `clear medium-pitched`, `slightly husky` |
| Energy | `laid-back`, `lively intonation`, `slow and assured`, `quick natural delivery` |
| Character | `dry, slightly mocking humour`, `warm and reassuring`, `a smile in the voice` |
| Accent | `Native speaker of standard Metropolitan French from France, neutral Parisian accent, absolutely no Canadian or regional accent` |
| Way of speaking | `Speaks spontaneously to a friend, natural rhythm and breathing, not reading a text, not an announcer.` |

- The last line matters most. Without it, you tend to get a radio announcer.
- Say what you do **not** want, especially for the accent.
- Do not name a real person.
- Use 10 to 15 seconds of natural text, with short sentences. This recording becomes the reference for everything the voice will say.

## 5. Keep the voice

```powershell
.venv\Scripts\python voice.py keep auditions/A_1.wav --as hero
```

The folder `voices/hero` **is** the voice: one recording and the exact words it says. Back it up. If it is lost, the same person will probably not come back.

## 6. Make it speak

Create `script.txt`, one line per reply:

```text
hero : Good morning. Today, I will explain everything in three minutes.
hero teasing 0.6 : Well, maybe four.
```

```powershell
.venv\Scripts\python voice.py say script.txt speech.mp3
```

The format is `name [mood] [pause after, in seconds] [#take] : text`. Only the name and the text are required. Lines starting with `//` are ignored.

- **Several voices:** keep several voices, then write their names in turn. They are brought to the same loudness.
- **Moods:** `neutral`, `deadpan`, `teasing`, `calm`, `excited`, `sad`. Edit `MOODS` in the script to add yours.
- **Another language:** add `--language French`. The voice keeps its timbre and leaves its accent behind.
- **Video:** `speech.json` gives the start and end of every line, for subtitles or animation.

### Reading the result

```text
ok  line 1 take #2: Good morning. Today, I will explain everything in three minutes.
LISTEN (ends like a question)  line 2 take #1: Well, maybe four.
```

Each line is spoken twice, Whisper listens, and the best take is kept. `LISTEN` means that no take passed. It is a doubt, not always a fault: a name that Whisper spells differently is flagged too.

To repair a line, from the cheapest to the most expensive:

1. Force another take: `hero #2 : ...`
2. Ask for more: `--takes 4`
3. Rewrite the sentence. This often works best.

Every take is kept in `takes`, so only the lines you change are computed again.

### Fast mode

On an NVIDIA card, the script records the work of one step once, then replays it on the card instead of preparing it again 12 times per second of sound. The models, the voice and the rules for the random choices stay the same.

- It is on by default. Nothing to install, nothing to set.
- If it stops with an error, the script says so and goes on with Qwen's original code.
- If a voice sounds broken, compare with `--slow`, added to `design` or `say`: it uses the original code.
- The same take number gives a **different recording** in fast and slow mode: same voice, other intonation. Takes you already have are kept and reused.
- Coming from an earlier version? Replace only `voice.py`. Your voices and takes stay where they are.

## 7. Improve the voice

Change **one thing at a time**, keep the same test text, and compare by ear. Otherwise you will not know what helped.

### First, find what is wrong

| What bothers you | Where to act |
|---|---|
| It is not the right person: age, pitch, accent, character | The **description**. Go back to step 4 |
| The right person, but flat, tired or too theatrical | The **reference recording**. Choose another audition |
| Good in general, but one line is bad | The **line**: another take, or another sentence |
| The words are right, but the feeling is wrong | The **mood**, or the punctuation |
| Everything is good, but too quiet or uneven | The **final sound**. The script already evens out the loudness |

### Improve the person

Tell your AI what you hear, in your own words. It then changes the description:

| You hear | Try in the description |
|---|---|
| A radio announcer | `speaks spontaneously to a friend, not an announcer, not reading a text` |
| A robot, or no life | `lively intonation, natural rhythm and breathing, a smile in the voice` |
| Too excited, tiring | `calm, composed, relaxed pace`, and remove `energetic` |
| Too young or too old | Give an age, and add `mature voice` or `youthful voice` |
| Too high or too low | `low chest voice`, `medium-low`, `clear medium-pitched voice` |
| The wrong accent | Name the right one, then exclude the other: `absolutely no Canadian accent` |
| Good, but not quite it | Change nothing: make 4 to 8 more tries with another `--seed` |

Work in rounds: 4 different descriptions, keep the best one, write 3 variations of it, then make more tries of the winner. Two or three rounds are usually enough.

### Improve the reference recording

Everything the voice says later imitates this recording, including its faults. Choose the audition that:

- has no noise, no click, no word cut off at the start or the end;
- says exactly the written text;
- already has the **tone you want most of the time**: a cheerful reference gives a cheerful voice;
- lasts about 10 to 15 seconds.

If the person is right but the tone is not, change only the `text` in `casting.json` to something closer to your real subject, keep the description, and make more tries. It may bring a slightly different person: listen before you replace anything.

### Improve the way it speaks

- **Write for the ear.** Short sentences, everyday words, contractions. Read it aloud: if you stumble, so will the voice.
- **Use punctuation as direction.** A comma is a short breath. A full stop makes the voice go down. An exclamation mark gives energy.
- **Put the important word at the end** of the sentence.
- **Set the pauses.** `0.1` for a quick answer, `0.3` for normal speech, `0.8` before a punchline.
- **Use moods sparingly.** One line in three at most, or they stop having an effect.
- **Pay for quality where it matters.** `--takes 4` on the opening and the closing lines, two takes elsewhere: put them in separate scripts.

### Improve the final sound

Start by listening to the raw result with headphones. We tried slowing down, echo and compression, and the untouched voice sounded better every time. If you add music, keep it well below the voice, and lower it when someone speaks.

### Know when to stop

Listen again the next day, on a phone and on headphones, without reading the text. If you follow it without effort, it is done.

---

## What we learned the hard way

| Problem | What to do |
|---|---|
| The voice changes from one text to the next | Never use `design` for the final text. Keep one recording and reuse it |
| Version numbers and decimals are misread | Write them in words: "five point six", not "5.6" |
| Names or foreign words are mispronounced | Try another spelling in the script: `P.C.`, `Game Change-log`. Listen, then keep what works |
| A statement sounds like a question | Rewrite the end. A first name as the last word often makes the voice go up |
| A take lasts far too long, or adds words | It happens, mostly on very short lines. The script limits the length, flags these takes and picks another |
| One-word lines are strange | Give them company: "Okay. Cut." rather than "Cut." |
| Long sentences lose their rhythm | One or two short sentences per line |
| The sound is a bit dry | Leave it. Reverb, compression and speed changes made it worse in our tests. Only the loudness is adjusted |
| Moods change who is speaking | They are applied to the full kept voice, so they stay light. Asking for more emotion costs likeness |
| Moods may stop working after an update | They rely on a feature that Qwen does not document for the Base model. This is why the version is fixed at `qwen-tts==0.1.1` |
| The fast mode may stop working after an update | It follows the inside of that same version. On an error, the script goes back to the original code by itself. If the sound is wrong without any error, use `--slow` |

## Common messages

| Message | Meaning |
|---|---|
| `SoX could not be found` | Harmless here |
| `flash-attn is not installed` | Harmless: only slower |
| `Setting pad_token_id to eos_token_id` | Harmless |
| `Fast mode failed (...): using the slow one` | The voice is still made, only slower. If the message says `out of memory`, close other programs first |
| `CUDA out of memory` | Close games, browsers and other AI programs, then run the same command again |
| `no NVIDIA GPU visible to PyTorch` | Update the NVIDIA driver, then check that PyTorch was installed with the `cu130` address |
| `ffmpeg is missing` | Open a new terminal after installing it |

## Using your own voice

You can keep a recording of yourself instead of an invented voice: 10 to 15 seconds, a quiet room, a natural tone, saved as WAV.

```powershell
.venv\Scripts\python voice.py keep me.wav --as me --language English --text "The exact words of the recording."
```

The text must match the recording word for word. Keep that folder private: whoever has it can make you say anything.

## Rights and respect

- **Never clone a person without their clear consent.** That includes celebrities, colleagues and family.
- Do not use a voice to deceive. Say that it is synthetic when people could believe otherwise.
- Changing the mood or the accent does not turn a cloned voice into a new person.
- Do not publish the `voices` folder of a real person.

Licences: Qwen3-TTS is Apache 2.0, Whisper large-v3-turbo is MIT. Both are downloaded from their official pages and are not included here. The script below is GPL-3.0-or-later. This project is independent from Qwen, Alibaba and OpenAI.

## Disclaimer

> [!IMPORTANT]
> **Provided as is, without warranty of any kind.** You use it at your own risk. To the extent permitted by law, the author is not liable for any damage or loss of data.
>
> **The only official source is [this repository](https://github.com/MrAurevo/describe-a-voice).** The author is not responsible for copies, modified versions or downloads offered anywhere else.

---

## The script: voice.py

```python
"""describe-a-voice: invent a voice from a description, keep it, make it speak.

  python voice.py check                                    is this computer ready?
  python voice.py design casting.json --tries 2            create candidate voices to listen to
  python voice.py keep auditions/A_1.wav --as hero         keep the one you like
  python voice.py say script.txt out.mp3 --takes 2         make it speak

Add --slow to design or say to use Qwen's original code instead of the fast mode.
"""
import argparse, gc, hashlib, json, os, pathlib, re, shutil, subprocess, sys, unicodedata

HERE = pathlib.Path(__file__).resolve().parent
MODELS, AUDITIONS, VOICES, TAKES = (HERE / d for d in ("models", "auditions", "voices", "takes"))
DESIGN, BASE, WHISPER = "Qwen3-TTS-12Hz-1.7B-VoiceDesign", "Qwen3-TTS-12Hz-1.7B-Base", "whisper-large-v3-turbo"
LANGS = {"Chinese": "zh", "English": "en", "Japanese": "ja", "Korean": "ko", "German": "de", "French": "fr",
         "Russian": "ru", "Portuguese": "pt", "Spanish": "es", "Italian": "it"}
DENSE = {"Chinese", "Japanese", "Korean"}          # few characters, many sounds
MOODS = {                                          # edit or add your own, in English
    "neutral": None,
    "deadpan": "Deadpan dry humour: flat, unimpressed, matter-of-fact. Normal volume, slightly slow, no smile.",
    "teasing": "Teasing and quick-witted: brisk, crisp delivery, light and playful, slightly fast pace.",
    "calm": "Very calm and soft, slow, reassuring, intimate.",
    "excited": "Extremely excited and enthusiastic, fast, high energy, big pitch movements, almost laughing.",
    "sad": "Very sad and disappointed, slow, quiet, low energy, the voice almost breaking.",
}
sys.stdout.reconfigure(encoding="utf-8")
if hasattr(sys.stderr, "reconfigure"): sys.stderr.reconfigure(encoding="utf-8")


def read_json(p): return json.loads(pathlib.Path(p).read_text("utf-8-sig"))
def write_json(p, d): pathlib.Path(p).write_text(json.dumps(d, ensure_ascii=False, indent=1), "utf-8")
def model_dir(name):
    d = MODELS / name
    if not (d / "config.json").exists(): sys.exit(f"Model missing: {d}\nDownload it first (see the README, step 2).")
    return str(d)


def language(name):
    if name not in LANGS: sys.exit(f"Unknown language {name!r}. Use one of: {', '.join(LANGS)}")
    return name


def load_tts(name):
    import torch
    from qwen_tts import Qwen3TTSModel
    gpu = torch.cuda.is_available()
    if not gpu: print("No NVIDIA GPU found: trying the processor. Expect it to be very slow.", flush=True)
    return Qwen3TTSModel.from_pretrained(model_dir(name), device_map="cuda:0" if gpu else "cpu",
                                         dtype=torch.bfloat16 if gpu else torch.float32, attn_implementation="sdpa")


class Fast:
    """Same models, same random choices, much less waiting (NVIDIA only).

    The original code runs the whole Transformers machinery again for every 80 ms of sound. Here, the work of one step is
    recorded once as a CUDA graph, then replayed. There are two graphs: the main model, and the small one that adds the fine detail."""
    def __init__(self, m):
        self.talker = m.model.talker; self.main = self.talker.model; self.small = self.talker.code_predictor; self.room = 0
        self.slow_main, self.slow_small, run = self.main.forward, self.small.generate, self.talker.generate
        self.main_graph = self.small_graph = None
        def generate(*a, **kw): self.longest = kw.get("max_new_tokens") or 2048; return run(*a, **kw)
        self.talker.generate, self.main.forward, self.small.generate = generate, self.main_step, self.small_step

    def remove(self):
        """Back to the original code. Call it before freeing the model: a graph keeps the addresses of the weights."""
        self.main_graph = self.small_graph = self.keys = self.values = self.keep = self.main_in = self.main_out = self.small_in = self.small_out = None
        for o, n in (self.talker, "generate"), (self.main, "forward"), (self.small, "generate"): o.__dict__.pop(n, None)

    @staticmethod
    def record(step):
        import torch
        dice = torch.cuda.get_rng_state()          # recording must not change the voice that a seed gives
        for _ in range(2): step()
        torch.cuda.synchronize(); g = torch.cuda.CUDAGraph()
        with torch.cuda.graph(g): out = step()
        torch.cuda.set_rng_state(dice); return g, out

    @staticmethod
    def layer(l, h, cos, sin, memory, **mask):
        import torch, torch.nn.functional as F
        a, (b, n, _), y = l.self_attn, h.shape, l.input_layernorm(h)
        q, k, v = (f(y).view(b, n, -1, a.head_dim) for f in (a.q_proj, a.k_proj, a.v_proj))
        turn = lambda x: x * cos + torch.cat((-x.chunk(2, -1)[1], x.chunk(2, -1)[0]), -1) * sin
        q, k, v = turn(a.q_norm(q).transpose(1, 2)), turn(a.k_norm(k).transpose(1, 2)), v.transpose(1, 2)
        k, v = (x.repeat_interleave(a.num_key_value_groups, 1) for x in memory(k, v))
        h = h + a.o_proj(F.scaled_dot_product_attention(q, k, v, **mask).transpose(1, 2).reshape(b, n, -1))
        return h + l.mlp(l.post_attention_layernorm(h))

    def main_step(self, inputs_embeds=None, past_key_values=None, attention_mask=None, **kw):
        import torch
        from transformers.modeling_outputs import BaseModelOutputWithPast
        m, x, n = self.main, inputs_embeds, inputs_embeds.shape[1]
        if n > 1:                                  # the text and the reference: original code, then its memory is copied
            if len(x) > 1 or attention_mask is not None and not attention_mask.all(): raise ValueError("one line at a time")
            if self.main_graph is None or n + self.longest + 2 > self.room:
                self.main_graph = self.keys = self.values = None; self.room = -(-(n + self.longest + 2) // 128) * 128
                shape = 1, m.config.num_key_value_heads, self.room, m.config.head_dim
                self.keys, self.values = ([torch.zeros(shape, dtype=x.dtype, device=x.device) for _ in m.layers] for _ in "kv")
                ranks = torch.arange(self.room, device=x.device); cos, sin = (r.reshape(-1, self.room, r.shape[-1])[0] for r in m.rotary_emb(x, ranks[None, None].expand(3, 1, -1)))
                self.keep = ranks, cos, sin        # the graph reads them at every step: if Python freed them, it would read garbage
                self.main_in, self.at = x[:, :1].clone(), torch.zeros(1, dtype=torch.long, device=x.device)
                def step():
                    h = self.main_in
                    for l, ks, vs in zip(m.layers, self.keys, self.values):
                        h = self.layer(l, h, cos[self.at], sin[self.at], lambda k, v: (ks.index_copy_(2, self.at, k), vs.index_copy_(2, self.at, v)), attn_mask=(ranks <= self.at)[None, None, None])
                    return m.norm(h)
                self.main_graph, self.main_out = self.record(step)
            r = self.slow_main(inputs_embeds=x, past_key_values=past_key_values, attention_mask=attention_mask, **kw); self.n = n
            for ks, vs, c in zip(self.keys, self.values, r.past_key_values.layers): ks[:, :, :n] = c.keys; vs[:, :, :n] = c.values
            return r
        if self.n >= self.room: raise ValueError("line too long")
        self.main_in.copy_(x); self.at.fill_(self.n); self.n += 1; self.main_graph.replay(); h = self.main_out.clone()
        return BaseModelOutputWithPast(last_hidden_state=h, past_key_values=past_key_values, hidden_states=(h,) if kw.get("output_hidden_states") else None)

    def small_step(self, inputs_embeds, do_sample=True, top_k=50, top_p=1.0, temperature=.9, **kw):
        import torch
        from types import SimpleNamespace
        p, x = self.small, inputs_embeds; m, count = p.model, p.config.num_code_groups - 1
        if not do_sample or (top_p or 1) < 1 or not top_k:
            return self.slow_small(inputs_embeds=x, do_sample=do_sample, top_k=top_k, top_p=top_p, temperature=temperature, **kw)
        def step():
            cos, sin = m.rotary_emb(x, torch.arange(count + 1, device=x.device)[None]); memory = [None] * len(m.layers); codes = []; start = 0
            h = p.small_to_mtp_projection(self.small_in)
            for c in range(count):
                n = h.shape[1]
                for i, l in enumerate(m.layers):
                    def grow(k, v):
                        memory[i] = (k, v) if memory[i] is None else tuple(torch.cat(z, 2) for z in zip(memory[i], (k, v))); return memory[i]
                    h = self.layer(l, h, cos[:, start:start + n], sin[:, start:start + n], grow, is_causal=n > 1)
                start += n
                best, rank = (p.lm_head[c](m.norm(h)[:, -1]).float() / temperature).topk(top_k, -1)
                codes.append(rank.gather(-1, (best - torch.empty_like(best).exponential_().log()).argmax(-1, keepdim=True)))   # Gumbel trick: an exact random draw
                if c < count - 1: h = p.small_to_mtp_projection(m.codec_embedding[c](codes[-1]))
            return torch.cat(codes, -1)
        if self.small_graph is None or self.small_set != (x.shape, temperature, top_k):
            self.small_set, self.small_in = (x.shape, temperature, top_k), x.clone(); self.small_graph, self.small_out = self.record(step)
        self.small_in.copy_(x); self.small_graph.replay(); return SimpleNamespace(sequences=self.small_out.clone())


def speak(m, seed, run, a):
    """One take. If the fast mode fails on this computer, say so and go on with the original code."""
    import torch
    if not a.slow and m.device.type == "cuda":
        try:
            if not hasattr(m, "fast"): m.fast = Fast(m)
            torch.manual_seed(seed); return run()
        except Exception as e: print(f"Fast mode failed ({type(e).__name__}: {str(e)[:150]}): using the slow one.", flush=True)
        stop_fast(m); a.slow = True; free()
    torch.manual_seed(seed); return run()


def stop_fast(m):
    if hasattr(m, "fast"): m.fast.remove(); del m.fast


def free():
    import torch
    gc.collect()
    if torch.cuda.is_available(): torch.cuda.empty_cache()


def token_limit(text, lang): return 60 + len(text) * (5 if lang in DENSE else 2)   # stops runaway takes


# ---------------------------------------------------------------- check
def check(_):
    import torch
    ok = True
    if torch.cuda.is_available():
        p = torch.cuda.get_device_properties(0); print(f"GPU     : {p.name}, {p.total_memory / 2**30:.1f} GB")
    else: ok = False; print("GPU     : no NVIDIA GPU visible to PyTorch")
    print(f"Disk    : {shutil.disk_usage(HERE).free / 2**30:.0f} GB free here")
    if not shutil.which("ffmpeg"): ok = False
    print("ffmpeg  :", shutil.which("ffmpeg") or "MISSING")
    for m in (DESIGN, BASE, WHISPER):
        here = (MODELS / m / "config.json").exists(); ok &= here; print(f"Model   : {m} {'ok' if here else 'MISSING'}")
    print("READY" if ok else "NOT READY"); sys.exit(0 if ok else 1)


# ---------------------------------------------------------------- design
def design(a):
    import soundfile as sf
    c = read_json(a.casting); lang = language(c["language"]); AUDITIONS.mkdir(exist_ok=True)
    for n in c["voices"]:
        if not re.fullmatch(r"[A-Za-z0-9-]+", n): sys.exit(f"Voice name {n!r}: letters, digits and - only")
    m = load_tts(DESIGN)
    for k in range(1, a.tries + 1):
        for n, d in c["voices"].items():
            seed = a.seed + k
            w, sr = speak(m, seed, lambda: m.generate_voice_design(text=c["text"], language=lang, instruct=d, max_new_tokens=token_limit(c["text"], lang)), a)
            f = AUDITIONS / f"{n}_{k}.wav"; sf.write(f, w[0], sr)
            write_json(f.with_suffix(".json"), dict(language=lang, text=c["text"], description=d, seed=seed))
            print(f"{f.relative_to(HERE)}  {len(w[0]) / sr:.1f} s", flush=True)
    print("Now LISTEN to them and keep one: python voice.py keep auditions/<file>.wav --as <name>")


# ---------------------------------------------------------------- keep
def keep(a):
    if not re.fullmatch(r"[A-Za-z0-9-]+", a.name): sys.exit("Voice name: letters, digits and - only")
    src, card = pathlib.Path(a.wav), pathlib.Path(a.wav).with_suffix(".json")
    if card.exists(): info = read_json(card)
    elif a.text and a.language: info = dict(language=language(a.language), text=a.text, description="recording")
    else: sys.exit("For your own recording, add --text \"exact words spoken\" --language French")
    d = VOICES / a.name
    if d.exists(): sys.exit(f"{d} already exists: choose another name")
    d.mkdir(parents=True); shutil.copy(src, d / "reference.wav"); write_json(d / "voice.json", info)
    print(f"Kept as {a.name!r}. Back up the folder {d}: it IS the voice.")


# ---------------------------------------------------------------- checks on each take
def plain(s, lang):
    """Same form for '57.6 %' and 'fifty-seven point six percent', so digits are not counted as mistakes."""
    from num2words import num2words
    s = re.sub(r"(?<=\d)[ \u00a0\u202f](?=\d{3}(?!\d))", "", s)
    s = s.replace("%", {"fr": " pour cent", "en": " percent", "de": " prozent", "es": " por ciento", "it": " per cento", "pt": " por cento"}.get(LANGS[lang], ""))
    def words(m):
        n = m[0].replace(",", ".")
        try: return " " + num2words(float(n) if "." in n else int(n), lang=LANGS[lang]) + " "
        except Exception: return m[0]
    s = unicodedata.normalize("NFD", re.sub(r"\d+(?:[.,]\d+)?", words, s).lower())
    return "".join(c for c in s if c.isalnum())


def difference(a, b):
    row = list(range(len(b) + 1))
    for i, x in enumerate(a, 1):
        new = [i]
        for j, y in enumerate(b, 1): new.append(min(row[j] + 1, new[-1] + 1, row[j - 1] + (x != y)))
        row = new
    return row[-1] / max(1, len(a))


def pitch(f):
    """Pitch in semitones every 10 ms, NaN where nobody speaks."""
    import numpy as np, soundfile as sf
    x, sr = sf.read(f); x = x if x.ndim == 1 else x.mean(1)
    n, h, lo, hi = int(.04 * sr), int(.01 * sr), sr // 400, sr // 60
    loud = max((np.sqrt((x[i:i + n] ** 2).mean()) for i in range(0, len(x) - n, h)), default=0); out = []
    for i in range(0, len(x) - n - hi, h):
        a = x[i:i + n] - x[i:i + n].mean(); s = x[i:i + n + hi] - x[i:i + n + hi].mean()
        if np.sqrt((a ** 2).mean()) < .06 * loud: out.append(np.nan); continue
        c = np.array([a @ s[k:k + n] / (np.linalg.norm(a) * np.linalg.norm(s[k:k + n]) + 1e-9) for k in range(lo, hi)])
        if c.max() <= .6: out.append(np.nan); continue
        k = int(np.argmax(c > .9 * c.max()))
        while k < len(c) - 1 and c[k + 1] > c[k]: k += 1
        out.append(12 * np.log2(sr / (lo + k)))
    return np.array(out)


def rises(f, text):
    """True if a statement ends going up, like a question."""
    import numpy as np
    if re.search(r"[?？]\W*$", text): return False
    p = pitch(f); v = np.where(~np.isnan(p))[0] if len(p) else []
    if len(v) < 15: return False
    end = np.nanmedian(p[max(0, v[-1] - 8):v[-1] + 1]); before = p[max(0, v[-1] - 35):max(1, v[-1] - 15)]
    return bool(end - np.nanmedian(p) > 1.5 or (~np.isnan(before)).any() and end - np.nanmedian(before) > 2)


# ---------------------------------------------------------------- say
def parse(path, lang):
    lines = []
    for n, l in enumerate(pathlib.Path(path).read_text("utf-8-sig").splitlines(), 1):
        if not l.strip() or l.startswith("//"): continue
        m = re.match(r"([A-Za-z0-9-]+)(?:\s+([a-z]+))?(?:\s+([\d.]+))?(?:\s+#(\d+))?\s*:\s*(.+)$", l.strip())
        if not m: sys.exit(f"Line {n} not understood: {l}\nFormat: name [mood] [pause] [#take] : text")
        d = VOICES / m[1]
        if not d.exists(): sys.exit(f"Line {n}: no voice named {m[1]!r} in {VOICES}")
        if (m[2] or "neutral") not in MOODS: sys.exit(f"Line {n}: unknown mood {m[2]!r}. Known: {', '.join(MOODS)}")
        info = read_json(d / "voice.json")
        lines.append(dict(n=n, voice=m[1], mood=m[2] or "neutral", pause=float(m[3] or .3), force=m[4] and int(m[4]), text=m[5].strip(),
                          lang=language(lang) if lang else info["language"], info=info))
    if not lines: sys.exit("The script is empty")
    return lines


def take_file(l, k):
    ref = (VOICES / l["voice"] / "reference.wav").read_bytes()
    h = hashlib.sha256(ref + json.dumps([l["text"], l["lang"], MOODS[l["mood"]], l["info"]["text"]]).encode()).hexdigest()[:12]
    return TAKES / f"{l['voice']}_{l['mood']}_{h}_{k}.wav"


def generate(lines, takes, a):
    import soundfile as sf
    todo = [(l, k) for l in lines for k in range(1, takes + 1) if not take_file(l, k).exists()]
    if not todo: return
    m = load_tts(BASE); prompts = {}; original = m.model.generate
    for i, (l, k) in enumerate(todo, 1):
        # Same language as the reference: copy timbre and accent. Another language: timbre only, to avoid a foreign accent.
        only = l["lang"] != l["info"]["language"]; key = l["voice"], only
        if key not in prompts:
            prompts[key] = m.create_voice_clone_prompt(ref_audio=str(VOICES / l["voice"] / "reference.wav"), ref_text=l["info"]["text"], x_vector_only_mode=only)
        mood = MOODS[l["mood"]]
        if mood:   # not an official feature of the Base model: the mood is light, but the voice stays the same person
            ids = m._tokenize_texts([m._build_instruct_text(mood)])
            m.model.generate = lambda **kw: original(**kw, instruct_ids=ids)
        try:
            w, sr = speak(m, 1000 + k, lambda: m.generate_voice_clone(text=l["text"], language=l["lang"], voice_clone_prompt=prompts[key], max_new_tokens=token_limit(l["text"], l["lang"])), a)
        finally: m.model.generate = original
        f = take_file(l, k); tmp = f.with_suffix(".tmp.wav"); sf.write(tmp, w[0], sr); os.replace(tmp, f)
        print(f"take {i}/{len(todo)}  {len(w[0]) / sr:.1f} s", flush=True)
    m.model.generate = original; stop_fast(m); del m, original, prompts; free()


def listen(lines, takes):
    """Whisper writes down what it hears in each take."""
    import soundfile as sf, torch
    memo = TAKES / "heard.json"; heard = read_json(memo) if memo.exists() else {}
    todo = [(l, take_file(l, k)) for l in lines for k in range(1, takes + 1) if take_file(l, k).name not in heard]
    if todo:
        from transformers import pipeline
        gpu = torch.cuda.is_available()
        w = pipeline("automatic-speech-recognition", model=model_dir(WHISPER), dtype=torch.float16 if gpu else torch.float32, device="cuda:0" if gpu else "cpu")
        for l, f in todo:
            x, sr = sf.read(f, dtype="float32")
            heard[f.name] = w({"raw": x, "sampling_rate": sr}, return_timestamps=True, generate_kwargs={"language": l["lang"].lower(), "task": "transcribe"})["text"].strip()
        write_json(memo, heard); del w; free()
    return heard


def trim(x, sr):
    import numpy as np
    loud = np.where(np.abs(x) > 10 ** (-50 / 20))[0]
    return x[max(0, loud[0] - int(.02 * sr)):loud[-1] + int(.05 * sr)] if len(loud) else x


def loudness(f):
    r = subprocess.run(["ffmpeg", "-hide_banner", "-i", str(f), "-af", "ebur128", "-f", "null", "-"], capture_output=True, text=True, encoding="utf-8", errors="replace")
    return float(r.stderr.rsplit("I:", 1)[1].split("LUFS")[0])


def say(a):
    import numpy as np, soundfile as sf
    if not shutil.which("ffmpeg"): sys.exit("ffmpeg is missing")
    lines = parse(a.script, a.language); TAKES.mkdir(exist_ok=True)
    for l in lines:
        if l["force"] and not 1 <= l["force"] <= a.takes: sys.exit(f"Line {l['n']}: take #{l['force']} does not exist, use --takes {l['force']}")
    generate(lines, a.takes, a); heard = listen(lines, a.takes); doubts = 0; sound = {}
    for l in lines:
        def grade(k):
            f = take_file(l, k); d = sf.info(f).duration
            wrong = difference(plain(l["text"], l["lang"]), plain(heard[f.name], l["lang"]))
            long = d > 2.5 + len(l["text"]) / (2 if l["lang"] in DENSE else 7)
            return wrong > .12, long, l["mood"] != "excited" and rises(f, l["text"]), wrong, k
        g = grade(l["force"]) if l["force"] else min(grade(k) for k in range(1, a.takes + 1))
        why = [t for t, bad in zip(("words differ", "too long", "ends like a question"), g) if bad]; doubts += bool(why); f = take_file(l, g[4])
        print(f"{'LISTEN (' + ', '.join(why) + ')' if why else 'ok'}  line {l['n']} take #{g[4]}: {heard[f.name]}", flush=True)
        x, sr = sf.read(f, dtype="float32"); l["x"] = trim(x, sr); l["take"] = f.name; sound.setdefault((l["voice"], l["mood"]), []).append(l["x"])
    out = pathlib.Path(a.out); tmp = TAKES / "mix.wav"; gain = {}
    for key, xs in sound.items():                  # every voice at the same loudness
        x = np.concatenate(xs); x = np.tile(x, int(np.ceil(3 * sr / len(x)))) if len(x) < 3 * sr else x
        sf.write(tmp, x, sr); gain[key] = 10 ** ((-19 - loudness(tmp)) / 20)
    parts, cues, t = [], [], 0
    for l in lines:
        x = l["x"] * gain[l["voice"], l["mood"]]; cues.append(dict(voice=l["voice"], text=l["text"], start=round(t / sr, 3), end=round((t + len(x)) / sr, 3), take=l["take"]))
        gap = np.zeros(int(l["pause"] * sr), "float32"); parts += [x, gap]; t += len(x) + len(gap)
    sf.write(tmp, np.concatenate(parts), sr, subtype="FLOAT")
    codec = ["-b:a", "192k"] if out.suffix.lower() == ".mp3" else []
    subprocess.run(["ffmpeg", "-y", "-v", "error", "-i", str(tmp), "-af", "alimiter=limit=0.89:level=false", "-ar", "48000", *codec, str(out)], check=True); tmp.unlink()
    write_json(out.with_suffix(".json"), cues)
    print(f"Written: {out}  ({t / sr:.1f} s, {doubts} line(s) to listen to)")


if __name__ == "__main__":
    p = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter); s = p.add_subparsers(dest="cmd", required=True)
    s.add_parser("check").set_defaults(run=check)
    q = s.add_parser("design"); q.add_argument("casting"); q.add_argument("--tries", type=int, default=2); q.add_argument("--seed", type=int, default=2000); q.add_argument("--slow", action="store_true"); q.set_defaults(run=design)
    q = s.add_parser("keep"); q.add_argument("wav"); q.add_argument("--as", dest="name", required=True); q.add_argument("--text"); q.add_argument("--language"); q.set_defaults(run=keep)
    q = s.add_parser("say"); q.add_argument("script"); q.add_argument("out"); q.add_argument("--takes", type=int, default=2); q.add_argument("--language"); q.add_argument("--slow", action="store_true"); q.set_defaults(run=say)
    a = p.parse_args(); a.run(a)
```
