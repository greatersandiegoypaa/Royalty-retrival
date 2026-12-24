from __future__ import annotations

import csv
import json
from datetime import datetime, timezone
from pathlib import Path

from fetch_isrc_packet import build_enrichment_packet
from royalty_recovery_triage import (
    LeadInput,
    Representative,
    load_leads_csv,
    score_and_rank_leads,
)


def attach_reps_from_csv(csv_path: Path, leads: list[LeadInput]) -> None:
    rep_map: dict[str, list[Representative]] = {}
    with csv_path.open(newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            reps: list[Representative] = []
            for chunk in (row.get("reps") or "").split(";"):
                chunk = chunk.strip()
                if not chunk:
                    continue
                parts = [p.strip() for p in chunk.split(":")]
                reps.append(
                    Representative(
                        name=parts[0],
                        role=parts[1] if len(parts) > 1 else "rep",
                        share_pct=float(parts[2]) if len(parts) > 2 else 0.0,
                    )
                )
            rep_map[row["lead_id"].strip()] = reps

    for lead in leads:
        lead.representatives = rep_map.get(lead.lead_id, [])


def print_bizdev_summary(ranked: list[dict]) -> None:
    print("RANK | LEAD     | LANE               | LOW      | MID      | HIGH     | EST_15%_NET | HOLD_PAUSED")
    for row in ranked:
        rng = row["range_usd"]
        print(
            f"#{row['priority_rank']:<3} | "
            f"{row['lead_id']:<8} | "
            f"{row['recommended_lane']:<18} | "
            f"${rng['low']:<7} | "
            f"${rng['mid']:<7} | "
            f"${rng['high']:<7} | "
            f"${row['estimated_net_revenue_usd']:<10} | "
            f"{row['hold_paused_in_discovery']}"
        )


def run_automated_pipeline(
    input_csv: str = "data/leads_input.csv",
    out_dir: str = "data/runs",
    enrich_musicbrainz: bool = True,
) -> Path:
    in_path = Path(input_csv)
    leads = load_leads_csv(in_path)
    attach_reps_from_csv(in_path, leads)

    mb_packets = {}
    if enrich_musicbrainz:
        isrcs = [lead.isrc for lead in leads if lead.isrc]
        for pkt in build_enrichment_packet(isrcs):
            mb_packets[pkt["isrc"]] = pkt
            if pkt.get("status") == "ok" and pkt.get("recording_count", 0) > 0:
                for lead in leads:
                    if lead.isrc == pkt["isrc"] and "dsp_catalog_present" not in lead.corroboration_signals:
                        lead.corroboration_signals.append("dsp_catalog_present")

    ranked = score_and_rank_leads(leads)
    for row in ranked:
        clean_isrc = row.get("isrc", "").replace("-", "").strip().upper()
        row["metadata_snapshot"] = mb_packets.get(clean_isrc, {"status": "skipped"})
        row["basis"] = "public_streaming_indicative_unverified"

    print_bizdev_summary(ranked)

    stamp = datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%SZ")
    out_path = Path(out_dir)
    out_path.mkdir(parents=True, exist_ok=True)
    report_file = out_path / f"ranked_{stamp}.json"
    report_file.write_text(json.dumps(ranked, indent=2), encoding="utf-8")
    return report_file


if __name__ == "__main__":
    written = run_automated_pipeline()
    print(f"Wrote automated queue: {written}")
