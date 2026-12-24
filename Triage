from __future__ import annotations

import csv
import json
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any, Iterable

DISCOVERY_TAKE_RATE = 0.15  # Indicative BIZDEV_DISCOVERY ranking only
ACTIVE_HOLD_FLAGS = frozenset({"DISPUTE_HOLD", "INTERPOLATION_HOLD"})
ALL_KNOWN_FLAGS = frozenset({
    "COVER_LINK",
    "INTERPOLATION_LEAD",
    "INTERPOLATION_HOLD",
    "DISPUTE_HOLD",
})

PIPE_RATE_PROXIES: dict[str, float] = {
    "composition_mechanical": 0.0006,
    "master_lod_neighboring": 0.0012,
    "mixed_catalog_default": 0.0018,
}

# (min_streams, max_streams, velocity_weight, back_catalog_pool_multiplier)
VELOCITY_TIERS: dict[str, tuple[int, float, float, float]] = {
    "tail": (0, 99_999, 0.35, 1.2),
    "mid": (100_000, 2_499_999, 0.70, 1.8),
    "high": (2_500_000, float("inf"), 1.00, 2.5),
}

# Posse Track Split Dispute Audit Checklist (items 1-12)
GAP_WEIGHTS: dict[str, float] = {
    "1": 0.20, "2": 0.15, "3": 0.35, "4": 0.15, "5": 0.25, "6": 0.30,
    "7": 0.20, "8": 0.10, "9": 0.25, "10": 0.15, "11": 0.10, "12": 0.10,
}

# (gap_boost, confidence_cap, pauses_billing)
FLAG_RULES: dict[str, tuple[float, float, bool]] = {
    "COVER_LINK": (0.15, 0.75, False),
    "INTERPOLATION_LEAD": (0.20, 0.65, False),
    "INTERPOLATION_HOLD": (0.20, 0.65, True),
    "DISPUTE_HOLD": (0.25, 0.60, True),
}

CORROBORATION_WEIGHTS: dict[str, float] = {
    "dsp_catalog_present": 0.20,
    "isrc_iswc_mismatch_confirmed": 0.25,
    "pro_or_copyright_record_found": 0.20,
    "ugc_or_asr_signal_matched": 0.15,
    "multi_track_or_roster_signal": 0.20,
}

# (low_factor, mid_factor, high_factor)
CONFIDENCE_BANDS: dict[str, tuple[float, float, float]] = {
    "low": (0.40, 0.75, 1.25),
    "medium": (0.60, 1.00, 1.65),
    "high": (0.75, 1.15, 2.10),
}

CONTRACTED_LANES: dict[str, float] = {
    "BACK_CATALOG_25": 0.25,
    "ADMIN_15": 0.15,
    "SYNC_28": 0.28,
    "MASTER_ROSTER_15_10": 0.25,  # 15% agent / 10% net once quota met
}


@dataclass
class Representative:
    name: str
    role: str
    share_pct: float = 0.0


@dataclass
class LeadInput:
    lead_id: str
    target_type: str
    recommended_lane: str
    trailing_12m_streams: int
    isrc: str = ""
    track_count: int = 1
    pipe_focus: str = "mixed_catalog_default"
    checklist_gaps: list[str] = field(default_factory=list)
    flags: list[str] = field(default_factory=list)
    corroboration_signals: list[str] = field(default_factory=list)
    sync_or_lod_bonus_usd: float = 0.0
    representatives: list[Representative] = field(default_factory=list)
    master_roster_quota_met: bool = False


def route_representatives(reps: Iterable[Representative], max_reps: int = 2) -> dict[str, list[dict[str, Any]]]:
    rep_list = list(reps)
    return {
        "commission_eligible": [
            {"name": r.name, "role": r.role, "share_pct": r.share_pct} for r in rep_list[:max_reps]
        ],
        "notice_only_zero_pct": [
            {"name": r.name, "role": r.role, "share_pct": 0.0} for r in rep_list[max_reps:]
        ],
    }


def compute_bizdev_range(lead: LeadInput) -> dict[str, Any]:
    if lead.track_count < 1:
        raise ValueError("min_tracks_intake is 1; do not reject single-track backlogs.")

    rate = PIPE_RATE_PROXIES.get(lead.pipe_focus, PIPE_RATE_PROXIES["mixed_catalog_default"])
    tier_name, vel_weight, pool_mult = "tail", 0.35, 1.2
    for name, (lo, hi, w, mult) in VELOCITY_TIERS.items():
        if lo <= lead.trailing_12m_streams <= hi:
            tier_name, vel_weight, pool_mult = name, w, mult
            break

    normalized_flags = [f for f in lead.flags if f in ALL_KNOWN_FLAGS]
    gap_sum = sum(GAP_WEIGHTS.get(str(item), 0.0) for item in lead.checklist_gaps)
    flag_boost = sum(FLAG_RULES[f][0] for f in normalized_flags if f in FLAG_RULES)
    gap_score = min(1.0, gap_sum + flag_boost)

    gross_pool = (lead.trailing_12m_streams * pool_mult * rate) + max(0.0, lead.sync_or_lod_bonus_usd)
    raw_mid = gross_pool * gap_score * vel_weight

    confidence = min(1.0, sum(CORROBORATION_WEIGHTS.get(s, 0.0) for s in set(lead.corroboration_signals)))
    caps = [FLAG_RULES[f][1] for f in normalized_flags if f in FLAG_RULES]
    if caps:
        confidence = min(confidence, min(caps))

    band = "low" if confidence < 0.40 else ("medium" if confidence < 0.70 else "high")
    low_f, mid_f, high_f = CONFIDENCE_BANDS[band]

    return {
        "velocity_tier": tier_name,
        "confidence_score": round(confidence, 2),
        "confidence_band": band,
        "gap_score": round(gap_score, 2),
        "low": round(raw_mid * low_f),
        "mid": round(raw_mid * mid_f),
        "high": round(raw_mid * high_f),
        "basis": "public_streaming_indicative_unverified",
    }


def calculate_actual_cash_fee(
    lane: str,
    actual_cash_collected_usd: float,
    active_flags: Iterable[str],
    master_roster_quota_met: bool = False,
) -> dict[str, Any]:
    flag_set = set(active_flags)
    if flag_set & ACTIVE_HOLD_FLAGS:
        return {
            "lane": lane,
            "billing_status": "PAUSED_HOLD",
            "fee_usd": 0.0,
            "net_to_client_usd": round(actual_cash_collected_usd, 2),
            "holds": sorted(flag_set & ACTIVE_HOLD_FLAGS),
        }
    if lane not in CONTRACTED_LANES:
        raise ValueError(f"Unknown contracted lane: {lane}")
    effective_lane = lane
    rate = CONTRACTED_LANES[lane]
    if lane == "MASTER_ROSTER_15_10" and not master_roster_quota_met:
        effective_lane = "BACK_CATALOG_25_FALLBACK"
        rate = CONTRACTED_LANES["BACK_CATALOG_25"]
    fee_usd = round(max(0.0, actual_cash_collected_usd) * rate, 2)
    return {
        "lane": effective_lane,
        "billing_status": "ACTIVE",
        "gross_rate": rate,
        "fee_usd": fee_usd,
        "net_to_client_usd": round(max(0.0, actual_cash_collected_usd) - fee_usd, 2),
    }


def score_and_rank_leads(leads: Iterable[LeadInput]) -> list[dict[str, Any]]:
    rows: list[dict[str, Any]] = []
    for lead in leads:
        rng = compute_bizdev_range(lead)
        est_net_usd = round(rng["mid"] * DISCOVERY_TAKE_RATE, 2)
        flag_set = set(lead.flags)
        has_hold = bool(flag_set & ACTIVE_HOLD_FLAGS)
        rows.append({
            "lead_id": lead.lead_id,
            "isrc": lead.isrc,
            "target_type": lead.target_type,
            "recommended_lane": lead.recommended_lane,
            "flags": sorted(flag_set),
            "range_usd": rng,
            "discovery_take_rate": DISCOVERY_TAKE_RATE,
            "estimated_net_revenue_usd": est_net_usd,
            "hold_paused_in_discovery": has_hold,
            "legal_handoff_brief_required": has_hold or ("INTERPOLATION_LEAD" in flag_set),
            "rep_routing": route_representatives(lead.representatives),
            "_sort_key": (est_net_usd, 0 if has_hold else 1, rng["mid"]),
        })
    rows.sort(key=lambda r: r["_sort_key"], reverse=True)
    for rank, row in enumerate(rows, start=1):
        row["priority_rank"] = rank
        del row["_sort_key"]
    return rows


def _split_pipe(val: str | None) -> list[str]:
    if not val:
        return []
    return [part.strip() for part in val.split("|") if part.strip()]


def load_leads_csv(csv_path: str | Path) -> list[LeadInput]:
    leads: list[LeadInput] = []
    with Path(csv_path).open(newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            leads.append(LeadInput(
                lead_id=row["lead_id"].strip(),
                isrc=row.get("isrc", "").strip(),
                target_type=row.get("target_type", "writer").strip(),
                recommended_lane=row.get("recommended_lane", "BACK_CATALOG_25").strip(),
                track_count=max(1, int(row.get("track_count") or 1)),
                trailing_12m_streams=int(float(row.get("trailing_12m_streams") or 0)),
                pipe_focus=row.get("pipe_focus", "mixed_catalog_default").strip(),
                checklist_gaps=_split_pipe(row.get("checklist_gaps")),
                flags=_split_pipe(row.get("flags")),
                corroboration_signals=_split_pipe(row.get("corroboration_signals")),
                sync_or_lod_bonus_usd=float(row.get("sync_or_lod_bonus_usd") or 0.0),
                master_roster_quota_met=str(row.get("master_roster_quota_met", "")).strip().lower() in {"1", "true", "yes"},
            ))
    return leads


def export_ranked_json(rows: list[dict[str, Any]], out_path: str | Path) -> None:
    Path(out_path).write_text(json.dumps(rows, indent=2), encoding="utf-8")
