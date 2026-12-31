# AilaS demo: everything Мадона approved

Last approved version: commit **540f2b1** in Mari15mak/ailas (same file as claude.ai artifact version 1798653267-9260).
Get the reference with `git show 540f2b1:index.html`. Every item below is in that file; diff against it before deploying.

## Voice tour (sound button, top)
- Crossed-out speaker button that pulses (`.glow`), bubble «включи звук, я всё расскажу» hides after 9 s or on tap. `micState()`, `mic.onclick`.
- golos.mp3 (66 s, text 3) drives `CUES` through `stepTour()` called every frame from the main loop. Cue times must stay as they are:
  - 0 go(0)
  - 8.5 ball locks to centre (`B.lock={x:W*.5,y:H*.56}`), bump, spotlight on the ball, lock released after 2.6 s
  - 11.5 spotlight on the pencil (#pencil)
  - 16.7 spotOff + zoomOut (whole board)
  - 24.0 goHome
  - 28.0 / 28.6 / 29.2 / 29.7 spotlight walks over the 4 menu buttons NB(0..3), 30.5 back to NB(0)
  - 33.0 spotOff + go(1) (cloth split to Уроки)
  - 40.2 list scrolls (list.scrollBy, NOT scrollIntoView) to the «Знаю наверняка» section, 40.8 spotlight on its header
  - 46.3 go(2), 50.9 go(3)
  - 57.1 spotlight on #inst («На экран»), 65.5 spotOff
- Spotlight `#spot`: the pulsing rounded ring that slides between targets (`spotOn`, `placeSpot`, `spotOff`), follows the ball when target is 'ball'.
- While the voice plays, sfx() is muted except 'reward' and 'progress'.

## Ball (physics, scene «Вход» and everywhere)
- Free-bouncing glossy ball `B` with gravity, wall/edge bounces, keeps moving; `stepBall()` every frame.
- Tap / flick on the ball throws it, it bounces many times around the screen (never parks in a corner). Letters are pushed by the ball and by the finger (`stepLetters`).
- `bump()` squash animation on hits; ball grows with level (`ballLook()`).
- On each edge hit: one random bounce sound of 5 (s-ball1..5, never same twice), volume by speed, plus softest haptic `hap('soft')`. Throttle 140 ms, speed > 260.

## Lessons (scene «Уроки»)
- Transition from menu: cloth splits in two halves (`viaCloth`), short whoosh s-vzhuh-uroki at the split (wait 440 ms, sfx, wait 80 ms).
- `enterLessons()`: heading «Уроки» forms from particles (`form()`, `#ink.over` so particles draw over the header), then lesson numbers 1, 2, 3, 4… blink one after another with colour change (`.n.blink`, delay .25 + i*.11 s).
- v-uroki.mp4 plays. Pre-course open, rest locked with lock; tap on lock is allowed (toast).
- Self-check quiz sheet (`openQuiz`), «Знаю наверняка» section.

## Lesson (scene «Урок»)
- Title letters with the teacher video inside (`buildTitle`), «внутри букв я рассказываю урок» stays.

## Task (scene «Задание»)
- Ball flies to centre, grows into a portal (`viaBall`), long whoosh s-vzhuh-zadanie at .06 when growing and again at .045 when shrinking back (she asked for 30% of the .2 level, 30 Dec 20:11).
- «Сдать задание»: `hap('ok')`, s-progress (her soft pop) at .8, `progDraw()` pencil drawing of the teacher fills in 6 bands, map node in gold, only toast «Открылся урок 2 практики».
- Module done: white haze, «Модуль пройден» in Unbounded 900 with gold1 texture, thin stroke, soft sheen, `hap('win')`, old ding s-reward at .8 (she chose to keep the ding), then pencil certificate with gold seal.

## Pencil (bottom left) and drawing
- #pencil toggles drawing mode, draw with the finger, hint text changes.

## Bottom menu (4 buttons)
- Liquid Glass pill, `nav.lg{position:fixed}` (do not let `.lg{position:relative}` override it).
- Drop highlight slides to the current button (`moveDrop`).
- Her click: s-nav-down on pointerdown, s-nav-up on pointerup; label scales .88 and drop .94 while pressed; haptic `selectionChanged` (vibrate 4 ms fallback). Click sound ONLY on these 4 buttons.

## Other approved behaviour
- Greeting: Telegram first name (`userName()`), «Добро пожаловать» first visit, «С возвращением, имя» later (localStorage 'ailas_seen').
- «На экран» button: Telegram checkHomeScreenStatus / addToHomeScreen with fallback sheet (`homeSheet`), Safari steps for iPad/iPhone.
- Framed padding only outside Telegram; no scrollIntoView; #view and window scroll reset to 0.
- Pinch to zoom out over the whole board, pan, fly between scenes (`flyTo`, `zoomOut`, `goHome`).
- Haptics everywhere via `hap()`; glass buttons squish on press (`.lg.press`), no sound on them.

## Sounds (all Web Audio buffers, HTMLAudio fallback, AudioContext resumed on first pointerdown, navigator.audioSession='playback')
| file | where |
|---|---|
| s-nav-down / s-nav-up | 4 menu buttons only |
| s-vzhuh-uroki | cloth split to Уроки |
| s-vzhuh-zadanie | ball grow and shrink into Задание |
| s-ball1..5 | ball edge hits |
| s-progress | task handed in |
| s-reward | «Модуль пройден» only |
Old s-tap, s-key, s-swoosh, s-ball are no longer used.

## Platform layer (added Dec 30, must keep working too)
- Login: Telegram Mini App initData checked on the server by Telegram's public signature with bot ID only. Safari or home-screen shortcut: one-time «Войти через Телеграм», confirmed inside the Mini App.
- No access: same screens, lessons as a locked preview, big lock with «Доступ пока закрыт» and «Написать Макиевой». Greeting without voice for them (her choice), so the sound button is hidden only for people without access.
- Mentor (is_admin): «Панель» button: students and access levels, invite by nick, lessons (open or soon, level, video upload from Files, text and task), answers to tasks.
- Lessons, videos and tasks come from the database. Adding lessons in the Panel never changes this file.
- Full screen in Telegram on phone and iPad, vertical swipes off so the pencil and board work.
- «На экран»: two buttons, «На главный экран из» with the Telegram plane, and «На главный экран из браузера».

- No-access entry preview with Анна voice: in Telegram, a user without access goes to intro.html until it was watched to the end (intro.html sets localStorage ailas_intro_<tg id> at the final cue; closing early replays it next time). Start button «Посмотреть, как проходит обучение у Макиевой», line under it «Даже если ты новичок. Видео меньше минуты, со звуком», link «Сразу написать Макиевой» (her yes 30 Dec 21:31), the approved motion preview plays over the live app loaded as index.html?embed=1 (no Telegram script, no API, no login card there), then back to index.html and the lock screen. Mentor and students with access never see it. Exit: Telegram Back button, a tap after the «Написать Макиевой» button shows, or by itself 9 s later.
- Waiting for her approval: round purple glass play button in place of «Смотреть урок»; mentor-only «Посмотреть как новенькая» in the Panel (index.html?as=new, only when the server says admin, never marks the preview as seen).

- Preview cover (approved 31 Dec): magazine-style first screen in intro.html (#cover/.mg), the video with sound starts from the button; cover fitted under Telegram's safe and content areas. Tour highlight follows its element and fades after 1.1–1.6 s, no highlight on the task format chips.

## Before every push
1. `node --check` on the script and the undefined-function check (every called function must be defined; a missing one stops the whole animation loop).
2. Diff against 540f2b1 and confirm no item above was removed.
3. Open the live page in a browser and check the ball keeps bouncing and the screens move.

## Lesson pane (31 Dec, asked by her)
- Video resumes where she stopped (`keepPlace`, localStorage 'ailas_pos_<id>'); submitting a task no longer reloads the video (`drawTaskBox` redraws only the task part).
- Task answer: text, «Прикрепить файл» (up to 5, 50 MB each) (voice recording removed 31 Dec at her request: voice notes go as files), files go to private bucket ailas-subs via `sub_upload_url`; mentor panel shows links and plays voice notes inline.

## Library, lesson files, portfolio (31 Dec, asked by her)
- Lessons list ends with «Полезные материалы» (categories from table ailas_materials: guides, prompts, skills, plugins, connectors, services, agents; only non-empty shown) and «Моё портфолио». Pane #mpane.
- Lesson pane shows «Материалы к уроку» from ailas_lessons.files (bucket ailas-files).
- Mentor: «Принять в портфолио», toggle «В портфолио» on accepted works, «Портфолио» link per student. Public page portfolio.html?s=<slug>.
- Bottom menu (4 buttons) untouched.

## Stops inside the lesson (31 Dec, asked by her)
- Table ailas_stops (lesson_id, at_sec, kind question|practice, question, checkpoints, explain, replies{correct,partial,wrong} in her voice). Lesson 1 Google: 9:16 question, 11:30 practice. Lesson 2 Antigravity: 3:16 question, 5:03 practice.
- Video pauses, card under the video (`setupStops`, `#stopCard`). Question: answer field, «Ответить», «Продолжить без ответа» (soft mode). Reply: Claude (ANTHROPIC_API_KEY from env or ailas_secrets) checks against checkpoints and writes in her style; ElevenLabs voices it (ELEVENLABS_API_KEY). Without keys shows «Как правильно». Practice: «Продолжить урок», result goes into the task below.
- Stop answers are submissions with stop_id; they do not count as lesson tasks or progress.
- Stops show on every viewing. Already answered: «Ответить ещё раз» and «Уже сдано, продолжить». Practice already sent: «Уже сдано, продолжить». Task can be resubmitted any time («Сдать заново»).
