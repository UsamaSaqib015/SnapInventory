# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** *(paste your `https://...streamlit.app` link here)*

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**

I started at a 0.35 confidence threshold which picked up 10 objects spread across 5 categories, whereas raising it to 0.45 dropped the result down to just 1 object. But, using 0.20 confidence made it identify even more objects.

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**

The filtering is handled by the function: filter_predictions(), which compares each detection's confidence score against your threshold and retains only detections that meet or exceed it.

3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**

Setting the threshold too low might count false detections through and increase inventory counts with items that aren't there, while setting it too high filters out real items and leaves you number of uncounted objects.


