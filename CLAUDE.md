# Lift Log — notes for Claude

This repo is a PWA workout tracker served by GitHub Pages at https://a89219747909-jpg.github.io/workout/.
The owner tells Claude in chat what she did; Claude adds it to `log.json` and pushes to `main`.
The app fetches `log.json` every time it opens and merges new entries by `id` into the data on her phone.
Push changes straight to `main` without asking: the owner asked for that.

## log.json

A JSON array. Append entries; never remove or reorder old ones. Each needs a unique `id` (e.g. `c-2026-12-20-1`) and a local `date` (`YYYY-MM-DD`).
Re-pushing an entry with the same `id` and new content updates it in the app.
`at` is optional (ms timestamp); without it the app assumes 18:00 that day.

Strength workout:
```json
{"id":"c-2026-12-20-1","date":"2026-12-20","title":"Workout","ex":[
  {"id":"chinup","name":"Подтягивания обратным хватом","band":"Сильная","sets":[{"r":5},{"r":4}]},
  {"id":"plank","name":"Планка","sets":[{"t":40},{"t":35}]},
  {"id":"goblet","name":"Гоблет-присед","sets":[{"w":8,"r":10},{"w":8,"r":10}]}
]}
```
Sets: `{"r":reps}` for reps exercises, `{"t":seconds}` for holds, `{"w":kg,"r":reps}` for dumbbell work (kg per dumbbell). Any reps exercise can also carry a dumbbell: `{"w":kg,"r":reps}`. Per-side exercises log the count for one side.
Her heaviest dumbbell is 12 kg — never suggest more than that.
Bands (pull-ups): `"Сильная"`, `"Слабая"` or `"Без резинки"`. `name` must match the library name exactly.

Bike / climbing:
```json
{"id":"c-2026-12-20-2","kind":"bike","date":"2026-12-20","min":30,"km":10,"rpe":"moderate","note":""}
{"id":"c-2026-12-20-3","kind":"climb","date":"2026-12-20","min":90,"rpe":"hard","note":"боулдеринг 5b"}
```
`rpe` is `easy`, `moderate` or `hard`.

If she names an exercise that isn't in the library, ask whether to add it to the library (in `index.html`, the `EX` array plus a drawing in `ART`), bump the cache name in `sw.js`, then log it.

## Exercise library

| id | name | group | logged as |
|---|---|---|---|
| `pullup` | Подтягивания прямым хватом | back | reps |
| `chinup` | Подтягивания обратным хватом | back | reps |
| `neg` | Негативные подтягивания | back | reps |
| `dbrow` | Тяга гантелей в наклоне | back | kg + reps |
| `kpush` | Отжимания с колен | chest | reps |
| `ipush` | Отжимания от возвышения | chest | reps |
| `push` | Отжимания | chest | reps |
| `dbpress` | Жим гантелей лёжа на полу | chest | kg + reps |
| `ohp` | Жим гантелей стоя | shoulders | kg + reps |
| `lateral` | Махи гантелями в стороны | shoulders | kg + reps |
| `ytw` | Y-T-W лёжа на животе | shoulders | reps |
| `curl` | Сгибания на бицепс | arms | kg + reps |
| `french` | Французский жим гантели | arms | kg + reps |
| `boxpistol` | Пистолетик на стул | legs | reps · per side |
| `apistol` | Пистолетик с опорой | legs | reps · per side |
| `pistol` | Пистолетик | legs | reps · per side |
| `goblet` | Гоблет-присед | legs | kg + reps |
| `bulg` | Болгарские выпады | legs | kg + reps · per side |
| `peterson` | Peterson step-down | knees | reps · per side |
| `sissy` | Сисси-приседания | knees | reps |
| `calf` | Подъём на носок на одной ноге | knees | reps · per side |
| `seatlift` | Подъём прямой ноги сидя с отведением | knees | reps · per side |
| `rdl` | Румынская тяга с гантелями | glutes | kg + reps |
| `slrdl` | Румынская тяга на одной ноге с опорой на стену | glutes | kg + reps · per side |
| `bridge` | Ягодичный мостик с гантелью | glutes | kg + reps |
| `copen` | Боковая планка с опорой на верхнюю ногу | inner | seconds · per side |
| `cossack` | Cossack squat | inner | reps · per side |
| `hkr` | Подъём согнутых ног в висе | abs | reps |
| `deadbug` | Dead bug | abs | reps · per side |
| `plank` | Планка | abs | seconds |
| `bear` | Медведь | abs | seconds |
| `tap` | Планка с касанием плеч | abs | reps |
| `legplank` | Планка с подъёмом ноги | abs | reps · per side |
| `splank` | Боковая планка | obl | seconds · per side |
| `superman` | Супермен | lowb | reps |
| `boat` | Лодочка | lowb | seconds |
| `swim` | Попеременная лодочка | lowb | reps |
| `transfer` | Перекладывание предмета лёжа на животе | lowb | reps |
| `around` | Around the world лёжа | lowb | reps |
| `hang` | Вис | grip | seconds |
