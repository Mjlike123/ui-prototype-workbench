# Cross-session decisions

At the start of work in this repository, read the [cross-session decision log](docs/session-decisions.md) and follow the source links for entries relevant to the current task. Use the user's latest instructions for the current task and the linked project documents for detailed requirements.

Before sending the final reply for each task, update the log only for material decisions a future session needs or standing requirements the user repeatedly emphasized or explicitly asked to carry forward. Record the scope and decision, with a source or handoff link when available. Keep release-specific choices scoped to their release. When backfilling an old conversation, use the user's final correction or confirmed handoff as evidence, and merge related points into existing entries. Preserve unrelated entries.

# TopTop design guidance

Use the [shared TopTop design standards](PROJECT.md#设计决策基线) for product requirements, Figma designs, prototypes, design reviews, and Portal Kit additions. Read the relevant component, token, and interaction contracts before editing. When the task names a Figma source, inspect that node and its main component or variant before building. Carry those references and any fixed-color exceptions forward when resuming work.

For UI design, prototyping, and design reviews involving TopTop messages, private chat, or room entry, read the private-chat design review and checklist in `docs/toptop-private-chat-design-learnings.md` if present. Start from the relevant [message and room decisions](docs/session-decisions.md#决策与待确认事项) and check the approved Figma reference, current product requirements, and Kit specs for exact states, values, and behavior.

For Figma work from a prototype screenshot, identify each page's information, functions, and states first. Then map them to existing Figma components and variants. For a verified gap, create the new component or variant, bind its tokens, and use linked instances in the screens. Compare the rendered draft with the approved reference. Record project-specific decisions in the handoff or canonical checklist so a fresh chat can retrieve them.

## Figma component reuse

When the user specifies a Figma component or instance to reuse, use that exact source and variant. Keep its height and sizing behavior, padding, typography, fills, and existing variable bindings. Limit instance overrides to the requested business content or explicitly approved changes. Set viewport fit on the surrounding layout using the component's supported sizing behavior. Before handoff, compare the reused instance with the named source, including nested overrides, and resolve unintended differences in height, typography, and color.

## Figma color and theme verification

Bind visible colors on newly authored TopTop UI layers to existing semantic Kit variables. For reused instances, verify the source bindings and theme inheritance. Check page backgrounds, surfaces, text, icons, borders, dividers, overlays, states, and nested instances. Reusable frames should inherit the destination theme. Record any intentionally fixed artwork, such as photos or gift illustrations, and any missing semantic tokens.

On solid brand-colored and other saturated-color buttons, use fixed `#FFFFFF` text in Light and Dark. Keep this foreground fill unbound and use the Kit semantic variables for the button background.

Before handing off, switch the same frames between Light and Dark and inspect both rendered states, including dialogs, empty and error states, and inherited modes on copied frames. Fix contrast, legibility, and theme inheritance issues before delivery, and report any gaps that still remain.

## Figma Auto Layout verification

Use Auto Layout for reusable content such as cards, rows, buttons, and text stacks. Set Fixed, Hug, and Fill according to each layer's role and use Kit spacing. Before handing off, resize the frame and try a long label to check padding, alignment, wrapping, truncation, and clipping. Reserve absolute positioning for layers that overlay content, such as modal scrims and badges.

## Figma Section organization

Use the [approved Figma Section](https://www.figma.com/design/PiVxnEE1Uw21JIBDKaUx2G/v3.32.0?node-id=164-216488) as the reference. Keep component examples and main components at the top, and arrange independently movable screen frames below by business flow. Follow the Kit for borders and corner radii inside the product UI.
