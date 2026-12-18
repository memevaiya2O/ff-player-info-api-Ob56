# Free Fire OB56 Player Information API

High-performance, Vercel-ready REST API for querying complete player profiles, identity, rank details, guild status, equipment, and battle statistics on Free Fire OB56 servers.

- **Developer**: [riad vai](https://t.me/TribhujBhai)
- **Telegram**: [https://t.me/TribhujBhai](https://t.me/TribhujBhai)
- **Version**: `OB56`

---

## 📁 Project Structure

```
ff-player-info-api-vercel/
├── app.py           # Flask Application Entrypoint & HTTP Endpoints
├── iad_proto.py     # Binary Protobuf Parser, Crypto Engine & Lookup Service
├── requirements.txt # Project Dependencies (Flask, Cors, HTTPX, PyCryptodome)
├── vercel.json      # Vercel Serverless Deployment Configuration
└── README.md        # API Documentation
```

---

## 🚀 Quick Start & Local Setup

### Prerequisites
- Python 3.9+
- `pip` package manager

### 1. Installation
```bash
git clone https://github.com/memevaiya2O/ff-player-info-api-vercel.git
cd ff-player-info-api-vercel
pip install -r requirements.txt
```

### 2. Run Locally
```bash
python3 app.py
```
The API will start at `http://localhost:5003`.

---

## ⚡ API Usage & Endpoints

### 1. Health Check
```http
GET /
```
**Response:**
```json
{
  "service": "Free Fire OB56 Player Info API (Vercel Ready)",
  "developer": "riad vai",
  "telegram": "https://t.me/TribhujBhai",
  "status": "online",
  "endpoint": "/info?uid={ff_uid}"
}
```

### 2. Get Player Information
```http
GET /info?uid={ff_uid}
```
*or via POST request:*
```http
POST /info
Content-Type: application/json

{
  "uid": "1704140050"
}
```

---

## 📋 Example Response

```json
{
  "status": "success",
  "developer": "riad vai",
  "identity": {
    "uid": "1704140050",
    "name": "^_^Masud^_^",
    "region": "BD"
  },
  "profile": {
    "level": 58,
    "prime_level": 1,
    "likes": 2545,
    "likes_formatted": "2,545",
    "exp": 732079,
    "exp_formatted": "732,079",
    "bio": "Telegram: @xviberz",
    "created_at": "2019-12-30 11:53 UTC",
    "account_age": "6 years and 11 months",
    "last_login": "45 minutes ago",
    "last_update": "2026-12-18 03:00 UTC"
  },
  "rank_info": {
    "br_points": 3136,
    "br_points_formatted": "3,136",
    "br_max_rank": 306,
    "cs_points": 314,
    "cs_points_formatted": "314",
    "cs_max_rank": 306
  },
  "account": {
    "title_id": 904090026,
    "release": "OB56",
    "season": 54,
    "credit_score": 100,
    "credit_state": "REWARD_STATE_UNCLAIMED",
    "language": "En",
    "gender": "Male"
  },
  "pet": {
    "pet_name": "Falco",
    "pet_level": 4,
    "pet_exp": 540,
    "pet_skin_id": 1310000095
  },
  "guild": {
    "guild_id": "3108525374",
    "guild_name": "ᴅᴀʀᴋɴᴇssㅤメ⟁",
    "guild_level": 1,
    "members_formatted": "20/20",
    "leader": "^_^Masud^_^",
    "leader_level": 58
  },
  "equipment": {
    "avatar_id": 901051015,
    "banner_id": 902051034,
    "equipped_character_id": 102000019,
    "equipped_outfit_id": 1001,
    "equipped_weapon_skin_id": 910031004,
    "skills": [
      102000019,
      5806,
      5306,
      4906,
      2706
    ],
    "all_equipped_item_ids": [
      4,
      1001000103,
      1001,
      904090026,
      306,
      314,
      910031004
    ]
  },
  "pass_and_badges": {
    "booyah_pass_badges": 14
  },
  "battle_statistics": {
    "solo": {
      "matches_played": 545,
      "wins": 24,
      "kills": 1282,
      "headshots": 126,
      "damage_dealt": 1427082,
      "survival_time_seconds": 198337,
      "knockdowns": 521,
      "kd_ratio": 2.46,
      "win_rate_percentage": 4.4
    },
    "duo": {
      "matches_played": 787,
      "wins": 44,
      "kills": 1394,
      "headshots": 186,
      "damage_dealt": 1890139,
      "survival_time_seconds": 299141,
      "knockdowns": 743,
      "kd_ratio": 1.88,
      "win_rate_percentage": 5.59
    },
    "squad": {
      "matches_played": 1066,
      "wins": 71,
      "kills": 942,
      "headshots": 208,
      "damage_dealt": 3687343,
      "survival_time_seconds": 603600,
      "knockdowns": 995,
      "kd_ratio": 0.95,
      "win_rate_percentage": 6.66
    }
  }
}
```

---

## 🌐 Deployment to Vercel

This API includes a ready-to-use `vercel.json` configuration for seamless serverless deployment.

```bash
vercel --prod
```

Developer: [https://t.me/TribhujBhai](https://t.me/TribhujBhai)
