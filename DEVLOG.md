# 📝 Development Log (DevLog)

A quick log of progress and updates. Please keep entries concise.

**Format:**
`- [YYYY-MM-DD] [Name (Role)]: Summary of work done`

---

## 📅 November 2026

### 2026-11-22
* **Timur (Dev):**
  * Created abstract base class `BP_GrabbableItem` with integrated magnetic distance-pull (Gravity Glove telekinesis), smooth flight interpolation (`VInterp To`), automatic `TryGrab` hand snap, and a 0.8s drop cooldown preventing immediate re-snapping.
  * Implemented forward-pointing VR raycast (`Sphere Trace For Objects`, radius 15cm, range 120cm) on `BP_XRPawn` for intuitive dual-hand aiming and distance-grabbing.
  * Built `OnItemCaught` hand-off event on `BP_XRPawn` ensuring true physical "hold-to-grip and ungrip-to-drop" ergonomics across both controllers.
  * Reparented `BP_OxygenTank` to inherit from `BP_GrabbableItem`, providing seamless ground reachability and magnetic retrieval without bending down to the physical floor.
  * Hardened `BP_OxygenStation` socket docking and ejection filters (`Other Comp == ItemMesh`) to eliminate trigger interference and socket re-snapping.

### 2026-11-14
* **Timur (Dev):**
  * Created interactive `BP_OxygenStation` with finite oxygen reserves, player refill trigger zone, and Action Button integration (`IA_Interact` on Quest 'A' button & 'E' keyboard).
  * Implemented physics-simulated grabbable `BP_OxygenTank` with dual-hand VR grab and throw capabilities.
  * Engineered magnetic socket docking system: seamless hand-release via `E_GrabType` bypass, snap attachment, latent release guard (`0.5s` delay with `Is Valid` protection), and natural pull-to-demount via `OnComponentEndOverlap`.
  * Guarded station transfer tick so gas can only be replenished when an actual physical tank is docked and loaded.
  * Added `CapsuleCollision` to `BP_XRPawn` enabling reliable station trigger detection and interact inputs.
  * Logged pending VR polish items: floor grab reachability / offset and socket Z alignment.

### 2026-11-12
* **Timur (Dev):**
  * Added dynamic exertion-based stamina recovery delay (`StaminaRegenDelayTimer`) using `Lerp` scaling between 0.5s (minor sprint) and 2.5s (total exhaustion).
  * Built physiological oxygen depletion system (`UpdateOxygen`): base drain calibrated to tank lifetime (10 minutes) with real-time breathing multiplier scaling up to 2.5x during stamina exertion.
  * Implemented oxygen replenishment API (`FullRefillOxygen` and `AddOxygen`) for station docking and portable canister interactions.
  * Fast-forward merged verified survival gameplay mechanics into `main`.

### 2026-11-11
* **Timur (Dev):**
  * Created dedicated `BP_PlayerStatsComponent` ActorComponent in `Content/_Shared/` to decouple survival statistics from pawn logic.
  * Configured core survival variables (O2 duration, stamina rates, flashlight battery, compass navigation).
  * Built live 360° VR compass heading normalizer and 8-cardinal direction calculator (`[N, NE, E, SE, S, SW, W, NW]`).
  * Implemented VR sprint locomotion via `IA_Sprint` mapped to Left Thumbstick Button across Quest, Index, Vive, and Left Shift.
  * Built modular `UpdateStamina(DeltaSeconds)` function with framerate-independent drain, clamped regen, and exhaustion auto-stop.
  * Cleanly merged `feature/vr-helmet-hud` into `main` to establish the station blockout + core survival gameplay baseline.

### 2026-11-09
* **Timur (Dev):**
  * Created physical Astronaut Helmet system (`HelmetRoot`) with realistic rotational inertia and head lag using damped `RInterp To` math.
  * Designed translucent helmet visor glass material (`M_VisorGlass_Warp`) with crystal-clear center vision and peripheral corner comfort vignette.
  * Modeled and integrated custom curved single-surface 3D astronaut visor mesh (`visor.uasset`) to wrap naturally around player's stereoscopic field of view.

### 2026-11-02
* **Timur (Dev):**
  * Implemented full 360° VR Smooth Locomotion on Left Thumbstick (`IA_Move` 2D Vector + head-oriented vector math).
  * Added obstacle collision sweeping (`bSweep`) and framerate-independent walking speed.
  * Implemented Main Menu movement auto-lock (`bAllowLocomotion`) based on level detection.
  * Added ambidextrous laser pointer interaction (`IA_Shoot_Left` & `IA_Shoot_Right`) with multi-headset bindings (Quest, Index, Vive, WMR).
  * Standardized Snap Turning to Right Thumbstick (`IA_Turn`) matching VR industry standards.

## 📅 October 2026

### 2026-10-31
* **Timur (Dev):**
  * Created `L_MainMenu` and 3D VR interface (`BP_MenuBoard` + `WBP_MainMenu`) styled with team UI tokens.
  * Implemented VR controller laser pointer & trigger click (`IA_Shoot_Right` on Meta Quest 2).
  * Added click debounce protection (`DoOnce` + button disable) to prevent duplicate level loads.
  * Verified end-to-end VR game loop: 3D Menu -> Quest 2 pointer click -> fade transition -> Campus load.

### 2026-10-22
* **Timur (Dev):**
  * Created `BP_VRGameInstance` for persistent VR comfort & volume settings.
  * Built camera fade transitions (`TransitionToLevel`, `OnLevelLoadedFadeIn`) to prevent VR motion sickness.
  * Created `BP_SaveGame` with auto save/load from disk on startup (`SaveSettingsToDisk`, `LoadSettingsFromDisk`).

### 2026-10-20
* **Team:**
  * Assigned team roles (Reference, Blockout, Art Direction, Concept Art, UI/UX, Narrative, 3D Art, Dev).
  * Project Miro board and Discord co-working channels set up.

### 2026-10-26
* **Can Berk (Level Designer)**
  * Created Sublevels for each building and Navigation
  * Did file management
  * Started on Building A Level 0 Blockout

### 2026-11-02
* **Can Berk (Level Designer)**
  * Started on Building B Level 0 Blockout

### 2026-11-05
* **Can Berk (Level Designer)**
  * Progress on Building A and B Blockout, Levels 1, 2, 3 and the elevated bridge in between.

### 2026-11-09
* **Can Berk (Level Designer)**
  * Progress on Building C, only the frame for now.

### 2026-11-11
* **Tomasz Pyka (Landscape design)**
  * Started the landscape shape and basic texture

### 2026-11-12
* **Tomasz Pyka (Landscape design)**
  * Experimented a bit more with landscape and light

### 2026-11-21
* **Can Berk (Level Designer)**
  * Lighting + Building A floor 1 + Goodsky Asset

### 2026-11-22
* **Tomasz Pyka (Landscape design)**
  * Worked on mountain range and some textures

### 2026-11-26
* **Can Berk (Level Designer)**
  * Building A remade with Modular walls
* **Mehmet Timur Gayberi (Lead Dev):**
  * **Dynamic Carry Encumbrance (`BP_XRPawn`):**
    * Implemented pure function `GetSpeedMultiplier` querying `HeldComponentRight` and `HeldComponentLeft`.
    * Applied smooth speed scaling: 100% base speed (0 items), 75% speed (1 item held), 50% speed (2 items held).
  * **Modular Hand State Architecture (`IsHandBusy`):**
    * Created `IsHandBusy(EControllerHand Hand)` pure helper in `BP_XRPawn` for modular hand availability validation across interactive station components.
  * **Root Capsule Collision & Wall Clipping Fix:**
    * Promoted `Capsule` to RootComponent in `BP_XRPawn` (`VROrigin` offset set to `Z = -88.0` for 1:1 OpenXR floor alignment).
    * Configured collision response: `WorldStatic = Block`, `WorldDynamic = Block`, `Visibility = Ignore`, `Camera = Ignore`.
    * Set `PhysicsBody = Ignore` on the pawn capsule, resolving the blocking collision bug when holding objects (e.g. oxygen tanks) close to the chest.
    * Enabled `Sweep = True` on horizontal movement in `EventGraph`, preventing walking through station walls and doorways.
  * **Stair & Slope Locomotion Engine (`GetStepAdjustedDelta`):**
    * Designed dual-trace hybrid locomotion algorithm separating vertical terrain adjustment (`Sweep = False`) from horizontal movement (`Sweep = True`):
      * **Ahead Trace (Step-Up):** Casts 50 cm ahead with 2D-normalized movement vector, detecting steps ($+3.0\text{ cm to }+60.0\text{ cm}$) and lifting the capsule smoothly via `FInterp To` (Speed 40.0) before physical riser impact.
      * **Feet Trace (Step-Down):** Casts downward directly beneath capsule center, detecting ground drops ($-80.0\text{ cm to }-3.0\text{ cm}$) and smoothly lowering the capsule onto lower steps or downhill slopes.
      * **Anti-Hopping Conflict Resolution:** Added `NOT (Ahead Z > Feet Z + 5.0)` gate on the Feet Trace, resolving the "tug-of-war" hopping loop on tall 45 cm entrance steps.
  * **Station Tool Assets:**
    * Imported `Toy_FlashLight` modular assets in `Content/Fab/` in preparation for equippable station flashlight tool.
  * **Custom Astronaut VR Hands Integration:**
    * Successfully integrated custom astronaut gloves into `BP_XRPawn` mapped to `SK_MannequinsXR` VR skeleton.
    * Resolved Blender FBX armature naming (`Armature`) for seamless root bone merging with OpenXR standard.
    * Fixed right hand mirrored transform issues (baked negative scale transforms, recalculated normals outside, mirrored vertex groups to `_r`).
    * Verified dual-hand finger articulation, grip curling, and gestures in VR headset.

### 2026-11-30
* **Can Berk (Level Designer)**
  * Building B remade with Modular walls
* **Mehmet Timur Gayberi (Lead Dev):**
  * **Custom Astronaut Glove PBR Shading:**
    * Created master material `M_CustomAstronautGlove` in `Content/_Shared/CustomHands/`.
    * Wired BaseColor, Normal, and packed Occlusion/Roughness/Metallic (ORM) maps with linear color space (`sRGB = False`) on ORM.
    * Assigned materials to `Left_Hand` and `Right_Hand` Skeletal Meshes with high-fidelity surface rendering in VR.
  * **Modular VR Physical Push Button (`BP_ButtonBase`):**
    * Created interactive base blueprint `Content/_Shared/BP_ButtonBase.uasset` with `FrameMesh`, `ButtonMesh`, and `ButtonCollision` overlap box.
    * Implemented dual-hand identity detection (`HandRight` vs `HandLeft`) with `IsHandBusy` busy-check to ensure only free hands trigger presses.
    * Added physical push displacement on $X$-axis (`PressDepth = 2.5 cm`), mechanical click audio feedback (`PressSound`), and directional controller haptics via `Play Haptic Effect`.
    * Implemented spring-back return animation and event dispatcher `OnButtonPressed` / `OnButtonReleased`.
    * Added 0.3s debounce protection on overlap release to eliminate physics contact chatter and button spamming.

### 2026-12-02
* **Mehmet Timur Gayberi (Lead Dev):**
  * **Custom VR Astronaut Flashlight (`BP_Flashlight`):**
    * Cleaned and re-exported custom tactical flashlight mesh (`SM_Flashlight`, 1,511 tris, real-world `4x25x4` cm scale, Nanite disabled for VR performance).
    * Created PBR materials `M_Flashlight_Body` and `M_Flashlight_Glass` with linear ORM channel packing (`sRGB = False`) and dynamic `EmissiveStrength` scalar parameter for glowing front lens feedback.
    * Built `BP_Flashlight` actor with dynamic `SpotLight` (`FlashlightBeam`), `GlassMID` emissive toggle, click audio, directional haptics, and `0.25s` `Do Once` + `Delay` debounce cooldown.
    * Integrated `BP_Flashlight` as `FlashlightSlot` `ChildActorComponent` on `BP_XRPawn` (`MotionControllerRightGrip`): holding Right Grip on an empty hand summons the flashlight, `IA_Interact` (`Started`) toggles the beam ON/OFF, and releasing Grip automatically switches OFF and stows the flashlight.
    * Fixed dual-hand conflict in `IA_Grab_Right_Pressed` (`BP_GrabComponent → Is Held` check + `Try Grab` false fallback) so the right-hand flashlight summons reliably even while the left hand is carrying an Oxygen Tank.
    * Removed placeholder `Toy_FlashLight` Fab assets.

### 2026-12-03
* **Mehmet Timur Gayberi (Lead Dev):**
  * **3D First-Person Astronaut Helmet Frame (`SM_HelmetFrame`):**
    * Cleaned, scaled to real-world VR helmet dimensions (`~35 cm`), centered at eye-level origin, and exported custom first-person helmet frame (`base`, `around glass piece`, `top cylinder piece`) from artist's `.blend` file with Nanite and collision disabled.
    * Mounted `SM_HelmetFrame` under `HelmetRoot` in `BP_XRPawn` (`Location (0, 0, -5)`, `NoCollision`, `Cast Shadow = False`) inheriting damped `RInterp To` rotational inertia lag.
  * **Dynamic Stereo VR Comfort Tunneling Vignette (`M_VRComfortVignette` + `MPC_VRComfort`):**
    * Built per-eye stereo-accurate Post-Process vignette material (`Scene Color After Tonemapping`) using `CameraVector → TransformVector (World → View Space) → Mask (RG) → VectorLength` and `SmoothStep` so the circular comfort tunnel aligns symmetrically across asymmetric VR headset lenses (Quest/Index/Vive).
    * Added `MPC_VRComfort` (`VignetteRadius`, `VignetteSoftness`) driven smoothly via `FInterp To` (Speed `6.0`) in `BP_XRPawn` `Event Tick` linked to `IA_Move` (`bIsMoving`): smoothly tightens to `0.5` while walking and expands to `0.6` when standing still.
  * **Curved Sci-Fi Helmet Visor Glass (`SM_HelmetVisor`, `M_VisorGlass_Warp`, `MI_HelmetVisor`):**
    * Exported and mounted `SM_HelmetVisor` cleanly inside `HelmetRoot` (`Location (0, 0, -5)`, `NoCollision`, `Cast Shadow = False`).
    * Upgraded `M_VisorGlass_Warp` with `Two Sided` + `Surface ForwardShading` + `Index of Refraction` edge-only optical glass warp (`EdgeIOR`), frosted matte edge roughness, and live-tunable `MI_HelmetVisor` Material Instance.
    * Generated seamless 1024×1024 sci-fi honeycomb normal (`T_VisorHex_N`) and line mask (`T_VisorHex_Mask`) textures driven by a physically-locked Local-Space `HexMask` (`TransformPosition World → Local`, `Mask (G, B)`, `VectorLength V2`) for glowing beveled hex edges with a crystal-clear center.
  * **Curved Diegetic Visor HUD Base (`WBP_VisorHUD`):**
    * Built `WBP_VisorHUD` (`1024×512`) using `ChakraPetch-Bold_Font` with stacked Top-Center live compass (`Txt_Cardinal` + rounded `Txt_Heading`).
    * Mounted `VisorHUD` `Widget Component` inside `BP_XRPawn → HelmetRoot` using `Geometry Mode = Cylinder` (`Arc Angle = 65°`, `Blend Mode = Transparent`, `NoCollision`, `Cast Shadow = False`).
    * Implemented decoupled `InitHUD(BP_PlayerStatsComponent)` + `0.05s` timer `RefreshHUD` loop wired once in `BP_XRPawn` `Event BeginPlay`.

### 2026-12-04
* **Mehmet Timur Gayberi (Lead Dev):**
  * **Visor Shader UV-Free Projection, Oval Framing & Anti-Glare Fix (`M_VisorGlass_Warp`, `MI_HelmetVisor`):**
    * Switched honeycomb tiling from `TexCoord[0]` to Local-Space `Mask (G B)` projection so hexagonal micro-grid renders razor-sharp and distortion-free on `SM_HelmetVisor` without requiring Blender UV unwraps.
    * Added vertical eye-level centering offset `(0.0, 0.18)` and wide-oval aspect scaling `(0.75, 1.35)` to `HexMask` so the clear central viewing zone matches the wide astronaut visor opening symmetrically top-to-bottom.
    * Eliminated blinding close-range point-light glare and atmospheric haze on the visor center by zeroing center `Base Color`, `Specular` (`0.0 → EdgeSpecular`), `Metallic` (`0.0`), and `Opacity` (`0.0 → EdgeOpacity`) via `HexMask` and disabling `Apply Fogging`.
    * Added exponential corner falloff (`Power` with `HexFalloffPower`) and a zero-draw-call 3D holographic depth ghost layer (`BumpOffset` parallax behind glass + `MipBias` GPU out-of-focus blur + `HoloGhostOpacity`), tuned for subtle dark-room lunar lighting.

### 2026-12-14
* **Mehmet Timur Gayberi (Lead Dev):**
  * **Dynamic Diegetic Suit Status & Always-On-Top Visor HUD (`WBP_VisorHUD`, `MPC_VRComfort`, `M_VisorHUD_AlwaysOnTop`):**
    * Built pure `GetStatusColor(Percent)` helper (`> 70%` Sci-Fi Blue, `30–70%` Warning Orange, `< 30%` Critical Red) and overall suit status formula `Min((O2 + Stamina + Battery) / 3, O2)` with `CInterp To` smooth fading driving both the 3D honeycomb visor (`MPC_VRComfort → OverallTint`) and Compass text.
    * Calibrated `WBP_VisorHUD` & `VisorHUD` to `1024 × 768` VR aspect ratio with prototype sci-fi brackets, slanted bars, and circular compass; created `M_VisorHUD_AlwaysOnTop` (`Translucent`, `Disable Depth Test = True`, `Translucency Sort Priority = 10`) so HUD never clips behind walls.
    * Cleared debug prints in `BP_PlayerStatsComponent` and suppressed runtime screen warnings cleanly via `DISABLEALLSCREENMESSAGES`.
  * **Meta Quest-Style Dual Hand Pointers (`BP_XRPawn`, `M_PointerDot`, `M_PointerRay`):**
    * Replaced temporary red `WidgetInteraction` debug lines (`Show Debug = False`) with sleek Unlit dual-hand fading ray stubs (`PointerRayLeft/Right`) and floating reticle dots (`PointerDotLeft/Right`).
    * Built reusable `UpdateHandPointer` function in `BP_XRPawn` with `Line Trace By Channel` (`Ignore Self = True`, ignoring `BP_XRPawn`, `VisorHUD`, `Helmet`, `VisorCurve`, and `FlashlightRef`) at `125 cm` gameplay grab range (`500 cm` in Main Menu).
    * Added automatic hand-busy hiding (hides pointer when carrying items or holding Flashlight) and live hover feedback (scales dot up and shifts color to Sci-Fi Cyan on `BP_GrabbableItem`, `BP_ButtonBase`, `BPI_Interact`, and pressable UI widgets).
    * Polished `M_PointerRay` with dual-end `SmoothStep` fade-in/fade-out (`Opacity`) and a Soft White → Meta Quest Blue (`TipColor`) emissive gradient, plus smooth `FInterp To` hover ray extension (`0.20 → 0.55` scale with `X = FInterp * 50` base lock) in `UpdateHandPointer`.

### 2026-12-30
* **Mehmet Timur Gayberi (Lead Dev):**
  * **Centralized Player State Machine (`E_VRGameState`, `BP_XRPawn`, `BP_PlayerStatsComponent`):**
    * Created `E_VRGameState` (`MainMenu`, `Gameplay`, `Paused`, `GameEnd`) and `SetPlayerState(NewState)` on `BP_XRPawn` driving locomotion, pointer reach (`200 cm` ↔ `1000 cm`), `BP_PlayerStatsComponent.bIsPaused`, flashlight auto-stow + input guards (`IA_Grab_Right/Left_Pressed`, `IA_Interact`), and state-specific Helmet/Visor/VisorHUD visibility.
    * Fixed dual-hand UI clicking interference (`WidgetInteractionRight/Left` `Pointer Index = 0 / 1`, `Interaction Distance = 1000`) and wired `OnLevelLoadedFadeIn` on `BP_XRPawn → Event BeginPlay` so `bIsTransitioning` cleanly resets on every level load.
  * **In-Game Pause Menu, Circular Orbit Follow & CustomDepth Hand Cutout (`WBP_PauseMenu`, `BP_MenuBoard`, `M_MenuBoard_AlwaysOnTop`, `M_PointerDot`, `M_PointerRay`):**
    * Built `WBP_PauseMenu` (`Continue`, `Restart Mission`, `Settings` placeholder, `Main Menu`, `Exit Game`) wired to `BP_XRPawn → TogglePauseMenu` and `BP_VRGameInstance` with `Do Once` + widget disable guards.
    * Replaced legacy `VRTemplate` `BP_Menu` with Soft VR Pause (`IA_Menu_Toggle_Left/Right → Started` → `TogglePauseMenu`), spawning/reusing `BP_MenuBoard` at hallway-safe distance (`140–180 cm`, scaled) with zero-physics `Visibility`-only collision and `Set Actor Tick Enabled` sleep while hidden.
    * Upgraded `BP_MenuBoard` lazy-follow from straight-line `VInterp To` to constant-radius `RInterp To` circular orbiting so turning `180°` never cuts across the player's face.
    * Created `M_MenuBoard_AlwaysOnTop` (`Transparent`, `Disable Depth Test = True`, `Translucency Sort Priority = 20`) with a `SceneTexture:CustomDepth` vs `PixelDepth` hand cutout (`Render CustomDepth Pass = True` on `Left_Hand`/`Right_Hand`) and layered `M_PointerDot`/`M_PointerRay` at `Sort Priority = 30` so walls stay behind the menu while 3D astronaut gloves and laser pointers stay cleanly in front.

### 2026-12-18
* **Mehmet Timur Gayberi (Lead Dev):**
  * **Editor-Exposed VR Tuning Parameters (`BP_XRPawn`):**
    * Exposed `VR | Pointer & Grab` (`GrabReachDistance`, `MenuPointerDistance = 800`, `RayLengthIdleCm`, `RayLengthHoverCm` with `BeginPlay` `WidgetInteraction` distance sync) and `VR | Stair & Slope Climbing` (`StepLookAheadCm`, `MaxStepUpHeightCm`, `MaxStepDownHeightCm`, `MinStepThresholdCm`, `StepSmoothSpeed`) as Instance Editable defaults.
  * **Shared Lazy-Follow Floating UI Frame — Phase 2 (`BP_MenuBoard`, `L_MainMenu`):**
    * Implemented reusable `SetMenuWidget` (`Create Widget` + `Set Widget`), pure `GetTargetMenuTransform`, `SnapInFrontOfPlayer`, and `Event Tick` horizontal yaw-only lazy-follow with `35°` dead-zone hysteresis, cancelable `FollowDelay` gaze timer (`OutOfViewTimer`), smooth `VInterp To`/`RInterp To` gliding, and calibrated `600 cm` follow distance.

### 2026-12-17
* **Mehmet Timur Gayberi (Lead Dev):**
  * **Pointer-Targeted Magnetic Grab (`BP_XRPawn`):**
    * Upgraded `UpdateHandPointer` to output `HoveredGrabbable` (filtering out already-held items via `BP_GrabComponent → Is Held`), cached each frame on `Event Tick` (`HoveredGrabbableRight` / `HoveredGrabbableLeft`).
    * Replaced legacy wide Sphere Traces in `IA_Grab_Right_Pressed` and `IA_Grab_Left_Pressed` with `? Is Valid` checks on `HoveredGrabbableRight` / `HoveredGrabbableLeft`, ensuring players always magnetically pull the exact item targeted by their Cyan pointer dot (and cleanly falling back to equipping the Flashlight when Right Grip is pressed in empty air).
  * **Central Game Manager — Phase 1 (`BP_VRGameInstance`):**
    * Added `bIsTransitioning` debounce guard on `TransitionToLevel` / `OnLevelLoadedFadeIn` alongside `StartGame`, `RestartCurrentLevel`, `GoToMainMenu`, and `QuitGameVR` lifecycle events for Main Menu and upcoming Pause Menu integration.









