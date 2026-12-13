# EP.01 — New York Street (Mercer St, SoHo)

> A walkable New York street in Blender, built in one afternoon by someone who had never opened a 3D program. Every step was a chat message to GPT-6.3 Astra in Codex.

![Final render](ep01-after.jpg)

**What you'll get by the end:** a golden-hour street with yellow cabs, a corner café, puddles, steam, graffiti, pigeons, a 10-second "bodycam" walking video, and a scene you can walk around yourself with the keyboard.

**Time:** about one afternoon · **Skill needed:** none · **My PC:** Windows laptop with an RTX 5060 (8 GB)

---

## Contents

1. [Before you start](#1-before-you-start)
2. [How it really went (my actual messages)](#2-how-it-really-went-my-actual-messages)
3. [Copy-paste prompt set](#3-copy-paste-prompt-set)
4. [Walk around it like a game](#4-walk-around-it-like-a-game)
5. [Troubleshooting](#5-troubleshooting)
6. [Honest notes](#6-honest-notes)

---

## 1. Before you start

You need three things. Think of **Astra as the director**, **Blender as the film set**, and the connection between them as a walkie-talkie.

| What | Why | Cost |
| --- | --- | --- |
| **Codex app** with **GPT-6.3 Astra** selected | The AI you chat with. It writes and runs the Blender steps for you | ChatGPT Plus or higher |
| **[Blender](https://www.blender.org/download/)** (I used 5.3) | Free 3D software. The scene lives here | Free |
| **MCP for Blender** add-on *(optional but nice)* | Lets Astra work inside the Blender window you have open, so you can watch | Free |

**Setup in plain steps**

1. Install Blender and open it once.
2. *(Optional)* Install the add-on: in a terminal run `uvx mcp-for-blender install-addon`. Then in Blender go to **Edit → Preferences → Add-ons**, turn on **MCP for Blender**, and in the 3D view sidebar click **Start MCP Server**.
3. Open Codex, pick **GPT-6.3 Astra**, and start a new chat in a project folder. Astra saves every file it makes there.
4. Chat like you're texting a friend who happens to be a 3D artist. Seriously.

> 💡 Even without the add-on, Astra can launch Blender on your PC and build the scene with scripts. That's actually what it did for most of my session. The add-on just lets you watch it happen live.

---

## 2. How it really went (my actual messages)

I don't write "prompt engineering." I type fast, with typos, in Korean. Below is each message I sent, translated to English, plus what Astra did with it. Open **Original** to see exactly what I typed.

### Phase 1 — "Can you build New York?"

**What I typed:**
> Astra 6.3 and Blender are supposed to be great at 3D, right? Let's try making New York. Use Google Maps satellite view as a reference and do the work yourself. Possible?

<details><summary>Original (Korean)</summary>

```text
야 근데 아스트라 6.3이랑 블렌더가 3D 잘 표현한다매 ㅋㅋ 뉴욕 한번 만들어볼까? 레퍼런스는 구글 길찾기 위성 찾아보고 너가 작업해! 가능?
```
</details>

**What Astra did:** looked at Lower Manhattan on satellite view, downloaded New York City's public building data (8,274 records), and built a miniature of Lower Manhattan with 6,886 real building footprints, One World Trade Center, and the Brooklyn and Manhattan bridges. It noticed its first render showed an underwater tunnel as a road on the river and fixed it on its own.

### Phase 2 — "No, like the real street"

**What I typed:** *(with a Street View screenshot attached)*
> Can't you make it like this, like the real map?

Then:
> Keep Blender open and make the New York street more photorealistic. I want to watch the process.

<details><summary>Original (Korean)</summary>

```text
이렇게 실제 지도처럼 안돼?
```
```text
ㅇㅇ 그럼 지금 블렌더 켜놓은 상태로 뉴욕 거리 더 실사처럼 만들어봐 ㅋㅋ 나 과정 좀 보게
```
</details>

**What Astra did:** switched from a bird's-eye city to one block at **eye level**: Mercer Street in SoHo. Brick buildings, fire escapes, shop signs, yellow cabs, trees. It moved the camera when a street lamp blocked the road, then rendered a 5K 360° panorama you could drag around in the browser.

### Phase 3 — The "harness" instruction (the most useful message)

This is the one I'd copy first. Instead of asking for one thing, I gave Astra a **goal, a reference, and permission to keep fixing**.

**What I typed:**
> Use the real panorama open in the browser as a reference and make it truly realistic. Plan it yourself and keep fixing it over and over. Also make it so you can actually move along the street. This is a harness work order, okay?

<details><summary>Original (Korean)</summary>

```text
브라우저에 연결해놓은 실제 파노라마를 참고해서 정말 실제처럼 만들고, 너가 계획해서 반복해서 고쳐. 그리고 실제 거리를 움직일 수 있게도 해. 하네스 작업지시야 이건 ㅋㅋㅋ ㅇㅋ?
```
</details>

And then:
> Use Google Street View of real New York and make it in Blender as close as possible. Truly photoreal 3D. Bake or whatever, use every tool you've got. Be precise.

<details><summary>Original (Korean)</summary>

```text
구글 스트리트 뷰로 실제 뉴욕 이거 참고해서 블렌더로 만들어 제일 비슷하게 ㅋㅋㅋㅋ 정말 실사 3D를 만들거야 굽든 뭐든 너의 최대한 도구를 활용해서 작업해라. 정확하게
```
</details>

**What Astra did:** compared its render side by side with the real panorama, listed what looked fake (the cars in the back, an empty wall), fixed them, and re-rendered. It also rendered seven viewpoints 4 m apart so you could "step" down the street.

### Phase 4 — The 4 realism tricks

At this point the scene was good but still looked like a set: flat light, too clean, nobody around. I borrowed the four tricks from a viral Astra demo video (light, lens, wear, motion) and sent them **one at a time**, each followed by "go" once I liked the result. The exact prompts are in [section 3](#3-copy-paste-prompt-set).

![Four steps](ep01-4steps.jpg)

| Step | Biggest visible change |
| --- | --- |
| Fix | Removed a see-through panel and a gray "sky wall" |
| Light | Warm golden hour, long shadows, haze, god rays. **The biggest jump** |
| Lens | Eye-level, wide bodycam look |
| Wear | Puddles, manhole steam, graffiti, trash bags |
| Motion | 6 pedestrians, 4 pigeons, a passing cab, 10 s walking shot (24 fps) |

### Phase 5 — "Can I walk around in it?"

**What I typed:**
> So can I actually walk around by pressing the arrow keys?

<details><summary>Original (Korean)</summary>

```text
그럼 실제로 내가 좌우 키 눌러서 돌아다니게도 할 수 있어?
```
</details>

**What Astra did:** yes, see [section 4](#4-walk-around-it-like-a-game).

---

## 3. Copy-paste prompt set

Cleaned-up English versions. Send one, check the render, then send the next.

### Step 0 — Build the street

```text
In Blender, build a street-level scene of Mercer Street in SoHo, New York, using Google Street View as a reference. Brick buildings with fire escapes, a corner café with a lit sign, a bookshop, street trees, a fire hydrant, a sidewalk chalkboard sign, and two yellow cabs plus one black sedan on the road. Put the camera at eye level on the sidewalk looking down the street. Save the file and render a preview.
```

### Step 0.5 — The harness instruction

```text
Compare your render with the real Street View panorama. Make a plan, then keep fixing whatever looks fake and re-render until it's as close as you can get. Save a new file for each version.
```

### Step 1 — Fix what's broken

```text
Something semi-transparent is blocking the camera, and a flat gray plane is covering the sky. Find those objects and hide or delete them so the sky is open. Tell me the object names you changed.
```

### Step 2 — Light (biggest impact)

```text
Switch to golden hour. Low, warm sunlight coming between the buildings, long shadows on the street, and a light volumetric haze so you can see god rays. Use a sunset HDRI so the windows and cabs reflect it. Turn the street lamps and café sign on softly.
```

### Step 3 — Lens

```text
Put the camera at human eye level (1.6 m) with a 20 mm wide lens. Add a subtle bodycam look: slight lens distortion, soft vignette, light film grain.
```

### Step 4 — Wear and detail

```text
Make the street feel lived-in: puddles with reflections on the asphalt, manhole covers with rising steam, stains, fallen leaves, graffiti and flyers on the walls, grime and rust streaks on the buildings, a few trash bags by the curb.
```

### Step 5 — Motion

```text
Add 5–6 pedestrians and a few pigeons. Animate a 10-second shot where the camera walks down the sidewalk with a slight handheld bob, and have one cab drive past. Render it as a 24 fps MP4.
```

### Step 6 — Make it walkable

```text
I want to walk around this street myself with the keyboard. Set it up and tell me the controls. If it's laggy, make a lighter real-time version.
```

---

## 4. Walk around it like a game

Blender has a built-in **Walk mode**. Hover your mouse over the 3D view and press **`Shift` + `` ` ``** (the key left of `1`).

| Key | What it does |
| --- | --- |
| `W` / `S` or `↑` / `↓` | Walk forward / back |
| `A` / `D` or `←` / `→` | Step left / right |
| Mouse | Look around |
| Mouse wheel | Walking speed |
| `Esc` | Go back to where you started |

[Blender manual: Walk/Fly navigation](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/walk_fly.html)

---

## 5. Troubleshooting

**"A blurry rectangle covers the middle of my scene" / "The sky looks like a gray wall"**
A leftover plane is in front of the camera. Send Step 1. Also check the **final render**, not just the Blender window. Sometimes the window shows things the render doesn't.

**"Why are there 10 Blender windows open?"**
Astra opened a new window for each stage to keep every version safe. It doesn't need to. Each window eats graphics memory (mine hit 6.1 of 8 GB). Ask: *"Work in one Blender window and just save backup files per step."*

**"Walking around is super laggy"**
The view was set to **Cycles**, which recalculates light, shadows, reflections and fog every time you move. Press `Z` → **Solid** for instant speed, or ask Astra for an **EEVEE** version for walking and keep Cycles for the final video.

**"The people look flat from the side"** *(Times Square bonus scene)*
Pedestrians there are photo-like flat cutouts. They look great from the front, not from the side. Fine for a fixed camera; for free walking, ask for 3D characters instead.

---

## 6. Honest notes

- I didn't write a single line of code or touch a 3D tool myself. I chatted, looked, and said "go."
- Light made the biggest difference. Lens, wear and motion were the polish.
- My most powerful message wasn't detailed. It was the **harness instruction**: a reference, a goal, and permission to keep fixing.
- It's not perfect. Look closely and you'll find odd spots. But zero to this in an afternoon still blows my mind.

If you make your own street with these prompts, I'd love to see it. Tag **AI블리 | Aively** on X or Threads.

[← Back to all episodes](README.md)
