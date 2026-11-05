

# Artanim Playground Animations

This package contains animations of two characters: an adult man and a young girl. They have been used to train physics-based characters with high quality motion captured data.

The animations come from [Artanim](https://artanim.ch). Project page: [PRESENCE](https://artanim.ch/project/presence/).

The package includes different kinds of movements:

- **Walk Cycles** with different styles (happy, sad, etc)
- **Pick Objects** and take them from one point to another. It includes both boxes with two hands and glasses hold with one hand
- **Stairs and ramps** with characters going up and down on stairs, as well as ramps, and sometimes jumping
- **Stand up** and **chair** includes both animations where the characters stand up from the floor, and where they sit on a chair and stand back up
- **Cartwheel** includes two animations of performing a cartwheel. It is only available for the young girl


<img src="Documentation~/artanim_logo.png" alt="Artanim logo">




## List of animations


The tables below mirror the spreadsheet [ListOfAnimations.xlsx](./ListOfAnimations.xlsx), one table per sheet. In the Character column, MM is the adult man and LL is the young girl.

### WalkCycles

| Seq # | fbx name | Take name | Character | Instructions Given |
|---|---|---|---|---|
| 1 | _WalkCycleNeutral_LL.fbx | WalkA | LL | Walk Neutrally, following motion matching capture card A |
| 2 | _WalkCycleNeutral_MM.fbx | WalkA | MM | Walk Neutrally, following motion matching capture card A |
| 3 | _WalkCycleAngry_LL.fbx | WalkAngry | LL | Walk angry, agressively |
| 4 | _WalkCycleAngry_MM.fbx | WalkAngry | MM | Walk angry, agressively |
| 5 | _WalkCycleRelaxed_LL.fbx | WalkRelaxed | LL | Walk very relaxed, almost falling asleep |
| 6 | _WalkCycleRelaxed_MM.fbx | WalkRelaxed | MM | Walk very relaxed, almost falling asleep |
| 7 | _WalkCycleSad_LL.fbx | WalkSad | LL | Walk sad |
| 8 | _WalkCycleSad_MM.fbx |  | MM |  |
| 9 | _WalkCycleHappy_LL.fbx | WalkHappy | LL | Walk happy, playful, showing joy, almost dancing |
| 10 | _WalkCycleHappy_MM.fbx | WalkHappy | MM | Walk happy, playful, showing joy, almost dancing |
| 11 | _WalkCycleDrag_LL | WalkDrag | LL | Walk draging the feet, not wanting to go there |
| 12 | _WalkCycleDrag_MM.fbx | WalkDrag | MM | Walk draging the feet, not wanting to go there |
| 13 | _WalkCycleFashion_LL.fbx | WalkFashion | LL | Walk like a female model, foot in front of each other, moving hips, with lots of hand movements |
| 14 | _WalkCycleFashion_MM.fbx | WalkFashion | MM | Walk like a female model, foot in front of each other, moving hips, with lots of hand movements |
| 15 | _WalkCycleWounded_LL.fbx | WalkWounded | LL | Walk with left foot wounded |
| 16 | _WalkCycleWounded_MM.fbx | WalkWounded | MM | Walk with left foot wounded |
| 17 | _T-Pose_LL.fbx | Tpose | LL | Tpose with skinned character |
| 18 | _T-Pose_MM.fbx | Tpose | MM | Tpose with skinned character |

### HitWall

| fbx name | Take name | Character | Instructions Given | Notes |
|---|---|---|---|---|
| Stepback | StepBack | LL | Too near from someone else, step backwards (socially awkward) | start 200 frames before impact |
| Stepback001 | StepBack | LL | Too near from someone else, step backwards (socially awkward) | start 200 frames before impact |
| Walljog | WallJog | LL | Hit a wall while jogging and recover | start 200 frames before impact |
| Wallslow | WallSlow | LL | Hit a wall while slow walking and recover | start 200 frames before impact |
| Wallslow001 | WallSlow | LL | Hit a wall while slow walking and recover | start 200 frames before impact |
| Wallslow002 | WallSlow | LL | Hit a wall while slow walking and recover | start 200 frames before impact |
| Wallslow003 | WallSlow | LL | Hit a wall while slow walking and recover | start 200 frames before impact |
| Wallwalk | WallWalk | LL | Hit a wall while walking and recover | start 200 frames before impact |
| Stepback | StepBack | MM | Too near from someone else, step backwards (socially awkward) | start 200 frames before impact |
| Stepback001 | StepBack | MM | Too near from someone else, step backwards (socially awkward) | start 200 frames before impact |
| Stepback002 | StepBack | MM | Too near from someone else, step backwards (socially awkward) | start 200 frames before impact |
| Stepback003 | StepBack | MM | Too near from someone else, step backwards (socially awkward) | start 200 frames before impact |
| Stepback004 | StepBack | MM | Too near from someone else, step backwards (socially awkward) | start 200 frames before impact |
| Walljog | WallJog | MM | Hit a wall while jogging and recover | start 200 frames before impact |
| Walljog001 | WallJog | MM | Hit a wall while jogging and recover | start 200 frames before impact |
| Wallslow | WallSlow | MM | Hit a wall while slow walking and recover | start 200 frames before impact |
| Wallslow001 | WallSlow | MM | Hit a wall while slow walking and recover | start 200 frames before impact |
| Wallwalk | WallWalk | MM | Hit a wall while walking and recover | start 200 frames before impact |
| Wallwalk001 | WallWalk | MM | Hit a wall while walking and recover | start 200 frames before impact |

### Pick object

| fbx name | Take name | Character | Instructions Given | Notes |
|---|---|---|---|---|
| _PickLeft_Cycle_MM | PickLeft | MM | Pick small object like a glass on table A, leave on table B (left hand) | Fingers not corrected on object |
| _PickLeft_Cycle_MMGLASS | PickLeft | Cylindre |  |  |
| _PickRight_Cycle_MM | PickRight | MM | Pick small object like a glass on table A, leave on table B (right hand) | Fingers not corrected on object |
| _PickRight_Cycle_MMGLASS | PickRight | Cylindre |  |  |
| _PickBox_Cycle_MM | PickBox | MM | Pick larger object on the floor with 2 hands (a box), leave on another position | Fingers not corrected on object |
| _PickBox_Cycle_MMBOX | PickBox | Cube |  |  |
| _PickBoxActing_Cycle_MM | PickBox | MM | Pick larger object on the floor with 2 hands (a box), leave on another position. Act like the box is heavy | Fingers not corrected on object |
| _PickBoxActing_Cycle_MMBOX | PickBox | Cube |  |  |
| _PickBoxHeavy_Cycle_MM | PickBox | MM | Pick larger object on the floor with 2 hands (a box), leave on another position. Box is a bit heavy | Fingers not corrected on object |
| _PickBoxHeavy_Cycle_MMBOX | PickBox | Cube |  |  |
| _PickLeft_Cycle_LL | PickLeft001 | LL | Pick small object like a glass on table A, leave on table B (left hand) | Fingers not corrected on object |
| _PickLeft_Cycle_LLGLASS | PickLeft001 | Cylindre |  |  |
| _PickRight_Cycle_LL | PickRight | LL | Pick small object like a glass on table A, leave on table B (right hand) | Fingers not corrected on object |
| _PickRight_Cycle_LLGLASS | PickRight | Cylindre |  |  |
| _PickBox_Cycle_LL | PickBox | LL | Pick larger object on the floor with 2 hands (a box), leave on another position | Fingers not corrected on object |
| _PickBox_Cycle_LLBOX | PickBox | Cube |  |  |

### Stairs and ramps

| fbx name | Take name | Character | Description | Notes |
|---|---|---|---|---|
| _Ramp_Cycle_MM | RampWalk | MM | Walk up a ramp (cycle) |  |
| _RampWalk_Start_MM | RampWalk | MM | Start walking and get on a ramp |  |
| _RampWalk_Stop_MM | RampWalk | MM | Go up the ramp, jump down and walk |  |
| _RampWalkJump_Cycle_MM | RampWalk | MM | Walk, go up a ramp walking, jump down and walk | Whole movement from _RampWalk_Start/Cycle/Stop |
| _StairsWalk_Up_Cycle_MM | StairsWalk | MM | Walk upstairs (cycle) |  |
| _StairsWalk_Down_Cycle_MM | StairsWalk | MM | Walk downstairs (cycle) |  |
| _StairsWalk_Start_MM | StairsWalk | MM | Start walking and get on stairs |  |
| _StairsWalk_Middle_MM | StairsWalk | MM | Walk upstairs, stop, turn around, and go down |  |
| _StairsWalk_Stop_MM | StairsWalk | MM | Walk downstairs, walk and stop |  |
| _StairsJumpDown_cycle_MM | StairsDown | MM | Start walking, go upstairs, jump down, walk and stop | Jumps on the side. Start and stop positions are the same but not facing the same axis |
| _RampWalk_Start_LL | RampWalk001 | LL | Walk and get on a ramp |  |
| _RampWalk_UP_cycle_LL | RampWalk001 | LL | Walk up a ramp (cycle) |  |
| _RampWalk_Middle_LL | RampWalk001 | LL | Walk on top of ramp, turn around, go down the ramp |  |
| _RampWalk_DOWN_cycle_LL | RampWalk001 | LL | Walk down a ramp (cycle) |  |
| _RampWalk_Stop_LL | RampWalk001 | LL | Walk down a ramp, walk |  |
| _RampWalkJump_cycle_LL | RampWalkJump | LL | Walk, go up a ramp walking, jump down and walk |  |
| _StairsWalk_Start_cycle_LL | StairsWalk | LL | Walk and get on stairs |  |
| _StairsWalk_UP_cycle_LL | StairsWalk | LL | Walk upstairs (cycle) |  |
| _StairsWalk_Middle_LL | StairsWalk | LL | Walk upstairs, stop, turn around, and go down |  |
| _StairsWalk_DOWN_cycle_LL | StairsWalk | LL | Walk downstairs (cycle) |  |
| _StairsWalk_Stop_LL | StairsWalk | LL | Walk downstairs, walk |  |
| _StairsJumpDown_cycle_LL | StairsDown | LL | Start walking, go upstairs, jump down and stop | Jumps on the side, stops immediately after jumping. Start and stop positions are the same but not facing the same axis |

### Stand up and chair

| fbx name | Take name | Character | Instructions Given | Notes |
|---|---|---|---|---|
| _Standback_MM | StandBack | MM | Stand up from a backwards fall | Contacts with the floor not corrected |
| _StandbackFast_MM | StandBack | MM | Stand up from a backwards fall | Contacts with the floor not corrected |
| _StandFront_MM | StandFront | MM | Stand up from a forward fall | Contacts with the floor not corrected |
| _StandFrontFast_MM | StandFront | MM | Stand up from a forward fall | Contacts with the floor not corrected |
| _StandLeft_MM | StandLeft | MM | Stand up from a left side fall | Contacts with the floor not corrected |
| _StandLeftFast_MM | StandLeft | MM | Stand up from a left side fall | Contacts with the floor not corrected |
| _StandRight_MM | StandRight | MM | Stand up from a right side fall | Contacts with the floor not corrected |
| _StandRight001_MM | StandRight | MM | Stand up from a right side fall | Contacts with the floor not corrected |
| _StandRightFast_MM | StandRight | MM | Stand up from a right side fall | Contacts with the floor not corrected |
| _StandBack_LL | StandBack | LL | Stand up from a backwards fall | Contacts with the floor not corrected |
| _StandFront_LL | StandFront | LL | Stand up from a forward fall | Contacts with the floor not corrected |
| _StandFrontFast_LL | StandFront | LL | Stand up from a forward fall | Contacts with the floor not corrected |
| _StandLeft_LL | StandLeft | LL | Stand up from a left side fall | Contacts with the floor not corrected |
| _StandLeftFast_LL | StandLeft | LL | Stand up from a left side fall | Contacts with the floor not corrected |
| _StandRight_LL | StandRight | LL | Stand up from a right side fall | Contacts with the floor not corrected |
| _StandRightFast_LL | StandRight | LL | Stand up from a right side fall | Contacts with the floor not corrected |
| _StandIdle-Chair_MM | StandIdle | MM | Stand up from a chair and idle |  |
| _StandIdleMove-Chair_MM | StandIdle | MM | Stand up from a chair and idle, with contacts and more movements | Hands repositionned on legs but finger contacts not corrected |
| _StandIdle-Chair_LL | StandIdle | LL | Stand up from a chair and idle |  |
| _StandIdleMove-Chair_LL | StandIdle | LL | Stand up from a chair and idle, with contacts and more movements | Hands repositionned on legs but finger contacts not corrected |
| _ChairBack | ChairBack | LL | Approach a chair from the back and sit |  |
| _ChairFront | ChairFront | LL | Approach a chair from the front and sit |  |
| _ChairFront001 | ChairFront | LL | Approach a chair from the front and sit |  |
| _ChairLeft | ChairLeft | LL | Approach a chair from the left and sit |  |
| _ChairLeft001 | ChairLeft | LL | Approach a chair from the left and sit |  |
| _ChairRight | ChairRight | LL | Approach a chair from the right and sit |  |
| _ChairBack | ChairBack | MM | Approach a chair from the back and sit |  |
| _ChairBack001 | ChairBack | MM | Approach a chair from the back and sit |  |
| _ChairFront | ChairFront | MM | Approach a chair from the front and sit |  |
| _ChairFront001 | ChairFront | MM | Approach a chair from the front and sit |  |
| _ChairLeft | ChairLeft | MM | Approach a chair from the left and sit |  |
| _ChairLeft001 | ChairLeft | MM | Approach a chair from the left and sit |  |
| _ChairRight | ChairRight | MM | Approach a chair from the right and sit |  |
| _ChairRight | ChairRight | MM | Approach a chair from the right and sit |  |

### Cartwheel

| fbx name | Take name | Character | Instructions Given | Notes |
|---|---|---|---|---|
| _CartWheel_Left_Cycle_LL | Cartwheel | LL |  |  |
| _CartWheel_Right_Cycle_LL | Cartwheel | LL |  |  |

## Related code

The training code that uses these animations lives in the [Artanim Playground](https://github.com/artanim-foundation/artanim-playground) repository.



## Funding



This work was funded by the European Union's Horizon Europe programme under grant agreement No 101135025 ([PRESENCE](https://artanim.ch/project/presence/)) and by the Swiss State Secretariat for Education, Research and Innovation (SERI, ref. 1131-52104), and by the Swiss National Science Foundation (SNSF) through the [ABC-Space project](https://artanim.ch/project/abc-space/)  (grant 10000279).  Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European
Union or the granting authority. Neither the European Union nor the granting authority can be held responsible for them.

<img src="Documentation~/logos_white.png" alt="funding logos">




## License

Copyright (c) 2025-2026 Artanim Foundation.

The whole package (animations, models, prefabs and the `CopyHandsPose.cs` script) is released under the [Creative Commons Attribution-NonCommercial 4.0 International license (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). You can use it freely for research and other non-commercial purposes. See [LICENSE.md](./LICENSE.md) for the full text.
