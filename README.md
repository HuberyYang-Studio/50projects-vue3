<h1 align="center">
<picture>
  <source media="(max-width: 540px)" srcset="./.github/media/cover-small.png">
  <img width="100%" src="./.github/media/cover.png" alt="50 Projects with Vue · HuberyYang Studio">
</picture>
</h1>

<p align="center">Practice Vue 3 and TypeScript by rebuilding one small interaction at a time.</p>

<p align="center"><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>&#x3000;&#x3000;<strong><a href="https://projects.huberyyang.site/day01">Day 01</a></strong> · <a href="#progress">Progress</a> · <a href="https://github.com/bradtraversy/50projects50days">Original</a></p>

<p align="center"><a href="./package.json"><img alt="Vue · 3" src="https://img.shields.io/badge/Vue-3-485366?style=flat"></a> <a href="#progress"><img alt="Checklist · 47 of 50" src="https://img.shields.io/badge/Checklist-47%20of%2050-485366?style=flat"></a> <a href="./package.json"><img alt="Build · Vite" src="https://img.shields.io/badge/Build-Vite-485366?style=flat"></a> <a href="./LICENSE"><img alt="License · MIT" src="https://img.shields.io/badge/License-MIT-c89627?style=flat"></a></p>

## Day 01 · Expanding cards

Open [Day 01](https://projects.huberyyang.site/day01) and click another card. One panel expands as the previous one shrinks. Which part decides what to expand?

1. Read `toggleActive` in the [Vue component](src/views/Day01_ExpandingCards/index.vue). It marks the clicked index as active.
2. Find the matching class in the [stylesheet](src/views/Day01_ExpandingCards/index.scss). Change the transition duration locally and compare the result.
3. Use the [router](src/router.ts) to find the next exercise.

## Progress

The checklist marks 47 of 50 exercises complete. Days 17, 37 and 39 are still open. Live demos need a separate check.

| Day | Exercise                      | Checklist |
| --- | ----------------------------- | --------- |
| 01  | Expanding Cards               | Done      |
| 02  | Progress Steps                | Done      |
| 03  | Rotating Navigation Animation | Done      |
| 04  | Hidden Search Widget          | Done      |
| 05  | Blurry Loading                | Done      |
| 06  | Scroll Animation              | Done      |
| 07  | Split Landing Page            | Done      |
| 08  | Form Input Wave               | Done      |
| 09  | Sound Board                   | Done      |
| 10  | Dad Jokes                     | Done      |
| 11  | Event KeyCodes                | Done      |
| 12  | FAQ Collapse                  | Done      |
| 13  | Random Choice Picker          | Done      |
| 14  | Animated Navigation           | Done      |
| 15  | Incrementing Counter          | Done      |
| 16  | Drink Water                   | Done      |
| 17  | —                             | Open      |
| 18  | Background Slider             | Done      |
| 19  | Theme Clock                   | Done      |
| 20  | Button Ripple Effect          | Done      |
| 21  | Drag N Drop                   | Done      |
| 22  | Drawing App                   | Done      |
| 23  | Kinetic Loader                | Done      |
| 24  | Content Placeholder           | Done      |
| 25  | Sticky Navigation             | Done      |
| 26  | Double Vertical Slider        | Done      |
| 27  | Toast Notification            | Done      |
| 28  | Github Profiles               | Done      |
| 29  | Double Click Heart            | Done      |
| 30  | Auto Text Effect              | Done      |
| 31  | Password Generator            | Done      |
| 32  | Good Cheap Fast               | Done      |
| 33  | Notes App                     | Done      |
| 34  | Animated Countdown            | Done      |
| 35  | Image Carousel                | Done      |
| 36  | HoverBoard                    | Done      |
| 37  | —                             | Open      |
| 38  | Mobile Tab Navigation         | Done      |
| 39  | —                             | Open      |
| 40  | 3D Background Boxes           | Done      |
| 41  | Verify Account UI             | Done      |
| 42  | Live User Filter              | Done      |
| 43  | Feedback UI Design            | Done      |
| 44  | Custom Range Slider           | Done      |
| 45  | Netflix Mobile Navigation     | Done      |
| 46  | Quiz App                      | Done      |
| 47  | Testimonial Box Switcher      | Done      |
| 48  | Random Image Feed             | Done      |
| 49  | To-Do List                    | Done      |
| 50  | Insect Catch Game             | Done      |

## Run locally

Use pnpm 11.22.0 at the repository root.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Check style with `pnpm lint`. Build with `pnpm build` and inspect the result with `pnpm preview`.

## Credits

This Vue adaptation follows [Brad Traversy’s 50 Projects in 50 Days](https://github.com/bradtraversy/50projects50days). Compare the [original demos](https://50projects50days.com/) or consult the [Font Awesome reference](https://www.runoob.com/font-awesome/fontawesome-reference.html).

---

[**HuberyYang Studio**](https://github.com/HuberyYang-Studio) · [MIT](./LICENSE) · [Hubery Yang](https://github.com/Hub-yang)
