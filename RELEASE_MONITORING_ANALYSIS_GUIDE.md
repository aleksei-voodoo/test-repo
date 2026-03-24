# Release Monitoring Analysis Guide

A step-by-step guide for comparing D0 metrics between a newly rolled-out app version and the previous baseline version. This guide captures the methodology, required filters, metric definitions, and output format refined through actual release monitoring work on Paper.io 2 (v4.29.1 vs v4.28.0, March 2026).

---

## 1. Define the Comparison Parameters

Before querying any data, collect the following inputs:

| Parameter | Description | Example |
|---|---|---|
| **Game / App** | Bundle ID of the game being monitored | `io.voodoo.paper2` |
| **New version** | The version just rolled out | `v4.29.1` |
| **Baseline version** | The previous stable version to compare against | `v4.28.0` |
| **Cohort date** | The date new users installed and first launched the game | `2026-03-19` |
| **Metric window** | D0 (day of install) unless otherwise specified | D0 |

---

## 2. Define the User Cohort

### 2.1 New Users Definition

Use the `first_app_launch_date` field to identify new users. Do **not** rely on the `app_install` event.

```sql
first_app_launch_date LIKE '<YYYY-MM-DD>%'
```

Example:
```sql
first_app_launch_date LIKE '2026-03-19%'
```

### 2.2 Platform Filter

Restrict to **Android users from Google Play Store only**. This avoids mixing in iOS users (which have fundamentally different performance profiles and ad behavior) and excludes sideloaded or alternative-store installs.

```sql
platform = 'android' AND install_store = 'com.android.vending'
```

> **Why Android-only by default?** iOS and Android have very different hardware characteristics. Mixing them masks platform-specific regressions. When iOS metrics are included (higher FPS, faster load times, different ad formats), they can hide Android-specific regressions — for example, loading time regressions of 5–10% on Android were completely hidden when iOS users were included in the initial analysis. Always analyze per-platform first; cross-platform views are supplementary.

> **Why Google Play only?** Filtering by `install_store = 'com.android.vending'` excludes users from alternative stores or sideloaded APKs, which can have different behaviors and skew results.

### 2.3 Screen Resolution Exclusion

Exclude users with screen resolution `1920x1080` (or other resolutions as specified):

```sql
screen_resolution != '1920x1080'
```

> The reason for excluding specific resolutions is typically to remove emulators, bots, or device classes that would skew the comparison.

### 2.4 Geographic Segmentation

Always split the analysis into **two geographic segments**:

1. **US users**: `country = 'US'`
2. **Rest of World (ROW)**: `country != 'US'`

Do **not** use locale-based filters like `locale LIKE 'en_US%'` to define US users. Always use the `country` field.

### 2.5 Complete Cohort Filter (Template)

```sql
WHERE bundle_id = '<bundle_id>'
  AND first_app_launch_date LIKE '<YYYY-MM-DD>%'
  AND platform = 'android'
  AND install_store = 'com.android.vending'
  AND screen_resolution != '1920x1080'
  AND app_version IN ('<new_version>', '<baseline_version>')
```

Then split by:
- `country = 'US'` for US segment
- `country != 'US'` for ROW segment

---

## 3. Metrics to Compare

### 3.1 Technical Performance (during gameplay)

| Metric | Description | Desired Direction |
|---|---|---|
| **FPS** | Average frames per second during gameplay sessions | Higher is better |
| **Memory Usage** | Average memory usage (%) during gameplay | Lower is better |
| **Thermal State** | Average device thermal state during gameplay | Lower is better (cooler) |

### 3.2 Loading Times

Measure **three separate loading stages**, each reported as **average, median, and p95**:

| Metric | Description | Desired Direction |
|---|---|---|
| **Global Loading Time** | Total end-to-end loading time (ms) | Lower is better |
| **VS Init Loading Time** | VS initialization loading time (ms) | Lower is better |
| **Unity Starts Loading Time** | Unity engine start loading time (ms) | Lower is better |

### 3.3 Engagement

| Metric | Description | Desired Direction |
|---|---|---|
| **Games per User** | Average number of games started per user on D0 | Higher is better |
| **Conversion to Play 1 Game** | % of users who played at least 1 game on D0 | Higher is better |

### 3.4 Ads

| Metric | Description | Desired Direction |
|---|---|---|
| **FS Ads Watched per User** | Fullscreen (interstitial) ads watched per user | Higher is better |
| **RV Ads Watched per User** | Rewarded video ads watched per user | Higher is better |
| **Banners Watched per User** | Banner ad impressions per user | Higher is better |
| **Ad ARPU (D0)** | Ad revenue per user on day 0 | Higher is better |

---

## 4. Data Sources

Query the following tables:

| Table | Purpose |
|---|---|
| `van_daily` | Daily aggregated user-level metrics (ads, engagement) |
| `cr_fct2_van_sessions` | Session-level data (FPS, memory, thermal, loading times) |

---

## 5. Output Format

### 5.1 Structure

For **each geographic segment** (US, ROW), present:

1. **Cohort sizes** for both versions
2. **Tech Performance** block with FPS, Memory, Thermal
3. **Loading Times** block with Global, VS Init, Unity Starts (avg / median / p95)
4. **Engagement** block with Games/User and Conversion to 1 Game
5. **Ads** block with FS/User, RV/User, Banners/User, Ad ARPU

### 5.2 Metric Presentation

For each metric, show:

```
<metric_name>: <new_version_value> vs <baseline_value> → <% change> <indicator>
```

Where `<indicator>` is:
- ✅ for improvements above ~2%
- ❌ for regressions above ~3%
- ⚠️ for concerning changes between 2–5%
- "flat" for changes below ~1.5%

### 5.3 Percentage Change Calculation

Always compute relative change as:

```
% change = ((new_version - baseline) / baseline) × 100
```

The sign convention is: **positive means the new version has a higher value**. Whether that is "good" or "bad" depends on the metric (see "Desired Direction" in Section 3).

### 5.4 Key Takeaways Section

End each comparison with a summary that highlights:

1. The **main regressions** (red flags) that need investigation
2. The **main improvements** (wins)
3. Any **metrics that are stable** (flat)
4. **Cohort size ratio** — note if one version has significantly more users (indicates rollout stage)
5. Any **caveats** about data interpretation

---

## 6. Common Pitfalls and Corrections

These are real mistakes observed during analysis, documented here to avoid repeating them:

### Pitfall 1: Including iOS Users in Android Comparison

**Problem**: When iOS and Android users are combined, iOS performance characteristics (typically faster loading, higher FPS) mask Android-specific regressions.

**Example**: Loading times appeared to improve by 20–30% in the combined view, but were actually regressing 5–10% on Android alone. The iOS population in the new version was disproportionately larger, creating a composition bias.

**Fix**: Always filter by `platform = 'android'` for Android analysis. Analyze iOS separately if needed.

### Pitfall 2: Not Filtering by First App Launch Date

**Problem**: Using the install event or not filtering by first launch date includes returning users who may have already had extensive play history, diluting the "new user" D0 signal.

**Fix**: Use `first_app_launch_date LIKE '<date>%'` as the canonical new user filter.

### Pitfall 3: Using Locale Instead of Country

**Problem**: Filtering by `locale LIKE 'en_US%'` to identify US users misses non-English-language US users and incorrectly captures non-US users with US English locales.

**Fix**: Always use `country = 'US'`.

### Pitfall 4: Not Filtering by Install Store

**Problem**: Including users from alternative Android stores or sideloaded installs introduces noise from non-standard distributions.

**Fix**: Add `install_store = 'com.android.vending'` to restrict to Google Play installs.

### Pitfall 5: Ignoring Cohort Size Asymmetry

**Problem**: During a gradual rollout, the baseline version typically has 2–5x more users than the new version. If the new version cohort is larger, it likely means iOS rollout is ahead of Android, and platform mix effects are present.

**Fix**: Always report cohort sizes and flag when there is a large asymmetry. Interpret results with awareness of rollout stage.

---

## 7. Step-by-Step Checklist

Use this checklist every time you perform a release monitoring comparison:

- [ ] **Identify versions**: New version and baseline version confirmed
- [ ] **Set cohort date**: Date of install / first launch confirmed
- [ ] **Apply platform filter**: `platform = 'android'` AND `install_store = 'com.android.vending'`
- [ ] **Apply new user filter**: `first_app_launch_date LIKE '<date>%'`
- [ ] **Apply resolution exclusion**: `screen_resolution != '1920x1080'` (or as specified)
- [ ] **Split by geography**: US (`country = 'US'`) and ROW (`country != 'US'`)
- [ ] **Query tech performance**: FPS, Memory, Thermal during gameplay
- [ ] **Query loading times**: Global, VS Init, Unity Starts — avg, median, p95
- [ ] **Query engagement**: Games/User, Conversion to 1 game
- [ ] **Query ad metrics**: FS/User, RV/User, Banners/User, Ad ARPU
- [ ] **Report cohort sizes** for both versions in both geos
- [ ] **Compute % changes** and assign severity indicators
- [ ] **Write key takeaways** highlighting regressions, improvements, and stability
- [ ] **Flag any caveats**: Cohort asymmetry, rollout stage, data freshness

---

## 8. Template Query Structure

Below is a skeleton SQL structure. Adapt table and column names to the actual schema:

```sql
-- Cohort definition CTE
WITH cohort AS (
  SELECT user_id, app_version, country
  FROM van_daily
  WHERE bundle_id = '<bundle_id>'
    AND first_app_launch_date LIKE '<YYYY-MM-DD>%'
    AND platform = 'android'
    AND install_store = 'com.android.vending'
    AND screen_resolution != '1920x1080'
    AND app_version IN ('<new_version>', '<baseline_version>')
)

-- Engagement & Ads metrics (from van_daily)
SELECT
  app_version,
  CASE WHEN country = 'US' THEN 'US' ELSE 'ROW' END AS geo,
  COUNT(DISTINCT user_id) AS cohort_size,
  AVG(games_started) AS avg_games_per_user,
  AVG(CASE WHEN games_started >= 1 THEN 1.0 ELSE 0.0 END) AS conv_to_1_game,
  AVG(fs_ads_watched) AS avg_fs_per_user,
  AVG(rv_ads_watched) AS avg_rv_per_user,
  AVG(banners_watched) AS avg_banners_per_user,
  AVG(ad_revenue) AS avg_ad_arpu
FROM cohort c
JOIN van_daily v ON c.user_id = v.user_id
GROUP BY app_version, geo;

-- Tech performance metrics (from cr_fct2_van_sessions)
SELECT
  app_version,
  CASE WHEN country = 'US' THEN 'US' ELSE 'ROW' END AS geo,
  AVG(fps) AS avg_fps,
  AVG(memory_usage) AS avg_memory,
  AVG(thermal_state) AS avg_thermal,
  AVG(global_loading_time) AS avg_global_load,
  APPROX_PERCENTILE(global_loading_time, 0.5) AS median_global_load,
  APPROX_PERCENTILE(global_loading_time, 0.95) AS p95_global_load,
  AVG(vs_init_loading_time) AS avg_vs_load,
  APPROX_PERCENTILE(vs_init_loading_time, 0.5) AS median_vs_load,
  APPROX_PERCENTILE(vs_init_loading_time, 0.95) AS p95_vs_load,
  AVG(unity_starts_loading_time) AS avg_unity_load,
  APPROX_PERCENTILE(unity_starts_loading_time, 0.5) AS median_unity_load,
  APPROX_PERCENTILE(unity_starts_loading_time, 0.95) AS p95_unity_load
FROM cohort c
JOIN cr_fct2_van_sessions s ON c.user_id = s.user_id
GROUP BY app_version, geo;
```

> **Note**: Column and table names are illustrative. Adapt to the actual schema. The key principle is: apply all filters at the cohort level, then aggregate metrics by version and geography.

---

## 9. Interpreting Results

### What to Watch For

| Signal | Threshold | Action |
|---|---|---|
| Loading time regression | > 3% avg or > 5% p95 | Flag as red, investigate root cause |
| FPS drop | > 2% | Flag as warning, check by device tier |
| Memory increase | > 3% | Flag as warning |
| Thermal increase | > 5% | Flag as warning, monitor over time |
| Games/User drop | > 5% | Flag as red, check session structure changes |
| Ad metric change | > 10% | Investigate — may indicate intentional ad strategy changes vs bugs |
| Conversion to 1 game drop | > 1 pp | Flag as red, critical funnel regression |

### Distinguishing Real Regressions from Composition Effects

If a metric looks dramatically different (e.g., 100%+ change in ARPU, 20%+ change in engagement), it is likely a **composition effect** rather than a true behavioral change. Check:

1. **Platform mix**: Is the iOS/Android ratio different between versions?
2. **Cohort size ratio**: Is one version much larger, suggesting rollout asymmetry?
3. **Geography mix**: Are the country distributions similar between versions?

---

## 10. Revision History

| Date | Change |
|---|---|
| 2026-03-24 | Initial guide created based on Paper.io 2 v4.29.1 vs v4.28.0 monitoring analysis |
