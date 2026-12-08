# Raghav's voice training data (private)

Recordings and labels used to train Raghav's sound model. Private: never copy these files into
`sanathkr/raghav-games` or anything published. The training code lives in `raghav-games/model-training/`
and reads this repo from a clone next to it (`../raghav-voice-training-data`).

| Folder | Contents |
|---|---|
| `original_clips/` | The two original recordings of Raghav (`Raghav_talk.m4a`, `Raghav_talk_2.m4a`). |
| `phone_exports/` | Labeled exports from the Switch on the phone: `export1/` (Oct 9, 2026), `export2/` (Oct 10, 2026; includes export1), `early-examples-export.json`. Each `labels.json` lists file, label `him`/`other`, mode and scores. |
| `checks/` | `not_him_check.m4a`: the 12 "not him" sounds 1.1.0 was most sure were Raghav, for re-checking. |

Coming next: the daily labeling loop (labeled clips as 16 kHz mono FLAC with a `labels.jsonl`, one line per label:
usual / sigh / intonated / ignore / not him / not sure), and a fixed false-alarm test set. Full Art session videos stay
on the Mac mini only; this repo gets their audio and `session.json`.
