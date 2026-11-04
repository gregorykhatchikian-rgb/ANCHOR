# Anchor

**A daily wellbeing app for students: one specific, useful thing to do each day, chosen for how you're doing, and it learns from what actually helps.**

Built with [@sheft29](https://github.com/sheft29). The app hasn't been released yet, so its source code is kept private for now.

## The idea

Most wellbeing apps hand students a long menu of options on a day when they have the least energy to choose. Anchor makes one suggestion, sized to the time you have, and pays attention to whether it worked.

## How the recommendation engine works

Anchor picks today's activity in five steps:

1. **Gather** the activities that could fit today.
2. **Filter** out anything unsafe or a poor fit, using hand-written rules, for example nothing demanding on a day someone reports struggling.
3. **Rank** what's left by how well it matches the student's mood, available time and what matters to them.
4. **Show one** suggestion, not a list.
5. **Learn** from whether the student did it and whether it helped, so tomorrow's ranking improves.

Rules decide what should never be suggested; learning decides what to suggest among the rest.

## The activity library

Every activity in the library records:

- the evidence source behind it,
- how much time it takes,
- when **not** to suggest it,
- an easier version for hard days.

## Cold start

New users answer a six-question sign-up survey. Its answers drive the first recommendations, then count for less over time as the app sees what the student actually does and what actually helps.
