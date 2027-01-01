# NmRsProbe
Somewhat of what I know about how GTA V drives Euphoria whatever NaturalMotion ART

This is my own mapping of Euphoria for the Legacy version

  ![Euphoria Map](Maps/E.png)
  
All addresses are for the Legacy build with image base `0x140000000` and where it says probably that means it's my interpretation and where it says untested that means I read it in the code but haven't seen it in game

## Which body part is which?
Mask bit N is body part N and the names come from the rig file order

| Part | Name |
|---|---|
| 0 | Pelvis |
| 1 to 3 | Left leg from thigh to foot |
| 4 to 6 | Right leg from thigh to foot |
| 7 to 10 | Spine0 to Spine3 |
| 11 to 14 | Left arm from clavicle to hand |
| 15 to 18 | Right arm from clavicle to hand |
| 19 | Neck |
| 20 | Head |

## Messages
The send function is `1415cc980` which takes a target and a name and some params and the name gets hashed with multiplier `0x1003f` which is `h = h * 0x1003f + c` in exact case where the target is the pointer stored at `ped+0x1430` and `140c29e98` flushes the queued message list in which each entry is 16 bytes

Common parameters are `start` and `priority` and `mask` and `blend` then there is `incomingTransforms` which controls the pose drive mode at `+0x25B8` where using `start=true` sets it to 2 and stopping it while active sets it to 4 through handler `141611f78` which doesn't change `m_applyMask`

## How shots are handled?
`140c35810` adds the Base set and then takes the first path that matches

| Condition | Path |
|---|---|
| In water | `140c2306c` |
| Moving fast | `140c229a0` |
| Weapon data `+0x20` is 2 | `140c20bf4` |
| Leg cuffed | `140c1fee0` |
| Shot object `+0x104` is 2 | `140c22ccc` |
| Anything else | `140c20e60` as the main handler |

Arm hits over a threshold get their push capped and some of the excess goes to the clavicle whereas leg hits add an extra impulse on part 7 if the torso is fairly upright which is `0.375` times the vector at `param_1+0x170` and the upright part is probably right

Arm looking makes the ped glance at the wound for a bit after an arm hit and falls like `FallToKnees` or `StaggerFall` can start straight from a hit or when last stand ends while ragdoll gunfire lets the update fire the ped's weapon and send `fireWeapon` and gun pointing only repeats between hits if bit `0x08` of shot `+0x1dc` is set which I haven't found anything that sets it

## How bullets work?
All of this is untested :)

`applyBulletImpulse` goes to `1415d5c30` which picks one of the 17 bullet objects round robin with the counter at `character+0x1EC0` and it doesn't check if the slot is free thus an 18th bullet overwrites the oldest and `extraShare` from 0 to 1 moves that share to a spine part whereas below 0 adds it on top

`configureBullets` is handled by `1415e9930` which rewrites every field thus a param you leave out goes back to default and the two settings blocks are globals so all characters share them

Repeated hits can get weaker where the multiplier at `character+0x1ED0` drops by `impulseReductionPerShot` down to `impulseMinLeakage` which is 0.2 by default and the character reset puts it back to 1.0 and in my log the game sends a small `configureBullets` before every `shotNewBullet` which leaves the reduction out thus resets it to 0

## staggerFall
This is ID 6 with its update at `141635880` and params at `14166fa44` and it's untested

With `start=true` anything left out goes back to default and arms and spine begin at the `...Start` values then ramp to the main ones and once past `stepsTillStartEnd` steps `perStepReduction1` comes off the leg stiffness for each further step so the legs give out

## Grabbing vehicle doors
`1408bd400` writes the hashes of `GrabVehicleDoor` and `GrabVehicleDoorOnBalanceFailed` to the `CGrabHelper` at `+0x80` and `+0x84` and if the pool `0x1116F36B` is full there is no helper thus no grab data gets written which is untested

## Parameter sets
These live in `physicstasks.ymt` and there are at least 39 sets starting at `142646f98` where disabled or empty sets get skipped and the rest apply in ascending priority

Each set is 40 bytes and is laid out like this

| Offset | Field |
|---|---|
| `+0x08` | Hash of the lowercased `<Id>` |
| `+0x0C` | Priority |
| `+0x10` | Enabled |
| `+0x18` | Messages |
| `+0x20` | Count |

## Which set wins?
Each behaviour gets one message and the params of every set that applies are appended into it in ascending priority thus a name can show up twice and in `configureBullets` and `configureBalance` the last copy wins which the other handlers I haven't checked

In my log a head hit used `Base` and `AutomaticHeadShot` and one ped also got `FatallyInjured` and in the YMT I had then `Base` overrides the `maxBalanceTime` of `AutomaticHeadShot` which is balancer `+0xe14` while `maxSteps` is `+0x2e4`

## Behaviours
Behaviours are called CBUs and each character has 32 of them where the ID is also the default priority and to get an ID you add the row number to the column start

| Row | From 0 | From 8 | From 16 | From 24 |
|---|---|---|---|---|
| 0 | buoyancy | armsWindmill | yanked | animPose |
| 1 | dynamicBalancer | armsWindmillAdaptive | bodyRollUp | onFire |
| 2 | bodyBalance | balancerCollisionsReaction | upperBodyFlinch | bodyWrithe |
| 3 | braceForImpact | spineTwist | fallOverWall | pointGun |
| 4 | bodyFoetal | catchFall | highFall | headLook |
| 5 | shot | injuredOnGround | rollDownStairs | pointArm |
| 6 | staggerFall | carried | pedalLegs | electrocute |
| 7 | teeter | dangle | grab | smartFall |

A message with `priority` can override the default and `smartFall` also does it in `1415fed08` where `bodyFoetal` starts at 10 and `bodyWrithe` at 11 which the log agrees with

The scheduler at `14165ad50` calls the wrapper at `14165ac94` which runs each active behaviour and balancer works in three stages which are foot placement and pelvis control and the balance solve then `spineTwist` gets started by `pointGun` which setting `useSpineTwist=false` stops and `catchFall` runs the leg step code at `141659af4`

Start and stop are `1415d3948` and `1415f3c94` where stop goes through `1415f3ddc` and these manage activation whereas deactivation uses vtable `+0x18`

## Limbs
The body has two arms and two legs and a spine on which behaviours queue inputs where higher priority gets processed first and each channel fills until its blend weights reach 1 thus a blend of 0.3 leaves 0.7 for the next input

The combine functions are `14165b088` for arms and `14165b240` for legs and `14165b404` for the spine where the blending is untested and the combine caller which is seen in game is `14165ad10` through `141640684` and `141657158` which runs at the start of the next sub step thus inputs queued by a CBU update get combined one sub step later

Record types 1 to 3 map these into joint fields which cover target angles and muscle stiffness and strength and stiffness2 where damping is `2 x ratio x stiffness` and there's also what's probably a gravity flag

The other record types get converted first and are untested where type 0 is IK and type 4 sets stiffness only and type 5 holds the current pose softly then the IK itself is a two bone solver at `1416185a0` which arms and legs and the balancer use

## Engine and physics
Everything here is untested :) sorry

The engine at `142e99b10` has 32 slot tables and a limit of 10 active characters and the scratch allocator at `+0x2C8` is shared across characters and resets in `141657158` while velocity scale is at `+0x2E0` and the speed caps are 3 at `+0x2E4` and 6 at `+0x2E8` and the contact filter is at `+0x321`

The character is `0x2870` where `m_applyMask` is confirmed at `+0x25BC` which resets to `0xFFFFFFFF` and drives the supplied pose parts in `1415d93b0` and the drive pose buffers are at `+0x2708` / `+0x2710` and `+0x2720` / `+0x2728` and there are 17 bullet impulse objects at `+0x760` then `141672188` advances the pose drive mode at `+0x25B8` which turns 2 into 3 and turns 4 or 1 into 0 and leaves 0 and 3 alone

## Rig and collider
Same as above this is untested unless it says otherwise

The body type vtable `141ba8680` is shared per rig where Fred and Wilma are confirmed in game and the collider is at `character+0x2580` then `+0x60` which has 21 links and 20 NM joints of which the 16 3 axis joints are matched in game and the other 4 are 1 axis while joint types use vtables `141ba8540` / `141ba8590` / `141ba85e0` / `141ba8630`

The GTA V XML rig for `Fred` shows 20 joints and 21 body parts and has motor flags and caps for each joint of which some differ from the older `.art` and `.xrt` files

## Shot internals
All of this is untested :)
Exaggeration does nothing if `exagDuration` and `exagSmooth2Zero` are both 0 and controlled pain starts after the exaggeration phases which melee skips

Weakness ramp switches the balancer off when it ends unless `useExtendedCatchFall` is on and in game the flag made the ped feel less heavy but the logs didn't show it balancing any longer though
