# Adding projects and builds

## Quickest: ask Claude in the project chat

Post something like this and Claude adds it to the hub:

```
New project: Cash App Kiosks
Client: Cash App · Status: In design
Pieces:
- Kiosk Shell ×4: notes "panels numbered clockwise from the screen side"; stock 3/4" Baltic birch, 1/2" MDF
- Signage Header ×4
Links: packet https://docs.google.com/presentation/d/…, Drive folder https://drive.google.com/…
Models: (attach .3dm files, one per piece)
```

Anything you leave out can be filled in later. Attach Rhino files and Claude uploads them into FTB's permanent storage and links each one to its piece.

Adding a build later works the same way: "Add a Kiosk Base ×4 to Cash App Kiosks, here's the .3dm and packet link."

## Yourself, in the hub

1. Turn on **Edit** (top right).
2. **+ Project** in the tabs. New projects start from the FTB template: Overview (packet, fabrication models, overview drawing), Cheat Sheets, Signage Templates.
3. **+ Add piece or link group** at the end of the board. New pieces start with one viewer slot and a Build Packet Reference Page link.
4. For a build that's like an existing one, use **⧉ Duplicate** on its card: it keeps the notes, stock and link titles, and clears the model and addresses.
5. In a piece, **Upload model** sends the file to permanent storage. The tile shows "Processing" and then "Saved in FTB storage".

## What a piece holds

| Field | Example |
|---|---|
| Name | Curved Display Table |
| Build quantity | 2 |
| Shared with client | on/off |
| Build notes | one line each: "Uprights 1-10 left to right" |
| Stock / materials | 3/4" MDF, 1/2" MDF, 3/4" Plywood |
| 3D viewers | uploaded model (permanent) or an Autodesk share link (can expire) |
| Files + links | packet page, .3dm / .skp downloads, cut files, PDFs |

**Paint notes:** each piece has a Paint notes box in its editor (colors, sheen, primer, masking). They show on the card under a red "Paint" label.

**Archiving:** when a job wraps, turn on Edit, open **Project settings** and tick **Archived**. It leaves the top bar and moves into **Project Archive** (top right, next to Gallery): a folder for each archived project, grouped by the year it was archived, with its latest photo and first few pieces on the folder. Search there covers names, notes, links and materials; click a folder to open the project as normal. An archived project's page has **Back to archive** and **Unarchive** buttons.

**Project pages** fill the screen with columns of cards, then continue to the right. Use the ← → arrows or a mouse wheel to move sideways, or click a piece's name in the bar above the cards to jump straight to it. Phones still show one long column.

## 3D Print / Trophies board

The Shop tab has two boards: **Shop** and **3D Print / Trophies** (switch at the top). The print board runs Printing → Post-processing → Assembly → Paint → Completed and works the same way as the Shop board. Its lobby view is `https://ftbshop.fun/#tv-print`.

## Shop board and lobby TV

The **Shop** tab has the same columns as the lobby TV: **CNC**, **Build**, **Paint** and **Completed**, plus a **Queued** column on the left that stays off the TV. Inside each shop column, jobs marked **Waiting** are ready for that shop and haven't been started; the rest are being worked on (Cutting, Building, Painting).

- When a shop finishes a part, click **To build**, **To paint** or **Completed** on its card. It shows up as Waiting in that column until that shop clicks **Start build** or **Start paint** (CNC, then build, then paint, skipping what a part doesn't need). A waiting card can also skip ahead.
- To put a card anywhere by hand, click ✎ and change **Where is it**.
- On a completed order, tap where it goes next: **Pickup**, **Wrap for truck**, **FOH table** or **Ship**. A completed order with no tag for more than 4 hours turns amber.
- Click **Out the door** once it's gone.

For the lobby screen, open `https://ftbshop.fun/#tv` on the TV's browser, sign in once, and leave it. It shows CNC, Build and Paint side by side with how long each job has been there, plus a narrow Completed column showing where each finished piece goes. Queued orders stay off the TV. It refreshes every 30 seconds; double-click exits.

## CNC jobs: tasks, subtasks, files and notes (replaces TickTick)

The CNC column is the router's board. Type a job into **+ Add a CNC job** at the top of the column and press Enter: the job's panel opens with the note ready to type in. Drop files on the panel (or paste, or click to attach) and add subtasks with Enter. Everything saves as you type; there's no Edit menu to go through. Dropping files straight onto the **+ Add a CNC job** box makes one job per file, named after the file (or one job with all of them, if you typed a name first).

Click any card to open its panel. Subtasks show as checkboxes on the card, so the router can tick off sheets right from the board; click a subtask in the panel to give it its own note and files. **Where it is** in the panel moves a job anywhere on the board, and **More details** has qty, who it's for, project and the rest.

**Search every job, note and file** above the board looks through every job ever posted, finished ones included, matching titles, notes, tags and file names. Each word you type must match.

Links like `ftbshop.fun/#job/<id>` open a job's panel directly (the address bar shows it while a panel is open).

### Bringing in TickTick history

In TickTick, go to Settings → Backup → **Generate backup** to get a CSV. On the Shop tab, click **Import TickTick** and pick it. Finished tasks go into the job history (search finds them, the board doesn't show them); open ones land in the CNC column. Importing a newer backup later is safe: it updates imported tasks nobody has changed in the hub and never makes duplicates.

The backup lists attached files by name only, so after importing, old attachments show as "In the TickTick backup · file not copied over" until you copy them.

### Copying the old files over

In the same **TickTick import** box, under **Copy the attached files**, sign in with your TickTick email and password. If you sign in to TickTick with Google or Apple, open the "Signed in with Google or Apple?" part instead and paste the `t` cookie as it explains. Then click **Copy files** and keep the box open until it's done (it works through about a dozen files at a time).

Your password goes to TickTick once and isn't stored. The sign-in TickTick gives back is kept on the server for 6 hours at most, never shown in the browser, and dropped as soon as the copy finishes or you click **Forget TickTick sign-in**. Signing in again later picks up anything that failed. This uses TickTick's own web-app API, which isn't an official API, so if TickTick changes it the copy may stop working; the files already copied stay.

Storage: jobs live in the D1 database `ftb-hub-tasks` and files in the R2 bucket `ftb-files` (both bound in wrangler.toml). Uploads are capped at 100 MB per file.

## Sign-in and comments

Everyone signs in through Cloudflare Access with their @ftb.design email (a code is emailed to them). Their name and initials show at the top right; click it to change the name that appears on comments.

Every piece or link group on a project page has a **Comments** button at the bottom of its card. Open it to read the thread and post (Ctrl+Enter posts). You can delete your own comments.

Setup (done 2026-10-19 for ftbshop.fun):
1. In Zero Trust, go to **Access > Applications** and add a self-hosted app for `ftbshop.fun` with an Allow rule for emails ending in `@ftb.design`.
2. Copy the app's **Application Audience (AUD) Tag** (on the app's overview) and your team domain (Zero Trust **Settings > Custom Pages**, e.g. `ftb.cloudflareaccess.com`).
3. Put them in `wrangler.toml` as `ACCESS_AUD` and `ACCESS_TEAM_DOMAIN` (they aren't secret) and push. Until then, comments are read-only.

## Job photos and the Gallery

Every project page has a **Photos** strip above the pieces. Tap **+ Add photos** on a phone to take a picture or pick several from the camera roll, optionally choose which piece they show and add a caption, then **Upload**. Photos are shrunk on the phone first (about 2,500 px on the long side), so they upload fast and storage stays small. Tap any photo to see it full size; swipe or use the arrow keys to move through them. You can delete photos you uploaded.

The **Gallery** button (top right) collects every photo, one album per project (archived projects included). An album shows its photos grouped by day, newest first, and can be filtered by piece. Links like `ftbshop.fun/#gallery/<project-id>` open an album directly.

Photos are stored in the Cloudflare R2 bucket `ftb-photos` (bound to the Worker as `PHOTOS` in `wrangler.toml`). Only signed-in team members can see the site, so "public" means everyone on the team sees every photo.

## Projects added from chat

When Ben posts a new project in the project chat, Claude adds it to `data/additions.json` and pushes. On the next page load the Worker adds each listed project to the live hub once (it remembers which in `hub.addedIds`), so editing or deleting it afterwards in the hub sticks. No login token is needed.

A viewer there can reuse a model already uploaded to the private vault: `{ "label": "XUMO Sculpture", "fromVault": "xumo sculpture" }` picks up the vault item whose name or file name contains that text when the project is first added (no second upload). If nothing matches, the slot stays empty for an upload.

Client files (renders, models, logo art) are never committed here, because this repo is public: upload them in the hub instead.

## Reference images on pieces

Each piece can carry reference images, such as a screenshot from the build packet. Turn on **Edit**, click ✎ on the piece, then paste a screenshot anywhere in the editor (Ctrl+V or ⌘V) or click **+ Image**, and Save. The image shows on the card under the 3D viewer; click it to see it full size. Reference images are stored in R2 under `refs/` and stay out of the Gallery.

## Assembly instruction GIFs

Open a piece's 3D viewer and use **+ Add assembly GIF** in the side panel to attach an animated GIF of the assembly steps (up to 30 MB). It shows in the panel and opens full size when clicked; **Replace** and **Remove** sit next to it. GIFs are stored in R2 as-is, so they stay animated.

## Piece status tags

Every piece with a 3D model slot (except Overview cards) has a status tag next to its title: Design, Sent To CNC, Printing, Building, Painting, LED or Complete. Click it to change it (no Edit mode needed); "+ Status" means none is set. The piece chips in the nav bar show the status color as a dot.

Videos work too: pick them alongside photos in **+ Add photos**. They upload as-is (MP4, MOV or WebM, up to 100 MB each) with a progress percentage, show a ▶ badge in strips and albums, and play in the full-size viewer.

## Several models on one card

A piece can hold several 3D models, one per part that needs its own assembly view. In **Edit**, click **+ Add another model** under a card's models (or **+ Add model** in the piece editor), give it a name such as "Base frame", and upload the file. Each model shows on the card under its own name and gets its own assembly GIF; inside the viewer, buttons along the top of the side panel switch between the card's models.

## OBJ folders and models with textures

An OBJ needs its .mtl and texture images to show in color. In the piece editor, click **Upload a folder** next to "Upload model" and pick the folder that holds the .obj, .mtl and textures (subfolders like `textures/` are kept). You can also select several files at once in the normal picker, or pick a .zip. The hub zips them in the browser and tells Autodesk which file is the model (it prefers .obj, then .3dm, .skp, .fbx and so on). Picking loose files flattens any subfolders, so use **Upload a folder** when the .mtl points into one.

## Sketchfab models

Instead of uploading, a model slot can show a Sketchfab model: in the piece editor paste the model's Sketchfab page link (https://sketchfab.com/3d-models/…) into **Or Sketchfab link** and Save. The card shows the Sketchfab thumbnail, and the viewer plays Sketchfab's own embed. Sketchfab models have no download button.

## Downloading models

Every uploaded model keeps its original file (the .3dm, .skp and so on) in our persistent Autodesk bucket. The ⤓ button next to "Open 3D Viewer" on a card, and **Download** in the viewer's side panel, fetch that original file through a link that expires after 10 minutes. Models added only as Autodesk share links have no download.

## Sharing a model outside FTB

Open an uploaded model's viewer and click **Get a view-only link** under "Share outside FTB", then **Copy**. Anyone with the link (ftbshop.fun/share/…) sees just that one model in the Autodesk viewer, with no login and no access to the rest of the hub. Each model has one link; **Turn off** kills it, and getting a new one later makes a different link. Links don't expire on their own (Ben's call, 2026-11-11). KV keys: `share:<token>`, `shareFor:<urn>` (src/shares.js).

This needs a Cloudflare Access rule so outsiders skip the team login on that path only: Zero Trust → Access → Applications → Add an application → Self-hosted, name "FTB Hub shared models", domain ftbshop.fun with path `share`, and one policy with action **Bypass** and include **Everyone**. Everything else on ftbshop.fun stays behind the "FTB Hub" app.

## Private vault (ftbshop.fun/vault)

Ben's own gallery of models to share with people outside FTB, one link at a time. Nothing in the hub links to it. Only one signed-in email can open it: the `VAULT_OWNER` Worker Secret if set, otherwise whoever opened /vault first (KV `vault:owner`). Everyone else gets a plain "Nothing here" page.

- **Upload model** (or drop a file or folder anywhere on the page): same Autodesk path as hub uploads, so .3dm, .skp, .obj + textures, .stl, .glb and zips all work and the file stays in the persistent bucket.
- **+ Sketchfab link**: paste a Sketchfab model link; it shows in Sketchfab's own player.
- Open a model, then **Get a view-only link** and **Copy**. The link is ftbshop.fun/share/… (same public path as hub share links, shown dark), works until **Turn off**. Deleting a model also turns its link off.

KV: `vault` (all items), `share:<token>` with `vault: <itemId>`. Code: src/vault.js, public/vault.html.
