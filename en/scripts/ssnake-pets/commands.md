# ssnake_pets — Commands

## Player commands

| Command | Description |
|---------|-------------|
| `/pets` | Opens management menu (summon, store, view pets) |
| `/petaction` | Quick actions on active pet |

## Target on pet (ALT)

| Action | Description |
|--------|-------------|
| Follow | Pet follows owner |
| Stay | Pet stays in place |
| Free | Pet explores within 6m radius |
| Play | Throw the ball (WEAPON_BALL) |
| Feed | Give food from inventory |
| Poop | Order to use bathroom (must be trained) |

## Target on vehicle

If pet is inside the car:

- **Make exit** — pet exits with safe animation

## Admin commands

| Command | Description |
|---------|-------------|
| `/petsperdidos` | Lists lost pets on server |
| `/testball x y z` | Calibrate ball mouth offset (add-ons) |
| `/testped` | Ped spawn test |
| `/pethealth` | Pet health debug |

### /petsperdidos — admin options

- **Teleport** to lost pet coordinates
- **Return to owner** — forced rescue

## Trainable tricks

All tricks start locked if `Config.RequiresTraining = true`:

- Follow, Stay, Free, Poop
- Learning progress bar in panel
- Fatigue reduces gain after repeated training

## Custom photo

Command `/fotopet` (if configured) — lets owner set pet photo shown in panel.
