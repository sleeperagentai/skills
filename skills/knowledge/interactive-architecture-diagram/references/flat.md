# Flat drawing

Read when the agreed style is flat.

- Positions go straight from grid units to pixels (about 20 px per unit). Every node is the same rounded box (about 164 by 64 px, 13 px radius) with a tone fill, a dark outline and a small hard offset shadow, so it reads as a card on the page.
- The label lives inside the box, not in a pill below it. From the left: a rounded glyph tile in a darker shade of the tone with a stroke glyph (server, balancer, users, database...), then the name in bold, an optional second line, and an optional load meter. Names up to about 13 characters fit; if one does not, widen every box together rather than shrinking the text or widening one box.
- Load meter: a thin track with a fill and a percentage at its right end. The fill tweens with `load` and changes colour by level (green below 70%, amber to 90%, red above). `hot` adds a thicker red outline to the box; `down` greys the box, dashes its outline and empties the meter; `standby` dims the box until it is promoted. Pair each with a badge so colour is never the only signal.
- Badges are pills above the box. A group's label is a pill straddling the top edge of its region.
- Links are orthogonal: straight, or with one or two right-angle bends. End each link at the edge of its box with a gap of about 8 px by intersecting its last segment with the box's rectangle; a fixed trim length is wrong for boxes that are wider than tall. Fan-outs share one trunk and then split. When a second node fans out to the same targets, give it its own trunk at least 1.5 units from the first so the lines do not overlap.
- Spacing: at least 12 units between columns and 7 between rows, centre to centre. Draw packets beneath the nodes so they disappear into a box when they arrive.
- The background tile is one grid unit square with its lines passing through grid points. The fade and coverage rules are the same as for isometric: read the background bullets in [isometric.md](isometric.md).
