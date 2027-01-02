# Without the Makeroute server

Use this when `create_build_plan` is not available. You do the plan's work by hand. Tell the user that the plan is yours and was not checked by Makeroute.

## Build the plan

1. Give each part a kind: **made** (printed, machined), **bought** (off the shelf), **custom electronics** or **software**. If you cannot tell, ask the user, and do not treat it as bought.
2. Go through the checklist for its kind below. Each item is met or missing, with a certainty label from the skill's step 1.
3. Set readiness:
   - `ready_to_order`: every item is met and `verified`
   - `needs_design`: design work remains, such as a board that is only a shape
   - `needs_decision`: the user must choose something, such as which display
   - `blocked`: depends on another part that is not ready. An enclosure drawn around bought parts with guessed dimensions is not ready
4. Offer an alternative for each part that is far from ready.
5. List the next steps in order, each with who acts: user, agent or supplier.

Continue with step 3 of the skill. When something changes, go through the affected parts again and show the user the new plan.

## Find suppliers without the server

The website has the same search as `find_suppliers`, as JSON. Its address is `https://makeroute.app`. If that is not a web address here, ask the user which site the skill came from.

- **Search:** `https://makeroute.app/search.json?category=3d_printing&process=MJF&material=PA12&delivery_country=DE&quantity=3`. Other wishes are `part_type` for something bought ready-made, such as `part_type=rotary_encoders`, `file_format`, `based_in` for a company in a certain country, `instant_quote=true` for a price online, `sells_to_consumers=true` for a private person, `agent_access=1` for a company with an MCP server or API of its own, known for few, and `offset` for the next matches. `problems` in the answer names what was ignored: correct it and search again before you say who fits.
- **Size and finish** of a made part: `&size=420x300x60` in mm, which for laser cutting is the two sides and the sheet's thickness, and `&finish=anodizing`. `size_note` in the answer says what the size did.
- **Several parts at once**, instead of `find_companies_for_plan`: `https://makeroute.app/search.json?need=development_boards.with_display&need=components.rotary_encoders&need=3d_printing.MJF:PA12*3&delivery_country=DE`. Write one `need` for each kind of part, at most 12, as `category.name:material~finish@size*quantity`, such as `cnc_machining.milling:6061~anodizing@420x300x60*2`. The name is a process or a part type, and all but the category can be left out. `few_companies` is one way to get everything from few companies, `together` says who may supply several and what to ask them, and `parts` has a search for each part. Leave software out.
- **Which categories and part types exist:** `https://makeroute.app/llms.txt`.
- **One company by name:** `https://makeroute.app/search.json?company=Unionfab`. `record` in the answer has everything about it, with sources and dates.

Present the answer as step 5 says. If you cannot open the address, tell the user that you have not searched Makeroute's directory, and give them `https://makeroute.app/search` to open.

There is no `estimate_cost`. Make a table of your own: each part, the price for all its pieces, the page it was read on and the date, then the smallest order and shipping per seller. Write "no price yet" where there is none, add up only what has one, and say what the sum leaves out. It is an estimate, not a quote.

There is no `prepare_order_package`. Write the quote request yourself: what is asked for and how many, the files, process, material and color, the delivery country, every warning word for word, what is assumed or not settled, and questions about price, lead time, shipping, tax and smallest order. The user reads and sends it.

## Checklists

**Made, 3D printed**

- Export file exists (STEP, 3MF or STL, or DXF or SVG for flat parts)
- Process and material chosen
- Smallest wall and feature within the process's limit
- Fits the supplier's build volume
- Tolerances for mating parts stated
- If a flame rating is required: the wall is at least as thick as the rating demands for that material
- For mains voltage: reviewed by someone qualified, or for a bought product: its safety approval seen

**Bought**

- Exact product chosen (manufacturer part number or product link)
- Dimensions in the design match the product's datasheet
- In stock at a named seller
- For a battery: connector and polarity match what it connects to and, if it is a kind that is charged, the charger's current and temperature range are within the cell's datasheet limits
- For mains voltage: reviewed by someone qualified, or for a bought product: its safety approval seen

**Custom electronics**

- Schematic (not needed once the board files exist)
- Layout (Gerber files)
- Bill of materials with part numbers (not for a bare board)
- Placement file for assembly (not for a bare board)
- Board outline matches the enclosure (if it sits in one)
- Keep-out areas written into the order, not only into the 3D model (if it sits in an enclosure or near a battery)
- Tracks, holes and size within the board maker's limits
- Power and charging specified (for battery designs)
- Circuit and layout reviewed by someone who knows electronics
- For mains voltage: reviewed by someone qualified, or for a bought product: its safety approval seen

**Software**

- Firmware exists and builds
- A way to load it onto the device

**Not known**

- Known whether it is made for this design, bought ready-made or a circuit board of its own

## Where the parts meet

For a circuit board with an enclosure or a battery, answer each question with fits, does not fit or `unknown`. An answer is no more certain than the least certain size behind it. Fits does not mean safe. A part in a known clash is not ready to order.

- Does the board fit inside the enclosure? Compare: length of the board, with everything that sticks out; width of the board, with everything that sticks out; free length inside the enclosure where the board sits; free width inside the enclosure where the board sits
- Is there room above the tallest component? Compare: height of the tallest component, from the board's top side; smallest free height above the board's top side, up to the enclosure or what is mounted in it
- Does the connector line up with its opening? Compare: the connector that must be reached from outside, such as USB-C, or none; width of that connector; height of that connector; width of the opening for the connector; height of the opening for the connector; sideways distance between the centres of the connector and the opening. 0 when centred; vertical distance between the centres of the connector and the opening. 0 when centred
- Can anything under the board touch the battery? Compare: what on the board sits over the battery, such as scroll-wheel encoder, or none; how far pins, solder joints or components reach below the board over the battery, at most; smallest gap between the battery and the board's underside
- Is there a way through for the battery leads? Compare: thickness of one battery lead with insulation, at most; narrowest place that the leads must pass on the way to their connector
- Is the charger set for this battery? Compare: current that the charger on the board is set to, in mA; highest charge current in the battery's datasheet, in mA
- Does the board order say what must stay clear of the battery?

The script `scripts/measure-model.mjs` works without the server too. How to run it is in step 4 of the skill. Compare its sizes and walls with the limits yourself. `scripts/measure-drawing.mjs` does the same for a flat part drawn as DXF or SVG, and `scripts/measure-board.mjs` for the Gerber and drill files of a circuit board.

Limits such as wall thickness and build volume come from the supplier's own pages, with source and date. An item you cannot check is `unknown`, which means missing.
