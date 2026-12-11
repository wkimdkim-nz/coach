# Coach

An app that watches a video of a beginner playing tennis and gives them constructive feedback on their technique, with visuals.

## Language

**Player**:
The beginner whose technique is being analyzed, who is also the person reading the feedback.
_Avoid_: User, athlete, student

**Clip**:
A video the Player uploads for analysis, containing several Strokes of one Stroke Type.
_Avoid_: Recording, footage, upload

**Stroke**:
One swing-and-hit within a Clip, with its own Contact Frame and Contact Point.
_Avoid_: Shot, swing, rep

**Stroke Type**:
The kind of Stroke: forehand or backhand. A Clip has exactly one Stroke Type, and each Stroke Type has its own Ideal Contact Zone.
_Avoid_: Stroke (when meaning the kind), shot type

**Contact Frame**:
The frame in a Stroke where the racket meets the ball.
_Avoid_: Impact frame, hit moment

**Contact Point**:
Where contact happened in space, relative to the Player's body (for example, in front of the lead hip at waist height).
_Avoid_: Point of contact, impact point, projection

**Ideal Contact Zone**:
The region relative to the Player's body where contact should happen for a given Stroke Type, shown next to the Contact Point for comparison.
_Avoid_: Sweet spot (that means a spot on the racket face), target zone

**Feedback**:
Constructive, beginner-level guidance about the Player's technique, derived from a Clip.
_Avoid_: Analysis, report, critique
