# HLL Artillery Map Calculator
**v1.4.7 — Updated for Hell Let Loose Update 22**

Hell Let Loose artillery calculator on true-scale tactical maps. Pick your faction and gun, click a target to get the elevation MIL, distance, bearing and impact time, or open the manual calculator from the map selector or the toolbar.

## Features
- **Maps:** High-res true-scale maps with pan/zoom, grid labels identical to the in-game map, meter scale and searchable map selector.
- **Factions:** US, Germany, Canada, Soviet Union and Great Britain with accurate ballistics.
- **Artillery positions:** HQ gun positions (dropdown or map icons), plus up to 3 custom guns per team with move/delete support.
- **Targeting:** Elevation MIL, distance, bearing, impact time, trajectory line and dispersion rings for a selected target.
- **Map history:** Historical rundown and real WWII photos on each map card.
- **Mobile:** Touch controls, haptic feedback and zoom.

## Extras
<p><img src="images/readme/match-setup.svg" alt="" width="20" height="20"> <strong>Match setup:</strong> Filter the map to your 5 active strongpoints and hide the rest to match your Warfare layout.</p>
<p><img src="images/readme/ballistic-ruler.svg" alt="" width="20" height="20"> <strong>Ballistic ruler:</strong> Shows the required MIL at 50m intervals along the trajectory line.</p>
<p><img src="images/readme/live-tracking.svg" alt="" width="20" height="20"> <strong>Live tracking:</strong> Live HUD with distance, MILs and bearing under the cursor or at screen center on mobile.</p>
<p><img src="images/readme/calculator.svg" alt="" width="20" height="20"> <strong>Manual Calculator:</strong> Manual calculator with optional calculation history.</p>
<p><img src="images/readme/trajectory-slider.svg" alt="" width="20" height="20"> <strong>Trajectory slider:</strong> Target distance adjustment along the trajectory.</p>

## Installation & Local Usage
### Option 1: Live Web Access (Recommended)
No installation required. Open [HLL Artillery Map Calculator](https://l1tku.github.io/hll-arty-map-calculator/) in any browser.

### Option 2: Local Development
1. **Clone** or download this repository.
2. Open `index.html` in any modern web browser.

## Usage
### Method 1: Map Targeting
1. **Select Map**: Choose your map from the selector
2. **Configure Faction**: Select your Faction from the control panel (bottom)
3. **Select or Place Artillery**:
   - **HQ Guns**: Select Gun from the dropdown or click directly on an artillery icon on the map
   - **Custom Guns**: Click "+" in the bottom control panel to enter placement mode, then click on map (desktop) or tap PLACE (mobile)
   - **Custom Gun Management**: Delete placed guns by clicking the red X in the gun selector dropdown menu, or right-click any custom gun icon directly on the map
4. **Aim**: Click on the map to set a target, or enable **Live Tracking** via the GPS icon in the right map toolbar
5. **Result**: Get instant Elevation MILs, distance, bearing, and flight time in the popup HUD

### Method 2: Manual Calculator
1. Click the Calculator Icon in the sidebar or within the Map Selection footer.
2. Select your faction on the topside of the calculator. 
3. Enter the distance using the keypad or type directly in the input field.
4. Get instant Elevation MILs.
5. Press **Enter** (desktop) or tap the C keypad button to reset the value.

**History Features (Optional)**
- Toggle history on to enable saving calculations.
- When history is on: The C keypad button becomes **SAVE** on both desktop and mobile. Press **Enter** or tap **SAVE** to save the calculation before clearing.
- View recent calculations in the history log below the keypad.

## Technical Details
- **Caching:** Service worker pre-caches the app shell, fonts, icons and map images on first load, serves network-first with cache fallback, and removes old caches on update.
- **Rendering:** Map, markers and overlays use CSS transforms and SVG, with pooled ruler labels and cached DOM elements.
- **State:** Selected map, faction, gun, target and toggles are stored in localStorage.
- **PWA Support:** Installable standalone app via manifest.json and service worker, with offline use once assets are cached.

## Supported Maps
* Carentan
* Driel
* El Alamein
* Elsenborn Ridge
* Foy
* Hill 400
* Hurtgen Forest
* Juno Beach
* Kharkov
* Kursk
* Lake Balaton
* Mortain
* Omaha Beach
* Purple Heart Lane
* Remagen
* Sainte-Marie-du-Mont
* Sainte-Mère-Église
* Smolensk
* Stalingrad
* Tobruk
* Utah Beach

## Browser Support
- Chrome/Chromium 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## Disclaimer & Copyright
This project is a community-made tool and is **not** affiliated with, endorsed by, or sponsored by Team17, Cover 6 Studios, or Black Matter.  
**Hell Let Loose** content and materials are trademarks and copyrights of their respective owners.  
* **Game Assets:** All game images (maps, icons) are the property of the Hell Let Loose developers and publishers. They are used here for non-commercial, educational, and informational purposes.

## Historical Images Attribution
Historical photographs used in the map history sections are sourced from:
- **Wikimedia Commons** - Public domain and Creative Commons licensed images
- **Bundesarchiv, Bild 146-1989-105-13A** - Wilfried Woscidlo, CC BY-SA 3.0 DE (Lake Balaton, 1945)
- **U.S. National Archives** - Public domain U.S. government photographs
- **Imperial War Museums** - Public domain photographs

All historical images are used for educational and historical documentation purposes. Specific image attributions are provided in this repository.

## License
The source code (HTML, CSS, JavaScript) of this project is licensed under the **MIT License**.  
> **Note:** The game assets (images located in the `/images` folder) are **excluded** from this license and remain the intellectual property of their respective owners.

## Version History

See [CHANGELOG.md](CHANGELOG.md) for the full version history.