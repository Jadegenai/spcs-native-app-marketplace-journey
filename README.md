# SPCS Native App to Snowflake Marketplace: Build, Scan, List, Install

![Thumbnail](Final_Thumbnail_v2.jpg)

A recorded, end-to-end walkthrough of how we took **JadeOrbit OmniLens AI**, a Snowflake Native App running on **Snowpark Container Services (SPCS)**, from source files to a live listing on the **Snowflake Marketplace**.

**Presented by:** Subhadip Kundu, Associate Solution Architect, Enterprise Data & AI, [Jade Global](https://www.jadeglobal.com)

## Videos

| File | What it is | Resolution | Length |
|---|---|---|---|
| [`Final_Video_v1.mp4`](Final_Video_v1.mp4) | Final edit, with captions | 1920 × 1080 | 11:38 |
| [`Raw_Video.mp4`](Raw_Video.mp4) | Same walkthrough without captions | 2560 × 1440 | 11:37 |

> The files are larger than GitHub's in-browser player supports. Click a file, then **Download** (or **View raw**) to watch it in full quality.

## What the video covers

1. **Overview of the app.** What JadeOrbit OmniLens AI does: health and cost checks for a Snowflake account, with more than forty automated checks and AI insights from Snowflake Cortex, running entirely inside the customer's own account.
2. **The four core files.** `manifest.yml`, `README.md`, `service-spec.yaml` and `setup.sql`, and the role each one plays.
3. **Listing the app from the provider account.** Application package, building and pushing the container image (`linux/amd64`), pinning the image digest, registering a version, release channels, and testing the install before publishing.
4. **Security scans before listing.** The NA+SPCS security questionnaire, Snowflake's automated security scan, and the checks we ran ourselves first (vulnerability scan, malware scan, static code analysis and a threat model).
5. **Installing in a consumer account.** Getting the app from the Marketplace, granting privileges, activation, the one-time grants from the README, and running the health checks.
6. **Challenges and how we solved them.** Five real issues we hit on the way to the Marketplace, and the fixes.

## Thumbnails

| File | Description |
|---|---|
| [`Final_Thumbnail_v2.jpg`](Final_Thumbnail_v2.jpg) | Final thumbnail |
| [`Raw_Thumbnail_v1.jpg`](Raw_Thumbnail_v1.jpg) | Earlier version |

## Links

- **Get the app on the Snowflake Marketplace:** https://app.snowflake.com/marketplace/listing/GZSNZL508
- **Read the full story, with details and fixes:** [Lessons from Getting an SPCS Native App onto the Snowflake Marketplace](https://medium.com/snowflake/lessons-from-getting-an-spcs-native-app-onto-the-snowflake-marketplace-6b1d1426d70c)
- **Snowflake documentation:** [About the Snowflake Native App Framework](https://docs.snowflake.com/en/developer-guide/native-apps/native-apps-about) · [Snowpark Container Services](https://docs.snowflake.com/en/developer-guide/snowpark-container-services/overview)
