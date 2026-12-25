# QUL 469: English Transliteration (Tajweed)

This is a Latin transliteration, not a Malay translation. Keep it apart from every translation track.

`patch.json` holds 1,921 `candidate` records covering 1,958 places in 1,473 ayat.

## The rule

Idgham with ghunnah: when a silent nun or tanween meets ya or waw at the start of the next word, the nun is not pronounced as an n. The source wrote the same sound as `ien`, `iny`, `inw` and others. The patch writes the merged letter.

| `rule` | Observed | Proposed | Ayah |
| --- | --- | --- | --- |
| `iy` | mien yahmoom | miy yahmoom | 56:43 |
| `ay` | mainy yaqoolu | may yaqoolu | 2:8 |
| `uy` | Wujoohuny yawma | Wujoohuy yawma | 75:22 |
| `iw` | samoominw Wa | samoomiw Wa | 56:42 |
| `aw` | firaashanw wassamaaa'a | firaashaw wassamaaa'a | 2:22 |
| `uw` | zulumaatunw wa | zulumaatuw wa | 2:19 |

`source_typo` marks four lines with a different problem: 4:74, 4:92, 5:58 and 57:27 (a missing "wa-").

Not included: nun and ya or waw inside one word (dunya, qinwaan), where the n is clear, and tanween the source writes as a stop.

## Review state

The spelling is a style choice on top of a tajweed rule. A qualified tajweed reviewer has not checked the records, so none is `confirmed` and the default correction gate applies none of them.

The records were derived from the text bundled in goSolat, not from a fresh QUL export. Validate against a current export of resource 469 before reporting anything upstream.
