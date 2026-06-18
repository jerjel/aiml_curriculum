**Challenge Passed!** Your refactoring is completely correct. By setting `vertexai=True` and passing your `project` and `location` keys to the new unified `Client()`, the `google-genai` library seamlessly hooks into your enterprise-tier billing and IAM access on Google Cloud, bypassing the need to hardcode a raw API key.

---

## 🏗️ Day 1 Main Project Build: The Cloud Sanitizer

Now that your local machine can safely authenticate with Google Cloud via Application Default Credentials (ADC), your first production task is to handle cloud-based file staging.

In enterprise architectures, you never process raw data directly on your application server. You stream it into a decoupled cloud staging area first.

### 📋 Your Assignment

Write a clean, modular Python script (`project.py`) within your `week-01-cloud-data/day-01/` folder that accomplishes the following:

1. **Local File Generation:** Programmatically create a text file locally named `raw_sensor_data.txt` containing 5 lines of mocked timestamped log data (e.g., `2026-06-17 12:00:00 - TEMP: 24C - STATUS: OK`).
2. **Cloud Storage Validation:** Using the `google-cloud-storage` library (`pip install google-cloud-storage`), write a function that safely connects to GCP, checks if a bucket named `stage-[your-gcp-project-id]` exists, and creates it if it doesn't.
3. **Stream Upload:** Upload that local text file directly to your newly confirmed GCS storage bucket.
4. **Clean up:** Delete the local `raw_sensor_data.txt` file from your machine, ensuring the cloud bucket serves as the single source of truth.

### 📚 Official Resource Blueprint

* [Google Cloud Storage Python Client Documentation](https://www.google.com/search?q=https://cloud.google.com/python/docs/reference/storage/latest)

---

## 📈 Next Steps

1. Build `project.py` locally and test it against your active Google Cloud project sandbox.
2. Commit your `lecture.md` (copying today's micro-lecture) and your Python code to your GitHub repo.
3. When you are ready for your next milestone, reply with your **Day 2 Check-in**!

```markdown
Day 2 Check-in

1. YESTERDAY'S RECAP: (Summarize how the GCS bucket upload went)
2. CODE/ROADBLOCK: (Paste your project.py script or any bucket permission errors)
3. STATUS: Ready for Day 2 Micro-Lecture and Standup Challenge.

```