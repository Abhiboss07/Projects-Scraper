# 🚀 Lead Gen Tool — Find Clients & Send Outreach

A complete tool that:
1. Scrapes business leads from public directories (Justdial, Google Maps)
2. Finds their email addresses (Hunter.io + website scraping)
3. Writes personalized emails using Claude AI
4. Sends them from your custom domain email

---

## ⚡ Quick Setup (15 minutes)

### Step 1 — Install Python dependencies
```bash
pip install -r requirements.txt
```

### Step 2 — Get your free API keys

| Tool | Free Tier | Sign Up |
|------|-----------|---------|
| Hunter.io | 50 searches/month | https://hunter.io |
| Claude API | Free credits on signup | https://console.anthropic.com |
| Outscraper | 100 free rows/month | https://outscraper.com |

### Step 3 — Edit config.py
Open `config.py` and fill in:
```python
# Your SMTP email settings
SMTP_HOST = "mail.yourdomain.com"
SMTP_USER = "you@yourdomain.com"
SMTP_PASS = "your_password"

# Your info shown in emails
YOUR_NAME    = "Rahul Sharma"
YOUR_SERVICE = "professional websites and web apps"
YOUR_WEBSITE = "https://yourportfolio.com"

# API keys
HUNTER_API_KEY    = "abc123..."
ANTHROPIC_API_KEY = "sk-ant-..."
```

### Step 4 — Test your email connection
```bash
python main.py test-smtp
```

---

## 📖 Full Workflow

### Day 1: Collect Leads
```bash
# Scrape from Justdial (India — free, no API key needed)
python main.py scrape --niche "restaurant" --city "Mumbai" --source justdial
python main.py scrape --niche "salon"      --city "Delhi"  --source justdial
python main.py scrape --niche "gym"        --city "Pune"   --source justdial

# OR: Download CSV from outscraper.com web UI (free) then import
python main.py import-csv --file my_leads.csv --niche "salon" --city "Mumbai"
```

### Day 1: Find Emails
```bash
python main.py enrich
```
This tries Hunter.io first, then scrapes each business website for emails.

### Day 2: Preview Emails (ALWAYS do this first)
```bash
python main.py send --dry-run
```
Read through the generated emails. If they look good, send for real.

### Day 2: Send Emails
```bash
python main.py send --live
```
Sends max 50 emails/day (configurable in config.py).

### Track Progress
```bash
python main.py stats   # see how many leads are in each stage
python main.py export  # export everything to CSV
```

---

## 📊 Lead Status Flow

```
found → enriched → emailed → (replied — update manually)
```

---

## ⚠️ Important Rules (read this!)

1. **Always dry-run first** before sending real emails
2. **Max 50 emails/day** — sending more risks your domain getting flagged as spam
3. **Wait 24–48 hours** between follow-ups
4. **Personalize** — the Claude API does this automatically per lead
5. **Unsubscribe** — manually remove anyone who replies asking not to be contacted
6. **Only scrape public data** — this tool only uses public business directories

---

## 🆓 Free Tier Limits

| Tool | Free Limit | Cost to Upgrade |
|------|-----------|-----------------|
| Hunter.io | 50 searches/mo | $49/mo for 500 |
| Claude API | ~$5 free credits | Pay as you go |
| Outscraper | 100 rows/mo | $5 for 1000 |
| Justdial scraper | Unlimited | Free |

For starting out, the free tiers are enough to send 200–300 emails/month.

---

## 💡 Pro Tips

- **Best niches to target in India**: restaurants, salons, gyms, clinics, coaching institutes, travel agents, real estate agents — most have poor or no websites
- **Best email time**: Tuesday–Thursday, 9am–11am local time
- **Subject line matters most** — the AI writes unique ones per lead
- **Follow up once** after 5 days if no reply — doubles response rate
- **Reply personally** when someone shows interest — don't automate responses
