# Hotel Authority

A browser-based hotel management simulator. You run the hotel through a management dashboard of lists, tables, profiles and reports. There are no 3D graphics or animated characters.

## Two games

| Game | File | What it is |
|---|---|---|
| **Hotel Authority** | `index.html` | The original management game. Run the hotel from a dashboard of lists, tables, profiles and reports. |
| **Hotel Authority Builder** | `builder/index.html` | The same simulation plus a Prison Architect–style map. Build the hotel out tile by tile across multiple floors. |

Each game keeps its own save, so playing one never changes the other. Both are single self-contained files with no build step: open either in any modern browser.

### Play on GitHub Pages

Turn on Pages once: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save**. A minute or two later the games are at:

- Hotel Authority: https://annabxclu.github.io/Hotel-Authority/
- Hotel Authority Builder: https://annabxclu.github.io/Hotel-Authority/builder/

## What's in this prototype

- **Empty lot start (Builder only):** on the new-hotel screen, choose **Empty lot** to start with bare land and no staff. A getting-started checklist on the map walks through laying floor, adding an entrance, zoning a reception, restaurant and guest rooms, and hiring staff. Reservations begin once a finished, reachable guest room exists.
- **Hotel map (Builder only):** one top-down map of your land per floor (56 × 40 tiles, with a road along the bottom). Tools: **Build area** lays floor (walls go up around it automatically; upper floors only on top of the floor below), **Rooms** zones a rectangle of any size above each type's minimum (bigger rooms cost more and please guests more; a door onto the corridor is added automatically; pools and car parks can also go outside on the grass), **Wall** draws walls along the grid in lines or boxes (partitions inside, fences outside; $20 per section), **Door** adds or removes doors (including in drawn walls), **Lift** links floors, **Demolish** clears an area for a partial refund. Construction takes game time. Rooms only go on sale once they're finished and guests can walk to them from an entrance. Guests (circles, coloured by mood) and staff (squares, coloured by department) walk the corridors using pathfinding. Pan by dragging, zoom with pinch, scroll or the +/− buttons.
- **Setup:** hotel name, Sandbox or Career mode, starting budget and starting rating. Every hotel starts with 2 floors, 3 guest rooms, a reception, a restaurant and 9 staff.
- **Game clock:** 1 real second = 1 game minute at 1×. Pause, 1×, 2× and 4× speeds. The clock pauses when the tab is hidden.
- **Reservations:** requests are generated automatically. The player accepts, declines or offers another room. Overlapping bookings are blocked, and confirmed guests who never arrive become no-shows.
- **Manual check-in:** a checklist validates the room (vacant, clean, big enough, dates valid). If the room isn't ready, the player can reassign it. Walk-in guests leave if they wait too long.
- **Manual checkout:** guests become *Checkout Due* at 11:00 on their departure day and keep their room until the player checks them out. Itemised bill, then confirm payment, then complete checkout. Stays can be extended.
- **Housekeeping:** tasks are created automatically. Assign them manually or turn on auto-assign. Cleaning time depends on room type, condition and staff skill. Rooms go through cleaning and inspection before they're available again.
- **Guests:** permanent IDs, 8 personalities, preferences, budgets, activity simulation, spending history, requests, complaints, reviews and past stays.
- **Operations:** floors, rooms (8 categories), room upgrades, in-room extras, 12 facility types, restaurant menu, opening hours and stock, room service and guest requests, personnel (hire, fire, shifts, training), marketing campaigns.
- **Finance and reports:** permanent transaction history, daily, weekly and monthly summaries, pricing controls, occupancy, ADR, RevPAR and rating trends.
- **Career mode:** 7 objectives with rewards and unlocks, plus achievements. Buying floors is never locked behind a level.
- **Saving:** automatic, to browser storage (and to the player's account when run as a Claude artifact). Save codes can be exported and imported. Only one tab runs the simulation at a time.

## Roadmap

The target stack is Next.js, React, TypeScript, PostgreSQL, Prisma and Tailwind, with a server-authoritative simulation.

1. Scaffold Next.js + Prisma + Postgres with accounts.
2. Move the simulation (`stepMinute`, reservations, check-in/out, housekeeping, finance) into server-side modules with a tick loop per online hotel.
3. Put money, reservations and room assignments inside database transactions. Add an exclusion constraint so a room can't be booked twice for the same dates.
4. Rebuild the dashboard screens as React components.
