from __future__ import annotations

import json
import time
import urllib.parse
import urllib.request
from typing import Any

MB_BASE = "https://musicbrainz.org/ws/2/isrc"
USER_AGENT = "RoyaltyRecoveryTriage/1.0 (contact@example.com)"


def fetch_musicbrainz_isrc(isrc: str, timeout: float = 15.0) -> dict[str, Any]:
    clean = isrc.replace("-", "").strip().upper()
    url = f"{MB_BASE}/{urllib.parse.quote(clean)}?inc=artist-credits+releases+works&fmt=json"
    req = urllib.request.Request(url, headers={"User-Agent": USER_AGENT, "Accept": "application/json"})
    try:
        with urllib.request.urlopen(req, timeout=timeout) as resp:
            payload = json.loads(resp.read().decode("utf-8"))
    except Exception as exc:
        return {"isrc": clean, "source": "musicbrainz", "status": "error", "error": str(exc)}

    recordings = []
    for rec in payload.get("recordings", []):
        works = [
            {"work_id": rel.get("work", {}).get("id"), "title": rel.get("work", {}).get("title")}
            for rel in rec.get("relations", [])
            if rel.get("work")
        ]
        recordings.append({
            "recording_id": rec.get("id"),
            "title": rec.get("title"),
            "length_ms": rec.get("length"),
            "artists": [c.get("name") for c in rec.get("artist-credit", []) if isinstance(c, dict) and c.get("name")],
            "works": works,
        })

    return {
        "isrc": clean,
        "source": "musicbrainz",
        "status": "ok",
        "recording_count": len(recordings),
        "recordings": recordings,
        "basis": "public_metadata_indicative_unverified",
    }


def build_enrichment_packet(isrcs: list[str], delay_sec: float = 1.1) -> list[dict[str, Any]]:
    packets: list[dict[str, Any]] = []
    for idx, code in enumerate(isrcs):
        packets.append(fetch_musicbrainz_isrc(code))
        if idx < len(isrcs) - 1:
            time.sleep(delay_sec)
    return packets
