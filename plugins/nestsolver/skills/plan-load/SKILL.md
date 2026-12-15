---
name: plan-load
description: Plans loads with NestSolver, either cartons on pallets or pallets and cargo in trucks, trailers and shipping containers, with stacking rules, weight limits, the centre of gravity and loading steps, and for a semi-trailer the axle loads checked against US Interstate or EU road rules. Use when someone asks how much fits on a pallet or in a truck or container, how to load it, or whether a load is within its limits.
---

# Plan a load with NestSolver

A load runs in the background: start it, wait for it to finish, then read the plan.

## 1. Gather the load

- **Unit**: mm, cm, m or in. Weights follow it: kilograms with mm, cm and m, pounds with in.
- **Spaces**: what is being loaded, like a pallet, a truck, a trailer or a container, with its inside length, width and height and its weight limit. Saved spaces, including trailers set up with their axles, come from `list_spaces` (free): send a row as it is.
- **Cargo**: each item's length, width, height, weight, quantity and a short label, and when it matters, whether it must stay upright, how many can stack, and how much weight can sit on it.

Every length and weight is a decimal string in the request's unit, like `"1200"`.

## 2. Start the load

Call `start_load` with `unit`, `spaces: [{"kind", "label", "length", "width", "height", "weight_limit", "quantity"}]` (`kind` is `"pallet"`, `"carton"` or `"vehicle"`; `quantity` `""` for as many as needed) and `cargo: [{"label", "length", "width", "height", "weight", "quantity", "turning"}]` (`turning` is `"upright"` or `"any"`). When the person names the load, like a shipment or order number, add it as `name` (up to 80 characters): it titles the load in NestSolver's lists and names its files. It answers at once with the job's `id`.

## 3. Wait, then read the plan

Call `get_job_status` with that id every few seconds, not faster, until its status is `done` or `failed`. If it takes a while, tell the person it is still running. When it is `done`, call `get_plan_report` with the plan id it gives.

Answer with:

- What went into each space, and how it is stacked, from its loading steps. The report comes in summary, without each item's place; `detail: "full"` adds them, only when the person asks for positions.
- The total weight and where the load balances (its centre of gravity).
- The loading steps, in order.
- Each compliance check (payload, balance, and axle loads under the road rules), whether it passes, and the nearest fix for any that fail.
- Anything left out, and why.
- The report's `portal_url`, which opens the plan in NestSolver, where its packet and labels print.

When the person wants the load as a spreadsheet, call `get_plan_export` with the plan id and `format` `excel` (an `.xlsx` workbook) or `csv`, and save the file by downloading its `download_url` under its `filename`, with `curl -fsSL -o "<filename>" "<download_url>"` where you can run commands; the link needs no key and works for an hour. If you can't save files, give the person the link to open in a browser.

Report the plan as NestSolver gives it. Don't rearrange the load yourself; if a figure looks wrong, say so and offer to plan again with corrected input.

## Find or rename an earlier load

To find a load from before, call `list_jobs` (free) with part of its `name`, and `status: "done"` for finished ones; it gives the newest 20, each with its plan id once done. To name or rename a load, call `rename_job` with its job id or plan id and the new `name`; `null` clears it. To stop a load that is still queued or running, as when the cargo changed, call `cancel_job` with its job id: it ends cancelled, with no plan, and doesn't count as a search.

## When a call is refused

A refused call comes back with `isError: true` and its problems. Explain each in plain words and fix what you can. If a feature is not on the person's NestSolver plan, or the month's loads are used, say so plainly. Don't send the same call again unchanged.
