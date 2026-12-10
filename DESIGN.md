---
version: alpha
name: Retained
description: Landing page for an AI tutor for college STEM courses that makes students attempt a problem before it helps. It should feel like a calm desk with a graded problem set on it.
colors:
  stone: "#ece7e1"        # page ground, the app's limestone
  pad: "#dfe7d0"          # engineering computation pad, the one paper object
  ink: "#4a4039"          # espresso text, from the app
  muted: "#675c52"        # secondary text
  caramel: "#9c560d"      # action and grading ink
  caramel-text: "#874a08" # caramel used as text
  sage: "#4f7d3e"         # correct and retained (fills)
  sage-text: "#437034"    # sage used as text on the pad
  stone-dark: "#23201d"   # dark ground, the app's Espresso
  pad-dark: "#252b21"
  ink-dark: "#efe9e1"
  muted-dark: "#ab9f94"
  caramel-dark: "#e8a552"
  sage-dark: "#8fbf79"
typography:
  display:
    fontFamily: Allo
    fontSize: 84px
    fontWeight: 640
    letterSpacing: -0.03em
  body:
    fontFamily: Allo
    fontSize: 17px
    lineHeight: 1.55
  math:
    fontFamily: Roboto Mono
    fontSize: 16px
rounded:
  paper: 3px
  bubble: 14px
  control: 999px
spacing:
  xs: 8px
  sm: 16px
  md: 24px
  lg: 48px
  xl: 112px
components:
  button-primary:
    backgroundColor: "{colors.caramel}"
    textColor: "#fffdf9"
    rounded: "{rounded.control}"
    padding: 13px 24px
---

## Overview

Retained is an AI tutor for college STEM courses, built by Purdue engineering students. It keeps the answer key locked until you attempt the problem, grades your work with SymPy, and moves each topic up a five-level mastery scale that ends at Retained.

The look comes from the paper first-year engineering students already work on: the pale-green engineering computation pad. Its printed grid, its ruled header fields (course, problem, sheet), the convention of boxing a final answer, and a grader's ink marks. The rest stays the Retained app's own: limestone ground, espresso ink, caramel for action, sage for correct, the Allo face and the icon. The app's raised-and-pressed controls survive on the buttons, so the page still feels like the product.

## Colors

- **Stone (#ece7e1):** the app's limestone. Page ground, 60% of the surface.
- **Pad (#dfe7d0):** the engineering pad. Used for the one paper object per section and the recommended plan. Ink on pad 7.9:1.
- **Ink (#4a4039):** espresso, 8.2:1 on stone.
- **Muted (#675c52):** 5.3:1 on stone, 5.1:1 on pad.
- **Caramel (#9c560d):** one job: what you act on and what the grader marks. The primary button, links, the circled error, the review dates. White on caramel 5.5:1.
- **Sage (#4f7d3e, text #437034):** one job: correct and retained. The boxed answer, the check marks, the top of the mastery chart. Sage text on pad 4.6:1.
- **Dark mode** uses the app's Espresso (#23201d), a night pad (#252b21) and the same roles. Muted on dark 6.3:1.

## Typography

Allo for everything that is the product talking (headings, body, labels), in sentence case. Roboto Mono only for math. Display at 84px, weight 640, tracking -0.03em, two lines at desktop. Section headings 40px. Body 17px. Field labels on the pad 12px in muted, sentence case, above their value, the way pads print them.

## Layout

One structural idea: the page follows one problem from attempt to retained. The opening sets the headline beside the offer, then puts a full-width pad sheet under it with the attempt on the left and the tutor on the right. Then the course plan, then one topic's path up the mastery scale, then the price sheet. Content width 1180px; the prose stays at 34em; the sheet, chart and price sheet use the full width.

## Elevation & Depth

Paper lifts with a crisp offset shadow (1-2px contact plus a soft 24px drop), like a sheet on a desk. Everything else is flat and separated by rules. The primary button keeps the app's amber glow and its pressed hover. No neumorphic double shadows on containers.

## Shapes

Paper 3px. Chat bubbles 14px with one tight corner. Controls are pills, as in the app. The boxed answer and the calendar exam cell are square-cornered boxes, because that is how you box an answer.

## Components

- **Pad sheet:** grid at 20px, a header row of ruled fields, a left margin rule. One per section at most.
- **Grading marks:** a caramel ellipse drawn around a wrong term, a margin note in caramel, a sage box and check around the corrected answer.
- **Price sheet:** one row per plan, prose details, the recommended plan on pad with its price boxed.
- **Nav and footer:** brand left, two links and the founding button right; footer is one line plus the email.

## Do's and Don'ts

- Do keep every plan button's `data-plan` (free, founding, pro, semester, vault) and the main CTA as founding.
- Do keep asset paths relative; the fork serves from a subpath.
- Don't change: Allo, the Retained icon, espresso ink, caramel for action, sage for correct.
- Don't use: SD1 cream + terracotta (the ground is the app's grey limestone and the paper is green), SD4 all-caps eyebrows or mono labels (labels are sentence case Allo; mono is for math only), SD5 one accented headline word, SD6 decorative 01/02/03, L2 same-size feature cards, L7 three tiers with a "most popular" ring, K14 check marks in tinted circles, K5 pill badges, L4 stat strips, C11 orbs, M1 fade-up on every section. The pad grid (L10) is allowed only on the pad object, because it is the pad's real grid.
- Motion: one moment. The grading ellipse draws itself once on load; reduced motion shows it drawn.
