# Changelog

## 0.4.0 - 2027-01-01

The medicine rules cover more medicines and every business.

- They now cover controlled drugs (Schedule 8) and pharmacist-only medicines (Schedule 3) that Appendix H of the Poisons Standard does not list. Before, they covered prescription-only medicines (Schedule 4) alone.
- They now apply to every Australian business that advertises, such as a clinic owner, beauty salon, pharmacy or online prescribing service. A business with no part in a medicine, such as a law firm, may still mention it when nothing promotes it. Before, they started only for a practitioner registered with AHPRA.
- They cover vaping goods, which have a ban of their own.
- The AHPRA rules now also apply to a business that is not registered itself but provides a registered practitioner's service, such as a beauty salon with a nurse injector.
- The skill uses one name for all of these, "restricted medicine", explained in SKILL.md and at the top of ahpra-rules.md.
- The "What to expect" question no longer asks for a price that a rule bars, and the hand-over now carries every note the rules file asks for.

## 0.3.0 - 2026-12-20

The drawing shows every opening, and an opening can have its own line 2.

- The openings card shows every opening in the data. Before, it showed the first three and dropped the rest without saying so.
- An opening after the first may carry `line2`, its own line 2, for when the script's line 2 does not follow it. The card shows it under that opening and says which opening has one. Picking that opening puts it in the script as line 2, and Copy script includes it.
- The skill still writes three openings for a feed video, or more when the person asks. It gives an opening its own line 2 only when line 2 does not follow it.

## 0.2.0 - 2026-12-18

Renamed from Video Scripts to Views to Visits, with a description that leads with the result. The skill itself is unchanged.

- The plugin, the skill and the command are now `views-to-visits`, so the command is `/views-to-visits:views-to-visits`.
- The repository moved to github.com/juliandickie/views-to-visits. GitHub redirects the old address.
- If you installed it as `video-scripts`, uninstall that copy and install `views-to-visits`.

## 0.1.0 - 2026-12-10

First release as a plugin. The skill itself was first written on 2026-12-08.

- Builds a brief once per business, then writes five video types matched to how ready the viewer is.
- Writes three openings to test, scores each script on a drawing, and suggests changes.
- Writes videos for a placement, outlines one-to-one sales videos, plans a month or a launch, and writes the filming brief.
- Checks scripts against AHPRA's advertising rules for Australian registered health practitioners, including the 2025 cosmetic procedure rules and the TGA's rules on prescription-only medicines, and against Queensland's rules for real estate agents.
