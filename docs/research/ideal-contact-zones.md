# Ideal Contact Zones per Stroke Type

Research for issue #12: where the **Ideal Contact Zones** come from, and how to express them relative to the **Player's** body in a side-on 2D view.

Status: research note, December 2026. The numbers here are a starting point. They must be tuned on real **Clips** before a **Player** sees them.

## TL;DR

- Elite and college data give **forward** positions for both backhands. A one-handed backhand meets the ball about **0.59 m** in front of the hip midpoint. A two-handed backhand meets it about **0.40 m** in front (Reid & Elliott 2002). I found no matching peer-reviewed forward distance for the forehand.
- The best-sourced **height** data is for the forehand. With an eastern grip, contact is about **4 cm below hip height**. With semi-western or western grips, it is **6 cm or more above** hip height (Elliott et al. 1989, cited in Reid, Elliott & Crespo 2013).
- Beginners vary much more than the elite samples. In one small study, amateur forehands landed on average **9 cm behind** the front toe, with a 23 cm SD and a range from 53 cm behind to 20 cm in front (Caprioli et al. 2024).
- Recommended starting zones are in units of **T** (torso length). The forward axis is measured from the lead hip. Height is measured from the hip midpoint at the **Contact Frame**. The Contact Point is approximated by the wrist.

| Stroke Type | Forward from lead hip (T) | Height vs hip midpoint (T) | Basis |
|---|---|---|---|
| Forehand | **+0.3 to +1.0** (centre +0.6) | **-0.3 to +0.6** (centre +0.1) | Height is sourced. Forward is **derived** (no direct source). |
| One-handed backhand | **+0.6 to +1.3** (centre +0.95) | **-0.3 to +0.6** (centre +0.1) | Forward centre is **converted** from Reid & Elliott 2002. Height is **derived**. |
| Two-handed backhand | **+0.25 to +0.9** (centre +0.6) | **-0.3 to +0.6** (centre +0.1) | Forward centre is **converted** from Reid & Elliott 2002. Height is **derived**. |

All three zones are mirrored for left-handed Players.

## Coordinate frame

These definitions are decided context, not research:

- **Forward axis (x)**: the horizontal image axis, with the positive direction pointing the way the ball is hit (towards the net). The origin is the **lead hip** keypoint, which is the hip nearer the net. For a right-hander that is the left hip on a forehand and the right hip on a backhand. For a left-hander it is the reverse.
- **Height axis (y)**: vertical, with positive meaning up. The origin is the **hip midpoint** at the Contact Frame.
- **Unit T**: torso length, measured as the distance from the shoulder midpoint to the hip midpoint. Take a median over the Clip, not the value at a single frame, because the trunk leans and twists during a Stroke.
- **Contact Point**: the wrist keypoint of the hitting arm at the Contact Frame. For the two-handed backhand, use the wrist of the top hand (the non-dominant hand). The next section explains the error this introduces.

Two derived landmarks make these units easier to read. Both come from my own derivation and use standard anthropometric ratios, recalled as Drillis & Contini via Winter, *Biomechanics and Motor Control of Human Movement* (**not re-verified for this note**). Those ratios put shoulder height at about 0.818 H, greater-trochanter (hip) height at about 0.530 H and knee height at about 0.285 H, where H is stature. That makes **T ≈ 0.29 H**, which is about 0.50 m for a 1.73 m adult.

- **Shoulder**: about +1.0 T above the hip midpoint.
- **Waist / belt line**: about +0.2 to +0.3 T.
- **Knee**: about -0.85 T when standing, and less when the knees are bent.

## What the sources say

### Forehand

- **Height depends on grip.** On hard courts, eastern-grip players typically make contact about **4 cm below hip height**. Semi-western and western grips "naturally adopt higher impact locations", at **6 cm or more above the hip**. Source: Elliott et al. (1989), as summarised in [Reid, Elliott & Crespo 2013, *Mechanics and Learning Practices Associated with the Tennis Forehand: A Review*, JSSM 12:225-231](https://www.jssm.org/jssm-12-225.xml-Fulltext). The same review cites Crespo & Reid (2009, ITF) for the point that impact height is set by grip, court position and tactical intent. It gives no forward distance.
- **Grip changes the forward position, but sources disagree on the direction.** USTA's *Stroke Fundamentals* material says an eastern grip has a hitting zone slightly further in front than continental or western. It also says western makes the zone "higher and closer to the body". (The original USTA page now returns 404. This summary comes from the search index, so treat it as medium trust.) Reid et al. (2013) note instead that eastern and semi-western grips allow an earlier contact *when* more trunk and shoulder rotation occurs. Both sources agree on one point: grip moves contact by a few centimetres, and the difference is small compared with how much beginners vary.
- **Beginner guidance from federations is qualitative.** The [LTA beginner forehand guide](https://www.lta.org.uk/play/tennis-tips-and-techniques/how-to-play-a-tennis-forehand/) says to play the ball "roughly between knee and waist height" and to keep it "in front of your body". It says not to worry about grip, beyond a shake-hands hold. The USTA's beginner material says only that the ball should be "a little bit in front".
- **No forward distance found.** I found no peer-reviewed forward distance for the forehand relative to the hip or the foot. Elliott, Marsh & Overheu (1989) are cited as describing "impact locations" for the multi-segment forehand, but I could not get the full text.
- **Amateurs are late and inconsistent.** Three amateur players hit 60 forehands. Their contact was on average **-9.4 cm** relative to the front (non-dominant) foot's first toe, meaning behind it. The SD was **±23 cm** and the range ran from **-53 to +20 cm**. Lateral distance was 88.5 ± 18 cm. Source: [Caprioli et al. 2024, *Impact Distance Detection in Tennis Forehand by an Inertial System*, icSPORTS 2024, pp. 277-282](https://scitepress.org/publishedPapers/2024/130731/pdf/index.html). The sample is very small, but it is the only beginner-level quantitative data I found.

### One- and two-handed backhands

- **Forward distance is measured directly.** Reid & Elliott (2002) studied 18 male college players (6 one-handed, 12 two-handed) at 200 Hz. They found the ball was struck **0.59 m** in front for the one-handed backhand and **0.40 m** for the two-handed. The lateral distance from the body was similar: **0.75 m** and **0.70 m**. Source: abstract of Reid & Elliott (2002), *The one- and two-handed backhands in tennis*, Sports Biomechanics 1(1):47-68 ([SPONET record](https://www.sponet.de/sponet/Record/4006301?lng=en)).
- **The reference point matters.** [Genevois, Reid, Rogowski & Crespo 2015, *Performance Factors Related to the Different Tennis Backhand Groundstrokes: A Review*, JSSM 14:194-202](https://jssm.org/jssm-14-194.xml-Fulltext) states that the distance is measured "relative to the mid-point of players' hips". The review also warns that the hip midpoint sits differently in the two strokes, so the gap "may be less pronounced if referenced differently". This matters for Coach because the frame here uses the lead hip, not the hip midpoint.
- **Cross-court contact is further forward than down-the-line** (Reid & Elliott 2002, via Genevois et al. 2015).
- **Spin moves the one-handed backhand.** Topspin contact is further forward than slice. [Elliott & Christmass, *The backspin backhand drive in tennis to balls of varying height* (ISBS proceedings)](https://ojs.ub.uni-konstanz.de/cpa/article/view/1737/1636) measured 13 high-performance players. Backspin one-handed backhands met the ball about **12 cm forward of the front ankle**, for balls ranging from 6 cm below to 41 cm above standing hip height. The authors compared this with a topspin down-the-line backhand at **20 cm** (Elliott et al. 1989) and a flat backhand at **30 cm** (Holcomb 1963). They also note that coaching texts traditionally advise contact "in front of the leading foot" (Elliott & Kilderry 1983).
- **Grip effects.** Eastern or western grips are advocated for topspin backhands hit in front of the front foot. Continental is advocated for slice (Genevois et al. 2015). For two-handed grip combinations, a coaching article by Nick Bollettieri on Active.com is the only grip-specific source I found. It is low trust. It says the eastern + semi-western/eastern combination puts contact around or behind the front hip, and eastern + continental puts it slightly further forward.

### Height for backhands

I found no study that reports a "preferred" backhand contact height relative to the hip. The Elliott & Christmass slice study used two set heights, near the hip and near the shoulder. The backhand height bands below are therefore my derivation. I copied the forehand band, because a beginner Clip will be fed balls at a similar comfortable height whatever the Stroke Type.

## Converting to the Coach frame (derivation)

1. **Torso length for the source samples.** Assume adult male college and elite players are about 1.80 m tall. That gives T ≈ 0.29 × 1.80 ≈ **0.52 m**.
2. **Backhand forward distance from the hip midpoint.** One-handed: 0.59 / 0.52 ≈ **1.13 T**. Two-handed: 0.40 / 0.52 ≈ **0.77 T**.
3. **Moving the origin from the hip midpoint to the lead hip.** The hip joint centres are about 0.17-0.20 m apart, so half of that is about 0.09 m, or about 0.18 T. At backhand contact the hips are still fairly closed (side-on to the net), so the lead hip sits about 0.15-0.18 T ahead of the hip midpoint in a side view. Subtracting gives one-handed ≈ **0.95 T** and two-handed ≈ **0.6 T** from the lead hip. At forehand contact the hips have opened towards the net, so the lead hip and the hip midpoint nearly coincide in a side view. This correction is close to zero for the forehand.
4. **Forehand forward position (no direct source).** I placed the forehand centre at about **+0.6 T**, similar to the two-handed backhand. My reasoning: (a) every federation source says "in front of the body"; (b) the forehand and the two-handed backhand are both driven mainly by trunk rotation, with the hitting hand near the body; (c) the backhand data runs from about 12 to 59 cm in front, depending on the reference point. **This is the weakest number in the note and the first one to tune.**
5. **Height.** The grip effect in Elliott et al. (1989) runs from -4 cm to +6 cm or more, which is about **-0.1 to +0.15 T or higher**. The LTA's beginner band of "knee to waist" for the *ball* is about -0.85 to +0.3 T. Elite contact clusters near hip height, and beginners use mostly eastern or shake-hands grips on fed balls. I chose a band from **-0.3 to +0.6 T**, centred slightly above the hip, to cover eastern through semi-western grips. It is skewed upward because the wrist sits above the ball on most groundstrokes (see the next section). Treat this band as a placeholder until real Clips are available.
6. **Width of the zone.** Caprioli et al. (2024) report an amateur SD of 23 cm, which is about 0.45 T. Each zone's half-width of about 0.35 T therefore flags roughly the worst third of beginner contacts as outside the zone. That seems a reasonable feedback rate, but it is an assumption.

## Wrist as a stand-in for the Contact Point

The MVP does not detect the racket, so the Contact Point is the wrist, not the ball. Here is how that skews each axis. This is my geometric reasoning, not sourced. The one sourced figure is the maximum racket length of 73.7 cm (ITF Rules of Tennis, Appendix II). The middle of the strings is roughly 0.45-0.55 m from the hand, which is about 1 T.

- **Forward axis: small bias, but it hides late contact.** At a well-timed contact the shaft points roughly sideways, away from the body and parallel to the baseline. A side-on camera sees that direction as depth, so it is foreshortened, and the ball's forward position is close to the wrist's (about ±0.1 T). On a *late* contact the racket head lags behind the hand, so the ball is *behind* the wrist. The wrist then makes late contacts look up to about 0.3-0.5 T less late than they really are. The forward zones should therefore stay strict at their rear edge, and an "x < zone" verdict is trustworthy.
- **Height axis: large bias.** With the racket head dropped θ below horizontal, the ball sits about 1 T × sin θ below the wrist. That is about 0.17 T at 10°, 0.34 T at 20° and 0.5 T at 30°. Beginners hitting low balls drop the racket head a lot. The wrist therefore reads *higher* than the true contact, which is why the height bands above are shifted upward by about 0.1-0.2 T compared with "ball at hip height".
- **Two-handed backhand.** The two wrists are close together, so use the top (non-dominant) wrist or the midpoint of the two wrists. The bias is the same as above.
- **Lateral distance (about 0.70-0.88 m) cannot be seen** side-on, and the zones do not use it. "Too close" or "too far" from the ball is out of scope for the MVP.
- **Later improvement:** a racket-head keypoint, or a ball detector at the Contact Frame, would remove both biases. Once either exists, the height bands should drop by about 0.15 T.

## Mirroring for left-handed Players

Hand-dominance can be detected from which wrist moves faster, or set by the Player. Once known, mirroring needs no new numbers. Define x as positive in the direction of the shot and choose the lead hip as the hip nearer the net. The zone values stay the same, and only the image-axis sign and the left/right keypoint choice flip. Camera side has the same effect: a Player filmed from the other side just flips the image x direction.

## What must be tuned by hand on real Clips

1. **Forehand forward centre and edges.** This value has no direct source.
2. **Height bands for all three Stroke Types**, especially for how much the hip midpoint drops at contact. Elliott measured against *standing* hip height, but Coach uses the hip at the Contact Frame. Knee bend lowers the hip, which makes contact look higher relative to it. Compare against standing hip height from a ready-position frame and choose one reference.
3. **The lead-hip correction for backhands** (about 0.15-0.18 T). It depends on how closed the hips are at contact, and that differs between beginners.
4. **Zone width.** Decide what fraction of a beginner's Strokes should land "in zone". One way is to label about 30-50 Strokes per Stroke Type as good or bad with a coach, then fit the edges.
5. **Wrist-to-ball height offset.** Measure it on a few frames where the ball and racket are visible, to check the 0.1-0.2 T upward shift.
6. **Keypoint noise at the Contact Frame.** Motion blur on the arm is worst at contact. Check whether the wrist jitter in RTMPose or MediaPipe is small compared with the zone width of about 0.7 T. If not, smooth the wrist over ±1-2 frames.
7. **Torso length stability.** A median over the Clip is probably fine, but check it on Players who lean a lot.
8. **Ball height.** Fed balls that are much higher or lower than usual move the right contact height. If Clips vary a lot, consider shifting the height band by the ball height at the bounce or apex, or label such Strokes "not comparable".

## Sources and trust

| Source | Type | Used for | Trust |
|---|---|---|---|
| Reid & Elliott 2002, Sports Biomechanics 1(1):47-68 (abstract via [SPONET](https://www.sponet.de/sponet/Record/4006301?lng=en)) | Peer-reviewed | Backhand forward and lateral distances | High (abstract only) |
| [Genevois et al. 2015, JSSM 14:194-202](https://jssm.org/jssm-14-194.xml-Fulltext) | Peer-reviewed review | Hip-midpoint reference and its caveat; spin and grip effects | High |
| [Reid, Elliott & Crespo 2013, JSSM 12:225-231](https://www.jssm.org/jssm-12-225.xml-Fulltext) | Peer-reviewed review | Forehand height by grip (Elliott et al. 1989) | High (secondary for the 1989 figures) |
| [Elliott & Christmass, ISBS proceedings](https://ojs.ub.uni-konstanz.de/cpa/article/view/1737/1636) | Conference paper | Backhand contact 12/20/30 cm ahead of front ankle | Medium-high |
| [Caprioli et al. 2024, icSPORTS](https://scitepress.org/publishedPapers/2024/130731/pdf/index.html) | Conference paper, n=3 | Amateur forehand variability | Medium (tiny sample) |
| [LTA, How to play a tennis forehand](https://www.lta.org.uk/play/tennis-tips-and-techniques/how-to-play-a-tennis-forehand/) | Federation coaching | Beginner height band and grip advice | Medium (qualitative) |
| USTA Player Development, *Technique: Stroke Fundamentals* (page now 404) | Federation coaching | How grip moves the hitting zone | Medium-low (not read first-hand) |
| Bollettieri, Active.com | Coaching article | Two-handed grip combinations | Low |
| Winter / Drillis & Contini anthropometric ratios | Textbook | Converting T ≈ 0.29 H | Medium (from memory, not re-verified) |

Not found or not read: the full text of Elliott, Marsh & Overheu (1989); the full text of Reid & Elliott (2002); ITF and Tennis Australia coaching PDFs (the Tennis Australia technical-fundamentals PDF could not be parsed); any study of contact position in *beginner* backhands.
