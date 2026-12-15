---
name: nest-parts
description: Nests irregular parts on sheets with NestSolver (true-shape nesting), using parts from DXF, DWG or SVG drawings (shared in the chat or saved before) plus rectangles and circles, with part spacing, rotation and common-line cutting, for laser, plasma, waterjet, router or knife cutting. Use when someone wants to nest parts, shares a drawing to nest or cut, fits shapes on sheet metal or other sheets, or asks how many sheets their parts need.
---

# Nest parts with NestSolver

A nest runs in the background: start it, wait for it to finish, then read the plan.

## 1. Find the parts

- **A drawing shared in the chat** (DXF, DWG or SVG): import it with `import_parts`, sending its `filename` and `content` (a DXF's or SVG's text, or a DWG's bytes in base64 with `encoding: "base64"`), and `unit` when the person says it. It saves every closed outline as a part and answers each part's `id`, size and holes; those ids go in the nest's `library`. Each call saves new parts, so import a drawing once.
- **Saved parts** come from drawings imported before, here or in NestSolver's web app. Call `list_parts` (free) and match the names the person uses to the parts' labels. Each part's `id` goes in the nest's `library`.
- **Rectangles and circles** can be typed by size instead, as `typed` rows.
- If a part they name is not saved, say so: they can share its drawing here, or import it in NestSolver's web app, under Presets, then Parts.

## 2. Start the nest

Call `start_nest` with:

- `unit` (mm, cm, m or in). Every length is a decimal string in it, like `"1500"`.
- `sheets: [{"width", "height", "quantity"}]`.
- `library: {"<part id>": {"quantity": "<quantity>"}}` for saved parts, each part an object that may also take `rotation` and `mirror`, and `typed: [{"kind": "rectangle", "width", "height", "quantity", "label"}]` or `{"kind": "circle", "diameter", ...}` for typed shapes.
- `part_spacing` (the gap between parts) and `edge_spacing` (the clear strip along every sheet edge), when the person gives them.
- `common_lines: true` with `kerf`, when they want straight edges of neighbouring parts cut once (laser, plasma, waterjet). Common-line cutting needs the Bench plan or higher.
- `name`, when the person names the run, like "BRACKET NEST 4-2 _A 3/14/2027" (up to 80 characters). It titles the nest in NestSolver's lists and names its files.

It answers at once with the job's `id`.

## 3. Wait, then read the plan

Call `get_job_status` with that id every few seconds, not faster, until its status is `done` or `failed`. If it takes a while, tell the person it is still running. When it is `done`, call `get_plan_report` with the plan id it gives.

Answer with the sheets used, the parts on each sheet, the yield, anything left out and why, and the report's `portal_url`, which opens the plan in NestSolver. The report comes in summary: sheets that carry the same parts come as one entry with their `count`, and each sheet's parts are counted by label, without their outlines. Don't ask for `detail: "full"` to describe a nest: it adds every outline, hundreds of thousands of characters for a big nest. The drawings come from `get_plan_export`. The report's `exports` links need an API key, so don't offer them as downloads.

## 4. Hand over the files

When the person wants the nest's files, call `get_plan_export` with the plan id and a `format`: `dxf` for every sheet in one drawing to view or open in CAD, `cut` for the DXF to cut from (the parts alone, every sheet or one, laid out for the workspace's default machine, or for the one `machine` names by id or name: by default outlines on `OUTER` and holes on `INNER`), or one sheet, picked with `sheet` from 0, as `svg` or as a cutter file, `lightburn`, `sheetcam` or `cypcut` (the cut DXF and cutter files need the Bench plan or higher; `cut` and `cypcut` come in the plan's unit, or in `unit`, `in` or `mm`, when the person's cutter wants the other), or `pdf`, the sheet set: a PDF page a sheet, drawn to scale with its parts and the table of them, named for the nest, to print or file. Save the file by downloading its `download_url` under the `filename` the result gives, with `curl -fsSL -o "<filename>" "<download_url>"` where you can run commands; the link needs no key and works for an hour. Don't copy a DXF out of the answer: it runs to thousands of lines. A file of 5 MB or less also comes back attached as a resource; a larger one, like a whole nest of hundreds of parts, comes as the link alone. If you can't save files, give the person the link to open in a browser. Part labels and the shop packet are print pages: point to `portal_url` for those, or give the `pdf` sheet set when the person wants the sheets as a file.

When the person cuts on more than one machine, or says how their cutting software wants the file ("put everything on one layer called CUT", "holes on a layer called HOLES"), set it up once with `save_machine`: a `name` like "Plasma table", `layout` (`separate_layers` or `one_layer`), the layers' `layer` names and `colour`s, and `unit`; only what you send changes. `list_machines` shows the machines and which is the default; pass a machine's name as `machine` to `get_plan_export` for its file. Only the workspace's owner can save or remove a machine; if NestSolver says so, tell the person to ask the owner.

Report the plan as NestSolver gives it. Don't redo the layout or swap in your own; if a figure looks wrong, say so and offer to nest again with corrected input.

## Find or rename an earlier nest

To find a nest from before, call `list_jobs` (free) with part of its `name`, and `status: "done"` for finished ones; it gives the newest 20, each with its plan id once done. To name or rename a nest, call `rename_job` with its job id or plan id and the new `name`; `null` clears it. To stop a nest that is still queued or running, as when the person changed the parts, call `cancel_job` with its job id: it ends cancelled, with no plan, and doesn't count as a search.

## When a call is refused

A refused call comes back with `isError: true` and its problems. Explain each in plain words and fix what you can. If nesting or a feature is not on the person's NestSolver plan, say so plainly. Don't send the same call again unchanged.
