# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** *(paste your `https://...streamlit.app` link here)* https://snapinventory-958gmj78geo9bhh6khpcoh.streamlit.app/

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
   At confidence 0.3 16 objects in 8 categories are detected
   At confidence 0.4  3 objects in 3 categories are detected
   At a higher confidence level less objects are detected

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   The function is filter_predictions() in inventory.py in TODO 3
   It examines each AI prediction's confidence value and compares it with the threshold and only keeps the predictions whose confidence value is at least the threshold


3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   If the threshold is set too low incorrect detections could be made and if the threshold is set too high some genuine object detections could be missed

   
