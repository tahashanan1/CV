# Poster Session Script — Multi-Transducer Ultrasound Elastography Phantoms

**Taha Emad · MSc Healthcare Technologies, King's College London**

Target: ~10 minutes spoken (≈1,400 words at a calm 140 wpm), then Q&A.
Timings are cumulative. `[POINT]` cues tell you where to gesture on the poster.

> Anything in **[brackets like this]** is a placeholder — drop in your real
> numbers, materials and figure labels before you present. Don't present a
> placeholder as a result.

---

## 0:00 – 0:45 — Opening: the hook

> "Hi, I'm Taha. This is my MSc dissertation work on validation phantoms for
> multi-transducer shear wave elastography.
>
> Here's the one-sentence version: elastography lets us measure how stiff
> tissue is, non-invasively — and stiffness is a genuine biomarker. Fibrotic
> liver is stiffer than healthy liver. Many tumours are stiffer than the
> tissue around them. The problem is that a stiffness number from one scanner
> and one probe doesn't reliably agree with the number from another. So before
> you can trust a new elastography configuration in a clinic, you need
> something with a *known, traceable* stiffness to measure against. That
> something is a phantom. Building and characterising that phantom is what
> this project is."

`[POINT]` — title block, then the aim statement.

---

## 0:45 – 2:15 — Background: why multi-transducer, and why it breaks validation

> "Standard shear wave elastography uses a single transducer. It does two jobs
> with one probe: it pushes — an acoustic radiation force impulse that
> displaces tissue by a few microns — and then it tracks the shear wave that
> propagates away from that push, at ultrafast frame rates. Shear wave speed
> gives you shear modulus, and under the usual assumptions, Young's modulus.
>
> That single-probe geometry has known limits. The shear wave attenuates
> quickly, so you lose signal laterally and at depth. You're sampling the wave
> essentially along one axis, so anisotropic tissue looks different depending
> on how you hold the probe. And the field of view is narrow.
>
> A multi-transducer configuration addresses that by decoupling and
> multiplying the geometry — `[e.g. one probe pushing while others track from
> different angles, or multiple apertures giving wider angular coverage and a
> larger reconstructed field of view]`. In principle you get better lateral
> coverage, more robust wave-speed estimation, and access to directional
> information you simply can't get from one aperture.
>
> But — and this is the gap my project sits in — the validation tooling hasn't
> caught up. Commercial elastography phantoms are designed and geometrically
> constrained for single-probe, single-window access. They don't give you
> multi-angle acoustic windows, and they don't come with a way to know where
> each probe is relative to the others. So the standard validation object
> can't actually validate the new configuration."

`[POINT]` — the schematic comparing single- vs multi-transducer geometry.

---

## 2:15 – 3:15 — Aim and requirements

> "So the aim: design, fabricate and acoustically characterise a
> tissue-mimicking phantom suitable for validating multi-transducer shear wave
> elastography.
>
> I approached it as a requirements problem first, because a phantom is a
> measurement instrument, not a lump of gel. The requirements I set were:
>
> **Acoustic realism** — speed of sound near 1540 metres per second and
> attenuation in the physiological range, around 0.5 dB per centimetre per
> megahertz, so the beam behaves as it would in tissue.
>
> **Mechanically defined and traceable** — a target Young's modulus spanning a
> clinically meaningful range, `[e.g. ~5 to 60 kPa, covering healthy through
> fibrotic]`, verified independently of ultrasound.
>
> **Multi-angle access** — geometry that physically admits several transducers
> at known relative poses.
>
> **Repeatable and stable** — reproducible batch to batch, and stable over the
> testing window, which is where a lot of homemade phantoms quietly fail.
>
> Those four requirements drove every decision downstream."

`[POINT]` — requirements table.

---

## 3:15 – 5:45 — Methods: the three strands

> "The work runs in three strands that feed each other.
>
> **First, modelling.** Before cutting any material I modelled the acoustic
> and wave propagation in MATLAB `[k-Wave]`. That let me ask design questions
> cheaply: what geometry gives usable multi-angle windows without the probes
> shadowing each other, what inclusion size and contrast is actually
> resolvable, and where reflections off the container walls would contaminate
> the tracking window. Simulation here isn't a result in itself — it's how I
> avoided burning fabrication cycles on geometries that were never going to
> work.
>
> **Second, fabrication.** The phantom body is `[material — e.g. PVA cryogel,
> freeze-thaw cycled / gelatin-agar]`, chosen because stiffness is tunable
> through `[concentration / number of freeze-thaw cycles]` — that's what gives
> me a *range* of moduli from one material system rather than one fixed value.
> Acoustic scattering comes from dispersed `[graphite / glass microspheres /
> cellulose]` at `[X]% by mass, which sets the speckle you need for the
> tracking algorithm to have something to track. Stiff inclusions of known
> modulus are cast in as the target.
>
> The 3D printing does two jobs. It makes the moulds, so the geometry is
> reproducible batch to batch rather than hand-shaped. And it makes the
> registration fixture — the frame that holds the transducers at known,
> repeatable relative poses. That fixture is quietly the most important part
> of the whole build: without known relative geometry, multi-transducer data
> can't be combined at all, and you have no idea whether disagreement between
> probes is physics or misalignment.
>
> **Third, characterisation.** Every phantom gets measured two independent
> ways. Acoustically, on a bench-top setup: `[through-transmission
> substitution for speed of sound and frequency-dependent attenuation]`.
> Mechanically, `[uniaxial compression testing / rheometry]` to get Young's
> modulus from first principles — completely independently of any ultrasound
> measurement.
>
> That independence is the whole point. The mechanical test gives me a
> reference value the elastography system has never seen. Then the
> elastography estimate can be compared against it, and any disagreement is
> attributable to the imaging chain rather than circular."

`[POINT]` — walk left to right along the methods figures: simulation → mould/
fixture photo → bench-top characterisation rig.

---

## 5:45 – 7:45 — Results

> "Where the work stands.
>
> On the modelling side, `[state what the simulations converged on — the
> geometry chosen, the angular arrangement, the constraint that decided it]`.
>
> On fabrication, `[N]` phantoms across `[M]` stiffness levels. Measured
> acoustic properties: speed of sound `[value ± SD]`, attenuation `[value]`
> — against the tissue targets of 1540 m/s and ~0.5 dB/cm/MHz `[state whether
> you hit them and by how much]`.
>
> Mechanically, `[modulus per formulation, ± SD]`, giving a `[monotonic /
> approximately linear]` relationship between `[concentration or freeze-thaw
> cycles]` and modulus — which means the recipe is a *dial*, not a lottery.
>
> And on repeatability: `[inter-batch variation, %]`, plus stability over
> `[time window]`, which sets the practical shelf life for a testing
> campaign.
>
> `[If you have elastography data: the comparison of SWE-derived modulus
> against the mechanical reference — bias, limits of agreement, and how it
> varies with probe angle. This is your headline. If you don't have it yet,
> say so plainly — see the framing below.]`"

`[POINT]` — results plots. Say the axes out loud before the numbers; people
haven't read your plot yet.

**If elastography acquisition isn't complete, use this — do not hedge or bluff:**

> "The elastography acquisition is the next block of work — what I have now is
> the characterised, traceable reference object it will be measured against,
> which is the part that has to exist first."

That's a strong position, not a weak one. The phantom *is* the deliverable.

---

## 7:45 – 9:00 — Limitations

> "Three honest limitations.
>
> One: these are homogeneous phantoms with discrete inclusions. Real tissue is
> anisotropic, layered and perfused. `[Material]` is elastic and near
> isotropic, so it doesn't reproduce the viscoelastic dispersion real tissue
> shows — and that dispersion is exactly what makes real shear wave speed
> frequency-dependent. So this validates geometry and system accuracy, not
> full biological realism.
>
> Two: `[material]` `[dehydrates / creeps / stiffens]` over `[timescale]`, so
> every measurement is timestamped against fabrication and the phantom has a
> defined usable window.
>
> Three: the registration fixture is printed to `[tolerance]`. That tolerance
> propagates directly into the reconstructed geometry, and I've `[quantified /
> not yet quantified]` how much of the residual error it accounts for. That's
> the first thing I'd tighten."

`[POINT]` — limitations box. Don't rush this section. Being precise about
what your work *doesn't* show is the single strongest signal in a poster
session.

---

## 9:00 – 10:00 — Close: significance and next steps

> "Why this matters beyond the bench. Elastography is only clinically useful
> if a stiffness number means the same thing across sites, scanners and
> operators. That's a metrology problem before it's an imaging problem, and
> the phantom is the metrology. Multi-transducer configurations are promising
> precisely because they escape single-aperture limits — but nobody should
> take them into a clinical study without an object of known stiffness saying
> the numbers are right.
>
> Next steps: `[complete the multi-transducer acquisition and quantify
> agreement against the mechanical reference / extend to anisotropic or
> layered phantoms / characterise angular dependence of the stiffness
> estimate]`.
>
> One thing I'd add about where I come to this from — I spent `[time]` as a
> field imaging engineer at Siemens Healthineers, doing preventive maintenance
> on CT, MRI and PET-CT across NHS sites. That's where the instinct in this
> project comes from: on the hardware side, nobody trusts a number until
> you've measured a known object and shown the system reproduces it. This is
> the same discipline applied to an emerging imaging technique.
>
> Happy to take questions."

---

# Q&A Preparation

Answer in three beats: **direct answer → one line of reasoning → the honest
boundary.** Roughly 30–45 seconds each. Resist the urge to keep talking after
you've answered.

### Methods and design

**"Why not just buy a commercial CIRS phantom?"**
Commercial elastography phantoms are excellent and I use them as a
cross-check where I can — but they're built for single-probe access. They
don't provide multi-angle acoustic windows, and they give you no way to
register several transducers to each other. The registration fixture is
custom because the problem is custom. Also, cost: a commercial phantom is
`[~£X thousand]` per stiffness level, versus `[~£Y]` in materials here, which
matters when you want a range.

**"Why `[your material]` over gelatin / agar / PVCP / PVA?"**
Because stiffness is tunable through `[freeze-thaw cycles / concentration]`
independently of the scattering, which lets me sweep modulus without changing
the acoustic properties underneath. `[Alternative]` is `[easier to cast but
biodegrades within days / more stable but harder to tune]`. Trade-off I made
deliberately and documented.

**"How do you know your stiffness ground truth is right?"**
It comes from `[mechanical test]`, which is a direct mechanical measurement —
no ultrasound in the loop. I `[validated the rig against a reference
material / ran repeat measurements, SD of X]`. That said, `[mechanical test]`
runs at a different strain rate and frequency than shear wave elastography
does, and `[material]` has some rate dependence — so the two won't agree
perfectly even for a perfect system. Quantifying that offset is part of the
work.

**"Isn't the Young's/shear modulus conversion assuming incompressibility?"**
Yes — E ≈ 3G assumes an incompressible, isotropic, purely elastic medium,
Poisson's ratio ≈ 0.5. That's a good approximation for `[material]` and for
soft tissue, and it's the assumption every commercial scanner makes. Where it
breaks is with viscoelastic dispersion, which is exactly the limitation I
flagged.

### Multi-transducer specifics

**"What actually does the multi-transducer setup buy you?"**
`[Wider effective field of view / better SNR on the tracked wave at lateral
distance / angular sampling that reveals anisotropy a single aperture
averages away]`. The honest framing: it's a promising configuration, and my
project is building the tool that would let you *demonstrate* the benefit
quantitatively rather than assert it.

**"How do you register the transducers to each other?"**
Physically, via the 3D-printed fixture, which fixes relative pose by
construction to `[tolerance]`. `[Plus any image-based refinement — a
common landmark or point scatterer visible to all probes.]` That printed
tolerance is a real error source and I've called it out as the first thing
to tighten.

**"Do the probes interfere with each other acoustically?"**
`[Yes — cross-talk between the pushing and tracking apertures is a real
concern, handled by [temporal interleaving / firing sequence / geometry].]`
The simulation work was partly about finding geometries where that's
manageable.

### Scope and rigour

**"What's your sample size / how many phantoms?"**
`[N]` phantoms, `[M]` per formulation, `[K]` repeat measurements each. Small
— it's a single MSc project — so I'm reporting `[spread/SD]` rather than
claiming significance from it, and repeatability across batches is the number
I'd want more of.

**"Is this reproducible by someone else?"**
That was a design goal. Moulds and fixtures are printed from `[shared STL
files]`, the recipe is `[fully specified by mass fraction and cycle count]`,
and characterisation follows `[standard/protocol]`. `[Say where the files
live if they're shared.]`

**"How does this compare to what's in the literature?"**
`[Name 2–3 groups/papers on TMM formulation and on multi-aperture
elastography, and one sentence on how yours differs — usually: existing
phantom work targets single-probe geometry; existing multi-aperture work uses
phantoms not designed for it.]` Have these names ready — this is the question
that separates people who read the field from people who didn't.

### If you get stuck

- **You don't know:** "I don't know — I haven't measured that. My guess would
  be `[X]` because `[reason]`, but I'd want to test it." That's a completely
  respectable answer and far better than improvising.
- **Someone challenges a choice:** "That's fair — what pushed me the other way
  was `[constraint]`. If `[constraint]` weren't there I'd probably agree with
  you." Concede where they're right; you lose nothing.
- **The question is off-scope:** answer briefly, then bring it back: "Not
  something this phantom addresses — what it does address is `[X]`."

---

## Delivery notes

- **Nobody gets the full 10 minutes cold.** Have a 60-second version ready:
  aim → why existing phantoms don't work → what you built → where it stands.
  Escalate only if they're still engaged.
- **Say every axis label out loud** before quoting a number from a plot.
- **Rehearse the limitations section most.** It's the part people improvise
  badly and the part examiners weight heavily.
- **Numbers you must know cold, unprompted:** target speed of sound
  (1540 m/s), target attenuation (~0.5 dB/cm/MHz), your modulus range, your
  N, your headline agreement figure.
- **Stand to the side of the poster, not in front of it.** Let people read.
- Keep water nearby. Ten minutes repeated fifteen times is a lot of talking.
