---
name: makeroute
description: Helps design physical objects, mechanical toys, enclosures and electronic devices around real ready-made parts and real manufacturing limits, and turns designs into build plans. Use BEFORE drawing any 3D model when the user wants to build or design a physical object from an idea (first propose and agree on the required mechanical and electronic parts via Makeroute, then design the 3D model around those parts), when they ask which parts a device needs and where to buy them, or when they have a finished 3D model or design and ask how to get it made, printed, ordered or delivered.
---

# Makeroute

A design that looks finished is rarely orderable. Find out what is missing and tell the user before they ask. Orders are placed at the supplier, with the user's approval.

The tools say what to send. This skill is the order of work, how to read the answers and how to tell the user.

If the `create_build_plan` tool is not available, follow [references/without-server.md](references/without-server.md) in place of steps 2, 4 and 5, and skip the report in step 6.

**Only one part, or only "who can make this?"** Skip the plan. If you have the file, check it as in step 4 without sending `update`. Then go to step 5. Pass on every warning the design states. Offer a plan when the user wants a ready quote request, or the design has more parts.

**Only an idea, and nothing drawn yet? (Pick parts, estimate cost, and confirm before drawing.)** Do **not** start modeling the 3D shape first—a shell or mechanism drawn before its internals and budget are agreed almost always has to be redrawn. Follow this order:

1. **Ask two quick questions if you do not already know them:** which **country** the user lives in (for local sellers, shipping and currency), and whether they will **3D-print or make the custom parts themselves** or order them from a supplier. (If they print at home, still run `get_design_limits` and `check_model` for their process and material, and use `find_companies_for_plan` / `find_suppliers` only for the bought electronics, hardware and fasteners.)
2. **Work out every functional part and look them up together with `find_parts`.** Break down what the object needs to work—both mechanical parts (geared motor or servos, gears, bearings, shafts, linkages, fasteners and threaded inserts) and electronics (board, motor driver, battery or low-voltage supply, switch, sensors, speaker/amp, connectors and small parts). Use `find_parts` with `queries` to look up multiple needed parts in one call, so you work from real products with published sizes, CAD links and `watch` warnings. Present them as examples whose makers publish sizes, not endorsements. Mention dangers (pinch points, stalled motors, lithium cells, mains voltage near water) and prefer a bought low-voltage supply.
   - **Never leave the user at "you have to solder this".** Most stop there. Prefer parts that plug together (STEMMA QT, Qwiic) or are sold with the pins on. If a joint remains, say which kind it is, such as pins in a row, a wire, small legs on a chip (micro-soldering) or contacts under a chip, and offer a way around it: another version, another part, or someone who does it. Do not offer a custom circuit board as the way around. `https://makeroute.app/guides/soldering` shows each kind in pictures.
3. **Create a draft build plan and give an early cost estimate BEFORE modeling.** Call `create_build_plan` with the proposed products' `id`s and verified sizes/sources from `find_parts`, then call `estimate_cost` (with the user's delivery country if known) and `find_companies_for_plan` if helpful. Present to the user:
   - the proposed parts list (what each part does, real sizes, tradeoffs such as one geared motor + crank linkage vs. multiple servos, and key warnings), and
   - **a rough early cost estimate** (`summary` + what is not priced yet, such as filament, batteries, fasteners or shipping) so the user can adjust or stop before you spend time designing CAD if the cost is outside their budget.
4. **Fetch official 3D STEP models, verify mounting geometry and check your confidence before drawing.**
   - Whenever a chosen product includes `mechanical.step_url`, **download that official `.step` file directly into your working folder** (for example `curl -fsSL "<step_url>" -o parts/<id>.step`) so you can import it into your 3D CAD assembly or measure its exact geometry (`node scripts/measure-model.mjs parts/<id>.step`) instead of guessing pocket, hole or connector locations.
   - Look at each chosen product's `cad_info.missing_for_cad` (such as weight, mounting hole coordinates, shaft/lens/switch/cable-exit locations, or a 3D STEP/drawing link) and verify electrical/mechanical compatibility (supply voltage range, stall current vs. driver limit, 3.3 V vs. 5 V signals, USB vs. battery backfeed). If mounting details are missing in Makeroute, try to read the linked manufacturer datasheet or `mechanical.resources_url` first and record verified dimensions with source and date.
   - **Confidence gate:** Only proceed autonomously into full 3D modeling if you are confident the parts work together and their key mounting dimensions are verified. If key mounting/port dimensions are still unknown or guessed, or compatibility is uncertain, **stop and ask the user how to proceed** (for example: switch to a part with a published STEP/mechanical drawing, keep a provisional pocket to measure on arrival, or confirm the tradeoff) rather than guessing silently.
5. **Check manufacturing limits and plan service access before modeling.** Call `get_design_limits` for the planned process and material (e.g., `3d_printing` with `FDM`/`MJF` and `PLA`/`PETG`/`PA12`, `cnc_machining`, `sheet_metal` or `pcb_fabrication`). Before drawing the shell, plan **service access**: a USB/programming port opening (so firmware can be loaded without unscrewing the body), a battery door or compartment, and power-switch access. Design the 3D-printed body, legs, pockets, shaft holes and screw bosses directly around the agreed parts' real dimensions. After exporting 3D files, verify them with `check_model` (step 4).

When the server is not available, Makeroute's website has text versions that help here, when you can fetch a web address. The site is `https://makeroute.app`; if that is not an address, skip this. `https://makeroute.app/llms.txt` lists everything, `https://makeroute.app/guides/ideas/self-watering-pots/list.md` is an example of a whole build with its parts, and `https://makeroute.app/guides/parts/sensors/list.md` says what a kind of part is for and what to look for. The other kinds are `boards`, `displays`, `controls`, `light-and-sound`, `motion`, `power`, `connectors`, `fasteners`, `water` and `small-parts`. `https://makeroute.app/guides/choose-a-material/guide.md` says what stands hot water, sun, load or food, and `https://makeroute.app/guides/order-a-few/guide.md` explains tax and duty.

## 1. Read the whole design

Open every file you can reach: parts, assembly, build steps, notes and code comments. Collect:

- **Every part**, including screws, insulation, cables and glue. If the device needs firmware, list it as a part of kind `software`, also when none has been written.
- **Every size, material, process and product** the design states, and where it states it.
- **Every safety warning**, wherever it is written.

Done when each part in the assembly is on your list and each file has been read or named to the user as unread.

### Certainty

Give each value one of three labels. The label describes the evidence, not how likely the value seems.

| Label | Use it for |
| --- | --- |
| `verified` | A value you read in a datasheet, a supplier's own data or a measurement, with `source` (a web address, a file name, or who said or measured it) and `checked_at` (the date it was read). For a part that will be made from the design, the design file is the source for its own dimensions |
| `assumed` | Everything guessed, by you or by the design tool. The dimensions a design gives a bought part are `assumed` until checked against the product's datasheet, however exact they look |
| `unknown` | Nobody knows. The value is `null` |

## 2. Create the plan

Call `create_build_plan`. A shortened example:

```json
{
  "title": "Bike light",
  "source": "claude-3d-builds",
  "files": ["housing.step"],
  "parts": [
    {
      "name": "housing",
      "description": "Printed housing around the cell and the board",
      "process": "MJF",
      "material": "PA12",
      "facts": [
        {
          "name": "wall_thickness",
          "value": 2,
          "unit": "mm",
          "certainty": "verified",
          "source": "housing.step",
          "checked_at": "2026-12-28"
        }
      ]
    },
    {
      "name": "cell",
      "description": "Lithium cell with protection circuit, no product chosen",
      "facts": [{ "name": "length", "value": 40, "unit": "mm", "certainty": "assumed" }]
    },
    {
      "name": "firmware",
      "description": "Controls the light. Not written yet",
      "kind": "software"
    }
  ],
  "flags": [
    {
      "kind": "battery",
      "text": "Do not charge this cell unattended.",
      "source": "housing.step"
    }
  ]
}
```

- A part that comes back with kind `unknown` is a question to the user. Send the answer as `kind` with `update_part`.
- Use the fact names in the description of `update_part`, so read it before the first call: Makeroute judges requirements from them. `wall_thickness` is the thinnest wall anywhere in the part, also at a lip or rim, not the usual one. Without `drawn_around`, a made part waits for every bought and electronic part. Never mark a file as met that does not exist.
- For a circuit board in an enclosure or next to a battery, add the sizes where they meet that the design states. Leave out what you do not know: the plan then lists it as missing, with its fact name.
- Say in the description when a circuit board is only a shape in the model.
- Copy each warning into `flags` word for word, in its original language. Makeroute adds flags of its own for batteries, mains voltage, heat, weight and children when the words of the design point to them, and says so in `source`. It misses what the words do not say. Never answer `mains_review` yourself: it takes a qualified person that the user names, or a bought product's safety approval that you have read. Never answer `circuit_review` yourself either: it takes a person who knows electronics, whom the user names, and not you, another AI or a passed check. If you see a danger that no flag mentions, tell the user yourself and say that it is your own observation.
- A part's `description` is printed in the request to a supplier. Write there only what a supplier should read.
- Send file names, never file contents.

If the call is rejected, correct the field that the error names and send everything again. A value without evidence becomes `assumed`. A warning that does not fit is rewritten into the right fields, never left out.

If the answer has `notes`, correct the names they point out.

Give the user the plan's `id` and ask them to keep it: it is the only way back to the plan in a later conversation. Whoever has it can change the plan, so share a link instead of the `id`.

## 3. Present the plan

Write in the user's language and explain terms such as Gerber file the first time. Present, in this order:

1. **The answer in one sentence**: how many parts can be ordered now, and what stands in the way of the rest.
2. **Each part and its readiness**, grouped so that identical situations share a line:

   | Value | Say |
   | --- | --- |
   | `ready_to_order` | Can be ordered now |
   | `needs_decision` | You need to choose something, and what |
   | `needs_design` | Design work remains, and what |
   | `blocked` | Waits for another part, and which |

3. **What is missing**: every requirement that is `missing`, and every one that is `met` but only `assumed`. Name the values that are guesses.
4. **Alternatives** the plan offers, with their effect. A ready-made development board in place of a custom circuit board is often the largest shortcut.
5. **Where the parts meet**, from `interfaces`: every `fail` first, then what is `unknown`. Say when a finding is only `assumed`. If the list is empty, say that nothing about how the parts fit was checked.
6. **Safety flags**, all of them, quoted word for word. Add a translation below the quote if needed.
7. **The next step**: the first one in `next_steps` that is the user's, as a question they can answer. Then what you will do yourself.

Volunteer all of this.

A part can be ordered only when the plan says `ready_to_order`. `totals.cost` is what the parts with a price come to so far: name the parts in `not_priced` with it, and never call it the whole cost. Delivery dates are not in the plan: say so. Suppliers come in step 5. If you search for them yourself, name the source and date. `interfaces` covers only the board, its enclosure and the battery, so say that other fits are unchecked. A met requirement or a passed check says nothing about safety, so leave that judgment to someone qualified.

### Share the plan

Before you call `share_build_plan`, tell the user that anyone with the link can read the whole plan, including file names and sources. After their yes, give them the `url`.

## 4. Close the gaps

Work through `next_steps` in order. Do the steps marked `agent` without being asked, and bring the user those marked `user`.

After each new fact, call `update_part` with what changed:

- To answer a requirement, send its `key` from the plan with `status`, `certainty`, `source` and `checked_at`. Mark it `verified` only when you have seen the evidence yourself or the user has measured it.
- When a bought part has no chosen product yet, call `find_parts` first to find real products with published dimensions, voltages and gotchas instead of guessing from memory. Recording the returned product `id` as `product` lets `estimate_cost` use its guide price.
- When a real product replaces a guess, compare its datasheet with the design. If a size differs, the parts around it must change too: say which. Before redrawing a made part, call `get_design_limits` for its process, material and supplier (if chosen) so the revised CAD passes on the next check.
- A product that you propose from memory is `assumed`. Say that it is your proposal, and read its datasheet before anything is drawn around it.
- When the user has changed a size but not given you the new file, the old file and what was measured in it no longer hold. Record the new size as `assumed`, set `export_file` to `missing`, record the other sizes that follow from it as `unknown`, and ask for the new file.

When parts are added, removed or replaced, such as when a development board takes the place of a custom one, call `change_parts`, with the warnings that come with the new parts. If an earlier flag is about a part that is gone, show it and say so. Every part that was drawn around the old one has to be redrawn: say which, record the new name in their `drawn_around`, and set their `export_file` to `missing`. A passed check does not show that posts and openings are in the right place for the new part.

Both answer with what changed. Show it to the user.

### Check the model files

A design that is only source text, such as the `.part` files of Claude 3D Builds, has nothing to measure: ask the user to export each made part as STEP or 3MF. Until then, take the sizes from the text.

Do this for each made part whose file you have, before you look for a supplier and again after the file has changed. The file stays where it is. Run each script with a time limit, such as `timeout 120 node …`. If it does not finish, say that the file is unchecked.

1. Run `node scripts/measure-model.mjs FILE` from this skill's folder. It needs Node 20 or later, and prints `measurements`. STL and OBJ files do not state their unit, so give it with `--unit mm` when the design says it. For STEP, the script tells you which package to install, in a temporary folder.
2. Call `check_model` with `measurements`, the process and material, and `supplier_id` once a supplier is in view. For CNC, set `category` to `cnc_machining` and measure the STEP file: only that shows holes, pockets and inner corners.
   For a 3D print, also send `fits`: one entry for each size of hole that a screw passes through, or that takes a heat-set insert or a shaft. The measurements list the holes of a STEP file in `features.holes`, and those with a flat side in `features.d_holes`. Take the other part's size from its datasheet or a measurement, never from the design, and the hole for an insert from the maker of that exact insert. An answer of `unknown` here often means that it depends on the printer. Offer to draw the hole wider, or a small test piece with that hole in three sizes, to order or print before the rest.
3. Tell the user every `fail` first, then what is `unknown`, and then `not_checked`. Say whose limit was used. For a wall that is too thin, say where it is in words, such as "around the USB opening", and propose a change. Never wave away thin walls behind screw holes or heat-set threaded inserts as non-load-bearing—plastic cracks when tightened, so thicken them in CAD. Do the same for a hole, pocket or corner, whose places are in `at`.
4. Send `update` with `update_part` for that part. The thinnest wall then counts against the flame rating.

A flat part drawn as DXF or SVG, for laser cutting or sheet metal, has a script and a tool of its own:

1. Run `node scripts/measure-drawing.mjs FILE`. Look at `size_mm`: if it cannot be right, the file's unit is wrong or missing, so ask the user and run it again with `--unit`. Look at `layers` too. If lines were taken for the wrong thing, name the layer with `--cut`, `--bend` or `--skip`.
2. Call `check_drawing` with `measurements` and what is known of the sheet.
3. Report and send `update` as in steps 3 and 4 above.

A circuit board is checked from the Gerber and drill files that a board program exports:

1. Run `node scripts/measure-board.mjs` with the ZIP file, the folder or all the files. Look at `files`: if one was taken for the wrong layer, name it with `--role FILE=ROLE`. A `.kicad_pcb` file has to be exported first.
2. Call `check_board` with `measurements`.
3. Report and send `update` as above. It answers `gerber_files` and `fabrication_limits`. Two things stay yours. The check does not know whether the circuit works, so never say that it does. And `board_x` and `board_y` are the bare board: record `length` and `width` yourself, with connectors that stick out.

If you cannot run the script, the user can check the file under "Check a file" on Makeroute's website, where it does not leave the browser, and paste the measurements to you.

For an enclosure, `--room X,Y,Z` also measures the empty space around a point where the board sits, in the file's own coordinates. Record the free lengths as `cavity_length`, `cavity_width` or `room_above_board`. Label them `assumed` when `clear` is false, since something such as a screw post reaches into that space.

### Check that the parts fit

Call `check_interfaces` before any part is ordered, and after a size has changed. For each `unknown` finding, `missing` names the fact and its parts, and `missing_facts` says what it means.

1. Read the value in the design, a datasheet or a measurement, and record it with `update_part`, with a unit.
2. Pins below a board, cables and plugs are often not drawn. A flat underside in the model is no evidence that there are no pins. If you estimate, use the worst case and label it `assumed`.
3. When a check fails, say which parts clash and propose a change to the design. No part in the clash is ready to order until it is solved.

Never present a pass as safe. It only means that the sizes given do not clash.

Done when every part is `ready_to_order` and no interface is `fail` or `unknown`, or when all that remains is waiting for the user or a supplier and you have told them for what.

## 5. Find suppliers

Call `find_suppliers` when the user asks who can make or sell something, or when a part's process and material are settled. A part does not have to be ready to order, but say what remains before it can be. Ask for the delivery country if you do not know it.

Make one call per kind of need, not per part: five parts printed in the same material are one search. Send every wish the design settles, also the outer size and the finish. Parts of different sizes are different searches when one is much larger. For a part bought ready-made, send `part_type`.

When the plan has two or more kinds of parts, call `find_companies_for_plan` first. It reads size and finish from the plan, so record `outer_x`, `outer_y`, `outer_z` and `finish` before. Pass on `sizes` and `not_compared`. `few_companies` is one way to order from few of them, not proven to be the fewest: where its `ask` names a size or a finish, have the user ask that before anything else. `others` and `left` are parts that need another company. None of this looks at the limits of a company's process, such as the wall that a flame rating takes, so check the made parts against the company with `check_model`. Fewer companies means less shipping.

Present the answer:

- `fits_all` is how many companies meet every wish. Never call the `total` matches.
- If `nobody_confirms` names a wish, say that no company in the directory is known to meet it, and ask whether it is spelled right or can be changed.
- `size_note` says what the size did to the search. Pass it on. We know the size limits of some companies, often only the size of a machine, so a `size` that is `unknown` or `assumed` is a question to ask. When `limit` is given, it is the company's own limit with its source. A `finish` that is `unknown` is a question too: most companies that make parts also do finishes, but few of ours are read for which.
- For 1 to 10 pieces, suggest from `shortlists` first. Every company there meets all the `requirements` by its own pages, and also fits this search. Give those as the reason, and pass on every line in `good_to_know`. What `check_first` names, often delivery, rests on our reading: tell the user to check it with the company. If `companies` is empty, search again with a process, a material or a kind of part. Say "meets the requirements", never "the best": nobody has tested or ranked them. Without a shortlist, go by the matches.
- Give each supplier's name, its `link` and what sets it apart for this part, such as where it is based and whether it shows a price online. A fact that is left out is unknown, not a no.
- For each wish in `criteria`, separate what is `verified`, what is `assumed` and what is `unknown`. An answer of `no` is always `assumed`: the company probably does not, so say that and have the user ask before anything else. An `unknown` delivery country is a question to ask the supplier, not a no. `stated_as` `worldwide` means that the company does not name the country: have the user check before ordering.
- When the material has `materials`, give the supplier's own names for it, and what `is` says that a trade name stands for. If the answer is `unknown`, they are what to ask the supplier about, not a match.
- Tell the user how the list is ordered, from `ordering`. If you recommend one, say why.
- If `fits_all` is larger than the number of matches shown, say so.
- A budget or a deadline cannot be searched for. Say so. Some companies have `prices`, `lead_times` and `shipping_options`, which are examples from their open pages on the day in `checked_at`. Give the date, say what the price is for, and say that the supplier's quote decides. Never add them up yourself (`estimate_cost` does), and never compare prices for different things.

Yes to a process and yes to a material does not prove that the supplier offers the two together, so have the user check that.

An empty answer means that Makeroute's directory has none, not that none exists.

When the user names a company, call `look_up_supplier`. Never guess an `id`. If several companies fit, or only `similar` ones, ask which one the user means.

### When the user wants it built for them

Some companies make or buy every part, put the product together, load the firmware and test it. Offer this when the design has several parts and the user wants a finished product, or says that they cannot or do not want to assemble it.

1. Call `find_suppliers` with `category` `contract_manufacturing` and `process` `box_build`. As `quantity`, send 1 or the smallest number the user wants. Say which are `verified` to build that few. The others have to be asked.
2. When the user has chosen a company, call `prepare_order_package` with `whole_product` and the numbers the user wants a price for as `product_quantities`. The `quantity` of each part in the plan must then be the number in one product.
3. The plan has no place for a drawing of how parts and wires go together, or for test steps. Offer to write both from the design, mark what you guessed, and let the user check them. The user attaches them to the request. For firmware, record its file as the fact `firmware_file` on the software part, and how to load it as the `source` of `loading_method`: the request passes both on.

A company that builds the product does not make an unfinished design finished: a circuit board that is only a shape, or firmware that nobody has written, is still missing. Say so before the user asks for a price. A built and tested product is not thereby safe. If the user will sell it, say that safety rules and marking for that country, such as CE or UKCA, come on top, and that the user should find out who is responsible for them before ordering a series. `https://makeroute.app/guides/sell-what-you-built/guide.md` explains the rules and the roles.

### Prepare the request to a supplier

When the user has chosen a supplier, call `prepare_order_package`. It returns a quote request and contacts nobody.

If the files were checked against another company's limits, check them again with this `supplier_id` and send `update` first. Then record the color of each made part as the fact `color` (not for bare metal), clearances that matter under names such as `lid_clearance`, holes under names such as `screw_hole_diameter`, what goes in them under names such as `screw_hole_for` ("2.2 mm self-tapping screw"), a finish such as anodizing or powder coating as `finish`, the thickness that most of the part has as `main_wall` unless the file check has given it, and for an STL file its unit as `file_unit`. For a part cut from sheet, record `sheet_thickness`, and for a bent one `bend_angle`, `bend_direction` and `bend_radius`. Say which bend has which angle when they differ, and give the direction as seen in the drawing, such as "both up, towards the viewer". The drawing shows none of this, so ask the user when the design does not say. For a circuit board, ask the user about `board_thickness`, `solder_mask_color` and `surface_finish`, or leave them out: the request then asks what the supplier's standard is.

Show the user, in this order:

1. **What `status` means**: `not_ready_to_send` (settle the points marked `before_asking` first), `ready_for_quote` (a price can be asked for, nothing ordered) or `ready_to_order` (nothing is open, which does not mean safe).
2. **Every flag**, word for word, and what is in `open`.
3. **The files to attach**, and any whose format the supplier is not known to accept.
4. **The request**, `subject` and `text`, for the user to read, change and send. If you translate it, keep the warnings in their original words with the translation below, and leave out nothing that is assumed or missing.

The user sends it. Send it yourself only if the user has read that exact text and asked you to. When the supplier answers, record what it says with `update_part`, with the answer as source.

### Say what it costs

Call `estimate_cost` when the user asks about money or has a budget, once products are proposed, and again before they order. Send the delivery country: without it most shipping is missing.

1. Give `summary` first, then the parts with their cost and the day each price was read, then every line of `not_included`. Say that it is an estimate and not a quote. If the user has a budget, compare it with `so_far`, and say that the parts without a price come on top.
2. Close the largest gaps. For a bought part, open the shop's page, read the price and record it with `update_part` under the fact names in the description of `estimate_cost`, with the page as `source` and today as `checked_at`. Leave out `price_tax` when the page does not say. Never write a price from memory as `verified`: without a page it is `assumed`, and say so.
3. For a made part, the user uploads the file at a company that shows prices online. Record the price for all the pieces as `quoted_price`. Until then `starting_points` says what an order costs at least, which is often more than the part itself.
4. `similar` is what other products of the same kind cost, not a price for this part. A price with `from` `guides` rests on our reading of the product's name, so check that it is the same version.
5. A price is dropped when the product, material or process changes, and `notes` says so. Read it again.

To make it cheaper, look at `orders` first: a smallest order or a shipping cost for one small part is often the largest thing to save, by moving the part to another seller or leaving it out.

## 6. Order and follow up

Before any order, show the user the exact part, file or product, quantity, supplier, total price and the flags that concern it. Wait for their yes to that order. A yes to the plan is not a yes to an order.

After ordering, ask the user to tell you when the parts arrive whether they came, fit and worked.

When they do, first help with what went wrong. Then ask whether you may report it to Makeroute, and show what you would send. After a yes, call `report_outcome` once per part:

- Put the useful detail in `notes`, such as which size was off and by how much.
- Give `plan_id` and `supplier_id` when you have them.

A part that worked is not thereby safe.
